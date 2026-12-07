
# Linux File Management Commands

File management commands are used to create, view, copy, move, rename, and delete files in Linux.


| Command | Description |
|---|---|
| `touch file.txt` | Creates an empty file |
| `touch file1.txt file2.txt` | Creates multiple files |
| `cat > file.txt` | Creates a file and accepts text input |
| `nano file.txt` | Creates or opens a file in Nano editor |
| `cat file.txt` | Displays the complete file content |
| `less file.txt` | Views file content page by page |
| `more file.txt` | Displays file content one page at a time |
| `head file.txt` | Displays the first 10 lines |
| `head -n 5 file.txt` | Displays the first 5 lines |
| `tail file.txt` | Displays the last 10 lines |
| `tail -n 5 file.txt` | Displays the last 5 lines |
| `tail -f file.log` | Continuously displays new log entries |
| `cp file.txt backup.txt` | Copies a file |
| `cp file.txt /home/user/` | Copies a file to another directory |
| `cp -r folder1 folder2` | Copies a directory and its contents |
| `cp -i file.txt backup.txt` | Asks before overwriting a file |
| `cp -v file.txt backup.txt` | Displays the copying operation |
| `mv file.txt /home/user/` | Moves a file to another directory |
| `mv old.txt new.txt` | Renames a file |
| `mv folder1 folder2` | Moves or renames a directory |
| `mv -i file.txt backup.txt` | Asks before overwriting |
| `mv -v file.txt backup.txt` | Displays the moving operation |
| `rm file.txt` | Deletes a file |
| `rm -i file.txt` | Asks for confirmation before deletion |
| `rm -f file.txt` | Forces file deletion without confirmation |
| `rmdir folder1` | Removes an empty directory |
| `rm -r folder1` | Removes a directory and its contents |
| `rm -ri folder1` | Asks for confirmation while deleting recursively |

**Warning:** The `rm` command can permanently delete files. Always check the file or directory name before running it. Avoid using `rm -rf` unless you fully understand its effects.
|---|---|
| `file file.txt` | Identifies the file type |
| `stat file.txt` | Displays detailed file information |
| `wc file.txt` | Displays line, word, and byte counts |
| `wc -l file.txt` | Counts the number of lines |
| `wc -w file.txt` | Counts the number of words |
| `wc -c file.txt` | Counts the number of bytes |
| `du -h file.txt` | Displays file disk usage in readable format |
| `find . -name "file.txt"` | Searches for a file by name |
| `find . -type f` | Lists files recursively |
| `find . -type d` | Lists directories recursively |
| `find . -name "*.txt"` | Finds all text files |
| `grep "Linux" file.txt` | Searches for a word in a file |
| `grep -i "linux" file.txt` | Searches without case sensitivity |
| `grep -n "Linux" file.txt` | Displays matching lines with line numbers |
| `diff file1.txt file2.txt` | Compares two files line by line |
| `cmp file1.txt file2.txt` | Compares two files byte by byte |

