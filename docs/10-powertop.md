# PowerTop

Power consumption management tool used to measure, explain, and minimize a computer's electrical
power consumption.

```bash
dnf install powertop
systemctl enable powertop
```

## Interactive mode

```bash
powertop
```

Useful keys/tabs:

- `Tab` / `Shift+Tab` — cycle through tabs (Overview, Idle stats, Frequency stats, Device stats,
  Tunables)
- On the **Tunables** tab, each item is marked `Good` (already optimal) or `Bad` (not tuned) —
  press `Enter` to toggle it
- `q` — quit

## Generating a report

```bash
# run for 30 seconds, 1 iteration, output an HTML report
powertop --html=report.html --time=30

# generate a plain-text report instead
powertop --report --time=30 > report.txt
```

## Auto-tuning

Automatically applies all suggested "Bad" tunables from the Tunables tab:

```bash
powertop --auto-tune
```

> This is not persistent across reboots by default — re-run it (e.g. via a systemd service/timer,
> or `systemctl enable powertop` which runs `powertop --auto-tune` on boot) to keep the tuned
> state.

## Calibration

On laptops, calibrates the power estimation model by cycling through device power states:

```bash
powertop --calibrate
```

## Using an external power meter

If a supported external USB power meter is attached:

```bash
powertop --extech=<device> --time=30
```
