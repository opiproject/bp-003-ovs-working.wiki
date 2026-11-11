# Week 10 — Multiqueue macvtap and VF passthrough at line rate

**Period:** 5 – 9 Nov 2026 · **Measured:** 9 Nov

## Platform decision

Permission came to install other host kernels. DOCA 3.5 lists Ubuntu 24.04 with kernels 6.8 and 6.14-HWE, and 26.04 with 7.0; kernel-route live migration of virtio VFs needs **≥ 6.13**. Decision: **keep Ubuntu 22.04.5 / 6.8** for the remaining measurements and revisit the kernel when the second BF3 arrives for live migration.

## Multiqueue macvtap (4 queues, 5 rounds per mode)

| Datapath | Gbit/s, median (range) | vs single queue |
|---|---|---|
| Software | 12.76 (12.22–12.92) | unchanged (Arm-limited) |
| TC | 50.82 (44.68–54.17) | +65 % |
| OVS-DOCA | 55.71 (45.90–58.74) | +84 % |

The single-vhost-thread hypothesis from Week 9 is confirmed. The new limit is again a vhost thread: the 8 streams hash unevenly over 4 queues, so one queue's thread reaches ~99 % while others idle, which also explains the wider spread between runs.

## mlx5 VF passthrough (5 rounds per mode)

One mlx5 VF per host PF, bound to `vfio-pci` and passed to the VM; its representor (`pf0vf0`/`pf1vf0`) added to the Arm bridge. No host software in the data path.

| Datapath | Gbit/s, median (range) |
|---|---|
| Software | 14.05 (13.98–14.30) |
| TC | **93.61** (93.03–94.02) |
| OVS-DOCA | **93.40** (93.30–93.80) |

**This is line rate:** at MTU 1500 a 100 Gbit/s link carries at most ~94.1 Gbit/s of TCP payload. So the host vhost path costs ~40 % of achievable throughput even with multiqueue — the cost that a hardware attach should remove. Bulk TCP can no longer separate TC from OVS-DOCA; Week 11 does.
