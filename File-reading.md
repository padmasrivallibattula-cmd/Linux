
# Linux File Reading Commands

File reading commands are used to view, read, search, and inspect the contents of files in Linux.

| Command | Description |
|---|---|
| `cat file.txt` | Displays the complete file content |
| `cat -n file.txt` | Displays content with line numbers |
| `cat -b file.txt` | Numbers non-empty lines |
| `tac file.txt` | Displays file content in reverse line order |
| `nl file.txt` | Displays file content with line numbers |
| `less file.txt` | Reads a file page by page |
| `more file.txt` | Displays file content one screen at a time |
| `less -N file.txt` | Displays line numbers while reading |
| `cat file.txt \| less` | Opens command output in a page-by-page viewer |
| `Space` | Moves to the next page |
| `b` | Moves to the previous page |
| `Enter` | Moves down one line |
| `g` | Goes to the beginning |
| `G` | Goes to the end |
| `/word` | Searches for a word |
| `n` | Moves to the next search result |
| `q` | Quits the viewer |
| `head file.txt` | Displays the first 10 lines |
| `head -n 5 file.txt` | Displays the first 5 lines |
| `head -c 20 file.txt` | Displays the first 20 bytes |
| `tail file.txt` | Displays the last 10 lines |
| `tail -n 5 file.txt` | Displays the last 5 lines |
| `tail -n 20 file.txt` | Displays the last 20 lines |
| `tail -f file.log` | Continuously displays new log entries |
| `tail -F file.log` | Follows a log file even if it is recreated |
| `grep "Linux" file.txt` | Searches for the word Linux |
| `grep -i "linux" file.txt` | Searches without case sensitivity |
| `grep -n "Linux" file.txt` | Displays matching lines with line numbers |
| `grep -v "Linux" file.txt` | Displays lines that do not match |
| `grep -c "Linux" file.txt` | Counts matching lines |
| `grep -r "Linux" directory/` | Searches recursively inside a directory |
| `grep -w "Linux" file.txt` | Matches the whole word |
| `wc file.txt` | Counts lines, words, and bytes |
| `wc -l file.txt` | Counts the number of lines |
| `wc -w file.txt` | Counts the number of words |
| `wc -c file.txt` | Counts the number of bytes |
| `wc -m file.txt` | Counts the number of characters |
| `diff file1.txt file2.txt` | Compares two files line by line |
| `cmp file1.txt file2.txt` | Compares two files byte by byte |
| `comm file1.txt file2.txt` | Compares sorted files line by line |

