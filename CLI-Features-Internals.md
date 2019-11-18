# CLI Features and Internals

The command line is traditionally the way the user interacts with the operating system. Though less user friendly than the GUI, the CLI is more resource friendly and provides features that makes it is easy to rapidly complete tasks: command chaining, scripting, keyboard shortcuts, command completion.

In this section we look into the most important CLI features in Linux. We focus on Bash, but they should work on other shells as well. We spend time on the anatomy of the shell and best ways to do our chores. The OS/shell provide multiple commands and ways to do a task; if we are aware of the options they provide we can choose the one that's best suited to our needs.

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

Use `strace` to trace the `open` system call when running `ls` and `ls -l`. Notice what files are different. Why?

Use `strace` to connect to a running shell instance (you need the shell PID) and monitor the `execve` and `clone` system calls. Run some builtin command and some external commands and see the difference.

### Documenting for Commands and Command Options

Know about your `man` page sections. Run the commands below and notice the differences.

    man write
    man 2 write
    man printf
    man 3 printf
    man read
    man 2 read

Create a binary file using the command below:

    echo -en "\xaa\xbb\xcc\xdd\xee\xff" > my.bin

Use `hexdump` to dump the information. Look in the manual page of `hexdump` to dump the information in `my.bin` to print `\xaa\xbb\xcc\xdd\xee\xff`.

Look for the `EXAMPLES` section in the `find` manual page. Run the command that lists the files in `/sbin` and `/usr/sbin` folders that are executable but not readable.

Download the page from [here](https://github.com/razvand/linux-fundamentals/wiki) and save it under the name `wiki.html`. Redirect standard error messages to `/dev/null`.

Create a file with binary data (1024 bytes of zero, 1024 bytes of random, 1024 bytes of zero, 1024 bytes from `/bin/false` file starting from offset 2048). Dump the contents using `xxd`. Create binary data by using `dd` and corresponding options; use special files `/dev/urandom` and `/dev/zero`. As an example, the command below creates a 1024 bytes file full of random data:

    dd if=/dev/urandom of=file bs=1024 count=1

### Startup Scripts

Add a persistent alias configuration for `go` and `open` aliases running the command `xdg-open`.

Create a persistent prompt configuration on a prompt you like. Use the `PS1` environment variable. Create your prompt [here](http://ezprompt.net/).

Intall [grip]() using the command

    pip install --user grip

`grip` is installed in `/home/student/.local/bin`. Persistently add `/home/student/.local/bin` to `PATH`. Run `grip`.

### Keyboard Shortcuts

Run `fdisk -l` to list partitions. It doesn't work; you need to run `sudo fdisk -l`. Update the command above with as few actions as possible.

If we want to find out which package does a file belong to, you would run

    dpkg -S /path/to/file

Run the command below to give you the path to the executable for the `md5sum` command:

    which md5sum

Make the smallest number of changes to give you the package that the `md5sum` executable belongs to.

### Command Expansion, One-Liners

Use a one-liner to create `100` files.

Use a one-liner to create `100` files with random content. Use `dd` and `split` command.
