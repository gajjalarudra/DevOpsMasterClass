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

## Hard Links and Symbolic (Soft) Links

A **link** is another name or path used to access a file. Links are useful when the same file needs to be reachable from more than one location, such as enabling an NGINX site without copying its configuration.

| Link type | What it points to | Important behavior |
| :--- | :--- | :--- |
| **Hard link** | The same underlying file data (inode) as the original | Both names refer to the same file. Changes through either name are visible through the other. It generally cannot link directories and must be on the same filesystem. Removing one name leaves the data available through the other name. |
| **Symbolic link** (soft link) | A path to another file or directory | Can point across filesystems and can point to directories. If the target is moved or removed, the symbolic link becomes broken. |

### Create and Inspect Links

```bash
# Create a small file to use in the examples
printf 'Original content\n' > original.txt

# Create a hard link named hard-link.txt
ln original.txt hard-link.txt

# Create a symbolic link named soft-link.txt
ln -s original.txt soft-link.txt

# Show inode numbers and link names
ls -li original.txt hard-link.txt soft-link.txt

# Show where the symbolic link points
readlink soft-link.txt
```

In the `ls -li` output, `original.txt` and `hard-link.txt` have the same inode number; `soft-link.txt` has its own inode and stores a path to `original.txt`. The symbolic link target here is relative to the directory containing the link.

### Observe How They Behave

```bash
# Editing through the hard link changes the shared file data
printf 'Added through hard link\n' >> hard-link.txt
cat original.txt

# Removing the original name leaves the hard link usable
rm original.txt
cat hard-link.txt

# The soft link now points to a missing path
ls -l soft-link.txt
cat soft-link.txt
```

These commands only alter the example files in the current directory. After the demo, remove the remaining examples with `rm hard-link.txt soft-link.txt`.

### Remove a Link

Use `rm` on the link's name; do not add a trailing slash to a symbolic link:

```bash
rm hard-link.txt
rm soft-link.txt
```

Removing a hard link removes that name, not necessarily the file data if another hard link still exists. Removing a symbolic link removes only the link, not its target.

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

## Searching for Files with `find`

`find` searches for files and directories by location and attributes such as name, size, type, owner, or modification time.

```bash
# Find a file by exact name
find /etc -name "nginx.conf"

# Find all .log files under /var/log
find /var/log -type f -name "*.log"

# Find directories named cache
find /var/www -type d -name "cache"

# Find files modified within the last 24 hours
find /var/log -type f -mtime -1

# Find files larger than 100 MB
find /var -type f -size +100M

# Delete .tmp files under /tmp
find /tmp -type f -name "*.tmp" -delete
```

`find` can execute a command for each matching file:

```bash
# Change permissions for matching files
find /opt/app -type f -name "*.conf" -exec chmod 640 {} \;

# Print matching file sizes
find /opt/app -type f -name "*.log" -exec ls -lh {} \;
```

Useful `find` options include `-name` for filename matching, `-type f` for regular files, `-type d` for directories, `-mtime` for modification time, `-size` for file size, and `-exec` for running a command on matches.

## Searching Text with `grep`

`grep` searches file contents and prints lines that match a text pattern.

```bash
# Find ERROR in a single file
grep "ERROR" app.log

# Ignore case while searching
grep -i "error" app.log

# Search recursively and show line numbers
grep -rn "ERROR" /var/log/

# Search for two patterns using extended regular expressions
grep -iE "error|failed" app.log

# Show lines that do not match a pattern
grep -v "debug" app.log

# Search a fixed text string instead of a regular expression
grep -F "api.example.com" app.conf

# Search multiple files and print only matching file names
grep -rl "database" /opt/app/

# Count matching lines
grep -c "ERROR" app.log
```

Useful `grep` options include `-i` for case-insensitive matching, `-r` or `-R` for recursive search, `-n` for line numbers, `-E` for extended regular expressions, `-F` for fixed text, `-v` for lines that do not match, and `-l` for matching filenames.

## `find` vs `grep`

| Task | Use |
| :--- | :--- |
| Search for a filename or directory | `find` |
| Search file contents | `grep` |
| Find files first, then search their contents | `find ... -exec grep ... {} +` |

```bash
# Find all shell scripts under /opt/app and search them for "API_URL"
find /opt/app -type f -name "*.sh" -exec grep -nH "API_URL" {} +
```

## Safe Log-Troubleshooting Workflow

```bash
# 1. List recent files
find /var/log -type f -mtime -1

# 2. View the newest lines
tail -n 100 /var/log/nginx/error.log

# 3. Find matching errors
grep -inE "error|failed|denied" /var/log/nginx/error.log

# 4. Follow new events while reproducing the issue
tail -f /var/log/nginx/error.log
```