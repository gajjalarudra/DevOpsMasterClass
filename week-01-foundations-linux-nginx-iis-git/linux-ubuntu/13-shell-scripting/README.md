# 13. Bash Shell Scripting

## Learning Goals
- Understand what a shell and a shell script do.
- Write and run Bash scripts with a shebang, arguments, variables, conditions, and loops.
- Automate common Linux account and log-maintenance tasks safely.
- Run a Microsoft SQL Server database backup with `sqlcmd` without putting a password in the command line.

## 1. Shell and Shell Scripts

A **shell** is a program that accepts commands and runs them. Bash (the Bourne Again SHell) is a common Linux shell. A **shell script** is a text file containing commands that Bash runs in order. Scripts are useful for repeatable tasks such as deployments, backups, user setup, and log cleanup.

The first line of a Bash script is usually a **shebang**:

```bash
#!/usr/bin/env bash
```

The shebang tells the operating system to run the file with Bash found in the user's `PATH`. Save the script as a text file, make it executable, then run it:

```bash
chmod +x hello.sh
./hello.sh
```

Or run it explicitly with Bash (the executable bit is not required):

```bash
bash hello.sh
```

### First Script

Create `hello.sh`:

```bash
#!/usr/bin/env bash

echo "Hello, ${USER:-student}!"
echo "Today is $(date +%F)."
```

`echo` prints text. `$(...)` runs a command and inserts its output. `${USER:-student}` uses `student` if `USER` is unset or empty.

Run it from the directory where you saved it:

```bash
chmod +x hello.sh
./hello.sh
```

It prints a greeting and the current date. `chmod +x` gives the file execute permission; `./` means “run the file in this directory.”

## 2. Reliable Script Basics

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

name="Linux student"
printf 'Hello, %s\n' "$name"
```

- `set -e` stops on many unhandled command errors.
- `set -u` treats use of an unset variable as an error.
- `set -o pipefail` makes a pipeline fail if a command in it fails.
- `-E` helps an `ERR` trap inherit into functions; it is useful when scripts add such a trap.
- Quote variables such as `"$name"` and `"$directory"` to preserve spaces and prevent accidental word splitting or glob expansion.
- Use `printf` for predictable formatted output.

These settings do not replace checking important command results. Bash has exceptions to `set -e`; use explicit `if` checks when a failure needs a clear message or recovery.

### Comments and Variables

```bash
#!/usr/bin/env bash

# Assign a value (do not put spaces around the equals sign)
app_name="inventory"
log_dir="/var/log/$app_name"

printf 'Logs are in: %s\n' "$log_dir"
```

Use uppercase names by convention for environment/configuration variables and lowercase names for script-local variables. Do not store passwords in scripts or commit secrets to source control.

## 3. Script Arguments

Arguments let one script work with different inputs:

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

if [[ $# -ne 2 ]]; then
    printf 'Usage: %s <name> <environment>\n' "$0" >&2
    exit 2
fi

name=$1
environment=$2

printf 'Deploying %s to %s\n' "$name" "$environment"
```

- `$0` is the script name.
- `$1`, `$2`, etc. are positional arguments.
- `$#` is the number of arguments.
- `"$@"` means all arguments, preserving each argument as a separate value.
- `"$*"` joins all arguments into one value; prefer `"$@"` for forwarding arguments.

Try it:

```bash
./deploy.sh inventory staging
./deploy.sh "inventory api" production
```

Save the example as `deploy.sh` before running these commands. It does not perform a real deployment; it demonstrates how a script reads two inputs and prints them. Because each variable is quoted, `inventory api` remains one argument.

For `./deploy.sh inventory staging`, the output is:

```text
Deploying inventory to staging
```

## 4. `if`, `else`, and Validation

Use `[[ ... ]]` for Bash conditions. Put spaces around the brackets and operators:

```bash
#!/usr/bin/env bash

if [[ $# -ne 1 ]]; then
    echo "Usage: $0 <file>" >&2
    exit 2
elif [[ ! -f $1 ]]; then
    printf 'Error: file not found: %s\n' "$1" >&2
    exit 1
else
    printf 'File exists: %s\n' "$1"
fi
```

### Condition Operators Used in This Tutorial

The examples use Bash's `[[ ... ]]` test syntax. The spaces inside the brackets are required.

| Operator / example | Meaning |
| :--- | :--- |
| `$#` | Number of arguments supplied to the script |
| `-eq` | Integer equals; for example, `[[ $# -eq 1 ]]` means exactly one argument |
| `-ne` | Integer is not equal; `[[ $# -ne 1 ]]` means the argument count is not one |
| `-lt` / `-le` | Integer is less than / less than or equal to |
| `-gt` / `-ge` | Integer is greater than / greater than or equal to |
| `-f "$path"` | Path exists and is a regular file |
| `-d "$path"` | Path exists and is a directory |
| `-e "$path"` | Path exists (file, directory, or another filesystem object) |
| `-r "$path"` | Path exists and is readable by this process |
| `-w "$path"` | Path exists and is writable by this process |
| `-x "$path"` | Path is executable (or a directory can be searched/entered) |
| `-s "$path"` | Path exists and has a size greater than zero |
| `-L "$path"` | Path is a symbolic link |
| `-n "$value"` | String is not empty |
| `-z "$value"` | String is empty |
| `==` | Strings are equal; in `[[ ]]`, an unquoted wildcard on the right can be used as a pattern |
| `!=` | Strings are not equal |
| `=~` | Left-hand string matches a regular expression on the right |
| `!` | NOT: reverses the result of a test; for example, `! -f "$path"` means it is not a regular file |
| `&&` | AND: both conditions must be true |
| `||` | OR: at least one condition must be true |
| `(( number > 0 ))` | Arithmetic condition; compares numbers using arithmetic operators such as `<`, `>`, and `==` |

For example, `[[ $# -lt 2 || $# -gt 3 ]]` is true when fewer than two **or** more than three arguments were supplied. `[[ ! -d $log_dir ]]` is true when the path is **not** a directory.

### Example: Check What a Path Is

```bash
if [[ $# -ne 1 ]]; then
    printf 'Usage: %s <path>\n' "$0" >&2
    exit 2
fi

path=$1

if [[ -f $path ]]; then
    echo "It is a regular file."
elif [[ -d $path ]]; then
    echo "It is a directory."
elif [[ -e $path ]]; then
    echo "It exists, but it is not a regular file or directory."
else
    echo "The path does not exist."
fi
```

Save this as `check-path.sh` and run `./check-path.sh /etc/passwd` or `./check-path.sh /var/log`. The order matters: `-e` is also true for files and directories, so check the more specific `-f` and `-d` cases before the general `-e` case.

Some examples use `if ! command ...` rather than `[[ ... ]]`. Commands return an exit status: `0` means success and a non-zero number means failure. `!` reverses that result, so `if ! id "$username"` runs its `then` block when the `id` command fails (in this script, when the user does not exist).

### Logical Operators: `&&` (AND) and `||` (OR)

Inside `[[ ... ]]`, `&&` means **both conditions must be true**; `||` means **at least one condition must be true**:

```bash
file="/etc/passwd"

# AND: the path must be a regular file and readable
if [[ -f $file && -r $file ]]; then
    echo "File exists and is readable."
fi

# OR: report an error if the path is missing or not readable
if [[ ! -e $file || ! -r $file ]]; then
    echo "File is missing or cannot be read."
fi
```

Between commands, the same symbols control what runs next:

```bash
file="/etc/passwd"
backup_dir="/tmp/passwd-backup"

# Run the copy only if creating the directory succeeded
mkdir -p "$backup_dir" && cp "$file" "$backup_dir/"

# Print this message only if the command fails
cp "$file" "$backup_dir/" || echo "Copy command failed."
```

With commands, `&&` runs the next command only after success, while `||` runs it only after a non-zero exit status. A command can fail for reasons other than the one you expect, so use an `if` statement when you need to handle specific errors differently.

This example checks whether a provided path is a file. Save it as `check-file.sh`, then try an existing file and a missing one:

```bash
chmod +x check-file.sh
./check-file.sh /etc/passwd
./check-file.sh /does/not/exist
```

The script prints whether the file exists. It exits with status `0` for success, `1` when the file is missing, and `2` when the argument is missing. Exit status `0` conventionally means success; non-zero means some kind of failure.

## 5. Loops

### Loop Through Explicit Values

Use this when the same action should run once for each known value, such as checking several environments:

```bash
#!/usr/bin/env bash

for environment in development staging production; do
    printf 'Checking %s\n' "$environment"
done
```

This prints one line for each environment: development, staging, and production.

### Loop Through Arguments

Use this when the caller can provide a different number of values each time. This example prints every username passed to the script:

```bash
#!/usr/bin/env bash

for username in "$@"; do
    printf 'Requested account: %s\n' "$username"
done
```

For example, save it as `show-users.sh` and run `./show-users.sh alice bob`; it prints `Requested account: alice` and `Requested account: bob`.

### Loop Through Matching Files

Use this when you need to repeat an operation for every file matching a pattern. This example only lists matching log files; it does not change or delete them.

```bash
#!/usr/bin/env bash

for file in /var/log/*.log; do
    [[ -e $file ]] || continue
    printf 'Found log: %s\n' "$file"
done
```

The `[[ -e $file ]] || continue` check prevents the unmatched pattern from being treated as a literal filename when no `.log` files exist.

### While Loop: Repeat Until a Condition Changes

A `while` loop repeats its commands as long as its condition is true. This example keeps asking until the user enters a non-empty OS name:

```bash
#!/usr/bin/env bash

os_name=""
while [[ -z $os_name ]]; do
    read -r -p "Enter the OS name: " os_name
done

printf 'You entered: %s\n' "$os_name"
```

`-z "$os_name"` is true when the value is empty. If the user presses Enter without typing anything, the loop prompts again; once a value is entered, the condition becomes false and the loop ends.

## 6. Create a Linux User

**Purpose:** Create a new local account for a person or service that needs its own Linux identity instead of sharing another user's account.

**What it does:** Checks that exactly one valid username was supplied, stops if that account already exists, creates the user and `/home/<username>`, selects Bash as the login shell, and then prompts the administrator to set a password. It does **not** grant `sudo` or application permissions.

**Requirements:** Run it as an administrator with `sudo`. Review your organization's account policy before creating accounts.

This example creates a regular account with a home directory and prompts an administrator to set its password. Run it with `sudo`:

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

if [[ $# -ne 1 ]]; then
    printf 'Usage: sudo %s <username>\n' "$0" >&2
    exit 2
fi

username=$1

if [[ ! $username =~ ^[a-z_][a-z0-9_-]*[$]?$ ]]; then
    echo "Error: use a lowercase Linux username." >&2
    exit 2
fi

if id "$username" >/dev/null 2>&1; then
    printf 'Error: user already exists: %s\n' "$username" >&2
    exit 1
fi

useradd --create-home --shell /bin/bash "$username"
printf 'Created user %s. Set a password now.\n' "$username"
passwd "$username"
```

Save as `create-user.sh`, then run:

```bash
chmod +x create-user.sh
sudo ./create-user.sh devops
```

The script uses `useradd -m` (`--create-home`) explicitly. After it completes, verify the account and home directory with `id devops` and `ls -ld /home/devops`. For an interactive Ubuntu/Debian setup, `sudo adduser devops` is a convenient alternative.

## 7. Remove a Linux User Safely

**Purpose:** Offboard a local account that should no longer be able to sign in.

**What it does:** Checks that the username exists, asks the administrator to type the username as confirmation, then removes the account and its home directory/mail spool. It does not delete files the user owns elsewhere on the system, revoke external accounts, or back up data.

**Before running:** Confirm that the account is no longer needed, identify any scheduled jobs or services using it, and back up files that must be kept. This is destructive and requires administrator privileges.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

if [[ $# -ne 1 ]]; then
    printf 'Usage: sudo %s <username>\n' "$0" >&2
    exit 2
fi

username=$1

if [[ ! $username =~ ^[a-z_][a-z0-9_-]*[$]?$ ]]; then
    echo "Error: invalid username." >&2
    exit 2
fi

if ! id "$username" >/dev/null 2>&1; then
    printf 'Error: user does not exist: %s\n' "$username" >&2
    exit 1
fi

printf 'This will delete user %s and their home directory. Type the username to confirm: ' "$username"
read -r confirmation

if [[ $confirmation != "$username" ]]; then
    echo "Cancelled."
    exit 1
fi

userdel --remove "$username"
printf 'Removed user %s and their home directory.\n' "$username"
```

Run it only after confirming the account is no longer needed:

```bash
sudo ./remove-user.sh devops
```

The script pauses and asks you to type `devops`. If the text does not match exactly, it cancels without deleting the account.

## 8. Unlock a Linux User

**Purpose:** Restore access when an administrator intentionally locked the user's password or set an account expiration date.

**What it does:** Checks that the account exists, removes the password lock, clears the account expiration date, and reports completion. It does not choose or set a password.

“Locked” can mean different things: a password lock, an expired account, or a PAM failed-login lockout. This example handles a password lock and account expiration. It does not reset a PAM failed-login counter.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

if [[ $# -ne 1 ]]; then
    printf 'Usage: sudo %s <username>\n' "$0" >&2
    exit 2
fi

username=$1

if ! id "$username" >/dev/null 2>&1; then
    printf 'Error: user does not exist: %s\n' "$username" >&2
    exit 1
fi

usermod --unlock "$username"
chage --expiredate -1 "$username"
printf 'Unlocked the password and cleared account expiration for %s.\n' "$username"
```

Run:

```bash
sudo ./unlock-user.sh devops
sudo passwd devops   # Set/reset the password if needed
```

The first command runs the script for the `devops` account. The second is a separate command to set or reset that account's password when required. Verify the account afterward with `sudo passwd -S devops` and `sudo chage -l devops`.

If the system uses `pam_faillock`, an administrator may also need `sudo faillock --user devops --reset`. Check the distribution's PAM configuration first; that command is not available or configured on every system. Unlocking an account does not set a password or bypass SSH key, MFA, or other access controls.

## 9. Find and Remove Old Log Files

**Purpose:** Find old application `.log` files that are no longer needed, for example when investigating disk usage.

**What it does:** Recursively searches the chosen directory for regular files whose names end in `.log` and whose modification time is older than the requested age. By default, it only prints the matching paths. It deletes matches only when `--delete` is supplied.

**Before deleting:** Run the preview, inspect every listed path, and confirm the directory and age are correct. Use `sudo` only if the selected files require administrator access.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

if [[ $# -lt 2 || $# -gt 3 ]]; then
    printf 'Usage: sudo %s <directory> <age-in-days> [--delete]\n' "$0" >&2
    exit 2
fi

log_dir=$1
days=$2
mode=${3:-preview}

if [[ ! -d $log_dir ]]; then
    printf 'Error: directory does not exist: %s\n' "$log_dir" >&2
    exit 2
fi

log_dir=$(realpath -- "$log_dir")
if [[ $log_dir == / ]]; then
    printf 'Error: provide an existing directory other than /.\n' >&2
    exit 2
fi

if [[ ! $days =~ ^[0-9]+$ ]] || (( days < 1 )); then
    echo "Error: age-in-days must be a positive integer." >&2
    exit 2
fi

if [[ $mode != preview && $mode != --delete ]]; then
    echo "Error: the only optional mode is --delete." >&2
    exit 2
fi

echo "Matching .log files older than approximately $days days:"
find "$log_dir" -type f -name '*.log' -mtime "+$days" -print

if [[ $mode == --delete ]]; then
    echo "Deleting matching files..."
    find "$log_dir" -type f -name '*.log' -mtime "+$days" -delete
else
    echo "Preview only; pass --delete to remove these files."
fi
```

Preview first, inspect the output, then run the deletion explicitly:

```bash
sudo ./remove-old-logs.sh /var/log/myapp 30
sudo ./remove-old-logs.sh /var/log/myapp 30 --delete
```

The first command previews matching files under `/var/log/myapp`. The second repeats the search and deletes those matches. The script refuses `/` as the search directory, but students should still inspect the preview carefully.

`-mtime` counts complete 24-hour periods, so `-mtime +30` means more than 30 complete periods (roughly 31 days or older). Prefer `logrotate` for routine production log rotation; deleting a log file that a process still has open may not immediately free disk space.

## 10. Collect Errors from Many Log Files into One Report

**Why use this:** Applications often write separate logs in different folders. Instead of opening each file, this script searches a directory tree and collects lines containing common error words into one report.

**What it collects:** Matching lines from plain `.log` files and numbered rotations such as `.log.1`, `.log.2`. Each report line includes the source filename and line number. The script does not copy entire logs, delete files, or change the original logs. Compressed logs such as `.gz` are not searched.

Save as `collect-errors.sh`:

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

if [[ $# -ne 2 ]]; then
    printf 'Usage: %s <log-directory> <new-report-file>\n' "$0" >&2
    exit 2
fi

log_dir=$1
output_file=$2

if [[ ! -d $log_dir ]]; then
    printf 'Error: log directory does not exist: %s\n' "$log_dir" >&2
    exit 2
fi
log_dir=$(realpath -- "$log_dir")

output_name=$(basename -- "$output_file")
output_dir=$(dirname -- "$output_file")
if [[ ! -d $output_dir || ! -w $output_dir ]]; then
    printf 'Error: output directory must exist and be writable: %s\n' "$output_dir" >&2
    exit 2
fi
output_dir=$(realpath -- "$output_dir")
output_file="${output_dir}/${output_name}"

if [[ $output_file == "$log_dir" || $output_file == "$log_dir/"* ]]; then
    echo "Error: save the report outside the directory being searched." >&2
    exit 2
fi

if [[ -e $output_file ]]; then
    printf 'Error: report already exists; choose a new filename: %s\n' "$output_file" >&2
    exit 1
fi

tmp_output=$(mktemp "${output_dir}/.error-report.XXXXXX")
trap 'rm -f -- "$tmp_output"' EXIT

{
    printf '# Error lines collected from %s\n' "$log_dir"
    printf '# Generated: %s\n\n' "$(date --iso-8601=seconds)"
} > "$tmp_output"

if ! find "$log_dir" -type f \( -name '*.log' -o -name '*.log.[0-9]*' \) -print0 |
    while IFS= read -r -d '' log_file; do
        if grep -inHE -- 'error|failed|fatal|exception' "$log_file" >> "$tmp_output"; then
            :
        else
            grep_status=$?
            if (( grep_status > 1 )); then
                printf 'Error: could not read log file: %s\n' "$log_file" >&2
                exit "$grep_status"
            fi
        fi
    done
then
    echo "Error: search did not complete successfully; no report was written." >&2
    exit 1
fi

mv -- "$tmp_output" "$output_file"
printf 'Combined error report saved to: %s\n' "$output_file"
```

### Run the Script

Make it executable, then pass the directory to search and a **new** report filename:

```bash
chmod +x collect-errors.sh
sudo ./collect-errors.sh /var/log/myapp /tmp/myapp-error-report.txt
```

Use `sudo` only if your account cannot read the logs. The report directory must already exist, and the report file must not already exist. If the report exists, choose another name or deliberately move the old report first; this avoids silently overwriting previous results.

Example report lines:

```text
/var/log/myapp/api.log:42:2026-12-31 ERROR database connection timed out
/var/log/myapp/worker.log.1:18:FAILED to process job 827
```

`-i` makes the search case-insensitive, `-n` includes the line number, `-H` includes the source filename, and `-E` enables the `error|failed|fatal|exception` alternatives. To search for different terms, edit that pattern in the script. If no lines match, the report contains only its source and generated-time header.

## 11. Microsoft SQL Server Backup Script

**Purpose:** Request a native `.bak` backup of one named SQL Server database from a Linux host. This is useful for learning command-line database administration or automating a backup job.

**What it does:** Reads connection details from a protected config file, validates the database name, connects with `sqlcmd`, and asks SQL Server to write a timestamped backup file. The script stops on a SQL error and prints the expected backup path when the command succeeds.

**Requirements:** Install Microsoft's `sqlcmd` utility on the machine running the script, allow that machine to connect to SQL Server, and ensure the SQL Server service account can write to the configured backup directory on the database server. The backup directory must already exist. This script does not copy the resulting file to another machine, verify a restore, or replace a retention/monitoring plan.

This example uses SQL authentication. For production, prefer an approved secret manager and a dedicated account with the minimum required backup permissions.

### Prepare a Protected Configuration File

Create `/etc/mssql-backup.conf`:

```bash
MSSQL_SERVER="sql01.example.internal"
MSSQL_USER="backup_user"
MSSQL_PASSWORD="replace-with-a-secret"
MSSQL_BACKUP_DIR="/var/opt/mssql/backups"
```

Protect the file so only the account running the backup can read it:

```bash
sudo chown root:root /etc/mssql-backup.conf
sudo chmod 600 /etc/mssql-backup.conf
```

Use a dedicated SQL login with only the permissions needed for backups, protect the secret with an approved secret manager where available, and never commit this file or its contents to Git.

### Backup One Database

Save as `mssql-backup.sh`:

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

config_file=${MSSQL_CONFIG_FILE:-/etc/mssql-backup.conf}

if [[ $# -ne 1 ]]; then
    printf 'Usage: %s <database-name>\n' "$0" >&2
    exit 2
fi

if [[ ! -r $config_file ]]; then
    printf 'Error: cannot read configuration file: %s\n' "$config_file" >&2
    exit 1
fi

# The file must be trusted shell syntax and readable only by the backup account.
# shellcheck source=/dev/null
source "$config_file"

: "${MSSQL_SERVER:?Set MSSQL_SERVER in the config file}"
: "${MSSQL_USER:?Set MSSQL_USER in the config file}"
: "${MSSQL_PASSWORD:?Set MSSQL_PASSWORD in the config file}"
: "${MSSQL_BACKUP_DIR:?Set MSSQL_BACKUP_DIR in the config file}"

if [[ $MSSQL_BACKUP_DIR != /* || $MSSQL_BACKUP_DIR == *"'"* ]]; then
    echo "Error: MSSQL_BACKUP_DIR must be an absolute path without single quotes." >&2
    exit 2
fi

database=$1

# Restrict names to avoid treating user input as SQL syntax.
if [[ ! $database =~ ^[A-Za-z0-9_-]+$ ]]; then
    echo "Error: database name may contain only letters, numbers, underscores, and hyphens." >&2
    exit 2
fi

if ! command -v sqlcmd >/dev/null 2>&1; then
    echo "Error: sqlcmd is not installed or is not in PATH." >&2
    exit 1
fi

timestamp=$(date +%Y%m%d_%H%M%S)
backup_file="${MSSQL_BACKUP_DIR%/}/${database}_${timestamp}_$$.bak"

# SQL Server interprets this path on the database server, not the client host.
# SQLCMDPASSWORD avoids putting the password in sqlcmd's command-line arguments.
query="BACKUP DATABASE [$database] TO DISK = N'$backup_file' WITH COPY_ONLY, COMPRESSION, CHECKSUM, INIT;"

echo "Starting backup of database '$database' on '$MSSQL_SERVER'..."
SQLCMDPASSWORD=$MSSQL_PASSWORD sqlcmd \
    -S "$MSSQL_SERVER" \
    -U "$MSSQL_USER" \
    -b \
    -Q "$query"

printf 'Backup command completed. Expected backup path on SQL Server: %s\n' "$backup_file"
```

Run it:

```bash
chmod +x mssql-backup.sh
./mssql-backup.sh Inventory
```

Here, `Inventory` is the database name passed as `$1`. On success, the script prints the server-side `.bak` path. If configuration, connectivity, permissions, or the backup operation fails, the script returns a non-zero status instead of reporting success.

Important details:
- The backup directory must exist **on the SQL Server host**, and the SQL Server service account must be able to write to it. For a remote SQL Server, the path is not a directory on the script-running client.
- `-b` makes `sqlcmd` return a failure status when SQL Server reports an error, allowing the script to fail rather than print a false success.
- `SQLCMDPASSWORD` keeps the password out of the process argument list, but the environment variable is still sensitive. Use a protected config or secret manager and restrict access to the script's process/account.
- `COMPRESSION` and `CHECKSUM` are supported by modern SQL Server versions; verify the target version and storage capacity. `COPY_ONLY` avoids changing the differential backup base.
- The script reports the SQL Server-side path. Copy the completed backup to separate durable storage and test restores as part of the backup plan.
- Configure TLS correctly for SQL Server. Do not disable certificate validation to make a connection succeed.

## 12. Run Scripts and Schedule Them

Run checks from the directory containing the script. `bash -n` parses the script for syntax errors without executing it; ShellCheck (if installed) reports common Bash mistakes. The final command below actually runs the backup, so use it only after configuring and testing the prerequisites above.

```bash
# Check Bash syntax without running the script
bash -n mssql-backup.sh

# Run ShellCheck if installed
shellcheck mssql-backup.sh

# Run a script
./mssql-backup.sh Inventory
```

For scheduled backups, use `cron` or a `systemd` timer and send output to a log or monitoring system. Test the script manually first, alert on non-zero exit status, monitor backup age and size, and regularly perform a restore test. A successful backup command alone does not prove that the backup is usable.

## Key Takeaways
- Start Bash scripts with `#!/usr/bin/env bash`; use `chmod +x` to make them executable.
- Validate arguments and quote variable expansions.
- Use explicit checks, readable error messages, and non-zero exit codes for failures.
- Preview destructive file operations before enabling deletion.
- Treat user removal and database backups as privileged operations; protect data and credentials.
