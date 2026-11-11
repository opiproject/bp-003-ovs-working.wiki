# Week 8 — Benchmark environment and harness rebuilt

**Period:** 21 – 28 Oct 2026 · **Host:** dh5 · **Card:** BF3 on dh5, DOCA 3.5

## OVS mode switching made safe

On this BFB, stopping `openvswitch-switch` leaves `ovs-vswitchd` and `ovsdb-server` running, so restoring the OVS database after OVS-DOCA mode wrote under live daemons. `opi_arm_mode.sh` now stops both daemons by name, refuses to continue if they still run, and restores with `cp`.

## VMs rebuilt for repeatable numbers

- Two Ubuntu 24.04 VMs, 4 vCPUs each, **pinned to NUMA node 0** (the card's node), memory strict on node 0, emulator threads pinned; iperf3 3.16, netperf, sysstat.
- vm1 on host PF0 (`enp13s0f0np0`), vm2 on PF1 (`enp13s0f1np1`), both via macvtap; traffic goes p0 → Arista → p1.

## New harness

`lib.sh`, `bench_bulk.sh` and `summarize.py`:
- drop/error counters at **every hop** (guests, macvtap, host PFs, Arm ports, offload stats) before and after each run;
- per-core CPU on host, guests and Arm, and per-thread host CPU (to see vhost threads);
- a mid-run flow dump and datapath stats as offload proof;
- paired rounds with alternating mode order, and **sender-side** throughput.

State of dh5 and the BF3 captured on 28 Oct (`~/state/`).
