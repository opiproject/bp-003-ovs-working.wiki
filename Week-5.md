# Week 5 — Choosing the VM attach path: the emulation proposal

**Period:** 29 Sep – 5 Oct 2026 · **Card:** BF3 on dh5, DPU mode, DOCA 3.5

## Where things stood

After Week 4 the **switching** is offloaded (OVS-DOCA, `dp:doca`, `offloaded:yes`), but the **VM attach** is not: with macvtap, the host CPU (vhost-net) still moves every packet between the VM and the card. Contract item 4 (hardware VM attach) is the open item.

## The three attach options

| Option | How it works | Status on dh5 |
|---|---|---|
| Kernel vDPA | host kernel `mlx5_vdpa` makes a VF speak virtio | blocked: DOCA-Host ships a placeholder `mlx5_vdpa` |
| DPDK HW vDPA | a DPDK app on the host drives the VF (vhost-user) | possible, not the preferred route |
| **DOCA virtio-net emulation** | the BF3 itself presents a virtio-net PCI device; the VM gets it through VFIO and uses the stock `virtio_net` driver | proposed |

## Proposal (1 Oct)

Wrote [Proposal: virtio-net emulation for the VM attach](https://github.com/opiproject/bp-003-ovs-working/wiki/Proposal:-virtio%E2%80%90net-emulation-for-the-VM-attach-(contract-item-4)): emulation closes the attach gap with no host-side driver, because packets are handled by BF3 hardware.

## Test plan prepared

- Expose two **static virtio-net PFs** from the BF3 and pass one to each VM with VFIO.
- Measure what macvtap was measured on (bulk TCP, TC and OVS-DOCA), plus what the attach should change: **host vhost CPU**, and **host kernel CPU per Gbit/s**.
- Keep a rollback path: firmware values and OVS state saved before any change.
