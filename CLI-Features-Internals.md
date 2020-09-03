# CLI Features and Internals

The command line is traditionally the way the user interacts with the operating system. Though less user friendly than the GUI, the CLI is more resource friendly and provides features that makes it is easy to rapidly complete tasks: command chaining, scripting, keyboard shortcuts, command completion.

In this section we look into the most important CLI features in Linux. We focus on Bash, but they should work on other shells as well. We spend time on the anatomy of the shell and best ways to do our chores. The OS/shell provide multiple commands and ways to do a task; if we are aware of the options they provide we can choose the one that's best suited to our needs.

## Contents

* system information, system investigation
* shells, CLI shells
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

### Starting Programs. Keyboard Shortcuts

You start programs by:
1. from the GUI, using a GUI icon
2. from the terminal, using a command
3. from the GUI, using `Alt+F2` and then typing in the command name

**TODO**: Use all above modes to start Firefox, Libreoffice, Rythmbox, GNOME Terminal, GNOME Mines, Gedit.

Some programs have keyboard shortcuts you can use. Some keyboard shortcuts are set up by default, most are configurable.

**TODO**: Use `Ctrl+Alt+t` to start a terminal. Use `Ctrl+Shift+t` to start a new tab in the terminal. Use `Ctrl+d` to close a tab in the terminal.

### System Investigation

We use different commands to discover information about the current system: OS version, hardware / CPU, uptime, logged in, users.

```
lsb_release -a
cat /etc/os-release
cat /etc/issue
uname -a
hostname
arch
lscpu
uptime
who
ps -ef
```

What is the Windows equivalent for finding out the above information?

**TODO**: Use the command below to look for commands showing system information:

```
apropos system | grep -i info
```

What does the command `inxi` do? Run the command with `-v 1`, then with `-v 2`, then with `-v 3` arguments.

What does the command `lslogins` do?

Why doesn't the command `sysinfo` work? Look at the next section.

### Internal and External Commands

Internal commands are features inside the shell (called *shell builtins*). External commands rely on outside-of-the-shell tools. These are executable files that are used to run the command.

We find whether a command is shell builtin or an external tool by using `type`:
```
type echo
type cd
type ls
type ps
```

We find the path to the tool executable corresponding to a command by using `which`:
```
which ls
which ps
which echo
```

Why is there an executable path for `echo` since `echo` is a shell builtin?

### Documenting for Commands and Command Options

Know about your `man` page sections. Run the commands below and notice the differences.

    man write
    man 2 write
    man printf
    man 3 printf
    man read
    man 2 read

Some entries are for command-line tools, other are for programmer functions. Section `1` of man pages is for command-line tools, section `2` is for programmer functions.

**TODO**: Use `man man` to look for a description of all sections of man pages.

Create a binary file named `my.bin` using the command below:

    echo -en "\xaa\xbb\xcc\xdd\xee\xff" > my.bin

**TODO**: Show the contents of the `my.bin` file using the `cat` utility. Why isn't anything shown?

**TODO**: Show the binary contents of the `my.bin` file using the `xxd` utility and (separately) the `hexdump` utilities.

**TODO**: Look for the `EXAMPLES` section in the `find` manual page. Run the command that lists the files in `/sbin` and `/usr/sbin` folders that are executable but not readable.

**TODO**: Download the page from [here](https://github.com/razvand/linux-fundamentals/wiki) and save it under the name `wiki.html`. Redirect standard error messages to `/dev/null`. Use `wget`. Then use `curl`. Look into the manual page or search the Internet on how to do it.

**TODO (tough)**: Use the `dd` tool to create file named `rainbow.dat` with binary data (1024 bytes of zero, 1024 bytes of random, 1024 bytes of zero, 1024 bytes from `/bin/false` file starting from offset 2048). Dump the contents using `xxd`. Create binary data by using `dd` and corresponding options; use special files `/dev/urandom` and `/dev/zero`. As an example, the command below creates a 1024 bytes file full of random data:

    dd if=/dev/urandom of=file bs=1024 count=1

Look into the man pages of `dd` for the corresponding options.

Use `xxd` to dump 64 bytes starting from offset 1024 in the `rainbow.dat` file.

### Call Tracing

One way to investigate and debug a system and/or application is to look at the calls it makes. This is called tracing. We can trace library calls (calls to libraries) and system calls (calls to the operating systems). We can trace the `sleep` tool by running:

```
ltrace sleep 3
strace sleep 3
```

We trace `echo` by running:
```
ltrace echo foo
strace echo foo
```

We trace `ls` by running:
```
ltrace ls
strace ls
```

The output is rather complicated so we want to isolate only calls to opening files. We do that by running:

```
strace -e openat ls
```

**Tough**: The `ltrace -e openat ls` command doesn't print anything. Why?

**TODO**: Use `strace` to trace the `open` system call when running `ls` and `ls -l`. Notice what files are different. Why?

**TODO**: Use `strace` to connect to a running shell instance (you need the shell PID) and monitor the `execve` and `clone` system calls. Run some builtin command and some external commands and see the difference.

<!---

### Startup Scripts

**Note**: The easiest way to edit files is to use `nano`.

**TODO**: Edit the `~/.bash_aliases` file and add a persistent alias configuration for the `open` alias running the command `xdg-open`. Use the `alias` shell builtin, see the examples already in `~/.bash_aliases`. Start a new terminal and see if the new alias (`open`) works.

**TODO**: Edit the `~/.bashrc` file and create a persistent prompt configuration on a prompt you like. Use the `PS1` environment variable. Create your prompt [here](http://ezprompt.net/). Start a new terminal to see if the new prompt works.

Install [grip]() using the command

    pip install --user grip

`grip` is now installed in `/home/student/.local/bin`.

**TODO** Edit the `~/.bashrc` file and persistently add `/home/student/.local/bin` to `PATH`. Start a new terminal and run `grip` to see if it works.

--->

### Shell Keyboard Shortcuts

Summary of shell keyboard shortcuts:
* `Ctrl+r`: reverse history search
* `!!`: the last command
* `Alt+.`: the last argument of the last command
* `Ctrl+a`: beginning of line
* `Ctrl+e`: end of line
* `Ctrl+b`: back one character
* `Ctrl+f`: forward one character
* `Alt+b`: back one word
* `Alt+f`: forward one word
* `Alt+d`: delete next word
* `Alt+Backspace`: delete previous word
* `Ctrl+d` (when editing a command): delete next character
* `Backspace`: delete previous character
* `Ctrl+k`: remove until the end of line
* `Ctrl+u`: remove until the beginning of line
* `Ctrl+c`: cancel command
* `Ctrl+d` (with no command, empty prompt): EOF (end input, close shell)

**TODO**: Run `fdisk -l` to list partitions. It doesn't work; you need to run `sudo fdisk -l`. Update the command above with as few actions as possible.

If we want to find out which package does a file belong to, you would run

    dpkg -S /path/to/file

Run the command below to give you the path to the executable for the `md5sum` command:

    which md5sum

**TODO**: Make the smallest number of changes to give you the package that the `md5sum` executable belongs to.

### Command Expansion. One-Liners

Commands can be tied. One command can use the output of another command. This is done two ways.

First, one command can use as input the output of the other command. This is done via pipes:
```
ps -ef | grep root
cat /etc/os-release | grep 'PRETTY_NAME' | cut -d '=' -f 2 | tr -d '"'
```

The other way is to use the output of the other command as the command line argument. This is mostly done for commands that get file names as arguments. We call this command expansion (`$(...)`:

```
seq -f "file-%02g.txt" 1 20                          # Output the strings "file-01.txt", "file-02.txt", ....
touch $(seq -f "file-%02g.txt" 1 20)                 # Create 20 files names file-01.txt, file-02.txt, ....
rm $(seq -f "file-%02g.txt" 1 20)                    # Remove files named file-01.txt, file-02.txt, ....
```

We call these tied commands that can be run in a single line **one-liners**.

**TODO**: Use a one-liner to create `100` files named `test-XYZ.txt` where `XYZ` is `001`, `002`, `003`, ..., `099`, `100`.

**TODO (tough)**: Use a one-liner to create `100` files named `f-XYZ.dat` with random content. Use `dd` and `split` command.

## Summary Questions

* What is a Linux distribution?
* What do we use the `Alt+F2` keyboard shortcut for?
* What is a shell?
* What is a CLI shell?
* What is a command? How does a command differ from a tool? Is `ls` a command or a tool? Is `ls -l` a command or a tool?
* What is a shell builtin?
* What does section 1 of the man pages consist of? What about section 2?
* What is the difference between `strace` and `ltrace`?
* What is a one-liner?
