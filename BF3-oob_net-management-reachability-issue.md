<html><head></head><body><h1>BF3 out-of-band management — no DHCP, no L2 reachability</h1>
<p><strong>Status:</strong> open · blocked on a physical cable trace at the rack
<strong>Component:</strong> BlueField-3 <code>oob_net0</code> and BF3 BMC, on lab host <code>dh5</code>
<strong>Impact:</strong> none on project deliverables — the BF3 is reachable over rshim/tmfifo through <code>dh5</code></p>
<hr>
<h2>Symptom</h2>
<p>The BF3's out-of-band management interface never obtains an address. Two independent
clients broadcast DHCP Discovers continuously and receive no Offers:</p>

Client | MAC
-- | --
BF3 Arm OOB (oob_net0) | 9c:63:c0:e4:b7:f4
BF3 BMC | 9c:63:c0:e4:b7:f5


<h3>What these establish</h3>
<p><strong>Layer 1 is healthy.</strong> Autonegotiation cannot complete against a dead wire or an open
end. A live, powered PHY is on the far end, and it has not flapped once.</p>
<p><strong>Layer 2 is dead in both directions.</strong> Five minutes of total silence is not a
misconfigured port — it is nothing on the other end that forwards.</p>
<hr>
<h2>Switch-side confirmation</h2>
<p>Independent verification by Anssi Söderena (FusionLayer), 2026-09-09, checking both
switches from the CLI side:</p>
<ul>
<li>Both BF3 OOB client MACs confirmed transmitting Discovers, <strong>no Offers returned</strong></li>
<li><strong>Neither MAC appears in the ToR or A100G MAC table</strong></li>
<li><code>dh5 eno12399np0</code> (<code>d4:04:e6:d8:0c:70</code>) → ToR <strong>Et15</strong>, confirmed via LLDP and MAC table</li>
<li>ToR <strong>Et30</strong> carries <code>d4:04:e6:2a:b0:21</code>, which belongs to <strong>dh4</strong> <code>eno12409np1</code></li>
<li>BF3 <code>p0</code> → A100G <strong>Et9/1</strong>, <code>p1</code> → A100G <strong>Et10/1</strong>, both learned and active</li>
<li>A100G <strong>Et30/1</strong> — no connection, no LLDP neighbour, no learned MACs</li>
</ul>
<hr>
<h2>Current theory</h2>
<p><strong>The BF3 OOB cable does not terminate on either the ToR or the A100G.</strong></p>
<p>Three facts force this, and no single-switch explanation fits all three:</p>
<ol>
<li>Autonegotiation completes against a live link partner — something powered is on the far end.</li>
<li>Zero inbound frames in 300 s — that far end forwards nothing toward us.</li>
<li>Neither MAC has ever been learned on either switch, despite hours of Discovers plus
121 deliberate broadcasts.</li>
</ol>
<p>MAC learning happens <strong>on frame receipt, before</strong> VLAN membership or ACL policy is
evaluated. A switch physically cannot receive a frame and not learn its source MAC.
Therefore the frames are not arriving at either switch.</p>
<p>The far end is most likely a patch-panel run cross-connected to an unused port, an
unmanaged switch or media converter with no path to the management VLAN, or a port on a
third device not yet inspected. This also explains the apparent contradiction in the
switch-side data: A100G Et30/1 reads as completely unconnected while the BF3 reports a
healthy negotiated link.</p>
<h3>Superseded — do not repeat</h3>
<p>An earlier working theory held that the port was in the wrong VLAN, and the ask to the
network team was "put switch port 30 in the same VLAN as <code>dh5</code>'s host OOB port."
<strong>Both halves were wrong.</strong></p>
<ul>
<li>Et30 belongs to <strong>dh4</strong>, not <code>dh5</code> — the premise was mistaken.</li>
<li>A wrong-VLAN port still learns the source MAC, and still floods that VLAN's broadcast
traffic back at us. We would see ARP and background noise, not silence. The zero-frame
capture rules VLAN misassignment out entirely.</li>
</ul>
<p>The evidence for this was in hand before the switch-side check; it was read too
specifically at the time.</p>
<hr>
<h2>Why software cannot identify the far end</h2>
<p>Neighbour discovery only works if the neighbour <strong>voluntarily emits</strong> a frame — LLDP
(~30 s), CDP (~60 s), STP BPDUs, or any broadcast. There is no way to interrogate a wire.
Test 3 caught none of these, so there is nothing to read. Whatever is on the far end
either speaks no discovery protocol or is isolated such that its frames never arrive.
Further captures from this side will not resolve it.</p>
<hr>
<h2>Next action</h2>
<p>A physical trace at the rack. <code>ethtool -p</code> is <strong>unsupported</strong> on this embedded PHY, so
there is no identify LED to blink — but the port can still be made findable from the
traffic side:</p>
<pre><code class="language-bash"># ~12,000 frames over 2 minutes; watch for the jack that goes from idle to steady activity
sudo arping -b -I oob_net0 -w 120 169.254.1.1
</code></pre>
<p>Run this in a stated window so switch-side <code>show interface counters</code> can be diffed on
both the ToR and the A100G before and after. <strong>If no port on either switch shows a
matching jump in received frames, that is independent proof the cable lands on neither</strong>
— and the run needs tracing or tone-probing at the patch panel.</p>
<hr>
<h2>Tooling notes</h2>
<ul>
<li><code>ethtool -p oob_net0</code> → <em>Operation not supported</em> (embedded management PHY, no identify LED)</li>
<li><code>ethtool -S oob_net0</code> exposes no carrier/link counters — use
<code>/sys/class/net/oob_net0/carrier_changes</code> instead</li>
<li><code>arping -b -I &lt;if&gt; -w &lt;sec&gt; &lt;ip&gt;</code> works; <code>-c 0</code> is rejected as out of range</li>
<li><code>ping -b -i 0.01</code> to a link-local broadcast transmits but throws
<code>sendmsg: No buffer space available</code> and may segfault — use <code>arping</code> instead</li>
</ul>
<h2>Addressing note</h2>
<p>Management is a <strong>/16</strong> with gateway <code>172.22.0.1</code>. The DPU's <code>172.22.222.18/16</code> mask is
<strong>correct</strong> — do not narrow it to /24. Note that a /16 on a dead interface makes the DPU
spray ARP for the gateway out <code>p0</code>/<code>p1</code>/<code>pf0hpf</code>/<code>pf1hpf</code> as well; those FAILED entries
are a side effect, not a second fault.</p></body></html>