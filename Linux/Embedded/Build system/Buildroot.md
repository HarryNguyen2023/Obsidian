## I. Overview
- The [[Buildroot]] is one of the first build system, which begins as the part of the **uClinux** and **uClibc** projects as a way of generating a small [[Root Filesystem]] for testing on embedded systems.
- Since 2009, it has been developed rapidly, adding support for **glibc**-based [[Toolchain]]s and the ability to build a [[Bootloader]] and a [[Linux/Embedded/Kernel/Kernel|Kernel]]
- [[Buildroot]] is also the foundation of another very popular build system [[OpenWrt]], which forked from [[Buildroot]] in 2004.
## II. Stable release
- The [[Buildroot]] developers produce stable releases 4 times a year, in Feb, May, August, and November, then they are marked by [[Git]]  tags of the form `<year>.02/05/08/11`.
- When we start the embedded project, we should you the closest stable release, but they are seldom updated after release.
- To get security fixes and other bug fixes we have to either continually update to the next stable release available or backport the fixes into our current version.
## III. Operation
### 1. Installation
- We can install [[Buildroot]] by cloning the repository or downloading an archive
```sh
$ git clone git://git.buildroot.net/buildroot
$ cd buildroot
$ git checkout 2015.08.1
```
### 2. Configuration
- [[Buildroot]] uses the same [[Kconfig]] and [[Kbuild]] mechanism as the [[Linux/Embedded/Kernel/Kernel|Kernel]], so that we can directly configure it from scratch using [[Menuconfig]], or we can choose 1 of the 90 default configurations for various development boards and the [[QEMU]] emulator which we can find stored in the directory `/config`.
```sh
# For QEMU
$ cd buildroot
$ make qemu_arm_versatile_defconfig
$ make
```
- The result of the build process is 2 new directories
	- `dl/`: archive of the upstream downloaded projects that [[Buildroot]] has built.
	- `output/`: contains the intermediate and final compiled resources, which contains
		- `build/`: the build directory for each component.
		- `images/`: the result of the build process, depending on our configuration, we may find here a [[Bootloader]], a [[Linux/Embedded/Kernel/Kernel|Kernel]] image and one or more [[Root Filesystem]] images.
		- `staging/`: the [[Symbolic Link]] to the `sysroot` of the [[Toolchain]].
		- `target/`: the staging area of the [[Root Filesystem]], note that we cannot use this as a [[Root Filesystem]], as it stands, because the file ownership and permission are not set correctly.
			- [[Buildroot]] also use **device table** to set ownership and permission when the [[Root Filesystem]] image is created.
### 3. Run
- Assuming that we have already installed the `qemu-system-arm` as described above, we can run it using the [[CLI]]
```sh
$ qemu-system-arm -M vexpress-a9 -m 256 \
-kernel output/images/zImage \
-dtb output/images/vexpress-v2p-ca9.dtb \
-drive file=output/images/rootfs.ext2,if=sd \
-append "console=ttyAMA0,115200 root=/dev/mmcblk0" \
-serial stdio -net nic,model=lan9118 -net user
```
- Then, we will see that [[QEMU]] launches a black window in addition to the one with the [[Linux/Embedded/Kernel/Kernel|Kernel]] boot messages, to display the graphic frame buffer of the target, but since the target never writes to the `framebuffer`, so it appears black.
## IV. Creating a custom [[BSP]]
### 1. Default configuration
- Continue the customization for our `ViGa` board, using the same version of [[U-Boot]] and [[Linux]] [[Linux/Embedded/Kernel/Kernel|Kernel]], the recommended places to store our changes are
	- `board/<organization>/<device>`: contains any patches, binary blobs, extra build steps, configuration files for [[Linux]] [[Linux/Embedded/Kernel/Kernel|Kernel]], [[U-Boot]] and other components.
	- `configs/<device>_defconfig`: contains the default configuration of the board.
	- `packages/<organization>/<package_name>`: contains any additional packages for this board.
- Since we can use the [[BeagleBone]] configuration files as the base
```sh
$ make clean # Always do a clean when changing target
$ make beaglebone_defconfig

$ mkdir -p board/melp/viga 
```
- Then we need to configure [[U-Boot]] using [[Menuconfig]], by
	- Copying the patch file into `board/melp/viga`
	- Set [[U-Boot]] version
	- Set the patch directory to `board/melp/viga`
	- Set the board name to `viga`
	![[Pasted image 20250921213005.png]]
- Next, we configure the [[Linux]] [[Linux/Embedded/Kernel/Kernel|Kernel]]
	- Copying the new [[Device Tree]] for our `viga` board to `board/melp/viga`
	- Set the version for [[Linux/Embedded/Kernel/Kernel|Kernel]]
	- Set the [[Device Tree]] source file
	![[Pasted image 20250921213146.png]]
- The final step is build the system for our `viga` board
```sh
$ make savedefconfig BR2_DEFCONFIG=configs/viga_deconfig
```
### 2. Adding our own code
- There are 2 options to add our own code into the build system
	- Build the add-on code separately, and roll the final binary into the final build as an **overlay**.
	- Create a [[Buildroot]] package that can be selected from the menu and build like any other.
#### a. Overlay
- An **overlay** is simply a directory structure that is copied over the top of the [[Buildroot]] filesystem at a late stage in the build process, which contains
	- Executables
	- Libraries
	- Anything else we want to include
- Note the the pre-compiled code must be compatible with the libraries deployed at runtime, so that it must be compile using the same [[Toolchain]] to [[Buildroot]], which is
```sh
$ PATH=<path_to_buildroot>/output/host/usr/bin:$PATH
```
- The **overlay** directory is set by `BR2_ROOTFS_OVERLAY`, which contains a list of directories separated by spaces, which we should overlay on the [[Buildroot]] [[Root Filesystem]].
	- We can configure it using the [[Menuconfig]], with the option `System configuration | Root filesystem overlay directories`.
- For example, if we want to add the `loveminhchau` program to the `bin` directory, and a script to start it at boot time, we should create an overlay directory with the following contains
```
board/melp/viga/overlay
|- bin
|  |- loveminhchau
|- etc
   |- init.d
      |- scrip_loveminhchau
```
- Then we should add the `board/melp/viga/overlay` to the overlay options, which
	- The skeleton of the [[Root Filesystem]] is controlled by the `system/skeleton` directory
	- The permission are set in the `device_table_dev.txt|device_table.txt`
#### b. Adding a package
- [[Buildroot]] packages are stored in the `packages/` directory, over 1000 of them, each in its own subdirectory, each of which must contains at least 2 files
	- `Config.in`: contains the snippet of [[Kconfig]] code required to make the package visible in the [[Menuconfig]]
	- [[Makefile]]: name `<package_name>.mk`, notice that the package does not contain the code itself, but the instructions to get the code by downloading a tarball, doing a [[Git]] pull and so on.
- Suppose we want to add the package name `loveminhchau`, we should follow the next steps
	- Create a `Config.in` file
	```sh
	config BR2_PACKAGE_LOVEMINHCHAU
	bool "loveminhchau"
	help
		A friendly program that prints Love Minhchau! every 1s
	```
	 - Next, link the package into the **Target Packages** menu by creating a new sub-menu containing only our packages
	```sh
	menu "My programs"
		source "package/loveminhchau/Config.in"
	endmenu
	```
	- Then, create a [[Makefile]], `package/loveminhchau/loveminhchau.mk` to supply the data needed by [[Buildroot]], notice that the [[Makefile]] must be written in the format expected by [[Buildroot]] and contains directives that allow [[Buildroot]] to download, configure, compile and install the program.
	```makefile
	LOVEMINHCHAU_VERSION:= 1.0.0
	LOVEMINHCHAU_SITE:= /home/harry/MELP/loveminhchau/
	LOVEMINHCHAU_SITE_METHOD:=local
	LOVEMINHCHAU_INSTALL_TARGET:=YES
	
	define LOVEMINHCHAU_BUILD_CMDS
		$(MAKE) CC="$(TARGET_CC)" LD="$(TARGET_LD)" -C $(@D) all
	endef
	
	define LOVEMINHCHAU_INSTALL_TARGET_CMDS
		$(INSTALL) -D -m 0755 $(@D)/loveminhchau $(TARGET_DIR)/bin
	endef
	
	$(eval $(generic-package))
	```
	- The location of the code is hard-coded to the local path name, but in realistic, we should get the code from the source code system or from a central server.
	- We can also check the [[License]] of the system using
	```sh
	$ make legal-info
	```