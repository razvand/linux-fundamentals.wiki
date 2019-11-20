# Partitions, Kernel and Booting

Operating systems and applications require a persistent storage medium, usually a disk. Disks host file systems: organized files that are then accessible to applications and users. The operating system kernel itself is stored as part of the file system.

Disks are split into partitions, each partition hosting specific information as part of a file system. We say that a partition is **formatted** using a file system. It may be the case that different operating sytems are stored in different partitions, allowing them to coexist and be run sequentially in what we call //dual-boot// (or //multi-boot//). One partition will host the operating system kernel image; when the system is started a boot sequence goes to boot a given operating system kernel image; the operating system will then load the first process (called the //init// process) which in turn starts all the other apps.

In this section we inspect the system under use, looking at kernel information, system and service logging and disk layout. We use common back end tools to alter the disk and file system configuration.

## Contents

* kernel, kernel image, /proc/cmdline
* kernel modules
* partitions, fdisk, gparted
* mkfs, mount, umount, /etc/fstab
* UUID, /dev/by- entries
* filesystem in file, iso files
* bootloader, boot order
* init, systemd, startup processes
* dmesg, syslog, /var/log

## Demos

Inspect kernel and kernel module configuration

Inspect partitions and disks, investigate an USB stick

Look in /etc/fstab

GRUB investigation

systemd commands

## Tasks

### Disk Management

add a new disk to virtual machine; partition, format, mount

add entry in /etc/fstab

### Filesystem Images

create ISO from /etc, mount ISO

create image file, format as ext4, mount, unmount

### GRUB Configuration

add grub timeout

add verbose to grub
