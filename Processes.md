# Working with Processes

Almost every action happenning in an operating system is (part of) a process. A process is the abstraction of activity in the operating system: it gets created from a program / executable that stores the action action, it uses computing resources (memory, CPU, I/O) and ends up with a result.

Understanding how processes work is essential for efficient use of computing resources. In this section we look into the internals of process creation, process interaction, monitoring and running. We look into security-related features such as isolation and limitations and how we can trace, debug and profile processes.

## Contents

* process attributes, PCB
* daemonizing: nohup, disown, dtach, tmux
* signals, kill, pkill
* process monitoring
* scheduling, times
* ltrace, strace
* nice, renice
* perf
* isolation, namespaces, containers, groups
* virtual address space, memory usage
* resource limitations
* processes and executables

## Demos

Use cases for process commands

Sending signals, using dd

Creating daemons

tmux

static vs dynamic executables

time measurements, scheduling

## Tasks

### Process Information

Use commands below to find out which processess have opened files in respective folders:

    lsof +D /home/student/
    sudo lsof +D /var/

List all processes belonging to the `student` user. List all processes whose parent process ID is `1`. Then use `pgrep` (not `ps`) to get the PIDs for these processes.

List all processes **not** belonging to the `student` user. Print the PID, complete command, PPID, CPU running time, phyisical memory (RSS - _resident set size_). Sort these processes by RSS.

Run `iotop` to monitor process I/O actions in the system.

Use the commands `iostat`, `pidstat`, `vmstat`, `mpstat` to monitor (once every 5 seconds) system processes and their activity.

Use `strace` to see which files from `/proc` are opened, respectively, by `lsof`, `pmap` and `free`.

### Signals, Detaching, Daemons

Check the contents of the `batman.sh`. Then start the script and send the appropriate signals to the script to make it print the string `go ahead make my day`.

Ideally you would run a networking client as a background process (such as a Bittorrent client). Since the VM we're using doesn't have Internet access, we'll simulate it with `sleep 100` call. Start `sleep 100` as a dettached / background process using `nohup` and `disown`.

Run `tmux` and create three panes. In one pane run vim, in another one go to the `/etc/` folder and in another start an HTTP server using the command:

    python -m SimpleHTTPServer

### Processes and Executables

We can use `chroot` to isolate a process in a given filesystem. Run the `netstat` command inside a chroot environment. You have to copy all dynamic libraries full path in the chroot environment. See documentation [here](https://www.geeksforgeeks.org/chroot-command-in-linux-with-examples/).

### Scheduling, Measurements

Use `/usr/bin/time -v` to get information about running the two commands below (yes, the same command running twice):

    find /usr
    find /usr

Do the same thing for the commands:

    find /usr
    find /usr > /dev/null

Explain the differences.

Access the `yield/` folder. See the `yield.c` and the `run-many` files. Use `make` to compile the C source code. Then run the `run-many` script with different arguments:

    ./run-many 1
    ./run-many 2
    ./run-many 3
    ./run-many 4
    ./run-many 5

Explain the results.

Access the `nice/` folder. See the `cpu.c` and the `start-all` files. Use `make` to compile the C source code. Then run the `start-all` script. Explain the results.
