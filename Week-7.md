# Week 7 — dh5 reinstalled, DOCA-Host rebuilt

**Period:** 13 – 20 Oct 2026 · **Host:** dh5 (reinstalled by the lab) · **Card:** BF3, not reflashed

## What changed on dh5

- The lab reinstalled dh5 with **Ubuntu 22.04.5**. Booted kernel: **6.8.0-138-generic (HWE)**.
- **DOCA-Host 3.5** (`doca-all`) reinstalled; `mlx5_core` 2607.0.100 loads from `updates/dkms`.
- The BF3 kept its image (BFB `bf-bundle-3.5.0-89_26.07_ubuntu-24.04_64k_prod`, OVS 3.5.0052).
- **Lost:** the raw data of the Week 6 emulation test lived only on dh5. Rule from now on: raw data goes into the repo.

## Problems solved during the rebuild

| Problem | Cause | Fix |
|---|---|---|
| DOCA DKMS build fails on kernel 5.15.0-198 | `en_rx.c:2722: implicit declaration of 'xdp_buff_is_frag_pfmemalloc'` | 5.15 kept only as a GRUB fallback, its headers removed so DKMS skips it |
| Every DKMS build fails on 6.8 HWE | the HWE kernel is built with gcc-12 | installed `gcc-12` |
| DOCA packages left unconfigured | DKMS builds for every installed kernel that has headers; one failure blocks the packages | resolved by the two fixes above; `doca-all`, `doca-ofed`, `mlnx-ofed-kernel-dkms` all installed |

## Host facts recorded for the benchmark

- 2 × Xeon Gold 6526Y, 2 NUMA nodes; **the BF3 is on NUMA node 0** (even CPUs 0–62).
- IOMMU on (234 groups), QEMU 6.2, libvirt; CPU governor set to `performance` for benchmark sessions.
