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
