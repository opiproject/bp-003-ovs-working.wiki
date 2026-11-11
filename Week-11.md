# Week 11 — Beyond bulk TCP: CPU, latency, connections, packet rate

**Period:** 9 – 10 Nov 2026 · **Attach:** mlx5 VFs · 3 rounds per mode

New suite (`bench_suite.sh`, `summarize_suite.py`, `pg_guest.sh`), same counters and CPU sampling as the bulk harness.

| Test | TC | OVS-DOCA | Software |
|---|---|---|---|
| Arm cores at a fixed 10 Gbit/s | 0.13 | 1.15 | 0.64 |
| Host kernel cores at 10 Gbit/s | 0.06 | 0.08 | 2.66 |
| Latency idle, p50 / p99 (µs) | 23 / 30 | 22 / 29 | 47 / 58 |
| Latency under 10 Gbit/s, p99 (µs) | 135 | 124 | ~201,000 |
| New TCP connections per second | 10,978 | 11,062 | 5,225 |
| Packets received per second (64 B) | 3.82 M | 3.82 M | 0.75 M |

## Reading

- **TC and OVS-DOCA are equal** on throughput, connection rate and idle latency. OVS-DOCA is slightly better on loaded p99 (ranges 124–126 against 130–137 µs) and always spends ~1 Arm core polling; TC costs the Arm almost nothing.
- **Software forwarding** saturates at ~0.75 Mpps on the Arm and collapses under load (p99 ~201 ms, 380 transactions/s).

## Limits of these numbers

- The 3.4–3.8 Mpps receive figure is the receiving guest's limit, not the card's (the sender reached line rate at 512 and 1500 bytes).
- Connections match on MAC only, so the connection rate measures the guest TCP stack, not per-connection flow setup; a conntrack test is still to do.
- Sender CPU in the fixed-rate test is inflated by iperf3 3.16's `-b` pacing (vm1 at 4 busy cores at any rate); host, receiver and Arm CPU are valid. Next time: pace with `--fq-rate`.
