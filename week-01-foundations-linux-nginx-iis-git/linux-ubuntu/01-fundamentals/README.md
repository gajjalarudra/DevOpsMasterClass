# 01. Linux Fundamentals

## Learning Goals
- Open a terminal and identify the logged-in user and system.
- Read command output and locate detailed help with `man` or `--help`.
- Use environment variables and `sudo` safely.

## What is Linux?
Linux is an open-source, multi-user, multi-tasking operating system kernel originally created by 
Linus Torvalds in 1991. Combined with GNU utilities and system software, it powers most cloud 
servers (AWS EC2), Docker containers, Kubernetes nodes, and CI/CD runners.

**In simple terms:** the kernel manages the computer's hardware, while applications and commands run in user space.

## Why DevOps Engineers Must Master Linux
- Cloud-native tools such as Docker, Kubernetes, OpenTofu, Jenkins, and NGINX run primarily on Linux.
- SSH sessions to remote servers usually require a Command Line Interface (CLI) with no graphical interface.
- Bash scripts and CI/CD pipelines rely on Linux commands and files.

## Absolute vs Relative Paths
- An **absolute path** starts at `/`, for example `/var/log/nginx`.
- A **relative path** starts from the current directory, for example `nginx/error.log` from `/var/log`.
- `.` means the current directory, `..` means the parent directory, and `~` means the current user's home directory.

## Basic to Advanced Commands
| Command | Explanation | Where & How It's Used |
| :--- | :--- | :--- |
| `uname -a` | Prints kernel name, hostname, version, and architecture | Check server OS/kernel 
version before installing agents |
| `hostnamectl` | Shows/sets system hostname and OS details | Identify servers quickly across 
environments (`prod-web-01`) |
| `whoami` | Prints the current logged-in username | Verify whether you are running as `ubuntu`, 
`devops`, or `root` |
| `id` | Shows UID, GID, and all groups for the current user | Debug permission issues for Docker 
or app users |
| `uptime` | Shows how long the server has been running + load average | Check if a server 
recently rebooted or is overloaded |
| `man <cmd>` | Opens the official manual page for any command | Look up flags and usage offline 
(`man grep`) |
| `<cmd> --help` | Displays a quick summary of command flags | Fast reference during live 
troubleshooting |
| `history` | Lists previously executed commands | Review steps taken during an incident |
| `which <cmd>` | Shows the full path of an executable | Verify which binary version is being 
invoked (`which python3`) |
| `alias ll='ls -la'` | Creates a shortcut for a longer command | Speed up daily terminal work 
(save in `~/.bashrc`) |
| `env` / `printenv` | Lists all environment variables | Verify app secrets, `PATH`, or CI/CD 
variables |
| `export VAR=val` | Sets an environment variable for the current session | Pass config or AWS 
region (`export AWS_REGION=ap-south-1`) |
| `sudo <cmd>` | Runs a single command with root privileges | Safe way to run admin tasks without 
staying logged in as `root` |
| `reboot` / `shutdown -h now` | Restarts or powers off the server | Apply kernel patches or 
gracefully stop instances |

## Viewing Manual Pages

Use the `man` command to view detailed help for Linux commands.

```bash
# View the manual for a command
man grep

# View the manual for user management commands
man useradd
man adduser
man usermod
man userdel
man passwd

# Search for manual pages containing a keyword
man -k user
```

Navigation inside a manual page:

- Press `Space` to move to the next page.
- Press `b` to move to the previous page.
- Press `/keyword` to search forward for a keyword.
- Press `n` to find the next search result.
- Press `q` to quit the manual.
