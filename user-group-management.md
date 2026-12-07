
# Linux User and Group Management Commands

Linux user and group management commands are used to create, modify, delete, and manage user accounts and groups.

## 1. Viewing User Information

| Command | Description |
|---|---|
| `whoami` | Displays the current username |
| `id` | Displays user ID and group ID information |
| `id username` | Displays information about a specific user |
| `groups` | Displays groups of the current user |
| `groups username` | Displays groups of a specific user |
| `who` | Displays currently logged-in users |
| `w` | Displays logged-in users and their activities |
| `getent passwd` | Displays user account entries |
| `getent group` | Displays group entries |
| `cat /etc/passwd` | Displays local user account information |
| `cat /etc/group` | Displays local group information |

## 2. Creating User Accounts

The `useradd` and `adduser` commands are used to create user accounts.

| Command | Description |
|---|---|
| `sudo useradd username` | Creates a user account |
| `sudo useradd -m username` | Creates a user with a home directory |
| `sudo useradd -s /bin/bash username` | Creates a user with Bash as the login shell |
| `sudo useradd -m -s /bin/bash username` | Creates a user with a home directory and Bash shell |
| `sudo adduser username` | Creates a user interactively on Ubuntu/Debian |
| `sudo useradd -M username` | Creates a user without a home directory |

## 3. Setting and Changing Passwords

| Command | Description |
|---|---|
| `sudo passwd username` | Sets or changes a user's password |
| `passwd` | Changes the current user's password |
| `sudo passwd -l username` | Locks a user's password |
| `sudo passwd -u username` | Unlocks a user's password |
| `sudo passwd -d username` | Deletes a user's password |
| `sudo passwd -e username` | Expires a user's password |

## 4. Modifying User Accounts

The `usermod` command is used to modify existing user accounts.

| Command | Description |
|---|---|
| `sudo usermod -l newname oldname` | Changes a username |
| `sudo usermod -d /home/newdir username` | Changes the user's home directory path |
| `sudo usermod -d /home/newdir -m username` | Moves the home directory to the new location |
| `sudo usermod -s /bin/bash username` | Changes the user's login shell |
| `sudo usermod -aG groupname username` | Adds a user to a supplementary group |
| `sudo usermod -g groupname username` | Changes the user's primary group |
| `sudo usermod -L username` | Locks a user account |
| `sudo usermod -U username` | Unlocks a user account |

**Important:** Use `-aG` when adding a user to a supplementary group. Using `-G` without `-a` can replace the user's existing supplementary group memberships.

## 5. Deleting User Accounts

| Command | Description |
|---|---|
| `sudo userdel username` | Deletes a user account |
| `sudo userdel -r username` | Deletes a user and their home directory and mail spool |
| `sudo deluser username` | Deletes a user on Ubuntu/Debian |
| `sudo deluser --remove-home username` | Deletes a user and their home directory on Ubuntu/Debian |

## 6. Creating Groups

The `groupadd` command is used to create new groups.

| Command | Description |
|---|---|
| `sudo groupadd developers` | Creates a group named developers |
| `sudo groupadd testers` | Creates a group named testers |
| `sudo groupadd -g 2000 developers` | Creates a group with a specific GID |
| `getent group developers` | Displays information about a group |

## 7. Modifying Groups

| Command | Description |
|---|---|
| `sudo groupmod -n newgroup oldgroup` | Renames a group |
| `sudo groupmod -g 3000 developers` | Changes a group's GID |
| `sudo gpasswd -a username developers` | Adds a user to a group |
| `sudo gpasswd -d username developers` | Removes a user from a group |
| `sudo gpasswd -A username developers` | Sets a group administrator |

## 8. Deleting Groups

| Command | Description |
|---|---|
| `sudo groupdel developers` | Deletes a group |
| `getent group` | Lists group entries |
| `getent group developers` | Checks whether a group exists |

Note: A group cannot normally be deleted while it is the primary group of an existing user.

## 9. Switching Between Users

| Command | Description |
|---|---|
| `su username` | Switches to another user |
| `su - username` | Switches user with a login environment |
| `su -` | Switches to the root user, if permitted |
| `sudo command` | Executes a command with elevated privileges |
| `sudo -i` | Opens a root login shell |
| `exit` | Exits the current shell or user session |

