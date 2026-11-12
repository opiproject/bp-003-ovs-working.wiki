# Week 12 — Emulation on virtio VFs, and the card taken over by DPF

**Period:** 11 Nov 2026

## Emulation built on VFs

- Firmware (`mlxconfig`, Arm): `VIRTIO_NET_EMULATION_ENABLE=1`, 1 static PF, up to 16 VFs, 18 MSI-X per VF (room for 8 queue pairs), SFs per PF (64 each), then a cold power cycle.
- `virtnet.conf`: static PF on `mlx5_0`, VFs with 4 queue pairs, MTU 1500. Controller v26.07.10 came up active; the host saw the static PF (`1af4:1041`, 16 VFs supported).
- Two virtio VFs created on the static PF, bound to `vfio-pci`, one per VM; their SF representors added to `ovsbr1`.

## Results (13 completed runs)

| Datapath | Gbit/s, median (range) | Runs |
|---|---|---|
| Software | 16.62 (16.49–16.81) | 5 |
| TC | 41.93 (28.91–45.94) | 4 |
| OVS-DOCA | 46.53 (46.25–47.08) | 4 |

**The attach is off the host:** host vhost CPU was 0.0 cores in every run (4-queue macvtap needs
2.7–3.8 cores). The receiving guest's busiest core was only 62–68 % busy, so emulation is not limited
by guest CPU; with ~2 million retransmits per run it is most likely loss-limited (inferred).

Limits that go with these numbers:
1. Both VFs hang off one static PF on port 0, so traffic stays inside one e-switch and never crosses the Arista — not like-for-like with the macvtap and VF results. A fair comparison needs the second BF3.
2. The controller offers send-side TSO but **no receive-side TSO** (`GUEST_TSO4/6` absent), so the receiver handles every segment — the likely reason for the lower throughput (inferred).
3. Retransmits are ~2 million per run, far above macvtap and VFs; not yet diagnosed.
4. Only 4 runs per offloaded mode; the Week 11 tests did not run on emulation.

## Incident: a DPF deployment took over dh5

- **15:54:03 UTC:** a `DPFOperatorConfig` was applied to the k3s cluster running on dh5; DPF's `static-cm-controller-manager` started at 15:54:05.
- **15:54:53 UTC:** 59 s into the 14th emulation run, both host PFs logged mlx5 `Fatal error 3` and the card reset.
- DPF then provisioned the DPU as `dh5-bluefield-3`: installed its own BFB twice (DMS → `bfb-install`), **replaced the card's firmware configuration** (emulation disabled, `NUM_OF_VFS=46`, `PF_TOTAL_SF=0`) and rebooted the dh5 host.
- The 13 runs before the reset completed normally. Logs: `state/crash_20261111` on dh5. The DPF owner has been asked to confirm the reset and whether dh5 should stay under DPF.

## Next

- Settle dh5 ownership with the lab; then one short, like-for-like emulation demo.
- Locate the emulation retransmits; test receive-side TSO if the controller can offer it.
- Commit the new harness and results; update the deck.

Summary of all attach paths: [VM attach paths — results (Nov 2026)](VM-attach-paths-results-Nov-2026).
