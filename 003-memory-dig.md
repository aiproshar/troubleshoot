# Very First Step, run free


```bash
free -h
```

Read the **available** column, not free. Linux uses spare RAM as page cache, so "free" is always low on a healthy box. available = free + cache the kernel can reclaim.

More detail:

```bash
cat /proc/meminfo | egrep "MemTotal|MemAvailable|Cached|Dirty|Slab|SReclaimable|SUnreclaim|AnonPages|HugePages"
slabtop -o | head -20     # kernel memory: big SUnreclaim growth = possible kernel leak
```




### Kernel OOMKILL events


If the system is in memory pressure

```bash
sudo dmesg -H --follow | grep -i "killed process"
```
By this we can track when a process is killed (OOM killed)
![alt text](assets/images/image-10.png)

```bash
journalctl -k --since "1 hour ago" | grep -iE "out of memory|oom"   # same, from the journal, survives dmesg buffer wrap
```

### System OOM vs cgroup (container / service) OOM

The log line tells you which one:
- `Out of memory: Killed process ...` -> **whole system** ran out of RAM.
- `Memory cgroup out of memory: Killed process ...` -> the process hit **its own cgroup limit** (container memory limit, systemd `MemoryMax=`, Kubernetes `limits.memory`). The host may have lots of free RAM. Fix = raise the limit or fix the app, not "add RAM to the host".

```bash
cat /proc/{PID}/cgroup                                   # which cgroup
cat /sys/fs/cgroup/<path>/memory.max                     # limit (cgroup v2)
cat /sys/fs/cgroup/<path>/memory.current                 # usage now
grep oom /sys/fs/cgroup/<path>/memory.events             # oom / oom_kill counters
systemd-cgtop                                            # top, but per cgroup
```

Who will the OOM killer pick? Highest `/proc/{PID}/oom_score`. You can bias it with `oom_score_adj` (-1000 = never kill, e.g. for sshd / critical agents).


### check are we using swap, how much left

```bash
swapon -s #summary
```

### PID Stat memory analysis (Most important)

```bash
pidstat -p {PID} -r 1 --human
# -r -> memory 1 -> interval --human = more human friendly
```

![alt text](assets/images/image-13.png)

VSZ -> virtual size
RSS -> Resident size

- minflt/s -> minor faults: the page **is already in RAM** (e.g. in page cache, or a fresh zero page) but wasn't mapped into this process yet. No disk I/O, cheap. High numbers are normal for apps allocating memory.
- majflt/s -> major faults: the page is **not in RAM**, the kernel had to read it from disk, either from swap (memory pressure) or from a file not in page cache. Expensive. Sustained majflt + swap si/so = memory pressure.

### Memory leak check

RSS growing steadily over time while load is flat = likely leak.

```bash
pidstat -r -p {PID} 60          # sample once a minute, watch RSS trend
ps -eo pid,rss,vsz,cmd --sort=-rss | head    # top memory users right now
```

### Pressure, not just usage

```bash
cat /proc/pressure/memory       # some/full avg10: % time tasks stalled on memory (reclaim, swap-in)
```