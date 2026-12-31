# 10. System Monitoring & Performance Troubleshooting

## The Golden Signals on a Linux Server
1. **CPU** — Load average vs core count.
2. **Memory** — Available RAM, swap usage, OOM killer.
3. **Disk** — Capacity (`df -h`), inodes (`df -i`), and I/O wait (`iostat`).
4. **Network** — Open ports, active connections, bandwidth.

## Reading Load Average
The `uptime` command reports load average for 1, 5, and 15 minutes. Compare the value with the number of CPU cores:

```bash
uptime
nproc
```

- Load below the core count may indicate healthy capacity.
- Load at or above the core count indicates that tasks are competing for CPU time.
- A one-minute spike is less concerning than sustained high 5- and 15-minute values.

## Incident Workflow

```bash
# 1. Confirm the overall resource state
uptime
free -h
df -h
df -i

# 2. Identify active processes
top

# 3. Check disk latency and memory activity
vmstat 1 5
iostat -xz 1

# 4. Check whether a deleted log is still consuming disk
lsof +L1
```

## Basic to Advanced Commands

| Command | Explanation | Where & How It's Used |
| :--- | :--- | :--- |
| `top` | Built-in live process, CPU, and RAM monitor | Available on every server during incidents |
| `htop` | Interactive, color-coded upgrade to `top` | Easier sorting, filtering, and killing processes |
| `free -h -s 2` | Refreshes RAM usage every 2 seconds | Spot memory leaks in real time |
| `vmstat 1 5` | Reports CPU, memory, swap, and I/O every 1s | Diagnose high CPU wait / swapping |
| `iostat -xz 1` | Detailed disk I/O latency & throughput (`sysstat`) | Identify slow EBS volumes or database bottlenecks |
| `df -h` / `df -i` | Checks disk space **and** inode usage | Fix "No space left" even when GBs look free (inodes full) |
| `lsof -i :80` | Shows which process is holding port 80 | Fix "Address already in use" errors |
| `lsof +L1` | Finds deleted files still held open by processes | Reclaim ghost disk space after deleting big logs |
| `watch -n 2 "df -h"` | Runs a command every 2 seconds automatically | Monitor deployments, disk fills, or pod states |