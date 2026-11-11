# Week 6 — Emulation chosen, first emulation test

**Period:** 6 – 12 Oct 2026 · **Card:** BF3 on dh5, DPU mode, DOCA 3.5

## Direction (7 Oct)

- **Mentor decision:** the VM attach path is **DOCA virtio-net emulation**. DPDK HW vDPA is not preferred; kernel vDPA stays blocked.
- Contract item 4 still names DPDK HW vDPA; rewording it to emulation is a sponsor decision (open).

## First emulation test (7–8 Oct)

Two static virtio-net PFs from the BF3, each passed to a VM with VFIO.

| | macvtap (reference) | Emulation, TC | Emulation, OVS-DOCA |
|---|---|---|---|
| Gbit/s | ~28 | 24.89 | 19.34 |
| Host vhost CPU | busy | **0.00 cores** | **0.00 cores** |
| Host kernel CPU per Gbit/s | baseline | −52 to −54 % | −52 to −54 % |

- **The attach is offloaded:** the host no longer runs a vhost thread for this traffic.
- **Throughput was lower**, and the receiving guest handled 30–40× more packets: the emulated device offered no receive-side TSO, and the static PF MTU stayed at 1500 (`virtnet modify` cannot change a static PF's MTU).
- **Not like-for-like:** both emulated PFs' representors sat on `ovsbr1`, so emulation traffic stayed inside the e-switch, while macvtap traffic crossed the Arista.
- Write-up: [`2026-10-07-virtio-net-emulation.md`](https://github.com/opiproject/bp-003-ovs-working/blob/main/docs/validation/results/2026-10-07-virtio-net-emulation.md). The raw data was later lost in the dh5 reinstall (Week 7); only the tables remain.

## Rollback (8 Oct) and a lesson

- Rolled the card back to its pre-test state on 8 Oct.
- During the rollback, Arm restore commands were run once on **dh5 instead of the Arm** by mistake. No lasting damage, but every destructive step now checks the hostname first.

## Next

Rebuild a reproducible benchmark that also records host CPU, then retest emulation built on **VFs** (both live-migration routes need VFs).
