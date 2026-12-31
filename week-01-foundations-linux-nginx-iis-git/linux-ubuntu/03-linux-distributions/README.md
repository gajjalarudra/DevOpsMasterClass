# 03. Linux Distributions

## Learning Goal
Recognize the difference between a distribution, a package format, and a package manager.

## Key Terms
- **Distribution (distro):** A Linux kernel packaged with system tools, a package manager, and default configuration.
- **Package format:** The file format used to distribute software, such as `.deb` or `.rpm`.
- **Package manager:** The tool that resolves dependencies and installs, updates, or removes software.
- **Repository:** A trusted source that provides packages for the package manager.

## Major Families Used in Enterprise & Cloud

| Family | Distributions | Package Manager | Common Use Case |
| :--- | :--- | :--- | :--- |
| **Debian-based** | **Ubuntu**, Debian | `apt` / `dpkg` | Default choice for cloud servers, dev machines, EKS/K8s nodes |
| **Red Hat-based** | RHEL, CentOS Stream, Rocky Linux, **Amazon Linux** | `dnf` / `yum` / `rpm` | Enterprise banking/telecom, AWS-native EC2 workloads |
| **Alpine** | Alpine Linux | `apk` | Minimal (~5MB) Docker container base images |
| **SUSE** | SLES, openSUSE | `zypper` | SAP and European enterprise workloads |

## Package Management Commands (Ubuntu / Debian)

| Command | Explanation | Where & How It's Used |
| :--- | :--- | :--- |
| `sudo apt update` | Refreshes package metadata from repositories | Always run before installing software |
| `sudo apt upgrade -y` | Upgrades all installed packages | Routine server patching |
| `sudo apt install -y nginx` | Installs a package without prompting | Automated setup scripts & EC2 User Data |
| `sudo apt remove <pkg>` | Removes package but keeps config files | Uninstall unused services safely |
| `sudo apt purge <pkg>` | Removes package **and** its config files | Clean removal when reinstalling from scratch |
| `sudo apt autoremove -y` | Cleans up orphaned dependencies | Reclaim disk space after upgrades |
| `apt list --installed` | Lists all installed packages | Audit software versions on a server |
| `apt-cache policy <pkg>` | Shows installed & candidate versions | Check which version of a tool `apt` will install |
| `dpkg -i file.deb` | Installs a local `.deb` package file | Install offline tools or vendor agents |
| `dpkg -l \| grep nginx` | Checks if a specific `.deb` package is installed | Verify package status quickly |

## Ubuntu Update vs Upgrade

```bash
# Refresh the list of available package versions
sudo apt update

# Install currently available upgrades
sudo apt upgrade -y

# Upgrade package dependencies and remove obsolete packages if required
sudo apt dist-upgrade -y
```

`apt update` does not install new package versions; `apt upgrade` installs them. Use `dist-upgrade` carefully because it may change package dependencies.
