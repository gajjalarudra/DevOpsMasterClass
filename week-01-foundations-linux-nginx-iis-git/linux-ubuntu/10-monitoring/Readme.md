# 10. System Monitoring & Performance Troubleshooting

## The Golden Signals on a Linux Server
1. **CPU** — Load average vs core count.
2. **Memory** — Available RAM, swap usage, OOM killer.
3. **Disk** — Capacity (`df -h`), inodes (`df -i`), and I/O wait (`iostat`).
4. **Network** — Open ports, active connections, bandwidth.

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