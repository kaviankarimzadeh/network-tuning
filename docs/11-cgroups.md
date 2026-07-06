# Control Groups (cgroups)

Manage resource allocation for processes based on the PID values of the process, to partition
resources like CPU, memory, and I/O.

Control groups are used to set limits, priorities, or isolate the hardware resources of processes.

Using PID values offers a quick and convenient method to apply changes to a running process,
providing the ability to throttle a problematic process.

> The primary drawback is that the PID will change any time a service is cycled or the system is
> restarted, making this approach ineffective in the long run and potentially impacting other
> services.

## Manually interacting with a cgroup

Create the group first (cgroup v2 is a filesystem — a new directory automatically gets the
control files):

```bash
mkdir /sys/fs/cgroup/my_custom_group
```

Limit a group to 5% of one CPU:

```bash
echo "5000 100000" > /sys/fs/cgroup/my_custom_group/cpu.max
```

Add a process to the group:

```bash
echo <PID> | sudo tee /sys/fs/cgroup/my_custom_group/cgroup.procs
```

Other useful controls:

```bash
# limit memory usage (hard cap, bytes)
echo "500M" > /sys/fs/cgroup/my_custom_group/memory.max

# limit number of PIDs (processes/threads) the group can create
echo "100" > /sys/fs/cgroup/my_custom_group/pids.max

# throttle I/O for a group on a given device (major:minor from `lsblk -d -o MAJ:MIN`)
echo "8:0 rbps=10485760 wbps=10485760" > /sys/fs/cgroup/my_custom_group/io.max

# list which controllers are available/enabled at this level
cat /sys/fs/cgroup/cgroup.controllers
cat /sys/fs/cgroup/my_custom_group/cgroup.subtree_control

# see current usage for a group
cat /sys/fs/cgroup/my_custom_group/cpu.stat
cat /sys/fs/cgroup/my_custom_group/memory.current
```

## Managing cgroups through systemd (persistent, service-based)

Since PID-based cgroups don't survive a service restart, the persistent and supported way to
apply resource limits on RHEL is through systemd unit properties, which manage the same
underlying cgroup v2 controllers.

```bash
# set a persistent CPU/memory limit on a running service (written to a drop-in unit file)
systemctl set-property httpd.service CPUQuota=20% MemoryMax=500M

# set limits for a one-off/transient command, in its own scope
systemd-run --scope -p CPUQuota=10% -p MemoryMax=200M myprogram

# inspect the resulting cgroup properties for a unit
systemctl show httpd.service -p CPUQuota -p MemoryMax -p TasksMax
```

## Monitoring

```bash
systemd-cgtop
```

```bash
# view the full cgroup hierarchy as a tree
systemd-cgls

# view the cgroup a specific process belongs to
cat /proc/<PID>/cgroup
```
