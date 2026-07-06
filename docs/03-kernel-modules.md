# Managing and Optimizing Kernel Modules

- `lsmod` — show the status of modules in the kernel
- `modinfo` — show info about a kernel module
- `modprobe` — add/remove modules from the kernel

## Temporarily unload an active module at runtime

```bash
modprobe -r cdrom
# modprobe: FATAL: Module cdrom is in use.

lsmod | grep cdrom
# cdrom                  90112  1 sr_mod
```

This means `sr_mod` has a dependency on `cdrom`.

```bash
modprobe -r sr_mod
modprobe -r cdrom
```

## Load the module again

```bash
modprobe sr_mod
modprobe cdrom
```
