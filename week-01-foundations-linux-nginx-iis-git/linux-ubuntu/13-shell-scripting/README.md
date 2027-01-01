# Shell Scripting: Simple to Medium

## How to Run
```bash
chmod +x *.sh          # once, if you get Permission denied
./01-hello.sh
bash -x 01-hello.sh    # debug: shows each command
```

## Contents
1. `01-hello.sh`: Variables and command substitution
2. `02-input.sh`: Reading keyboard input
3. `03-arguments.sh`: Command-line arguments
4. `04-calculator.sh`: Calculator with validation
5. `05-file-check.sh`: File tests and if / elif
6. `06-loops.sh`: for and while loops
7. `07-disk-alert.sh`: Disk usage alert
8. `08-service-check.sh`: Functions and arrays
9. `09-backup.sh`: Safe backup
10. `10-log-report.sh`: Log analysis
11. `11-url-monitor.sh`: URL check with retries
12. `12-create-users.sh`: Bulk user creation

## 1. Variables and command substitution (`01-hello.sh`)

```bash
#!/usr/bin/env bash
# Variables and command substitution
name="DevOps"
echo "Hello, $name. Today is $(date +%F) on $(hostname)."
```

**Run**

```bash
./01-hello.sh
```

**Explanation**

| Part | Meaning |
| --- | --- |
| `#!/usr/bin/env bash` | The shebang: run this file with Bash |
| `name="DevOps"` | Creates a variable; no spaces around `=` |
| `$name` | Reads the variable's value |
| `$( ... )` | Command substitution: runs the command and inserts its output |
| `date +%F` | `+` starts a custom format; `%F` is the date as YYYY-MM-DD |
| `$(hostname)` | Inserts the machine's name |

**Note:** Double quotes expand variables and commands. Single quotes print the text as it is.

**Student exercise:** Print the logged-in user.

## 2. Reading keyboard input (`02-input.sh`)

```bash
#!/usr/bin/env bash
# Read from the keyboard
read -r -p "Enter your name: " name
echo "Welcome, ${name:-student}"
```

**Run**

```bash
./02-input.sh
```

**Explanation**

| Part | Meaning |
| --- | --- |
| `read` | Waits for the user to type a line |
| `-r` | Keeps backslashes as typed |
| `-p "..."` | Shows a prompt before reading |
| `name` | The variable that stores the input |
| `${name:-student}` | Uses `student` if the input is empty |

**Note:** `read` takes input while the script runs; `$1` takes it from the command line.

**Student exercise:** Ask for a city too.

## 3. Command-line arguments (`03-arguments.sh`)

```bash
#!/usr/bin/env bash
# Usage: ./03-arguments.sh one two
echo "Script: $0"
echo "First:  ${1:-none}"
echo "Count:  $#"
for arg in "$@"; do echo "Arg: $arg"; done
```

**Run**

```bash
./03-arguments.sh one two
```

**Explanation**

| Part | Meaning |
| --- | --- |
| `$0` | The script's name as typed |
| `$1` | The first argument |
| `${1:-none}` | The first argument, or `none` if missing or empty |
| `$#` | Number of arguments |
| `"$@"` | All arguments, each kept separate |
| `for ... do ... done` | Repeats once per argument |

**Note:** Run `./03-arguments.sh "New York" Delhi`: the count is 2. Without quotes around `$@`, the loop splits `New York` in two.

**Student exercise:** Fail if no arguments are given.

## 4. Calculator with validation (`04-calculator.sh`)

```bash
#!/usr/bin/env bash
# Usage: ./04-calculator.sh 10 + 5   (quote '*')
if (( $# != 3 )); then echo "Usage: $0 A OP B" >&2; exit 1; fi
a=$1 op=$2 b=$3
if [[ ! $a =~ ^[0-9]+$ || ! $b =~ ^[0-9]+$ ]]; then echo "Whole numbers only" >&2; exit 1; fi
case $op in
  +) echo $((10#$a + 10#$b)) ;;
  -) echo $((10#$a - 10#$b)) ;;
  '*') echo $((10#$a * 10#$b)) ;;
  /) if ((10#$b == 0)); then echo "Cannot divide by zero" >&2; exit 1; fi
     echo $((10#$a / 10#$b)) ;;
  *) echo "Unknown operator" >&2; exit 1 ;;
esac
```

**Run**

```bash
./04-calculator.sh 10 + 5
```

**Explanation**

| Part | Meaning |
| --- | --- |
| `(( $# != 3 ))` | Checks that exactly three arguments were given |
| `>&2` | Sends the message to the error output |
| `exit 1` | Stops the script and reports failure |
| `= |  ^[0-9]+$`~Regular expression: digits only |
| `case ... esac` | Picks a branch according to the operator |
| `$(( ... ))` | Integer arithmetic |
| `10#$a` | Reads the number as base 10, so `08` is not treated as octal |

**Note:** Quote the multiply sign (`'*'`), or the shell replaces it with file names. Division drops the fraction.

**Student exercise:** Add a remainder operator.

## 5. File tests and if / elif (`05-file-check.sh`)

```bash
#!/usr/bin/env bash
# if / elif with file tests
path=${1:-/etc/passwd}
if [[ -d $path ]]; then echo "$path is a folder"
elif [[ -f $path && -r $path ]]; then echo "$path is a readable file"
elif [[ -e $path ]]; then echo "$path exists but is not a readable file"
else echo "$path does not exist"
fi
```

**Run**

```bash
./05-file-check.sh /etc
```

**Explanation**

| Part | Meaning |
| --- | --- |
| `path=${1:-/etc/passwd}` | Uses the argument, or `/etc/passwd` by default |
| `[[ ... ]]` | Tests a condition |
| `-d` | True for a folder |
| `-f` | True for a regular file |
| `-r` | True if you can read it |
| `-e` | True if the path exists |
| `&&` | AND: both must be true |
| `elif`, `else`, `fi` | Next test, fallback, end of the block |

**Note:** Try `/etc/passwd`, `/etc/shadow`, `/etc` and `/nope` as a normal user. Other tests: `-w` writable, `-x` executable, `-s` not empty.

**Student exercise:** Add a write check.

## 6. for and while loops (`06-loops.sh`)

```bash
#!/usr/bin/env bash
# for, while, and reading a file line by line
for i in {1..3}; do echo "Number $i"; done
n=3
while (( n > 0 )); do echo "Countdown $n"; n=$((n - 1)); done
while IFS=: read -r user _ uid _; do
  if (( uid >= 1000 )); then echo "User: $user ($uid)"; fi
done < /etc/passwd
```

**Run**

```bash
./06-loops.sh
```

**Explanation**

| Part | Meaning |
| --- | --- |
| `{1..3}` | Expands to 1 2 3 |
| `while (( n > 0 ))` | Repeats while the condition is true |
| `n=$((n - 1))` | Reduces the counter, so the loop ends |
| `IFS=:` | Splits each line at colons |
| `read -r user _ uid _` | Keeps the name and UID; `_` discards the rest |
| `< /etc/passwd` | Feeds the file into the loop |

**Note:** UIDs from 1000 are normally real users. System accounts such as `nobody` can also match.

**Student exercise:** Print each user's shell.

## 7. Disk usage alert (`07-disk-alert.sh`)

```bash
#!/usr/bin/env bash
# Usage: ./07-disk-alert.sh [limit-percent]
limit=${1:-80}
used=$(df --output=pcent / | tail -n 1 | tr -dc '0-9')
if (( used >= limit )); then
  echo "WARNING: disk ${used}% used"; exit 1
fi
echo "OK: disk ${used}% used"
```

**Run**

```bash
./07-disk-alert.sh 70
```

**Explanation**

| Part | Meaning |
| --- | --- |
| `limit=${1:-80}` | Limit from the argument, default 80 |
| `df --output=pcent /` | Shows only the used percentage of `/` |
| `tail -n 1` | Drops the heading line |
| `tr -dc '0-9'` | Deletes everything except digits |
| `(( used >= limit ))` | Numeric comparison |
| `exit 1` | Lets cron or a pipeline detect the problem |

**Note:** Check the exit code with `echo $?`: 0 means success.

**Student exercise:** Check memory too.

## 8. Functions and arrays (`08-service-check.sh`)

```bash
#!/usr/bin/env bash
# Functions and arrays. Usage: ./08-service-check.sh nginx ssh
check() {
  if systemctl is-active --quiet "$1"; then echo "UP   $1"; else echo "DOWN $1"; return 1; fi
}
services=("$@")
(( ${#services[@]} )) || services=(ssh nginx)
failed=0
for s in "${services[@]}"; do check "$s" || failed=1; done
exit "$failed"
```

**Run**

```bash
./08-service-check.sh nginx ssh
```

**Explanation**

| Part | Meaning |
| --- | --- |
| `check() { ... }` | A function; inside it `$1` is the function's own argument |
| `systemctl is-active --quiet` | Succeeds if the service is running |
| `return 1` | The function reports failure |
| `services=("$@")` | Stores the arguments in an array |
| `${#services[@]}` | Number of items in the array |
| `\|\|` | Runs the next command only if the previous test failed |
| `exit "$failed"` | Non-zero if any service is down |

**Note:** Needs a system running systemd, such as your Ubuntu VM.

**Student exercise:** Restart a service that is down.

## 9. Safe backup (`09-backup.sh`)

```bash
#!/usr/bin/env bash
# Usage: ./09-backup.sh SOURCE_FOLDER
set -euo pipefail
src=${1:?Usage: $0 SOURCE_FOLDER}
[[ -d $src ]] || { echo "Not a folder: $src" >&2; exit 1; }
dest="$HOME/backups"
mkdir -p "$dest"
out="$dest/backup-$(date +%F-%H%M%S).tar.gz"
tar -czf "$out" -C "$src" .
find "$dest" -name 'backup-*.tar.gz' -mtime +7 -delete
echo "Created $out"
```

**Run**

```bash
./09-backup.sh /etc/nginx
```

**Explanation**

| Part | Meaning |
| --- | --- |
| `set -euo pipefail` | Stop on errors, unset variables and failed pipes |
| `${1:?message}` | Stops with the message if the argument is missing |
| `[[ -d $src ]] \|\| { ...; }` | Exits if the source is not a folder |
| `mkdir -p` | Creates the folder if needed |
| `tar -czf "$out" -C "$src" .` | Compresses the folder's contents |
| `find ... -mtime +7 -delete` | Removes old backups (more than 7 full days) |

**Note:** Some folders need `sudo` to read. With sudo, `$HOME` may point to a different place.

**Student exercise:** Schedule it with cron.

## 10. Log analysis (`10-log-report.sh`)

```bash
#!/usr/bin/env bash
# Count log levels. Usage: ./10-log-report.sh [logfile]
log=${1:-"$(dirname "$0")/sample.log"}
[[ -r $log ]] || { echo "Cannot read $log" >&2; exit 1; }
echo "Lines per level:"
awk '{print $1}' "$log" | sort | uniq -c | sort -rn
echo "Latest error:"
grep '^ERROR' "$log" | tail -n 1 || echo "none"
```

**Run**

```bash
./10-log-report.sh
```

**Explanation**

| Part | Meaning |
| --- | --- |
| `$(dirname "$0")/sample.log` | Default: the sample log beside the script |
| `awk '{print $1}'` | Takes the first word of each line |
| `sort \| uniq -c` | Groups equal lines and counts them |
| `sort -rn` | Largest count first |
| `grep '^ERROR'` | Lines that start with ERROR |
| `tail -n 1` | The last one, which is the latest |

**Note:** `\|` (pipe) passes one command's output to the next.

**Student exercise:** Count warnings only.

## 11. URL check with retries (`11-url-monitor.sh`)

```bash
#!/usr/bin/env bash
# Retry a URL. Usage: ./11-url-monitor.sh URL [tries]
url=${1:?Usage: $0 URL [tries]}
tries=${2:-3}
for ((i = 1; i <= tries; i++)); do
  if curl -fsS --max-time 5 -o /dev/null "$url"; then echo "UP: $url"; exit 0; fi
  echo "Attempt $i failed"
  (( i < tries )) && sleep 2
done
echo "DOWN: $url"
exit 1
```

**Run**

```bash
./11-url-monitor.sh https://example.com 3
```

**Explanation**

| Part | Meaning |
| --- | --- |
| `url=${1:?...}` | The address is required |
| `tries=${2:-3}` | Three attempts by default |
| `for ((i = 1; i <= tries; i++))` | Counting loop |
| `curl -f` | Fails on HTTP errors such as 404 or 500 |
| `-sS` | Quiet, but still shows errors |
| `--max-time 5` | Gives up after 5 seconds |
| `-o /dev/null` | Discards the page content |
| `sleep 2` | Waits before trying again |

**Note:** `exit 0` means the site is up; `exit 1` means every attempt failed.

**Student exercise:** Write results to a log.

## 12. Bulk user creation (`12-create-users.sh`)

```bash
#!/usr/bin/env bash
# Create users from a file, one name per line. Usage: sudo ./12-create-users.sh users.txt
set -euo pipefail
(( EUID == 0 )) || { echo "Run with sudo" >&2; exit 1; }
list=${1:?Usage: $0 FILE}
while read -r user || [[ -n $user ]]; do
  [[ -z $user ]] && continue
  if id "$user" &>/dev/null; then echo "Skip $user (exists)"; continue; fi
  useradd -m -s /bin/bash "$user"
  echo "Created $user"
done < "$list"
```

**Run**

```bash
sudo ./12-create-users.sh users.txt
```

**Explanation**

| Part | Meaning |
| --- | --- |
| `EUID == 0` | Checks that the script runs as root |
| `while read -r user` | Reads one name per line |
| `\|\| [[ -n $user ]]` | Also handles a last line with no newline |
| `[[ -z $user ]] && continue` | Skips empty lines |
| `id "$user" &>/dev/null` | Checks silently whether the user exists |
| `useradd -m -s /bin/bash` | Creates the user with a home folder and Bash |
| `done < "$list"` | Feeds the file into the loop |

**Note:** Lab VM only. New accounts have no password until you set one with `passwd`.

**Student exercise:** Add each user to a group.

## Find the Bug
```bash
echo "enter the argument"
text=$1
printf $test
```
- `test` is the wrong variable; the value is in `text`.
- The message asks for input, but nothing reads it.

Fixed:
```bash
read -r -p "Enter the argument: " text
printf '%s\n' "$text"
```
