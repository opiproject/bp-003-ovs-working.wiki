<html><head></head><body><h1>Week 2 — OOB Management Failure (ticket raised) + Three-Level Offload Benchmark</h1>
<p>Two parallel threads this week: an infrastructure fault that had to be escalated, and the
core benchmark work, which was not blocked by it.</p>
<hr>
<h2>Part A — <code>oob_net0</code> gets no DHCP (escalated)</h2>
<h3>Symptom</h3>
<p>The BF3's out-of-band management interface never obtains an address. <code>tcpdump</code> on
<code>oob_net0</code> shows <strong>two independent clients</strong> broadcasting DHCP Discovers from <code>0.0.0.0</code>
with <strong>zero Offers returned</strong>:</p>

Client | MAC | Vendor-Class
-- | -- | --
DPU OS | 9c:63:c0:e4:b7:f4 | NVIDIA / BF / OOB
DPU BMC (dpu-bmc) | 9c:63:c0:e4:b7:f5 | NVIDIA / BF / BMC


<hr>
<h2>Known issues carried forward</h2>
<ul>
<li>BF3 clock reads <strong>2024</strong> (no NTP on the image) — Arm-side timestamps in artifacts are wrong.</li>
<li><code>PF_TOTAL_SF</code> is 32 running but <strong>0 for next boot</strong> — the SF config behind these
results exists only in running state and must be made persistent before any reset.</li>
<li>Live migration needs a <strong>second BF3 host</strong>; <code>dh5</code> alone cannot provide it. A second BF3
has been ordered (2–3 weeks).</li>
<li>Shared-environment email thread opened — several mentees now work on the same BF3/<code>dh5</code>.</li>
</ul></body></html>