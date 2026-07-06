# Analysing System and Application Behaviour — Common Tools

## `ps` — process status

```bash
ps -ef
ps axu
ps axjf
ps -eo user,pid,%cpu,%mem,cmd
```

Other useful invocations:

```bash
# process tree (parent/child relationships)
ps -ef --forest
ps auxf

# sort by CPU usage, highest first
ps -eo pid,ppid,cmd,%cpu --sort=-%cpu | head

# sort by memory usage, highest first
ps -eo pid,ppid,cmd,%mem --sort=-%mem | head

# threads of a given process
ps -T -p <pid>

# show only processes for a given user
ps -u <user>

# full command line (not truncated)
ps -eo pid,cmd ww

# show process start time and elapsed running time
ps -eo pid,cmd,lstart,etime
```

## `top` — realtime view of processes

```bash
top -p <pid>
top -p 1 -n 5 > test.txt
```

Other useful options/keys:

```bash
# batch mode: non-interactive, useful for logging/scripting
top -b -n 1

# only show processes for a given user
top -u <user>

# refresh interval in seconds
top -d 2
```

Useful interactive keys:

- `1` — toggle per-CPU core stats
- `M` — sort by memory usage
- `P` — sort by CPU usage
- `T` — sort by running time
- `k` — kill a process
- `r` — renice a process
- `c` — toggle full command line
- `z` — toggle color
- `W` — save current settings to `~/.toprc`

## `htop` — realtime view of processes, allows scrolling vertically and horizontally

```bash
dnf install htop
htop
```

Other useful options:

```bash
# only show processes for a given user
htop -u <user>

# show a specific PID (and its children with -t)
htop -p <pid>

# start with a given sort column (e.g. PERCENT_CPU)
htop -s PERCENT_CPU
```

Useful keys:

- `F6` — sort by column
- `Shift+P` — sort by CPU%
- `Shift+M` — sort by memory%
- `Shift+T` — sort by time
- `F3` / `/` — search for a process
- `F4` — filter/incremental search process list
- `F5` — tree view (parent/child relationships)
- `F9` — kill a process (choose signal)
- `F7` / `F8` — decrease/increase nice value (renice) of selected process
- `Space` — tag a process (act on multiple tagged processes at once)
- `u` — filter by user
- `H` — toggle showing/hiding user threads
- `K` — toggle showing/hiding kernel threads
- `F2` — setup menu (customize meters, columns, colors)
- `F10` / `q` — quit

## `nmon`

Utility that can monitor system performance.

```bash
dnf install nmon
nmon
```

Useful interactive keys (toggle each on/off):

- `c` — CPU stats
- `m` — memory stats
- `d` — disk stats
- `n` — network stats
- `k` — kernel stats
- `t` — top processes
- `h` — help / list of all keys
- `q` — quit

### Capture mode (for later analysis)

```bash
# snapshot every <s> seconds, for <c> counts, output to a file in <dir>
nmon -f -s 5 -c 12 -m /var/log/nmon

# resulting file: <hostname>_<date>_<time>.nmon
```

The captured `.nmon` file can be converted to CSV or charted with tools like `nmon2csv` or
`nmonchart`.

## `glances`

```bash
python3.12 -m venv venv
source venv/bin/activate
pip install glances
```
