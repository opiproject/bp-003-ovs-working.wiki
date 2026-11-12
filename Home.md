Welcome to the bp-003-ovs-working wiki!

# BP-003 — OVS-DOCA offload on NVIDIA BlueField-3

OPI LFX mentorship project. Validating full datapath offload on a
BlueField-3 DPU (lab host `dh5`), with a hardware VM attach path
(DOCA virtio-net emulation) under KVM.

Work is logged week-wise to track progress.

## Weekly updates

- [Week 1](Week-1) — environment setup, DPU access path
- [Week 2](Week-2) — OOB management fault (escalated), three-level offload benchmark
- [Week 3](Week-3) — vDPA investigation, VF breakthrough, packaging blocker
- [Week 4](Week-4) — DOCA 3.5, OVS-DOCA offload proven, first results merged
- [Week 5](Week-5) — choosing the VM attach path: the emulation proposal
- [Week 6](Week-6) — emulation chosen, first emulation test
- [Week 7](Week-7) — dh5 reinstalled, DOCA-Host rebuilt
- [Week 8](Week-8) — benchmark environment and harness rebuilt
- [Week 9](Week-9) — new baseline, vhost bottleneck found, +13.5 % claim corrected
- [Week 10](Week-10) — multiqueue macvtap, VF passthrough at line rate
- [Week 11](Week-11) — beyond bulk TCP: CPU, latency, connections, packet rate
- [Week 12](Week-12) — emulation on virtio VFs, card taken over by DPF

## Results

- [VM attach paths — results (Nov 2026)](VM-attach-paths-results-Nov-2026)

## Deep dives

- [Investigating stub mlx5_vdpa](Investigating-stub-mlx5_vdpa)
- [Kernel vDPA on BlueField under DOCA Host](https://github.com/opiproject/bp-003-ovs-working/wiki/Kernel-vDPA-on-BlueField-under-DOCA%E2%80%90Host:-why-it-cannot-be-enabled)
- [Why vDPA matters for live migration, and where emulation falls short](Why-vDPA-for-live-migration)
- [Proposal: kernel vDPA on BlueField-3 as the live-migration attach path](Proposal-kernel-vDPA-for-live-migration)
- [Proposal: virtio‐net emulation for the VM attach contract item 4](https://github.com/opiproject/bp-003-ovs-working/wiki/Proposal:-virtio%E2%80%90net-emulation-for-the-VM-attach-(contract-item-4))

## Hardware

BlueField-3 B3220 on `dh5` · host Ubuntu 22.04.5, kernel 6.8.0-138 (HWE), DOCA-Host 3.5 · BF3 BFB 3.5.0-89 (Ubuntu 24.04, OVS 3.5.0052) until 11 Nov, now provisioned by DPF
