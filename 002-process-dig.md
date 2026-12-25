# strace (sudo required, slows the system)

trace a program's runtime behaviour, what kind of systemcall they are calling, what the hell they are doing


#### live tail strace

```bash
sudo strace -tttT -p {PID} # -ttt time since epoc, -T syscall time
```
![alt text](assets/images/image-5.png)

sync() -> system call
= 0 -> return value
<0.000278> -> syscall exec duration, in  seconds
but the stream is super fast, sometimes we only want syscll stats (which one how many times)


```bash
sudo strace -c -f -p {PID}  #-c -> count calls, -f -> follow children/threads (optional), -p {PID} (PID must come right after -p)
# Ctrl+C to stop and print the summary
``` 

![alt text](assets/images/image-6.png)

- %time -> total time spend during strace lifecycle

- usecs/call -> no of microseconds on avg in each call
- calls -> calls count
#you can also sort by time or calls

#### you can also sort the output based on time or calls

```bash
sudo strace -c -S time -p {PID} #by time %

sudo strace -c -S calls -p {PID} #by calls count
```

# ltrace (sudo required)

Sometimes the process is burning CPU **without making system calls**, e.g. a tight loop calling sqrt or other libc functions. `stress -c 10` shows almost nothing in strace. In that case, we use ltrace to see library calls.

Note: **ltrace** can only trace calls into dynamically linked (shared) libraries; it can't see functions statically linked at compile time (e.g. most Go binaries). **strace** has no such limit: it traces system calls at the kernel boundary, whatever the linking.

For pure CPU burn, `perf top -p {PID}` (see below) is usually the faster answer.

```bash
sudo ltrace -c -p {PID} 
```

![alt text](assets/images/image-7.png)

same as strace, instead of syscalls we can see libcalls, dynamic shared library calls, this stress -c 1 has no syscall, syscall  is clear



# pidstat -> get I/O and CW info per process


### get I/O operations based on PID
```bash
pidstat -d -p {PID} 1 #-d -> disk , 1 -> refresh intervalclear
# add -t for per thread stats
```


![alt text](assets/images/image-8.png)




### *__get CW info based on PID (important)__*

```bash
pidstat -p {PID} -w
```
![alt text](assets/images/image-9.png)


cswch/s -> voluntary context switches, Sleep(), IO_wait(), read()...

nvcswch/s -> non-voluntary, time slice expired, high priority takeover, resource limits. This indicates CPU being overloaded, remember preemtive scheduling ?



### Perf Record -> Application runtime analysis

```bash
sudo perf top -p {PID}                          # live view of hottest functions

sudo perf record -F 99 -g -p {PID} -- sleep 30  # sample at 99Hz with call stacks for 30s
sudo perf report --stdio                        # show the generated report
```

Bonus: turn `perf record -g` output into a flame graph with Brendan Gregg's FlameGraph scripts (`stackcollapse-perf.pl` + `flamegraph.pl`). Wide bars = where the CPU time goes.

### /proc -> everything about a process, no tools needed

```bash
cat /proc/{PID}/status        # state, threads, VmRSS, voluntary/nonvoluntary ctxt switches
cat /proc/{PID}/limits        # effective ulimits (open files etc.)
ls /proc/{PID}/fd | wc -l     # open file descriptors count
cat /proc/{PID}/stack         # kernel stack (sudo), handy for a process stuck in D state
cat /proc/{PID}/cgroup        # which cgroup / container / systemd service it belongs to
```

