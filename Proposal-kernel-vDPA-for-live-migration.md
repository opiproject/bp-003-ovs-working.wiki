# Proposal: kernel vDPA on BlueField-3 as the live-migration attach path

**Status:** proposal, for discussion with the sponsor and the LF / Red Hat contacts · **Card:** BF3 on dh5, DPU mode

**TL;DR:** The blocker for kernel vDPA on dh5 is not the kernel and not the card. The **upstream** `mlx5_vdpa` driver is real and has supported live migration since 2022–2024, built jointly by NVIDIA and Red Hat. What we hit is that **DOCA-Host replaces it with a placeholder module**. So the path forward is a short, clearly scoped experiment with the in-tree driver, plus three precise questions for the people who wrote it.

## 1. Why vDPA matters for this blueprint

| | Virtio-net emulation (current) | Kernel vDPA (`mlx5_vdpa` + `vhost-vdpa`) |
|---|---|---|
| What the VM sees | the card's virtio device, via VFIO | a QEMU virtio device; the card does the datapath |
| Host per-packet work | none (measured: vhost 0.0 cores) | none in steady state |
| Live migration | `virtio-vfio-pci` + VF admin queue; needs host kernel ≥ 6.13, VFs, `virtio_spec_admin_lm=1` | QEMU migrates the device; during migration QEMU's shadow virtqueue tracks dirty pages |
| Cross-vendor migration | no (same device on both ends) | yes — Red Hat/AMD/NVIDIA have demoed migration between different vendors' vDPA devices |
| Devices created at runtime | VFs only, fixed by firmware | VFs or SFs created on the fly with `vdpa dev add` |

Emulation already works and stays the main deliverable. vDPA is the path the blueprint originally named, and it is the more general live-migration story.

## 2. What we know

- **On dh5 (verified):** DOCA-Host builds `mlx5_vdpa` as a dummy module (`MODULE_DESCRIPTION("mlx5_vdpa dummy kernel module")`). On a VF, `mlx5_core.vnet.N` appears and all `mlx5_vnet_supported()` gates pass, but nothing binds. Details: [Kernel vDPA on BlueField under DOCA-Host](https://github.com/opiproject/bp-003-ovs-working/wiki/Kernel-vDPA-on-BlueField-under-DOCA%E2%80%90Host:-why-it-cannot-be-enabled).
- **Upstream (public record):**
  - `drivers/vdpa/mlx5` is in mainline; maintainer Dragos Tatulea (NVIDIA); vDPA core maintainers Michael S. Tsirkin and Jason Wang (Red Hat); list `virtualization@lists.linux-foundation.org`.
  - Live migration with `mlx5_vdpa` was first shown working in 2022 (Eli Cohen, NVIDIA, with Eugenio Pérez, Red Hat), using QEMU's shadow virtqueue (SVQ).
  - 2024 patch series cut migration downtime (pre-created hardware queues; parallel suspend/resume, e.g. suspend 37 ms → 2.5 ms).
  - NetDevConf 0x18 talk "vDPA Live Migration Downtime Optimizations" (NVIDIA, Red Hat, Oracle) with a cross-vendor migration demo.
  - Red Hat tracked mlx5 vDPA live-migration fixes in RHEL 9 (bugzilla 2119809).

This matches Josh's point: someone at Red Hat / LF has done this; the job is to make it repeatable here.

## 3. Proposed experiment (short, demo-scale, needs lab OK)

**Goal:** show one `vhost-vdpa` interface on a BF3 VF in a VM, with traffic offloaded by the Arm's OVS. Live migration comes later, with the second BF3.

1. **Host driver without DOCA-Host's placeholder.** Boot a host kernel that uses the **in-tree** `mlx5_core` and `mlx5_vdpa` (DOCA-Host DKMS not built for it). On dh5 the existing 5.15 kernel already has no DOCA DKMS modules; a newer stock kernel is better for the migration features. No OS change needed.
2. **Create the device:** `vdpa mgmtdev show` → `vdpa dev add name vdpa0 mgmtdev pci/<VF BDF> mac <mac>` → bind `vhost_vdpa` → `/dev/vhost-vdpa-0`.
3. **Attach to a VM:** QEMU `-netdev vhost-vdpa,vhostdev=/dev/vhost-vdpa-0,id=n0 -device virtio-net-pci,netdev=n0`.
4. **Measure** one short run per Arm mode (sw/tc/doca) with the existing harness, next to the VF and emulation numbers.
5. **Revert:** boot back into 6.8.0-138 with DOCA-Host.

Risks, stated up front: NVIDIA states BF3 must use DOCA-Host rather than MLNX_OFED as the host driver; whether the in-tree driver supports BF3 **in DPU mode** (e-switch owned by the Arm) for vDPA is exactly what we need confirmed. Live migration with SVQ also needs a newer QEMU than Ubuntu 22.04's 6.2 (to be confirmed which version).

## 4. Questions for the LF / Red Hat / NVIDIA contacts

1. Is kernel vDPA (`mlx5_vdpa`) on a **BlueField-3 host VF in DPU mode** supported or known to work with the in-tree driver, and with which kernel?
2. Will DOCA-Host ship a working `mlx5_vdpa` (or allow the in-tree one alongside it), or is in-tree the intended route?
3. For vDPA live migration with mlx5 today: recommended kernel / QEMU / libvirt versions, SVQ vs device dirty tracking, and any known limits (VLAN, multiqueue, MTU).

## 5. What we ask of the sponsor

- An introduction to the `mlx5_vdpa` / vDPA maintainers or their Red Hat / LF colleagues (Sridhar).
- A lab slot on dh5 for the step-3 experiment, once dh5's DPF status is settled.
- Agreement that emulation remains the main contract-item-4 deliverable, with vDPA as the live-migration track.

### Sources
- [vdpa/mlx5 live migration RFC (2022)](https://patchew.org/linux/20220620130614.19679-1-elic@nvidia.com/)
- [vdpa/mlx5: pre-create HW VQs to reduce LM downtime (2024)](https://lkml.iu.edu/hypermail/linux/kernel/2407.1/00431.html)
- [vdpa/mlx5: parallelize device suspend/resume (2024)](https://lkml.iu.edu/hypermail/linux/kernel/2408.2/00436.html)
- [MAINTAINERS: mlx5_vdpa driver](https://lore.kernel.org/lkml/1b3f6041-cb4d-90cd-29a6-e0327bd19c91@nvidia.com/T/)
- [NetDevConf 0x18: vDPA live migration downtime optimizations](https://netdevconf.org/0x18/docs/netdev-0x18-paper11-talk-slides/vDPA%20Live%20Migration%20Downtime%20improvements%20for%20net%20devices.pdf)
- [KVM Forum 2023: vDPA-net live migration with shadow virtqueue](https://kvm-forum.qemu.org/2023/vDPA_sw_lm_-_KVM2023_6Ix6R5i.pdf)
- [Red Hat bugzilla 2119809](https://bugzilla.redhat.com/show_bug.cgi?id=2119809)
