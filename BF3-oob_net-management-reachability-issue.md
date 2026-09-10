<html><head></head><body><h1>BF3 out-of-band management — no DHCP, no L2 reachability</h1>
<p><strong>Status:</strong> open · needs a physical cable trace at the rack
<strong>Component:</strong> BF3 <code>oob_net0</code> + BF3 BMC, on host <code>dh5</code>
<strong>Impact on deliverables:</strong> none — BF3 is reachable over rshim/tmfifo through <code>dh5</code></p>
<blockquote>
<p><strong>In one line:</strong> the BF3's management cable has a live link, but neither switch has ever
heard from it — so it is plugged into something that is neither the ToR nor the A100G.</p>
</blockquote>
<hr>
<h2>Symptom</h2>
<p>Two clients broadcast DHCP Discovers forever, get no Offers:</p>

Client | MAC | secs reached
-- | -- | --
BF3 Arm OOB | 9c:63:c0:e4:b7:f4 | 93
BF3 BMC | 9c:63:c0:e4:b7:f5 | 33,467 (~9.3 h)


<hr>
<h2>Theory</h2>
<p><strong>The cable terminates on neither switch.</strong> Three facts force it:</p>
<ol>
<li><strong>Autoneg completes</strong> → a live, powered PHY is on the far end.</li>
<li><strong>Zero inbound frames in 300 s</strong> → that far end forwards nothing toward us.</li>
<li><strong>MAC never learned on either switch</strong>, despite hours of Discovers + 121 broadcasts.</li>
</ol>
<p>MAC learning happens on frame receipt, <em>before</em> VLAN or ACL policy. A switch cannot
receive a frame and not learn its source. So the frames never arrive.</p>
<p>Most likely a patch-panel run into an unused port, an unmanaged switch or media
converter, or a port on a third device nobody has inspected. This also explains why
A100G Et30/1 reads as unconnected while the BF3 reports a healthy link.</p>
<h3>⚠️ Superseded — do not repeat</h3>
<p>Earlier ask to the network team was <em>"put port 30 in the same VLAN as dh5's host OOB."</em>
Wrong on both counts:</p>
<ul>
<li><strong>Et30 is dh4's port</strong>, not dh5's.</li>
<li><strong>A wrong-VLAN port still learns the MAC</strong> and still floods that VLAN's broadcasts back.
We'd see noise, not silence. The zero-frame capture kills the VLAN theory.</li>
</ul>
<hr>
<h2>Why software can't identify the far end</h2>
<p>Neighbour discovery only works if the neighbour <em>voluntarily emits</em> a frame — LLDP, CDP,
BPDU, or any broadcast. There is no way to interrogate a wire. We caught none of these,
so there is nothing to read. <strong>More captures from this side will not resolve it.</strong></p>
<hr>
<h2>Next action</h2>
<p><code>ethtool -p</code> is unsupported here (embedded PHY, no identify LED). Make the port findable
by traffic instead:</p>
<pre><code class="language-bash">sudo arping -b -I oob_net0 -w 120 169.254.1.1   # ~12k frames over 2 min
</code></pre>
<p>Run in a <strong>stated window</strong> so someone can:</p>
<ul>
<li>watch for the jack that goes idle → steady activity → idle at the rack, and</li>
<li>diff <code>show interface counters</code> on both switches</li>
</ul>
<p><strong>If no port on either switch shows a matching jump, that is independent proof</strong> the
cable lands on neither — trace or tone-probe the run at the patch panel.</p>
<hr>
&lt;details&gt;
&lt;summary&gt;&lt;b&gt;Tooling notes&lt;/b&gt;&lt;/summary&gt;
<ul>
<li><code>ethtool -p oob_net0</code> → <em>Operation not supported</em> (embedded mgmt PHY)</li>
<li><code>ethtool -S oob_net0</code> exposes no carrier/link counters — use
<code>/sys/class/net/oob_net0/carrier_changes</code></li>
<li><code>arping -b -I &lt;if&gt; -w &lt;sec&gt; &lt;ip&gt;</code> works; <code>-c 0</code> is rejected as out of range</li>
<li><code>ping -b -i 0.01</code> transmits but throws <code>sendmsg: No buffer space available</code> and may
segfault — use <code>arping</code></li>
</ul>
&lt;/details&gt;
&lt;details&gt;
&lt;summary&gt;&lt;b&gt;Addressing note&lt;/b&gt;&lt;/summary&gt;
<p>Management is a <strong>/16</strong>, gateway <code>172.22.0.1</code>. The DPU's <code>172.22.222.18/16</code> mask is
<strong>correct</strong> — do not narrow to /24. A /16 on a dead interface makes the DPU spray ARP for
the gateway out <code>p0</code>/<code>p1</code>/<code>pf0hpf</code>/<code>pf1hpf</code>; those FAILED entries are a side effect, not a
second fault.</p>
&lt;/details&gt;</body></html>