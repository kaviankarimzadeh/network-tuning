# TuneD Profiles

Standard tuning service in RHEL designed to optimize performance and power consumption through
predefined or custom tuning profiles. It monitors hardware components like CPU and disks to
adjust settings such as sysctl parameters, I/O schedulers, and power management options.

## Core capabilities

- Static tuning
- Dynamic tuning
- Profile inheritance

## Common predefined profiles

- `balanced`
- `throughput-performance`
- `latency-performance`
- `virtual-guest`
- `powersave`

## Basic usage

```bash
dnf install tuned
systemctl enable --now tuned

tuned-adm list
tuned-adm active
tuned-adm profile <profile name>
```

Profiles location:

```bash
ls /usr/lib/tuned/profiles/
```

Other useful commands:

```bash
# recommend the best profile for this hardware/environment
tuned-adm recommend

# apply multiple profiles at once (merged together)
tuned-adm profile throughput-performance network-latency

# verify that the active profile's settings were actually applied
tuned-adm verify

# show detailed info about a specific profile (included plugins/settings)
tuned-adm profile_info <profile name>

# turn off tuning entirely (stop applying any profile)
tuned-adm off

# check the tuned service status/logs
systemctl status tuned
journalctl -u tuned
```

## Creating custom profiles

Create a directory in `/etc/tuned/` containing a `tuned.conf` file.

### Customizing a profile

Review a default TuneD profile and use it to create a custom profile that references another
profile, as well as containing specific commands.

```bash
tuned-adm profile_info

mkdir /etc/tuned/profiles/custom_profile
vi /etc/tuned/profiles/custom_profile/tuned.conf
```

Example `tuned.conf` that inherits from `throughput-performance` and overrides/adds a couple of
sysctl values:

```ini
[main]
summary=Custom profile based on throughput-performance
include=throughput-performance

[sysctl]
net.core.netdev_max_backlog=2000
vm.swappiness=10
```

Apply and verify it:

```bash
tuned-adm profile custom_profile
tuned-adm active
tuned-adm verify
```

### How `include` works

`include=<profile>` loads that profile as a base first; any sections/keys defined in the current
file (e.g. `[sysctl]`, `[cpu]`) are then merged on top and override matching keys from the
included profile. This is a real inheritance chain, not a one-time copy — the included profile
can itself `include=` another one, and it is resolved at apply time, so if the base profile
changes later, the custom profile picks up the change automatically.

### Available plugin sections

Besides `[main]` and `[sysctl]`, a profile can contain these plugin sections:

- **`[cpu]`** — CPU governor, `energy_perf_bias`, `min_perf_pct`/`max_perf_pct`, `no_turbo`
- **`[disk]`** — I/O scheduler (`elevator`), readahead, APM, spindown
- **`[vm]`** — `transparent_hugepages`
- **`[net]`** — NIC offload features, Wake-on-LAN
- **`[bootloader]`** — appends kernel boot command-line parameters (`cmdline=`); requires a reboot
- **`[scheduler]`** — CPU affinity/isolation for processes matching a regex, IRQ affinity,
  `isolated_cores`
- **`[script]`** — run arbitrary shell scripts on profile start/stop
- **`[sysfs]`** — set arbitrary `/sys` values (like `[sysctl]`, but for sysfs)
- **`[usb]`** — USB autosuspend
- **`[scsi_host]`** — SCSI host link power management policy
- **`[mounts]`** — mount option tuning (e.g. barrier)
- **`[audio]`** / **`[video]`** — codec/GPU power saving
- **`[modules]`** — load/unload kernel modules
