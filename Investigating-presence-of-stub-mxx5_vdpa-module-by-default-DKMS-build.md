# Kernel vDPA on BlueField-3 under DOCA-Host: why `vdpa mgmtdev show` is empty

**Host:** dh5 (Ubuntu 24.04, kernel 6.8.0-86-generic)
**Card:** BlueField-3 integrated ConnectX-7 (`15b3:a2dc`), DPU mode, FW 32.40.1000
**Stack:** DOCA-Host 3.4.0, `mlnx-ofed-kernel-dkms` 26.04.OFED.26.04.0.8.6.1-1

---

## Summary

The checklist item was: vDPA tooling present (`mlx5_vdpa` loaded, `vdpa`/iproute2 working,
`vhost-vdpa` device nodes visible), then a stock virtio-net guest over `vhost-vdpa`.

**Outcome:** the BF3 hardware and firmware *do* support kernel vDPA. The blocker is that
DOCA-Host ships a deliberate placeholder `mlx5_vdpa` module — its own description string
reads `mlx5_vdpa dummy kernel module` — and no supported configure option enables the real
driver. NVIDIA's documented vDPA path for BlueField is DPDK-based, not kernel-based.

---

## 1. Symptom

`mlx5_vdpa` loads without error, but no management device ever appears:

```bash
lsmod | grep mlx5_vdpa
vdpa mgmtdev show          # empty
ls /dev/vhost-vdpa*        # nothing
```

First wrong assumption: that the module had been damaged or replaced by the OFED install.

---

## 2. The auxiliary device was missing — but we looked for the wrong name

Kernel `mlx5_vdpa` binds to an auxiliary device named **`vnet`**, not `vdpa`. Grepping for
"vdpa" under `/sys/bus/auxiliary/devices/` makes a working system look identical to a broken
one. Always list the whole directory:

```bash
ls -l /sys/bus/auxiliary/devices/
ls -l /sys/bus/auxiliary/drivers/
```

At this point only `mlx5_core.eth.*` and `mlx5_core.rdma.*` existed. No `vnet`.

---

## 3. Reading the actual gate in the driver source

The condition that decides whether `mlx5_core` creates the `vnet` auxiliary device is a
single function in the OFED tree:

```bash
sed -n '105,145p' /usr/src/mlnx-ofed-kernel-*/drivers/net/ethernet/mellanox/mlx5/core/dev.c
```

`mlx5_vnet_supported()` has **four** gates, all of which must pass:

| # | Gate | Meaning |
|---|------|---------|
| 1 | `IS_ENABLED(CONFIG_MLX5_VDPA_NET)` | build-time flag |
| 2 | `!mlx5_core_is_pf(dev)` | **must not be a PF** |
| 3 | `general_obj_types & VIRTIO_NET_Q` | firmware capability |
| 4 | VDPA_EMULATION event_mode + `eth_frame_offload_type` | firmware capability |

The `vnet` entry is present in `mlx5_adev_devices[]` with
`.is_supported = &mlx5_vnet_supported`, so the feature is compiled into `mlx5_core`.

**Reading source tells you which conditions exist; only the running system tells you which
are met.** This was the single most useful step and should have been the first one.

---

## 4. Gate 2 was the blocker: kernel vDPA only works on non-PF functions

Upstream `mlx5_vdpa` supports **VFs only** — stated in the driver's original submission.
dh5 had only PFs, so the feature could never appear:

```bash
lspci -nn | grep -i mellanox          # only 0d:00.0 / 0d:00.1
lspci -vvs 0d:00.0 | grep -i "SR-IOV" # SR-IOV capability present -> these are PFs
devlink dev param show                # no enable_vnet on any function
```

The absence of `enable_vnet` is positive evidence, not just a missing entry:
`mlx5_devlink_vnet_params_register()` returns early on `!mlx5_vnet_supported(dev)` before
registering the parameter.

---

## 5. Creating a VF — the hardware does support it

`sriov_totalvfs` read 16, so a VF could be created at runtime with no reboot and no
firmware write:

```bash
cat /sys/class/net/enp13s0f0np0/device/sriov_totalvfs   # 16
echo 1 > /sys/class/net/enp13s0f0np0/device/sriov_numvfs

ls /sys/bus/auxiliary/devices/
# mlx5_core.vnet.2 now present, alongside mlx5_core.eth.2 / rdma.2

devlink dev param show | grep -A3 enable_vnet
# enable_vnet type generic cmode driverinit value true
```

**This proves gates 1, 3 and 4 all pass.** The BF3 firmware advertises the virtio-net queue
and vDPA-emulation capabilities. Kernel vDPA is supported by this hardware.

Teardown: `echo 0 > /sys/class/net/enp13s0f0np0/device/sriov_numvfs`

---

## 6. The real blocker: the shipped module is a placeholder

The auxiliary device now existed but nothing claimed it:

```bash
ls -l /sys/bus/auxiliary/devices/mlx5_core.vnet.2/driver   # does not exist
ls /sys/bus/auxiliary/drivers/ | grep vnet                 # nothing registered
vdpa mgmtdev show                                          # still empty
```

Inspecting the installed module:

```bash
cp /lib/modules/$(uname -r)/updates/dkms/mlx5_vdpa.ko.zst /tmp/ && cd /tmp
zstd -d -f mlx5_vdpa.ko.zst -o stub.ko
modinfo stub.ko
```

```
description:  mlx5_vdpa dummy kernel module
depends:      mlx_compat
signer:       dh5 Secure Boot Module Signature key
```

6370 bytes uncompressed, depends on `mlx_compat` rather than `mlx5_core`, contains no
`vdpa_register_device` or `auxiliary_driver_register` symbols. Locally signed, so it was
built on this host by DKMS — `dpkg -S` finds no owning package, as expected for
`updates/dkms/`.

`vdpa.ko` and `vhost_vdpa.ko` are both present and real from the stock kernel:
`mlx5_vdpa` is the only stubbed link in the chain.

---

## 7. Why a rebuild does not help

`/etc/infiniband/info` records the installed build's configure options as `--all`.
The shipped source tree is unconfigured (no `compat/config.h`), so we copied it and ran
configure ourselves:

```bash
cp -a /usr/src/mlnx-ofed-kernel-26.04.OFED.26.04.0.8.6.1-1 /tmp/ofedsrc
cd /tmp/ofedsrc
./configure --all --kernel-version=$(uname -r) > /tmp/conf_all.log 2>&1 &
tail -f /tmp/conf_all.log          # ~10 minutes

grep -i -c vdpa /tmp/conf_all.log   # 0
grep -rn "MLX5_VDPA" compat/config.h configure.mk.kernel include/generated/autoconf.h
                                    # nothing
./configure --help | grep -i vdpa   # no vdpa option exists
```

`vdpa_main.c` compiles with its body gated on `CONFIG_MLX5_VDPA_NET`, which configure never
defines — producing the placeholder module. **No rebuild with supported options changes
this.**

---

## 8. Checking the DPU Arm side

The Arm runs its own OS and its own DOCA packages, so it was checked separately:

```bash
modinfo mlx5_vdpa            # ERROR: Module mlx5_vdpa not found
ls /sys/bus/auxiliary/devices/
# mlx5_core.eth-rep.0/.1, mlx5_core.rdma-rep.0/.1, mlx5_core.sf.2/.3 — no vnet
vdpa mgmtdev show            # empty
```

The Arm does not ship `mlx5_vdpa` at all. Its representors (`eth-rep`, `rdma-rep`) confirm
it owns the e-switch, which is also why the host returns *Operation not supported* for
`devlink dev eswitch show`.

---

## 9. Is it distro- or version-specific? No

DOCA-Host for Ubuntu ships only `mlnx-ofed-kernel-dkms` — there is no prebuilt module
package to install instead:

```bash
apt list -a mlnx-ofed-kernel-dkms mlnx-ofed-kernel-modules
```

Extracting the **RHEL 9** package for the newer DOCA 3.5.0 (no install, just inspection):

```bash
wget https://www.mellanox.com/downloads/DOCA/DOCA_v3.5.0/host/doca-host-3.5.0-082000_26.07_rhel9.x86_64.rpm
rpm2cpio doca-host-3.5.0-*.rpm | cpio -idmv
rpm2cpio usr/share/doca-host-3.5.0/repo/Packages/mlnx-ofa_kernel-source-*.rpm | cpio -idmv
find . -name "*vdpa*"
```

```
source/drivers/vdpa/mlx5/mlx5_vdpa_dummy.c     <-- explicit dummy source
source/drivers/vdpa/mlx5/vdpa_main.c           <-- the real driver
source/dkms.conf:60: mlx5_vdpa) ! mlnx_ofed_is_conf_set CONFIG_MLX5_VDPA_NET;;
```

RHEL also ships DKMS source, with a dummy implementation maintained alongside the real one
and gated on the same undefined symbol. This is deliberate and current, not a build accident
or a per-distro quirk.

---

## 10. Conclusions

- **Hardware/firmware:** kernel vDPA is supported — proven by `mlx5_core.vnet.2` and
  `enable_vnet=true` on a VF.
- **Packaging:** DOCA-Host ships a placeholder `mlx5_vdpa` on both Ubuntu and RHEL, and no
  supported configure option builds the real driver.
- **Not established:** that NVIDIA states kernel vDPA is unsupported on BF3. No such
  statement was found — only its absence from the documentation and the placeholder itself.
- **Documented alternative:** NVIDIA's *Virtio Acceleration through Hardware vDPA* uses the
  DPDK vDPA application on an mlx5 VF with a vhost-user socket and `virtio-net-pci` in the
  guest. The guest still runs stock virtio-net with the datapath in hardware, but attaches to
  a vhost-user socket rather than `/dev/vhost-vdpa-N` — so the literal checklist wording is
  not met. It also requires switchdev mode, which on this box lives on the Arm.

## 11. Lessons

1. Read the gating function before theorising. `mlx5_vnet_supported()` answered in one read
   what several days of indirect inference did not.
2. An absent feature on a PF is not an absent feature. Check the right *kind* of function.
3. `modinfo` on the actual `.ko` beats reasoning about build systems — the module said
   "dummy" in plain text.
4. Distinguish "no supported path enables this" from "this is unsupported". Only the first
   was demonstrated.

## References

- [Virtio Acceleration through Hardware vDPA](https://networking-docs.nvidia.com/doca/archive/3-4-0/virtio-acceleration-through-hardware-vdpa)
- [OVS-Kernel Hardware Acceleration](https://networking-docs.nvidia.com/doca/archive/3-2-3/ovs-kernel-hardware-acceleration)
- [BlueField Scalable Functions](https://networking-docs.nvidia.com/doca/archive/3-4-0/bluefield-scalable-functions)