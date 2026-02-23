## I. Overview
- There are several challenges when making efficient use of flash memory for mass storage:
	- The mismatch between the size of an erase block and a disk sector.
	- The limited number of erase cycles per erase block.
	- The need for bad block handling on NAND chips.
- These difficulties are resolved by a **Flash Translation Layer** (FTL), with the following features
	- **Sub allocation**: Filesystems work best with a small allocation unit, traditionally `512-byte` sector.
		- This is much smaller than the size of the flash erase block `>= 128 KiB`, so that the erase block have to be sub-divided into smaller units to avoid wasting large amounts of space.
	- **Garbage collection**: a consequence of sub-allocation is that an erase block will contain a mixture of good data and stale data after the filesystems has been in use for a while.
		- Since we can only free up the entire erase blocks, the only way to reclaim the free space is to coalesce the good data into one place and return the now empty erase block to the free list.
		- This feature will be implemented as a background thread.
	- **Wear leveling**: There is a limit on the number of erase cycles for each block.
		- To maximize the lifespan of the chip, it is important to move data around so that each block is erased roughly the same number of time.
	- **Bad block handling**: On NAND flash chips, we have to avoid using any block marked bad and also mark good blocks as bad if they cannot be erased anymore.
	- **Robustness**: embedded devices may be powered off or reset without any warning, so any filesystem should be able to cope without corruption, usually by incorporating a journal or log of transactions.
- There are several ways to deploy the flash translation layer
	- **In the filesystem**: as with [[JFFS2]], [[YAFFS2]], or [[UBIFS]]
		- The code is part of the [[Linux/Embedded/Kernel/Kernel|Kernel]] and so it is open-source.
	- **In the block device driver**: the [[UBI]] driver, on which [[UBIFS]] depends, implements some aspects of a flash translation layer.
	- **In the device controller**: as with managed flash devices.
		- The code is inside the disk controller, so that it may misses out on information that is held at the filesystem layer such as which sectors belong to files that have been deleted and so do not contain data anymore, without the **command that pass this information between the filesystem and the device**.
## II. Filesystem for NOR and NAND flash
- To use raw flash chips for mass storage, we have to use a filesystem that understands the peculiarities of the underlying technology.
### 1. JFFS2
#### a. Overview
- **Journaling Flash File System 2** ([[JFFS2]]) is a log-structured filesystems that uses [[MTD]] to access flash memory.
- In **log-structured filesystems**, changes are written sequentially as nodes to the flash memory
	- A node may contain changes to a directory, such as the names of files created and deleted, or it may contain changes to file data.
	- After a while, a node may be superseded by information contained in subsequent nodes and becomes and obsolete node.
- Erase block are categorized into 3 types
	- **Free**: contains node node at all.
	- **Clean**: contains only valid nodes.
	- **Dirty**: contain at least one obsolete node.
- At any one time, there is 1 block receiving updates which is called the **open block**.
	- If power is lost or the system is reset, the only data that can be lost is the last write to the open block.
	- Nodes are compressed as they are written, increasing the effective storage capacity of the flash chip, which is important if we are using the expensive NOR flash memory.
- When the number of free blocks falls below a threshold, a garbage collector [[Linux/Embedded/Kernel/Kernel|Kernel]] thread is started, which will scans for dirty blocks and copies the valid nodes into the open blocks, and then free up the dirty blocks.
	- At the same time, the garbage collector provides a crude form of wear leveling because it cycles valid data from one block to another.
	- The way the open block is chosen means that each block is erased roughly the same number of times so long as it contains data changes from time to time.
	- Sometimes, a clean block may be chosen for garbage collection to make sure that blocks containing static data that is seldom written are also wear leveled.
- [[JFFS2]] have a write through cache, meaning that writes are written to the flash memory synchronously, as if they have been mounted with a `-o sync` option,
	- While improving reliability, it does increase the time to write data.
	- There is a further problem with small writes that if the length of a write is compatible to the size of the node header (`40-byte`), the overhead becomes high
#### b. Summary nodes
- There is one overriding disadvantage to [[JFFS2]], since there is no on-chip index, the directory structure has to be deduced at mount-time by reading the log from start to finish.
	- At the end of the scan, we have a complete picture of the directory structure of the valid nodes, but the time taken  is proportional to the size of the partition
	- It is not uncommon to see mount time of the order of 1s/MB, leading to total mount time of tens of hundreds of seconds.
- To reduce the time to scan during mount, summary nodes became an option in [[Linux]] 2.6.15
	- The summary node is written at the end of the open erase block just before it is closed.
	- The summary node contains all the information needed for the munt-time scan, thereby reducing the amount of data to process during the scan, so that the **mount time can be reduced by a factor of 2 to 5**, at the expense of an overhead is about 5% of the storage space.
	- They are enabled with the [[Linux/Embedded/Kernel/Kernel|Kernel]] configuration `CONFIG_JFFF2_SUMMARY`.
#### c. Clean marker
- An erase block with all bits set to 1 is indistinguishable from a block that has been written with 1's, but the latter has not had it memory cells refreshed and cannot be programmed again until it is erased.
- [[JFFS2]] uses a mechanism called **clean marker** to distinguish between 2 situations.
	- After a successful block erase, a clean marker is written, either to the beginning of the block, or to the OOB area of the first page of the block.
	- If the clean marker exists, then it must be a clean block.
#### d. Creating a JFFS2 filesystem
- Creating an empty [[JFFS2]] filesystem at runtime is as simple as erasing an [[MTD]] partition with clean markers and then mounting it.
	- There is no formatting step because a blank [[JFFS2]] filesystem consists entirely of free blocks
	- For example, to format MTD partition 6 we use the following commands
	```sh
	$ flash_erase -j /dev/mtd6 0 0
	$ mount -t jffs2 mtd6 /mnt
	```
	- Once mounted, we can treat it like any filesystem and, when the next boot and mount it, all the files will still be there.
- We also can create a filesystem image directly from the staging area of our development system using the `mkfs.jffs2` to write out the files in [[JFFS2]] format and `sumtool` to add the summary nodes
	- For example, to create an image of the files in `rootfs` for a NAND flash device with an erase block size of `128 KB` and with summary nodes
	```sh
	$ mkfs.jffs2 -n -e 0x20000 -p -d ~/rootfs -o ~/rootfs.jffs2
	$ sumtool -n -e 0x2000 -p -i ~/rootfs.jffs2 -o ~/rootfs-sum.jffs2
	```
	- Here, 
		- `-p` option adds padding at the end of the image file to make it a whole number of erase blocks
		- `-n` option suppresses the creation of the clean marker in the image, which is normal for NAND devices as the clean marker is in the OOB area, but for NOR flash chip, we should leave out the `-n` option.
- We can program the image into flash memory form our [[Bootloader]], for example, if we have loaded a filesystem image into RAM at address `0x82000000` and we want to load it into a flash partition begins at `0x16000` bytes from the start of the flash chip and is `0x7a9d000` bytes long
```sh
$ nand erase clean 16300 7a9d00
$ nand write 82000000 16300 7a9d00
```
- We can do the same thing from [[Linux]] using the [[MTD]] driver
```sh
$ flash_erase -j /dev/mtd6 0 0
$ nandwrite /dev/mtd6 rootfs-sum.jffs2
```
- To boot with a [[JFFS2]] [[Root Filesystem]], we need to pass the `mtdblock` device on the [[Linux/Embedded/Kernel/Kernel|Kernel]] command line for the partition and a root`fstype` because the [[JFFS2]] cannot be auto-detected
```sh
root=/dev/mtdblock6 rootfstype=jffs2
```
### 2. YAFFS2
- **Yet Another Flash Filesystem 2** ([[YAFFS2]]) is also a log-structured filesystem following the same design principles as [[JFFS2]], but different from [[JFFS2]] at
	- Faster mount-time scan
	- Simpler and faster garbage collection
	- No compression, which speeds up reads and writes at the expense of less efficient use of storage.
- [[YAFFS2]] is not limited at [[Linux]], but have been ported to a wide range of OS, but it has never been merged into mainline [[Linux]], so we will have to patch our [[Linux/Embedded/Kernel/Kernel|Kernel]] using the configuration `CONFIG_YAFFS_YAFFS2`
```sh
$ git clone git://www.aleph1.co.uk/yaffs2
$ cd yaffs2
$ .pathch-ker.sh c m  <path our link source>
```
- As with [[JFFS2]], to create a [[YAFFS2]] filesystem at runtime, we only need to erase the partition and mount it but not that, in this case, we do not enable the clean markers
```sh
$ flash_erase /dev/mtd/mtd6 0 0
$ mount -t yaffs2 /dev/mtfblock6 /mnt 
```
- To create a filesystem image, the simplest thing to do us use the `mkyaffs2` tool using the command, in which
	- `-c`: the page size
	- `-s`: the OOB size
```sh
$ mkyaffs2 -c 2048 -s 64 rootfs rootfs.yaffs2
```
- To copy the image to the MTD partition from a [[Linux]] [[Shell]] prompt
```sh
$ flash_erase /dev/mtd6 0 0
$ nandwrite -a /dev/,td6 rootfs.yaffs2
```
- To boot with a [[YAFFS2]] filesystem
```sh
root=/dev/mtdblock6 rootfstype=yaffs2
```
### 3. UBIFS
#### a. UBI
- The **Unsorted Block Image** (UBI) driver, is a volume manager for flash memory which takes care of bad block handling and ear leveling.
- In parallel with that, engineer in Nokia were working on a filesystem that would take advantage of the features of UBI, which they called [[UBIFS]]
	- Splitting the code in this way makes the code more modular and also allows other filesystems to take advantage of the UBI driver
- UBI provides an idealized, reliable view of a flash chip by mapping **physical erase block** (PEB) to **logical erase block** (LEB), similar to the concept of virtual memory of OS.
	- Bad blocks are not gonna be mapped to LEBs and so are never used.
	- If a block cannot be erased, it is marked as bad and dropped from the mapping.
- UBI keeps a count of the number of times each PEB has been erased in the header of the LEB and changes the mapping to ensure that each PEB is erased the same number of times.
- UBI accesses the flash memory through the MTD layer, as it can divide an MTD partition into a number of UBI volumes, which improves wear leveling in the following way.
	- For example, if we have 2 filesystems, one is the [[Root Filesystem]], and the other containing data that is constantly changing. If we stored them in separate MTD partitions, the wear leveling only has an effect on the latter, whereas, if we choose to store both of them in 2 UBI volume of them same MTD partition, the wear leveling takes place over both areas of the storage and the lifetime of the flash memory is increased.
![[Pasted image 20260215143931.png]]
- To prepare the MTD partition for UBI, we need to know the minimum unit of IO, which is the page size, but ==some chips allow reading and writing in sub pages that are a half or a quarter of the page size==.
```sh
$ ubiformat /dev/mtd6 -s 2048
# Load the UBI driver on an MTD partition
$ ubiattach -p /dev/mtd6 -O 2048
```
- This will create the device node `/dev/ubi0`, through which we can access the UBI volumes, and we can use the `ubiattach` multiple times for other MTD partitions, in which case they can be accessed via `/dev/ubi1, /dev/ubi2`
- The LEB to PEB mapping is loaded into memory during the attach phase, a process that takes time proportional to the number of PEBs, typically a few seconds
	- A new feature called the UBI `fastmap` which checkpoints the mapping to flash from time to time and so reduces the attach time, whose kernel configuration option is `CONFIG_MTD_UBI_FASTMAP`
- The first time we attach to an MTD partition after the `ubiformat`, there will be no volumes, and we can create volume using `ubimkvol`
	- Suppose we have the `128 MB` MTD partition and we want to split it into 2 volumes of `32 MB` and `96 MB` using a chip with `128 KB` erase block and `2 KB` pages
	```sh
	$ ubimkvol /dev/ubi0 -N vol_1 -s 32MiB
	$ ubimkvol /dev/ubi0 -N vol_2 -s 96MiB
	```
- Not that each LEB has a header to contain the meta information used by UBI, the LEB is smaller than the PEB by 1 page.
#### b. UBIFS
- The [[UBIFS]] uses the UBI volume to create a robust filesystem, which adds sub-allocation and garbage collection to create a complete flash translation layer.
- Unlike [[JFFS2]] and [[YAFFS2]], it stores index information on-chip and so mounting is fast, although don't forget that attaching the UBI volume beforehand may take a significant amount of time.
- It also allows for write-back caching like a normal disk filesystems, which means that writes are much faster, but with the usual problem by making careful use of the `fsync(2)` and `fdatasync(2)` functions to force a flush of file data at crucial points.
- [[UBIFS]] has a journal for fast recovery in the event of power down, which takes up some space, typically `4 MiB` or more, so [[UBIFS]] is not suitable for very small flash devices.
- Once we have created the UBI volumes, we can mount them using the device node for the volume
```sh
$ mount -t ubifs ubi0:vol_1 /mnt
```
- Creating the filesystem for [[UBIFS]] is a 2 stages process
	- Create the [[UBIFS]] image using `mkfs.ubifs`
		- `-m`: page size of UBI LEB
		- `-e`: size of UBI LEB
		- `-c`: the maximum number of erase blocks
	```sh
	$ mkfs.ubifs -r rootfs -m 2048 -e 126KiB -c 256 -o rootfs.ubi
	```
	- Embed the [[UBIFS]] file image into a UBI volume using `ubinize`
		- First, we must create a configuration file `ubinize.cfg` which describes the characteristics for each volume in the image
		```sh
		[ubifsi_vol_1]
		mode=ubi
		image=rootfs.ubi
		vol_id=0
		vol_name=vol_1
		vol_size=32MiB
		vol_type=dynamic
		
		[ubifsi_vol_2]
		mode=ubi
		image=data.ubi
		vol_id=1
		vol_name=vol_2
		vol_type=dynamic
		vol_flags=autoresize
		```
		- Then, we use `ubinize` to create an image file
		```sh
		$ ubinize -o ~/ubi.img -p 128KiB -m 2048 -s 512 ubinize.cfg
		```
- To install this image on the target, we would enter these commands
```sh
$ ubinformat /dev/mtd6 -s 2048
$ nandwrite /dev/mtd6 /ubi.img
$ ubiattach -p /dev/mtd6 -O 2048
```
- If we want to boot with a [[UBIFS]] [[Root Filesystem]], we would supply these [[Linux/Embedded/Kernel/Kernel|Kernel]] command line
```sh
ubi.mtd=6 root=ubi0:vol_1 rootfstype=ubifs
```
## III. Filesystem for managed flash
### 1, Discard and TRIM
- Usually, when you delete a file, only the modified directory node is written to storage while the actual sectors that containing the file's contents remain unchanged.
	- Thus, when the flash translation layer is in the disk controller, as with managed flash, it does not know that this group of disk sectors no longer contains useful data and so it ends up copying stale data.
- The addition of transactions that pass information about deleted sectors down to the disk controller has improved the situation.
	-  The `SCSI` and `SATA` specifications have a `TRIM` command and the MMC has a similar command named `ERASE`, and in [[Linux]] this feature is known as `discard`.
	- To make use of `discard`, we need a storage device that supports it - most current [[eMMC]] chips do - and a [[Linux]] [[Device Driver]] to match, by looking for parameters in `/sys/block/<block device>/queue/`
	```sh
	$ grep -s "" /sys/block/mmcblk0/queue/discard_* 
	/sys/block/mmcblk0/queue/discard_granularity:2097152 
	/sys/block/mmcblk0/queue/discard_max_bytes:2199023255040 
	/sys/block/mmcblk0/queue/discard_zeroes_data:1
	```
	- To enable `discard` when mounting a filesystem by adding the option `-o discard` to the `mount` command, which is supported by [[ext4]] and [[F2FS]].
	- It is also possible to force `discard` from the command prompt independently of how the partition is mounted, using `fstrim` command periodically, once a week perhaps, to free up unused space.
### 2. ext4
- The **extended** filesystem `ext`, has been the main filesystem for [[Linux]] desktops since 1992, and the current version [[ext4]], is very stable, well tested and has a journal that makes recovery form an unscheduled shutdown fast and mostly painless.
	- Thus, it is a good choice for managed flash devices and we may find that it is the preferred filesystem for [[Android]] devices that have [[eMMC]] storage.
- To format and create and [[ext4]] filesystem at runtime
```sh
$ mkfs.ext4 /dev/mmcblk0p2
$ mount -t ext4 -o discard /dev/mmcblk0p1 /mnt
```
- To create a filesystem image, we can use the `genext2fs` utility, to generate an image in `.ext2` format
	- `-B`: block size
	- `-b`: number of blocks
```sh
$ genext2fs -B 1024 -b 10000 -d rootfs rootfs.ext4

# Update to ext4
$ tune2fs -j -J size=1 filetype,extents,uninit_bg,dir_index rootfs.ext4
$ e2fsck -pDF rootfs.ext4
```
- The `genext2fs` can make use of a device table to set the file permission and ownership.
- While a journal is an asset of devices that may power down without warning, it does add extra write cycles to each write transaction, wearing out of the flash memory.
	- If the device is battery-powered , especially if the battery is not removable, the chances of an unscheduled power down are small and so we may want to leave the journal out.
### 3. F2FS
- The **Flash-Friendly Filesystem** ([[F2FS]]), is a log-structured filesystem designed for managed flash devices, especially [[eMMC]] and [[SD Card]], which was written by Samsung and was merged into mainline [[Linux]] in 3.8.
- [[F2FS]] takes into account the page and erase block sizes and tries to align data on these boundaries
	- The log format fives resilience in the face of power down and also gives food write performance, about 2-fold improvement over [[ext4]].
- We can crate an empty [[F2FS]] filesystem at runtime
```sh
$ mkfs.f2fs -l rootfs /dev/mmcblock0p1
$ mount -t f2fs /dev/mmcblock0p1 /mnt
```
### 4. FAT16/32
- The old Microsoft filesystem, [[FAT16]] and [[FAT32]], continue to be important as a common format that is understood by most OS.
	- When we buy an [[SD Card]] or [[USB]] flash drive, it is almost certain to be formatted as [[FAT32]] and in some cases, the on-card [[MCU]] is optimized for [[FAT32]] access patterns.
	- Some boot ROMs require a [[FAT]] partition for the [[SPL]], the `TI OMAP`-based chips for example.
- [[FAT]] formats are definitely not suitable for storing critical files because they are prone to corruption and make poor use of the storage space.
- [[Linux]] supports the [[FAT16]] via the `msdoc` filesystem and both [[FAT16]] and [[FAT32]] through the `vfat` filesystem
	- In most cases, we need to include the `vfat` driver
- If we want to mount a device, say an [[SD Card]] on the second `mmc` hardware adapter
```sh
$ mount -t vfat /dev/mmcblock1p1 /mnt
```
- [[FAT32]] has a limitation on the device size of `32 GiB`, so that devices with larger capacity may be formatted using the Microsoft `exFAT` format and it is a requirement for `SDXC` cards.
	- There is no [[Device Driver]] for [[exFAT]] format, but it is supported by means of a user-space `FUSE` driver.
## IV. Read-only compressed filesystem
- Compressing data is useful if we don't have enough storage to fit everything in, and both the [[JFFS2]] and [[UBIFS]] do the on-fly data compression by default.
	- However, if the files are never going to be written, as is usually the case with the [[Root Filesystem]], we can achieve better compression ratio by using a read-only compressed filesystem like [[Squashfs]].
- [[Squashfs]] is very easy to use, and we can create a filesystem image using `mksquashfs` and install it into the flash memory.
```sh
$ mksquashfs rootfs rootfs.quashfs
```
- The resulting filesystem is read-only so there is no mechanism to modify any of the files at runtime, and the only way to update a `squashfs` filesystem is to erase the whole partition and program in a new image.
- `squashfs` is not bad-block aware and so must be used with reliable flash memory such as NOR flash.
	- It can be used on NAND flash as long as we use [[UBI]] to create an emulated, reliable, [[MTD]] volume on top of [[UBI]].
	- We have to enable [[Linux/Embedded/Kernel/Kernel|Kernel]] configuration `CONFIG_MTD_UBI_BLOCK`, which will create a read-only MTD block device for each UBI volume.
- The below diagrams shows 2 MTD partitions, each with accompanying `mtdblock` devices, in which the second partition is also used to create a [[UBI]] volume which is exposed as a third, reliable `mtdblock` device, which we can use for any read-only filesystem that is not bad-block aware
![[Pasted image 20260220102446.png]]
## V. Temporary filesystems
- There are always some files that have a short lifetime or which have no significance after reboot.
	- Many of such files are put into `/tmp`, and so it makes sense to keep these files from reaching permanent storage.
- The temporary filesystem `tmpfs` is ideal for this purpose, and we can create a temporary RAM-based filesystem by simply mounting `tmpfs`
```sh
$ mount -t tmpfs <tmp_files> /tmp
```
- As we [[proc and sysfs]], there is not [[Device Node]] associated with `tmpfs` so we have to supply a place-keeper string such as the `tmp_files` in the above example.
- The amount of memory used will grow and shrinks as files are created and deleted
	- The default maximum size is half the physical RAM, and it would be a disaster if `tmpfs` grew that large, so it is a good idea to cap it with a `-o size` parameter
	```sh
	$ mount -t tmpfs -o size=1m tmp_files /tmp
	```
- In addition to `/tmp`, some subdirectories of `/var` contain volatile data and it is good practice to use `tmpfs` for them as well, either by creating a separate filesystems for each or, more economically, by using [[Symbolic Link]], which is done by [[Buildroot]] as follow
![[Pasted image 20260220111852.png]]
- In [[Yocto]], `/run` and `/var/volatile` are `tmpfs` mounts with [[Symbolic Link]] pointing to them as shown here
![[Pasted image 20260220111947.png]]
## VI. Making the root filesystem read-only
- We need to make our target device able to survive unexpected events including file corruption and still be able to boot and achieve at least a minimum level of function.
	- Making the [[Root Filesystem]] read-only is a key part of achieving this because it eliminates accidental over-writes.
	- Making it read-only is easy, replace `rw` with `ro` on the [[Linux/Embedded/Kernel/Kernel|Kernel]] command line or use an inherently read-only filesystems such as `squashfs`.
	- However, we may find that there are a few files and directories that are traditionally writeable
		- `/etc/resolv.conf`: written by network configuration scripts to record the addresses of [[DNS]] servers, the information is volatile, so we would simply have to make it a `symlink` to a temporary directory, for example `/ect/resolv.conf -> /var/run/resolv.conf`.
		- `/ect/passwd`: This file, along with `/etc/group, /etc/shadow, /etc/gshadow`, stores user and group names and passwords, the need to be symbolically linked to an area of persistent storage in the same way as `resolv.conf`.
		- `/var/lib`: many applications expect to be able to write to this directory and to keep permanent data here as well
			- One solution is to copy the base set of files to a `tmpfs` filesystem at boot time and then bind mount `/var/lib` to the new location by putting a sequence of commands such as these into one of the boot scripts
			```sh
			mkdir -p /var/volatile/lib
			cp -a /var/lib/* /var/volatile/lib/
			mount --bind /var/volatile/lib /var/lib
			```
		- `/var/log`: this is the place where `syslog` and other daemons keeps their logs. Generally, logging to flash memory is not desirable since many small write cycles it generates, so that a simple solution is to mount `/var/log` using `tmpfs`, making all log message volatile. In this case of `syslogd`, [[BusyBox]] has a version that can log to a circular ring buffer.
- If we are using the [[Yocto]] project, we can create a read-only [[Root Filesystem]] by adding `IMAGE_FEATURE = "read-only-rootfs"` to `conf/local.conf` or to our image recipe.
## VII. Filesystem choices
- In most cases, we will be able to divide our storage requirements into 3 categories
	- **Permanent, readable, and writeable data**: Runtime configuration, network parameters, passwords, data logs and user data.
		- NOR: [[UBIFS]] or [[JFFS2]]
		- NAND: [[UBIFS]], [[JFFS2]] or [[YAFFS2]]
		- [[eMMC]]: [[ext4]] or [[F2FS]].
	- **Permanent, read-only data**: Programs, libraries, and configuration files that are constant, for example, the [[Root Filesystem]].
		- We can use the same above types of filesystem with `ro` attribute
		- Or if we want to save space, we could use the [[Squashfs]], in the case of NAND flash using [[UBI]] `mtdblock` device emulation to handle the bad blocks for us.
	- **Volatile data**: temporary storage for  example `/tmp`.
		- There is only 1 choice `tmpfs`.