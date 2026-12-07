
# Linux File Permissions and Ownership Commands

Linux permissions control who can read, write, and execute files and directories.

## 1. Understanding Linux Permissions
Linux has three types of permissions:

| Permission | Symbol | Meaning |
|---|---|---|
| Read | `r` | Allows reading a file |
| Write | `w` | Allows modifying a file |
| Execute | `x` | Allows executing a file |

Linux permissions apply to three categories of users:

| Category | Symbol | Meaning |
|---|---|---|
| User | `u` | Owner of the file |
| Group | `g` | Users belonging to the file's group |
| Others | `o` | All other users |
| All | `a` | User, group, and others |

## 2. Checking File Permissions

| Command | Description |
|---|---|
| `ls -l` | Displays files with permissions and ownership |
| `ls -l file.txt` | Displays permissions of a specific file |
| `stat file.txt` | Displays detailed file information |
| `id` | Displays current user and group IDs |
| `groups` | Displays groups of the current user |


### Symbolic Method

| Command | Description |
|---|---|
| `chmod u+x file.txt` | Adds execute permission to the owner |
| `chmod u-w file.txt` | Removes write permission from the owner |
| `chmod g+w file.txt` | Adds write permission to the group |
| `chmod o-r file.txt` | Removes read permission from others |
| `chmod a+x file.txt` | Adds execute permission to everyone |
| `chmod u=rwx file.txt` | Gives owner read, write, and execute permissions |
| `chmod g=rx file.txt` | Gives group read and execute permissions |

### Numeric Method

Permission values:

| Permission | Numeric Value |
|---|---|
| Read (r) | 4 |
| Write (w) | 2 |
| Execute (x) | 1 |
| No permission | 0 |

Examples:

| Command | Description |
|---|---|
| `chmod 777 file.txt` | Gives all permissions to everyone |
| `chmod 755 file.txt` | Owner gets all permissions; others get read and execute |
| `chmod 644 file.txt` | Owner gets read and write; others get read |
| `chmod 700 file.txt` | Only owner gets all permissions |
| `chmod 600 file.txt` | Only owner gets read and write |

**Note:** Avoid using `777` unless absolutely necessary because it grants everyone full access.

## 4. Changing File Ownership Using chown

The `chown` command changes the owner of a file or directory.

| Command | Description |
|---|---|
| `sudo chown user file.txt` | Changes file owner |
| `sudo chown user:group file.txt` | Changes owner and group |
| `sudo chown :group file.txt` | Changes only the group |
| `sudo chown -R user:group folder/` | Changes ownership recursively |

## 5. Changing Group Ownership Using chgrp

The `chgrp` command changes the group ownership of files and directories.

| Command | Description |
|---|---|
| `sudo chgrp developers file.txt` | Changes file group |
| `sudo chgrp staff file.txt` | Changes group to staff |
| `sudo chgrp -R developers folder/` | Changes group recursively |

## 6. Default Permissions Using umask

The `umask` command controls the default permissions assigned to newly created files and directories.

| Command | Description |
|---|---|
| `umask` | Displays the current umask |
| `umask -S` | Displays umask symbolically |
| `umask 022` | Sets umask to 022 for the current shell |
| `umask 027` | Sets umask to 027 for the current shell |

Example:

```bash
umask 022
touch newfile.txt
mkdir newfolder
ls -l
```

With a typical Linux default:

- New files start from permission `666`.
- New directories start from permission `777`.
- Umask `022` results in file permission `644` and directory permission `755`.

## 7. Special Permissions

Linux provides three special permission types.

| Permission | Numeric Value | Description |
|---|---|---|
| SUID | 4000 | Runs an executable with the file owner's effective user ID |
| SGID | 2000 | Runs an executable with the file group's effective group ID; on directories, new files inherit the directory group |
| Sticky Bit | 1000 | Restricts deletion in a shared directory, typically to the file owner, directory owner, or root |

