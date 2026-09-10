# BF3 out-of-band management — no DHCP, no L2 reachability

**Status:** open · blocked on a physical cable trace at the rack
**Component:** BlueField-3 `oob_net0` and BF3 BMC, on lab host `dh5`
**Impact:** none on project deliverables — the BF3 is reachable over rshim/tmfifo through `dh5`

---

## Symptom

The BF3's out-of-band management interface never obtains an address. Two independent
clients broadcast DHCP Discovers continuously and receive no Offers:

| Client | MAC |
|---|---|
| BF3 Arm OOB (`oob_net0`) | `9c:63:c0:e4:b7:f4` |
| BF3 BMC | `9c:63:c0:e4:b7:f5` |

The clients' own `secs` counters reached **93** and **33,467 (~9.3 h)** — this is a
persistent condition, not a transient.

---

## Topology as currently established

```mermaid
flowchart TB
    subgraph LAB["Lab management network — 172.22.0.0/16, gw 172.22.0.1"]
        DHCP["DHCP server<br/>(hands out 172.22.x)"]
        TOR["ToR switch<br/><i>management</i>"]
        DHCP --- TOR
    end

    subgraph A100G["A100G switch — data plane"]
        E9["Et9/1"]
        E10["Et10/1"]
        E301["Et30/1<br/><i>no connection</i>"]
    end

    subgraph DH5["Host dh5 — 172.22.222.14"]
        ENO["eno12399np0<br/>d4:04:e6:d8:0c:70"]
        RSHIM["rshim / tmfifo_net0<br/>192.168.100.1"]
        subgraph BF3["BlueField-3 (PCIe 0000:0d:00.x)"]
            P0["p0 — 9c:63:c0:e4:b7:e0"]
            P1["p1 — 9c:63:c0:e4:b7:e1"]
            OOB["oob_net0<br/>9c:63:c0:e4:b7:f4"]
            BMC["BF3 BMC<br/>9c:63:c0:e4:b7:f5"]
            ARM["Arm side — 192.168.100.2<br/>Ubuntu 22.04, DOCA 2.6.0"]
        end
    end

    subgraph DH4["Host dh4"]
        ENO4["eno12409np1<br/>d4:04:e6:2a:b0:21"]
    end

    MAC["Workstation"] -->|F5 VPN| ENO
    ENO -->|"Et15 ✓"| TOR
    ENO4 -->|"Et30 ✓"| TOR

    P0 -->|"✓ learned"| E9
    P1 -->|"✓ learned"| E10

    ENO --- RSHIM
    RSHIM <-->|"ssh ubuntu@192.168.100.2"| ARM

    OOB -.->|"link up, 1G full<br/>autoneg OK"| UNK
    BMC -.->|"link up"| UNK
    UNK["❓ Unidentified device<br/>terminates copper, negotiates,<br/>forwards nothing"]

    UNK -.-x TOR
    UNK -.-x A100G

    classDef ok fill:#0b3d20,stroke:#2ea043,color:#e6ffed
    classDef bad fill:#4a1010,stroke:#f85149,color:#ffdcd7
    classDef unknown fill:#3d3000,stroke:#d29922,color:#fff8c5
    class ENO,ENO4,P0,P1,E9,E10,RSHIM,ARM,TOR,DHCP ok
    class OOB,BMC bad
    class UNK,E301 unknown
```

Everything green is confirmed working from both ends. The dotted red pair is the fault.

---

## Tests run from the BF3 side

| # | Test | Result |
|---|---|---|
| 1 | `ethtool oob_net0` | Link partner advertises full 10/100/1000 half+full, symmetric pause; autoneg **on and completed**; 1000Mb/s full; master-slave resolved (BF3 = slave) |
| 2 | `cat /sys/class/net/oob_net0/carrier_changes` | **1** — link came up once, never flapped |
| 3 | 300 s `tcpdump` excluding our own two MACs | **0 frames.** No LLDP, no CDP, no STP BPDU, no ARP, no broadcast of any kind |
| 4 | `arping -b -I oob_net0 -w 120` | 121 broadcasts sent, 0 responses |
| 5 | ARP resolution of `172.22.0.1` | all entries `FAILED` |
| 6 | Host `dh5` own OOB → `172.22.0.1` | **0% loss** — management network and DHCP are healthy |

### What these establish

**Layer 1 is healthy.** Autonegotiation cannot complete against a dead wire or an open
end. A live, powered PHY is on the far end, and it has not flapped once.

**Layer 2 is dead in both directions.** Five minutes of total silence is not a
misconfigured port — it is nothing on the other end that forwards.

---

## Switch-side confirmation

Independent verification by Anssi Söderena (FusionLayer), 2026-09-09, checking both
switches from the CLI side:

- Both BF3 OOB client MACs confirmed transmitting Discovers, **no Offers returned**
- **Neither MAC appears in the ToR or A100G MAC table**
- `dh5 eno12399np0` (`d4:04:e6:d8:0c:70`) → ToR **Et15**, confirmed via LLDP and MAC table
- ToR **Et30** carries `d4:04:e6:2a:b0:21`, which belongs to **dh4** `eno12409np1`
- BF3 `p0` → A100G **Et9/1**, `p1` → A100G **Et10/1**, both learned and active
- A100G **Et30/1** — no connection, no LLDP neighbour, no learned MACs

---

## Current theory

**The BF3 OOB cable does not terminate on either the ToR or the A100G.**

Three facts force this, and no single-switch explanation fits all three:

1. Autonegotiation completes against a live link partner — something powered is on the far end.
2. Zero inbound frames in 300 s — that far end forwards nothing toward us.
3. Neither MAC has ever been learned on either switch, despite hours of Discovers plus
   121 deliberate broadcasts.

MAC learning happens **on frame receipt, before** VLAN membership or ACL policy is
evaluated. A switch physically cannot receive a frame and not learn its source MAC.
Therefore the frames are not arriving at either switch.

The far end is most likely a patch-panel run cross-connected to an unused port, an
unmanaged switch or media converter with no path to the management VLAN, or a port on a
third device not yet inspected. This also explains the apparent contradiction in the
switch-side data: A100G Et30/1 reads as completely unconnected while the BF3 reports a
healthy negotiated link.

### Initial Testing

An earlier working theory held that the port was in the wrong VLAN, and the ask to the
network team was "put switch port 30 in the same VLAN as `dh5`'s host OOB port."
**Both halves were wrong.**

- Et30 belongs to **dh4**, not `dh5` — the premise was mistaken.
- A wrong-VLAN port still learns the source MAC, and still floods that VLAN's broadcast
  traffic back at us. We would see ARP and background noise, not silence. The zero-frame
  capture rules VLAN misassignment out entirely.

The evidence for this was in hand before the switch-side check; it was read too
specifically at the time.

---

## Why software cannot identify the far end

Neighbour discovery only works if the neighbour **voluntarily emits** a frame — LLDP
(~30 s), CDP (~60 s), STP BPDUs, or any broadcast. There is no way to interrogate a wire.
Test 3 caught none of these, so there is nothing to read. Whatever is on the far end
either speaks no discovery protocol or is isolated such that its frames never arrive.
Further captures from this side will not resolve it.

---

## Next action

A physical trace at the rack. `ethtool -p` is **unsupported** on this embedded PHY, so
there is no identify LED to blink — but the port can still be made findable from the
traffic side:

```bash
# ~12,000 frames over 2 minutes; watch for the jack that goes from idle to steady activity
sudo arping -b -I oob_net0 -w 120 169.254.1.1
```

Run this in a stated window so switch-side `show interface counters` can be diffed on
both the ToR and the A100G before and after. **If no port on either switch shows a
matching jump in received frames, that is independent proof the cable lands on neither**
— and the run needs tracing or tone-probing at the patch panel.

---

## Tooling notes

- `ethtool -p oob_net0` → *Operation not supported* (embedded management PHY, no identify LED)
- `ethtool -S oob_net0` exposes no carrier/link counters — use
  `/sys/class/net/oob_net0/carrier_changes` instead
- `arping -b -I <if> -w <sec> <ip>` works; `-c 0` is rejected as out of range
- `ping -b -i 0.01` to a link-local broadcast transmits but throws
  `sendmsg: No buffer space available` and may segfault — use `arping` instead

## Addressing note

Management is a **/16** with gateway `172.22.0.1`. The DPU's `172.22.222.18/16` mask is
**correct** — do not narrow it to /24. Note that a /16 on a dead interface makes the DPU
spray ARP for the gateway out `p0`/`p1`/`pf0hpf`/`pf1hpf` as well; those FAILED entries
are a side effect, not a second fault.