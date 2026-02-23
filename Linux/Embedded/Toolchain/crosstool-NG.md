## I. Overview
- [[crosstool-NG]] is invented by Dan Kegel, which is a set of scripts and [[Makefile]]s for generating [[Cross-compilation]] development [[Toolchain]] and called it **crosstool**.
- In 2007, Yann E. Morin used that base to create the next generation of **crosstool**, [[crosstool-NG]], by far the most convenient way to create a standalone cross [[Toolchain]] from source.
## II. Installation
- To install the [[crosstool-NG]] on the [[Ubuntu]] host, we need to install the packages using the following [[CLI]]
```sh
# Update by 29/01/2026
# Install the native toolchain and build tools for our host PC
$ sudo apt-get install automake bison chrpath flex g++ git gperf gawk libexpat1-dev libncurses-dev libsdl2-dev libtool python3-dev texinfo

# Get the current release from the crosstool-NG download page and extract it before build
$ tar xf crosstool-ng-1.28.0.tar.bz2
$ cd crosstool-ng-1.28.0
# --enable-local allow to install the program at the current working directory
$ ./bootstrap
$ ./configure --prefix=$HOME/x-tools
$ make
$ make install
```
## III. Configuration
- Since the [[crosstool-NG]] can build many different combinations of toolchains, we must make the initial configuration, which can be reference by the `./ct-ng list-samples`.
- Here, suppose our target device is a [[BeagleBone]] Black which has an [[ARM]] Cortex A8 core and a VFPv3 [[Floating-point unit]], and that we want to use the latest version of ==glibc==, the closest sample will be the `arm-cortex_a8-linux-gnueabi`.
```sh
# Show the demo configuration for arm-cortex_A8-gnu-eabi
$ ct-ng show-arm-cortex_a8-linux-gnueabi
[L..] arm-cortex_a8-linux-gnueabi
OS : linux-3.15.4
Companion libs : gmp-5.1.3 mpfr-3.1.2 cloog-ppl-0.18.1 mpc-1.0.2 libelf-0.8.13
binutils : binutils-2.22
C compiler : gcc-4.9.1 (C,C++)
C library : glibc-2.19 (threads: nptl)
Tools : dmalloc-5.5.2 duma-2_5_15 gdb-7.8 ltrace-
0.7.3 strace-4.8

# Select this as the target configuration
# Notice that the configuration will be saved into a file name .config. Thus, it is recommended to work with crosstool-NG it its own directory
$ ct-ng arm-cortex_a8-linux-gnueabi

# Make changes of the configuration using the manu system similar to Linux kernel
$ ct-ng menuconfig

# Some recommended changes
# Allow to add libraries to the toolcahin after it has been installed
- In Paths and misc options, disable Render the toolchain read-only (CT_INSTALL_DIR_RO)
# Select the optimum floating point implementation for the processor with the hardware floating point unit
- In Target options | Floating point, select hardware (FPU) (CT_ARCH_FLOAT_HW)
# Force the toolchain to be generated with an obsolete header file (rpc.h), which is still used by number of packages in glibc
- In C-library | extra config, add --enable-obsolete-rpc
(CT_LIBC_GLIBC_EXTRA_CONFIG_ARRAY)

# Add this option for the selection of the eabihf in the .config file
# However, in version 1.28, it is automatically to include those options in .config, so we do not have to mannually add it again
[…] 
#
# arm other options
#
CT_ARCH_ARM_MODE="arm"
CT_ARCH_ARM_MODE_ARM=y
# CT_ARCH_ARM_MODE_THUMB is not set
# CT_ARCH_ARM_INTERWORKING is not set
CT_ARCH_ARM_EABI_FORCE=y
CT_ARCH_ARM_EABI=y
CT_ARCH_ARM_TUPLE_USE_EABIHF=y
[...]

# Build the toolchain and save it to ~/x-tools/arm-cortex_a8-linux-gnueabihf/bin
$ ct-ng build
```
## IV. Anatomy
- By follow the above steps, we have build a specific [[Toolchain]] for [[ARM]] Cortex A8 with support [[EABIHF]] floating point instruction set at `~/x-tools/arm-cortex_a8-linux-gnueabihf/bin`.
- To compile a code for our target [[BeagleBone]] Black
```sh
# Export the environmnent variable for the path of the cross compiler
$ PATH=~/x-tools/arm-cortex_a8-linux-gnueabihf/bin:$PATH

# Suppose we have a C file
#include <stdio.h>
#include <stdlib.h> 
int main (int argc, char *argv[])
{
	printf ("Hello, world!\n");
	return 0;
}

# Compile the above C file
$ arm-cortex_a8-linux-gnueabihf-gcc helloworld.c -o helloworld
```



