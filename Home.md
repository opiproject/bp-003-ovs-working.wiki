Welcome to the bp-003-ovs-working wiki!

# BP-003 — OVS-DOCA offload on NVIDIA BlueField-3

OPI LFX mentorship project. Validating full datapath offload on a
BlueField-3 DPU (lab host `dh5`), with vDPA-backed VM networking under
KVM / OpenShift Virtualization.

Work is logged week-wise to track progress.

## Weekly updates

- [Week 1](Week-1) — environment setup, DPU access path
- [Week 2](Week-2) — OOB management fault (escalated), three-level offload benchmark
- [Week 3](Week-3) — vDPA investigation, VF breakthrough, packaging blocker
- [Week 4](Week-4) — DOCA 3.5, OVS-DOCA offload proven, first results merged

## Deep dives

- [Investigating stub mlx5_vdpa](Investigating-stub-mlx5_vdpa)
- [Kernel vDPA on BlueField under DOCA Host](https://github.com/opiproject/bp-003-ovs-working/wiki/Kernel-vDPA-on-BlueField-under-DOCA%E2%80%90Host:-why-it-cannot-be-enabled)
- [Proposal: virtio‐net emulation for the VM attach contract item 4](https://github.com/opiproject/bp-003-ovs-working/wiki/Proposal:-virtio%E2%80%90net-emulation-for-the-VM-attach-(contract-item-4))

## Hardware

BlueField-3 on `dh5` · DOCA 2.6.0 (DPU) / 3.4.0 (host) · Ubuntu 22.04 aarch64