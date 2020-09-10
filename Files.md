# Working with Files

Files are the most visibile part of the operating system. We use file to store configuration information, to store data and to store programs / applications. Files are structured in a hierarchical fashion called the file system.

In this section we into how files are typically handled in the operating systems and focus on Linux and Linux commands. We look into the internals of file handling, common scenarios and common pitfalls. We show commond commands and shell features dealind with files (such as redirection). We deal with both files (creating, moving, deleting, listing) and file content (pattern matching, selecting, replacing).

## Contents

* file descriptors
* redirections and pipes review
* process substitution
* lsof
* fuser
* opening files
* file permissions
* file types
* FHS
* /dev, /proc
* regex

## Demos

File information using ls, stat

List files using find

File names; command expansion vs xargs

Redirections and pipes; total file size

    sleep 30 > a.txt
    sleep 30 < a.txt
    sleep 30 < a.txt > b.txt 2> c.txt
    cat | sleep 30 | cat

regular expressions

## Tasks

### Listing

**TODO**: List the contents of the home folder.

**TODO**: List the contents of the home folder in at least three different ways, i.e. by using `ls` with three different arguments.

**TODO**: List the contents of the root directory (''/'').

**TODO**: List the contents of the root directory in two different ways (''/'').

**TODO**: List the contents of the `~/razvand/` folder.

**TODO**: List the contents of the `~/razvand/memories/` folder.

**TODO**: List the contents of the `~/razvand/memories/` in two different ways.

**TODO**: List the hierarchy (all files, subfolders, files in subfolders, subfolders in subfolders etc.) of the `~/razvand/` folder. Use `tree`.

**TODO**: List the hierarchy (all files, subfolders, files in subfolders, subfolders in subfolders etc.) of the `~/razvand/memories/` folder. Use `tree`.

**TODO**: List the hierarchy (all files, subfolders, files in subfolders, subfolders in subfolders etc.) of the `~/razvand/memories/` in two different ways, i.e. by using `tree` with two different arguments.

### Script Listing

The `do-list` script in `~/razvand/` lists the contents of the current folder, or, if an argument is provided, the contents of the folders passed as argument.

For example:

```
thales@vmx:~$ cd razvand

thales@vmx:~/razvand$ ./do-list
another-one  do-list  first-one  house  memories  myscript  old-memories  symlink

thales@vmx:~/razvand$ ./do-list memories
books  movies  places

thales@vmx:~/razvand$ cd ..

thales@vmx:~$ razvand/do-list
B_Cainaru     Daniel_B  alex_s   bogdand  costi       cristina  mihaela_smuc  raulc    silviu   vanin
Craciunica_B  Dragos1   andreea  cosmina  cristian_u  dragos    movie         razvand  teodorm  vlad

thales@vmx:~$ razvand/do-list razvand
another-one  do-list  first-one  house  memories  myscript  old-memories  symlink

thales@vmx:~$ razvand/do-list razvand/memories/
books  movies  places
```

**TODO**: Use the `do-list` Do the following:

* List the contents of the home folder.
* List the contents of the `/usr/share/man` folder.
* List the contents of the `/usr/share/man` while in the `/usr/share` folder.
* List the contents of the `/usr/share/man` while in the `/var/lib` folder.
* List the contents of the `/usr/share/man` while in the home folder.

### File Hierarchy

If not already created, create a folder named after you.

**TODO**: Create a hierarchy in your folder identical to the one in `~/razvand/memories/`. Folder must have the same contents (files and folders). Files must have the same content (text).

**TODO**: Create a hierarchy in your folder identical to the one in `~/razvand/first-one/`. Folder must have the same contents (files and folders). Files must have the same content (text).

**TODO**: Create a hierarchy in your folder identical to the one in `~/razvand/another-one/`. Folder must have the same contents (files and folders). Files must have the same content (text).

**TODO**: Create a copy of the `memories/` folder in another folder named `old-memories/`. Update that folder to match the contents of the folder `~/razvand/old-memories/`. Do not creat the folder from zero, update the contents of the copied folder.

### File Information and Listing

If you haven't already cloned the repository clone it using the command:

```
git clone https://github.com/razvand/linux-fundamentals.git
```

Enter the `linux-fundamentals/` folder, then enter the `files-02/` subfolder, then the `find/` subfolder.

```
$ cd linux-fundamentals/
$ ls
01-cli  02-files  03-processes  04-boot  05-network  LICENSE  README.md
$ cd 02-files/
$ ls
bttrack.log  diacritics  find  loki  rename  students.csv  template.wiki  update-name
$ cd find/
$ ls
etc.tar.gz
```

Let's first create a hierarchy using the command:

    tar xf etc.tar.gz

After the command above there will be an `etc/` folder. We use `find` to browse the `etc/` hierarchy.

Let's use the commands below to show certain entries:

    find etc/
    find etc/ -type f
    find etc/ -type f -name 'a*'
    find etc/ -type f -name 'a*.*'

**TODO**: List all symbolic links in `etc/`. List all symbolic links starting with `a`. **Hint**: Symbolic links are `-type l`.

We can apply certain operations to a given files, such as the ones below:

    find etc/ -type f -exec stat -c "%s" {} \;
    find etc/ -type f -exec stat -c "%s,%n" {} \;
    find etc/ -type f -exec stat -c "%s,%n" {} \; | sort -n
    find etc/ -type f -exec stat -c "%s,%n" {} \; | sort -n | tail -10

**TODO**: Remove all symbolic links in `etc/` starting with `a`.

We can select certain entries after permisions. For example, to list all files with execution permissions for all users, we use:

    find etc/ -type f -perm -111
    find etc/ -type f -perm -111 -exec ls -l {} \;

We can select files after access time, such as:

    find etc/ -type f -mtime -25
    find etc/ -type f -newer etc/apt/trusted.gpg

**TODO**: List all files of size `0`. Then list all files with size greater than `20KB`. Use the `-size` option for the `find` command.

**TODO**: List the first 10 regular files (i.e. `-type f`) in the `/etc` hierarchy (i.e. including files in folders, subfolders, subsubfolder) sorted by size.

**Tough**: Create 2-3 files with space characters (blanks) in their names in `etc/`. Add some random data to them. Compute the sum of the size of all files in `etc/`.

### Shell Escapes

**TODO**: Create a folder named `weird/`.

**TODO**: In this folder create subfolders named `Sound Bites/`, `Helper*Scripts/`, `~` (*tilde*).

**TODO**: In any of these folders create files named: `2+2=5>4.txt`, `stick|stones.png`, `him&I.wav`, `lock;stock.avi`, `.translucent`, `-f`, `--help`.

**Hint**: Hidden entries start with `.` (*dot*). To list hidden entries, use `ls -a`; `-a` option stands for *all*, meaning list *all* files, **including** hidden files.

**TODO**: Use `stat` to show information about any of the above files.

**TODO**: Use `stat` to show only the size of these files.

**TODO**: Use `stat` to show both the name and the size of these files separated by comma.

**TODO**: Use `find` to list all entries with `>` in their names.

**TODO**: Use `find` to list all entries with `;` in their names. The only entry with `;` in its name is `lock;stock.avi`.

**TODO**: Use `find` to list all entries with `-` in their names.

**TODO**: Use `find` combined with `-exec` and `stat` to show the name and size of all entries with `&` in their names.

**TODO**: Use `find` combined with `-delete` to remove all entries with `-` in their names.

**TODO**: Remove all the remaining entries in the `weird/` subfolder one by one.

**TODO**: Create a file named `"Hilbert spaces"`; the name has quotes (`"`) in it.

**TODO**: Create a file named `'Escher, Godel, Bach'`; the name has single quotes (`'`) in it.

**TODO**: Create a file named `Break\Rules`; the name has a backslash (`\`) in it.

**Tough**: Create a file named `Hack'n"Slash\Champion""of''the\\World\"Hip\'Hip`. The name has all those characters: backslash (`\`), quotes (`"`), single quotes (`'`). 

#### Do It Yourself

**TODO**: Create your own weirdly named files and folders. Use as many shell metacharacters as possible in their names.

**TODO**: Use `ls`, `tree`, `find` to traverse / inspect the created files and folder.

**TODO**: Remove all created entries one by one.

### Archives

If you haven't already cloned the repository clone it using the command:

```
git clone https://github.com/razvand/linux-fundamentals.git
```

Enter the `linux-fundamentals/` folder.

Archives are collections of files. Archiving tools will often include compression.

Archive operations are: creating/packing, unpacking and listing contents.

We usually create `.zip`, `.tar`, and `.tar.gz` files. Use the commands below to create archive files:

```
tar cvf qemu-share.tar /usr/share/qemu
tar czvf qemu-share.tar.gz /usr/share/qemu
zip -r qemu-share.zip /usr/share/qemu
```

We list archive contents using the commands below:

```
tar tf qemu-share.tar
tar tzf qemu-share.tar.gz
unzip -l qemu-share.zip
```

We unpack archive files using the commands below:

```
tar xvf qemu-share.tar
tree usr
rm -fr usr

tar xzvf qemu-share.tar.gz
tree usr
rm -fr usr

unzip qemu-share.zip
tree usr
```

**TODO**: Create a `.tar`, a `.tar.gz` and a `.zip` archive with all files in `/etc/`. List archive contents.

**TODO**: Create a `.tar`, a `.tar.gz` and a `.zip` archive with your work folder for this training.

**TODO**: Create a `.zip` archive with all files with the `.conf` extension in `/etc/`.

**Tough**: Get the contents from the `loki` file. It's a matroshka file using compressed / archived files one into the other.

### Redirections and Pipes

We use `command > file` to redirect the output of `command` to `file`. We use `command 2> file` to redirect the error output of `command` to file.

**TODO**: Redirect the output of the `ps -ef` command in the file `processes.lst`.

**TODO**: Append the output of the `ls /proc` command to the file `processes.lst`.

**TODO**: Redirect the output of the `lsof -p $$` command to the file `open-files.txt`.

Use the command below to trace system calls for `ls -l`:

    strace -e openat ls -l

**TODO**: Redirect `ls` output (i.e. standard output) to `ls.out` and `strace` output (i.e. standard error) to `strace.out`.

### One Liners

Run the two commands below to create files and folders:

    for i in $(seq -f "%02g" 1 3); do touch test-"$i".txt; done
    for i in $(seq -f "%02g" 0 12); do mkdir uso-curs-"$i"; done

We used a one-liner to create files and folders.

**TODO**: Write a one-liner that creates 13 folders and in each folder creates a subfolder named `slides/` and two files called `notes.txt` and `resources.txt`.

If you haven't already cloned the repository clone it using the command:

```
git clone https://github.com/razvand/linux-fundamentals.git
```

Enter the `linux-fundamentals/` folder, then enter the `files-02/` subfolder, then the `rename/` subfolder.

Copy files in `src/` in the current folder:

    cp src/* .

We want to rename all files using the `.c` extension to use the `uso_` prefix. We use the one-liner:

    for i in *.c; do mv "$i" uso_"$i"; done

Remove new files and copy them again from the `src/` folder:

    rm *.c
    cp src/*.c .

**TODO**: Write a one-liner that add the `_uso` suffix for all `.c` files. That is `ptr.c` becomes `ptr_uso.c`. Use the `basename` command.

**TODO**: Access the `update-name/` subfolder. Rename all files from `1.tex`, `2.tex`, ..., `20.tex` to `01.tex`, `02.tex`, ..., `20.tex`.

**Tough**: As the `student` user, use redirection to write `1` in the `/proc/sys/net/ipv4/ip_forward` file. Write `0` in the `/proc/sys/kernel/randomize_va_space` file.

### Regular Expressions

If you haven't already cloned the repository clone it using the command:

```
git clone https://github.com/razvand/linux-fundamentals.git
```

Enter the `linux-fundamentals/` folder.

We want to use regular expressions to parse the `students.csv` files. Use `grep` to extract the following:

* students in group 315CC
* students in group 315CC whose first grade is `9` (the first of of the three grade columns)
* students in group 315CC whose second grade starts with `7` (the second of of the three grade columns)
* students in group 315CC whose third grade starts with `6` (the last of of the three grade columns)

**TODO**: Access the `diacritics/` subfolder. In the `in/` subfolder there are files using old diacritics (_cedilla below_); we want to use newer diacritics (_comma below_), as in the `expected/` subfolder. The complete list is in the `diacritice_ro.txt` file.

Use the command below to see the binary code for the diacritics:

    xxd diacritice_ro.txt

In the `solution` script you have the `sed` command to convert the `ş` diacritic (_cedilla below_) to the `ș` diacritic (_comma below_).

**TODO**: Extend the `solution` script to conver the other diacritics: `ţ`, `Ş` și `Ţ`.

**TODO** Create the `lab-01.wiki`, `lab-02.wiki`, ..., `lab-20.wiki` files starting from the `template.wiki` file. They will have the same content except for the title line which will have a corresponding lab index.

**TODO**: The `bttrack.log` file stores logging information from a BitTorrent server. Parse the file to only list the download size, IP address of peer and client name. Only parse lines that contain the `/GET /announce` string.
