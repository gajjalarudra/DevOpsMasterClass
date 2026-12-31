# 02. Linux Architecture & Structure

## Core Layers of Linux
1. **Hardware** — CPU, RAM, Disk, Network Interface Card (NIC).
2. **Kernel** — The core OS layer that manages hardware resources, memory, processes, networking, and security.
3. **System Calls (Syscalls)** — Bridge between user-space apps and the kernel.
4. **Shell** — Command interpreter (`bash`, `sh`, `zsh`) that translates typed commands into actions.
5. **User Space / Applications** — Services, tools, NGINX, Docker, databases, and user scripts.

## Key Concepts for DevOps
- **Kernel Space vs User Space:** Applications run in user space and cannot crash hardware directly; kernel enforces isolation (which is also how Docker containers work via **namespaces** and **cgroups**).
- **Virtual Terminals & Shells:** `bash` is standard on Ubuntu; `/bin/sh` is often used inside minimal Alpine Docker containers.
- **Boot flow:** Firmware starts the bootloader, the bootloader loads the kernel, and the kernel starts `systemd` as the first process (PID 1).
- **Container isolation:** Containers share the host kernel but use namespaces for isolation and cgroups for resource limits.

## A Simple Request Flow
1. A user runs `curl` or opens an application.
2. The application uses a system call to request work from the kernel.
3. The kernel handles networking, files, memory, or process scheduling.
4. Hardware performs the underlying operation and the result returns through the same layers.

## Basic to Advanced Commands

| Command | Explanation | Where & How It's Used |
| :--- | :--- | :--- |
| `echo $SHELL` | Prints the current user's default shell | Check if you are in `bash`, `zsh`, or `sh` |
| `cat /etc/shells` | Lists all valid login shells installed | Verify available shells before changing a user's shell |
| `uname -r` | Displays only the kernel release version | Confirm kernel compatibility for Docker/eBPF/K8s |
| `lscpu` | Displays CPU architecture, cores, and threads | Size EC2 instances or debug CPU-bound workloads |
| `free -h` | Shows total, used, and available RAM in human units | Check for memory pressure before OOM kills |
| `lsblk` | Lists block storage devices and mount points | Verify newly attached AWS EBS volumes |
| `dmesg -T \| tail -n 30` | Prints recent kernel ring buffer messages with timestamps | Catch hardware errors, disk failures, or OOM killer events |
| `sysctl -a` | Displays all kernel parameters | Inspect or tune networking/file limits on production nodes |
| `sysctl -w net.ipv4.ip_forward=1` | Temporarily enables IP forwarding in the kernel | Required for Kubernetes pods, NAT, and Docker networking |
| `strace -e openat <cmd>` | Traces system calls made by a command | Advanced debugging when an app fails to find a config/lib |
