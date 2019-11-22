# Partitions, Kernel and Booting

Operating systems and applications require a persistent storage medium, usually a disk. Disks host file systems: organized files that are then accessible to applications and users. The operating system kernel itself is stored as part of the file system.

Disks are split into partitions, each partition hosting specific information as part of a file system. We say that a partition is **formatted** using a file system. It may be the case that different operating sytems are stored in different partitions, allowing them to coexist and be run sequentially in what we call _dual-boot_ (or _multi-boot_). One partition will host the operating system kernel image; when the system is started a boot sequence goes to boot a given operating system kernel image; the operating system will then load the first process (called the _init_ process) which in turn starts all the other apps.

In this section we inspect the system under use, looking at kernel information, system and service logging and disk layout. We use common back end tools to alter the disk and file system configuration.

## Contents

* kernel, kernel image, /proc/cmdlinemkisofs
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

### Special Device Files

Look for all the device files in `/dev/` and look for those with the major number `1`. What is each device useful for? Look for `man` pages for these devices and test their purpose using `cat` or `dd` or `echo`.

### Disk Management

Investigate the disk and filesystems in the virtual machine. Look for disk names, number of partitions, UUIDs, file system. Check the `/etc/fstab` file.

We aim to add a new disk and configure it properly in the virtual machine. First shut down the virtual machine. Then right-click the virtual machine entry and go to `Settings -> Storage -> Controller: SATA -> Add hard disk -> Create New Disk -> VDI -> Dynamically allocated`. Use 2GB for the new disk. Now start the virtual machine again.

The new disk should be under `/dev/sdb`. Create three partitions on the disk; choose any size you want.

Format the partitions using EXT4, NTFS and VFAT (FAT32) respectivelly. Do `mkfs<TAB><TAB>` in the command line to look for the approapriate tools.

Mount the three partitions under `/mnt/sdb1`, `/mnt/sdb2`, `/mnt/sdb3`.

Find out the UUID of the three partitions.

Mount the three partitions permanently using `/etc/fstab`. Reboot the virtual machine and see if if works.

### Filesystem Images

Create an `.iso` file from the `/etc` hierarchy. Use `genisoimage` for that. Mount the ISO file into a local folder; it's mounted read-only. Then unmount it.

For testing purposes or for virtualization/emulation or simulations we can create filesystems inside files, similar to the VDI disk file we created above for the virtual machine. Create a file of size 200 MB filled with zeroes; use `dd`. Format the file using EXT4. Then mount the file into a local folder, check the contents and unmount it.

### GRUB Configuration

Configure GRUB in `/etc/default/grub` for the following:
  * the boot menu should **not** be hidden (i.e. comment out the `hidden` line in the configuration file)
  * the timeout should be `30` seconds
  * there should be no splash option and the booting process should be `verbose` not `quiet`

Apply configurations by running:

    sudo update-grub

The reboot the system and see if the new boot menu corresponds to the above requirements.
