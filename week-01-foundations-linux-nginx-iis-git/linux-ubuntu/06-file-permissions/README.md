# 06. File Permissions & Ownership

## Understanding `ls -l` Output

```text
-rwxr-xr-- 1 devops www-data 4096 Dec 30 00:00 deploy.sh
```

- **File type:** `-` (file), `d` (directory), `l` (symlink)
- **Owner (`u`):** `rwx` (Read=4, Write=2, Execute=1 = **7**)
- **Group (`g`):** `r-x` (4+0+1 = **5**)
- **Others (`o`):** `r--` (4+0+0 = **4**)
- **Combined octal permission:** **`754`**

## Essential Security Defaults

- SSH private key (`*.pem`): **`400`** or **`600`**
- `~/.ssh/` directory: **`700`**
- Public scripts: **`755`**
- Standard config/text files: **`644`**

## Permission Symbols vs Octal Numbers

| Symbol | Value | Meaning |
| :--- | :---: | :--- |
| `r` | 4 | Read |
| `w` | 2 | Write |
| `x` | 1 | Execute/search |

To calculate a permission set, add the values for each class:

```text
rwx = 4 + 2 + 1 = 7
r-x = 4 + 0 + 1 = 5
r-- = 4 + 0 + 0 = 4
```

For a directory, execute permission (`x`) is required to enter it or access a known file inside it. Read permission (`r`) allows listing names, but execute permission is still needed to use those names.

## Owner, Group, and Others

```bash
# Show owner and group
ls -l app.conf

# Change owner and group
sudo chown devops:www-data app.conf

# Change only the group
sudo chgrp www-data app.conf

# Preview the default permissions mask
umask
```

## Basic to Advanced Commands

| Command | Explanation | Where & How It's Used |
| :--- | :--- | :--- |
| `chmod +x script.sh` | Adds execute permission for all | Make a Bash script runnable (`./script.sh`) |
| `chmod 600 ~/.ssh/id_rsa` | Read/write for owner only | Required by SSH or login will be rejected |
| `chmod 755 /var/www/html` | Owner full, group/others read & execute | Standard web root directory permissions |
| `chmod -R 640 /etc/app/` | Applies permissions recursively | Restrict config directory access |
| `sudo chown devops:www-data app.conf` | Changes owner and group | Allow NGINX (`www-data`) to read app configs |
| `sudo chown -R devops:devops /opt/app` | Recursively changes ownership | Fix "Permission denied" on deployment folders |
| `umask` | Displays default permission mask for new files | Understand why new files default to `644` |
| `lsattr file` / `chattr +i file` | View/set immutable attribute (even root can't delete) | Protect critical config files from accidental edits |
| `getfacl file` / `setfacl -m u:bob:r file` | Fine-grained Access Control Lists (ACL) | Grant a single extra user access without changing group |