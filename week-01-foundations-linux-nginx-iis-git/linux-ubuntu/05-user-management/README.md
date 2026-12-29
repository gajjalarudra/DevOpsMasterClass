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
