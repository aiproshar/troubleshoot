# systemd 

### Systemd is the process with PID 1, the very very first program to run

units in systemd are resources that it's able to manage. Example service, timer, mounts...

We will be focusing mainly on services, its a type of unit


## Then What is systemctl ?

Its the way we interact with systemd. Lets go to example


Lets install nginx

```bash
sudo apt install nginx

systemctl status nginx
```

![alt text](assets/images/image-24.png)


### systemd commands

```bash
# restart a process, example: we updated our conf or certificate
systemctl restart nginx

# reload a service, configuration. Example nginx reloads
# All connections remain alive, and new config takes effect
# not all services support reload, it has to be defined on unit file
systemctl reload nginx

#stop a service: runs ExecStop= if defined, otherwise sends SIGTERM (KillSignal=),
#then SIGKILL if it's still alive after TimeoutStopSec= (default 90s)
systemctl stop nginx

#send a signal to all processes of the service. Default signal is SIGTERM, NOT SIGKILL
systemctl kill nginx
#force kill
systemctl kill -s SIGKILL nginx

#creates a symlink, enables for boot (--now also starts it immediately)
systemctl enable --now docker

#disable upon boot
systemctl disable docker

#troubleshooting helpers
systemctl --failed                  # which units failed
systemctl cat nginx                 # the unit file actually in use, including drop-ins
systemctl show nginx -p Restart,NRestarts,MemoryMax,LimitNOFILE   # effective values
systemd-analyze blame               # slow boot? which unit took longest
systemd-analyze verify /etc/systemd/system/myservice.service       # lint a unit file


#reloading the systemctl
# run this after making any changes to unit files, this makes sure
# changes are counted into

systemctl daemon-reload
```

### but where do these unit files live ?

(based on priority)

- /etc/systemd/system

- /run/systemd/system

- /lib/systemd/system (or /usr/lib/systemd/system)

Don't edit files in /lib, they get overwritten by package updates. Use a drop-in instead:

```bash
sudo systemctl edit nginx    # creates /etc/systemd/system/nginx.service.d/override.conf
```

Example unit file

**Note:** in unit files `#` is only a comment **at the start of a line**. A comment after a value (`Requires=docker.service  # hard dep`) becomes part of the value and breaks it. So all comments below are on their own line.

```ini
[Unit]
Description=My Critical Service
Documentation=https://docs.example.com

# Dependency ordering. After= = order only, Wants= = soft dependency, Requires= = hard dependency
After=network-online.target docker.service postgresql.service
Wants=network-online.target
# Hard dependency: stops/fails if docker stops/fails
Requires=docker.service

# For mount-dependent services
RequiresMountsFor=/data /var/log

# Start rate limiting lives in [Unit]: max 5 starts within 300s, then the unit is marked failed
StartLimitIntervalSec=300s
StartLimitBurst=5

[Service]
Type=simple
# Pre-flight checks
ExecStartPre=/usr/local/bin/pre-check.sh
ExecStart=/usr/bin/myservice
# Post-start actions
ExecStartPost=/usr/local/bin/notify.sh
ExecReload=/bin/kill -HUP $MAINPID

# Restart policy - CRUCIAL for production
# Options: no, on-success, on-failure, on-abnormal, on-watchdog, on-abort, always
Restart=on-failure
# Wait before restart
RestartSec=10s

# Timeouts
TimeoutStartSec=90s
TimeoutStopSec=90s

# Resource limits (applied via cgroups / rlimits)
LimitNOFILE=65536
LimitNPROC=4096
# Hard memory cap (cgroup v2). MemoryLimit= is the deprecated cgroup v1 name
MemoryMax=2G
CPUQuota=200%

# Environment
Environment="LOG_LEVEL=info"
EnvironmentFile=/etc/myservice/env

# User/Group
User=myservice
Group=myservice

# Working directory
WorkingDirectory=/opt/myservice

[Install]
# Standard multi-user target (old runlevel 3)
WantedBy=multi-user.target
```

After editing: `sudo systemctl daemon-reload && sudo systemctl restart myservice`.

### Service keeps restarting / won't start: checklist

```bash
systemctl status myservice           # last log lines + exit code / signal
journalctl -u myservice -b --no-pager | tail -50
systemctl show myservice -p NRestarts,Result,ExecMainStatus
```

- `status=203/EXEC` -> binary path wrong or not executable
- `status=217/USER` -> User= doesn't exist
- `start-limit-hit` -> crashed too often within StartLimitIntervalSec; fix the cause, then `systemctl reset-failed myservice`
- `code=killed, signal=KILL` + OOM in journal -> hit MemoryMax / cgroup OOM (see 003)



# logs and journalctl

### Default logs location
```bash
/var/log

/var/log/boot.log -> last boot log
/var/log/auth.log -> sshd / sudo / login log (RHEL: /var/log/secure)
/var/log/syslog -> system events log (RHEL: /var/log/messages)
/var/log/kern.log -> kernel messages (Debian/Ubuntu)

/var/log/dmesg -> kernel ring buffer saved at boot (not on every distro)
```

We can use *__tail -f logfile.log__* to follow a logfile. Example

```bash
tail -f /var/log/syslog
tail /var/log/dmesg

#but there is a dmesg binary which reads the live kernel ring buffer with color, YAY

dmesg -H        # -H -> human readable, paged, colored
dmesg -Tw       # -T -> wall clock timestamps, -w -> follow
dmesg -l err,warn   # only errors and warnings
```
 
## journalctl -> part of systemd 

Lets get all the logs from nginx

```bash
journalctl -xef -u nginx # -xefu will also work
# x -> add explanation text for known messages
# e -> jump to end of log
# f -> follow, eqv to tail -f
```

We want last 4 hours of logs

```bash
journalctl -u nginx --since "4 hours ago"
journalctl -u nginx --since "2026-11-04 03:00" --until "2026-11-04 03:30"
```

More useful filters

```bash
journalctl -b -1 -p err          # errors from the PREVIOUS boot (why did it crash/reboot?)
journalctl --list-boots
journalctl -k                    # kernel messages only (= dmesg, but kept across reboots if persistent)
journalctl -p warning --since today
journalctl -u nginx -o json-pretty | less   # structured fields
journalctl --disk-usage
```

If `journalctl -b -1` says no previous boot, the journal is not persistent: create `/var/log/journal` (or `Storage=persistent` in `/etc/systemd/journald.conf`).

### cleaning up log files, on an emergency situation

```bash
sudo journalctl --vacuum-size=100M #only keep upto 100mb logs

sudo journalctl --vacuum-time=2d  #only keep last 2 days of logs

sudo journalctl --rotate     # Force rotation immediately
```



# logrotate

Automatically cleans up logs, as per configuration, designed for easy administration of logs

```bash
cat /etc/logrotate.conf #log rotate conf
```
but there is a directory called /etc/logrotate.d which contains all the logrotate conf for each service.

```bash
ls -l /etc/logrotate.d  
```
![alt text](assets/images/image-25.png)

lets dig deep to nginx configuration
```bash
cat /etc/logrotate.d/nginx
```
![alt text](assets/images/image-26.png)

/var/log/nginx/*.log
daily -> rotate once a day
rotate 14 -> keep 14 old files (with daily = 14 days of history)
compress / delaycompress -> gzip old logs, but leave the most recent one uncompressed
missingok / notifempty -> don't error if missing, skip empty files
postrotate ... endscript -> signal nginx to reopen its log files (otherwise it keeps writing to the rotated, or deleted, file -> see "deleted but still open" in 004.2)
copytruncate -> alternative for apps that can't reopen logs: copy then truncate in place (can lose a few lines)

```bash
sudo logrotate -d /etc/logrotate.d/nginx   # dry run / debug, shows what it would do
sudo logrotate -f /etc/logrotate.d/nginx   # force a rotation now
```