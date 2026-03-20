# How to Reformat an External Drive as ext4

## [1] Summary

This is a short write-up of the steps I took to reformat a newly purchased external hard disk drive as ext4. The commands used and their output, as well as short explanations of each step, are included here. This is not meant to be a super in-depth guide, and the process of reformatting may vary based on the drive and operating system used.

## [2] Specs

**HDD Model**: Western Digital Elements Desktop HDD Storage - 8TB (WDBWLG0080HBK-NESN)

**Operating System**: Linux Mint 21.3

## [3] Formatting the Drive

### [3.1] Setup

Make sure the drive that is going to be reformatted is plugged in, powered on, and mounted on the system being used. Many of the following commands require admin/sudo privileges, and the user account being used for this process should have the necessary permissions to run these commands.

### [3.2] Identifying Target Hard Drive

The first step in reformatting a drive is finding its name on the system.

This command prints a detailed list of all available drives:

```
sudo fdisk -l
```

Running it should produce output similar to the following, which can be used to find the target drive:

```
Disk /dev/sda: 238.47 GiB, 256060514304 bytes, 500118192 sectors
Disk model: Micron 1100 SATA
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 4096 bytes
I/O size (minimum/optimal): 4096 bytes / 4096 bytes
Disklabel type: gpt
Disk identifier: 915369F3-449A-4004-9655-2D4942328076

Device       Start       End   Sectors  Size Type
/dev/sda1     2048   1050623   1048576  512M EFI System
/dev/sda2  1050624 500117503 499066880  238G Linux filesystem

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

From this list, a hard drive can be located based on its model, size, and partitions. In this case, the target drive is a WD Elements 8TB drive, and it's been given the name "**/dev/sdb**".

> **NOTE:** The output of `sudo fdisk -l` will include all of the drives it can find, internal and external, so it's worth taking the time to make sure that the entry in the list matches up with the drive being targeted for reformatting, especially if there are many drives connected to the system.

### [3.3] Partitioning

Once the name of the target drive has been found, a new partition table can be created, and the drive can be partitioned as needed. For the purposes of this guide, a single new partition will be made that covers the entire drive.

Creating a new partition table and partitioning the drive are not strictly required steps in all cases. This guide covers the process of reformatting a drive, which was originally partitioned and formatted to work with Windows, as ext4, which is a Linux filesystem, so partitioning WILL be necessary in this specific case.

> **WARNING:** Creating a new partition table **WILL PERMANENTLY DELETE ALL OF THE OLD PARTITIONS AND DATA ON THE DISK**. Once this process is completed, it can't be undone.

#### [3.3.1] Creating the Partition Table

To begin the partition table creation process, use the following command (again, note that this process will **PERMANENTLY** delete the existing partitions and data on the drive):

```
sudo gdisk [DRIVE_NAME]
```

Running it will start the `gdisk` utility for the given drive name, and prompt for a command in order to continue:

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

From here, type "o" and hit enter to initiate the creation of a new partition table:

```
Command (? for help): o
This option deletes all partitions and creates a new protective MBR.
Proceed? (Y/N):
```

Type "Y" and hit enter to confirm. If there were no issues, there should see no additional output, and `gdisk` will again prompt for a command:

```
Proceed? (Y/N): Y

Command (? for help): 
```

At this point, the changes to the drive have not been committed to the physical disk yet. A final confirmation step is required to actually write any changes.

To commit the creation of a new partition table to the disk, type "w" and hit enter, then provide a final confirmation by typing "Y" and hitting enter again (this will be the necessary final step in all `gdisk` commands):

```
Command (? for help): w

Final checks complete. About to write GPT data. THIS WILL OVERWRITE EXISTING
PARTITIONS!!

Do you want to proceed? (Y/N): y
OK; writing new GUID partition table (GPT) to /dev/sdb.
Warning: The kernel is still using the old partition table.
The new table will be used at the next reboot or after you
run partprobe(8) or kpartx(8)
The operation has completed successfully.
```

If the new partition table was created successfully, then the final output should look similar to the output above. Altogether, the total output of running `sudo gdisk [DRIVE NAME]` and going through the listed steps should resemble:

```
GPT fdisk (gdisk) version 1.0.8

Partition table scan:
  MBR: protective
  BSD: not present
  APM: not present
  GPT: present

Found valid GPT with protective MBR; using GPT.

Command (? for help): o
This option deletes all partitions and creates a new protective MBR.
Proceed? (Y/N): Y

Command (? for help): w

Final checks complete. About to write GPT data. THIS WILL OVERWRITE EXISTING
PARTITIONS!!

Do you want to proceed? (Y/N): y
OK; writing new GUID partition table (GPT) to /dev/sdb.
Warning: The kernel is still using the old partition table.
The new table will be used at the next reboot or after you
run partprobe(8) or kpartx(8)
The operation has completed successfully.
```

#### [3.3.2] Creating a New Partition

To begin creating a new partition on the drive, run the same command from the start of section \[3.3.1\]:

```
sudo gdisk [DRIVE_NAME]
```

Then, type "n" when prompted for a command and hit enter. This will start the partition creation process, and `gdisk` will begin prompting for information about the new partition, starting with the partition number:

```
GPT fdisk (gdisk) version 1.0.8

Partition table scan:
  MBR: protective
  BSD: not present
  APM: not present
  GPT: present

Found valid GPT with protective MBR; using GPT.

Command (? for help): n
Partition number (1-128, default 1):
```

For this guide, this is the first and only partition that will be created on the disk, so type "1", or leave the field blank to use the default value, and hit enter. `gdisk` will then prompt for the first sector of the partition:

```
Partition number (1-128, default 1): 1
First sector (34-3907029133, default = 2048) or {+-}size{KMGTP}:
```

The number given here determines which sector on the disk the partition starts at. It's fine to set this as the default value by leaving the field blank and hitting enter. The next prompt will be for the *last* sector of the partition:

```
First sector (34-3907029133, default = 2048) or {+-}size{KMGTP}: 
Last sector (2048-3907029133, default = 3907029133) or {+-}size{KMGTP}:
```

Again, just set this to the default by leaving the field blank and hitting enter. The final prompt will be for the filesystem type this partition will be used for:

```
Last sector (2048-3907029133, default = 3907029133) or {+-}size{KMGTP}: 
Current type is 8300 (Linux filesystem)
Hex code or GUID (L to show codes, Enter = 8300):
```

The number given here specifies what kind of filesystem will be used on this partition (Linux, Windows, etc). The given default value is "Linux filesystem". Because this guide covers formatting a drive as ext4, which *is* a Linux filesystem, the default can again just be accepted by typing nothing and hitting enter:

```
Hex code or GUID (L to show codes, Enter = 8300): 
Changed type of partition to 'Linux filesystem'

Command (? for help):
```

If this process was completed successfully, the output should resemble the output above. The last step is again to confirm and write the changes to disk by typing "w" and hitting enter, then "y" and enter:

```
Command (? for help): w

Final checks complete. About to write GPT data. THIS WILL OVERWRITE EXISTING
PARTITIONS!!

Do you want to proceed? (Y/N): y
OK; writing new GUID partition table (GPT) to /dev/sdb.
Warning: The kernel is still using the old partition table.
The new table will be used at the next reboot or after you
run partprobe(8) or kpartx(8)
The operation has completed successfully.
```

If the partition was created successfully, the final output should look similar to the output above.
Altogether, the total output of the partition creation process should resemble:

```
GPT fdisk (gdisk) version 1.0.8

Partition table scan:
  MBR: protective
  BSD: not present
  APM: not present
  GPT: present

Found valid GPT with protective MBR; using GPT.

Command (? for help): n
Partition number (1-128, default 1): 1
First sector (34-3907029133, default = 2048) or {+-}size{KMGTP}: 
Last sector (2048-3907029133, default = 3907029133) or {+-}size{KMGTP}: 
Current type is 8300 (Linux filesystem)
Hex code or GUID (L to show codes, Enter = 8300): 
Changed type of partition to 'Linux filesystem'

Command (? for help): w

Final checks complete. About to write GPT data. THIS WILL OVERWRITE EXISTING
PARTITIONS!!

Do you want to proceed? (Y/N): y
OK; writing new GUID partition table (GPT) to /dev/sdb.
Warning: The kernel is still using the old partition table.
The new table will be used at the next reboot or after you
run partprobe(8) or kpartx(8)
The operation has completed successfully.
```

### [3.4] Creating the ext4 Filesystem

After the drive has been partitioned as necessary, a new ext4 filesystem can be created. Keep in mind that **this process targets a partition on the drive**, not the entire drive itself, so using the name of the specific partition being targeted is required here. The `sudo fdisk -l` command can again be used to find this information.

#### [3.4.1] Identifying Target Partition

As stated above, run the following command:

```
sudo fdisk -l
```

The output lists all drives on the system, as well as their partitions:

```
Disk /dev/sda: 238.47 GiB, 256060514304 bytes, 500118192 sectors
Disk model: Micron 1100 SATA
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 4096 bytes
I/O size (minimum/optimal): 4096 bytes / 4096 bytes
Disklabel type: gpt
Disk identifier: 915369F3-449A-4004-9655-2D4942328076

Device       Start       End   Sectors  Size Type
/dev/sda1     2048   1050623   1048576  512M EFI System
/dev/sda2  1050624 500117503 499066880  238G Linux filesystem

Disk /dev/sdb: 7.28 TiB, 8001529315328 bytes, 15627986944 sectors
Disk model: Elements 25A3   
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 4096 bytes
I/O size (minimum/optimal): 4096 bytes / 4096 bytes
Disklabel type: gpt
Disk identifier: D4919D67-56C5-406A-82A6-0EDE9AA3EC8C

Device     Start         End     Sectors  Size Type
/dev/sdb1   2048 15627986910 15627984863  7.3T Linux filesystem
```

The target drive in this example, **/dev/sdb**, only has the one partition created in section \[]3.3.2\] on it, and it's been given the name **/dev/sdb1**. So, in this case, **/dev/sdb1** is the name of the  partition that should be targeted when creating the new filesystem.

#### [3.4.2] Formatting the Partition as ext4

To format a partition as ext4, the following command can be used:

```
sudo mkfs.ext4 -T largefile -m 1 [PARTITION_NAME]
```

There are a couple optional switches used here to configure the filesystem upon creation:

+ `-T largefile` sets the byte-per-inode ratio of the new filesystem. By default, the `mkfs.ext4` command sets a much lower ratio than the one specified by `largefile`, which is less optimal for storing larger files, or for drives with large storage capacities.
+ `-m 1` sets the percentage of filesystem space reserved for the super-user. By default, `mkfs.ext4` sets this to 5%, which is, again, not very optimal for large-capacity drives.

More detailed information about these switches, as well as `mkfs.ext4` and the ext4 filesystem in general, is available on the []Arch Linux Ext4 Wiki Page](https://wiki.archlinux.org/title/Ext4).
