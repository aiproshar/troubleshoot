
# The Basic Observability for first 60 seconds

Whenever we need to execute an investigation, we first run these. These are an overview to the whole system. From the very first 60 seconds, we need to have a general understanding of what's wrong (or even if anything is wrong), and then deep dive to related section (Network stack, device stack, kernel...)



## uptime

input

```bash
uptime
```
![alt text](assets/images/image-2.png)

```bash
 ---------- load average: {1 minute}, {5 minute}, {15 minute}
```

CPU initial check, are we bottlenecking CPU recently. Compare against the core count (`nproc`): load 8 on 32 cores is fine, load 8 on 2 cores is not.

**Linux gotcha:** load average counts runnable tasks **plus tasks in uninterruptible sleep (D state, usually waiting on disk/NFS)**. So "high load but CPU is idle" usually means an I/O problem, not a CPU problem. Check `vmstat` column `b` and `ps -eo state,pid,cmd | grep "^D"`.

Compare 1 / 5 / 15 min: 1 min >> 15 min = problem is getting worse right now, 1 min << 15 min = it's recovering.


## top (avoid htop)

Real time Process view with CPU global view, MEM global view, and per process stats

Press "H" to switch to thread view

![alt text](assets/images/image.png)

First Line: From uptime
Second: Running and sleep monitor. "H" to switch to threads.

```bash
top -c -d 1 #interactive mode, -c -> full command line, -d -> refresh time in seconds (1, 2, 3 or even 0.1)

# 1 -> individual cpu display toggle(mpstat)
# t -> cycle cpu display modes
# m -> cycle memory display modes
# H (CAPS lock and h) -> thread view toggle
# V -> tree view toggle


#--------------------Sorting Keys, More imp-----------#
# P -> sort by CPU usage
# M -> sort by Mem Usage
# T -> running time
```

**zombie vs orphan**
- zombie -> child has already exited, but the parent hasn't called `wait()` to collect its exit status. It uses no CPU/memory, only a PID slot. You **can't kill a zombie** (it's already dead) -> fix or restart the parent; once the parent dies, init (PID 1) adopts and reaps them.
- orphan -> parent died while the child is still running; init adopts it. Not a problem by itself.

```bash
ps -eo pid,ppid,state,cmd | awk '$3=="Z"'   # list zombies + their parent PID
```

CPU line (`%Cpu(s)`):
- us -> user space
- sy -> system / kernel space
- ni -> user space, but niced (low priority) processes
- id -> idle, running PID 0 (kernel idle task). One per Thread, bound to CPU, all tasks have the same PID 0 (only exception)
- wa -> I/O wait: CPU was idle **while block I/O (disk) was outstanding**. Network waits and keyboard input are NOT counted here. High wa = go to iostat.
- hi -> hardware interrupts (NIC, disk controller, timer...)
- si -> software interrupts (softirq): deferred kernel work, mostly **network packet processing (NET_RX/NET_TX)**, timers, block I/O completion. High si usually = heavy network traffic -> check `/proc/softirqs` and `mpstat` %soft per core.
- st -> **steal time: time this VM wanted CPU but the hypervisor ran something else.** Only non-zero inside a VM. High st = noisy neighbours / overcommitted host, nothing you can fix from inside the guest. (Very important for VM / cloud work.)

MiB Mem: Physical Memory
- total: actual physical memory available to system
- free: completely unused, immediately available (doesn't include buffer, cache)
- used: in use by processes + kernel
- buff/cache: buffers (block device metadata) + page cache (file contents kept in RAM, for faster access, no going disk). The kernel drops this when apps need memory.
- **avail Mem: the number to look at.** Estimate of memory available for new apps without swapping (free + reclaimable cache). Low "free" is normal on Linux, low "avail" is a problem.


## mpstat

Check if we getting hogged in any single thread process



```bash
mpstat -P ALL 1 # All cores info, update 1 sec
```

![alt text](assets/images/image-4.png)

- irq -> % time servicing hardware interrupts
- soft -> % time servicing softirqs
- steal -> % stolen by the hypervisor (see top `st`)

One core at 100% %soft while others are idle = all NIC interrupts landing on one CPU -> check IRQ affinity / RSS (`cat /proc/interrupts`).

## vmstat (use dstat if available)

```bash
vmstat -S m -w 1  # -S m -> unit MB, -w -> wide output, 1 -> refresh time
```
![alt text](assets/images/image-1.png)

Note: the first line is the average since boot, ignore it and read from the second line.

### procs
- r -> runnable processes (running + waiting for CPU). r consistently > number of cores = CPU saturation
- b -> blocked processes: in uninterruptible sleep (D state, usually disk I/O)
### memory
- swapd virtual memory swapped
- free idle memory
- buff -> raw blocks, metadata
- cache Memory used as page cache

### swap section
- si -> swap in: pages read back from swap into memory
- so -> swap out: pages written from memory to swap (memory pressure)
- Non-zero swapd alone is OK (old idle pages). **Continuous si/so > 0 is the red flag.**

### I/O section

- bi -> block in, blocks received from disks, read activity
- bo -> block out, disk write activity

### *System || most Important*

- in -> interrupts per second (includes the timer tick)
- cs -> context switches per second

Interrupt handled and returns to same process = no context switch
Interrupt wakes up higher priority process = context switch occurs

**There is no universal "healthy" number** for in / cs, it depends on core count, workload (a busy network box does 100K+ easily) and kernel. What matters is the **change from this machine's baseline** -> compare with history (`sar -w`, `sar -I SUM`, or your Prometheus/Grafana node metrics). A sudden jump in cs with high `sy` = lock contention or too many threads; then use `pidstat -w` to find who.

### cpu section -> same as top


# iostat

I/O devices with detailed activity

```bash
iostat -xmdz # x->extended m->MiB d->device stats only z->zero suppress (remove device with zero activity)
```
```bash
iostat -xmdz 1 #refresh every second but no screen clear, use watch -n 1 if needed
```

![alt text](assets/images/image-3.png)

#### Read Ops
- r/s -> read per sec
- *__rMB/s -> read Megabytes per sec__*
- rrqm/s -> read request merged per sec/absolute
- %rrqm -> read request merged percent/relative
- *__r_await->read request average time wait in ms (1-2 ms for SSD, ~20 HDD)__*
- rreq-sz -> read req size in  KB


#### Write Ops
- w/s -> write per sec
- *__wMB/s -> write MiBs per sec__*
- wrqm/s -> write request merged per sec
- %wrqm -> write req merged percent
- *__w_await->write request average time wait in ms (2-5 ms for SSD, ~30 HDD)__*
- wreq-sz -> write req size in  KB

### discarded Ops -> ignore (d/s, dMB/s, dareq-sz)

### Overall metrics (rightmost side)

 - f/s -> flush(sync()) operation per second
 - f_await -> flush wait time
 - *__aqu-sz -> average queue size (requests in flight + waiting). Growing queue + growing await = device saturated__*
 - %util -> % of time the device had at least one request in flight.
   - On a single HDD, ~100% means saturated.
   - **On SSD / NVMe / RAID / cloud volumes it is misleading**: they serve many requests in parallel, so 100% util can still have plenty of headroom. Judge these by **await + aqu-sz** (and the volume's IOPS/throughput limit), not %util.

**Rule of thumb:** look at await first (is it slow?), then aqu-sz (is it queuing?), then r/s, w/s, MB/s vs the device's known limits (is it at its ceiling?).

# Bonus: Pressure Stall Information (PSI), kernel 4.20+

One file per resource telling you **% of time tasks were stalled waiting** for CPU / memory / I/O. Great one-shot answer to "what is this box short of?"

```bash
cat /proc/pressure/cpu /proc/pressure/memory /proc/pressure/io
# some avg10=12.00 -> 12% of the last 10s at least one task was stalled
# full avg10=5.00  -> 5% of the time ALL non-idle tasks were stalled (really bad)
```

Also per cgroup (containers / systemd services): `/sys/fs/cgroup/<group>/cpu.pressure` etc.

# Bonus: sar -> "what happened at 3am?"

The tools above show **now**. For the past, `sar` (sysstat package) keeps history if collection is enabled.

```bash
sar -u -f /var/log/sysstat/sa04      # CPU on the 4th of the month (path is /var/log/sa/ on RHEL)
sar -r                               # memory
sar -d -p                            # disks
sar -n DEV                           # network interfaces
sar -q                               # run queue + load average
```





