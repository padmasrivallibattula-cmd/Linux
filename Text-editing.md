
# Linux Text Editing Commands

Linux text editing commands are used to create, modify, replace, and manage text inside files.

## 1. Editing Files Using Nano

Nano is a simple command-line text editor in Linux.

| Command | Description |
|---|---|
| `nano file.txt` | Opens or creates a file |
| `nano -l file.txt` | Opens a file with line numbers |
| `nano -v file.txt` | Opens a file in view-only mode |
| `nano +10 file.txt` | Opens a file at line 10 |

### Useful Nano Shortcuts

| Shortcut | Description |
|---|---|
| `Ctrl + O` | Saves the file |
| `Ctrl + X` | Exits Nano |
| `Ctrl + K` | Cuts the current line |
| `Ctrl + U` | Pastes the cut text |
| `Ctrl + W` | Searches for text |
| `Ctrl + \` | Searches and replaces text |
| `Ctrl + G` | Displays help |
| `Ctrl + C` | Displays the current cursor position |
| `Alt + U` | Undoes the last action |
| `Alt + E` | Redoes the last undone action |

## 2. Editing Files Using Vim

Vim is a powerful command-line text editor.

| Command | Description |
|---|---|
| `vim file.txt` | Opens or creates a file |
| `vi file.txt` | Opens a file using Vi |
| `vim -R file.txt` | Opens a file in read-only mode |

### Vim Modes

| Mode | Description |
|---|---|
| Normal Mode | Used for navigation and editing commands |
| Insert Mode | Used to insert or type text |
| Visual Mode | Used to select text |
| Command-line Mode | Used to save, quit, and execute commands |

### Useful Vim Commands

| Command | Description |
|---|---|
| `i` | Enters Insert Mode before the cursor |
| `a` | Enters Insert Mode after the cursor |
| `o` | Opens a new line below |
| `O` | Opens a new line above |
| `Esc` | Returns to Normal Mode |
| `dd` | Deletes the current line |
| `yy` | Copies the current line |
| `p` | Pastes copied or deleted text |
| `u` | Undoes the last change |
| `Ctrl + R` | Redoes the last undone change |
| `x` | Deletes the character under the cursor |
| `:w` | Saves the file |
| `:q` | Quits Vim |
| `:wq` | Saves and quits |
| `:q!` | Quits without saving |
| `/word` | Searches for a word |

## 3. Creating and Editing Files Using Redirection

| Command | Description |
|---|---|
| `echo "Hello" > file.txt` | Creates or overwrites a file with text |
| `echo "Hello" >> file.txt` | Appends text to a file |
| `cat > file.txt` | Creates or overwrites a file using keyboard input |
| `cat >> file.txt` | Appends keyboard input to a file |
| `printf "Hello\n" > file.txt` | Writes formatted text into a file |
| `tee file.txt` | Writes input to a file and displays it |
| `tee -a file.txt` | Appends input to a file and displays it |

Note: Press `Ctrl + D` to finish keyboard input when using `cat`.

## 4. Editing Text Using sed

The `sed` command is a stream editor used to search, replace, delete, and modify text.

| Command | Description |
|---|---|
| `sed 's/old/new/' file.txt` | Replaces the first matching occurrence on each line |
| `sed 's/old/new/g' file.txt` | Replaces all matching occurrences on each line |
| `sed -i 's/old/new/g' file.txt` | Replaces text directly in the file |
| `sed -n '1,5p' file.txt` | Displays lines 1 to 5 |
| `sed '3d' file.txt` | Deletes line 3 from the output |
| `sed -i '3d' file.txt` | Deletes line 3 directly from the file |
| `sed '/Linux/d' file.txt` | Removes lines containing Linux from the output |

## 5. Editing Text Using awk

The `awk` command is used to process and manipulate structured text.

| Command | Description |
|---|---|
| `awk '{print $1}' file.txt` | Displays the first field of each line |
| `awk '{print $2}' file.txt` | Displays the second field of each line |
| `awk '{print $1, $2}' file.txt` | Displays the first two fields |
| `awk 'NR==1' file.txt` | Displays the first line |
| `awk 'NR>2' file.txt` | Displays lines after the second line |
| `awk 'END {print NR}' file.txt` | Displays the total number of lines |

