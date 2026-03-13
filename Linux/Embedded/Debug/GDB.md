## I. Overview
- When bugs happen, identifying and fixing them is part of the development process, and there are so many techniques for finding and characterizing program defects
	- Static and dynamic analysis
	- Code review
	- [[Tracing & Profiling]]
	- Interactive debugging
- [[GDB]] or **GNU Debugger** is a powerful and flexible source-level debugger for the compiled languages, primarily C and [[C++]], although there is also support for a variety of other languages such as [[Go]] and Objective.
- Out of the box, [[GDB]] has a command-line user interface which some people may find off-putting although, in reality, it is easy to use with a little practice.
	- If [[CLI]] are not our favorite, there is also a lot of front-end UI.
## II. Debugging application
### 1. Preparing to debug
- We need to compile the code we want to debug with debug symbols, `-g` or `-gbdg` option, while the latter adds debug information that is specific to [[GDB]], the former generates information in an appropriate format for whichever target OS we are using, making it the more portable option.
- In fact, we are allowed to specify the level of debug information
	- `0`: produces no debug information at all and is equivalent to omitting `-g` or `-ggdb`
	- `1`: produces little information but which includes function names and external variables which is enough to generate back trace.
	- `2`: this is the default and includes information about local variables and line numbers so that we can do source level debugging and a single step through code.
	- `3`: includes extra information which, among other things, means that [[GDB]] handles macro expansion correctly.
- In most cases, `-g` is sufficient but reverse to `-g3` if we are having problems stepping through our code, especially if it contains macros.
- **The next issue to consider is the level of optimization, since it tends to destroy the relationship between lines of source code and actual machine code, which makes stepping through the source become unpredictable**.
	- If we experience like this we will most likely need to compile without optimization, leaving out the `-O` compile switch, or at least reduce it to level 1 `-O1`.
	- A related issue is that of stack frame pointers, which are needed by [[GDB]] to generate a back trace of function calls up to the current one. On some architecture, [[GCC]] will not generate stack frame pointers with higher levels of optimization `-O2`, so we need to override the default behavior with `-fno-omit-frame-pointer`.
- We can use [[GDB]] to debug applications in 1 of 2 ways, if we are developing code to run on desktops and servers, or any environment where we may compile and run the code on the same machine, it is natural to run [[GDB]] natively.
	- However, most embedded development is done using a cross [[Toolchain]] and hence we may want to debug code running on the device, but control it from cross-development environment where we may have the source code and the tool.
### 2. Remote debugging using gdbserver
- The key component for remote debugging is the debug agent, `gdbserver`, which runs on the target and controls execution of the program being debugged.
- `gdbserver` connects to a copy of [[GDB]] running on the host machine via a network connection or an [[RS-232]] serial interface.
	- At the start of the debug session, we need to load the program we want to debug on the target using `gdbserver` and then separately load [[GDB]] from our cross [[Toolchain]] on the host.
	- [[GDB]] and `gdbserver` need to connect to each other before the debug session can begin.
	- [[GDB]], running onto the host, needs to be told where to look for the debug symbols and source code, especially for shared libraries.
	- The [[GDB]] `run` command will not work on remote debugging.
	- `gdbserver` will terminate when the debug session ends and we will need to restart if we want another debug session.
	- We need debug symbols and source code for the binaries we want to debug on the host, but not necessarily on the target.
		- Often, there is not enough storage for them on the target and they will need to be stripped before being capable to deploy to the target.
	- The [[GDB]]/`gdbserver` combination does not have all the features of [[GDB]] running natively (e.g. the `gdbserver` cannot follow the child after `fork()`)
	- Odd things can happen if [[GDB]] and `gdbserver` are different versions or configured differently.
#### a. Setting up the Yocto Project
- The [[Yocto]] Project builds a cross [[GDB]] for the host as part of the [[SDK]], but we will have to make changes to our target configuration to include `gdbserver` in the target image.
	- We may add the package explicitly, for example by adding this to `conf/local.conf`, noting once again that there must be a leading space at the start of this string `IMAGE_INSTALL_append = " gabserver"`
	- Or we can add `tools-debug` to `EXTRA_IMAGE_FEATURES`, which will add both `gdbserver` and `strace` to the target image `EXTRA_IMAGE_FEATURES = "debug-tweaks tools-debug"`
#### b. Setting up the Buildroot
- With [[Buildroot]], we need to enable options both to build the cross [[GDB]] for the host, and to build the `gdbserver` for the target
![[Pasted image 20260226223154.png]]
#### c. Connecting GDB and gdbserver
- The connection between [[GDB]] and `gdbserver` can be through a network or serial interface.
	- Network interface:
		- Launch `gdbserver` with the [[TCP]] port number to listen on, and optionally and IP address to accept connection from.
		```sh
		$ gdbserver :10000 .hello-world
		Process hello-world created;
		pid = 103 Listening on port 10000
		```
		- Next, start the copy of [[GDB]] from our [[Toolchain]], giving the same program as an argument so that [[GDB]] can load the symbol table
		```sh
		$ arm-poky-linux-gnueabi-gdb hello-world
		```
		- In [[GDB]], we use the command `target remote` to make the connection, giving the IP address or host name of the target and the port it is waiting on
		```sh
		(gdb) target remote 192.168.1.101:10000
		```
	- Serial interface
		- On the target we need to tell `gabserver` which serial port to use
		```sh
		$ gdbserver /dev/ttyO0 ./hello-world
		# Configure baudrate using stty
		$ stty -F /dev/ttyO0 115200
		```
		- On the host, we make connection to `gdbserver` 
		```sh
		(gdb) set remotebaud 115200
		(gdb) target remote /dev/ttyUSB0
		```
#### d. Setting the sysroot
- [[GDB]] needs to know where to find debug symbols and source code for shared libraries.
	- When debug natively, the paths are well known and built into [[GDB]].
	- On cross [[Toolchain]], [[GDB]] has no way to guess where the root of the target filesystem is, so we need to set the `sysroot`
		- [[Yocto]] Project includes debug information in the target filesystem image, so we need to unpack the target image `.tar` file that is generated in `build/tmp/deploy/images/`
		```sh
		$ mkdir ~/rootfs
		$ cd ~/rootfs
		$ sudo tar xf ~/poky/build/tmp/deploy/images/beaglebone/core-imageminimalbeaglebone.tar.bz2
		# Then you can point sysroot to the root of the unpacked files:
		(gdb) set sysroot /home/harry/MELP/rootfs
		```
		- [[Buildroot]] compiles libraries with minimal or full debug symbols, depending on `BR2_ENABLE_DEBUG`, puts them into the staging directory and strips them as they are copied into target image, so for [[Buildroot]], the `sysroot` is always the staging area regardless of where the [[Root Filesystem]] extracted.
#### e. GDB command file
- There are something that we may need to do each time we run [[GDB]], for example, setting the `sysroot`, so it is convenient to put such commands into a command file and run them each time [[GDB]] is started
- [[GDB]] reads commands from `$HOME/.gdbinit`, then from `.gdbinit` in the current directory and then from files specified on the command line with `-x` parameter.
- Some current version of [[GDB]] refuses to load the `.gdbinit` from current directory for security reason, but we can override that behavior by adding the following line `add-auto-load-safe-path /home/harry/myprog/.gdbinit/` into `$HOME/.gdbinit`.
- The example command file may include the following command for setting the `sysroot`
```sh
set sysroot /home/harry/buildroot/output/host/usr/arm-buildroot-linuxgnueabi/sysroot
```
## III. Debugging shared libraries
- To be capable of debugging shared libraries that are built by build tool, we will have to make a few changes to the build configuration.
### 1. The Yocto Project
- The [[Yocto]] Project builds debug variants of binary packages and puts them into `/build/tmp/deploy/<package manager>/<target architecture>/`, for example, the debug package for C library `/build/tmp/deploy/rpm/armv5e/libc6-dbg-2.21-r0.armv5e.rpm`
- We can add these debug packages selectively to our target image by adding `<package name-dbg>` to our target recipe.
	- For `glibc`, the package name is named `glibc-dbg`.
	- Alternatively, we can simply tell the [[Yocto]] Project to install all debug packages by adding `dbg-pkgs` to `EXTRA_IMAGE_FEATURES`, but notice that this will increase the size of the target image dramatically, up to hundred of `MiB`.
- The [[Yocto]] Project places the debug symbols in a hidden directory named `.debug` in both `lib` and `usr/lib` directories and [[GDB]] knows how to look for symbol information in these locations within the `sysroot`.
- The debug packages also contain a copy of the source code which is installed into directory `usr/src/debug/<package name>` in the target image, which is one of the reason of size increment, but we can prevent it from happening by adding to our recipe `PACKAGE_DEBUG_SPLIT_STYLE = "debug-without-src"`
- Remember, though, that when we debug remotely with `gdbserver`, we only need the debug symbols and source code on the host, not on the target.
	- So we can delete the `lib/.debug, usr/lib/.debug, usr/src` directories from the copy of the image that is installed on the target.
### 2. Buildroot
- [[Buildroot]] is characteristically straightforward and we just need to rebuild with line-level debugs symbols, for which we need to enable the following
	- This will create the libraries with debug symbols in `output/host/usr/<arch>/sysroot`, but the copies in the target image are still stripped, so the size of the image will not be much different.
![[Pasted image 20260228102219.png]]
### 3. Other libraries
- In addition to building the libraries with debug symbol. we also need to tell [[GDB]] where to look for the source code.
	- By default, [[GDB]] has a search path for source files, which we can see using the command `show directories`.
		- `$cdir`: is the compile directory, where the source code is compiled
		- `$cwd`: the current working directory of the [[GDB]].
		```sh
		(gdb) show directories
		Source directories searched: $cdir:$cwd
		```
- Normally, this will be sufficient, but if the source code has been moved we will have to use the directory command
```sh
(gdb) dir /home/harry/MELP/src/lib_mylib
Source directories searched:
/home/harry/MELP/src/lib_mylib:$cdir:$cwd
```
## IV. Core file
- Core file or `coredumped files` are file generated the state of the failing program at the point that it terminates, so that we don't need to be always in the [[GDB]] to know why the programs crashed.
- These core files are not generated by default, but only when the core file resource limit for the process is non-zero, and we can change that by `ulimit -c LIMIT`
	- Conventionally, the core file is named `core` and is placed in the `cws` of the process, which is the one pointed to by `/proc/<PID>/cwd`, but there are number of problems with this scheme
		- Name collision with other files
		- The `cwd` of the process is `read-only filesystem`
		- Not enough space to store the `core` file
		- Process may not have enough permission to write to the `cwd`.
- There are 2 files that control the generation of the core files
	- `/proc/sys/kernel/cores_uses_pid`: writing a `1` to it cause the PID number of the process to be appended into the core filename.
	- `/proc/sys/kernel/core_pattern`: allow us to customize the structure of the core filename.
- After the core file is generated, when we reboot the system again, we may use [[GDB]] to look for the back trace of the program that cause the crash, which is absolutely useful.
## V. Debugging kernel code
### 1. Debugging kernel code with kgdb
- When looking at the [[Linux/Embedded/Kernel/Kernel|Kernel]] code using a source debugger, we must remember that [[Linux/Embedded/Kernel/Kernel|Kernel]] is a complex system, with real-time behaviors, so we can not expect the debugging process to be as simple as that for the user-space programs, since stepping through code that changes the memory mapping or switches context is likely to produce odd results.
- `kgdb` is the name given to the [[Linux/Embedded/Kernel/Kernel|Kernel]] [[GDB]] stubs that have been part of the mainline [[Linux]] for many years now, and it is widely support to connect to `kgdb` over serial interface in case of remote debugging, which is called `kgdboc` (`kgdb` over console).
	- To work, it requires a platform `tty` driver to support I/O polling instead of interrupts, as it need to disable interrupts when communicate over [[GDB]].
	- We also need to notice about the optimization level of the [[Linux/Embedded/Kernel/Kernel|Kernel]] compilation.
	- Then, we need to enable some [[Kconfig]] to build the [[Linux/Embedded/Kernel/Kernel|Kernel]] code with debug symbols and `kgdb`.
	![[Pasted image 20260228105856.png]]
	- In addition to `uImage` or `zImage` compressed [[Linux/Embedded/Kernel/Kernel|Kernel]] image, we will need the kernel image in [[ELF]] format so that the [[GDB]] can load the symbols into memory.
		- That is the file called `vmlinux` that is generated in the directory where [[Linux]] is built.
			- In [[Yocto]] Project, we can request that a copy to be included in the target image, which is convenient for this and other debug tasks, by adding the `IMAGE_INSTALL_append = "kernel-vmlinux`.
			- In [[Buildroot]], we will find `vmlinux` in the directory where the [[Linux/Embedded/Kernel/Kernel|Kernel]] was built, which is in `output/build/linux-<version string>/vmlinux`
### 2. A sample debug session
- First, we need to tell `kgdb` which serial port to use, either using the [[Linux/Embedded/Kernel/Kernel|Kernel]] command line during boot time, or by using `stty` command at runtime.
```sh
# Add this to the kernel command line
kgdboc=ttyO0,115200

# Or using this command at runtime, but can not set baudrate
echo > ttyO0 /sys/module/kgdboc/parameters/kgdboc
```
- Now we can start the [[GDB]] on the host and select the `vmlinux` that matches the running [[Linux/Embedded/Kernel/Kernel|Kernel]] on the target machine
```sh
$ arm-poky-linux-gnueabi-gdb ~/linux/vmlinux
```
- Next, we need to close any terminal emulator that is attached to the console, we are about to use it for [[GDB]] and, if both are active at the same time, some of the debug strings might be corrupted.
- Before being capable to remotely connect to the `kgdb`, we first must interrupt the [[Linux/Embedded/Kernel/Kernel|Kernel]] on the target machine by
```sh
echo g > /proc/sysrq-trigger
```
- Then, we can connect to the remote `kgdb` via the serial interface at the host end of the cable
```sh
(gdb) set remotebaud 115200
(gdb) target remote /dev/ttyUSB0
Remote debugging using /dev/ttyUSB0
0xc009a59c in arch_kgdb_breakpoint ()
```
- From now on, we may use the [[GDB]] as normal, and when we need to terminate the debug session, we only need to write NULL to the `kgdboc` by 
```sh
echo "" > /sys/module/kgdboc/parameters/kgdboc
```
### 3. Debugging early code
- If we want to debug the [[Linux/Embedded/Kernel/Kernel|Kernel]] code when the system is not fully booted, we need to add the `kgdbwait` to the [[Linux/Embedded/Kernel/Kernel|Kernel]] command line after the `kgdboc`
```sh
kgdboc=ttyO0,115200 kgdbwait
```
- Then, during boot, we will see these lines
```sh
[ 1.103415] console [ttyO0] enabled
[ 1.108216] kgdb: Registered I/O driver kgdboc.
[ 1.113071] kgdb: Waiting for connection from remote gdb...
```
- At this point, we can close the console and connect from [[GDB]] in the usual way.
### 4. Debugging kernel modules
- Debugging of [[Kernel Module]] presents an additional challenge because the code is relocated at runtime so we need to find out at what address it resides before being capable of starting to debug.
	- This relocation addresses for each section of the modules are stored in `/sys/module/<module name>/sections`
	```sh
	cat /sys/module/mbx/sections/.text
	0xbf000000
	
	cat /sys/module/mbx/sections/.data
	0xbf0003e8
	
	cat /sys/module/mbx/sections/.bss
	0xbf0005c0
	```
	- Now, we can add these numbers into [[GDB]] to load the symbol table for the module at those addresses
	```sh
	(gdb) add-symbol-file /home/harry/mbx-driver/mbx.ko 0xbf000000 \ -s .data 0xbf0003e8 -s .bss 0xbf0005c0
	add symbol table from file "/home/chris/mbx-driver/mbx.ko" at
	.text_addr = 0xbf000000
	.data_addr = 0xbf0003e8
	.bss_addr = 0xbf0005c0
	```
### 5. oops
#### a. Looking at an oops
- oops is a mine of valuable information when we want to debug [[Linux/Embedded/Kernel/Kernel|Kernel]] code, and it look like this
	- We can see that the `PC` is at `mbx_write+0x14/0x98 [mbx]`, which means that the last instruction is at function named `mbx_write` in [[Kernel Module]] name `mbx`, and it was offset `0x14` bytes from the start of the function, which is `0x98` bytes long.
```sh
[ 56.225868] Unable to handle kernel NULL pointer dereference at
virtual address 00000400
[ 56.229038] pgd = cb624000
[ 56.229454] [00000400] *pgd=6b715831, *pte=00000000, *ppte=00000000
[ 56.231768] Internal error: Oops: 817 [#1] SMP ARM
[ 56.232443] Modules linked in: mbx(O)
[ 56.233556] CPU: 0 PID: 98 Comm: sh Tainted: G O 4.1.10#1
[ 56.234234] Hardware name: ARM-Versatile Express
[ 56.234810] task: cb709c80 ti: cb71a000 task.ti: cb71a000
[ 56.236801] PC is at mbx_write+0x14/0x98 [mbx]
[ 56.237303] LR is at __vfs_write+0x20/0xd8
[ 56.237559] pc : [<bf0000a0>] lr : [<c0307154>] psr: 800f0013
[ 56.237559] sp : cb71bef8 ip : bf00008c fp : 00000000
[ 56.238183] r10: 00000000 r9 : cb71a000 r8 : c02107c4
[ 56.238485] r7 : cb71bf88 r6 : 000afb98 r5 : 00000006 r4 : 00000000
[ 56.238857] r3 : cb71bf88 r2 : 00000006 r1 : 000afb98 r0 : cb61d600
[ 56.239276] Flags: Nzcv IRQs on FIQs on Mode SVC_32 ISA ARM Segment user
[ 56.239685] Control: 10c5387d Table: 6b624059 DAC: 00000015
[ 56.240019] Process sh (pid: 98, stack limit = 0xcb71a220)
```
- Next, take a look at the back trace, but we merely find much information merely that `mbx_write` is called from the virtual filesystem code
```sh
[ 56.240363] Stack: (0xcb71bef8 to 0xcb71c000)
[ 56.240745] bee0: cb71bf88 cb61d600
[ 56.241331] bf00: 00000006 c0307154 00000000 c020a308 cb619d88 00000301 00000000 00000042
[ 56.241775] bf20: 00000000 cb61d608 cb709c80 cb709c78 cb71bf60 c0250a54 00000000 cb709ee0
[ 56.242190] bf40: 00000003 bef4f658 00000000 cb61d600 cb61d600 00000006 000afb98 cb71bf88
[ 56.242605] bf60: c02107c4 c030794c 00000000 00000000 cb61d600 cb61d600 00000006 000afb98
[ 56.243025] bf80: c02107c4 c0308174 00000000 00000000 00000000 000ada10 00000001 000afb98
[ 56.243493] bfa0: 00000004 c0210640 000ada10 00000001 00000001 000afb98 00000006 00000000
[ 56.243952] bfc0: 000ada10 00000001 000afb98 00000004 00000001 00000020 000ae274 00000000
[ 56.244420] bfe0: 00000000 bef4f49c 0000fcdc b6f1aedc 600f0010
00000001 00000000 00000000
[ 56.245653] [<bf0000a0>] (mbx_write [mbx]) from [<c0307154>] (__vfs_write+0x20/0xd8)
[ 56.246368] [<c0307154>] (__vfs_write) from [<c030794c>](vfs_write+0x90/0x164)
[ 56.246843] [<c030794c>] (vfs_write) from [<c0308174>] (SyS_write+0x44/0x9c)[ 56.247265] [<c0308174>] (SyS_write) from [<c0210640>] (ret_fast_syscall+0x0/0x3c)
[ 56.247737] Code: e5904090 e3520b01 23a02b01 e1a05002 (e5842400)
[ 56.248372] ---[ end trace 999c378e4df13d74 ]---
```
- Then, we can use the `objdump -S` to know the actual code at that offset in that function
	- This show the instruction where it stopped `m->mbx_len = length` and it look like the variable `m` is NULL at that time.
```sh
$ arm-poky-linux-gnueabi-objdump -S mbx.ko
static ssize_t mbx_write(struct file *file,const char *buffer, size_t length, loff_t * offset){ 8c: e92d4038 push {r3, r4, r5, lr} struct mbx_data *m = (struct mbx_data *)file->private_data; 90: e5904090 ldr r4, [r0,#144] ; 0x90 94: e3520b01 cmp r2, #1024 ; 0x400 98: 23a02b01 movcs r2, #1024 ; 0x400 if (length > MBX_LEN) length = MBX_LEN; m->mbx_len = length; 9c: e1a05002 mov
r5, r2 a0: e5842400 str r2, [r4, #1024] ; 0x400
```
#### b. Preserving the oops
- Decoding an oops is only possible if we can capture it in the first place, but if the system crashes during boot before console is enabled, or after a suspend, we won't see it.
	- There are mechanism to log kernel oops and messages to an [[MTD]] partition or to persistent memory, but there are also other techniques that works.
- So long as the contents of memory are not corrupted during a reset (usually they are not), we can reboot into the [[Bootloader]] and use it to display memory
	- First, we need to know the location of the [[Linux/Embedded/Kernel/Kernel|Kernel]] log buffer `grep __log_buf System.mapc0f72428 b __log_buf`
	- Then, we can map that [[Linux/Embedded/Kernel/Kernel|Kernel]] logical address into a physical address that [[U-Boot]] can understand, by subtracting `PAGE_OFFSET` and adding physical start of RAM such as `c0f72428 – 0xc0000000 + 0x80000000 = 80f72428` on [[BeagleBone]].
	- Finally, we may use the [[U-Boot]] `md` command to show the log
	```sh
	U-Boot# md 80f7242880f72428: 00000000 00000000 00210034
	c6000000 ........4.!.....80f72438: 746f6f42 20676e69 756e694c
	6e6f2078 Booting Linux on80f72448: 79687020 61636973 5043206c
	78302055 physical CPU 0x80f72458: 00000030 00000000 00000000 00730084
	0.............s.80f72468: a6000000 756e694c 65762078 6f697372 ....
	Linux versio80f72478: 2e34206e 30312e31 68632820 40736972 n 4.1.10
	(chris@80f72488: 6c697562 29726564 63672820 65762063 builder)
	(gcc ve80f72498: 6f697372 2e34206e 20312e39 6f726328 rsion 4.9.1
	(cro80f724a8: 6f747373 4e2d6c6f 2e312047 302e3032 sstool-NG
	1.20.080f724b8: 20292029 53203123 5720504d 4f206465 ) ) #1 SMP Wed
	O80f724c8: 32207463 37312038 3a31353a 47203335 ct 28 17:51:53 G
	```