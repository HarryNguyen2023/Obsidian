## I. Overview
![[Pasted image 20250828222839.png]]
### 1. Introduction
- [[Toolchain]] is the set of tools that compiles source code into executables that can run on our target device, and consists of
	- [[Compiler]]
	- [[Linker]]
	- Run-time libraries
- Since [[Toolchain]] is required to build other 3 elements of an embedded [[Linux]] system
	- [[Bootloader]]
	- [[Kernel]]
	- [[Root Filesystem]]
, it is the first element in an embedded [[Linux]] and the starting point of the project, in which the selection of the [[Toolchain]] will have a profound impact on the final outcome of the whole project.
- The selection of the [[Toolchain]] in embedded [[Linux]] must consider the following properties
	- Capability of making effective use of our hardware by using
		- Optimum [[Instruction set]] for our processor
		- [[Floating-point unit]] if available
	- Support of our dedicated programming languages
	- Have a solid implementation of the [[POSIX]] standard.
	- Should be updated in case of security flaws are detected
	- ==Should be constant throughout the project life==
### 2. Type
- Normally, [[Linux]] [[Toolchain]] are based on components of the [[GNU]] project, called the [[GNU]] [[Toolchain]]. However, over the past few years, the [[Clang]] compiler and the associated [[LLVM]] project have progressed to the point that it is now a viable alternative to the [[GNU]] [[Toolchain]].
	- [[LLVM]] 
		- Has the [[BSD]] [[License]]: does not imply the code proprietary of the end-user
		- Faster compilation
		- Better diagnostic
	- [[GNU]] 
		- Has the [[GPL]] [[License]]: imply the code proprietary of the end-user
		- Compatibility with the existing code based and support a wide range of architecture and [[OS]]
		- Can compile the whole mainline [[Linux]] [[Kernel]]
- A standard [[GNU]] [[Toolchain]] consists of 3 main components
	- ==Binutils==: a set of binaries utilities including the assembler, the linker, ...
	- [[GNU]] [[Compiler]] Collection ([[GCC]])
	- ==C library==: standard [[Floating-point unit]] based on [[POSIX]] specifications which is the principle interface to the [[OS]] [[Kernel]] from applications.
	- The [[GNU]] Debugger ([[GDB]]) can also be considered as a critical component of the [[GNU]] [[Toolchain]].
- Besides, we also need a copy of the [[Linux]] [[Kernel]] headers, which contains definitions and constants needed when accessing the [[Kernel]] directly
	- Since those headers are intended for use in the [[Kernel]] only and contain definitions that will cause conflicts if used in their raw state to compile regular [[Linux]] application, we need to instead generate a set of sanitized [[Kernel]] header.
	- ==The kernel headers are not crucial to be generated from the exact version of Linux we are using since the kernel interfaces are always back-ward compatible, and we only need to make sure the the header are from a kernel that is the same as or older than the one you are using on the target==.
### 3. Native & Cross toolchain
- Based on the implementation type, there are 2 kinds of [[Toolchain]]
	- ==Native==: Runs on the same type of the system, or the same actual system as the programs it generates, which is the usual case for desktops and servers, or on certain classes of embedded devices (e.g. the [[Raspberry Pi]] running [[Debian]] for [[ARM]] has hosted native compiler).
	- ==Cross==: Run on a different type of system than the target system, allowing the development to be done on fast desktop PC and then loaded onto the embedded target for testing.
- Almost all embedded [[Linux]] development is done using a cross [[Toolchain]], for 2 main reasons
	- Most of the embedded devices are not well suited to program development since they lack of processing power, memory and storage.
	- ==Keep the host and the target environment separate==.
		- If the host and target system make use the same architecture, tempting to compile natively on the host and simply copy the binary to the target, with notice that the host system will receives update more often than the target, ==will lead to the problem of inconsistent version of libraries for different engineers' building code==, and violate the principle of the constant [[Toolchain]] over the life of the project.
		- Nowadays, we are even step further by incorporating [[Docker]] to totally separate the working environment from the host physical machine.
- However, there are also some drawbacks of the [[Cross-compilation]]
	- Not always simple since most open-source package are not designed to be built this way.
	- Impossible to compile a large number of additional packages, even with the help of [[Buildroot]] or [[Yocto]] project (e.g. the [[Debian]] distribution for [[Raspberry Pi]] or [[BeagleBone]] must be compiled natively)
## II. Definitions
### 1. CPU architecture
- When configure the [[Toolchain]] for compilation, we must consider the properties of the target CPU, including
	- Architecture: [[ARM]], [[x86-64]], [[PowerPC]], ...
	- ==Big or little-endian== support.
	- [[Floating-point unit]] support: some architecture has implemented the hardware [[Floating-point unit]], but some has not.
	- ==Application Binary Interface== ([[ABI]]): The calling convention that used for passing parameters between function call.
		- Except [[ARM]], most of the modern architecture has constant [[ABI]] across the family of processor.
			- [[ARM]] has transitioned to the Extended [[ABI]] in the late 2000's, and the [[EABI]] has split into 2, based on the way that ==floating point parameters are passed==.
				- Original [[EABI]] uses general purpose (integer) registers
				- [[EABIHF]] uses floating point registers, which makes it faster at floating point operations since it removes the need for copying between integer and floating point registers, but it is not compatible with the CPUs that do not have the hardware [[Floating-point unit]].
- [[GNU]] uses the prefix to the tools to identify the various combinations that can be generated, consisting of a tuple of 3 or 4 components separated by dashes
```sh
# Format for the combination of the CPU architecture
CPU-Vendor[Optional]-Kernel-User space component

# For example
x86_64-linux-gnu
mipsel-unknown-linux-gnu
arm-none-eabi-gcc
```
### 2. C library
![[Pasted image 20250831104818.png]]
- The programming interface to the [[Unix]]/[[Linux]] OS is defined in the C language, which is now specified by the [[POSIX]] standard
- The C library is the interface for the user-space programs and the [[Linux]] [[Kernel]], even if we write our program in different programming language, maybe Java or Python, the respective run-time support libraries will have to call the C library eventually.
- Whenever the C library needs the services from the [[Kernel]], it will use the [[System Call]] interface, to transition between user-space and kernel space.
	- It is also possible to use [[System Call]] directly, but there are a lot of trouble and cleaning tasks that has been handled by the library.
- There are several library to choose from
	- ==glibc==9
	- ==eglibc==: has been merged back to glibc.
	- ==uClibc==: used for [[MCU]].
	- ==musl libc==: a new one.
![[Pasted image 20250831105207.png]]
## III. Operation
### 1. Finding a toolchain
- There are 3 ways to get a [[Toolchain]] for our project
	- A pre-built [[Toolchain]], from
		- [[SoC]] or board vendor
		- A consortium dedicated to providing system-level support for a given architecture
		- Third-party [[Linux]] tool vendors such as MontaVista, TimeSys, ...
		- Cross tool packages for your desktop [[Linux]] distribution.
		- A binary [[SDK]] produced by one of the integrated embedded build tools.
	- Generated by an embedded build tool such as [[Buildroot]]
	- Build one [[Toolchain]] for ourselves using [[crosstool-NG]].
### 2. Crosstool-NG
- For more information about how to build our own [[Toolchain]], refer to [[crosstool-NG]].
- Here, when configure the [[crosstool-NG]] to build our [[Toolchain]], we may wondering if it matters whether or not we should get the exact configuration right at the time we generate the [[Toolchain]] if we can change it later on
	- If we want to create a new [[Toolchain]] for each target, then it makes sense to set everything up at the beginning because it will reduce the risks of getting it wrong later on.
	- If we want to build a [[Toolchain]] that is generic and we are prepared to provide the correct setting when we build for a particular target, we should make the base [[Toolchain]] generic, using ways the [[Yocto]] project handle things.
### 3. Linking library
- For more information about how C library is linked during [[Cross-compilation]], refer to [[Linking library]].
## IV. Autotools
- This is a group of tools that are used as the build system in many open source projects, including the main components
	- [[GNU]] Autoconf
	- [[GNU]] Automake
	- [[GNU]] Libtool
- The role of the [[Autotools]] is to smooth over the differences between the many different types of system that the package may be compiled for, accounting for different version of [[Compiler]], libraries, different locations of header files and dependencies with other packages.
- Packages that use [[Autotools]] come with a script named `configure` that check the dependencies and generates [[Makefile]]s according to what it finds.
- For example, to build and install a package for the native OS, we only need to run the 3 commands
```sh
$ ./configure
$ make
$ sudo make install
```
- [[Autotools]] can also be used for [[Cross-compilation]] as well, by specify the path for [[GCC]], override the host environment, and specify the default install directory to be `<sysroot>/usr/*` so that the header files and libraries would be picked up from their default locations
```sh
$ CC=arm-cortex_a8-linux-gnueabihf-gcc \ ./configure --host=arm-cortex_a8-linux-gnueabihf --prefix=/usr

# Compile the SQL Lite to be library
$ wget http://www.sqlite.org/2015/sqlite-autoconf-3081101.tar.gz
$ tar xf sqlite-autoconf-3081101.tar.gz
$ cd sqlite-autoconf-3081101
$ make
$ make DESTDIR=$(arm-cortex_a8-linux-gnueabihf-gcc -print-sysroot) install

# We can then build an executable linked to the SQL Lite library
$ arm-cortex_a8-linux-gnueabihf-gcc -lsqlite3 sqlite-test.c -o sqlite-test
```
- However, it is not recommended to manually [[Cross-compilation]] for the target this way, except that there is no alternative, or the number of packages need to be built is small.
- The better approach would be using build tool such as [[Buildroot]] or the [[Yocto]] Project.

