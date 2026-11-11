# Week 4 — DOCA 3.5, OVS-DOCA offload proven, first results merged

> **Correction (Nov 2026):** the "+13.5 % OVS-DOCA over TC" result below is wrong. It used iperf3 receiver totals, which were mis-timed in 4 of 9 runs. Sender-side totals give TC 28.09 ± 1.34 and OVS-DOCA 28.77 ± 1.25 Gbit/s, i.e. no meaningful difference. See [Week 9](Week-9).

**Period:** 14–28 Sep 2026 · **Card:** BF3 on dh5, DPU mode

## Environment changes

- **OOB fixed:** Mircea moved the BF3 OOB cable to switch port 36; `oob_net0` now gets a DHCP lease. The Week 2 blocker is closed.
- **DOCA 3.5 on both sides:** host (DOCA-Host 3.5, OFED 26.07, kernel 6.8.0-139) and DPU (BFB reimaged). The host/DPU version skew is gone.

## vDPA: stub confirmed on DOCA 3.5

- `mlx5_vdpa` is still the placeholder module on DOCA 3.5.
- The OFED 26.07 source shows why: `drivers/vdpa/mlx5/vdpa_main.c` *is* the stub (`MODULE_DESCRIPTION("mlx5_vdpa dummy kernel module")`, no `#if` guards), and the Makefile builds it unconditionally. The real driver sources aren't shipped. No build option or reboot changes this.
- **Direction:** the kernel path (the original plan in the JD and contract) was demoted by the sponsor on 9 Sep. Phase 1a attach is now **DPDK HW vDPA + vhost-user** on a host VF ([`vdpa-hw-attach.md`](https://github.com/opiproject/bp-003-ovs-working/blob/main/docs/troubleshooting/vdpa-hw-attach.md)).
- Deep dive: [Kernel vDPA on BlueField under DOCA-Host](https://github.com/opiproject/bp-003-ovs-working/wiki/Kernel-vDPA-on-BlueField-under-DOCA%E2%80%90Host:-why-it-cannot-be-enabled)

## Offload benchmark on DOCA 3.5

Rebuilt the harness (`artifacts/scripts/offload-bench/`): two VMs on macvtap, one per host PF, with traffic crossing the BF3 e-switch and the wire. The Arm OVS was switched between three datapaths.

| Datapath | Gbit/s | Retransmits | Arm `%soft` | Flows offloaded |
|----------|--------|-------------|-------------|-----------------|
| Software (`hw-offload=false`) | 5.50 | 305,868 | 1.23 | 0/6 |
| TC offload (3 rounds) | 25.33 ± 1.11 | 0–1 | 0.00 | all data flows |
| **OVS-DOCA** (3 rounds) | **28.76 ± 1.25** | 0 | 0.00 | all, `dp:doca` |

- **OVS-DOCA beat TC in all 3 paired rounds** (+13.5 % mean). It keeps ~1 Arm core busy for PMD polling, whether or not traffic flows.
- **Contract status:** items 1, 2, 5 pass; 3 partial; **4 (HW vDPA attach) not met**, because the guests are on macvtap.
- The 2 non-offloaded flows in TC runs are switch STP frames (`01:80:c2:00:00:00`), dropped by design.

Full write-ups: [offload proof](https://github.com/opiproject/bp-003-ovs-working/blob/main/docs/validation/results/2026-09-28-offload-proof.md) · [datapath comparison](https://github.com/opiproject/bp-003-ovs-working/blob/main/docs/validation/results/2026-09-28-datapath-comparison.md) · [results index](https://github.com/opiproject/bp-003-ovs-working/blob/main/docs/validation/results/RESULTS.md) (PR #1)

## Issues hit

- **Leaving OVS-DOCA crashed `ovs-vswitchd`:** removing `doca-init` with `netdev` bridges still present → `assertion handles failed in conntrack_offload_config()` on restart. OVS on the Arm was down ~30 min until I rebuilt the original kernel bridges. The harness now restores a DB snapshot instead.
- `/etc/openvswitch/conf.db` is a **symlink** on this BFB, so `cp -a` backups are empty links.
- **Leftover `netdev` taps** (`ovsbr1`/`ovsbr2`) block kernel OVS bridge ports until deleted.

## Coordination

- dh5 is due for a reinstall (Aditya, Task 7) and an OpenShift install (Anssi). Results are backed up and now in the repo.
- A possible DPU move to DOCA 3.2 for F5 would need these runs repeated.

## Next

1. **DPDK HW vDPA attach** (contract item 4), then rerun the benchmark against it, adding host CPU.
2. Fill `docs/bom.md` from the collected version pins.
3. Live migration stays deferred (single BF3).

## Note: rebuilding after a dh5 / BF3 reinstall

dh5 is shared and may be reinstalled or reflashed. The repo covers the **test layer** (`artifacts/scripts/offload-bench/`, versions in `docs/validation/results/2026-09-28/env/`), but these base steps are **not written down yet**:

1. **Host DOCA-Host:** `doca-all` profile, DOCA 3.5 (installed by Mircea; steps not recorded).
2. **BF3 image:** which BFB, and how it was flashed (rshim from the host).
3. **OVS bridges:** the scripts expect `ovsbr1` (`p0, pf0hpf, en3f0pf0sf0`) and `ovsbr2` (`p1, pf1hpf, en3f1pf1sf0`) to exist. NVIDIA's default BFB creates them; a DPF/F5-provisioned image may not.
4. **Access:** Arm password/SSH key, OOB or tmfifo route, dh5 root key authorised on the Arm.
5. **Interface names:** host PF names can change after a reinstall. Use `PF0=`/`PF1=` with `opi_host_vms.sh`.

Order after a clean install: DOCA-Host → BFB → bridges → access → `opi_arm_prep.sh` → `opi_host_vms.sh setup` → `opi_bench.sh`.
Coordinate BF3 time and any DOCA version change with other users on the shared thread first.
