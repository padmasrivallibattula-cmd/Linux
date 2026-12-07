
# Linux Process Management Commands

Process management commands are used to monitor, control, start, and terminate running processes in Linux.

A process is a program or application that is currently running in the operating system.

## 1. Viewing Running Processes

| Command | Description |
|---|---|
| `ps` | Displays processes associated with the current terminal |
| `ps -e` | Displays all running processes |
| `ps -ef` | Displays all processes in full format |
| `ps aux` | Displays detailed information about running processes |
| `ps -u username` | Displays processes belonging to a specific user |
| `ps -p PID` | Displays information about a specific process |
| `ps -ef --forest` | Displays processes in a tree structure |
| `pstree` | Displays processes in a tree format |

## 2. Monitoring Processes in Real Time

| Command | Description |
|---|---|
| `top` | Displays real-time process information |
| `htop` | Provides an interactive process monitoring interface |
| `top -u username` | Displays processes belonging to a user |
| `top -p PID` | Monitors a specific process |
| `uptime` | Displays system running time and load averages |

Note: `htop` may need to be installed separately.

## 3. Finding Process IDs

PID stands for Process ID. Every running process has a unique process identifier.

| Command | Description |
|---|---|
| `pidof firefox` | Displays the PID of a running application |
| `pgrep firefox` | Finds process IDs by process name |
| `pgrep -a python` | Displays matching PIDs and command names |
| `ps -p 1234` | Displays details of process ID 1234 |
| `echo $$` | Displays the current shell's PID |

## 4. Terminating Processes

The `kill` command sends signals to processes.

| Command | Description |
|---|---|
| `kill PID` | Sends the default termination signal (SIGTERM) |
| `kill -15 PID` | Sends SIGTERM to a process |
| `kill -9 PID` | Sends SIGKILL to forcefully terminate a process |
| `kill -l` | Lists available signal names |
| `killall firefox` | Sends a signal to processes matching a name |
| `pkill firefox` | Sends a signal to processes matching a name |

Note: Use `SIGTERM` first to allow a process to shut down properly. Use `SIGKILL` only when necessary.

## 5. Managing Process Priority

Linux uses process priority values called nice values.

Nice values generally range from -20 to 19:
- -20: Highest scheduling priority.
- 0: Default nice value.
- 19: Lowest scheduling priority.

| Command | Description |
|---|---|
| `nice command` | Runs a command with the default adjusted priority |
| `nice -n 10 command` | Runs a command with nice value 10 |
| `sudo nice -n -5 command` | Runs a command with a higher priority |
| `renice 10 -p PID` | Changes the nice value of a running process |
| `ps -o pid,ni,comm -p PID` | Displays process priority information |

## 6. Managing Background and Foreground Processes

| Command | Description |
|---|---|
| `command &` | Runs a command in the background |
| `jobs` | Displays jobs started in the current shell |
| `jobs -l` | Displays jobs with their process IDs |
| `bg` | Resumes a suspended job in the background |
| `bg %1` | Resumes job number 1 in the background |
| `fg` | Brings the current job to the foreground |
| `fg %1` | Brings job number 1 to the foreground |
| `Ctrl + Z` | Suspends the foreground process |
| `Ctrl + C` | Sends an interrupt signal to the foreground process |
| `wait` | Waits for background jobs to finish |

## 7. Running Processes After Logout

| Command | Description |
|---|---|
| `nohup command &` | Runs a command so it can continue after terminal logout |
| `nohup command > output.log 2>&1 &` | Runs a command in the background and redirects output |
| `disown` | Removes a job from the shell's job table |
| `disown %1` | Removes job number 1 from the shell's job table |

