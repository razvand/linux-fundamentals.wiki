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

use ps for process information

use pidstat for monitoring

ps vs pgrep

iotop

### Signals, Detaching, Daemons

start bittorrent client with nohup

run tmux

### Processes and Executables

run process from dynamic executable in chroot

### Scheduling, Measurements

nice, renice
