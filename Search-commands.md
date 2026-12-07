
# Linux Search Commands

Linux search commands help users locate files, directories, text, and specific patterns within files.

## 1. Searching for Files and Directories

| Command | Description |
|---|---|
| `find . -name "file.txt"` | Searches for a file by name |
| `find /home -name "file.txt"` | Searches inside the /home directory |
| `find . -iname "file.txt"` | Searches without case sensitivity |
| `find . -type f` | Finds all files recursively |
| `find . -type d` | Finds all directories recursively |
| `find . -name "*.txt"` | Finds all text files |
| `find . -empty` | Finds empty files and directories |
| `find . -size +10M` | Finds files larger than 10 MB |
| `find . -mtime -7` | Finds files modified within the last 7 days |
| `find . -user username` | Finds files owned by a specific user |

## 2. Searching Text Using grep

The `grep` command searches for specific words or patterns inside files.

| Command | Description |
|---|---|
| `grep "Linux" file.txt` | Searches for the word Linux |
| `grep -i "linux" file.txt` | Searches without case sensitivity |
| `grep -n "Linux" file.txt` | Displays matching line numbers |
| `grep -v "Linux" file.txt` | Displays lines that do not match |
| `grep -c "Linux" file.txt` | Counts matching lines |
| `grep -w "Linux" file.txt` | Searches for the exact word |
| `grep -r "Linux" directory/` | Searches recursively in a directory |
| `grep -l "Linux" *.txt` | Displays filenames containing the word |
| `grep -o "Linux" file.txt` | Displays only matching text |

## 3. Searching Using Regular Expressions

| Command | Description |
|---|---|
| `grep "^Linux" file.txt` | Finds lines starting with Linux |
| `grep "Linux$" file.txt` | Finds lines ending with Linux |
| `grep "L.nux" file.txt` | Matches a pattern with any single character |
| `grep "[0-9]" file.txt` | Finds lines containing digits |
| `grep -E "Linux|Windows" file.txt` | Searches for either Linux or Windows |

## 4. Locating Files Using locate

The `locate` command searches for files using a prebuilt file database.

| Command | Description |
|---|---|
| `locate file.txt` | Searches for a file by name |
| `locate "*.pdf"` | Searches for PDF files |
| `locate -i file.txt` | Searches without case sensitivity |
| `sudo updatedb` | Updates the locate database |

Note: Install the `plocate` or `mlocate` package if `locate` is unavailable. The database may need updating before newly created files appear.

## 5. Finding Commands and Their Locations

| Command | Description |
|---|---|
| `which python3` | Displays the executable path |
| `whereis python3` | Locates binary, source, and manual files |
| `type ls` | Identifies the command type |
| `command -v python3` | Displays how the shell resolves a command |
| `type -a python` | Displays all matching command definitions and paths |

## 6. Searching Command History

| Command | Description |
|---|---|
| `history` | Displays previously executed commands |
| `history 10` | Displays the last 10 commands |
| `history \| grep "ls"` | Searches command history for ls |
| `Ctrl + R` | Searches command history interactively |

## 7. Combining Search Commands

| Command | Description |
|---|---|
| `find . -name "*.log" \| grep "app"` | Filters matching log filenames |
| `grep -r "error" /var/log/` | Searches for error text in log files |
| `find . -type f \| wc -l` | Counts files recursively |
| `find . -type f -name "*.txt" -exec grep -l "Linux" {} +` | Finds text files containing Linux |

