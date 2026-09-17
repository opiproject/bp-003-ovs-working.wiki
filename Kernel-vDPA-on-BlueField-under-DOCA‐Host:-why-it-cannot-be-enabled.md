<p><strong>TL;DR</strong> — The BF3 hardware supports kernel vDPA. DOCA-Host ships a placeholder
<code>mlx5_vdpa</code> module whose own description reads <em>"mlx5_vdpa dummy kernel module"</em>.
No supported build option produces the real driver. Switching to BF2 does not help.
NVIDIA's documented vDPA for BlueField is the DPDK application, not the kernel module.</p>
<hr>
<h2>1. Symptom</h2>
<pre><code class="language-bash">lsmod | grep mlx5_vdpa      # loaded, 12288 bytes, refcount 0
vdpa mgmtdev show           # empty
ls /dev/vhost-vdpa*         # nothing
</code></pre>
<p>Module loads. Nothing downstream exists.</p>
<hr>
<h2>2. Machines</h2>

  | dh5 | dh2
-- | -- | --
Card | BlueField-3 (CX7, 15b3:a2dc) | BlueField-2
Host | Ubuntu 24.04, kernel 6.8.0-139 | Ubuntu 22.04, kernel 5.15.0-191
Host stack | DOCA-Host 3.5 (OFED 26.07) | DOCA-Host 2.7 (OFED 24.04)
Arm | DOCA 3.5 | bf-bundle 2.7.0


<p><strong>The Arm is running OVS-Kernel with TC offload, not OVS-DOCA.</strong></p>
<p>But the vDPA machinery is compiled into the running binary:</p>
<pre><code class="language-bash">strings $(which ovs-vswitchd) | grep -iE "vdpa"
# dpdkvdpa
# vdpa-accelerator-devargs
# vdpa-socket-path
# vdpa_mlx5
# vdpa_mlx5_pmd_info
</code></pre>
<p>Testing it needs a <code>datapath_type=netdev</code> bridge, which <code>ovsbr1</code>/<code>ovsbr2</code> are not.</p>
<hr>
<h2>13. Conclusions</h2>
<ol>
<li><strong>Kernel vDPA cannot be enabled through supported means.</strong> Placeholder shipped on
Ubuntu and RHEL, across DOCA 2.7, 3.4, 3.5, and the same gate in the last standalone
MLNX_OFED.</li>
<li><strong>The hardware is not the limitation</strong> — proven by <code>mlx5_core.vnet.2</code> with
<code>enable_vnet=true</code>.</li>
<li><strong>BF2 does not change this</strong> — verified on dh2 and in MLNX_OFED 24.10 source.</li>
<li><strong>This is a DOCA packaging decision</strong>, deliberate and consistent with NVIDIA's
documented architecture.</li>
</ol>
<blockquote>
<p><strong>Not established:</strong> that NVIDIA states kernel vDPA is unsupported on BF3. No such
statement was found — only its absence from documentation, plus the placeholder itself.</p>
</blockquote>
<hr>
<h2>14. Open questions</h2>
<ul>
<li>Is the placeholder intentional policy or an artifact? Only NVIDIA can answer.</li>
<li>Does <code>dpdkvdpa</code> work on an OVS-<strong>DOCA</strong> bridge, or only the OVS-DPDK datapath that is
being retired?</li>
<li>Should our Arm run OVS-DOCA rather than OVS-Kernel, given the blueprint?</li>
<li>Would a newer kernel flip dh2's build? Plausible, untested, would not transfer to dh5.</li>
</ul>
<hr>
<h2>15. Implications for the checklist</h2>
<p>The literal wording — <code>/dev/vhost-vdpa</code> nodes and a guest over <code>vhost-vdpa</code> — cannot be
met with supported packages.</p>
<p>Every alternative delivers the same capability (stock virtio-net guest, hardware
datapath, live-migration friendly) over a <strong>vhost-user socket</strong> instead.</p>
<p><em>That is a substitution to be agreed, not assumed.</em></p>
<hr>
<h2>References</h2>
<ul>
<li><a href="https://networking-docs.nvidia.com/doca/archive/3-2-3/openvswitch-acceleration-ovs-in-doca">OpenvSwitch Acceleration — OVS in DOCA</a></li>
<li><a href="https://networking-docs.nvidia.com/doca/archive/3-2-3/ovs-dpdk-hardware-acceleration">OVS-DPDK Hardware Acceleration</a></li>
<li><a href="https://networking-docs.nvidia.com/doca/archive/3-2-3/ovs-doca-hardware-acceleration">OVS-DOCA Hardware Acceleration</a></li>
<li><a href="https://networking-docs.nvidia.com/doca/archive/3-4-0/virtio-acceleration-through-hardware-vdpa">Virtio Acceleration through Hardware vDPA</a></li>
<li><a href="https://networking-docs.nvidia.com/doca/archive/3-4-0/bluefield-scalable-functions">BlueField Scalable Functions</a></li>
<li>NVIDIA forum — <em>Run VM with vDPA interface inside container cause host crash randomly</em> (BF2 kernel vDPA in use)</li>
<li>NVIDIA forum — <code>mlx5_vdpa: disagrees about version of symbol mlx5_db_free</code> (inbox/OFED ABI mismatch)</li>
</ul></body></html># Kernel vDPA on BlueField: why it cannot be enabled under DOCA-Host

**TL;DR** — The BF3 hardware supports kernel vDPA. DOCA-Host ships a placeholder
`mlx5_vdpa` module whose own description reads *"mlx5_vdpa dummy kernel module"*.
No supported build option produces the real driver. Switching to BF2 does not help.
NVIDIA's documented vDPA for BlueField is the DPDK application, not the kernel module.

---

## 1. Symptom

```bash
lsmod | grep mlx5_vdpa      # loaded, 12288 bytes, refcount 0
vdpa mgmtdev show           # empty
ls /dev/vhost-vdpa*         # nothing
```

Module loads. Nothing downstream exists.

---

## 2. Machines

| | dh5 | dh2 |
|---|---|---|
| Card | BlueField-3 (CX7, `15b3:a2dc`) | BlueField-2 |
| Host | Ubuntu 24.04, kernel 6.8.0-139 | Ubuntu 22.04, kernel 5.15.0-191 |
| Host stack | DOCA-Host 3.5 (OFED 26.07) | DOCA-Host 2.7 (OFED 24.04) |
| Arm | DOCA 3.5 | bf-bundle 2.7.0 |

Both in DPU mode. The Arm owns the e-switch. Neither Arm ships `mlx5_vdpa` at all.

---

## 3. First trap: the device is called `vnet`

Kernel `mlx5_vdpa` binds to an auxiliary device named **`vnet`**, not `vdpa`.

Grepping `/sys/bus/auxiliary/devices/` for "vdpa" makes a working system look
identical to a broken one. List the whole directory.

---

## 4. The gate

`mlx5_vnet_supported()` — `drivers/net/ethernet/mellanox/mlx5/core/dev.c:112`

| # | Condition | Status on dh5 |
|---|-----------|---------------|
| 1 | `IS_ENABLED(CONFIG_MLX5_VDPA_NET)` | passes |
| 2 | `!mlx5_core_is_pf(dev)` — **not a PF** | fails on PFs, passes on a VF |
| 3 | firmware `VIRTIO_NET_Q` capability | passes |
| 4 | VDPA_EMULATION event mode + offload type | passes |

Gate 2 is upstream design — the original `mlx5_vdpa` submission states only VFs are
supported. Our first check used PFs only, so the feature could never have appeared.

**Useful proxy:** the `enable_vnet` devlink parameter only registers where
`mlx5_vnet_supported()` returns true. Its absence is positive evidence, not just a
missing entry.

---

## 5. The hardware does support it

```bash
echo 1 > /sys/class/net/enp13s0f0np0/device/sriov_numvfs
ls /sys/bus/auxiliary/devices/        # mlx5_core.vnet.2 appears
devlink dev param show | grep -A3 enable_vnet
# enable_vnet type generic cmode driverinit value true
```

No reboot, no firmware write. **All four gates pass on a VF.**

Teardown: `echo 0 > .../sriov_numvfs`

> An external SF created on the Arm (`mlxdevm port add ... controller 1`) also reaches
> the host's auxiliary bus — but exposes no `enable_vnet` and produces no `vnet` device.
> The SF route does not reach vDPA here.

---

## 6. The blocker

Nothing binds to the device:

```bash
ls -l /sys/bus/auxiliary/devices/mlx5_core.vnet.2/driver   # does not exist
ls /sys/bus/auxiliary/drivers/ | grep vnet                 # nothing
```

Because the module is empty:

```bash
zstd -d -f mlx5_vdpa.ko.zst -o stub.ko && modinfo stub.ko
```

```
description:  mlx5_vdpa dummy kernel module
depends:      mlx_compat
signer:       dh5 Secure Boot Module Signature key
```

- 6370 bytes uncompressed
- depends on `mlx_compat`, not `mlx5_core`
- no `vdpa_register_device`, no `auxiliary_driver_register`
- locally signed → DKMS built it here, not shipped prebuilt

`vdpa.ko` and `vhost_vdpa.ko` are the real stock modules. `mlx5_vdpa` is the only
stubbed link in the chain.

---

## 7. Not unique to vDPA

Same DKMS output, sizes tell the story:

| Module | Size | |
|---|---|---|
| `mlx5_core.ko.zst` | 1378565 | real |
| `mlx5_vdpa.ko.zst` | 1802 | stub |
| `irdma.ko.zst` | 1792 | stub |
| `nvme-rdma.ko.zst` | 1802 | stub |
| `rdma_rxe.ko.zst` | 1803 | stub |
| `rpcrdma.ko.zst` | 1800 | stub |

NVIDIA has used this before — when OFED broke CIFS on RHEL 8.4/8.5, the fix was a dummy
module so CIFS would be disabled after installation. MLNX_OFED release notes also advise
blacklisting `mlx5_vdpa`, noting it prevents the inbox module loading.

Likely purpose: ABI safety, stopping inbox modules binding to OFED's `mlx5_core`.
*This is a hypothesis — NVIDIA does not state it.*

---

## 8. Two different routes to the same stub

**dh5 (DOCA 3.5)** — the source file itself is hollow.

`Makefile` → `mlx5_vdpa-y := vdpa_main.o`, and `vdpa_main.c:41`:

```c
MODULE_DESCRIPTION("mlx5_vdpa dummy kernel module");
```

Includes only `module.h`, `init.h`, `errno.h`. The build log shows a clean compile —
no fallback triggered.

**dh2 (DOCA 2.7)** — a genuine API-check fallback.

`ofed_scripts/configure` sets `HAVE_VDPA_SUPPORT` only if `struct vdpa_dev_set_config`
has a `device_features` field. Kernel 5.15 does not. So configure sets
`CONFIG_MLX5_VDPA_NET_DUMMY` and builds `mlx5_vdpa_dummy.o`.

**Consequence:** a newer kernel might flip dh2's build. It would not help dh5, whose
source is hollow regardless — kernel 6.8 *does* have `device_features` (`vdpa.h:113`)
and the module is still a stub.

---

## 9. Why BF2 does not help

| Configuration | Result |
|---|---|
| BF2 + DOCA-Host | Same stub. Confirmed on dh2. |
| BF2 + MLNX_OFED 24.10 (last standalone) | Same gates, nothing defines the symbol. |
| DOCA 3.5 for RHEL 9 | Ships `mlx5_vdpa_dummy.c`. Not distro-specific. |
| **Inbox kernel drivers** | **Real module — but no DOCA-Host** |

MLNX_OFED 24.10 source, all three hits:

```
ofed_scripts/Makefile:56:              obj-$(CONFIG_MLX5_VDPA_NET) += drivers/vdpa/mlx5/
ofed_scripts/generate_dkms_conf.sh:65: if is_conf_set CONFIG_MLX5_VDPA_NET
.../mlx5/core/dev.c:114:               if (!IS_ENABLED(CONFIG_MLX5_VDPA_NET))
```

The card was never the variable.

**Mixing is not possible.** The inbox module is built against inbox `mlx5_core` and will
not load against OFED's. A forum report shows exactly this —
`mlx5_vdpa: disagrees about version of symbol mlx5_db_free` after an OFED upgrade.

⚠️ Do not force-load the preserved `original_module` copy.

---

## 10. Forum evidence

A BF2 user on Ubuntu kernel 5.15 reported working kernel vDPA — devices on both VF and
SF, `/dev/vhost-vdpa-*` in use, VM running fine on the host. Stack traces show real
`[mlx5_vdpa]` functions.

**Their driver stack is not stated.** Given our dh2 result — same card, DOCA installed,
stub built — the consistent reading is inbox drivers. Cite with that caveat.

---

## 11. What NVIDIA documents instead

From *OpenvSwitch Acceleration — OVS in DOCA*:

> the data plane is established between the SR-IOV VF and the standard virtio driver in
> the VM, while the control plane is managed on the host by the **vDPA application**

Application, not kernel module. The same page says the DPDK and Kernel DPIFs are kept
mainly for backward compatibility and are not planned to receive new features.

The `dpdkvdpa` port type is documented **only on OVS-DPDK pages** — checked across DOCA
2.7, 2.9, 3.2.0, 3.2.1 and 3.2.3:

```bash
ovs-vsctl add-port br0 vdpa0 -- set Interface vdpa0 type=dpdkvdpa \
  options:vdpa-socket-path=<sock> \
  options:vdpa-accelerator-devargs=<vf pci id> \
  options:dpdk-devargs=<pf pci id>,representor=[id]
```

On BlueField this splits across both sides: Arm bridge carries PF + representor, host
bridge carries the `dpdkvdpa` port and vhost-user socket.

NVIDIA states OVS-DOCA preserves the same interfaces *"(e.g., vdpa, VF passthrough)"* —
but publishes no vDPA configuration on any OVS-DOCA page, and the OVS-DOCA
troubleshooting guide never mentions `dpdkvdpa`.

---

## 12. Current state of our Arm

```
ovs-vswitchd 3.5.0052 / RELEASE 26.07-based-3.3.6
DPDK 26.03.0 / DOCA 3.5.0098
```

| Check | Result |
|---|---|
| `other_config` | `{hw-offload="true"}` — **no `doca-init`** |
| `datapath_type` | `""` on both bridges |
| `dpif/show` | `system@ovs-system` |
| Offload | working — 62% of bytes, 16.6% of packets |

**The Arm is running OVS-Kernel with TC offload, not OVS-DOCA.**

But the vDPA machinery is compiled into the running binary:

```bash
strings $(which ovs-vswitchd) | grep -iE "vdpa"
# dpdkvdpa
# vdpa-accelerator-devargs
# vdpa-socket-path
# vdpa_mlx5
# vdpa_mlx5_pmd_info
```

Testing it needs a `datapath_type=netdev` bridge, which `ovsbr1`/`ovsbr2` are not.

---

## 13. Conclusions

1. **Kernel vDPA cannot be enabled through supported means.** Placeholder shipped on
   Ubuntu and RHEL, across DOCA 2.7, 3.4, 3.5, and the same gate in the last standalone
   MLNX_OFED.
2. **The hardware is not the limitation** — proven by `mlx5_core.vnet.2` with
   `enable_vnet=true`.
3. **BF2 does not change this** — verified on dh2 and in MLNX_OFED 24.10 source.
4. **This is a DOCA packaging decision**, deliberate and consistent with NVIDIA's
   documented architecture.

> **Not established:** that NVIDIA states kernel vDPA is unsupported on BF3. No such
> statement was found — only its absence from documentation, plus the placeholder itself.

---

## 14. Open questions

- Is the placeholder intentional policy or an artifact? Only NVIDIA can answer.
- Does `dpdkvdpa` work on an OVS-**DOCA** bridge, or only the OVS-DPDK datapath that is
  being retired?
- Should our Arm run OVS-DOCA rather than OVS-Kernel, given the blueprint?
- Would a newer kernel flip dh2's build? Plausible, untested, would not transfer to dh5.

---

## 15. Implications for the checklist

The literal wording — `/dev/vhost-vdpa` nodes and a guest over `vhost-vdpa` — cannot be
met with supported packages.

Every alternative delivers the same capability (stock virtio-net guest, hardware
datapath, live-migration friendly) over a **vhost-user socket** instead.

*That is a substitution to be agreed, not assumed.*

---

## References

- [[OpenvSwitch Acceleration — OVS in DOCA](https://networking-docs.nvidia.com/doca/archive/3-2-3/openvswitch-acceleration-ovs-in-doca)](https://networking-docs.nvidia.com/doca/archive/3-2-3/openvswitch-acceleration-ovs-in-doca)
- [[OVS-DPDK Hardware Acceleration](https://networking-docs.nvidia.com/doca/archive/3-2-3/ovs-dpdk-hardware-acceleration)](https://networking-docs.nvidia.com/doca/archive/3-2-3/ovs-dpdk-hardware-acceleration)
- [[OVS-DOCA Hardware Acceleration](https://networking-docs.nvidia.com/doca/archive/3-2-3/ovs-doca-hardware-acceleration)](https://networking-docs.nvidia.com/doca/archive/3-2-3/ovs-doca-hardware-acceleration)
- [[Virtio Acceleration through Hardware vDPA](https://networking-docs.nvidia.com/doca/archive/3-4-0/virtio-acceleration-through-hardware-vdpa)](https://networking-docs.nvidia.com/doca/archive/3-4-0/virtio-acceleration-through-hardware-vdpa)
- [[BlueField Scalable Functions](https://networking-docs.nvidia.com/doca/archive/3-4-0/bluefield-scalable-functions)](https://networking-docs.nvidia.com/doca/archive/3-4-0/bluefield-scalable-functions)
- NVIDIA forum — *Run VM with vDPA interface inside container cause host crash randomly* (BF2 kernel vDPA in use)
- NVIDIA forum — `mlx5_vdpa: disagrees about version of symbol mlx5_db_free` (inbox/OFED ABI mismatch)