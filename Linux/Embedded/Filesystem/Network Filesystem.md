## I. Overview
- [[Network Filesystem]] contains configuration files used by [[Kernel Module]]s, [[Kernel]] subsystems, and other utilities tools (such as `ifup` and `ifdown` programs) to establish the network connection with the outside world.
- Most of the network configurations is mostly stored in the `/etc/network/interfaces`, and we need to create the staging directory containing the following directories
	- `/etc/network`
	- `/etc/network/if-pre-up.d`
	- `/etc/network/if-up.d`
	- `/var/run`
- To configure the IPv4 connection, we may statically configure the IP address or let the [[DHCP]] handle the dynamic allocation of the IP address.
```sh
# Static IP config
auto lo
iface lo inet loopback
auto eth0
iface eth0 inet static
	address 10.0.0.42
	netmask 255.255.255.0
	network 10.0.0.0
	
# Dyanmic IP config
auto lo
iface lo inet loopback
auto eth0
iface eth0 inet dhcp
```
- Besides we also need to configure the [[DHCP]] client program, such as the `udhcpd` of [[BusyBox]], which needs a [[Shell Script]] that should go in `/usr/share/udhcp/default.script`
## II. Network components for glibc
- **glibc** uses a mechanism called **Name Service Switch** ([[NSS]]) to control the way that names are resolved to numbers for networking and users.
	- User names may be resolved by the [[UID]]s via the file `/etc/passwd`
	- Network services such as [[HTTP]] can be resolved to the service port number via `/etc/servicers`
	- All of this is configured by the `/etc/nsswitch.conf`
		```sh
		passwd: files     (e.g. /ect/passwd)
		group: files      (e.g. /etc/group)
		shadow: files     (e.g. /etc/shadow)
		hosts: files dns  (e.g. /etc/hosts)
		networks: files   (e.g. /etc/network) 
		protocols: files  (e.g. /etc/protocols)
		services: files   (e.g. /etc/services)
		```
- Since the networks, protocols and services are the same across all [[Linux]] system, we may copy those files from our host desktop PC.
- The file `/etc/hosts` must, at least, contains the loopback address
```sh
127.0.0.1 localhost
```
- The last piece we need to port to our staging directory is the libraries that perform the name resolution
```sh
$ cd ~/rootfs
$ cp -a $TOOLCHAIN_SYSROOT/lib/libnss* lib
$ cp -a $TOOLCHAIN_SYSROOT/lib/libresolv* lib
```
## III. Mounting the [[Root Filesystem]] using [[NFS]]
- If our device has the network interface, it is best to mount the [[Root Filesystem]] over the network during the development phase, instead of having to build and copy the filesystem image to the block device, which is a slow process.
- **Mounting over network interface gives us the almost unlimited storage so we can add in debug tools and executables with large symbol table**.
- To make this feature work, we first need to configure the [[Kernel]] [[Kconfig]] with `CONFIG_ROOT_NFS`, and as `root=/dev/nfs` to the `bootargs` [[Kernel]] [[CLI]].
- Then we need to configure the [[NFS]] network, including the
	- `nfsroot=<host-ip>:<root-dir>`
	- `ip=<target-ip>`
- Finally, we need to have the [[NFS]] server on our host desktop machine
	- Which can be downloaded for example on [[Ubuntu]]
		```sh
		sudo apt-get install nfs-kernel-server
		```
	- Add the path of the directories are being exported to the network in `/etc/exports`
- For example,
	- Testing with [[QEMU]]
		```sh
		#!/bin/bash
		KERNEL=zImage
		DTB=vexpress-v2p-ca9.dtb
		ROOTDIR=/home/chris/rootfs
		
		HOST_IP=192.168.1.1
		TARGET_IP=192.168.1.101
		NET_NUMBER=192.168.1.0
		NET_MASK=255.255.255.0
		
		sudo tunctl -u $(whoami) -t tap0
		sudo ifconfig tap0 ${HOST_IP}
		sudo route add -net ${NET_NUMBER} netmask ${NET_MASK} dev tap0
		sudo sh -c "echo 1 > /proc/sys/net/ipv4/ip_forward"

		QEMU_AUDIO_DRV=none \ qemu-system-arm -m 256M -nographic -M 
		vexpress-a9 -kernel $KERNEL -append "console=ttyAMA0 
		root=/dev/nfs rw nfsroot=${HOST_IP}:${ROOTDIR} 
		ip=${TARGET_IP}" -dtb ${DTB} -net nic -net 
		tap,ifname=tap0,script=no
		```
	- Testing with [[BeagleBone]] Black board
		```sh
		setenv serverip 192.168.1.1
		setenv ipaddr 192.168.1.101
		setenv npath [path to staging directory]
		setenv bootargs console=ttyO0,115200 root=/dev/nfs rw 
		nfsroot=${serverip}:${npath} ip=${ipaddr} 
		
		fatload mmc 0:1 0x80200000 zImage
		fatload mmc 0:1 0x80f00000 am335x-boneblack.dtb
		bootz 0x80200000 - 0x80f00000
		```
	- We may restart the [[NFS]] server using the [[CLI]] `$ sudo /etc/init.d/nfs-kernel-server restart`
## IV. Using TFTP to load the kernel
- When working with real hardware such as the [[BeagleBone]] Black, it is best to load the [[Kernel]] over the network, especially when the [[Root Filesystem]] is mounted via [[NFS]] with already configure network configuration files.
- Using [[TFTP]] helps us to save time since we don't have to keep re-flashing the memory and we can get the work done even if the flash storage drivers are still being developed.
- To use the [[TFTP]], we need to do the following steps
	- Install a `tftpd` daemon on our host development machine, which grants read access to files in the directory `/var/lib/tftpboot` to [[TFTP]] clients such as the [[U-Boot]]
	- Do some network configuration such as with the [[NFS]]
		```sh
		setenv serverip 192.168.1.1
		setenv ipaddr 192.168.1.101
		```
	- Load the [[Kernel]] image and [[Device Tree]] binary using [[TFTP]]
		```sh
		tftpboot 0x80200000 zImage
		tftpboot 0x80f00000 am335x-boneblack.dtb
		```
	- Configuration for mounting [[Root Filesystem]] via [[NFS]]
		```sh
		setenv npath [path to staging]
		setenv bootargs console=ttyO0,115200 root=/dev/nfs rw 
		nfsroot=${serverip}:${npath} ip=${ipaddr}
		bootz 0x80200000 - 0x80f00000
		
		# Output
		setenv ipaddr 192.168.1.101
		nova!> setenv serverip 192.168.1.1
		nova!> tftpboot 0x80200000 zImage
		link up on port 0, speed 100, full duplex
		Using cpsw device
		TFTP from server 192.168.1.1; our IP address is 192.168.1.101
		Filename 'zImage'.
		Load address: 0x80200000
		Loading: T T T T
		```
	- If the `tftpd` is not running, we may restart it with the [[CLI]] `$ sudo service tftpd-hpa restart`
