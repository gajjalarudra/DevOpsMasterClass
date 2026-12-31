# 04. Linux Filesystem Hierarchy (Folder Structure)

Everything in Linux starts at the root directory (`/`). Unlike Windows, there are no `C:\` or `D:\` drives—storage devices are **mounted** into directories.

## Why Mounting Matters
A disk or network storage volume is not automatically accessible by its name. It is made available by mounting it at a directory, for example an AWS EBS data volume at `/mnt/data`. Paths such as `/mnt/data`, `/var/lib/docker`, and `/` may live on different storage devices.

## How to Choose a Directory
- **Configuration:** `/etc`
- **Application logs and runtime data:** `/var`
- **Third-party application software:** `/opt`
- **Temporary working files:** `/tmp`
- **Regular user files:** `/home/<user>`
- **Administrator files:** `/root`

## Standard Directories You Will Use Daily

| Directory | Purpose | DevOps Example |
| :--- | :--- | :--- |
| `/` | Root of the entire filesystem | Starting point of all paths |
| `/home/<user>` | Personal directories for regular users | `/home/ubuntu`, `/home/devops/.ssh` |
| `/root` | Home directory of the `root` user | Admin scripts/configs |
| `/etc` | System-wide configuration files | `/etc/nginx/`, `/etc/ssh/sshd_config`, `/etc/hosts` |
| `/var` | Variable data (logs, caches, databases) | `/var/log/nginx/`, `/var/lib/docker/` |
| `/opt` | Optional/third-party applications | Custom scripts, `/opt/sonar/`, `/opt/app/` |
| `/tmp` | Temporary files (cleared on reboot) | Staging downloads or build artifacts |
| `/bin` & `/usr/bin` | User & system executable binaries | `ls`, `curl`, `git`, `docker`, `kubectl` |
| `/sbin` & `/usr/sbin` | System admin binaries | `iptables`, `fdisk`, `ufw`, `reboot` |
| `/usr` | Read-only user apps, libraries, docs | `/usr/local/bin/` (common for `tofu`, `helm`, `kubectl`) |
| `/dev` | Device files representing hardware | `/dev/null`, `/dev/xvda` (AWS EBS) |
| `/proc` | Virtual filesystem for live kernel/process info | `/proc/cpuinfo`, `/proc/meminfo`, `/proc/<PID>/` |
| `/mnt` & `/media` | Mount points for external storage | Mounting EBS/EFS volumes (`/mnt/data`) |

## Useful Navigation & Disk Commands

| Command | Explanation | Where & How It's Used |
| :--- | :--- | :--- |
| `pwd` | Prints current working directory | Confirm location before deleting or editing files |
| `ls -la` | Lists all files (including hidden `.` files) with details | Inspect permissions, sizes, and `.env`/`.ssh` files |
| `ls -lhS` | Lists files sorted by size (human-readable) | Find large files quickly |
| `cd -` | Switches back to the previous directory | Jump rapidly between `/etc/nginx` and `/var/log/nginx` |
| `df -h` | Shows disk space usage per mounted filesystem | First check when deployments fail with "No space left" |
| `du -sh *` | Shows total size of each item in current folder | Hunt down which folder is eating disk space |
| `du -h --max-depth=1 /var` | Shows top-level folder sizes inside `/var` | Locate bloated log or Docker overlay directories |
| `mount \| grep /dev` | Displays currently mounted devices | Verify EBS or EFS mounts |
| `tree -L 2` | Prints directory structure as a visual tree | Document project or repo layouts |
