# Analysing System and Application Behaviour — Special Tools (sysstat)

Install with:

```bash
dnf install sysstat
```

## `mpstat`

Utility used to display processor info and statistics to standard output.

> `ALL` in the output means the average of all CPUs.

```bash
# cpu stats by CPU for all active CPUs
mpstat -P ALL

# cpu stats on a time interval (3 sec, repeat 5 times)
mpstat 3 5

# hardware interrupts by cpu
mpstat -I ALL
```

Other useful invocations:

```bash
# stats for a single CPU (e.g. CPU 0)
mpstat -P 0

# per-CPU interrupts, broken down by interrupt number, on an interval
mpstat -I CPU 2 5

# include timestamps compatible with scripting/log correlation
mpstat -P ALL -o JSON 2 5
```

## `iostat`

Utility to monitor system input/output statistics for devices and partitions.

```bash
# all disks
iostat
# extra stats for all disks
iostat -x
# only device (no cpu)
iostat -d
# only cpu
iostat -c
# interval (3 sec, repeat 5 times)
iostat -d 3 5
```

Other useful invocations:

```bash
# extended stats for a specific device
iostat -x /dev/sda

# show stats in megabytes instead of blocks/sectors
iostat -m

# show stats since boot only for the first report, human-readable sizes
iostat -xh

# NFS mount stats
iostat -n
```

## `vmstat`

Reports info about processes, memory, paging, block I/O, disk, and CPU activity.

- `r`: number of runnable processes
- `b`: number of processes blocked waiting for I/O to complete

```bash
vmstat
vmstat -t
vmstat -e 3 5
vmstat -d
# view event counters
vmstat -s
```

Other useful invocations:

```bash
# repeat every 2 seconds, forever, with a timestamp on each line
vmstat -n -t 2

# show sizes in megabytes instead of kilobytes
vmstat -S M

# active/inactive memory stats
vmstat -a

# slab info summary (memory used by kernel caches)
vmstat -m
```

## `pidstat`

Utility used to report on various stats used by a process.

```bash
pidstat -p ALL
pidstat -p <PID>
pidstat -C <process name>
pidstat -p <PID> -r 2 5
pidstat -t -C <process name> -l
pidstat -ruUdhl -C "process name"
```

Other useful invocations:

```bash
# CPU usage per process, on an interval
pidstat -u 2 5

# memory usage (RSS/VSZ) per process
pidstat -r

# disk I/O per process
pidstat -d

# context switches and migrations per process
pidstat -w

# stats per thread instead of per process
pidstat -t -p <PID>

# include process command name in output for easier filtering
pidstat -l
```

## `sar` (System Activity Report)

Utility used to display collected system activity counters.

```bash
systemctl status sysstat
```

> Needs to be active for a while to show data without specifying an interval.

```bash
sar -u 2 5
sar -F 2 5
sar -B
```

Other useful invocations:

```bash
# memory usage
sar -r 2 5

# swap usage/activity
sar -S 2 5

# network device stats (throughput, errors)
sar -n DEV 2 5

# network error stats
sar -n EDEV 2 5

# per-CPU stats (like mpstat)
sar -P ALL 2 5

# load average and run queue size
sar -q 2 5

# read historical data from today's log file
sar -f /var/log/sa/sa$(date +%d)

# read data for a specific past time range
sar -s 09:00:00 -e 10:00:00 -f /var/log/sa/sa05
```

## `sadf`

Utility used to display data collected by `sar`.

```bash
sadf /var/log/sa/sa05
sadf /var/log/sa/sa05 -- -r
```

Other useful invocations:

```bash
# output as CSV, semicolon-separated (easy to import into spreadsheets)
sadf -d /var/log/sa/sa05 -- -u

# output as JSON
sadf -j /var/log/sa/sa05 -- -r

# output for a specific time range
sadf -s 09:00:00 -e 10:00:00 /var/log/sa/sa05 -- -u
```
