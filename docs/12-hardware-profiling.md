# Profiling System Hardware Configuration

## `dmidecode`

Reads DMI/SMBIOS tables to report detailed hardware configuration as reported by the firmware
(useful for info that isn't exposed under `/proc` or `/sys`, e.g. memory slot layout, BIOS
version, chassis/serial info).

```bash
dmidecode -t system
dmidecode -t processor
dmidecode -t memory
dmidecode -t bios
```

Other useful invocations:

```bash
# list all populated + empty memory slots (useful to check upgrade capacity)
dmidecode -t memory | grep -A16 "Memory Device"

# chassis/enclosure info (form factor, asset tag)
dmidecode -t chassis

# baseboard (motherboard) info
dmidecode -t baseboard

# list all record types available on this system
dmidecode -s system-product-name
dmidecode --type 17   # numeric type IDs also work
```

## `lscpu` — CPU topology and features

```bash
lscpu
```

Shows architecture, core/socket/thread count, CPU MHz, cache sizes, NUMA node layout, and CPU
flags (e.g. check for `vmx`/`svm` virtualization support, `avx`, etc.) in one summarized view.

## `lsblk` — block devices

```bash
lsblk
lsblk -f          # include filesystem type and UUID
lsblk -d -o NAME,MAJ:MIN,SIZE,ROTA,MODEL   # disk-level only, with major:minor and rotational flag
```

## `lspci` — PCI devices

```bash
lspci
lspci -v          # verbose, includes driver in use (kernel driver in use: ...)
lspci -nn         # include vendor/device IDs, useful for looking up unknown hardware
```

## `lsusb` — USB devices

```bash
lsusb
lsusb -v          # verbose device descriptors
```

## `lshw` — comprehensive hardware listing

```bash
lshw
lshw -short       # condensed, one line per device
lshw -class network
lshw -html > hardware-report.html
```

## `sosreport` — full diagnostic/support data collection

Bundles logs, config, and hardware/kernel info system-wide (commands above included) into a single
archive, typically for attaching to a Red Hat support case.

```bash
sosreport
```
