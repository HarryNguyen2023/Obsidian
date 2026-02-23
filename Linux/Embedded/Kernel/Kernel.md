## I. Overview
![[Pasted image 20250904213847.png]]
### 1. Introduction
- The [[Linux/Embedded/Kernel/Kernel|Kernel]] is the component that is responsible for managing resources and interfacing with hardware and so affects almost every aspect of our final software build.
- The [[Linux]] [[Linux/Embedded/Kernel/Kernel|Kernel]] can be combined with a
	- [[GNU]] user-space to create a full [[Linux]] distribution that runs on desktops or servers.
	- [[Android]] user-space to create a well-known mobile OS.
	- A small [[BusyBox]] based user-space to create a compact embedded system.
- The [[Linux]] [[Linux/Embedded/Kernel/Kernel|Kernel]] has 3 main tasks
	- Managing resources
	- Interfacing with hardware
	- Provide an [[API]] layer for abstraction to user-space programs.
### 2. Kernel space vs user space
- Applications running in user space runs at a low CPU privileged level, which can do very little other than make library calls.
- The primary interface between the user space and the kernel space is the C library such as **glibc**, which translates user level functions such as those defined by [[POSIX]] standard into [[Linux/Embedded/Kernel/Kernel|Kernel]] [[System Call]].
	- The [[System Call]] uses **an architecture-specific method such as trap or software interrupt to switch the CPU from the low privileged user mode into high privileged kernel mode**, which allows access to all memory addresses and CPU registers.
	- The [[System Call]] handler dispatches the call to appropriate [[Linux/Embedded/Kernel/Kernel|Kernel]] subsystems, in which some may require input from the underlying hardware and will be passed down to a [[Device Driver]].
		- Scheduler
		- Filesystems
		- Filesystem code
	- In another case, the hardware itself invokes a [[Linux/Embedded/Kernel/Kernel|Kernel]] function by raising an interrupt, which will be handled by a [[Device Driver]].
## II. Kernel selection
### 1. Kernel development cycle
- **Linus Torvald** manages the development [[Linux/Embedded/Kernel/Kernel|Kernel]] tree, on a [[Git]] archive `git://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git`.
	- [[Linux]] has been developed at a fast pace, with a new version being released every 8-12 weeks.
	- In the past, there are 2 types of [[Linux/Embedded/Kernel/Kernel|Kernel]] version, in which the middle number in a tuple of 3 number determines whether that it was a developer or a stable release.
	- However, since version 3.0, the idea of the long-lived development branch has been aborted since **Linus** felt that it slow down the rate at which the new features ware made available to users.
- ==Currently, a full cycle of kernel development begins with a merge window of two weeks, during which Linus will accept patches for new features. At the end of the merge window, a stabilization phase begins, during which Linus will produce release candidates with version numbers ending in -rc1, -rc2, and so on, usually up to -rc7 or -rc8. During this time, people test the candidates and submit bug reports and fixes. When all significant bugs have been fixed, the kernel is released==.
### 2. LTS
- Although the rapid rate of change of [[Linux]] is a good thing that is can brings new features into the mainline code base, it does not fit very well with the longer life cycle of embedded system projects.
- Thus, there is another stable [[Linux]] [[Linux/Embedded/Kernel/Kernel|Kernel]] maintained by **Greg Kroah-Hartman**, in which after release, the [[Linux/Embedded/Kernel/Kernel|Kernel]] moves from being mainline into stable, and will be maintained until the next mainline release of 8-12 weeks
	- Bugs fix releases of the stable [[Linux/Embedded/Kernel/Kernel|Kernel]] are marked by the third number such as `3.18.1, 3.18.2`.
- The [[Git]] archive of the stable [[Linux/Embedded/Kernel/Kernel|Kernel]] is at `git://git.kernel.org/pub/scm/linux/kernel/git/stable/linuxstable.git`
- To cater for those users who would like updates for a longer period of time and be assured that any bugs will be found and fixed, some [[Linux/Embedded/Kernel/Kernel|Kernel]] are labeled to be **Long Term Support** (LTS), and maintained for 2 or more years.
### 3. Vendor support
- Since the mainline [[Linux]] has solid support for only a small subset of the many devices that can run [[Linux]], we may have to find support for our board or [[SoC]] from
	- Independent open source projects, such as the [[Yocto]] project.
	- Companies providing 3rd party support for embedded [[Linux]].
	- Vendor of our board or [[SoC]].
### 4. Licensing
- The [[Linux]] source code is licensed under [[GPL]]v2, which means that we must make the source code of our [[Linux/Embedded/Kernel/Kernel|Kernel]] available in one of the ways specified in the [[License]].
	- The proprietary application running on top of [[Linux]] is not considered a derivative work of the [[Linux/Embedded/Kernel/Kernel|Kernel]] and so will not be covered by the [[License]].
	- The [[Kernel Module]] is also not covered by the [[License]].
- **The [[GPL]] [[License]] of [[Linux]] can be considered a good thing because it guarantees that when you and I are working on embedded projects, we can always get the source code of the [[Linux/Embedded/Kernel/Kernel|Kernel]]**.
## III. Building the kernel
### 1. Content
- On the [[Linux/Embedded/Kernel/Kernel|Kernel]] 4.1 version, there are over 38000 files of C source code, in which the main directories are
	- `arch`: architecture-specific files
	- `Documentation`: [[Linux/Embedded/Kernel/Kernel|Kernel]] documentation.
	- `drivers`: [[Device Driver]]s
	- `fs`: filesystem code.
	- `include`: [[Linux/Embedded/Kernel/Kernel|Kernel]] header files, used to build [[Toolchain]].
	- `kernel`: core functions such as scheduling, locking, ...
	- `init`: [[Start-up Code]]
	- `mm`: memory management
	- `net`: network protocols stack.
	- `scripts`: useful scripts such as the [[Device Tree]] compiler.
	- `tools`: tools such as the [[Linux]] performance counter tool `perf`.
### 2. Kernel configuration
- For more information about the [[Linux/Embedded/Kernel/Kernel|Kernel]] configuration, refer to [[Kconfig]]
### 3. Kernel module
- Refer to [[Kernel Module]] for more information.
## IV. Compiling kernel
- The [[Linux/Embedded/Kernel/Kernel|Kernel]] build system, [[Kbuild]], is a set of [[GNU Make]] scripts that take a configuration information from the `.config` file, work out the dependencies and compile everything necessary to produce a [[Linux/Embedded/Kernel/Kernel|Kernel]] image containing all the statically linked components, possibly a [[Device Tree]] binary and possibly one or more [[Kernel Module]].
- The dependencies are expressed in the [[Makefile]]s that are in each directory with buildable components, for example, take a look at 2 lines taken from `drivers/char/Makefile`
	- The `obj-y` will unconditionally compiles a file to produce the target, so `main.c` and `random.c` are always part of the [[Linux/Embedded/Kernel/Kernel|Kernel]]
	- If only the `CONFIG_TTY_PRINTK=y`, the `ttyprintk.c` may be compile into the [[Linux/Embedded/Kernel/Kernel|Kernel]] image, or if `=m`, it will be compiled as the [[Kernel Module]].
```Makefile
obj-y += mem.o random.o
obj-$(CONFIG_TTY_PRINTK) += ttyprintk.o
```
### 1. Compiling the kernel image
- To build a [[Linux/Embedded/Kernel/Kernel|Kernel]] image, we need to know what our [[Bootloader]] is going to expect
	- [[U-Boot]]: traditionally require a `uImage`, but newer version can also load `zImage` file using the `bootz` command.
	- [[x86-64]]: Require the `bzImage` file
	- Most other bootloaders: require the `zImage` file.
- The simple [[CLI]] for building the `zImage` for [[BeagleBone]] board is
```sh
$ make -j 4 ARCH=arm CROSS_COMPILE=arm-cortex_a8-linux-gnueabihf zImage
```
- However, there is a small issue with building a `uImage` file for [[ARM]] with **multi-platform support**, which is the norm for current generation of [[ARM]] [[SoC]] [[Linux/Embedded/Kernel/Kernel|Kernel]], which allow a single [[Linux/Embedded/Kernel/Kernel|Kernel]] binary to run on multiple platforms and is a step on the road toward having a small number of [[Linux/Embedded/Kernel/Kernel|Kernel]] for all [[ARM]] devices.
	- The problem is due to the [[Linux/Embedded/Kernel/Kernel|Kernel]] selects the correct platform by reading the machine number of the [[Device Tree]] passed to it by the [[Bootloader]], and since the physical memory might be different for each platform, the **relocation** address might also be different (usually 0x8000 bytes from the start of the physical RAM).
		- The **relocation** address is coded into the `uImage` header by the `mkimage` command when the [[Linux/Embedded/Kernel/Kernel|Kernel]] is built, but it will fail if there is more then one **relocation** address to choose from, or ==the `uImage` is not compatible with multi-platform images==.
		- We can also create a `uImage` binary from a multi-platform build so long as we give the `LOADADDR` of the particular [[SoC]] we are hoping to boot this [[Linux/Embedded/Kernel/Kernel|Kernel]] on.
- So in case of the [[BeagleBone]] Black the full command for building the kernel `uImage` should be
```sh
$ make -j 4 ARCH=arm CROSS_COMPILE=arm-cortex_a8-linux-gnueabihf LOADADDR=0x80008000 uImage
```
- The [[Linux/Embedded/Kernel/Kernel|Kernel]] build generates 2 files in the top level directory
	- `vmlinux`: the kernel as the [[ELF]] format binary, and if we have compiled our kernel with debug enabled (`CONFIG_DEBUG_INFO=y`), it will contains debug symbols which can be used with debuggers like [[GDB]].
	- `System.map`: contains the symbol table in human readable format.
- However, most [[Bootloader]] cannot handle [[ELF]] code directly, there is a further stage of processing which take the `vmlinux` and places those binaries in `arch/$ARCH/boot` that are suitable for various [[Bootloader]]s
	- `Image`: `vmlinux` converted to a raw binary
	- `zImage`: a compressed version of `Image` on [[PowerPC]], and is piggybacked onto a stub of code that decompresses and relocates it on other architectures.
	- `uImage`: `zImage` plus a 64-byte [[U-Boot]] header.
### 2. Compiling the device tree
- The [[Device Tree]] binary target builds the [[Device Tree]] according to the rules in `arch/$ARCH/boot/dts/Makefile`
```sh
$ make ARCH=arm dtbs
```
### 3. Compiling the kernel module
- If we have configured some features to be built as modules, we can build them separately using 
```sh
$ make -j 4 ARCH=arm CROSS_COMPILE=arm-cortex_a8-linux-gnueabihf modules
```
- The compile modules will have a `.ko` suffix and are generated in the same directory as the source code, which is a little tricky to be found. Thus, we can use the `modules_install` [[GNU Make]] target to install them in the right place
```sh
$ make -j4 ARCH=arm CROSS_COMPILE=arm-cortex_a8-linux-gnueabihf INSTALL_MOD_PATH=$HOME/rootfs modules_install
```
### 4. Cleaning the kernel sources
- There are also some [[GNU Make]] target used for cleaning the kernel source tree
	- `clean`: remove object files and most intermediates
	- `mproper`: removes all intermediates files including the `.config` and return the source tree to the state it was in immediately after cloning or extracting the source code.
	- `distclean`: similar to `mproper` but also deletes editor backup files, patch leftover files and other artifacts of software development.
## V. Booting your kernel
### 1. Using bootloader
#### a. BeagleBone Black
- To boot [[Linux]] on the [[BeagleBone]] Black using [[U-Boot]]
```sh
U-Boot# fatload mmc 0:1 0x80200000 zImage
reading zImage
4606360 bytes read in 254 ms (17.3 MiB/s)

U-Boot# fatload mmc 0:1 0x80f00000 am335x-boneblack.dtb
reading am335x-boneblack.dtb
29478 bytes read in 9 ms (3.1 MiB/s)

U-Boot# setenv bootargs console=ttyO0,115200
U-Boot# bootz 0x80200000 - 0x80f00000
Kernel image @ 0x80200000 [ 0x000000 - 0x464998 ]
## Flattened Device Tree blob at 80f00000
	Booting using the fdt blob at 0x80f00000
	Loading Device Tree to 8fff5000, end 8ffff325 ... OK
Starting kernel ...
[ 0.000000] Booting Linux on physical CPU 0x0
```
#### b. QEMU
- Assuming we have already installed the `qemu-system-arm`, we can launch it with the `multi_v7` kernel and the `.dtb` file for the `ARM Versatile Express`
```sh
$ QEMU_AUDIO_DRV=none \
qemu-system-arm -m 256M -nographic -M vexpress-a9 -kernel zImage - dtb vexpress-v2p-ca9.dtb -append "console=ttyAMA0"
```
### 2. Debugging
#### a. Kernel panic
- Below is a good example of the [[Kernel Panic]], which occurs when the [[Linux/Embedded/Kernel/Kernel|Kernel]] encounters an unrecoverable error
	- By default, it will print our a message to the console and then halt
	- We can set the `panic` [[CLI]] to allow a few seconds before it reboots following a panic
	```
	[ 1.886379] Kernel panic - not syncing: VFS: Unable to mount root fs on
	unknown-block(0,0)
	[ 1.895105] ---[ end Kernel panic - not syncing: VFS: Unable to
	mount root fs on unknown-block(0, 0)
	```
- **In this case, the unrecoverable error is due to no [[Root Filesystem]], illustrating that a [[Linux/Embedded/Kernel/Kernel|Kernel]] is useless without a user space to control it. We can supply a user space by providing a [[Root Filesystem]] such as a [[Ramdisk]] or on a mountable mass storage device**.
#### b. Early user-space
- In order to transition from the [[Linux/Embedded/Kernel/Kernel|Kernel]] initialization to user-space, the kernel has to mount a [[Root Filesystem]] and execute a program in that [[Root Filesystem]], which can be via a [[Ramdisk]] or by mounting a real filesystem on a block device
- The code for all of this is in `init/main.c`, starting with the function `rest_init()`, which creates the 1st thread with `PID=1` and runs the code in the `kernel_init()`
	- If there is a [[Ramdisk]], it will try to execute the program `/init`, which will take on the task of setting up the user space.
	- If it fails, it tries to mount a filesystem by calling the function `prepare_namespace()` in `init/do_mounts.c`, which requires a `root=` [[CLI]] to give the name of the block device used for mounting
	```sh
	root=/dev/<disk name><partition number>
	
	# For the first partition of the SD card
	root=/dev/mmcblk0p1
	```
	- The, if the mount is success, it will try to execute `/sbin/init`, followed by `/etc/init, /bin/init, /bin/sh`, stopping at the first one that works
	- The `init` program can be overridden on the [[CLI]], (e.g. for a [[Ramdisk]], use `rdinit=/bin/sh` to execute a [[Shell]], and for a filesystem, use `init=`)
#### c. Kernel message
- For debugging purpose, we can you the `dmesg` log file system of [[Linux/Embedded/Kernel/Kernel|Kernel]] via the function `printk` with different message levels.
![[Pasted image 20250907193655.png]]
- These message will be written to the `_log_buf`, whose size is the 2 to the power of `CONFIG_LOG_BUF_SHIFT`.
- If the level of the message is less than the console level, it will be displayed on the console, as well as being placed in `_log_buf`.
#### d. Kernel command line
- They are the string that is passed to the kernel by the [[Bootloader]], via one of the following methods
	- The `bootargs` variable in the case of [[U-Boot]].
	- Defined in the [[Device Tree]].
	- Part of the [[Kconfig]] in `CONFIG_CMDLINE`.
![[Pasted image 20250907194315.png]]
![[Pasted image 20250907194353.png]]
- The `lpj` parameter is often mentioned in connection with **reducing the kernel boot time**
	- During the initialization, the [[Linux/Embedded/Kernel/Kernel|Kernel]] loops for approximately $250 ms$ to calibrate a delay loop, if the kernel always runs on the same hardware, it will always calculate the same value
		=> We can save $250ms$ off the boot time by adding `lpj=4980736` to the command line.
## VI. Porting the kernel
- Suppose we want to port the current [[Linux/Embedded/Kernel/Kernel|Kernel]] from the [[BeagleBone]] Back board to our new invented board `ViGa`, similar to the problem at [[U-Boot]], we first have to understand the structure of the architecture-specific code of the [[Linux/Embedded/Kernel/Kernel|Kernel]]
	- [[x86-64]] architecture is pretty clean since hardware details are detected at runtime
	- [[PowerPC]] architecture puts [[SoC]]s and board-specific file in subdirectory platforms.
	- [[ARM]] has most boards and [[SoC]]-specific files of all and is in directories named `arch/arm/match-*` or `arch/arm/plat-*`.
		- In the case of the [[BeagleBone]] board and so as the `ViGa`, the relevant file is `mach-omap2`
### 1. With device tree
- For porting the [[Linux/Embedded/Kernel/Kernel|Kernel]] to a new board with [[Device Tree]] is quite simple, as we almost only need to modify the [[Device Tree]] source code of the [[BeagleBone]] to suit the new `ViGa` port
```c
/dts-v1/;
#include "am33xx.dtsi"
#include "am335x-bone-common.dtsi"
/ {
	model = "Nova";
	compatible = "ti,am335x-bone-black", "ti,am335x-bone", "ti,am33xx";
  }; ...
```
- Then, we need the `viga.dtb` to be produced by default for the `OMPA2` platform with `make ARCH=arm dtbs`, we can add the following line to `arch/arm/boot/dts/Makefile`
```makefile
dtb-$(CONFIG_SOC_AM33XX) += \
[...]
nova.dtb \
[...]
```
- Then, we can boot the same `zImage` file as before, and we only need to load the new `viga.dtb` [[Device Tree]] binary.
### 2. Without the device tree
- Without the [[Device Tree]], the task will become more troublesome as we have to change some configuration files
	- Add the new configuration to the [[Kconfig]] of the `OMPA2`, and the dependencies of the new board `ViGa`
	```sh
	# Add to arch/arm/mach-omap2/Kconfig
	config MACH_VIGABOARD
	bool "ViGa board"
	depends on SOC_OMAPAM33XX
	default n
	```
- We need to create the source file of the board with the name `board-viga.c`, based on the copy of the `board-am335xevm.c`, and we need to add rule for compilation of it, conditional to `CONFIG_MACH_VIGABOARD`
```sh
# Add to arch/arm/mach-omap2/Makefile
obj-$(CONFIG_MACH_NOVABOARD) += board-nova.o
```
- Since we are not using the [[Device Tree]] to identify the hardware of the board, we will need to use the older machine number mechanism, which is unique to each board that is passed by the [[Bootloader]] to the register `r1`, and which the [[ARM]] start code will use to select the correct board support.
	- Suppose we hijack the machine number 4242, we can add it to `arch/arm/tools/machtypes`, when will build the [[Linux/Embedded/Kernel/Kernel|Kernel]], it will be used to create the `mach-types.h` header file present in `icnlude/generated`
	```
	machine_is_xxx   CONFIG_xxxx      MACH_TYPE_xxx   number
	 ...
	viga_board       MACH_VIGABOARD   VIGABOARD       4242
	```
- Last but not least, we need to have a default configuration for our board, which selects `CONFIG_MACH_VIGABOARD` and other configuration options specific to it, before we can build the [[Linux/Embedded/Kernel/Kernel|Kernel]] image
```sh
$ make ARCH=arm novaboard_defconfig

$ make -j 4 ARCH=arm CROSS_COMPILE=arm-cortex_a8-linux-gnueabi zImage
```
- Finally, the [[Bootloader]] needs to be modified to pass the right machine number by copying the machine number generated by [[Linux]], in `arch/arm/include/asm/mach-types.h` to the [[U-Boot]] file `arch/include/asm/mach-types.h`
	- Then, we need to update the configuration header file for `ViGa` `include/config/viga.h` and add the following line
	```c
	#define CONFIG_MACH_TYPE MACH_TYPE_VIGABOARD
	```
	- After that we can use the [[U-Boot]] to load the kernel on new board.
	
	
	

