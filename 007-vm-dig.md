# VM / KVM troubleshooting

KVM = kernel module that uses CPU virtualization extensions (Intel VT-x / AMD-V) to run guest code directly on the CPU.
QEMU = userspace process (one per VM, `qemu-system-x86_64` / `qemu-kvm`) that emulates devices and owns the VM's memory.
libvirt = management API + daemon (`libvirtd` / `virtqemud`) on top; `virsh` is its CLI. OpenStack Nova talks to libvirt.

So **each VM is just a Linux process on the host**. Everything in 001-006 (top, pidstat, perf, cgroups, OOM) works on it.

## Is virtualization even available?

```bash
egrep -c '(vmx|svm)' /proc/cpuinfo   # > 0 = CPU supports it (vmx = Intel, svm = AMD)
lsmod | grep kvm                     # kvm + kvm_intel / kvm_amd loaded?
ls -l /dev/kvm                       # must exist, else QEMU falls back to slow TCG emulation
virt-host-validate                   # libvirt's own checklist
```

## virsh basics

```bash
virsh list --all                 # all VMs and state
virsh dominfo vm1                # vCPUs, memory, state, autostart
virsh dumpxml vm1                # full definition: disks, NICs, CPU model, pinning, NUMA
virsh console vm1                # serial console (Ctrl+] to exit), works when network is broken
virsh domstats vm1               # cpu, balloon, vcpu, net, block stats in one shot
virsh domblklist vm1; virsh domiflist vm1
virsh vcpuinfo vm1               # which host CPU each vCPU is on
virsh vcpupin vm1                # current pinning
virsh numatune vm1               # NUMA memory policy
virsh domjobinfo vm1             # progress of a running migration / save
```

Logs:
- `/var/log/libvirt/qemu/<vm>.log` -> QEMU command line + why it failed to start / crashed. **First place to look.**
- `journalctl -u libvirtd` (or `virtqemud`) -> daemon side errors
- In OpenStack: `nova-compute` logs on the hypervisor

## Scenario: "VM won't start"

1. `virsh start vm1` error message + `/var/log/libvirt/qemu/vm1.log`
2. Common causes:
   - disk image missing / wrong permissions / wrong SELinux/AppArmor label (`ls -lZ` on the image)
   - not enough host memory, or hugepages requested but not available (`grep Huge /proc/meminfo`)
   - CPU model / feature in the XML not supported by this host (`virsh capabilities`, `virsh domcapabilities`)
   - `/dev/kvm` missing (see above)
   - network (bridge / OVS port) doesn't exist on this host
3. Guest starts but doesn't boot -> `virsh console vm1`, check bootloader / kernel panic / fsck prompt

## Scenario: "VM is slow, but the host looks fine"

Check from **both** sides.

**Inside the guest:**
- `top` -> **%st (steal)**. High steal = the vCPU is ready to run but the host isn't scheduling it -> host CPU overcommit / noisy neighbours.
- usual `iostat` / `vmstat`; high await inside guest but not on host = check the virtual disk path (cache mode, qcow2 backing chain, network storage)

**On the host:**
```bash
top -H -p $(pgrep -f "guest=vm1")      # per-thread view of the QEMU process: vCPU threads + I/O threads
pidstat -t -p {QEMU_PID} 1             # %wait column per thread = runnable but waiting for CPU
virsh domstats vm1 --vcpu --balloon
perf kvm stat live                     # VM exits by reason; huge exit rates = something misconfigured
cat /proc/pressure/cpu
```

Common causes:
- **CPU overcommit**: total vCPUs >> physical cores, all busy at once
- **NUMA misplacement**: vCPUs on one socket, memory on the other -> remote memory access. Check `numastat -c qemu`, `virsh numatune`, `virsh vcpupin`
- **Host swapping** VM memory (host `vmstat` si/so) or memory ballooning squeezing the guest
- **Noisy neighbour on shared storage / network**
- **Emulated devices** (e1000, IDE) instead of **virtio** (`virtio-net`, `virtio-blk` / `virtio-scsi`) -> check `virsh dumpxml`
- No hugepages -> more TLB misses for memory-heavy guests

## Performance knobs (know what and why)

| Knob | What it does | Why |
|---|---|---|
| CPU pinning (`<vcpupin>`) | vCPU always on the same host core | no migration across cores, cache stays warm, predictable latency |
| `emulatorpin` / iothreads | QEMU's own threads on separate cores | I/O emulation doesn't steal vCPU time |
| NUMA (`<numatune>`, guest NUMA topology) | keep vCPU and its memory on the same socket | avoid remote memory latency |
| Hugepages (2M / 1G) | back guest RAM with big pages | fewer TLB misses, can't be swapped |
| virtio | paravirtualized devices | guest knows it's virtual, far fewer VM exits than emulating real hardware |
| vhost-net | virtio-net datapath in the host kernel | skips QEMU userspace for every packet |
| SR-IOV | NIC exposes virtual functions passed directly to the VM | near line-rate networking; but breaks live migration |
| CPU model `host-passthrough` | expose real host CPU to guest | max performance; but you can only live-migrate to identical CPUs (`host-model` / named model = more portable) |
| Disk cache mode `none` | O_DIRECT, bypass host page cache | safe + predictable; `writeback` is faster but risks data loss on host crash |

Overcommit:
- **CPU**: common (e.g. 4:1), fine for idle-ish workloads, shows up as steal when everyone is busy
- **Memory**: risky. When the host runs out it swaps or the OOM killer **kills a QEMU process = a customer VM dies**. KSM (page dedup) and ballooning help but cost CPU / predictability
- **Disk**: thin provisioning (qcow2 / Ceph); risk = pool fills up and all VMs get I/O errors / pause

## Scenario: "live migration is stuck / never finishes"

Pre-copy migration: copy all RAM while the VM runs, then keep re-copying pages that got dirtied, then pause briefly and copy the last bit.
It never converges if the guest **dirties memory faster than the network can copy it**.

```bash
virsh domjobinfo vm1        # data remaining, dirty rate, iterations
```

Fixes:
- more bandwidth / dedicated migration network (`virsh migrate-setspeed`)
- allow longer final pause (`virsh migrate-setmaxdowntime`)
- **auto-converge** (throttle guest vCPUs) or **post-copy** (switch to the destination, fetch missing pages on demand; risk: if the network breaks mid-way the VM is lost)
- Other failure reasons: CPU model/features differ between hosts, storage not shared and no block migration, SR-IOV / passthrough devices attached

## Containers vs VMs (quick)

- Containers = processes isolated with **namespaces** (pid, net, mnt, uts, ipc, user) + limited with **cgroups**. Share the host kernel.
- VMs = own kernel on virtual hardware. Stronger isolation, more overhead.
- In between: Kata Containers / Firecracker microVMs -> container UX, VM isolation.

```bash
lsns                              # namespaces on the host
nsenter -t {PID} -n ip addr       # run a host tool inside a container's network namespace
cat /proc/{PID}/cgroup
```
