# BF3 out-of-band management — no DHCP, no L2 reachability

**Status:** open · needs a physical cable trace at the rack
**Component:** BF3 `oob_net0` + BF3 BMC, on host `dh5`
**Impact on deliverables:** none — BF3 is reachable over rshim/tmfifo through `dh5`

> **In one line:** the BF3's management cable has a live link, but neither switch has ever
> heard from it — so it is plugged into something that is neither the ToR nor the A100G.

---

## Symptom

Two clients broadcast DHCP Discovers forever, get no Offers:

| Client | MAC | `secs` reached |
|---|---|---|
| BF3 Arm OOB | `9c:63:c0:e4:b7:f4` | 93 |
| BF3 BMC | `9c:63:c0:e4:b7:f5` | 33,467 (~9.3 h) |

---

## Topology

```mermaid
flowchart TB
    subgraph MGMT[" Management network — 172.22.0.0/16 "]
        direction TB
        DHCP1["DHCP #1<br/>serves 172.22.x"]
        TOR["ToR switch"]
        DHCP1 --- TOR
    end

    subgraph AS[" A100G switch — data plane "]
        direction TB
        DHCP2["DHCP #2<br/>172.16.3.1<br/>a0:88:c2:c6:0e:5f"]
        E9["Et9/1"]
        E10["Et10/1"]
        E301["Et30/1 — unconnected"]
    end

    subgraph HOST[" Host dh5 — 172.22.222.14 "]
        direction TB
        ENO["eno12399np0"]
        RSHIM["rshim / tmfifo"]
    end

    subgraph CARD[" BlueField-3 "]
        direction TB
        ARM["Arm side<br/>192.168.100.2"]
        SF0["enp3s0f0s0<br/>172.16.3.92"]
        SF1["enp3s0f1s0<br/>172.16.3.187"]
        P0["p0"]
        P1["p1"]
        OOB["oob_net0"]
        BMC["BMC"]
    end

    DH4["dh4<br/>eno12409np1"]
    UNK["Unknown device<br/>links, forwards nothing"]

    DH4 -->|Et30| TOR
    ENO -->|Et15| TOR
    ENO --- RSHIM
    RSHIM <--> ARM

    SF0 --- P0
    SF1 --- P1
    P0 -->|lease 83ms| E9
    P1 --> E10
    DHCP2 -.-|serves| E9

    OOB -.->|link up| UNK
    BMC -.-> UNK
    UNK -.-x TOR
    UNK -.-x AS

    classDef ok fill:#0b3d20,stroke:#2ea043,color:#e6ffed
    classDef bad fill:#4a1010,stroke:#f85149,color:#ffdcd7
    classDef unk fill:#3d3000,stroke:#d29922,color:#fff8c5
    class ENO,DH4,P0,P1,SF0,SF1,E9,E10,RSHIM,ARM,TOR,DHCP1,DHCP2 ok
    class OOB,BMC bad
    class UNK,E301 unk
```
---

## Evidence

**From the BF3 side**

| Test | Result |
|---|---|
| `ethtool oob_net0` | Autoneg **completed**, 1000/Full, link partner advertises full 10/100/1000 |
| `carrier_changes` | **1** — up once, never flapped |
| 300 s `tcpdump` (excl. our MACs) | **0 frames** — no LLDP, BPDU, ARP, or broadcast |
| `arping -b -w 120` | 121 sent, 0 replies |
| `dh5` host OOB → `172.22.0.1` | **0% loss** — mgmt network + DHCP are healthy |

**From the switch side** *(Anssi Söderena, FusionLayer, 2026-09-09)*

| Finding | |
|---|---|
| Both BF3 OOB MACs | **absent from ToR and A100G MAC tables** |
| `dh5 eno12399np0` | → ToR **Et15** ✓ |
| ToR **Et30** | belongs to **dh4**, not dh5 |
| BF3 `p0` / `p1` | → A100G **Et9/1** / **Et10/1** ✓ |
| A100G **Et30/1** | no connection, no LLDP, no MACs |

---

## Theory

**The cable terminates on neither switch.** Three facts force it:

1. **Autoneg completes** → a live, powered PHY is on the far end.
2. **Zero inbound frames in 300 s** → that far end forwards nothing toward us.
3. **MAC never learned on either switch**, despite hours of Discovers + 121 broadcasts.

MAC learning happens on frame receipt, *before* VLAN or ACL policy. A switch cannot
receive a frame and not learn its source. So the frames never arrive.

Most likely a patch-panel run into an unused port, an unmanaged switch or media
converter, or a port on a third device nobody has inspected. This also explains why
A100G Et30/1 reads as unconnected while the BF3 reports a healthy link.

### Initial(Dropped) Results

Earlier ask to the network team was *"put port 30 in the same VLAN as dh5's host OOB."*
Wrong on both counts:

- **Et30 is dh4's port**, not dh5's.
- **A wrong-VLAN port still learns the MAC** and still floods that VLAN's broadcasts back.
  We'd see noise, not silence. The zero-frame capture kills the VLAN theory.

---

## Why software can't identify the far end

Neighbour discovery only works if the neighbour *voluntarily emits* a frame — LLDP, CDP,
BPDU, or any broadcast. There is no way to interrogate a wire. We caught none of these,
so there is nothing to read. **More captures from this side will not resolve it.**

---

## Next action

`ethtool -p` is unsupported here (embedded PHY, no identify LED). Make the port findable
by traffic instead:

```bash
sudo arping -b -I oob_net0 -w 120 169.254.1.1   # ~12k frames over 2 min
```

Run in a **stated window** so someone can:

- watch for the jack that goes idle → steady activity → idle at the rack, and
- diff `show interface counters` on both switches

**If no port on either switch shows a matching jump, that is independent proof** the
cable lands on neither — trace or tone-probe the run at the patch panel.

---

<details>
<summary><b>Tooling notes</b></summary>

- `ethtool -p oob_net0` → *Operation not supported* (embedded mgmt PHY)
- `ethtool -S oob_net0` exposes no carrier/link counters — use
  `/sys/class/net/oob_net0/carrier_changes`
- `arping -b -I <if> -w <sec> <ip>` works; `-c 0` is rejected as out of range
- `ping -b -i 0.01` transmits but throws `sendmsg: No buffer space available` and may
  segfault — use `arping`

</details>

<details>
<summary><b>Addressing note</b></summary>

Management is a **/16**, gateway `172.22.0.1`. The DPU's `172.22.222.18/16` mask is
**correct** — do not narrow to /24. A /16 on a dead interface makes the DPU spray ARP for
the gateway out `p0`/`p1`/`pf0hpf`/`pf1hpf`; those FAILED entries are a side effect, not a
second fault.

</details>