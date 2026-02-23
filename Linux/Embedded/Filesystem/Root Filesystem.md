## I. Overview
![[Pasted image 20250910213636.png]]
- In the early day of [[Linux]], **Roll your own** is the only way to create a [[Root Filesystem]], and it is still applicable in case of limited amount of RAM or storages.
- Nowadays, most of the [[Root Filesystem]] is created using build system such as [[Buildroot]] or [[Yocto]]
- In the early phase of the user-space, [[Linux/Embedded/Kernel/Kernel|Kernel]] will get a [[Root Filesystem]], either as a [[Ramdisk]], passed as a pointer from the [[Bootloader]] via the `bootz/bootm` [[CLI]], or by mounting the block device given on the [[Linux/Embedded/Kernel/Kernel|Kernel]] [[CLI]] via `bootargs` by the `root=` parameter.
	- Once it has the [[Root Filesystem]], the [[Linux/Embedded/Kernel/Kernel|Kernel]] will execute the `/init` program.
- To make a useful user space, we need at least these components
	- `init`: The program that starts everything off, usually by running a series of [[Shell Script]].
	- [[Shell]]: the program that provides the command prompt to run the `init` program above.
	- `daemons`: server programs, started by `init`.
	- `libraries`: normally, the programs above are linked with shared libraries, which must be present in the [[Root Filesystem]]
	- `configuration files`: used for configuration of `init` and other daemons stored in a series of ASCII text files, in the `/etc` directory.
	- `device nodes`: the special file that give access to various [[Device Driver]]s.
	- `/proc & /sys`: 2 pseudo filesystems that represent [[Linux/Embedded/Kernel/Kernel|Kernel]] data structures as a hierarchy of directories and files, in which many programs and library functions read these files.
	- [[Kernel Module]]: in `/lib/modules/[kernel version]`.
## II. Directory layout
- Indeed, [[Linux]] does not care about the layout of files and directories beyond the existence of the program named by `init=` or `rdinit=`, so we are free to put things wherever we like.
- But many programs would expect certain files to be in certain places, and it helps developers if devices use a similar layout, in which the basic layout of a [[Linux]] system is defined in the **Filesystem Hierarchy Standard** ([[FHS]]), which covers all implementation of [[Linux]] from smallest to largest.
	- `/bin`: program essential for all users
	- `/dev`: device nodes and other special files (e.g. `/dev/ttyusb0` for USB serial device)
	- `/etc`: system configuration files
	- `/lib`: shared libraries, making up the C library
	- `/proc`: the [[proc]] filesystem
	- `/sbin`: program essential for system administrator
	- `/sys`: the [[sysfs]] filesystem
	- `/tmp`: a place to put temporary or volatile files
	- `/usr`: as the minimum, it should contains the `/usr/bin, /usr/lib, /usr/sbin`, which contains additional program, libraries and [[Kernel Module]]
	- `/var`: a hierarchy of files and directories that can be modified during runtime, for example, **log messages**, some of which must be retained after reboot.
- The main difference between `/bin` and `/sbin` is that `/sbin` need not to be included in the search paths for **non-root users**.
- The significance of `/usr` is that it may be in a separate partition from the [[Root Filesystem]] so it cannot contain anything that needed to boot the system up.
## II. File permission
![[Pasted image 20250910221716.png]]
- Every running program belongs to a user and 1 or more groups.
	- The user is identified by the 32-bit user ID [[UID]], the mapping between [[UID]] and user name is in `/etc/passwd`.
	- The group is identified by the group ID [[GID]], the group information is kept in `/etc/group`.
	- A root user has the `UID=0` and `GID=0`, and it can bypass most permission checks and can access all the resources in the system, as **the security in [[Linux]]-based system is mainly about restricting access to the root account**.
- Thus, for security and stability reasons, it is critical to pay attention to the ownership and permissions the files that will be placed on the target device of an embedded systems, **by restricting sensitive resources to be accessible only by the root user and to runs as many of the program using non-root user so that, if they are compromised by an outside attack, they offer as few system resources to the attacker as possible**.
- There is a problem with the staging directory (created already on the host device before being transferred to the target system), since it will be owned by its creator, but when we install it on the device, they should belong to the specific owners and groups, mostly by the root user, and we can fix this by
```sh
$ cd ~/rootfs
$ sudo chown -R root:root *
```
## IV. Programs of root filesystem
### 1. Init
- `init` is the first program to be run and has the `PID=1`.
- It runs as the root user and has maximum access to system resources.
- Normally, it runs [[Shell Script]]s that will start `daemons` of server programs, which can be run via setting up the `/etc/inittab` file
```sh
# Example of running syslogd with respawn (automatically restart when program is terminated)
::respawn:syslogd -n
```
### 2. Shell
- Refer to [[Shell]] for more information
### 3. Utilities
- Since the [[Shell]] needs utility programs that the [[Unix]] [[CLI]] is based on, which may be up to 50 utilities on modern [[Linux]] system, it causes 2 problems
	- Tracking down the source code and perform [[Cross-compilation]]
	- The size of these programs would take up to tens of megabytes, which was a real problem in the early days of embedded [[Linux]].
### 4. BusyBox
- For more information, refer to [[BusyBox]].
## V. Libraries for Root Filesystem
### 1. Copy lib to the staging directory
- Programs can be linked with libraries in static or dynamic way, but with the huge number of programs in modern system nowadays, **shared libraries** always need to be copy to the **staging directory**. But this arise another problem
    - **Which libraries should we copy to the staging directory?**
        - An easiest option is to copy all of them, as if we aim to create a platform to be used by others for a range of applications. However, a full **gibc** is quite large which can take of up to **33MiB** in case built by [[crosstool-NG]]
        - Another option is to cherry pick only necessary libraries, by using the `readefl`
           ```sh
       $ cd ~/rootfs
       $ arm-cortex_a8-linux-gnueabihf-readelf -a bin/busybox | grep "program 
       interpreter"
       [Requesting program interpreter: /lib/ld-linux-armhf.so.3]

       $ arm-cortex_a8-linux-gnueabihf-readelf -a bin/busybox | grep "Shared 
       library"
       0x00000001 (NEEDED) Shared library: [libm.so.6]
       0x00000001 (NEEDED) Shared library: [libc.so.6]
       ```
            - Now, all we need to do is finding these file in the [[Toolchain]]'s `sysroot` and copy them all to the **staging directory**
	        ```sh
		# Finding the toolchain sysroot
		$ export SYSROOT=`arm-cortex_a8-linux-gnueabihf-gcc -printsysroot`
            ```
            - Take a look at the `/lib/ld-linux-armhf.so.3`, we can see that it is a [[Symbolic Link]], thus we need to copy both the [[Symbolic Link]], as well as the source file of that link to the staging directory
        ```sh
		$ ls -l $SYSROOT/lib/ld-linux-armhf.so.3
		[...]/sysroot/lib/ld-linux-armhf.so.3 -> ld-2.19.so
		# Copy to the staging directory
		$ cd ~/rootfs
		$ cp -a $SYSROOT/lib/ld-linux-armhf.so.3 lib
		$ cp -a $SYSROOT/lib/ld-2.19.so lib
        ```
### 2. Reducing lib size
- Since libraries and programs are often compiled with a symbol table information built in, use for debugging purpose (`-g`), and we seldom need these on the target, we may strip them away to reduce the size of the libraries and the program before moving them onto our target system
```sh
# Lib before strip
$ file rootfs/lib/libc-2.19.so
rootfs/lib/libc-2.19.so: ELF 32-bit LSB shared object, ARM, version 1 (SYSV), dynamically linked (uses shared libs), for GNU/Linux 3.15.4, not stripped
$ ls -og rootfs/lib/libc-2.19.so
-rwxrwxr-x 1 1547371 Feb 5 10:18 rootfs/lib/libc-2.19.so

# Strip the symbol table
$ arm-cortex_a8-linux-gnueabi-strip rootfs/lib/libc-2.19.so

# Lib size reduce after strip
$ file rootfs/lib/libc-2.19.so
rootfs/lib/libc-2.19.so: ELF 32-bit LSB shared object, ARM, version 1 (SYSV), dynamically linked (uses shared libs), for GNU/Linux 3.15.4, stripped
$ ls -l rootfs/lib/libc-2.19.so
-rwxrwxr-x 1 chris chris 1226024 Feb 5 10:19 rootfs/lib/libc-2.19.so
```
## VI. Device node
- Refer to [[Device Node]] for more information.
- We only need 2 [[Device Node]]s to be able to boot with [[BusyBox]], `console` and `null`
    - `console` need to be accessible by root, the owner of the [[Device Node]], to the access permission is `600`
    - `null` should be readable and writeable by everyone, which implies the permission of `666`
        ```sh
	$ cd ~/rootfs
	$ sudo mknod -m 666 dev/null c 1 3
	$ sudo mknod -m 600 dev/console c 5 1
	$ ls -l dev
	total 0
	crw------- 1 root root 5, 1 Oct 28 11:37 console
	crw-rw-rw- 1 root root 1, 3 Oct 28 11:37 null
        ```
## VII. proc and sysfs
- Refer to [[proc and sysfs]] for more information.
## VIII. Transferring root filesystem to the target
- After having created the skeleton of our [[Root Filesystem]] in our staging directory, the next task is to transfer that structure into the target system, using 1 of the 3 following mechanisms
    - [[Ramdisk]]: a filesystem image loaded into RAM by the [[Bootloader]], which is easy to create and having no dependencies on mass storage drivers.
    - **Disk image**: a copy of the [[Root Filesystem]] formatted and ready to be loaded onto a mass storage device on the target (e.g. an image in `ext4` format ready to be copied onto an [[microSD]] card), which **is the most common option**.
  ```sh
	  # Generate the filesystem image in ext2 format with device table
	  $ genext2fs -b 4096 -d rootfs -D device-table.txt -U rootfs.ext2
	  
	  # Putting the root filesystem onto the SD card
	  $ sudo dd if=rootfs.ext2 of=/dev/mmcblk0p2
	  
	  # Set root attribute of the kernel CLI
	  setenv bootargs console=ttyO0,115200 root=/dev/mmcblk0p2
    ```
    - **[[Network filesystem]]**: the staging directory can be exported to the network via an [[NFS]] server and mounted by target at the boot time, which **is often done during the development phase** in preference to repeated cycles of creating a **disk image** and reloading it onto the mass storage device, which is a slow process.
## IX. Init account configuration
- It is not a good practice to run all programs as root since if one is compromised by an outside attack, then a whole system will be at risk and a misbehaving program can do more damage if it is running as root.
	=> It is preferable to create unprivileged user accounts and use them when full **root** privileged is not necessary.
-  Normally, user configurations are stored in in `/etc/passwd`, with one line per user, with 7 fields for information separated by colons
	- The login name
	- A hash code used to verify the password, usually an `x` indicates that the actual password is stored in `/etc/shadow`
	- [[UID]]
	- [[GID]]
	- A blank field
	- The user's home directory
	- The [[Shell]] this user will use (optional)
```sh
root:x:0:0:root:/root:/bin/sh
# /bin/false implies that this account can not be loged on
daemon:x:1:1:daemon:/usr/sbin:/bin/false
```
- Since various programs have to read `/etc/passwd` to be able to look up [[UID]]s and names, it has to be world-reachable, thus it is not a good practice to store even the **hash** value of the password, since it can be cracked by some programs.
	- The actual **hash** value of the password, will be actually stored in the `/etc.shadow`, which is only accessible by **root** (permission of `600`), and the **hash** value should be generated by modern hash functions such as [[PBKDF2]] to avoid tracing back of the actual password.
- The normal password can be generated by using the [[CLI]] `mkpasswd` or by running the `passwd` [[CLI]] on the target and copy and paste the hash field from `/etc/shadow` on the target into the default shadow file in the staging directory.
