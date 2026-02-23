## I. Overview
- [[BusyBox]], at the beginnings, was instigated in 1996 for the [[Debian]] installer so that it could boot [[Linux]] from a 1,44 MB floppy disk, and has nothing to do with the embedded [[Linux]].
- Coincidentally, that was also the size of the storage on contemporary devices and so the embedded [[Linux]] community quicky take advantage.
- [[BusyBox]] was written to perform the essential functions of those essential [[Linux]] utilities, using the `80:20` rule
	- The most useful 80% of a program is implemented in 20% of the code.
- On different systems, [[BusyBox]] contains different list of utility programs.
## II. Operation
- The [[BusyBox]] combines all the utility programs together into a small executable, making it easy to share code between them.
- [[BusyBox]] is a collection of applets, each of which will export its main function in the form of `[applet]_main`
	- For example, the `cat` [[CLI]] is implemented in `coreutils/cat.c` and will export the `cat_main` function for [[BusyBox]].
- The main function of [[BusyBox]] itself is dispatching the call to the correct applet based on the [[CLI]] arguments.
- Thus, to rad a file, we can launch [[BusyBox]] with the name of the applet we want to run, followed by any arguments the applet expect
```sh
$ busybox cat my_file.txt
```
- However, running [[BusyBox]] in this way is rather clumsy, so it is better to create a symbolic link from `/bin/cat` to `/bin/busybox`, so that when we type `cat` at the command prompt, `busybox` is the program that is actually run, by
	- Check the command tail passed in `argv[0]`.
	- Extract the application name (e.g. `cat)
	- Do table look-up to match `cat` with `cat_main` function
```sh
$ ls -l bin/cat bin/busybox
-rwxr-xr-x 1 chris chris 892868 Feb 2 11:01 bin/busybox
lrwxrwxrwx 1 chris chris 7 Feb 2 11:01 bin/cat -> busybox
```
## III. Building BusyBox
- [[BusyBox]] uses the same [[Kconfig]] and [[Kbuild]] as the [[Linux/Embedded/Kernel/Kernel|Kernel]], so [[Cross-compilation]] is straightforward.
```sh
# Download BusyBox
$ git clone git://busybox.net/busybox.git
$ cd busybox
$ git checkout 1_24_

# Configure BusyBox with default configuration
$ make distclean
$ make defconfig

# Run menuconfig
$ make ARCH=arm menuconfig
# set the install path in Busybox Settings | Installation Options (CONFIG_PREFIX) to point to the staging directory

# Do cross-compile
$ make -j 4 ARCH=arm CROSS_COMPILE=arm-cortex_a8-linux-gnueabihf

# Install BusyBox by copying the binary to the directory configured in CONFIG_PREFIX and create symbolic links to it
$ make install
```
## IV. BusyBox init program
- Running a [[Shell]], or even a [[Shell Script]], at boot time is fine for simple cases, but really we need something more flexible.
- The `init` program in [[BusyBox]] starts by reading the configuration file `/etc/inittab` (a default file will be provided by [[BusyBox]] is none exists in our [[Root Filesystem]]), for example
```sh
# Run the shell script named rcS
::sysinit:/etc/init.d/rcS
# Print the msg *Please press Enter to activate this console* and start the shell when user presses Enter
::askfirst:-/bin/ash
```
- The advantage of running a [[Shell]] like this is that it enables job control, that we can terminate the program using `Ctrl+C`.
- The file `/etc/init.d/rcS` is the place to put initialization commands that need to be performed at boot, such as mounting [[proc and sysfs]].
```sh
#!/bin/sh
mount -t proc proc /proc
mount -t sysfs sysfs /sys
```
- We also need to provide execution permission for the [[Shell Script]], `chmod +x /etc/init.d/rcS`
- We also need to to provide the `init` [[CLI]] to the [[Linux/Embedded/Kernel/Kernel|Kernel]], that imply the `init` program will be run, and in the following scenario is with the [[Ramdisk]] filesystem.
```sh
# QEMU
-append "console=ttyAMA0 rdinit=/sbin/init"

# BeagleBone Black
setenv bootargs console=ttyO0,115200 rdinit=/sbin/init
```