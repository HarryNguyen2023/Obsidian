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
![[Pasted image 20260223110219.png]]
- We can override the default run level by giving a different one on the [[Linux/Embedded/Kernel/Kernel|Kernel]] command line as a single digit from `0-6, or S`
```sh
console=ttyAMA0 root=/dev/mmcblk1p2 S
```
- Each run level has a number of scripts that stop things called `kill` scripts and another group that start things, the `start` scripts.
	- Whenever entering the new run level, `init` first runs the `kill` scripts and then the `start` scripts.
		- If a daemon has neither the `kill` nor the `start` script, running it in the new run level will be sent a `SIGTERM` signal.
- [[System V]] `init` is an option in both [[Buildroot]] and [[Yocto]] Project, and the `init` scripts have been stripped down of any [[BASH]] specifics, so they may work with the [[BusyBox]] `ash` [[Shell]].
	- However, [[Buildroot]] cheats by replacing the [[BusyBox]] `init` program by the [[System V]] `init` and adding `inittab` that mimics the behavior of the [[BusyBox]] `init`.
	- [[Buildroot]] does not implement run levels except that switching to level 0 or 6 or reboot the system.
### 1. Inittab
- The `init` program begins by reading the `/etc/inittab`, which contains entries that define what happens at each `runlevel`.
	- The format is an extended version of the [[BusyBox]] `inittab` since [[BusyBox]] borrowed it from [[System V]].
	```sh
	id:runlevel:action:program
	```
	- Note that the actions are similar to that of [[BusyBox]] except the `askfirst` does not exists.
- Here is an example of the `inittab` supplied by the [[Yocto]] Project target `core-image-minimal`
![[Pasted image 20260223112608.png]]![[Pasted image 20260223112630.png]]
### 2. The init.d scripts
- Each component that needs to respond to a `runlevel` change has a script in `/etc/init.d` to perform that change, which would expect 2 parameters: `start` and `stop`
- The `runlevel` handling script, `/etc/init.d/rc` takes the `runlevel` it is switching to as a parameter
![[Pasted image 20260223132431.png]]
- There we may find a set of scripts beginning with a capital S followed by 2 digits and we may also find scripts beginning with a capital K
![[Pasted image 20260223132536.png]]
- These are in fact [[Symbolic Link]] back to the appropriate script in `init.d`. The `rc` script runs all the scripts beginning with a `K` first, adding the `stop` parameter and then runs those beginning with `S` adding the `start` parameter.
	- The 2-digit code is there to impact the order in which the script should run.
### 3. Adding a daemon
- Suppose we want to start a program name `simpleserver` which is written as a traditional Unix daemon, we need an `init.d` script like this
```sh
#!/bin/sh

case "$1" in
	start)
		echo "Starting simpleserver"
		start-stop-daemon -S -n simpleserver -a /usr/bin/simpleserver
		;;
	stop)
		echo "Stopping simpleserver"
		start-stop-daemon -K -n simpleserver
		;;
	*)
		echo "Usage: $0 {start|stop}"
	exit 1
esac

exit 0
```
- `start-stop-daemon` is a helper function that makes it easier to manipulate background processes such as this. It originally came from the Debian installer package `dpkg`, but most embedded systems use the one from [[BusyBox]].
	- It starts the daemon with the `-S` parameter, making sure that there is never more than 1 instance running at any one time and it finds the daemon by name with `-K` and sends a signal `SIGTERM`, by default.
- Place the above script in `/etc/init.d/simpleserver` and make it executable.
- Then add [[Symbolic Link]] from each of the run levels that we want to run this program from, in this case, only the default level `5`.
```sh
cd /etc/init.d/rc5.d
ln -s ../init.d/simpleserver S99simpleserver
```
- The number `99` means that this program will be the last one to be started. Bear in mind that there may be one other links beginning with `S99`, in which case the `rc` script will just run them in lexical order.
- It is rare in embedded systems to have to worry too much about shutdown operations, but if there is something that needs to be done, add `kill symlinks` to run level 0 and 6.
```sh
cd /etc/init.d/rc0.d
ln -s ../init.d/simpleserver K01simpleserver
cd /etc/init.d/rc6.d
ln -s ../init.d/simpleserver K01simpleserver
```
### 4. Starting and stopping services
- We can interact with the scripts in `/etc/init.d` by calling them directly with, for example, the `syslog` script which controls the `syslogd` and `klogd` daemons
```sh
$ /etc/init.d/syslog --help
Usage: syslog { start | stop | restart }

$ /etc/init.d/syslog stop
Stopping syslogd/klogd: stopped syslogd (pid 198)
stopped klogd (pid 201)
done

$ /etc/init.d/syslog start
Starting syslogd/klogd: done
```
- All scripts implement `start` and `stop` and should implement `help`, and some also implement `status` as well, which will tell us whether the service is running or not.
- Mainstream distribution that still use [[System V]] `init` have a command named service to start and stop services and hide the details of calling the scripts directly.
## IV. Systemd
- [[Systemd]] defines itself as a system and [[Service Manager]], and it was developed as an integrated set of tools for managing a [[Linux]] system, including an `init` daemon.
- It also includes [[Device Manager]] `udev` and logging, among other things.
- [[Systemd]] is common on desktop and server [[Linux]] distributions, and is becoming popular on embedded [[Linux]] systems, too, especially on more complex devices, because of the following advantages
	- Configuration is simpler and more logical, rather then the sometimes convoluted [[Shell Script]] of [[System V]] `init`, since it has unit configuration files to set parameters.
	- There are explicit dependencies between services rather than 2-digit code that merely sets the sequence in which the scripts are run.
	- **It is easy to set the permissions and resource limits for each service, which is very important for security**.
	- [[Systemd]] can monitor services and restart them if needed.
	- There are [[Watchdog Timer]] for each services and for the [[Systemd]] itself.
	- Services are started in parallel, which reduces boot time.
### 1. Building systemd
- The default [[Init Program]] in [[Yocto]] Fido is [[System V]], and to select [[Systemd]], add these lines to our local configuration `conf/local.conf`
```sh
DISTRO_FEATURE_append = " systemd"
VIRTUAL-RUNTIME_init_manager = "systemd"
```
- Meanwhile, [[Buildroot]] has [[Systemd]] as the third `init` option, as it requires `glibc` at the C library, and the [[Linux/Embedded/Kernel/Kernel|Kernel]] version at least 3.7 with a particular set of configuration option enabled, which can be found in the `README` file in the top level of the [[Systemd]] source code.
### 2. Concepts
- A `target` is a group of services, similar to, but more general than, a [[System V]] `runlevel`
	- There is a default `target` which is the group of services that are started at the boot time.
	- `target` have names ending in `.target`, for example, `multi-user.target`
- A `service` is a daemon that can be started and stopped, very much like [[System V]] `service`
	- It is a type of file ending with `.service`, like `lighttpd.service`.
	- Each `service` unit has a `[Service]` section that describe how it should be run
	```sh
	[Service]
	ExecStart=/usr/sbin/lighttpd -f /etc/lighttpd/lighttpd.conf -D \
	ExecReload=/bin/kill -HUP $MAINPID
	```
- A `unit` is a configuration text file that contains properties and values used to describes a `target`, a `service` and several other things.
	- A `unit` file may be found at 3 locations below, and when searching for a `uit`, it will follows that order, stopping as soon as it finds a match, allowing you to override the behavior of a distribution-wide unit by placing a unit of the same name in `/etc/systemd/system`
		- `/etc/systemd/system`: local configuration
		- `/run/systemd/system`: runtime configuration
		- `/lib/systemd/system`: distribution-wide configuration.
	- We may also disable a `unit` completely by creating a local file that is empty or linked to `/dev/null`
	- All unit files begin with a section marked `[Unit]` which contains basic information and dependencies
	```sh
	[Unit]
	Description=D-Bus System Message Bus
	Documentation=man:dbus-daemon(1)
	Requires=dbus.socket
	```
	- Unit dependencies are expressed through `Requires, Wants, Conflicts`
		- `Requires`: a list of `unit` that this one depends on, which is started when this unit is started.
		- `Wants`: a weaker form of `Requires`, the units listed are started but the current unit is not stopped if any of them fail.
		- `Conflicts`: a negative dependency: the units listed are stopped when this one is started, and conversely, if one of them is started, this one will be stopped.
	- The keywords `Before` and `After` determine the order in which that are started
		- `Before`: this unit should be started before the unit listed.
		- `After`: this unit should only be started after the units listed.
	```sh
	[Unit]
	Description=Lighttpd Web Server
	After=network.target
	```
### 3. Boot process
- [[Systemd]] is run by the [[Linux/Embedded/Kernel/Kernel|Kernel]] as a result of `/sbin/init` being symbolically linked to `/lib/systemd/systemd`, and it runs the default target `default.target`, which is always link to a desired target such as `multi-user.target` for a text login, or a `graphical.target` for a graphical environment. 
	- For example, if the default target is `multi-user.target`, we may find this [[Symbolic Link]]
	```sh
	/etc/systemd/system/default.target -> /lib/systemd/system/multiuser.target
	```
- The default target can be overridden by passing `system.unit=<new target>` on the [[Linux/Embedded/Kernel/Kernel|Kernel]] command line, and we can use the `systemctl get-default` CLI to find out the current default target.
- Starting a target such as `multi-user.target` creates a tree of dependencies that bring the system into a working state, and we can view this tree by using `systemctl list-dependencies`, or listing all services of the target using `systemctl list-units --type service`.
### 4. Add our service
- Using the same example of `simpleserver` of [[System V]] above, here is the `service unit`
![[Pasted image 20260223214314.png]]
- The `Unit` section only contains a description so that it shows up correctly when listed using `systemctl` and other commands.
- The `Service` section points to the executable, and has a flag to indicate that it forks.
- The `Install` section makes it dependent on `multi-user.target` so that our server is started when the system goes into multi-user mode.
- Once the unit is saved into `/etc/systemd/system/simpleserver.service`, we can start and stop it using `systemctl start simpleserver | systemctl stop simpleserver`
	- Or we can use `systemctl status simpleserver` to find it current status.
- To make our service persistent, we need to add a permanent dependency to a target, which is the purpose of the `Install` section in the unit, which says that when this service is enabled it will become dependent on `multi-user.target`, and so will be started at boot time.
- A target have a directory named `<target_name>.target.wants` which contains links to services, which is exactly the same as adding the dependent unit to the `[Wants]` list in the target.
![[Pasted image 20260223215811.png]]
- If this is an important service that we might want to restart it if it failed, we can accomplish that by adding this flag to the `Service` action
```
Restart=on-abort
```
### 5. Adding a watchdog
- Watchdogs are common requirement in embedded devices since we need to take action if a critical service stops working, usually by resetting the system.
- On most embedded [[SoC]], there is a hardware [[Watchdog Timer]] which is accessed via the `/dev/watchdog` [[Device Node]].
	- It is initialized with a timeout value at boot and then must be reset by the CPU within that period, otherwise, the watchdog will be triggered and the system will reboot.
- A problem arises if there are 2 or more critical services that need to be protected by a watchdog, [[Systemd]] has a useful feature that distributes the watchdog between multiple services.
	- It can be configured to expect a regular keepalive call from a service and takes action if it is not received., in other word, a per-service watchdog.
	- For this to work, we have to add code to the daemon to send the keepalive messages, as it needs to check for a non-zero value in the `WATCHDOG_USEC` environment variable and then call `sd_notify (false, "WATCHDOG=1")` within that time (a period of half of the watchdog timeout is recommended)
- To enable the watchdog in the service unit, we need to add these lines to the `[Service]` section
![[Pasted image 20260223221449.png]]
- A watchdog like this takes care of individual services, but what if [[Systemd]] itself fails, or the [[Linux/Embedded/Kernel/Kernel|Kernel]] crashes, or the hardware locks up
	- In those cases, we need to tell [[Systemd]] to use the watchdog driver by adding `RuntimeWatchdogSec=NN` to `/etc/systemd/system,conf.systemd` will reset watchdog within that period, and so the system will reset if [[Systemd]] fails for some reason.
## V. Summary
- Every [[Linux]] device needs an `init` program of some kind, and if we are designing a system which only has to launch a small number of daemons at startup and remains fairly static after that, then [[BusyBox]] `init` is sufficient, especially when we use [[Buildroot]] as the build system.
- If, on the other hand, we have a system that has complex dependencies between services at boot time or runtime, and we have the storage space, then [[Systemd]] would be the best choice, and even without complexity, [[Systemd]] has some useful features in the way it handles watchdogs, remote login, [[Device Manager]] (`udev`)
	- But if [[Systemd]] very costs the storage space and it also follows the [[Linux/Embedded/Kernel/Kernel|Kernel]] closely, so it will not work on a [[Linux/Embedded/Kernel/Kernel|Kernel]] more than a year or 2 older than the release of the [[Systemd]]
- It is hard to make a case for [[System V]] `init` on its own merits, since it has few advantages over the simple [[BusyBox]] `init`
	- In term of boot time reduction, [[Systemd]] is faster than [[System V]] `init` for a similar workload, but if we are looking for a very fast boot, nothing can beat [[BusyBox]] `init`.
