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

### File Information and Listing

Listați primele 10 fișiere obișnuite (regular files) din ierarhia /etc (adică din toate directoarele, subdirectoarele și subdirectoarele acestora etc.) sortate în ordinea dimesiunii ocupate de fiecare fișier.

Find-based listing on file hierarchy

Dealing with weird file names

Matroshka archive

### Redirections and pipes

echo 1 > /proc/sys/net/ipv4/ip_forward

strace -e open ls -l ; redirect strace output

### Regular Expressions

grep exercises

sed exercises

parse bttrack.log files
