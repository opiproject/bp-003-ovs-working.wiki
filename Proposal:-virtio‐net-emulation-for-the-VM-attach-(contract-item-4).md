

**Status:** proposal, pending sponsor decision · **Card:** BF3 on dh5, DPU mode, DOCA 3.5

**TL;DR:** Switching is already offloaded (OVS-DOCA, `dp:doca`). What remains is the VM attach: the host CPU still moves every packet between the VM and the card. Kernel vDPA is a stub under DOCA-Host, and DPDK vDPA isn't the preferred route. NVIDIA's **DOCA virtio-net service** lets the BF3 itself present standard virtio-net PCI devices to the host. Each one is handed to a VM with VFIO and driven by the guest's stock `virtio_net` driver, with packets handled by BF3 hardware. That closes the attach gap without a host-side driver.

---

## 1. The gap

| Per-packet job | Before DPU | Now (proven) | Goal |
|---|---|---|---|
| Switching | host CPU | **e-switch hardware** (`dp:doca`, `offloaded:yes`) | hardware |
| VM ↔ card attach | host CPU | **host CPU** (vhost-net + macvtap) | hardware |

Evidence for the switching half: [`2026-09-28-offload-proof.md`](https://github.com/opiproject/bp-003-ovs-working/blob/main/docs/validation/results/2026-09-28-offload-proof.md).

## 2. Attach options

| Option | How | Status on dh5 |
|---|---|---|
| Kernel vDPA (`mlx5_vdpa` + `/dev/vhost-vdpa`) | Host kernel driver makes a VF speak virtio | ❌ DOCA-Host ships a placeholder `mlx5_vdpa`; the VF exposes `mlx5_core.vnet.*` but nothing can bind ([deep dive](Kernel-vDPA-on-BlueField-under-DOCA‐Host:-why-it-cannot-be-enabled)) |
| DPDK HW vDPA (vhost-user) | DPDK app on the host drives the VF | Possible; not the preferred route |
| **virtio-net emulation** | **The BF3 presents a virtio-net PCI device**; the VM gets it via VFIO | Proposed |

## 3. How emulation works

```
guest virtio_net ──VFIO──► emulated virtio-net device on BF3 (PCI 1af4:1041)
                              │ queues processed by BF3 hardware
                              │ set up by virtio-net-controller (Arm)
                              ▼
                        SF representor (e.g. en3f0pf0sf1000) in the OVS-DOCA bridge ──► e-switch ──► p0
```

- The host sees an extra PCI device, "Red Hat, Inc. Virtio network device" (`1af4:1041`, the standard virtio IDs), alongside the existing BF3 PFs.
- The host binds it to `vfio-pci` and passes it to the VM. **No NVIDIA driver on the host or in the guest.**
- Each device gets its **own representor on the Arm**, added to the OVS-DOCA bridge, so the existing offload work carries over unchanged and each VM gets its own e-switch port (per-VM policy for the isolation story).
- **Data path:** BF3 hardware. **Control path** (device creation, feature negotiation): `virtio-net-controller` on the Arm.

## 4. Why it should work here

1. **It is NVIDIA's documented path for BF3.** The DOCA virtio-net service guide targets BlueField-3 and describes this exact flow: `mlxconfig` → reset → `virtio-net-controller` → `virtnet list` → representor into OVS → VFIO into the VM.
2. **It is maintained for BF3.** DOCA 3.5 removes virtio-net support for BlueField-2 from GA releases (LTS only), so BF3 is the generation this service is maintained for.
3. **It avoids the blocker.** It doesn't depend on `mlx5_vdpa` or any host-side vDPA driver.
4. **The card already ships the pieces.** `virtio-net-controller` and `/opt/mellanox/mlnx_virtnet/` were present on the BF3 image (checked on the previous image; re-check on the DOCA 3.5 BFB). It is inactive only because the firmware capability is off (`VIRTIO_NET_EMULATION_ENABLE=False`, 0 PFs/VFs).
5. **It keeps the OVS-DOCA work.** Emulated devices attach to OVS through representors, just like host PFs/VFs.
6. **It has a live-migration story.** NVIDIA documents live migration for these devices (virtio-spec admin LM via VFIO, or `vfe-vhostd`). LM itself stays deferred for this Blueprint (single BF3).

## 5. Risks and unknowns (to verify, not assumed)

| Item | Risk | How we check |
|---|---|---|
| Firmware change + **BlueField system-level reset** | dh5 and the BF3 down ~15 min; affects other users | Agreed slot with Anssi/Mircea; cold power-cycle via iDRAC |
| SF settings (`PF_TOTAL_SF`, `PER_PF_NUM_SF`) | Lost if not carried in the same `mlxconfig` write → OVS bridges lose ports | Read current values first, write them back together |
| Controller on the DOCA 3.5 BFB | Package/service state after reimage unknown | `systemctl status virtio-net-controller`, `which virtnet` |
| Contract wording | Item 4 says "not passthrough"; this is VFIO passthrough of a **vendor-neutral virtio device**, not an NVIDIA VF | Sponsor decision; reword item 4 |
| Throughput | No published BF3 numbers found | Measure with the existing harness, adding **host CPU** |
| Topology | If both emulated PFs sit on port 0, VM↔VM traffic stays inside the e-switch (no wire hairpin) | Compare against macvtap on the same topology |

## 6. Plan

1. **Read-only checks** on the Arm: current `mlxconfig` values, controller presence.
2. **Firmware:** `VIRTIO_NET_EMULATION_ENABLE=1`, `VIRTIO_NET_EMULATION_NUM_PF=2`, `VIRTIO_NET_EMULATION_NUM_VF=0`, existing SF values unchanged, then a BlueField reset.
3. **Controller:** enable `virtio-net-controller`; `virtnet list` shows the devices and their representors.
4. **OVS:** add each representor to the bridge that holds its uplink.
5. **Host:** bind each `1af4:1041` device to `vfio-pci`; attach with a libvirt `<hostdev>`.
6. **Evidence:** guest `ethtool -i` shows `virtio_net`; flows `offloaded:yes`/`dp:doca` on the representors; host CPU near zero for networking; throughput compared with macvtap.
7. **Rollback:** `VIRTIO_NET_EMULATION_ENABLE=0` (same SF values), reset, disable the controller.

## 7. Decisions needed

1. Use virtio-net emulation for Phase 1a attach (repo option C)?
2. Reword contract item 4: "stock virtio-net guest on a BF3-emulated virtio device (VFIO), with hardware offload evidence"?
3. Approval to schedule the firmware change + reset with Anssi/Mircea?
4. DOCA version to hold (3.5, or wait for 3.6 LTS)?
5. Does this count as the "first HW signal" target for ~Oct 13?

## References

- [DOCA Virtio-net Service Guide (DOCA 3.4)](https://networking-docs.nvidia.com/doca/archive/3-4-0/doca-virtio-net-service-guide)
- [DOCA Virtio-net Service Guide (DOCA 3.2)](https://docs.nvidia.com/doca/archive/3-2-0/doca-virtio-net-service-guide/index.html)
- [DOCA 3.5 Customer Affecting Changes (BF2 virtio-net removal)](https://networking-docs.nvidia.com/doca/archive/3-5-0/customer-affecting-changes)
- [BlueField Virtio-net v24.07: Deployment](https://docs.nvidia.com/networking/display/bluefieldvirtionetv2407/virtio-net+deployment)
- [BlueField Virtio-net v24.07: Live Migration](https://docs.nvidia.com/networking/display/bluefieldvirtionetv2407/Live+Migration)
- [VirtIO-net Emulated Devices (BlueField BSP 4.5.3)](https://docs.nvidia.com/networking/display/bluefieldbsp453/virtio-net+emulated+devices)
- [Virtio Acceleration through Hardware vDPA (DOCA 3.5), for comparison](https://networking-docs.nvidia.com/doca/archive/3-5-0/virtio-acceleration-through-hardware-vdpa)
- [DPDK NVIDIA MLX5 vDPA driver, for comparison](https://doc.dpdk.org/guides/vdpadevs/mlx5.html)
