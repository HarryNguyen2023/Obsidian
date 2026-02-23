## I. Overview
![[Pasted image 20260213154028.png]]
- The mass storage options for embedded devices have a great impact on the rest of the system in terms of robustness, speed and methods of in-field updates.
- **Most devices employ flash memory, a special storage that does not lose data when power in removed, in some form or other**, and they has become mush less expensive over the past few years as storage capacities have increased from tens of MB to tens of GB.
- Embedded devices need storage that takes little power, is physically compact, robust and reliable over a lifetime or perhaps tens of years, which may be
	- Solid state storage, like ROM.
	- Flash memory.
## II. Storage options
- There are 2 main types of flash storage **NOR** and **NAND**, each of which has different pros and cons.
- But in all cases, robustness is of prime importance, since we want the device to boot and reach a functional state despite power failure and unexpected resets.
### 1. NOR flash
- NOR connections cells in parallel, like branches in a tree
	- Each cell has a direct connection to the bit line
	- CPU can read any address instantly.
- NOR flash is expensive, but reliable and can be mapped directly into the CPU address space, which allows us to execute code directly from flash.
- However, NOR flash chips are low-capacity, ranging from a few MB to a GB or so.
	- The memory cells in NOR flash chips are arranged into erase blocks, for example `128 KiB`, and erasing a block would set all bit to 1.
	- It can be programmed 1 word (8, 16 or 32 bits, depend on the data bus) at a time.
	- **Each erase cycle would damage the cells slightly and after a number of cycle (`100k - 1M`), the erase blocks becomes unreliable and cannot be used anymore**.
	- The data can be read word by word, so that the code can be executed directly on the chip, so that it is common to put the [[Bootloader]] code into the NOR flash, since it needs no initialization beyond hardwiring the address mapping.
		- [[SoC]] that support NOR flash in this way would have configurations that give a default memory mapping such that it encompasses the reset vector of the CPU.
		- The [[Linux/Embedded/Kernel/Kernel|Kernel]] and even the [[Root Filesystem]], can also be located in flash memory, avoiding the need for copying them into RAM and thus creating devices with small memory footprint.
- There is a standard register-level interface for NOR flash chip called the **Common flash interface** or `CFI`, which all modern chips would support.
- **Thus, it should be used when fast access (reading and accessing of individual instruction/data), or direct execution of code is required**.
### 2. NAND flash
- NAND has cells connected one after another, like a chain.
	- It uses very few wires and saves space.
	- Can store huge amount of data.
- NAND flash memory is much cheaper than NOR and is available in higher capacities, in the range of tens of MB to tens of GB. However, it needs a lot of hardware and software support to turn it into a useful storage medium.
- The first generation NAND chips stored one bit per memory cell, in which is called **Single Memory Cell** (SLC)
	- Later generations moved on to 2 bits per cell in **Multi-level Cell** (MLC) and now **Tri-level Cell** (TLC) chips.
	- As the number of its per cell has increased, the reliability of the storage has decreased, requiring more complex controller hardware and software to compensate.
- NAND flash is also organized into erase block  ranging in size from `16-512 KiB`, and erasing a block would set all bit to 1.
	- However, the number of erase cycles before the block becomes unreliable is lower than that of NOR flash, typically a few as `1K (TLC), ~100K(SLC)`.
	- NAND flash can only be read and written in pages, usually `2-4 KiB`, which makes them can not be mapped directly to the CPU address space.
- **Data transfer to and from the chip are prone to bit flips, which can be detected and corrected using Error Correction Code (ECC)**.
	- SLC chips generally use a simple hamming code, which can be implemented efficiently in software and can correct a single bit error in a page read.
	- MLC and TLC chips need more complicated codes such as **Bose-Chudhuri-Hocquenhem**, which can correct up to 8-bit errors per page.
	- The ECC have to be stored somewhere and so there is an extra area of memory per page known as **out of band** (OOB) area, or also the spare area.
		![[Pasted image 20260213164033.png]]
		- MLC design usually have 1 byte of OOB per 32 bytes if main storage, so for 2 KiB page device, the OOB is 64 bytes per page and for a 4 KiB page, 128 bytes.
		- MLC and TLC chips have proportionally larger OOB area to accommodate more complex ECC.
	- During the production, the manufacturer tests all the blocks and marks any that fail by setting a flag in the OOB area of each page in the block.
		- It is not uncommon to find that brand new chips have up to 2% of their block marked bad in this way.
		- It is within the specification for a similar proportion of blocks to give errors on erase before the erase cycle limit is actually reached, so that the NAND flash driver should detect this and mark it as bad.
	- After the space has been taken in the OOB area for a bad block flag and ECC bytes, there are still some bytes left.
		- Some [[Flash Filesystem]] make use of these free bytes to store filesystem metadata.
- Access to NAND flash chip requires a NAND flash controller, which is usually part of the [[SoC]], but we will need the corresponding driver in the [[Bootloader]] and the [[Linux/Embedded/Kernel/Kernel|Kernel]] to interface with the NAND flash chips.
	- The standard register-level interface for NAND flash chips known as the **open NAND flash interface** or `ONFi`.
### 3. Managed flash
![[Pasted image 20260213181409.png]]
- The burden of supporting [[Flash Storage]] in the OS, NAND in particular, become less if there is a well-defined hardware interface and a standard flash controller that hides the complexities of the memory., which is called **Managed Flash Memory**, and it is becoming more and more common.
- In essence, it means combining 1 or more flash chips with a [[MCU]] that offers an ideal storage device with a small sector size that is compatible with conventional filesystem.
- The most important types of managed flash for embedded systems are **Secure Digital** (SD) cards and its embedded variant known as [[eMMC]].
#### a. MultiMediaCard and SD cards
- The **MultiMediaCard** (MMC) was introduced in 1997 by SanDisk and Siemens as a form of packaged storage using flash memory and shortly after, in 1999, SanDisk, Matsushita and Toshiba created the [[SD Card]], which is based on the MMC, but adds encryption and DRM (secure part).
- Both of them were intended for consumer electronics such as digital cameras, music players, and similar devices. Currently, [[SD Card]] are the dominant form of managed flash for consumer and embedded electronics, even though the encryption features are seldom used.
- Newer version of the [[SD Card]] allow for smaller packaging (mini SD and micro SD, which is often written as `uSD`) and larger capacities: high capacity, `SDHC`, up to 32GB and extended capacity, `SDXC`, up to 2 TB.
- The hardware interface for MMC and [[SD Card]] is very similar, and it is possible to use fully-size MMC in full-sized [[SD Card]] slots, but not vice versa.
	- Early incarnations used a 1-bit [[SPI]], but more recent cards use a 4-bit interface.
	- There is a command set for reading and writing memory in sectors of 512-byte.
- The [[MCU]] in the card implements the command set and manages the flash memory, performing the function of a flash translation layer
- These [[Flash Storage]] are pre-formatted with a [[FAT]] filesystem: [[FAT16]] on `SDSC` cards, [[FAT32]] on `SDHC`, and [[exFAT]] on `SDXC`.
	- The quality of the NAND flash chips and the software on the [[MCU]] varies between cards.
	- It is questionable whether any of them are sufficiently reliable for deep embedded use, and certainly not with a [[FAT]] filesystem, which is prone to file corruption, given that the prime use case for MMC and [[SD Card]] is for removable storage on cameras, tablets and phones.
####  b. eMMC
- [[eMMC]] or **Embedded MCC** is simply MMC memory packaged so that it can be soldered onto the motherboard, using a 4- or 8-bit interface for data transfer.
- They are intended to be used as storage for an OS so the components are capable of performing that task.
- The [[eMMC]] chips are usually not pre-formatted with any type of filesystem.
#### c. Other types
- One of the first managed flash technologies was **CompactFlash** (CF), using a subset of the `PCMCIA` (**Personal Computer Memory Card International Association**) interface, which exposes the memory through a parallel `ATA` interface and appears to the OS as a standard hard disk.
- One other format which we use everyday is the **USB flash drive**, in which the memory is accessed through a USB interface and the controller implements the **USB mass storage** specifications as well as the flash translation layer and interface to the flash chip or chips.
	- The **USB mass storage** protocol, in turn, is based on the `SCSI` disk command set.
	- They are usually pre-formatted with a [[FAT]] filesystem.
	- Their main use case in embedded system is exchanging data with PCs.
- A rising star in the family of managed [[Flash Storage]] is **Universal Flash Storage** ([[UFS]]), which is packaged in a chip that is mounted on the motherboard.
	- It has high-speed serial interface ad can achieve data rates greater than [[eMMC]].
	- It also supports the `SCSI` disk command set.
## III. Accessing flash memory from bootloader
- The [[Bootloader]] need to load [[Linux/Embedded/Kernel/Kernel|Kernel]] binaries and other images from various flash devices and to be able to perform system maintenance tasks such as erasing and reprogramming flash memory.
- It follows that the [[Bootloader]] must have the drivers and infrastructure to support read, erase and write operations on the type of memory that we have just mentioned above, whether it is NOR, NAND or managed flash.
### 1. U-boot and NOR flash
- [[U-Boot]] has drivers for NOR `CFI` chips in `drivers/mtd` and has the commands `erase` to erase memory and `cb.b` to copy data byte by byte, programming the flash.
- Suppose that we have NOR flash memory mapped from `0x40000000` to `0x48000000`, of which `4 MiB` starting at `0x40040000` is the [[Linux/Embedded/Kernel/Kernel|Kernel]] image, then we should load a new [[Linux/Embedded/Kernel/Kernel|Kernel]] image into flash using the following [[U-Boot]] command
```sh
U-Boot# tftpboot 100000 uImage
U-Boot# erase 40040000 403fffff
U-Boot# cp.b 100000 40040000 $(filesize)   # filesize is set by the tftpboot cmd
```
### 2. U-boot and NAND flash
- For NAND flash, we need a driver for the NAND flash controller on our [[SoC]], which we can find in `drivers/mtd/nand`.
	- We use the `nand` command to manage the memory using the sub-command `erase, write, read`.
	- Below is the example to load the [[Linux/Embedded/Kernel/Kernel|Kernel]] image into RAM at `0x82000000` and then placed into flash starting at offset `0x280000`
```sh
U-Boot# tftpboot 82000000 uImage
U-Boot# nand erase 280000 400000
U-Boot# nand write 82000000 280000 $(filesize)
```
### 3. U-boot and managed flash
- [[U-Boot]] has drivers for several MMC controllers in `drivers/mmc`, which we can access the raw data using `mmc read/write` at the user level interface, so that we can handle raw [[Linux/Embedded/Kernel/Kernel|Kernel]] and filesystem images.
- [[U-Boot]] can also read files from the [[FAT]] and [[ext4]] filesystems on MMC storage.
## IV. Accessing flash memory from Linux
- Raw NOR and NAND flash memory is handled by the memory technology device sub-system, or [[MTD]], which provides basic interfaces to `read, erase, write` blocks of flash memory.
	- In the case of NAND, there are functions to handle the OOB area and to identify bad blocks.
- For managed flash, we need drivers to handle the particular hardware interface
	- MMC/[[SD Card]] and [[eMMC]] use the `mmcblk` driver
	- `CompactFlash` and hard drives use `SCSI` Disk driver (`sd` driver)
	- [[USB]] flash drives uses the `usb_storage` driver to together with the `sd` driver.
### 1. MTD
- [[MTD]] consists of 3 layers
	- A core set of function
	- A set of drivers for various type of chips.
	- User-level interface that present the flash memory as a [[Character Device]] or a [[Block Device]].
![[Pasted image 20260214091810.png]]
- The chips drives are at the lowest level and interface with flash chips, and only a small number of drivers are needed for NOR flash chips, enough to cover the `CFI` standard and variations plus a few non-compliant chips which are now mostly obsolete.
- For NAND flash, we need a driver for the NAND flash controller we are using, and it is usually supplied as a part of the [[BSP]]
	- There are drivers for about 40 of them in the current mainline [[Linux]] in the directory `drivers/mtd/nand`
#### a. MTD partition
- In most of the cases, we will want to partition the flash memory into a number of areas, for example. to provide space for a [[Bootloader]], a [[Linux/Embedded/Kernel/Kernel|Kernel]] image, or a [[Root Filesystem]].
- In [[MTD]], there are several ways to specify the size and location of the partitions
	- Through the [[Linux/Embedded/Kernel/Kernel|Kernel]] command line using `CONFIG_MTD_CMDLINE_PARTS`
		- In the case of the first option, the [[Linux/Embedded/Kernel/Kernel|Kernel]] command line option to use is `mtdparts`, which is defined as follows in the [[Linux]] source code in `drivers/mtd/cmdlinepart.c`
		![[Pasted image 20260214134824.png]]
		- For example, if we have one flash chip of `128 MB` that is to be divided into 5 partitions
		```sh
		mtdparts=:512k(SPL)ro,780k(U-Boot)ro,128k(U-BootEnv), 4m(Kernel),-(Filesystem)
		
		# The summary of the configuration can be viewed at the runtime
		# cat /proc/mtd
		dev: size erasesize name
		mtd0: 00080000 00020000 "SPL"
		mtd1: 000C3000 00020000 "U-Boot"
		mtd2: 00020000 00020000 "U-BootEnv"
		mtd3: 00400000 00020000 "Kernel"
		mtd4: 07A9D000 00020000 "Filesystem"
		```
	- Via a [[Device Tree]] using `CONFIG_MTD_OF_PARTS`
	```json
	nand@0,0 {
		#address-cells = <1>;
		#size-cells = <1>;
		partition@0 {
			label = "SPL";
			reg = <0 0x80000>;
		};
		partition@80000 {
			label = "U-Boot";
			reg = <0x80000 0xc3000>;
		};
		partition@143000 {
			label = "U-BootEnv";
			reg = <0x143000 0x20000>;
		};
		partition@163000 {
			label = "Kernel";
			reg = <0x163000 0x400000>;
		};
		partition@563000 {
			label = "Filesystem";
			reg = <0x563000 0x7a9d000>;
		};
	}
	```
	- With a platform mapping driver, by coding the partition information as platform data in an `mtd_partition` structure, for example
	```c
	static struct mtd_partition omap3beagle_nand_partitions[] = {
		{
			.name = "X-Loader",
			.offset = 0,
			.size = 4 * NAND_BLOCK_SIZE,
			.mask_flags = MTD_WRITEABLE, /* force read-only */
		},
		{
			.name = "U-Boot",
			.offset = 0x80000;
			.size = 15 * NAND_BLOCK_SIZE,
			.mask_flags = MTD_WRITEABLE, /* force read-only */
		},
		{
			.name = "U-Boot Env",
			.offset = 0x260000;
			.size = 1 * NAND_BLOCK_SIZE,
		},
		{
			.name = "Kernel",
			.offset = 0x280000;
			.size = 32 * NAND_BLOCK_SIZE,
		},
		{
			.name = "File System",
			.offset = 0x680000;
			.size = MTDPART_SIZ_FULL,
		},
	};
	```
#### b. MTD device driver
- The upper layer of the [[MTD]] sub-system is a pair of device driver
	- [[Character Device]]: with a major number of 90.
		- There are 2 device nodes per MTD partition number `N`
			- `/dev/mtdN`: (minor number = `2 * N`)
			- `/dev/mtdNro`: (minor number = `2* N + 1`)
	- [[Block Device]]: with a major number of 31 and a minor number of `N`, in which the device node are in the form of `/dev/mtdblockN`
#### c. MTD character device
- The character devices are the most important, that allow us to access the underlying flash memory as an array of bytes so that we can read and write the flash.
- It also implements a number of `ioctl` functions that allow us to erase blocks and manage the OOB areas on NAND chips.
![[Pasted image 20260214140234.png]]
- There is a set of utility programs known as `mtd-utils` for manipulating flash memory that makes use of these `ioctl` functions
	- For each of these tools, the MTD [[Character Device]] is one of the parameters
		- `flash_erase`: erase a range of blocks
		- `flash_lock`: lock a range of blocks
		- `flash_unlock`: unlock a range of blocks
		- `nanddump`: dumps memory from NAND flash, optionally including the OOB area, skips bad blocks.
		- `nandtest`: test and diagnostic for NAND flash.
		- `nandwrite`: write from a data file to the NAND flash, skipping bad blocks
#### d. MTD block device
- The `mtdblock` driver is little used, whose purposes is to present flash memory as a block device which we can use to format and mount as filesystem.
- However, it has severe limitations because it does not handle bad blocks in NAND flash, does not do wear leveling, and does not handle the mismatch in size between filesystem blocks and flash erase blocks.
- The only case where the `mtdblock` becomes useful is to mount read-only filesystems such as [[Squashfs]] on top of reliable flash memory such as NOR.
#### e. Logging kernel oops to MTD
- [[Linux/Embedded/Kernel/Kernel|Kernel]] errors, or `oopsies` are normally logged via the `klogd` and `syslogd` daemons to a circular buffer or a file.
- Following a reboot, the log will be lost in the case of a ring buffer, and m even in the case of the file, as it may not have been written properly before the system crashed.
- A more reliable method is to write `oops` and [[Kernel Panic]] to an [[MTD]] partition as a circular log buffer, which can be enabled via `CONFIG_MTD_OOPS` and add `console-ttyMTDN` to the [[Linux/Embedded/Kernel/Kernel|Kernel]] command line, `N` is the [[MTD]] device number to write the log to.
### 2. MMC block driver
- MMC/[[SD Card]] and [[eMMC]] chips are accessed using the `mmcblk` block driver.
- We need a host controller to match the MMC adapter we are using, which is part of the [[BSP]], the drivers are located in the [[Linux]] source code in `drivers/mmc/host`
- MMC storage is partitioned using a partition table in exactly the same way we would for hard disks, using `fdisk` or similar utilities.
