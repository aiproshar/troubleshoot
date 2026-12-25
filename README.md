# troubleshoot

Linux troubleshooting HaXX: practical notes for diagnosing performance and reliability problems on Linux hosts and VMs.

Method: get an overview in the first 60 seconds, then dig into the resource that looks wrong. For every resource check **Utilisation, Saturation, Errors** (Brendan Gregg's USE method).

| File | Covers |
|---|---|
| [001-first-60-seconds.md](001-first-60-seconds.md) | uptime / load average, top (incl. steal), mpstat, vmstat, iostat, PSI, sar |
| [002-process-dig.md](002-process-dig.md) | strace, ltrace, pidstat, perf, /proc |
| [003-memory-dig.md](003-memory-dig.md) | free / available, system vs cgroup OOM, page faults, leaks |
| [004.1-network-dig.md](004.1-network-dig.md) | interface errors, ethtool, ss, retransmits, DNS, MTU, conntrack, tcpdump |
| [004.2disk-dig.md](004.2disk-dig.md) | disk space, inodes, deleted-but-open files, iotop, open file limits, disk errors |
| [005-short-lived-process.md](005-short-lived-process.md) | finding short-lived processes with perf |
| [006-systemctl_logs_jctl.md](006-systemctl_logs_jctl.md) | systemd, unit files, failing services, journalctl, logrotate |
| [007-vm-dig.md](007-vm-dig.md) | KVM / QEMU / libvirt, slow VMs, tuning, live migration, containers vs VMs |

## Quick decision tree

- **High load, CPU idle** -> D-state processes -> disk / NFS (004.2)
- **High %wa** -> iostat, iotop (001, 004.2)
- **High %si** -> network softirq (004.1)
- **High %st** -> hypervisor contention (007)
- **CPU 0% idle but no process at the top** -> short-lived processes (005)
- **Process killed** -> OOM: system or cgroup? (003)
- **df full, du disagrees** -> deleted open files (004.2)
- **Can't connect** -> DNS -> route -> port -> firewall/conntrack -> app (004.1)
- **Service flapping** -> systemctl status + journalctl (006)
=======
GNU/LINUX troubleshooting HaXX