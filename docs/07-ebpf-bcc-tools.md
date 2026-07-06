# eBPF / BCC Tools

```bash
dnf install bcc-tools
cd /usr/share/bcc/tools
```

Available tools:

```
argdist       cpudist       ext4slower      javastat        nfsslower    ppchcalls    runqlen      tclobjnew   threadsnoop
bashreadline  cpuunclaimed  filegone        javathreads     nodegc       profile      runqslower   tclstat     tplist
bindsnoop     criticalstat  filelife        killsnoop       nodestat     pythoncalls  shmsnoop     tcpaccept   trace
biolatency    dbslower      fileslower      klockstat       numasched    pythonflow   slabratetop  tcpcong     ttysnoop
biolatpcts    dbstat        filetop         kvmexit         offcputime   pythongc     sofdsnoop    tcpconnect  vfscount
biopattern    dcsnoop       funccount       lib             offwaketime  pythonstat   softirqs     tcpconnlat  vfsstat
biosnoop      dcstat        funcinterval    llcstat         oomkill      rdmaucma     solisten     tcpdrop     virtiostat
biotop        deadlock      funclatency     mdflush         opensnoop    readahead    sslsniff     tcplife     wakeuptime
bitesize      deadlock.c    funcslower      memleak         perlcalls    reset-trace  stackcount   tcpretrans  wqlat
bpflist       dirtop        gethostlatency  mountsnoop      perlflow     rubycalls    statsnoop    tcprtt      xfsdist
cachestat     doc           hardirqs        mptcpify        perlstat     rubyflow     swapin       tcpstates   xfsslower
cachetop      drsnoop       javacalls       mysqld_qslower  phpcalls     rubygc       syncsnoop    tcpsubnet
capable       execsnoop     javaflow        netqtop         phpflow      rubyobjnew   syscount     tcpsynbl
cobjnew       exitsnoop     javagc          netqtop.c       phpstat      rubystat     tclcalls     tcptop
compactsnoop  ext4dist      javaobjnew      nfsdist         pidpersec    runqlat      tclflow      tcptracer
```

## Most useful tools

Out of the full list, these five cover the majority of day-to-day performance and troubleshooting
questions (process activity, file access, disk latency, network connections, and CPU usage):

### 1. `execsnoop` — trace new process execution

Shows every new process as it's `exec`'d, including short-lived processes that are too fast to
catch with `ps`/`top`. Useful for spotting unexpected or excessive process creation (e.g. a cron
job or script spawning far more processes than expected).

```bash
./execsnoop
```

```
PCOMM            PID    PPID   RET ARGS
sh               24788  24787    0 /bin/sh -c date
date             24789  24788    0 /bin/date
```

### 2. `opensnoop` — trace file opens

Shows every file a process opens, in real time. Useful for finding which config files, sockets,
or missing files an application actually touches.

```bash
# only show opens by a specific process name
./opensnoop -n mysqld
```

```
PID    COMM               FD ERR PATH
24801  mysqld             33   0 /var/lib/mysql/ibdata1
24801  mysqld             -1   2 /etc/my.cnf.d/missing.cnf
```

An `ERR` of `2` (`ENOENT`) pointing at a file the application expects to exist is an easy win to
spot with this tool.

### 3. `biolatency` — block I/O latency histogram

Summarizes disk I/O latency as a histogram, which is far more useful than an average, since it
shows whether latency is consistently slow or has occasional long-tail spikes (which
`iostat` averages can hide).

```bash
# 1 second intervals, 5 outputs
./biolatency 1 5
```

```
     usecs               : count     distribution
         0 -> 1          : 0        |                                        |
         2 -> 3          : 0        |                                        |
       ...
       128 -> 255        : 12       |****                                    |
       256 -> 511        : 89       |****************************************|
      1024 -> 2047       : 3        |*                                       |
```

### 4. `tcpconnect` / `tcplife` — trace TCP connections

`tcpconnect` shows every outbound TCP connection as it happens (source/destination, PID); `tcplife`
adds connection duration and throughput. Useful for tracking down unexpected outbound connections
or short-lived connection storms.

```bash
./tcpconnect
```

```
PID    COMM         IP SADDR            DADDR            DPORT
24855  curl         4  10.0.0.5         93.184.216.34    443
```

```bash
./tcplife
```

```
PID    COMM      LADDR           LPORT RADDR           RPORT TX_KB RX_KB MS
24855  curl      10.0.0.5        51820 93.184.216.34   443       1     6  128.30
```

### 5. `profile` — CPU profiler

Samples stack traces across all CPUs to show where CPU time is actually being spent (kernel and
userspace), without needing to instrument the application. Commonly piped into a flame-graph
generator for visualization.

```bash
# profile for 10 seconds, all CPUs
./profile 10
```

```
    process_one_work
    worker_thread
    kthread
    ret_from_fork
    - kworker/0:1
        3
```

The output is a folded set of stack traces with sample counts — the deepest, most frequent stacks
represent where the CPU is spending most of its time.
