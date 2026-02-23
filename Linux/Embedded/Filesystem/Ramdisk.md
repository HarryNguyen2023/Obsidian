## I. Overview
- A [[Linux]] boot [[Ramdisk]], is an initial RAM filesystem or `initramfs`, is a compressed `cpio` archive, which is an old [[Unix]] archive format, similar to [[TAR]] and [[ZIP]] but easier to decode and so requiring less code in the [[Linux/Embedded/Kernel/Kernel|Kernel]].
- In order to support [[Ramdisk]], we need to configure [[Kernel]] with `CONFIG_BLK_DEV_INITRD=y`, to support `initramfs`.
- The [[Ramdisk]] can be used as the main [[Root Filesystem]] on small embedded devices, but it is more conventionally used in 2 cases
	- The early user-space in mainstream [[Linux]] distribution during the when the [[Linux/Embedded/Kernel/Kernel|Kernel]] has just been loaded into RAM.
	- Fall-back maintenance mode when the main [[Root Filesystem]] needs updating.
## II. Creation of the ramdisk
- There are 3 different ways to create a boot [[Ramdisk]]
	- A standalone [[Ramdisk]].
	- A `cpio` archive embedded in the [[Linux/Embedded/Kernel/Kernel|Kernel]] image.
	- A device table which the [[Linux/Embedded/Kernel/Kernel|Kernel]] build system processes as part of the build.
### 1. Standalone ramdisk
- In order to create the archive, compress it and adds a [[U-Boot]] header ready for loading onto the target device
```sh
$ cd ~/rootfs
$ find . | cpio -H newc -ov --owner root:root > ../initramfs.cpio
$ cd ..
$ gzip initramfs.cpio
$ mkimage -A arm -O linux -T ramdisk -d initramfs.cpio.gz uRamdisk
```
- The final size of the `uRamdisk` is $~2.9MiB$, with not [[Kernel Module]], add to that is the $4.4MiB$ of the [[Linux/Embedded/Kernel/Kernel|Kernel]] `zImage` and $440KiB$ for [[U-Boot]] and this give a total of $7.7MiB$ of storage needed to boot this board. Thu, if size is the problem, we can
	- Make the [[Linux/Embedded/Kernel/Kernel|Kernel]] smaller by leaving our drivers and functions we don't need.
	- Make [[BusyBox]] smaller by leaving out utilities we don't need.
	- Use `uClibc` or `musl libc` in place of `glibc`.
	- Compile [[BusyBox]] statically.
- The booting of the standalone [[Ramdisk]] includes 2 steps
	- Run a [[Shell]] on the console so that we can interact with the device, by adding `rdinit=/bin/sh` in the [[Linux/Embedded/Kernel/Kernel|Kernel]] [[CLI]] passed by the [[Bootloader]]
	- Load the [[Ramdisk]] by specifying it into the `bootz` command of [[U-Boot]]
		```sh
		# QEMU booting
		$ cd ~/rootfs 
		$ QEMU_AUDIO_DRV=none \
		qemu-system-arm -m 256M -nographic -M vexpress-a9 -kernel zImage -append "console=ttyAMA0 rdinit=/bin/sh" -dtb vexpress-v2p-ca9.dtb -initrd initramfs.cpio.gz
		
		# BeagleBone Black
		$ fatload mmc 0:1 0x80200000 zImage
		$ fatload mmc 0:1 0x80f00000 am335x-boneblack.dtb
		$ fatload mmc 0:1 0x80f00000 am335x-boneblack.dtb
		$ setenv bootargs console=ttyO0,115200 rdinit=/bin/sh
		$ bootz 0x80200000 0x81000000 0x80f00000
		```
### 2. Building a ramdisk cpio into the kernel image
- In some case such as if the [[Bootloader]] can not handle a [[Ramdisk]] `.cpio` file, we should build the [[Ramdisk]] into the [[Kernel]] image, by
	- Set `CONFIG_INITRAMFS_SOURCE` to the full path of the `cpio` archive we created earlier
	- Then build the [[Linux/Embedded/Kernel/Kernel|Kernel]].
	- When loading the [[Linux/Embedded/Kernel/Kernel|Kernel]] into RAM using [[Bootloader]], we don't need to specify the location of the [[Ramdisk]] filesystem in the `bootz` [[CLI]]
### 3. Using device table
- Another way to build [[Ramdisk]] into the [[Linux/Embedded/Kernel/Kernel|Kernel]] image is by using the **device table**, which is a text file which lists the files, directories, [[Device Node]]s, and links that go into the archive, to generate the `cpio` archive.
- Another overwhelming advantage is that we can create entries in the `cpio` file that are owned by root, or any other UID, without having the root privileged ourselves.