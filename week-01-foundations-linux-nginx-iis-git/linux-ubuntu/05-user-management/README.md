# 05. User & Group Management

## Core Files
- `/etc/passwd` — User account metadata (username, UID, GID, home dir, shell).
- `/etc/shadow` — Encrypted password hashes & expiry settings (root-only).
- `/etc/group` — Group definitions and members.
- `/etc/sudoers` — Sudo privileges (always edit using `visudo`).

## Basic to Advanced Commands

| Command | Explanation | Where & How It's Used |
| :--- | :--- | :--- |
| `sudo useradd -m -s /bin/bash devops` | Creates user with home directory & bash shell | Create non-root deployment/app users |
| `sudo adduser devops` | Interactive Ubuntu wrapper for creating a user | Quick manual account setup with password prompt |
| `sudo passwd devops` | Sets or resets a user's password | Rotate credentials |
| `sudo usermod -aG sudo devops` | Appends user to `sudo` group (keep `-a`!) | Grant admin access without losing existing groups |
| `sudo usermod -aG docker devops` | Allows user to run Docker without `sudo` | Standard setup on CI/CD build agents |
| `sudo userdel -r devops` | Deletes user and removes their home directory | Offboard departed team members |
| `sudo groupadd appgroup` | Creates a new group | Group app services and deployers together |
| `groups devops` | Shows all groups a user belongs to | Verify group membership after `usermod` |
| `su - devops` | Switches to another user with a login shell | Test permissions as the service/deploy user |
| `sudo visudo` | Safely edits `/etc/sudoers` with syntax check | Grant passwordless sudo for specific CI/CD commands |
| `sudo chage -l devops` | Views password aging/expiration info | Security audits & compliance checks |
| `last` | Shows recent user login history | Audit who accessed a server during an incident |
| `who` / `w` | Shows currently logged-in users and their activity | Check active SSH sessions before rebooting |

## Difference Between `useradd` and `adduser`

| Command | Type | Home directory | Password and prompts |
| :--- | :--- | :--- | :--- |
| `useradd` | Low-level system utility | Does not create the home directory unless `-m` is specified, for example `sudo useradd -m devops` | No interactive setup; set the password separately with `sudo passwd devops` |
| `adduser` | Interactive, user-friendly wrapper on Ubuntu/Debian | Creates `/home/devops` by default and copies files from `/etc/skel` | Prompts for a password and basic user information |

Use `sudo useradd -m -s /bin/bash devops` when writing scripts or when you need to control account options explicitly. Use `sudo adduser devops` for a quick interactive setup on Ubuntu or Debian.

## Granting Sudo Permissions

On Ubuntu, adding a user to the `sudo` group grants them permission to run commands as an administrator. Only grant this access to trusted users because it gives broad control over the system.

```bash
# Add the user to the sudo group without removing their other groups
sudo usermod -aG sudo devops

# Confirm the group membership
id devops
groups devops
```

The `-aG` options mean **append** the user to the specified supplementary **group**. Do not omit `-a`: `usermod -G sudo devops` can remove the user's other supplementary group memberships.

The user may need to sign out and back in for the new group membership to apply to their session. Then, from the `devops` account, verify sudo access:

```bash
sudo -l
sudo whoami
```

`sudo whoami` should print `root` after the user enters their password. If you need to grant only specific commands rather than full administrator access, use `sudo visudo -f /etc/sudoers.d/<filename>` and define a narrowly scoped rule. Never edit `/etc/sudoers` directly with a regular text editor; `visudo` checks the syntax before saving.

## Common Account Workflow

```bash
# 1. Create an account
sudo adduser devops

# 2. Grant sudo access
sudo usermod -aG sudo devops

# 3. Verify the account and groups
id devops
groups devops

# 4. Test the account
su - devops
whoami
exit

# 5. Remove the account later
sudo userdel -r devops
```

> **Warning:** Log in to the account and verify required access before removing an existing user. `-r` permanently deletes the user's home directory and mail spool.
