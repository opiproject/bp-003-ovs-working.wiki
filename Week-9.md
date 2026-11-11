# Week 9 — New baseline, the bottleneck found, a measurement error corrected

**Period:** 29 Oct – 4 Nov 2026 · **Attach:** single-queue macvtap

## Baseline on the new platform (29 Oct, 5 rounds per mode)

| Datapath | Gbit/s, median (range) | Retransmits per run | Arm CPU |
|---|---|---|---|
| Software (`hw-offload=false`) | 12.53 (12.38–12.62) | ~492k | ~1 core, one core 70–75 % softirq |
| TC offload | 30.72 (30.22–31.15) | ~4k | 0.07–0.17 cores |
| OVS-DOCA | 30.27 (29.81–30.96) | ~5.4k | 1.12–1.16 cores (PMD core always 100 %) |

All test flows offloaded in TC (`dp:tc`, except 2 switch STP frames) and in OVS-DOCA (`dp:doca`). Per-second variation 1–3 % in every run.

## What limits it: the host vhost thread, not the card

- vm2's single vhost thread ran at **98.9 %** on host CPU 22, while vm2's busiest vCPU was 41 % idle. The guest is not the limit and the card is not the limit.
- Retransmits are **real losses**, not spurious: `TcpRetransSegs` +4,067 with DSACK, timeout and reorder counters unchanged. They match `macvtap1/rx_dropped` (95) × ~43 segments per dropped 64 KB GRO block ≈ 4,085.
- Conclusion: through single-queue macvtap the ~30 Gbit/s ceiling is the host, so **TC and OVS-DOCA look equal here because neither reaches its own limit**.

## Correction to Week 4

Week 4 reported "OVS-DOCA +13.5 % over TC". That was wrong: the calculation used iperf3's receiver total (`sum_received`), which was mis-timed in 4 of 9 runs ([esnet/iperf#836](https://github.com/esnet/iperf/issues/836)). Using sender-side totals, the 28 Sep numbers are **TC 28.09 ± 1.34 and OVS-DOCA 28.77 ± 1.25 Gbit/s** — no meaningful difference. Tracked in repo issue #2; all harness numbers now use `end.sum_sent`.

Write-up: `docs/validation/results/2026-10-29/2026-10-29-singlequeue-macvtap.md`.
