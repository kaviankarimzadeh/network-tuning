# Tuning Network Adapters

In high-speed networks (40 Gbps and faster), certain default values of network adapter-related
kernel settings can cause packet drops and performance degradation. Tuning these settings can
prevent such problems:

- Increasing the ring buffer size to reduce a high packet drop rate, using `nmcli`.
- Increasing the transmit queue length of a NIC to reduce the number of transmit errors.
- Tuning the network device backlog queue to avoid packet drops.

```bash
nmcli -h
nmcli device show
```

## Background: ring buffers

Receive ring buffers are shared between the device driver and the NIC. The card assigns a
transmit (TX) and receive (RX) ring buffer. A ring buffer is a circular buffer where an overflow
overwrites existing data.

There are two ways to move data from the NIC to the kernel: hardware interrupts and software
interrupts, also called SoftIRQs.

- The kernel uses the **RX ring buffer** to store incoming packets until the device driver can
  process them. The device driver drains the RX ring, typically using SoftIRQs, which puts the
  incoming packets into a kernel data structure called an `sk_buff` (`skb`) to begin its journey
  through the kernel and up to the application that owns the relevant socket.
- The kernel uses the **TX ring buffer** to hold outgoing packets that should be sent to the
  network. These ring buffers reside at the bottom of the stack and are a crucial point at which
  packet drops can occur, which in turn adversely affects network performance.

### Display packet drop stats

```bash
ethtool -S <interface>
```

High values in discard/drop counters indicate that the available buffer fills up faster than the
kernel can process the packets. Increasing the ring buffers can help avoid such loss.

### Display the maximum ring buffer sizes

```bash
ethtool -g <interface>
```

Example:

```
$ ethtool -g eth0
Ring parameters for eth0:
Pre-set maximums:
RX:             256
RX Mini:        n/a
RX Jumbo:       n/a
TX:             256
TX push buff len:   n/a
HDS thresh:     n/a
Current hardware settings:
RX:             256
RX Mini:        n/a
RX Jumbo:       n/a
TX:             256
RX Buf Len:     n/a
CQE Size:       n/a
TX Push:        off
RX Push:        off
TX push buff len:   n/a
TCP data split:     n/a
HDS thresh:     n/a
```

If the values in the "Pre-set maximums" section are higher than in the "Current hardware
settings" section, you can increase them:

```bash
nmcli connection show

# bring down the connection
nmcli connection down <connection>

# increase rx/tx
nmcli connection modify <connection> ethtool.ring-rx 4096
nmcli connection modify <connection> ethtool.ring-tx 4096

# reload
nmcli connection up <connection>
```

## Increasing the transmit queue length of a NIC

The kernel stores packets in a transmit queue before transmitting them. The default queue length
(1000 packets) is often sufficient for up to 1 Gbps networks. However, in faster networks, or if
you encounter an increasing number of transmit errors on an adapter, increase the queue length.

### Display the current transmit queue length

```bash
ip -s link show <interface>
ip -s link show eth0
```

Monitor the dropped packets counter of the interface:

```bash
tc -s qdisc show dev eth0
```

If you see a high or increasing transmit error count, set a higher transmit queue length:

```bash
# bring down the connection
nmcli connection down <connection>

nmcli connection modify <connection> link.tx-queue-length 2000

# reload
nmcli connection up <connection>
```

## Tuning the network device backlog queue to avoid packet drops

When a network card receives packets, before the kernel protocol stack processes them, the kernel
stores these packets in a backlog queue. The kernel maintains a separate queue for each CPU core.

If the backlog queue for a core is full, the kernel drops all further incoming packets that the
`netif_receive_skb()` kernel function assigns to that queue. If the server contains a 10 Gbps or
faster network adapter, or multiple 1 Gbps adapters, tune the backlog queue size to avoid this
problem.

### Determine whether tuning the backlog queue is needed

Display the counters:

```bash
/proc/net/softnet_stat
```

```bash
awk '{for (i=1;i<=NF;i++) printf "%d ", strtonum("0x"$i); print ""}' /proc/net/softnet_stat | column -t
```

Each line represents a CPU core, starting with core 0:

- **First column**: total number of received frames.
- **Second column**: number of dropped frames because of a full backlog queue.
- **Last column**: CPU core number.

If the values in the second column increment over time, increase the size of the backlog queue.

### Check current value

```bash
sysctl net.core.netdev_max_backlog
# net.core.netdev_max_backlog = 1000
```

### Change the value

```bash
vi /etc/sysctl.d/custom_max_backlog.conf
```

```
net.core.netdev_max_backlog = 2000
```

```bash
sysctl -p /etc/sysctl.d/custom_max_backlog.conf
```

## Other useful `ethtool` / NIC tuning commands

### General adapter info

```bash
# driver, firmware version, bus info
ethtool -i <interface>

# link status, speed, duplex, supported modes
ethtool <interface>

# permanent MAC address
ethtool -P <interface>
```

### Offload features (TSO/GSO/GRO/checksum)

Offloading moves work (segmentation, checksums) from the CPU to the NIC hardware, which usually
improves throughput and reduces CPU usage — but can occasionally interfere with packet captures
or specific troubleshooting, so it's useful to know how to inspect/toggle it.

```bash
# show current offload feature state
ethtool -k <interface>

# disable/enable a specific offload feature
ethtool -K <interface> tso off
ethtool -K <interface> gro on
```

### Interrupt coalescing

Controls how many interrupts the NIC generates per received/transmitted packet batch. Too low a
coalescing value means high CPU usage from excessive interrupts; too high increases latency.

```bash
# show current interrupt coalescing settings
ethtool -c <interface>

# adaptive coalescing (driver auto-tunes based on traffic), or set explicit values (in microseconds)
ethtool -C <interface> adaptive-rx on
ethtool -C <interface> rx-usecs 50
```

### RSS / multi-queue and IRQ affinity

On multi-core systems, Receive Side Scaling (RSS) spreads incoming packet processing across
multiple CPU cores using multiple RX queues. Pinning each queue's IRQ to a specific CPU core can
reduce cache-line bouncing and improve throughput on busy adapters.

```bash
# show number of RX/TX queues (channels)
ethtool -l <interface>

# increase number of queues (if the driver/hardware supports it)
ethtool -L <interface> combined 8

# list IRQs assigned to the interface
grep <interface> /proc/interrupts

# view/set the CPU affinity mask for a given IRQ number
cat /proc/irq/<irq_number>/smp_affinity_list
echo 2 > /proc/irq/<irq_number>/smp_affinity_list
```

> `irqbalance` normally manages this automatically; manual pinning is typically only done for
> latency-sensitive workloads where automatic balancing isn't optimal.

### Jumbo frames (MTU)

Increasing the MTU beyond the default 1500 bytes reduces per-packet overhead for bulk transfers,
if the whole network path (switches, routers) supports it.

```bash
# display current MTU
ip link show <interface>

# set MTU temporarily
ip link set <interface> mtu 9000

# set MTU persistently
nmcli connection modify <connection> 802-3-ethernet.mtu 9000
nmcli connection up <connection>
```
