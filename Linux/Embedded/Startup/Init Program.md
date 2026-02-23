## I. Overview
- After the [[Linux/Embedded/Kernel/Kernel|Kernel]] has been loaded into RAM, it will seek to find the [[Root Filesystem]], either `initramfs` or a filesystem specified by `root=` in the command line passed to the [[Linux/Embedded/Kernel/Kernel|Kernel]], and then execute a program which, by default, is `/init` for `initramfs`, or `/sbin/init` for regular filesystem.
- The [[Init Program]] has root privilege and since it is the first [[Process]] to run, it has a process ID (PID) of 1, and if, for some reason, the `init` program can not be started, the [[Linux/Embedded/Kernel/Kernel|Kernel]] will panic.
- The [[Init Program]] is the ancestor of all other processes
![[Pasted image 20260223092113.png]]
- The job of the [[Init Program]] is to take control of the system and set it running, which can be as simple as a [[Shell]] command running a [[Shell Script]], but, in majority of the cases, we will use a dedicated `init` daemon.
	- At boot, it starts daemon programs, configure systems parameters and the other things needed to het the system into working state.
	- Optionally, it launches daemons, such as `getty` on terminals which allow login into [[Shell]].
	- It adopts [[Process]] that become orphaned as a result of their immediate parent terminating so that there being no other processes in the thread group.
	- It responds to any of `init`'s immediate children terminating by catching the signal `SIGCHILD` and collecting the return value to prevent them becoming zombie processes.
	- Optionally, it restarts those daemons that have terminated, if they are run with `respawn` option.
	- It handles system shutdown.
- In other words, `init` manages the lifecycle of the system, from boot up to shutdown.
	- The current thinking is that `init` is well placed to handle other runtime events such as new hardware and the loading and unloading of [[Kernel Module]], which the [[Systemd]] does.
- There are 3 different [[Init Program]] that we are most likely to encounter in embedded devices [[BusyBox]] `init`, [[System V]] `init` and [[Systemd]].
	- While [[Buildroot]] has options to build all 3 of them, the [[Yocto]] Project only allows us to build the 2 later one.
![[Pasted image 20260223093136.png]]
## II. BusyBox init
- [[BusyBox]] has a minimal [[Init Program]] that uses a configuration file `/etc/inittab`, to define rules to start the programs at boot up and to stop them at shutdown. Usually, the actual work is done by [[Shell Script]]s which, by convention, are placed in the `/etc/init.d` directory.
- The [[Init Program]] begins by reading the configuration file `/etc/inittab`, containing a list of programs to run, one per line, with this format `<id>::<action>:<program>`
	- `id`: the controlling terminal for the command
	- `action`: the conditions to run this command
		- `sysinit`: run the programs when `init` starts, before any other type of action
		- `respawn`: run the program and restart it if it is terminated, used to run program as a daemon.
		- `askfirst`: same at the `respawn`, but it will print the message **Please press Enter to activate this console** to the console and only runs the program after the Enter has been pressed, it is used to start and interactive [[Shell]] on a terminal without prompting for a user name or password.
		- `once`: run the program once but do not attempt to restart it if it terminates.
		- `wait`: run the program and wait for it to complete.
		- `restart`: run the program when `init` receives the signal `SIGUP`, indicating that it should reload the `inittab` file.
		- `ctrldltdel`: run the program when `init` receives the signal `SIGINT`, usually as a result of pressing `Ctrl + Alt + Del` on the console.
		- `shutdown`: run the program when the `init` shuts down.
	- `program`: the program to run
- Here is an example that mounts [[proc and sysfs]] and runs a [[Shell]] on a serial interface
```sh
null::sysinit:/bin/mount -t proc proc /proc
null::sysinit:/bin/mount -t sysfs sysfs /sys
console::askfirst:~/bin/sh
```
- For simple projects in which we want to launch a small number of daemons and perhaps start a login shell on a serial terminal, it is easy to write the scripts manually , and this is appropriate if we are creating a RYO embedded [[Linux]].
	- However, we will find that hand-written `init` scripts rapidly become unmaintainable as the number of things to be configured increases.
	- They tend not to be very modular and so need updating each time a new component is added.
### 1. Buildroot init scripts
- [[Buildroot]] has been making effective use of [[BusyBox]] `init` for many years, containing 2 scripts in `/etc/init.d` named `rcS` and `rcK`
	- `rcS`: start at boot-up and iterate over all scripts beginning with a capital `S` followed by 2 digit numbers, and run them in numerical order.
	- `rcK`: similar but runs scripts with capital `K` at shutdown.
## III. System V init
- The [[BusyBox]] `init` above is actually a trimmed down version of the [[System V]] `init`, which was one of the first way to boot [[Linux]].
	- The [[System V]] `init` has 2 advantages over that of [[BusyBox]] `init`
		- The boot scripts are written in well-known, modular format, making it easy to add new packages at build time or runtime.
		- It has the concept of run levels, which allow a collection of programs to be started or stopped in one go, by switching from one run level to another. There are totally 8 different run levels
			- `S`: single user mode
			- `1`: single user
			- `2`: multi-user with no network configuration
			- `3`: multi-user with network configuration
			- `4`: not used
			- `5`: multi-user with graphical login
			- `6`: reboot the system
- The `/init` program starts the default `runlevel` given by the `initdefault` line in `/etc/inittab`, and we may change the run level at runtime using the command `telinit [runlevel]`, and we may find the current run level and the previous one using command `runlevel`
- 