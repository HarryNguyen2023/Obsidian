## I. Overview
- [[Yocto]] is a much more complex [[Build System]] then [[Buildroot]], which can build [[Toolchain]], [[Bootloader]], [[Linux/Embedded/Kernel/Kernel|Kernel]] and [[Root Filesystem]], as well as generating a whole [[Linux]] distribution for us, with binary packages that can be installed at runtime.
- [[Yocto]] is primarily a group of recipes, similar to [[Buildroot]] packages, but written using a combination of [[Python]] and [[Shell Script]], and a task scheduler called [[Bitbake]] that produces whatever we have configured, from the recipes
### 1. History
- The [[Yocto]] Project originated from the **OpenEmbedded**, which aims to port [[Linux]] to various hand-held computers, but quickly expanded to encompass other embedded boards.
- It names mean the `SI` prefix of $10^{-24}$ or the [[Linux]] distribution can be very small to fit on embedded system.
- The [[OpenEmbedded]] project set out to create a set of binary packages using the compact `.ipk` (**Itsy Package**) format, which could then be combined in various ways to create a target system and be installed in the target at runtime.
	- It can be achieved by creating recipes for each piece of software and using [[Bitbake]] as the task scheduler.
	- By supplying the correct metadata, we can create an entire [[Linux]] distribution from our own specification.
- The [[Yocto]] project is actually a collection of several components
	- [[Poky]]: the default configuration and reference environment.
	- **oe-core**: the core metadata, which is shared with [[OpenEmbedded]]
	- [[Bitbake]]: the task scheduler, which is also shared with [[OpenEmbedded]]
	- **Documentation**: user manuals and developer's guide for each component
	- **Hob**: a GUI to [[OpenEmbedded]] and [[Bitbake]]
	- **Toaster**: a web-based interface for [[OpenEmbedded]] and [[Bitbake]]
	- **ADT Eclipse**: a plug-in for Eclipse that makes it easier to build projects using [[Yocto]] [[SDK]]
- The [[Yocto]] Project provides a stable base which can be used as it is or which can be extended using **meta layers**. Many [[SoC]] vendors provide [[BSP]] for their devices in this way, and meta layers can also be used to create extended, or just different build systems.
### 2. Stable releases
- Usually, there is a release of the [[Yocto]] Project every 6 months, in April and October.
- The stable releases are supported with security and critical bug fixes for the current release cycle and the next cycle, that is approximately 12 months after the release.
	- No [[Toolchain]] or [[Linux/Embedded/Kernel/Kernel|Kernel]] version changes are allowed for these updates.
## II. Operation
### 1. Installation
- To get the copy of the [[Yocto]] Project, we can either clone the repository, with the right to select the code name of the branch of the desired stable release, using `git clone -b fido git://git.yoctoproject.org/poky.git`, or downloading the compressed file from it official website.
### 2. Configuration
- Here, we will make the example for [[QEMU]] [[ARM]] emulator.
- First, we source the script to set up the environment
	- Which will create the working directory named `build`, and makes it the current directory.
	- All of the configuration, intermediate, and deployable files will be put in this directory.
	- **We must `source` this script every time we want to work on this project**.
```sh
cd poky
source oe-init-build-env
```
- Initially, the `build` directory contains only 1 subdirectory name `conf`, which contains the configuration files for this project.
	- `local.conf`: contains a specification of the device we are going to build and the build environment.
	- `bblayers.conf`: contains a list of directories that contain the layers, we are going to use.
	- `templateconf.cfg`: contains the name of a directory, which contains various `conf` files. By default, it points to `meta-yocto/conf`.
- For now, we just need to set the `MACHINE` variable in `local.conf` to `qemuarm` by removing the comment character at the start of this line `MACHINE ?= "qemuarm"`
### 3. Build
- To actually perform the build, we need to run `bitbake`, telling it which [[Root Filesystem]] image type, we want to create, in the common following choices
	- `core-image-minimal`: a small console-based system which is useful for tests and as the basis for custom images.
	- `core-image-minimal-initramfs`: similar to the above, but built as a `ramdisk`.
	- `core-image-x11`: a basic image with support for graphics through an X11 server and the `xterminal` terminal app.
	- `core-image-sato`: a full graphical system based on `Sato`, which is a mobile graphical environment built on X11, and GNOME. The image includes several apps including a terminal, an editor, and a file manager.
- By giving `BitBake` the final target, it will work backwards and build all the dependencies first, beginning with the [[Toolchain]]
```sh
bitbake core-image-minimal
```
- After the build finished, we may find several new directories in the build directory including `build/downloads`, which contains all the source downloaded for the build and `build/tmp`, which contains most of the build artifacts.
- In `tmp/`
	- `deploy/images/[machine name]`: contains the [[Bootloader]], the [[Linux/Embedded/Kernel/Kernel|Kernel]], and the [[Root Filesystem]].
	- `deploy/rpm`: contains the RPM packages that want to make up the images.
	- `deploy/licenses`: contains the license files extracted from each package.
### 4. Running
- When we build a [[QEMU]] target, an internal version of the [[QEMU]] is generated, which removes the need to install the [[QEMU]] package for your distribution and thus avoids version dependencies.
- To run the [[QEMU]] emulation, make sure that we have already `source oe-init-build-env` and then just type `runqemu qemuarm`.
## III. Layers
- The metadata for the [[Yocto]] Project is structured into layers, by convention, each with a name beginning with `meta`, in which the core layers of the [[Yocto]] Project are as follows
	- `meta`: the [[OpenEmbedded]] core.
	- `meta-yocto`: metadata specific to the [[Yocto]] Project, including the Poky distribution.
	- `meta-yocto-bsp`: contains the [[BSP]] for the references machines that the [[Yocto]] Project supports.
- By structuring the recipes and other configuration data in this way, it is very easy to extend the [[Yocto]] Project by adding new layers, in which additional layers are available from [[SoC]] manufacturers, the [[Yocto]] Project itself, and a wide range of people wishing to add value to the [[Yocto]] Project and the [[OpenEmbedded]], for example
	- `meta-angstrom`
	- `meta-qt5`
	- `meta-fsl-arm`
	- `meta-fsl-ppc`
	- `meta-intel`
	- `meta-ti`
- Adding a layer is actually copying the meta directory into a suitable location usually alongside the default meta layers, and adding it to `bblayers.conf`, and make sure that it is compatible with the version of the [[Yocto]] Project we are using.
	- Each layer has to have at least one configuration file, `conf/layer.conf`, and should have a `README` file and a license, and there is a handy helper script that does the basic for us +, which would create a layer named `meta-viga` with
		- A `conf/layer.conf`
		- An outline `README`
		- A MIT license in `COPYING.MIT`
	```sh
	cd poky
	scripts/yocto-layer create viga
	```
	 - The `conf.layer.conf` may look like this
	```sh
	# We have a conf and classes directory, add to BBPATH
	BBPATH .= ":${LAYERDIR}"

	# We have recipes-* directories, add to BBFILES
	BBFILES += "${LAYERDIR}/recipes-*/*/*.bb \
	${LAYERDIR}/recipes-*/*/*.bbappend"

	BBFILE_COLLECTIONS   += "viga"
	BBFILE_PATTERN_viga  = "^${LAYERDIR}/"
	BBFILE_PRIORITY_viga = "6"
	```
	- We can see that the recipes are found in the directories with names beginning `recipes-` and have file names ending in `.bb` (for normal `BitBake` recipes), or `.bbappend` (for recipes that extend existing normal recipes by adding and overriding instructions).
	- **The layer priority is used if the same recipe appears in several layers, the one in the layer with the highest priority wins**.
- Next, we are about to build a new configuration, so it is best to begin by create a new build directory name `build-viga`
```sh
cd ~/poky
. oe-init-build-env build-viga
```
- And then we will need to add this layer to our build configuration in `conf/bblayers.conf`
```sh
LCONF_VERSION = "6"

BBPATH = "${TOPDIR}"
BBFILES ?= "" BBLAYERS ?= " \
/home/harry/poky/meta \
/home/harry/poky/meta-yocto \
/home/harry/poky/meta-yocto-bsp \
/home/harry/poky/meta-viga \
"

BBLAYERS_NON_REMOVABLE ?= " \
/home/harry/poky/meta \
/home/harry/poky/meta-yocto \
"
```
- Now, at this point, it would be a good idea to run a build, using this empty layer, in which the final target will be the `Viga` board but, for now, build for a [[BeagleBone]] Black by removing the comment before `MACHINE ?= "beaglebone"` in `conf/layer.conf`. Then, build a small image using `bitbake core-image-minimal` as before.
## IV. BitBake and recipes
### 1. Files structure
- As well as recipes, [[Yocto]] layers may contain `BitBake` classes, configuration files for machines, distributions and more.
- `BitBake` processes metadata of several different types, including
	- `recipes`: files ending in `.bb`, which contains information about building a unit of software
		- How to get a copy of the source code
		- The dependencies on other components
		- How to build and install it.
	- `append`: files ended in `.bbappend`, which allows some details of a recipe to be overridden or extended, a `.bbappend` file simply appends its instructions to the end of the `.bb` file of the same root name.
	- `include`: files ended in `.inc`, which contains information that is common to several recipes, allowing information to be shared among them.
		- The files may be included using the `include` or `require` keywords.
		- The difference is that `require` produces an error of the file does not exist, whereas `include` does not.
	- `classes`: files ending in `.bbclass`, which contains common build information, for example how to build a [[Linux/Embedded/Kernel/Kernel|Kernel]], or how to build an `autotools` project.
		- The classes are inherited and extended in recipes and other classes using the `inherit` keyword.
		- The class `classes/base.bbclass` is implicitly inherited in every recipe.
	- `configuration`: files ended in `.conf`, which define various configurations variables that govern the project's build process.
### 2. Recipe
- A recipe is a collection of tasks written in a combination of `Python` and [[Shell]] code, whose names may be
	- `do_fetch`, `do_unpack`, `do_patch`, `do_configure`, `do_compile`, `do_install`, ...
- **The default task is `do_build`, so that we are running the build task for that recipe**.
- We can list the task available in a recipe by running `bitbake core-image-minimal`
	- `bitbake -c listtasks core-image-minimal`
- To get the code needed for recipe, we can use the `-c` option
	- `bitbake -c fetch busybox`
	- `bitbake -c fetchall core-image-minimal`
- The recipes files are usually named `<package-name>_version.bb`. They may have dependencies on other recipes, which would allow `BitBake` to work out all the subtasks that need to be executed to complete the top level job.
- As an example, to create a recipe for our `helloworld` program in `meta-viga`, we would create a directory structure like this
```sh
meta-viga/recipes-local/helloworld
|-- files
|    |--helloworld.c
|-- helloworld_1.0.bb
```
- The `recipe` is the `helloworld_1.0.bb` and the source is local to the recipe directory in the subdirectory files, which contains the following instructions
```sh
DESCRIPTION = "A friendly program that prints Hello World!"PRIORITY = "optional"
SECTION = "examples"

LICENSE = "GPLv2"
LIC_FILES_CHKSUM = "file://${COMMON_LICENSE_DIR}/GPL- 2.0;md5=801f80980d171dd6425610833a22dbe6"

SRC_URI = "file://helloworld.c"
S = "${WORKDIR}"

do_compile() {
	${CC} ${CFLAGS} -o helloworld helloworld.c
}

do_install() {
	install -d ${D}${bindir}
	install -m 0755 helloworld ${D}${bindir}
}
```
- The location of the source code is set by `SRC_URI:` in this case it will search directories files, `helloworld`, and `helloworld_1.0` in the `recipe` directory.
- The 2 only tasks that need to be defined here are `do_compile` and `do_install`, which compile the one source file simply and install it into the target [[Root Filesystem]]: `${D}` expands to the staging area of the target device and `${bindir}` to the default binary directory `/usr/bin`
### 3. License
- Every recipe has a [[License]], in which the file containing the text of the [[License]] and checksum is defined by `LIC_FILES_CHKSUM`.
- `BitBake` will terminate the build if the checksum does not match, indicating that the [[License]] has changed in some way. The [[License]] file may be part of the package or it may point to one of the standard license texts in `meta/files/common-licenses`
- By default, the commercial license are disallowed, but it is easy to enable them, as we need to specify the license in the recipe, as shown here
```
LICENSE_FKAGS = "commercial"
```
- To make sure that it compiles correctly, we can ask `BitBake` to build it `bitbake hellowrld`
	- If it goes well, we should see that it has created a working directory for it in `tmp/work/cortexa8hf-vfp-neon-poky-linux-gnueabi/helloworld/`
	- We should also see the `RPM` package for it in `tmp/deploy/rpm/cortexa8hf_vfp_neon/helloworld-1.0-r0.cortexa8hf_vfp_neon.rpm`
	- It is not part of the target image yet, though. The list of packages to be installed is held in a variable named `IMAGE_INSTALL`. We can append to the end of that list by adding this line to our `conf/local.conf`. **Note that there has to be a space between the first double quote and the first package name**.
	```sh
	IMAGE_INSTALL_append = " helloworld"
	```
	- Now that the package will be added to any image that we build `bitbake core-image-minimal`, and when look in `tmp/deploy/images/beaglebone/core-image-minimal-beaglebone. tar.bz2`, we may find `/usr/bin/helloworld` has been installed there.
## V. Customizing images
- We may want to add package to an image during development or tweak it in other ways, by simply append it to the list of the packages to be installed by adding a statement like this
	```sh
	IMAGE_INSTALL_append = " strace helloworld"
	```
- We can make more sweeping changes via `EXTRA_IMAGE_FEATURES`, here is a short list which should give us an idea of the features we can enable
	- `dbg-pkgs`: install debug symbol packages for all the packages installed in the image.
	- `debug_tweaks`: allow root logins without passwords and other changes that make development easier.
	- `package-management`: install package management tools and preserves the package manager database.
	- `read-only-rootfs`: make the [[Root Filesystem]] to be read-only
	- `x11`: install the `X` server.
## VI. Writing an image recipe
- The problem with making changes to `local.conf` is that they are local, so that if we want to create an image that is to be shared with other developers, or to be loaded onto a production system, then we should put the changes into an image recipe.
- An image recipe contains instructions about how to create the image files for a target, including the [[Bootloader]], [[Linux/Embedded/Kernel/Kernel|Kernel]], [[Root Filesystem]] images
	- The recipe for the `core-image-minimal` is in `meta/recipes-core/images/coreimage-minimal.bb`
	- A simple approach is to take an existing image recipe and modify it using statements similar to those we have used in `local.conf`
		- For example, if we want an image that is the same as the `core-image-minimal`, but includes our `helloworld` program and the `strace` utility, we can do that by adding 2 line recipe file which includes the base image and adds the packages that we want.
		- It is conventional to put the image in a directory named `images`, so add the recipe `viga-image.bb` with this content in `meta-viga/recipes-local/images`
		```sh
		require recipes-core/images/core-image-minimal.bb
		IMAGE_INSTALL += " helloworld strace"
		```
		- Now, we can remove the `IMAGE_INSTALL_append` line from our `local.conf` and build it using `bitbake viga-image`
- If we want to go further and take total control of the contents of the [[Root Filesystem]], we can start from scratch with an empty `IMAGE_INSTALL` variable and populate it like this
```sh
SUMMARY = "A small image with helloworld and strace packages"
IMAGE_INSTALL = "packagegroup-core-boot helloworld strace"
IMAGE_LINGUAS = " "
LICENSE = "MIT"
IMAGE_ROOTFS_SIZE ?= "8192"
inherit core-image
```
- `IMAGE_LINGUALS` contains a list of `glibc` locales to be installed in the target image, and they may take up a lot of space, so we may set the list to be empty, which is fine so long as we doe not need locale-dependent library functions.
- `IMAGE_ROOTFS_SIZE` is the size of the resulting disk image in `KiB`.
- Most of the work done by the `core-image` class will be inherited as the end.
## VII. Create an SDK
- It is very useful to be able to create a standalone [[Toolchain]] that other developers can install, avoiding the need for everyone in the team to have a full installation of the [[Yocto]] project. Ideally, we want the [[Toolchain]] to include the development libraries and header files for all the libraries installed on the target.
- We may do that for any image using the `populate_sdk` task, as shown here
```sh
bitbake viga-image -c populate-sdk
```
- The result is a self-installing [[Shell Script]] in `tmp/deploy/sdk` named `poky-<c_library>-<host_machine>-<target_image><target_machine>- toolchain-<version>.sh`
- **Note that by default the [[Toolchain]] does not include static libraries**, but we can enable them individually by adding lines like this to our `local.conf` or the image recipe
```sh
TOOLCHAIN_TARGET_TASK_append = " glibc-staticdev"
```
- Or we can also enable them globally
```sh
SDKIMAGE_FEATURES_append = " staticdev-pkgs"
```
- If we want a basic [[Toolchain]] with just `C` and `C++` cross compilers, the `C` library and header files, we can instead run `bitbake meta-toolchain`
- To install the [[SDK]] on any other machine, we just need to run the [[Shell Script]], in which the install directory will be `/opt/poly`, but the install script allows us to change that.
- Note that the [[Toolchain]] generated in this way are not configured with a valid `sysroot`, so that if we try to cross-compile as we have done, it will fail
```sh
$ arm-poky-linux-gnueabi-gcc helloworld.c -o helloworld

helloworld.c:1:19: fatal error: stdio.h: No such file or directory
```
- This is because the compiler has been configured to be generic to a wide range of [[ARM]] processors, and the fine tuning is done when we launch it using the right set of [[GCC]] flags, so long as we use the `$CC` to compile, everything should work fine
```sh
$ $CC helloworld.c -o helloworld
```


