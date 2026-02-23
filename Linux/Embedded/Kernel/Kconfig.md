## I. Overview
- One of the biggest strength of [[Linux]] is the degree to which we can configure the [[Linux/Embedded/Kernel/Kernel|Kernel]] to suit our jobs, from a small dedicated device such as a small heart beat monitor, to a complex mobile handset.
- The configuration mechanism is called [[Kconfig]], and the build system that is integrates with it is called [[Kbuild]], both of which are used in a number of projects such as [[crosstool-NG]], [[U-Boot]], [[BareBox]], [[BusyBox]], as well as the [[Linux/Embedded/Kernel/Kernel|Kernel]] itself.
- The configuration options are declared in a hierarchy of files named [[Kconfig]] using a syntax described in `Documentation/kbuild/kconfig-language.txt`, for example of the top level [[Kconfig]] file
	- ==The last line includes the architecture-dependent configuration file which sources other [[Kconfig]] files depending on which options are enabled==.
```sh
mainmenu "Linux/$ARCH $KERNELVERSION Kernel Configuration"
	config SRCARCH
	string option env="SRCARCH"
	source "arch/$SRCARCH/Kconfig"
```
## II. Configuration file
- The [[Kconfig]] files consists largely of menus, delineated by `menu`, `menu title` and `endmenu` keywords, and menu items marked by `config`.
	- The parameter following `conifg` names a variable that, in case of example below `DEVMEM`, which has the `Boolean` type and default value as `y`.
```sh
# Menu example
menu "Character devices"
[...]
config DEVMEM
	bool "/dev/mem virtual device support"
	default y
		help
		Say Y here if you want to support the /dev/mem device.
		The /dev/mem device is used to access areas of physical memory.
		When in doubt, say "Y".
```
- The configuration items are stored in a file named `.config` (**a hidden file**)
	- The variable names stored in `.config` are prefixed with `CONFIG_`, so if the `DEVMEM` in the example above is enabled, the line reads
```sh
CONFIG_DEVMEM=y
```
### 1. Variable type
- There are several data type in [[Kconfig]]
	- `bool`
	- `tristate`: This is used where a feature can be built as a [[Kernel Module]], or bult into the main [[Linux/Embedded/Kernel/Kernel|Kernel]] image, which allowed value
		- `m`: module
		- `y`: to be built in main [[Linux/Embedded/Kernel/Kernel|Kernel]] image.
		- not defined: if not enabled
	- `int`
	- `hex`
	- `string`
### 2. Dependencies
- There are may be dependencies between items, expressed by the `depends on` phase in the [[Kconfig]]
	- If `CONFIG_MTD` has not been enabled elsewhere, this menu option will not be shown and so cannot be selected.
```sh
config MTD_CMDLINE_PARTS
	tristate "Command line partition table parsing"
	depends on MTD
```
- There are also **reverse dependencies**, with the `select` keyword that enables other options if this one is enabled.
```sh
config ARM
	bool
	default y
	select ARCH_HAS_ATOMIC64_DEC_IF_POSITIVE
	select ARCH_HAS_ELF_RANDOMIZE
	[...]
```
### 3. Menuconfig
- There are several configuration utilities that can read the [[Kconfig]] file and produce a `.config` file
	- Some of them display the menus on screen and allow us to make choices interactively.
	- [[Menuconfig]] is probably the one most people are familiar with, but there are also `xconfig` and `gconfig`.
- To launch the [[Menuconfig]], we use the [[CLI]] `make ARCH=[arch] menuconfig`
	- The `*` to the left of an item means that it is selected `=y`
	- If it is an `M`, it has been selected to be built as a [[Kernel Module]].
![[Pasted image 20250905214320.png]]
- Since there are so many things to configure, **it is unreasonable to start with a clean sheet each time we want to build a [[Linux/Embedded/Kernel/Kernel|Kernel]], so there are a set of known working configuration files in `arch/$ARCH/configs`, each containing suitable configuration values for a single [[SoC]] or a group of [[SoC]]s**, for example for a [[BeagleBone]] Black AM335x using an [[ARM]]v7-a architecture
```sh
$ make ARCH=arm multi_v7_defconfig
```
- There is another useful configuration target named `oldconfig`, which
	- Takes an exiting `.config` file and asks us to supply configuration values for any options that don't have them.
	- We would use it when moving a configuration to a newer [[Linux/Embedded/Kernel/Kernel|Kernel]] version by copying `.config` from the old [[Linux/Embedded/Kernel/Kernel|Kernel]] to the new source directory and run `make ARCH=arm oldconfig` to bring it up-to-date.
- When we start the kernel build, **a header file, `include/generated/autoconf.h`, is generated which contains a `#define` for each configuration value so that it can be included in the kernel source**, exactly as with [[U-Boot]].