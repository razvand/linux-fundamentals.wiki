# CLI Features and Internals

TODO

## Contents

* system information, system investigation
* running a command, fork + exec
* PATH
* startup scripts
* keyboard shortcuts
* history
* command completion
* shell builtins, commands
* aliases
* foreground, background
* redirection
* pipes
* one liners
* command expansion

## Demos

System information

Trace a shell from another shell

Man page browsing

Aliases, environment variables, shell configuration

Keyboard shortcuts

command expansion, one liners

    stat -c "%s" $(find /etc/ -type f -name '*.conf' -size +5k)
    lsof -p $(pgrep bash | tr '\n' ',')

## Tasks

### Call Tracing

ls vs ls -l

trace internal vs external commands (trace execve)

### Documenting for Commands and Command Options

man write vs man 2 write
man printf vs man 3 printf
man read vs man 2 read

hexdump for binary information

find manual example on looking for execution permissions for files in /sbin and /usr/sbin

use wget and save output to file and standard error to /dev/null

create file with binary data (1024 zero, 1024 random, 1024 zero, 1024 from /bin/false offset 2048), dump using xxd

### Startup Scripts

persistent alias configuration

new prompt

add Python pip install to PATH

### Keyboard Shortcuts

fdisk -l, needs sudo

which md5sum; package where md5sum executable is located

### Command Expansion, One-Liners

create 100 files

create 100 files with random content
