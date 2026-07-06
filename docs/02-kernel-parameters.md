# Viewing and Modifying Kernel Parameters

Kernel parameters can change the functionality and performance available in the kernel, making
them a good place to start when looking to optimize system performance.

## Types of kernel parameters

- **Command line (boot time)**: parameters made available to the kernel at boot time, managed by
  the boot loader configuration.
- **Run-time**: parameters made available to the kernel after the boot process has completed.

Tools:

- `/proc/cmdline`
- `dmesg`
- `sysctl`

## Viewing command line (boot time) parameters

```bash
cat /proc/cmdline
# BOOT_IMAGE=(hd0,gpt1)/boot/vmlinuz-6.12.0-124.56.1.el10_1.x86_64 root=UUID=883bbe08-b3a5-4272-b599-a4191b4adc5f ro no_timer_check net.ifnames=0 console=tty1 console=ttyS0,115200n8 crashkernel=2G-64G:256M,64G-:512M

dmesg | grep "Command line"
# [    0.000000] Command line: BOOT_IMAGE=(hd0,gpt1)/boot/vmlinuz-6.12.0-124.56.1.el10_1.x86_64 root=UUID=883bbe08-b3a5-4272-b599-a4191b4adc5f ro no_timer_check net.ifnames=0 console=tty1 console=ttyS0,115200n8 crashkernel=2G-64G:256M,64G-:512M
```

## Viewing all run-time parameters

```bash
sysctl -a

sysctl -n net.ipv4.ip_default_ttl
# 64

# or
cat /proc/sys/net/ipv4/ip_default_ttl
# 64
```

## Modifying kernel parameters

Changes can be **temporary** or **persistent**.

### Temporary (takes effect immediately, lost on reboot)

```bash
sysctl net.ipv4.ip_forward=1

# or
echo "1" > /proc/sys/net/ipv4/ip_forward
```

### Permanent

```bash
sysctl -w net.ipv4.ip_forward=1 >> /etc/sysctl.conf
```

The change takes effect immediately — no reboot required.

> If you manually edit the file and remove/change the config, a reboot is needed for it to take
> effect. But if you use the `sysctl -w` command, it takes effect immediately as well as being
> persisted.

Alternatively, create a new file in `/etc/sysctl.d/` or `/usr/lib/sysctl.d/`. This normally
requires a reboot to take effect, unless you run:

```bash
sysctl -p /etc/sysctl.d/myfile.conf
```

Example:

```bash
cat >> /etc/sysctl.d/testing.conf
net.ipv4.ip_forward=1

sysctl net.ipv4.ip_forward
# net.ipv4.ip_forward = 0

sysctl -p /etc/sysctl.d/testing.conf

sysctl net.ipv4.ip_forward
# net.ipv4.ip_forward = 1
```

> **Note:** `-p` means "load" — so when adding/modifying multiple parameters, add a new file
> under `/etc/sysctl.d/` and use `sysctl -p` to apply the changes immediately while also
> persisting them across reboots.
