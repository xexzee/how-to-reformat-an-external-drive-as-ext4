These are the commands I used to format a WD 8TB exteral hard drive to ext4:

This command lists the drives currently present on the system.
sudo fdisk -l

Example output:

Disk /dev/sdb: 7.28 TiB, 8001529315328 bytes, 15627986944 sectors
Disk model: Elements 25A3   
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 4096 bytes
I/O size (minimum/optimal): 4096 bytes / 4096 bytes
Disklabel type: gpt
Disk identifier: BC5B207B-E5A5-45B2-80B2-A229A2180E53

Device     Start         End     Sectors  Size Type
/dev/sdb1   2048 15627984895 15627982848  7.3T Microsoft basic data

Once the name of the target drive has been identified, in my case "/dev/sdb", begin creating a new partition using the following command: (THIS WILL WIPE THE DISK AND CREATE A NEW PARTITION COVERING THE ENTIRE DISK OVER ANY OLD PARTITIONS)

sudo gdisk /dev/sdb

Example output: 

GPT fdisk (gdisk) version 1.0.8

Partition table scan:
  MBR: protective
  BSD: not present
  APM: not present
  GPT: present

Found valid GPT with protective MBR; using GPT.

Command (? for help):

The gdisk command will walk us through the rest of the partitioning process.

From here, type "n", which will indicate that we want to create a new partition.

Partition number (2-128, default 2):

Type "1", because this is the only partition we want on the disk (we are overwriting the old one)

This option deletes all partitions and creates a new protective MBR.
Proceed? (Y/N):

Type "o" to initiate the creation of a new partition table.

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

Final checks complete. About to write GPT data. THIS WILL OVERWRITE EXISTING
PARTITIONS!!
