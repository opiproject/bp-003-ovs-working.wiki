<html><head></head><body><h1>Week 1 — Environment Setup and DPU Access Path</h1>
<p><strong>Project:</strong> BP-003 — OVS-DOCA offload on NVIDIA BlueField-3
<strong>Target hardware:</strong> BF3 on lab host <code>dh5</code></p>
<hr>
<h2>Objective</h2>
<p>Complete onboarding, gain lab access, locate the assigned BlueField-3, and establish a
working path to its Arm side.</p>
<hr>
<h2>Work completed</h2>
<h3>Onboarding (Phases 1–4)</h3>
<ul>
<li>Accounts and access: OPI 1Password vault, GitHub auth, git identity, DCO sign-off
(<code>git commit -s</code>), NVIDIA developer account.</li>
<li>Lab access over F5 Full Tunnel VPN (<code>vpn.opiproject-lab.org</code>), SSH keypair generated.</li>
<li>Project glossary written (switchdev/eswitch, PF/VF/SF representors, vhost-vdpa, BFB).</li>
</ul>
<h3>Software baseline before touching hardware</h3>
<ul>
<li><strong>CPU baseline harness</strong> on the Red Hat Developer Sandbox: iperf pod-to-pod, software
forwarding burned <strong>~1.1 CPU cores</strong>. This is the "before" number the offload results
are measured against.</li>
<li><strong>Local OVS sandbox</strong>: Lima Ubuntu (aarch64) VM on the M4 Mac with
<code>openvswitch-switch</code>, kernel datapath — used to build <code>ovs-vsctl</code> / <code>ovs-appctl dpctl/dump-flows</code> fluency with no DPU in the loop.</li>
<li>Read <code>opi-evpn-bridge</code> (CreateBridgePort → handler → offload) and the <code>dpu-operator</code>
source to understand the vendor-plugin (VSP) gRPC contract.</li>
</ul>
<hr>
<h2>Finding the DPU: the access path</h2>
<p>The documented addresses in <code>opiproject/lab</code> <code>ips.md</code> did not work.</p>

Documented | Result
-- | --
Host OS 172.22.1.5 | network unreachable
BF3 Arm 172.22.3.5 | timeout (needs a lab-side DHCP entry)
BF3 BMC 172.22.4.5 | timeout


<hr>
<h2>Open at end of week</h2>
<ul>
<li><code>oob_net0</code> (out-of-band management) has no working address — deferred to Week 2.</li>
<li>Node assignment not confirmed: is the BF3 solely mine, or shared with other mentees?</li>
<li>Repo <code>opiproject/bp-003-ovs-working</code> created and access granted — to confirm it is the
deliverable/blueprint home and mirror the bp-001/bp-002 structure.</li>
</ul></body></html>