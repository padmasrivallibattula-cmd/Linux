
# Linux Package Management Commands

Package management commands are used to install, update, upgrade, remove, and manage software applications in Linux.

## 1. Package Management in Ubuntu/Debian (APT)

APT stands for Advanced Package Tool. It is used to manage software packages in Ubuntu and Debian-based distributions.

| Command | Description |
|---|---|
| `sudo apt update` | Updates the package lists |
| `sudo apt upgrade` | Upgrades installed packages |
| `sudo apt upgrade -y` | Upgrades packages without confirmation prompts |
| `sudo apt full-upgrade` | Upgrades packages and handles dependency changes |
| `sudo apt install package_name` | Installs a package |
| `sudo apt install package1 package2` | Installs multiple packages |
| `sudo apt remove package_name` | Removes an installed package |
| `sudo apt purge package_name` | Removes a package and its system-wide configuration files |
| `sudo apt autoremove` | Removes automatically installed packages that are no longer needed |
| `sudo apt clean` | Clears downloaded package files from the cache |
| `sudo apt autoclean` | Removes outdated package files from the cache |
| `apt search package_name` | Searches for available packages |
| `apt show package_name` | Displays package information |
| `apt list --installed` | Lists installed packages |
| `apt list --upgradable` | Lists packages that can be upgraded |

## 2. Package Management Using dpkg

DPKG is a low-level package management tool used in Debian-based Linux distributions.

| Command | Description |
|---|---|
| `sudo dpkg -i package.deb` | Installs a local Debian package |
| `sudo dpkg -r package_name` | Removes an installed package |
| `sudo dpkg -P package_name` | Removes a package and its configuration files |
| `dpkg -l` | Lists installed packages |
| `dpkg -l package_name` | Checks a specific package |
| `dpkg -L package_name` | Lists files installed by a package |
| `dpkg -S /path/to/file` | Finds which package owns a file |
| `dpkg -s package_name` | Displays package status and information |

## 3. Package Management in Fedora/RHEL (DNF)

DNF stands for Dandified YUM. It is used to manage packages in Fedora and many modern RHEL-based distributions.

| Command | Description |
|---|---|
| `sudo dnf check-update` | Checks for available updates |
| `sudo dnf upgrade` | Upgrades installed packages |
| `sudo dnf install package_name` | Installs a package |
| `sudo dnf remove package_name` | Removes a package |
| `sudo dnf reinstall package_name` | Reinstalls a package |
| `sudo dnf search package_name` | Searches for packages |
| `sudo dnf info package_name` | Displays package information |
| `sudo dnf list installed` | Lists installed packages |
| `sudo dnf list available` | Lists available packages |
| `sudo dnf autoremove` | Removes unnecessary packages |
| `sudo dnf clean all` | Clears cached package data |
| `sudo dnf history` | Displays package management history |

## 4. Package Management Using YUM

YUM stands for Yellowdog Updater Modified. It is used in older RHEL-based Linux distributions.

| Command | Description |
|---|---|
| `sudo yum check-update` | Checks for available updates |
| `sudo yum update` | Updates installed packages |
| `sudo yum install package_name` | Installs a package |
| `sudo yum remove package_name` | Removes a package |
| `sudo yum search package_name` | Searches for packages |
| `sudo yum info package_name` | Displays package information |
| `sudo yum list installed` | Lists installed packages |
| `sudo yum clean all` | Clears cached package data |
| `sudo yum history` | Displays package management history |

## 5. Snap Package Management

Snap is a package management system used to install and manage Snap applications.

| Command | Description |
|---|---|
| `snap version` | Displays Snap version |
| `snap find package_name` | Searches for Snap packages |
| `sudo snap install package_name` | Installs a Snap package |
| `sudo snap remove package_name` | Removes a Snap package |
| `snap list` | Lists installed Snap packages |
| `sudo snap refresh` | Updates installed Snap packages |
| `snap info package_name` | Displays Snap package information |

## 6. Flatpak Package Management

Flatpak is another system used to install and manage Linux applications.

| Command | Description |
|---|---|
| `flatpak --version` | Displays Flatpak version |
| `flatpak search package_name` | Searches for applications |
| `flatpak install package_name` | Installs an application |
| `flatpak uninstall package_name` | Removes an application |
| `flatpak list` | Lists installed applications |
| `flatpak update` | Updates installed applications |
| `flatpak info package_name` | Displays application information |

