<p><strong>Scope:</strong> why <code>vdpa mgmtdev show</code> is empty on our BlueField hosts, why switching to
BF2 does not help, and why this is a DOCA/NVIDIA packaging matter rather than a
configuration fault on our side.</p>
<p><strong>Machines</strong></p>

  | dh5 | dh2
-- | -- | --
Card | BlueField-3 (integrated CX7, 15b3:a2dc) | BlueField-2
Host OS | Ubuntu 24.04, kernel 6.8.0-139 | Ubuntu 22.04, kernel 5.15.0-191
Host stack | DOCA-Host 3.5 (OFED 26.07) | DOCA-Host 2.7 (OFED 24.04)
Arm | DOCA 3.5 | bf-bundle 2.7.0


<p>Gate 2 is upstream design, not a DOCA quirk — the original <code>mlx5_vdpa</code> submission states
only VFs are supported. Our first check used PFs only, so the feature could never have
appeared.</p>
<p>The <code>enable_vnet</code> devlink parameter is a useful proxy: <code>mlx5_devlink_vnet_params_register()</code>
returns early on <code>!mlx5_vnet_supported(dev)</code>, so the parameter's absence means the driver
already decided the function is unsupported.</p>
<hr>
<h2>4. The hardware does support kernel vDPA</h2>
<p>Creating one VF at runtime — no reboot, no firmware write:</p>
<pre><code class="language-bash">cat /sys/class/net/enp13s0f0np0/device/sriov_totalvfs   # 16
echo 1 &gt; /sys/class/net/enp13s0f0np0/device/sriov_numvfs

ls /sys/bus/auxiliary/devices/        # mlx5_core.vnet.2 appears
devlink dev param show | grep -A3 enable_vnet
# enable_vnet type generic cmode driverinit value true
</code></pre>
<p><strong>All four gates pass on a VF</strong>, including the two firmware capability checks. The BF3
firmware advertises virtio-net queue and vDPA-emulation support. Teardown is
<code>echo 0 &gt; .../sriov_numvfs</code>.</p>
<p>An external Scalable Function created on the Arm (<code>mlxdevm port add ... controller 1</code>)
also surfaces on the host's auxiliary bus, confirming that architecture works — but it
exposes no <code>enable_vnet</code> and produces no <code>vnet</code> device, so the SF route does not reach
vDPA on this setup.</p>
<hr>
<h2>5. The blocker: the shipped module is a placeholder</h2>
<pre><code class="language-bash">ls -l /sys/bus/auxiliary/devices/mlx5_core.vnet.2/driver   # does not exist
ls /sys/bus/auxiliary/drivers/ | grep vnet                 # nothing registered
</code></pre>
<pre><code class="language-bash">zstd -d -f mlx5_vdpa.ko.zst -o stub.ko &amp;&amp; modinfo stub.ko
</code></pre>
<pre><code>description:  mlx5_vdpa dummy kernel module
depends:      mlx_compat
signer:       dh5 Secure Boot Module Signature key
</code></pre>
<p>6370 bytes uncompressed, depends on <code>mlx_compat</code> rather than <code>mlx5_core</code>, no
<code>vdpa_register_device</code> or <code>auxiliary_driver_register</code> symbols. Locally signed, so DKMS
built it on this host — <code>dpkg -S</code> finds no owning package, as expected for
<code>updates/dkms/</code>.</p>
<p><strong>NVIDIA's own module description says "dummy."</strong> That is not our inference.</p>
<p><code>vdpa.ko</code> and <code>vhost_vdpa.ko</code> are the real stock modules. <code>mlx5_vdpa</code> is the only stubbed
link in the chain.</p>
<h3>This is a general OFED technique, not vDPA-specific</h3>
<p>Other modules in the same DKMS output are the same size:</p>
<pre><code>mlx5_core.ko.zst    1378565      &lt;- real
mlx5_vdpa.ko.zst       1802      &lt;- stub
irdma.ko.zst           1792      &lt;- stub
nvme-rdma.ko.zst       1802      &lt;- stub
rdma_rxe.ko.zst        1803      &lt;- stub
rpcrdma.ko.zst         1800      &lt;- stub
</code></pre>
<p>NVIDIA has used this pattern before: when OFED broke CIFS on RHEL 8.4/8.5, the fix was a
dummy module so CIFS would be disabled after OFED installation. MLNX_OFED release notes
also carry a known issue advising <code>mlx5_vdpa</code> be blacklisted, noting that this prevents
the inbox module from loading.</p>
<p>The most likely purpose is ABI safety — stopping inbox modules binding to OFED's
<code>mlx5_core</code>. That reading is a hypothesis; NVIDIA does not state it.</p>
<hr>
<h2>6. Two different routes to the same stub</h2>
<p><strong>dh5 (DOCA 3.5):</strong> <code>drivers/vdpa/mlx5/Makefile</code> reads <code>mlx5_vdpa-y := vdpa_main.o</code>, and
<code>vdpa_main.c</code> line 41 is literally:</p>
<pre><code class="language-c">MODULE_DESCRIPTION("mlx5_vdpa dummy kernel module");
</code></pre>
<p>It includes only <code>module.h</code>, <code>init.h</code> and <code>errno.h</code>. The file named like the real driver
<em>is</em> the placeholder. The build log confirms a clean compile of <code>vdpa_main.o</code> with no
fallback triggered.</p>
<p><strong>dh2 (DOCA 2.7):</strong> a genuine fallback. <code>ofed_scripts/configure</code> sets <code>HAVE_VDPA_SUPPORT</code>
only if <code>struct vdpa_dev_set_config</code> has a <code>device_features</code> field. Kernel 5.15's
<code>vdpa.h</code> does not, so configure sets <code>CONFIG_MLX5_VDPA_NET_DUMMY</code> and the Makefile builds
<code>mlx5_vdpa_dummy.o</code>. The make.log shows both lines.</p>
<p>So a newer kernel might flip dh2's build — but not dh5's, whose source is hollow
regardless of kernel. On dh5, kernel 6.8 <em>does</em> have <code>device_features</code> (line 113 of
<code>vdpa.h</code>) and the module is still a stub.</p>
<hr>
<h2>7. Why testing on BF2 does not help</h2>
<p>BF2 was considered because it is older and more mature, and because OVS-DOCA runs on it
too. It does not solve this:</p>
<ul>
<li><strong>BF2 + DOCA-Host</strong> → same <code>mlnx-ofed-kernel-dkms</code>, same result. Confirmed on dh2.</li>
<li><strong>BF2 + MLNX_OFED 24.10</strong> (last standalone release, Oct 2024) → source extracted and
inspected. Same three gates, nothing defining <code>CONFIG_MLX5_VDPA_NET</code>:
<pre><code>ofed_scripts/Makefile:56:              obj-$(CONFIG_MLX5_VDPA_NET) += drivers/vdpa/mlx5/ofed_scripts/generate_dkms_conf.sh:65: if is_conf_set CONFIG_MLX5_VDPA_NET.../mlx5/core/dev.c:114:               if (!IS_ENABLED(CONFIG_MLX5_VDPA_NET))
</code></pre></li>
<li><strong>DOCA 3.5 for RHEL 9</strong> → ships <code>mlx5_vdpa_dummy.c</code> alongside <code>vdpa_main.c</code>, same gate
in <code>dkms.conf</code>. Not distro-specific either.</li>
</ul>
<p>The card was never the variable. The only configuration where kernel <code>mlx5_vdpa</code> is real
is the <strong>inbox</strong> kernel driver stack — and that means no DOCA-Host on the host, which
NVIDIA states is mandatory for BF3.</p>
<p>Mixing is not possible: the inbox module is built against inbox <code>mlx5_core</code> and will not
load against OFED's. A forum report shows exactly this failure —
<code>mlx5_vdpa: disagrees about version of symbol mlx5_db_free</code> after an OFED upgrade. Do not
force-load the preserved <code>original_module</code> copy.</p>
<hr>
<h2>8. Forum evidence</h2>
<p>A BlueField-2 user on Ubuntu kernel 5.15 reported working kernel vDPA — vdpa devices
created on both VF and SF, <code>/dev/vhost-vdpa-*</code> in use, and a VM running on the host
successfully (their crash only occurred inside a container). Stack traces show real
driver functions from <code>[mlx5_vdpa]</code>.</p>
<p><strong>Their driver stack is not stated in the thread.</strong> Given our dh2 result — same card,
DOCA installed, stub built — the consistent reading is that they were on inbox drivers.
NVIDIA's reply did not engage technically. This is the only "it worked somewhere"
evidence found, and it should be cited with that caveat.</p>
<hr>
<h2>9. What NVIDIA documents instead</h2>
<p>From <em>OpenvSwitch Acceleration — OVS in DOCA</em>: when vDPA is used, the data plane is
established between the SR-IOV VF and the standard virtio driver in the VM, while the
<strong>control plane is managed on the host by the vDPA application</strong>.</p>
<p>"Application", not kernel module. NVIDIA's vDPA for BlueField is the DPDK one. The same
page advises OVS-DOCA for best performance and states that the DPDK and Kernel DPIFs are
maintained mainly for backward compatibility and are not planned to receive new features.
vDPA is described for ConnectX-6 Lx/Dx and BlueField-2 and later — BF2 and BF3 treated
identically.</p>
<p>The <code>dpdkvdpa</code> port configuration is documented only on the <strong>OVS-DPDK</strong> page:</p>
<pre><code class="language-bash">ovs-vsctl add-port br0 vdpa0 -- set Interface vdpa0 type=dpdkvdpa \
  options:vdpa-socket-path=&lt;sock&gt; \
  options:vdpa-accelerator-devargs=&lt;vf pci id&gt; \
  options:dpdk-devargs=&lt;pf pci id&gt;,representor=[id]
</code></pre>
<p>On BlueField this splits across both sides: the Arm bridge carries the PF and
representor, the host bridge carries the <code>dpdkvdpa</code> port and the vhost-user socket.
Hardware vDPA is the default with automatic fallback to software vDPA; check with
<code>ovs-ofctl -O OpenFlow14 dump-ports</code> and look for <code>hw-mode</code>.</p>
<p>NVIDIA states OVS-DOCA preserves the same data interfaces "(e.g., vdpa, VF passthrough)"
as OVS-DPDK — <strong>but never documents the vDPA configuration on any OVS-DOCA page.</strong> That
gap is unresolved.</p>
<hr>
<h2>10. Current state of our Arm</h2>
<pre><code class="language-bash">ovs-vswitchd --version
# ovs-vswitchd (Open vSwitch) 3.5.0052 / RELEASE 26.07-based-3.3.6
# DPDK 26.03.0 / DOCA 3.5.0098

ovs-vsctl get Open_vSwitch . other_config     # {hw-offload="true"}  -- no doca-init
ovs-vsctl list bridge | grep datapath_type    # "" on both bridges
ovs-appctl dpif/show                          # system@ovs-system
</code></pre>
<p>The Arm is running <strong>OVS-Kernel with TC offload</strong>, not OVS-DOCA. Offload is working
(62% of bytes, 16.6% of packets offloaded).</p>
<p>The vDPA machinery is present in the running binary:</p>
<pre><code class="language-bash">strings $(which ovs-vswitchd) | grep -iE "vdpa"
# dpdkvdpa
# vdpa-accelerator-devargs
# vdpa-socket-path
# vdpa_mlx5
# vdpa_mlx5_pmd_info
</code></pre>
<p>So <code>dpdkvdpa</code> and the DPDK mlx5 vDPA PMD are compiled in on a current DOCA 3.5 build.
Testing it requires a <code>datapath_type=netdev</code> bridge, which <code>ovsbr1</code>/<code>ovsbr2</code> are not.</p>
<hr>
<h2>11. Conclusions</h2>
<ol>
<li><strong>Kernel vDPA cannot be enabled through supported means.</strong> DOCA-Host ships a
placeholder <code>mlx5_vdpa</code> on Ubuntu and RHEL, across DOCA 2.7, 3.4 and 3.5, and the same
gate exists in the last standalone MLNX_OFED. No configure option sets
<code>CONFIG_MLX5_VDPA_NET</code>.</li>
<li><strong>The hardware is not the limitation</strong> — proven by <code>mlx5_core.vnet.2</code> with
<code>enable_vnet=true</code> on a VF.</li>
<li><strong>Switching to BF2 does not change this.</strong> Verified on dh2 and in MLNX_OFED 24.10
source.</li>
<li><strong>This is a DOCA packaging decision</strong>, deliberate (the description string says
"dummy") and consistent with NVIDIA's documented architecture, where vDPA is the DPDK
application.</li>
</ol>
<p><strong>Not established, and should not be claimed:</strong> that NVIDIA states kernel vDPA is
unsupported on BF3. No such statement was found — only its absence from documentation,
plus the placeholder itself.</p>
<hr>
<h2>12. Open questions</h2>
<ul>
<li>Is the placeholder intentional policy or an artifact? Only NVIDIA can answer.</li>
<li>Does <code>dpdkvdpa</code> work on an OVS-<strong>DOCA</strong> bridge, or only the OVS-DPDK datapath that is
being retired? NVIDIA claims vDPA is preserved but documents it nowhere for OVS-DOCA.</li>
<li>Should our Arm be running OVS-DOCA rather than OVS-Kernel, given the blueprint?</li>
<li>Would a newer kernel flip dh2's build to the real driver? Plausible, untested, and it
would not transfer to dh5.</li>
</ul>
<h2>13. Implications for the checklist</h2>
<p>The literal wording — <code>/dev/vhost-vdpa</code> device nodes and a guest over <code>vhost-vdpa</code> —
cannot be met with supported packages. Every available alternative delivers the same
capability (stock virtio-net guest, hardware datapath, live-migration friendly) over a
<strong>vhost-user socket</strong> instead. That is a substitution to be agreed, not assumed.</p>
<h2>References</h2>
<ul>
<li><a href="https://networking-docs.nvidia.com/doca/archive/3-2-3/openvswitch-acceleration-ovs-in-doca">OpenvSwitch Acceleration — OVS in DOCA</a></li>
<li><a href="https://networking-docs.nvidia.com/doca/archive/3-2-3/ovs-dpdk-hardware-acceleration">OVS-DPDK Hardware Acceleration</a></li>
<li><a href="https://networking-docs.nvidia.com/doca/archive/3-2-3/ovs-doca-hardware-acceleration">OVS-DOCA Hardware Acceleration</a></li>
<li><a href="https://networking-docs.nvidia.com/doca/archive/3-2-3/ovs-kernel-hardware-acceleration">OVS-Kernel Hardware Acceleration</a></li>
<li><a href="https://networking-docs.nvidia.com/doca/archive/3-4-0/virtio-acceleration-through-hardware-vdpa">Virtio Acceleration through Hardware vDPA</a></li>
<li><a href="https://networking-docs.nvidia.com/doca/archive/3-4-0/bluefield-scalable-functions">BlueField Scalable Functions</a></li>
<li>NVIDIA forum: <em>Run VM with vDPA interface inside container cause host crash randomly</em> — BF2 kernel vDPA in use</li>
<li>NVIDIA forum: <code>mlx5_vdpa: disagrees about version of symbol mlx5_db_free</code> — inbox/OFED ABI mismatch</li>
</ul></body></html># Kernel vDPA on BlueField under DOCA-Host: why it cannot be enabled

**Scope:** why `vdpa mgmtdev show` is empty on our BlueField hosts, why switching to
BF2 does not help, and why this is a DOCA/NVIDIA packaging matter rather than a
configuration fault on our side.

**Machines**

| | dh5 | dh2 |
|---|---|---|
| Card | BlueField-3 (integrated CX7, `15b3:a2dc`) | BlueField-2 |
| Host OS | Ubuntu 24.04, kernel 6.8.0-139 | Ubuntu 22.04, kernel 5.15.0-191 |
| Host stack | DOCA-Host 3.5 (OFED 26.07) | DOCA-Host 2.7 (OFED 24.04) |
| Arm | DOCA 3.5 | bf-bundle 2.7.0 |

Both cards are in DPU mode: the Arm owns the e-switch, the host returns
*Operation not supported* for `devlink dev eswitch show`, and neither Arm ships an
`mlx5_vdpa` module at all.

---

## 1. Symptom

`mlx5_vdpa` loads without error, but nothing downstream exists:

```bash
lsmod | grep mlx5_vdpa      # loaded, 12288 bytes, refcount 0
vdpa mgmtdev show           # empty
ls /dev/vhost-vdpa*         # nothing
```

---

## 2. The auxiliary device is named `vnet`, not `vdpa`

Kernel `mlx5_vdpa` binds to an auxiliary device called **`vnet`**. Grepping
`/sys/bus/auxiliary/devices/` for "vdpa" makes a working system look identical to a
broken one. Always list the whole directory.

---

## 3. The gate, read from source

`mlx5_vnet_supported()` (`drivers/net/ethernet/mellanox/mlx5/core/dev.c:112`) has four
conditions, all of which must pass:

| # | Gate |
|---|------|
| 1 | `IS_ENABLED(CONFIG_MLX5_VDPA_NET)` |
| 2 | `!mlx5_core_is_pf(dev)` — **must not be a PF** |
| 3 | `general_obj_types & MLX5_GENERAL_OBJ_TYPES_CAP_VIRTIO_NET_Q` |
| 4 | VDPA_EMULATION `event_mode` QP_MODE + `eth_frame_offload_type` |

Gate 2 is upstream design, not a DOCA quirk — the original `mlx5_vdpa` submission states
only VFs are supported. Our first check used PFs only, so the feature could never have
appeared.

The `enable_vnet` devlink parameter is a useful proxy: `mlx5_devlink_vnet_params_register()`
returns early on `!mlx5_vnet_supported(dev)`, so the parameter's absence means the driver
already decided the function is unsupported.

---

## 4. The hardware does support kernel vDPA

Creating one VF at runtime — no reboot, no firmware write:

```bash
cat /sys/class/net/enp13s0f0np0/device/sriov_totalvfs   # 16
echo 1 > /sys/class/net/enp13s0f0np0/device/sriov_numvfs

ls /sys/bus/auxiliary/devices/        # mlx5_core.vnet.2 appears
devlink dev param show | grep -A3 enable_vnet
# enable_vnet type generic cmode driverinit value true
```

**All four gates pass on a VF**, including the two firmware capability checks. The BF3
firmware advertises virtio-net queue and vDPA-emulation support. Teardown is
`echo 0 > .../sriov_numvfs`.

An external Scalable Function created on the Arm (`mlxdevm port add ... controller 1`)
also surfaces on the host's auxiliary bus, confirming that architecture works — but it
exposes no `enable_vnet` and produces no `vnet` device, so the SF route does not reach
vDPA on this setup.

---

## 5. The blocker: the shipped module is a placeholder

```bash
ls -l /sys/bus/auxiliary/devices/mlx5_core.vnet.2/driver   # does not exist
ls /sys/bus/auxiliary/drivers/ | grep vnet                 # nothing registered
```

```bash
zstd -d -f mlx5_vdpa.ko.zst -o stub.ko && modinfo stub.ko
```

```
description:  mlx5_vdpa dummy kernel module
depends:      mlx_compat
signer:       dh5 Secure Boot Module Signature key
```

6370 bytes uncompressed, depends on `mlx_compat` rather than `mlx5_core`, no
`vdpa_register_device` or `auxiliary_driver_register` symbols. Locally signed, so DKMS
built it on this host — `dpkg -S` finds no owning package, as expected for
`updates/dkms/`.

**NVIDIA's own module description says "dummy."** That is not our inference.

`vdpa.ko` and `vhost_vdpa.ko` are the real stock modules. `mlx5_vdpa` is the only stubbed
link in the chain.

### This is a general OFED technique, not vDPA-specific

Other modules in the same DKMS output are the same size:

```
mlx5_core.ko.zst    1378565      <- real
mlx5_vdpa.ko.zst       1802      <- stub
irdma.ko.zst           1792      <- stub
nvme-rdma.ko.zst       1802      <- stub
rdma_rxe.ko.zst        1803      <- stub
rpcrdma.ko.zst         1800      <- stub
```

NVIDIA has used this pattern before: when OFED broke CIFS on RHEL 8.4/8.5, the fix was a
dummy module so CIFS would be disabled after OFED installation. MLNX_OFED release notes
also carry a known issue advising `mlx5_vdpa` be blacklisted, noting that this prevents
the inbox module from loading.

The most likely purpose is ABI safety — stopping inbox modules binding to OFED's
`mlx5_core`. That reading is a hypothesis; NVIDIA does not state it.

---

## 6. Two different routes to the same stub

**dh5 (DOCA 3.5):** `drivers/vdpa/mlx5/Makefile` reads `mlx5_vdpa-y := vdpa_main.o`, and
`vdpa_main.c` line 41 is literally:

```c
MODULE_DESCRIPTION("mlx5_vdpa dummy kernel module");
```

It includes only `module.h`, `init.h` and `errno.h`. The file named like the real driver
*is* the placeholder. The build log confirms a clean compile of `vdpa_main.o` with no
fallback triggered.

**dh2 (DOCA 2.7):** a genuine fallback. `ofed_scripts/configure` sets `HAVE_VDPA_SUPPORT`
only if `struct vdpa_dev_set_config` has a `device_features` field. Kernel 5.15's
`vdpa.h` does not, so configure sets `CONFIG_MLX5_VDPA_NET_DUMMY` and the Makefile builds
`mlx5_vdpa_dummy.o`. The make.log shows both lines.

So a newer kernel might flip dh2's build — but not dh5's, whose source is hollow
regardless of kernel. On dh5, kernel 6.8 *does* have `device_features` (line 113 of
`vdpa.h`) and the module is still a stub.

---

## 7. Why testing on BF2 does not help

BF2 was considered because it is older and more mature, and because OVS-DOCA runs on it
too. It does not solve this:

- **BF2 + DOCA-Host** → same `mlnx-ofed-kernel-dkms`, same result. Confirmed on dh2.
- **BF2 + MLNX_OFED 24.10** (last standalone release, Oct 2024) → source extracted and
  inspected. Same three gates, nothing defining `CONFIG_MLX5_VDPA_NET`:
  ```
  ofed_scripts/Makefile:56:              obj-$(CONFIG_MLX5_VDPA_NET) += drivers/vdpa/mlx5/
  ofed_scripts/generate_dkms_conf.sh:65: if is_conf_set CONFIG_MLX5_VDPA_NET
  .../mlx5/core/dev.c:114:               if (!IS_ENABLED(CONFIG_MLX5_VDPA_NET))
  ```
- **DOCA 3.5 for RHEL 9** → ships `mlx5_vdpa_dummy.c` alongside `vdpa_main.c`, same gate
  in `dkms.conf`. Not distro-specific either.

The card was never the variable. The only configuration where kernel `mlx5_vdpa` is real
is the **inbox** kernel driver stack — and that means no DOCA-Host on the host, which
NVIDIA states is mandatory for BF3.

Mixing is not possible: the inbox module is built against inbox `mlx5_core` and will not
load against OFED's. A forum report shows exactly this failure —
`mlx5_vdpa: disagrees about version of symbol mlx5_db_free` after an OFED upgrade. Do not
force-load the preserved `original_module` copy.

---

## 8. Forum evidence

A BlueField-2 user on Ubuntu kernel 5.15 reported working kernel vDPA — vdpa devices
created on both VF and SF, `/dev/vhost-vdpa-*` in use, and a VM running on the host
successfully (their crash only occurred inside a container). Stack traces show real
driver functions from `[mlx5_vdpa]`.

**Their driver stack is not stated in the thread.** Given our dh2 result — same card,
DOCA installed, stub built — the consistent reading is that they were on inbox drivers.
NVIDIA's reply did not engage technically. This is the only "it worked somewhere"
evidence found, and it should be cited with that caveat.

---

## 9. What NVIDIA documents instead

From *OpenvSwitch Acceleration — OVS in DOCA*: when vDPA is used, the data plane is
established between the SR-IOV VF and the standard virtio driver in the VM, while the
**control plane is managed on the host by the vDPA application**.

"Application", not kernel module. NVIDIA's vDPA for BlueField is the DPDK one. The same
page advises OVS-DOCA for best performance and states that the DPDK and Kernel DPIFs are
maintained mainly for backward compatibility and are not planned to receive new features.
vDPA is described for ConnectX-6 Lx/Dx and BlueField-2 and later — BF2 and BF3 treated
identically.

The `dpdkvdpa` port configuration is documented only on the **OVS-DPDK** page:

```bash
ovs-vsctl add-port br0 vdpa0 -- set Interface vdpa0 type=dpdkvdpa \
  options:vdpa-socket-path=<sock> \
  options:vdpa-accelerator-devargs=<vf pci id> \
  options:dpdk-devargs=<pf pci id>,representor=[id]
```

On BlueField this splits across both sides: the Arm bridge carries the PF and
representor, the host bridge carries the `dpdkvdpa` port and the vhost-user socket.
Hardware vDPA is the default with automatic fallback to software vDPA; check with
`ovs-ofctl -O OpenFlow14 dump-ports` and look for `hw-mode`.

NVIDIA states OVS-DOCA preserves the same data interfaces "(e.g., vdpa, VF passthrough)"
as OVS-DPDK — **but never documents the vDPA configuration on any OVS-DOCA page.** That
gap is unresolved.

---

## 10. Current state of our Arm

```bash
ovs-vswitchd --version
# ovs-vswitchd (Open vSwitch) 3.5.0052 / RELEASE 26.07-based-3.3.6
# DPDK 26.03.0 / DOCA 3.5.0098

ovs-vsctl get Open_vSwitch . other_config     # {hw-offload="true"}  -- no doca-init
ovs-vsctl list bridge | grep datapath_type    # "" on both bridges
ovs-appctl dpif/show                          # system@ovs-system
```

The Arm is running **OVS-Kernel with TC offload**, not OVS-DOCA. Offload is working
(62% of bytes, 16.6% of packets offloaded).

The vDPA machinery is present in the running binary:

```bash
strings $(which ovs-vswitchd) | grep -iE "vdpa"
# dpdkvdpa
# vdpa-accelerator-devargs
# vdpa-socket-path
# vdpa_mlx5
# vdpa_mlx5_pmd_info
```

So `dpdkvdpa` and the DPDK mlx5 vDPA PMD are compiled in on a current DOCA 3.5 build.
Testing it requires a `datapath_type=netdev` bridge, which `ovsbr1`/`ovsbr2` are not.

---

## 11. Conclusions

1. **Kernel vDPA cannot be enabled through supported means.** DOCA-Host ships a
   placeholder `mlx5_vdpa` on Ubuntu and RHEL, across DOCA 2.7, 3.4 and 3.5, and the same
   gate exists in the last standalone MLNX_OFED. No configure option sets
   `CONFIG_MLX5_VDPA_NET`.
2. **The hardware is not the limitation** — proven by `mlx5_core.vnet.2` with
   `enable_vnet=true` on a VF.
3. **Switching to BF2 does not change this.** Verified on dh2 and in MLNX_OFED 24.10
   source.
4. **This is a DOCA packaging decision**, deliberate (the description string says
   "dummy") and consistent with NVIDIA's documented architecture, where vDPA is the DPDK
   application.

**Not established, and should not be claimed:** that NVIDIA states kernel vDPA is
unsupported on BF3. No such statement was found — only its absence from documentation,
plus the placeholder itself.

---

## 12. Open questions

- Is the placeholder intentional policy or an artifact? Only NVIDIA can answer.
- Does `dpdkvdpa` work on an OVS-**DOCA** bridge, or only the OVS-DPDK datapath that is
  being retired? NVIDIA claims vDPA is preserved but documents it nowhere for OVS-DOCA.
- Should our Arm be running OVS-DOCA rather than OVS-Kernel, given the blueprint?
- Would a newer kernel flip dh2's build to the real driver? Plausible, untested, and it
  would not transfer to dh5.

## 13. Implications for the checklist

The literal wording — `/dev/vhost-vdpa` device nodes and a guest over `vhost-vdpa` —
cannot be met with supported packages. Every available alternative delivers the same
capability (stock virtio-net guest, hardware datapath, live-migration friendly) over a
**vhost-user socket** instead. That is a substitution to be agreed, not assumed.

## References

- [[OpenvSwitch Acceleration — OVS in DOCA](https://networking-docs.nvidia.com/doca/archive/3-2-3/openvswitch-acceleration-ovs-in-doca)](https://networking-docs.nvidia.com/doca/archive/3-2-3/openvswitch-acceleration-ovs-in-doca)
- [[OVS-Kernel Hardware Acceleration](https://networking-docs.nvidia.com/doca/archive/3-2-3/ovs-kernel-hardware-acceleration)](https://networking-docs.nvidia.com/doca/archive/3-2-3/ovs-kernel-hardware-acceleration)
- [[Virtio Acceleration through Hardware vDPA](https://networking-docs.nvidia.com/doca/archive/3-4-0/virtio-acceleration-through-hardware-vdpa)](https://networking-docs.nvidia.com/doca/archive/3-4-0/virtio-acceleration-through-hardware-vdpa)
- [[BlueField Scalable Functions](https://networking-docs.nvidia.com/doca/archive/3-4-0/bluefield-scalable-functions)](https://networking-docs.nvidia.com/doca/archive/3-4-0/bluefield-scalable-functions)
- NVIDIA forum: *Run VM with vDPA interface inside container cause host crash randomly* — BF2 kernel vDPA in use
- NVIDIA forum: `mlx5_vdpa: disagrees about version of symbol mlx5_db_free` — inbox/OFED ABI mismatch