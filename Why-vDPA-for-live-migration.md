# Why vDPA matters for live migration, and where emulation falls short

**Status:** analysis, Nov 2026 · **Card:** BF3 on dh5, DPU mode · **Related:** [Proposal: kernel vDPA for live migration](Proposal-kernel-vDPA-for-live-migration), [VM attach paths — results](VM-attach-paths-results-Nov-2026)

## The short version

- **Emulation works and stays the contract-item-4 deliverable:** the VM attach is off the host (vhost 0.0 cores).
- **But it is not the right base for live migration:** throughput is low, the setup is rigid (firmware + power cycle), and its migration route needs a newer kernel and identical cards on both ends.
- **Kernel vDPA is the better live-migration path:** QEMU owns the VM's device, so migration is handled by QEMU, devices are created at runtime, and migration even works across vendors.
- **The only blocker on dh5 is DOCA-Host's placeholder `mlx5_vdpa`**, not the kernel and not the card.

## Where emulation falls short

### 1. Throughput is low

| Attach path (TC mode, Gbit/s, median) | Gbit/s | Host vhost cores |
|---|---|---|
| mlx5 VF passthrough | 93.6 (line rate) | 0.0 |
| macvtap, 4 queues | 50.8 | 2.7–3.8 |
| **Emulation on virtio VFs (11 Nov)** | **41.9** (OVS-DOCA 46.5) | 0.0 |
| Emulation on static PFs (7 Oct) | 24.9 (OVS-DOCA 19.3) | 0.0 |

- Emulation reaches about **half of what the same card does through a VF**, and is below even multiqueue macvtap.
- **No receive-side TSO:** the emulation controller offers send-side TSO but not `GUEST_TSO4/6`, so the receiving guest handles every segment. On 7 Oct the receiver processed 30–40× more packets than with macvtap.
- **Heavy packet loss:** ~2 million retransmits per run, against a few thousand for macvtap.
- **Not CPU-bound:** the receiving guest's busiest core was only 62–68 % busy (92–97 % through VFs), so the limit is most likely loss in the emulation path (inferred, not yet located).
- Caveat: the emulation runs stayed inside one e-switch while the others crossed the Arista, so the comparison is not perfectly like-for-like.

### 2. The setup is rigid

- Emulated PFs and VFs are fixed by **firmware settings (`mlxconfig`) that need a cold power cycle** of the whole server. That needs a lab slot every time.
- The device count and MSI-X/queue budget are decided at boot; changing them means another power cycle.
- Firmware state is fragile on shared hardware: on 11 Nov a DPF deployment re-provisioned the card and **wiped the emulation settings** in minutes.

### 3. Its live-migration route is narrow

- Uses the kernel's `virtio-vfio-pci` driver with the VF-to-PF admin queue: needs **host kernel ≥ 6.13** (dh5 runs 6.8), **VFs only**, and `virtio_spec_admin_lm=1` in the controller config.
- The VM holds the card's device directly, so **both hosts need the same device**: same card, firmware and DOCA version. No cross-vendor migration.
- The device's internal state has to be saved and restored by the card itself.

## Why vDPA is the better live-migration path

### How it works

- The host's `mlx5_vdpa` driver turns a VF (or SF) into a **vDPA device**; the card's hardware runs the packet queues.
- The VM sees an ordinary **QEMU virtio-net device** backed by `/dev/vhost-vdpa-N`; the guest uses the stock `virtio_net` driver.
- Host CPU stays free in steady state, as with emulation.

### What it gives live migration

- **QEMU owns the device state:** during migration QEMU switches the queues to a **shadow virtqueue** in software, tracks which memory changed, and switches back to hardware on the destination.
- **Cross-vendor migration:** NVIDIA, Red Hat and others have demonstrated migrating a VM between different vendors' vDPA devices.
- **Devices on demand:** `vdpa dev add` creates a device at runtime on a VF or SF — no firmware change, no power cycle.
- **Low downtime:** 2024 upstream work cut `mlx5_vdpa` suspend from 37 ms to 2.5 ms and pre-creates hardware queues to shorten migration.
- **It is the blueprint's original goal**, and the route Josh pointed to: the work exists upstream (NVIDIA + Red Hat); the task is to make it repeatable here.

### Actively maintained, not deprecated

- `drivers/vdpa/mlx5` is in the mainline kernel, maintained by NVIDIA, with fixes from NVIDIA, Red Hat and Oracle through 2025 and into 2026.
- What is being retired is **MLNX_OFED** (NVIDIA's old separate driver package, replaced by DOCA-OFED) — not the in-kernel mlx5 drivers.

## What blocks it on dh5, and the next step

- **Blocker:** DOCA-Host installs a **placeholder** `mlx5_vdpa` (`"mlx5_vdpa dummy kernel module"`) in place of the real one, so nothing binds to the VF.
- **Next step (short, needs a lab slot):** boot dh5's existing **5.15 kernel**, which has no DOCA modules, so the in-kernel `mlx5_core` + `mlx5_vdpa` load; create one vDPA device on a VF, attach it to a VM, run one short test per Arm mode, then boot back to 6.8 + DOCA-Host. The BF3 side stays unchanged.
- **Questions for the maintainers** (via Sridhar, as Josh suggested): does `mlx5_vdpa` work on a BF3 **in DPU mode**; will DOCA-Host ship a real `mlx5_vdpa`; which kernel/QEMU versions for vDPA live migration.
- **Still to measure:** vDPA throughput on this card. It is expected to sit much closer to VF passthrough than emulation does, but that is not measured yet.

## Sources

- Results on dh5: [VM attach paths — results (Nov 2026)](VM-attach-paths-results-Nov-2026), [Week 6](Week-6), [Week 12](Week-12)
- [vdpa/mlx5 live migration RFC (2022)](https://patchew.org/linux/20220620130614.19679-1-elic@nvidia.com/)
- [vdpa/mlx5: parallelize device suspend/resume (2024)](https://lkml.iu.edu/hypermail/linux/kernel/2408.2/00436.html)
- [NetDevConf 0x18: vDPA live migration downtime optimizations](https://netdevconf.org/0x18/docs/netdev-0x18-paper11-talk-slides/vDPA%20Live%20Migration%20Downtime%20improvements%20for%20net%20devices.pdf)
- [KVM Forum 2023: vDPA-net live migration with shadow virtqueue](https://kvm-forum.qemu.org/2023/vDPA_sw_lm_-_KVM2023_6Ix6R5i.pdf)
- [NVIDIA: MLNX_OFED transitioned into DOCA-OFED](https://docs.nvidia.com/networking/category/winof2)
- [NVIDIA Linux Kernel Upstream Release Notes v6.13: virtio-net VF live migration](https://docs.nvidia.com/networking/display/kernelupstreamv613/changes+and+new+features)
