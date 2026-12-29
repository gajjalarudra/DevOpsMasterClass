# 09. Process & Service Management (`systemd`)

## Key Concepts
- **PID:** Unique Process ID assigned by the kernel.
- **Signals:** `SIGTERM` (`15`) asks a process to stop gracefully; `SIGKILL` (`9`) terminates it immediately.
- **`systemd`:** Ubuntu's init system that manages background services (daemons) like `nginx`, `docker`, and `ssh`.

## Basic to Advanced Commands

| Command | Explanation | Where & How It's Used |
| :--- | :--- | :--- |
| `ps aux` | Lists all running processes | Find PIDs and inspect command arguments |
| `ps aux \| grep nginx` | Filters running processes by name | Verify a service is actually running |
| `kill <PID>` | Sends `SIGTERM` (15) for graceful shutdown | Standard way to stop a process safely |
| `kill -9 <PID>` | Sends `SIGKILL` (9) to force-terminate | Last resort for frozen/unresponsive processes |
| `pkill -f app.py` | Kills processes matching a name/pattern | Stop multiple worker processes quickly |
| `cmd &` / `jobs` / `fg` | Runs in background / lists jobs / brings to foreground | Manage temporary long-running commands |
| `nohup ./app.sh > app.log 2>&1 &` | Runs command immune to SSH disconnects | Keep scripts running after closing terminal |
| `sudo systemctl start\|stop\|restart\|reload nginx` | Controls a `systemd` service | Apply config changes (`reload` = zero downtime) |
| `sudo systemctl status nginx` | Checks service health, PID, and recent logs | First step when an app is unreachable |
| `sudo systemctl enable --now nginx` | Starts service now and enables on boot | Ensure services auto-start after EC2 reboots |
| `journalctl -u nginx -n 50 --no-pager` | Shows last 50 log lines for a service | Debug why a `systemd` service failed to start |
| `journalctl -u nginx -f` | Live-tails service logs | Real-time debugging during deployments |