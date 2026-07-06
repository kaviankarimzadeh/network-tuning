# SystemTap (stap)

Reference: [SystemTap Beginners Guide — useful scripts](https://sourceware.org/systemtap/SystemTap_Beginners_Guide/useful-systemtap-scripts.html#sockettracesect)

Dynamically observes and instruments a running Linux OS without requiring a kernel recompile or
reboot, to diagnose complex performance or functional problems by providing detailed insight into
the kernel.

The fundamental idea behind SystemTap is to associate events (**probe points**) with
**handlers** (the code to run when an event occurs).

## Setup

```bash
dnf install coreutils
dnf group install "Development Tools"

stap-prep
```

## Usage

```bash
stap <file>.stp
```
