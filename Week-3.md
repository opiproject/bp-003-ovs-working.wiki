<html><head></head><body><h1>Week 3 — vDPA Investigation: Tooling, the VF Path, and a Packaging Blocker</h1>
<h2>Objective</h2>
<p>Satisfy the checklist items <strong>"<code>mlx5_vdpa</code> loaded"</strong>, <strong>"<code>vhost-vdpa</code> device nodes
visible"</strong>, and <strong>"hardware-accelerated, not passthrough"</strong> — i.e. the <em>kernel</em> mlx5 vDPA
path, so a stock virtio-net guest gets hardware acceleration.</p>
<hr>
<h2>Step 1 — The tooling doesn't exist as shipped</h2>

Side | Finding
-- | --
Host dh5 | mlx5_vdpa is a stub. modinfo reads "mlx5_vdpa dummy kernel module", v2.31, depends on mlx_compat rather than mlx5_core. The .ko.zst is 1,800 bytes; uncompressed 6,370 bytes, 26 symbols, zero vdpa_register_device / auxiliary_driver_register / mlx5_vdpa_* symbols.
BF3 Arm | vdpa.ko, vhost_vdpa.ko, virtio_vdpa.ko, vp_vdpa.ko all present and real. /sys/bus/vdpa was merely unpopulated because vdpa.ko wasn't loaded; after modprobe vdpa the bus appears and vdpa mgmtdev show runs clean but empty.


<h3>Correct wording for mentors</h3>
<p>State it as <strong>"no supported configure path in this release"</strong> — a packaging question for
Mircea / NVIDIA support. Do <strong>not</strong> state that NVIDIA doesn't support kernel vDPA on BF3;
no such statement was found in the docs searched, only absence.</p>
<h3>Next steps</h3>
<ol>
<li>Packaging question to Mircea / NVIDIA: which DOCA package or profile provides a real
<code>mlx5_vdpa</code>? Documented profiles (<code>doca-all</code>, <code>networking</code>, <code>ofed</code>, <code>roce</code>,
<code>host-basic</code>) list only MLNX_OFED, DOCA Core, MLNX-DPDK, OVS-DOCA and DOCA Flow.</li>
<li>If the answer is no: the <strong>DPDK hardware-vDPA</strong> fallback becomes live — <code>librte_vdpa_mlx5</code>
over an SR-IOV VF, guest attaching via a vhost-user socket instead of a
<code>/dev/vhost-vdpa</code> node. Note this needs a VF too, and one already exists. The gap
between checklist wording and this mechanism is itself a reportable finding.</li>
<li>Draft the live-migration test plan — needs no hardware.</li>
<li>Write <code>PF_TOTAL_SF=32</code> as a standalone next-boot fix.</li>
</ol>
<hr>
<h2>Housekeeping</h2>
<ul>
<li>VF on <code>enp13s0f0np0</code> left <strong>in place</strong> pending the packaging answer.</li>
<li><code>/tmp/ofedsrc</code> is a disposable copy, safe to delete.</li>
<li>Reboots and device resets on <code>dh5</code> are <strong>explicitly cleared</strong> by Mircea — he treats it
as a lab environment and asks only to be told.</li>
<li><code>dh5</code> has a pending processor-microcode upgrade requiring a restart (unrelated).</li>
</ul>
<hr>
<h2>Carry-over: OOB ticket (Week 2, Part A)</h2>
<p>Cabling <strong>ruled out</strong> — a new gray Cat6 was run from <code>dh5</code> to switch port 30 by the
facility (Hurricane Electric). No change. <code>oob_net0</code> has link (1000 Mb/s full duplex) but
60 s of <code>tcpdump</code> shows <strong>zero inbound packets of any kind</strong> — no ARP, no broadcasts —
only its own unanswered Discovers; arping the gateway gets no reply. The host's own OOB
port pings <code>172.22.0.1</code> at 0 % loss, so the management network itself is healthy.</p>
<p>Management is a <strong>/16</strong> with gateway <code>172.22.0.1</code>, so the DPU's <code>172.22.222.18/16</code> mask is
correct — do not narrow it to /24.</p>
<p>Narrow ask to the network team: <strong>put port 30 in the same VLAN as <code>dh5</code>'s host OOB port.</strong></p></body></html>