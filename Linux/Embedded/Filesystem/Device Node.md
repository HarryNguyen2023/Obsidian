## I. Overview
- Since the [[Unix]] philosophy is that *everything is a file*  (except network interfaces, which are [[Socket]]), most devices in [[Linux]] are represented by a [[Device Node]], or also a special kind of file used to provide an interface to interact with hardware devices or virtual devices such as [[USB]], mouses, monitors, ...
- **[[Device Node]] is the bridge between the user-space applications and the kernel-space [[Device Driver]]s**.
- In [[Linux]], devices are divided into 2 types
	- **Block device**: mass storage devices such as [[microSD]] or hard drives, that handle data in fixed-size blocks.
	- **Character device**: anything else, except the network interfaces, that handle data as stream of characters.
- The conventional location for [[Device Node]]s is the directory `/dev`, for example the serial port may be represented by the device node `/dev/ttyS0`
- The name of a [[Device Node]] contains 2 main parts
	- **Major number**: Identifies the device driver associated with the device (12-bit)
	- **Minor number**: specifies the instance of the device (20-bit) (e.g. `ttyUSB0`, `ttyUSB1`)
## II. Operation
- The [[Device Node]] are created manually using [[CLI]] `mknod /dev/[name] [type] [major] [minor]` or dynamically by the [[Linux/Embedded/Kernel/Kernel|Kernel]] or `udev` ([[Device Manager]]), when hardware is detected or drivers are loaded.
- When the program accesses a [[Device Node]] (e.g. reading the input from the mouse `/dev/input/mouse0`), the [[Linux/Embedded/Kernel/Kernel|Kernel]] routes the operation to the appropriate [[Device Driver]].
- User-space application then interact with the devices via [[System Call]] (e.g. `read`, `write`, `ioctl`) through these [[Device Node]].
- The [[Device Node]]s are often referenced by [[Symbolic Link]]s for convenience or compatibility, for example `/dev/disk/by-uuid/` contains `symlink` to [[Device Node]]s like `/dev/sda1`, named by their UUIDs for easier identification.
## III. Managing device node
- Instead of statically creating [[Device Node]], we can use the next following ways to create [[Device Node]] dynamically
	- `devtmpfs`: This pseudo filesystem that we mount over `/dev` at boot time, and the [[Linux/Embedded/Kernel/Kernel|Kernel]] populates it with [[Device Node]]s for all the devices that the [[Linux/Embedded/Kernel/Kernel|Kernel]] currently know about and create nodes for new devices as that are detected at runtime.
		```sh
		# Add this line to the /etc/init.d/rcS
		mount -t devtmpfs devtmpfs /dev
		```
	- `mdev`: This is the [[BusyBox]] applet that is used to populate a directory with [[Device Node]]s and to create new nodes as needed.
		```sh
		echo /sbin/mdev > 1 /proc/sys/kernel/hotplug
		# Startup the mdev and scans the /sys directory looking for 
		# information about current devices nad populate the /dev 
		# with the corresponding nodes
		mdev -s
		```
	- `udev`: a part of the `systemd` and is the solution that is used in modern desktop [[Linux]] and some embedded devices, which is very flexible and a good choice for higher end embedded systems.
