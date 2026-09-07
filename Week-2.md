# Week 2 — OOB Management Failure (ticket raised) + Three-Level Offload Benchmark

Two parallel threads this week: an infrastructure fault that had to be escalated, and the
core benchmark work, which was not blocked by it.

---

## Part A — `oob_net0` gets no DHCP (escalated)

### Symptom

The BF3's out-of-band management interface never obtains an address. `tcpdump` on
`oob_net0` shows **two independent clients** broadcasting DHCP Discovers from `0.0.0.0`
with **zero Offers returned**:

| Client | MAC | Vendor-Class |
|---|---|---|
| DPU OS | `9c:63:c0:e4:b7:f4` | NVIDIA / BF / OOB |
| DPU BMC (`dpu-bmc`) | `9c:63:c0:e4:b7:f5` | NVIDIA / BF / BMC |


### Conclusion 

Fault is upstream of the DPU — the switch port serving `oob_net0` is not in the
management VLAN, or lands on an unconfigured segment. Raised with Mircea, who escalated
to the facility. Ticket opened for physical/VLAN verification.

The clients' own DHCP `secs` counters: **93** on the OS interface and **33,467 (~9.3 h)**
on the BMC. Roughly 10 capture attempts were taken (not 3–4) specifically to rule out a
transient.

> Framing note: sourcing from `0.0.0.0` is normal DHCP behaviour and is **not** the
> symptom. The symptom is that neither client ever *leaves* `0.0.0.0`.

**Ask to the network team:** put the DPU's switch port in the same VLAN as `dh5`'s host
OOB port. MACs to match are the two listed above.

**Temporary fallback if slow:** route management over the data plane (`172.16.x.x`).
Noted explicitly as temporary — it collapses the mgmt/data separation.

### Recovery path found (removes the dependency)

`rshim` on host `dh5` provides an out-of-band route to the BF3 that does **not** depend on
the DPU's OS or its network:

- `/dev/rshim0/console` — Arm serial console (login verified end-to-end after resetting
  the `ubuntu` password)
- `/dev/rshim0/boot` — BFB reflash
- `/dev/rshim0/misc` — `DEV_NAME pcie-0000:0d:00.2`, `BOOT_MODE 1/emmc`, `SW_RESET`

> Only one process may hold the console. Exit `screen` with **Ctrl+A K** (kill, releases
> it), not Ctrl+A D (detach, keeps it held).

This means the firmware/vDPA work in Week 3 was **not** gated on the VLAN fix.

---

## Part B — Three-level benchmark (VM traffic across three pathways)

### Design

Three levels, chosen so that **no firmware change is required**:

| Level | Pathway |
|---|---|
| **L1** | Host x86 software forwarding |
| **L2** | DPU Arm kernel datapath, `hw-offload=false` |
| **L3** | eSwitch hardware offload, `hw-offload=true` |

**Topology:** two KVM guests on `dh5`, one per BlueField PF
(`enp13s0f0np0` / `enp13s0f1np1`) via macvtap, hairpinned through the external switch so
traffic transits the eSwitch and never terminates on the Arm. Datapath on the BF3 is the
kernel one (`system@ovs-system`, no `dpdk-init`), so Arm `%CPU` via `mpstat` is a valid
metric. Setup/teardown scripts (`opi_setup_vms.sh`, `opi_teardown_vms.sh`) with
rollback-on-error; all artifacts confined to `/opt/opi_experiment`.

### Results — run 2 (60 s × 8 streams)

| Level | Throughput | CPU | TCP retransmits |
|---|---|---|---|
| L1 host software | 29.09 Gbit/s | 8.09 % host | — |
| L2 Arm kernel datapath | 17.88 Gbit/s | 4.95 % Arm | **41,246** |
| L3 eSwitch offload | 21.54 Gbit/s | **0.29 %** Arm | **1** |

### Results — run 3, offload validation (60 s × 8 streams)

| Level | Throughput | CPU | Retransmits | Flows offloaded |
|---|---|---|---|---|
| L2 | 20.83 Gbit/s | 5.42 % Arm | 27,604 | 0 / 4 (`dp:ovs`) |
| L3 | 22.67 Gbit/s | 0.29 % Arm | **0** | **4 / 4** (`offloaded:yes, dp:tc`) |

`mpstat %soft` (softirq — where kernel packet processing lands) went **4.49 → 0.00**.
`dpif/show` reported 100 % offloaded packets and bytes on both bridges.

### Verdict

**Phase-4 "definition of offload validated" is satisfied.** More throughput for roughly
two orders of magnitude less Arm CPU, with retransmits collapsing to zero.

### Caveats — quote these alongside the numbers

- L1 runs over `virbr0` and never touches a wire, so its throughput is **not** directly
  comparable to L2/L3.
- L2's Arm CPU can read *lower* than expected because it is **dropping packets** under
  load. The CPU ratio alone understates the effect — always quote it with the retransmit
  count.

### Method fixes learned

- `dpctl/dump-flows` needs **`-m`** or the offload annotation is omitted entirely.
- Grepping flow dumps for test IPs (`10.99.0.x`) never matches — `ovsbr1`/`ovsbr2`
  forward at L2, so OVS wildcards the IP fields out of the megaflow. Grep for
  `offloaded:yes` or the port/MAC instead.
- Sample flows **mid-run**; they age out before a post-run dump.
- Harness now emits one consolidated `REPORT.md` per run under
  `/opt/opi_experiment/metrics/run_<ts>/`.

---

## Changes made to shared hardware

| Change | Reason |
|---|---|
| `/etc/sudoers.d/opi-benchmark` NOPASSWD drop-in | scoped to `ovs-vsctl`, `ovs-appctl`, `systemctl restart openvswitch` |
| Two KVM guests + macvtap interfaces on `dh5` | benchmark topology |
| `ubuntu` password reset on BF3 | console login was untestable otherwise |

---

## Known issues carried forward

- BF3 clock reads **2024** (no NTP on the image) — Arm-side timestamps in artifacts are wrong.
- `PF_TOTAL_SF` is 32 running but **0 for next boot** — the SF config behind these
  results exists only in running state and must be made persistent before any reset.
- Live migration needs a **second BF3 host**; `dh5` alone cannot provide it. A second BF3
  has been ordered (2–3 weeks).
- Shared-environment email thread opened — several mentees now work on the same BF3/`dh5`.