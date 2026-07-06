# Altering Process Priorities

Nice values range from **-20** to **+19**.

A more negative nice value means a higher priority.

## Start a new process with a given priority

```bash
nice -n 10 myprogram
```

## Change the nice value for an already running process

```bash
renice -n -5 -p 1234
```

## Show nice value with ps/top

```bash
ps -eo pid,comm,nice,cls --sort=nice

ps -eo pid,comm,nice,cls | grep -v grep | grep -e PID

top -o NI
```
