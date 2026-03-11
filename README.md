# How to Reformat an External Drive as ext4

## Summary
This is a short write-up of the steps I took to reformat a newly purchased external hard disk drive as ext4. The commands used and their output, as well as short explanations of each step, are included here. This is not meant to be an in-depth or all-comprehensive guide, and the process of reformatting a drive may vary based on the hardware and operating system used.

## Specs
HDD: Western Digital Elements Desktop HDD Storage - 8TB (WDBWLG0080HBK-NESN)
Computer:
Operating System:

## Formatting the Drive
### Setup
Make sure the drive that is going to be reformatted is plugged in, powered on, and mounted on the system being used. Many of the following commands require admin/sudo privileges, and the user account being used for this process must have the necessary permissions to run these commands.

### Identifying Target Hard Drive
The first step in reformatting a drive is finding its name on the system.

This command lists all available drives:

`sudo fdisk -l

Example output:

```
Disk /dev/sdb: 7.28 TiB, 8001529315328 bytes, 15627986944 sectors
Disk model: Elements 25A3   
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 4096 bytes
I/O size (minimum/optimal): 4096 bytes / 4096 bytes
Disklabel type: gpt
Disk identifier: BC5B207B-E5A5-45B2-80B2-A229A2180E53

Device     Start         End     Sectors  Size Type
/dev/sdb1   2048 15627984895 15627982848  7.3T Microsoft basic data
```

From this list, the target hard drive can be located based on its model, size, and partitions. In this case, the target drive is a WD Elements 8TB drive, and its been given the name "/dev/sdb" on this system.

The output of "sudo fdisk -l" will include ALL drives, internal and external, on the system, so it's worth taking the time to really make sure that the entry in the list matches up with the drive being targeted for reformatting, especially if there are many drives connected to the system.

### Partitioning
Once the name of the target drive has been found (again, "/dev/sdb" in this case), the old partition on the drive can be deleted, and a new partition can be created in its place.

In some cases, the old partition may not need to be deleted first. Depending on how it was originally set up, and what it's going to be used for after reformatting, it may not even need to be partitioned at all. However, because this guide covers the process of reformatting a drive, which was originally partitioned and formatted to work with Windows, as ext4, which is a Linux filesystem, partitioning is a necessary step in this case.

The old partition will be deleted, and a single new partition will be created that covers the entire drive. The old partition, and all the data inside it, will be PERMANENTLY erased during this process.

#### Deleting the Old Partition
To begin the process of deleting the old partition, use the following command (again, note that this will PERMANENTLY delete the partition AND its data):

`sudo gdisk /dev/sdb

Example output: 
```
GPT fdisk (gdisk) version 1.0.8

Partition table scan:
  MBR: protective
  BSD: not present
  APM: not present
  GPT: present

Found valid GPT with protective MBR; using GPT.

Command (? for help):
```

From here, type "o" and hit enter to initiate the creation of a new partition table, which will delete the old partition:

`Command (? for help): o

Example output:

```
This option deletes all partitions and creates a new protective MBR.
Proceed? (Y/N):
```

From here, type "Y" to confirm the creation of a new partition table (THIS WILL DELETE ALL OLD PARTITIONS AND DATA ON THE DISK):



`Partition number (1-128, default 1):

Type "1", because this is the only partition that is going to be on the disk.



From here, type "n", which will indicate to the gdisk utility that we want to create a new partition on this disk:











ommand (? for help): N
Partition number (1-128, default 1): 1
First sector (34-15627986910, default = 2048) or {+-}size{KMGTP}: 
Last sector (2048-15627986910, default = 15627986910) or {+-}size{KMGTP}: 
Current type is 8300 (Linux filesystem)
Hex code or GUID (L to show codes, Enter = 8300): 
Changed type of partition to 'Linux filesystem'

sudo mkfs.ext4 -T largefile -m 1 /dev/sdb1

Type "w" and hit enter to confirm that you want to commit the changes to the disk. THIS IS PERMANENT. YOU CANNOT UNDO THIS.

Disk /dev/sdb: 7.28 TiB, 8001529315328 bytes, 15627986944 sectors
Disk model: Elements 25A3   
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 4096 bytes
I/O size (minimum/optimal): 4096 bytes / 4096 bytes
Disklabel type: gpt
Disk identifier: D4919D67-56C5-406A-82A6-0EDE9AA3EC8C

Device     Start         End     Sectors  Size Type
/dev/sdb1   2048 15627986910 15627984863  7.3T Linux filesystem

 THIS WILL OVERWRITE EXISTING
PARTITIONS!!
