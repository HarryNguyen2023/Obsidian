## I. Overview
- The full name of [[U-Boot]] is actually **Das U-Boot**, began life as an open source [[Bootloader]] for embedded [[PowerPC]] boards.
- Then, it was ported to [[ARM]] based boards and later to other architectures, including MIPS, [[x86-64]], ...
## II. Building U-Boot
- We are recommended to get the source code from the [[Git]] archive and checkout to our dedicated version
```sh
$ git clone git://git.denx.de/u-boot.git
$ cd u-boot
$ git checkout v2015.07
```
- [[U-Boot]] has more than 1000 configuration files for common development boards and devices in the `configs/` directory, and we can base on the name of the files, as well as reading the `README` to find the dedicated configuration file for our board.
- To build [[U-Boot]], we need to inform the prefix of our [[Cross-compilation]] [[Compiler]] by setting the `make` variable `CROSS_COMPILE`
```sh
# Example for the BeagleBone Black board
$ make CROSS_COMPILE=arm-cortex_a8-linux-gnueabihfam335x_boneblack_defconfig

$ make CROSS_COMPILE=arm-cortex_a8-linux-gnueabihf
```
- The result of the compilation is
```sh
$ ls -l MLO u-boot*
MLO         # The SPL
u-boot      # The U-Boot in ELF format, suitable to use with GDB
u-boot.bin  # The U-Boot in raw binary, used for running on device
u-boot.img  # u-boot.bin + U-Boot header, used for upload running copy
u-boot.map  # Symbol table
u-boot.srec # In Motorola srec format, used for transferring over serial connection.
```
## III. Installing U-Boot
- Installing a [[Bootloader]] on a board for the first time requires some external assistance.
	- If the board has a hardware debug interface such as [[JTAG]], it is usually possible to load a copy of [[U-Boot]] directly into RAM and set it running.
	- Some other have [[ROM code]] that will read boot code from various external sources such as [[microSD]], serial interfaces, or [[USB]]s (e.g. [[microSD]] on [[Raspberry Pi]], [[BeagleBone]], ...)
- If our board has the [[microSD]] slot available, the card will appear as `/dev/mmcblk0`
```sh
# Partition the micro-SD card
$ sudo sfdisk -D -H 255 -S 63 /dev/mmcblk0 << EOF
,9,0x0C,*
,,,-
EOF

# Format the first partition as FAT16
$ sudo mkfs.vfat -F 16 -n boot /dev/mmcblk0p1

# Mount the partition we have just formatted by remove the SD card and plug it back in.

# Copy the MLO and u-boot binaries to the mounted partition
$ cp MLO u-boot.img /media/[user]/boot

# Then, unmount it.

# Insert the SD card to the board when it has no power.

# Plug in a serial cable and use the suitable termianl program such as gtkterm,minicom and attach to the port /dev/ttyUSB0 at 115200 bps
$ gtkterm -p /dev/ttyUSB0 -s 115200

# Press and hold the Boot Switch button on the board, power up with the 5V power connection, and release the button after 5 seconds and we will see the U-boot prompt on the serial console
U-Boot#
```
## IV. Using U-Boot
- [[U-Boot]] offers a [[CLI]] over a serial port, which gives a command prompt which is customized for each board.
- The only line editing key we can safely use is the **back space**, while the default number format is hexadecimal.
### 1. Environment variables
- [[U-Boot]] uses the environment variables extensively to store and pass information between functions and even to create scripts.
- The initial population of the environment variable can be coded in the board configuration header file, for example
```c
#define CONFIG_EXTRA_ENV_SETTINGS \
"myvar1=value1\0" \
"myvar2=value2\0"
```
- We can create and modify the value of the environment variables using `setenv` [[CLI]], or print it to the console using `printenv`
- Usually, it is possible to use `saveenv` [[CLI]] to save the entire environment to permanent storage for redundant copy to guard against corruption.
### 2. Boot image format
- [[U-Boot]] doesn't have a filesystem, so it tags blocks of information with a 64-byte header so that it can track the contents.
```sh
$ mkimage
Usage: mkimage -l image
-l ==> list image header information
mkimage [-x] -A arch -O os -T type -C comp -a addr -e ep -n name -d
data_file[:data_file...] image
-A ==> set architecture to 'arch'
-O ==> set operating system to 'os'
-T ==> set image type to 'type'
-C ==> set compression type 'comp'
-a ==> set load address to 'addr' (hex)
-e ==> set entry point to 'ep' (hex)
-n ==> set image name to 'name'
-d ==> use image data from 'datafile'
-x ==> set XIP (execute in place)
mkimage [-D dtc_options] -f fit-image.its fit-image
mkimage -V ==> print version information and exit

# For example, prepare the kernel image for an ARM processor
$ mkimage -A arm -O linux -T kernel -C gzip -a 0x80008000 \
-e 0x80008000 -n 'Linux' -d zImage uImage
```
### 2. Loading images
- Normally we will load images from removeable storage such as an SD card or a network.
- Actually, after being loaded into RAM by [[SPL]], [[U-Boot]] will perform **relocation**, and move itself to the `relocaddr` of RAM (normally the last address of RAM), before jumping there to execute the code
	- The reason for this **relocation** is because at the previous phase when loading [[U-Boot]] into RAM, we have no pre-prepared plan for some memories that can be loaded by [[U-Boot]] such as [[Kernel]] image, [[Device Tree]] binary, .... Thus, **relocation** allows memories loaded by [[U-Boot]] are not collided with each other, but loaded into a pre-configured locations.
- Then ,[[U-Boot]] will check for the [[uEnv.txt]] boot script file for [[Bootloader]] configuration environment variables.
#### a. From SD card
```sh
# Re-initialize the MMC driver, to detect that an SD card has recently been inserted.
U-Boot# mmc rescan

# fatload <interface> [<dev[:part]> [<addr> [<filename> [bytes [pos]]]]]
# Load the first partition from mmc to memory location 0x82000000
# We have to make sure that this area of RAM will not be overwritten when the kernel image is decompressed and located at the runtime location
U-Boot# fatload mmc 0:1 82000000 uimage
reading uimage
4605000 bytes read in 254 ms (17.3 MiB/s)

# Verify the image in RAM
U-Boot# iminfo 82000000
## Checking Image at 82000000 ...
Legacy image found
Image Name: Linux-3.18.0
Created: 2014-12-23 21:08:07 UTC
Image Type: ARM Linux Kernel Image (uncompressed)
Data Size: 4604936 Bytes = 4.4 MiB
Load Address: 80008000
Entry Point: 80008000
Verifying Checksum ... OK
```
#### b. From network
- To load image files over the network, we use the **Trivial File Transfer Protocol** ([[TFTP]]), which requires us to install a [[TFTP]] daemon `tftpd` on our development system and start it running.
- We also have to configure any [[Firewall]] between our PC and the target board to allow the [[TFTP]] protocol on [[UDP]] port 69 to pass through.
- The default configuration of `tftpd` allows access only to the directory `/var/lib/tftpboot`
- Next, copy the file we want to transfer to the above directory, and do some network configuration such as setting the static IP address
```sh
U-Boot# setenv ipaddr 192.168.159.42
U-Boot# setenv serverip 192.168.159.99
U-Boot# tftp 82000000 uImage
link up on port 0, speed 100, full duplex
Using cpsw device
TFTP from server 192.168.159.99; our IP address is 192.168.159.42 Filename 'uImage'.
Load address: 0x82000000
Loading: ################################################################# ################################################################# ################################################################# ######################################################
3 MiB/s
done
Bytes transferred = 4605000 (464448 hex)

# Load the kernel image via TFTP and program it into flash using `nand` CLI
U-Boot# nandecc hw
U-Boot# nand erase 280000 400000
NAND erase: device 0 offset 0x280000, size 0x400000
Erasing at 0x660000 -- 100% complete.
OK

U-Boot# nand write 82000000 280000 400000
NAND write: device 0 offset 0x280000, size 0x400000 4194304 bytes written: OK

# Load the kernel from flash memory using nand read
U-Boot# nand read 82000000 280000 400000
```
### 3. Booting Linux
- The `bootm` [[CLI]] starts a kernel image running, with the syntax `bootm [address of kernel] [address of ramdisk] [address of dtb]`
	- The address of kernel image is necessary
	- The address of `ramdisk` and `dtb` can be omitted if the [[Kernel]] configuration does not need them.
		- If `dtb` is presented, but having no `ramdisk`, the `ramdisk address` can be replaced by `-`
```sh
U-Boot# bootm 82000000 - 83000000
```
### 4. Automating U-Boot using scripts
- To automate the booting process, [[U-Boot]] stores a sequence of commands in environment variables
	- If the special environment variable named `bootcmd` contains a script, it is run at power-up after a delay of `bootdelay` seconds.
		- We can press any key during the `bootdelay` period to terminate the countdown and enter into an interactive session with [[U-Boot]].
- The scripts' commands are separated by semicolons, which must be preceded by a backlash escape character.
- For example, to load the kernel image from an offset in the flash memory and boot it, we may use the following command
```sh
setenv bootcmd nand read 82000000 400000 200000\;bootm 82000000
```
## V. Porting U-Boot to a new board
- Suppose we are creating a new board name `ViGa` that is based on the [[BeagleBone]] Black and we need to port [[U-Boot]] to it, we will need to understand the layout of the [[U-Boot]] code and how the board configuration mechanism works.
- In the latest release, [[U-Boot]] adopted the same configuration mechanism as the [[Linux]] [[Linux/Embedded/Kernel/Kernel]], [[Kconfig]], as each board has a [[Kconfig]] file which contains minimal information derived from the old boards `.cfg` file.
### 1. Kconfig and U-Boot
![[Pasted image 20250902164442.png]]
- [[U-Boot]] has adopted [[Kconfig]] and [[Kbuild]] with one change, that since [[U-Boot]] can produce up to 3 binaries, lines in `.config` and default configuration files can be prefixed with the codes in the table above to indicate which target they apply to
	- A normal `u-boot.bin`
	- A [[SPL]] name **MLO**
	- A **Tertiary program Loader** ([[TPL]])
- Each board will have a default configuration in `configs/[board_name}_defconfig`
- Thus, for our `ViGa` board, we have to create a file name `ViGa_defconfig` and add these lines to it
```sh
# Generate the SPl binary MLO
CONFIG_SPL=y
CONFIG_SYS_EXTRA_OPTIONS="SERIAL1,CONS_INDEX=1,EMMC_BOOT" 
# Cause the content of arch/arm/Kconfig to be included
+S:CONFIG_ARM=y
# Select our board
+S:CONFIG_TARGET_VIGA=y
```
- We also need to add a menu option to the [[ARM]] architecture [[Kconfig]] that allows people to select `ViGa` as the target
```sh
CONFIG_SPL=y
config TARGET_VIGA
bool "Support ViGa!"
```
### 2. Board-specific files
- Each board has a subdirectory named `board/[board name]` or `board/[vendor]/ [board name]`, which contains
	- [[Kconfig]]: Contains configuration options for the board.
	- **MAINTAINERS**: Contains a record if whether the board is currently maintained.
	- [[Makefile]]: Use to build the board-specific code
	- **README**: Contains useful information about this port of [[U-Boot]].
- Since our `ViGa` board is based on the TI AM335x EVM of the [[BeagleBone]] Black, we will start by copy the `am335x` board files
```sh
$ mkdir board/viga
$ cp -a board/ti/am335x board/viga
```
- Next, change the [[Kconfig]] file to reflect the `ViGa` board
```sh
if TARGET_VIGA

# Cause the arch/arm/cpu/armv7 to be compiled and linked
config SYS_CPU
default "armv7"

# Bring in the board/viga
config SYS_BOARD
default "viga"

# Cause the arch/arm/cpu/armv7/am33xx to be included
config SYS_SOC
default "am33xx"

# Header file include/configs/viga.h is used
config SYS_CONFIG_NAME
default "viga"

endif
```
- We also need to change the linker script placed at the `board/viga/u-boot.lds`, which has the hardcoded referenced to `board/ti/am335x/built-in.o`, should be replaced to `board/viga/built-in.o`, for example
![[Pasted image 20250903203431.png]]
### 3. Configuration header files
- Each board has a header file in `include/configs/, which contains the majority of the configuration.
- The file is named by the `SYS_CONFIG_NAME` identifier in the [[Kconfig]] file of the board.
- Since our `ViGa` board is based on the `am335x` board, we simply copy the `am335x_evm.h` to `viga.h` and make a small number of changes
![[Pasted image 20250903204027.png]]
### 4. Building and testing
- To build the `ViGa` board, select the configuration we have just created
```sh
$ make CROSS_COMPILE=arm-cortex_a8-linux-gnueabi- viga_defconfig
$ make CROSS_COMPILE=arm-cortex_a8-linux-gnueabi
```
- Then copy the **MLO** and the `u-boot.bin` to the **FAT** partition of the [[microSD]] card we have formatted before and boot up the board.
## VI. Falcon mode
- In the above section, we assume that booting a modern embedded processor involves
	- [[ROM code]] loading the [[SPL]]
	- [[SPL]] loads the `u-boot.bin` [[TPL]]
	- [[TPL]] finally load the [[Linux]] [[Kernel]] and pass the [[Device Tree]] binary to the [[Kernel]].
- [[U-Boot]] provides us the [[Falcon Mode]] to reduce the number of steps and speed up the [[Bootloader]] process, in which the [[SPL]] will load the [[Linux]] [[Kernel]] directly and bypass the [[TPL]].
	- There is no user interaction and no boot scripts
	- [[SPL]] simply load the [[Kernel]] from a known location in flash or e[[MMC]] into memory, passes it a pre-prepared parameter block and start its running.
- Notice that the main reason for dividing the [[Bootloader]] into 3 phases is due to economic reason, **since the SRAM in the [[SoC]] is limited to reduce the price of the board**, so that the [[ROM code]] can not load the whole [[U-Boot]] into the RAM.

