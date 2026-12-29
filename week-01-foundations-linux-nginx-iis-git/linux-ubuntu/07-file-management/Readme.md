```markdown
# 07. File Management, Search & Text Processing

## Basic File Operations

| Command | Explanation | Where & How It's Used |
| :--- | :--- | :--- |
| `touch app.conf` | Creates an empty file or updates timestamp | Create placeholder config/log files |
| `mkdir -p a/b/c` | Creates nested directories without error | Scaffold project/deployment paths |
| `cp -r src/ dest/` | Copies files/directories recursively | Backup configs before editing (`cp app.conf app.conf.bak`) |
| `mv old.conf new.conf` | Moves or renames files/directories | Rotate files or relocate artifacts |
| `rm -rf folder/` | Force-deletes directory and all contents | Cleanup (always double-check path!) |
| `ln -s /etc/nginx/sites-available/app.conf /etc/nginx/sites-enabled/` | Creates a symbolic link | Enable NGINX sites cleanly |

## Viewing, Filtering & Text Processing (Critical for Logs)

| Command | Explanation | Where & How It's Used |
| :--- | :--- | :--- |
| `cat file` / `less file` | Prints full file / opens scrollable viewer | Read configs or large log files safely |
| `head -n 20 file` / `tail -n 50 file` | Shows first / last N lines | Inspect recent application errors |
| `tail -f /var/log/nginx/error.log` | Streams new log lines in real time | Watch live errors while testing endpoints |
| `grep -rn "ERROR" /var/log/` | Recursively searches text with line numbers | Locate exceptions across logs or code |
| `grep -iE "error\|fail" app.log` | Case-insensitive regex OR search | Filter multiple failure keywords |
| `awk '{print $1, $4}' access.log` | Extracts columns from structured text | Pull client IPs and timestamps from NGINX logs |
| `sed -i 's/8080/9090/g' app.conf` | Replaces text in-place | Automate config updates in CI/CD scripts |
| `cut -d':' -f1 /etc/passwd` | Splits lines by delimiter and prints field | Extract usernames or CSV columns |
| `sort file \| uniq -c \| sort -nr` | Counts and ranks duplicate lines | Find top IP addresses hitting your server |
| `jq '.Reservations[].Instances[].InstanceId'` | Parses & filters JSON output | Essential with AWS CLI and Kubernetes JSON output |
| `find /var/log -name "*.log" -mtime +7 -delete` | Finds and deletes files older than 7 days | Automated log cleanup jobs |
| `tar -czvf backup.tar.gz /etc/nginx` | Compresses folder into `.tar.gz` archive | Create backups before upgrades |
| `tar -xzvf backup.tar.gz -C /tmp/` | Extracts `.tar.gz` archive | Restore backups or unpack binaries |