## I. Overview
- [[Device Driver]] is the framework designed to make it easy to write the interface logic for a device in the [[Linux/Embedded/Kernel/Kernel|Kernel]] and we can integrate it with the [[Linux/Embedded/Kernel/Kernel|Kernel]].
	- It controls the physical devices such as a [[UART]] or an [[eMMC]] controller, or a virtual devices such as a null device (`/dev/null`) or a [[Ramdisk]].
	- 1 driver may control multiple devices of the same kind.
- The [[Device Driver]] code runs at a high privilege level, as does the rest of the [[Linux/Embedded/Kernel/Kernel|Kernel]], as it has full access to the processor address space and hardware registers.
	- It also can handle interrupt and DMA transfers.
	- It can make use of the sophisticated [[Linux/Embedded/Kernel/Kernel|Kernel]] infrastructure for synchronization and memory management.
- However, if there is something goes wrong in a buggy driver, it can go really wrong and bring the system down. 
	- Thus, the [[Device Driver]] should be as simple as possible, just providing information to applications where the real decisions are made.
- In [[Linux]], there are 3 main types of [[Device Driver]]
	- **character**: for unbuffered I/O with a rich range of functions and thin layer between the application code and the driver, which is the first choice when implementing custom device drivers.
	- **block**: an interface tailored for block I/O to and from mass storage devices, as there is a thick layer of buffering designed to make disk reads and writes as fast as possible.
	- **network**: similar to the block device but it is used for transmitting and receiving network packets rather than disk blocks.
## II. Device type
### 1. Character device
- These [[Character Device]]s are identified in the user space by a filename: if we want  to read from a [[UART]], we open the [[Device Node]], for example, the first serial port on the ARM Versatile Express would be `/dev/ttyAMA0`
	- For example, the driver is identified differently in the [[Linux/Embedded/Kernel/Kernel|Kernel]], using the major number for serial port is 204 and since 1 driver can handle more than 1 UART port, there is also a minor number.
		- The major number is `12-bit` long, while the minor number is `20-bit`.
		- When we open a [[Device Node]], the [[Linux/Embedded/Kernel/Kernel|Kernel]] will check to see whether the major and minor number fall into a range registered by the [[Device Driver]] of that type.
		- The [[Device Driver]] can extract the minor number to find out which hardware interface to use.
![[Pasted image 20260220220816.png]]
- The [[Device Node]] can be create in several ways
	- `devtmpfs`: the node that is create when the [[Device Driver]] registers a new device interface using a base name supplied by the driver and an instance number.
	- `udev | mdev`: the same as with `devtmpfs`, except that a user-space daemon program has to extract the device name from [[sysfs]] and create the node.
	- `mknod`: create static device nodes.
- To write a program that accesses a [[Device Driver]], we have to have some knowledge of how it works, as it is different from a file: the things we do with it change the state of the device.
- Notice that we should not use stream I/O functions such as `fread, fwrite` when calling the [[Device Driver]].
### 2. Block device
- With [[Block Device]], the major number is used to identify the [[Device Driver]] and the minor number is used to identify the partition.
	- In the case of the `mmcblk` driver, the ranges are 8 minor numbers per device (e.g. `0-7` for first device, `8-15` for second device, so on ...).
	- Meanwhile, the SCSI disk driver, known as `sd`, which is used to control a range of disks that use the SCSI command set, which includes SCSI, SATA, USB mass storage and [[UFS]], has the major number of 8 and ranges of 16 minor numbers per interface (or disk).
		- The [[Device Node]] named `sda` up to `sda15` are for the first interface.
![[Pasted image 20260220222553.png]]
- The user-space program can open and interact directly with a [[Block Device]] through the [[Device Node]], which is not a common thing to do, and is usually for performing administrative operations such as partitioning, formatting with a filesystem and mounting.
	- Once the filesystem is mounted, we interact with the [[Block Device]] indirectly via the files in that filesystems.
### 3. Network device
- Network devices are not accessed through [[Device Node]] and they do not have major or minor number.
	- Instead, a network device is allocated a name by the [[Linux/Embedded/Kernel/Kernel|Kernel]], based on string and an instance number, which, in the below example. create a network device name `net0`.
	- Some other common names are `lo, eth0, wlan0`.
	- Note that this is the name it starts off with, and the [[Device Manager]] such as `udev`, may change it to something else later on.
	![[Pasted image 20260220224056.png]]
- Usually, the network interface name is only used when configuring the network using utilities such as `ip` and `ifconfig` to establish the network address and route, and then, we can interact with the network driver via opening sockets, and let the network layer to decide how to route them to the right place.
- It is possible to access network devices directly from user space by creating a socket and using the `ioctl` commands.
## III. Finding the right device driver
- A typical embedded board is based on a reference design from the manufacturer with changes to make it suitable for a particular application.
	- It may have a temperature sensor attached via [[I2C]], lights and buttons connected via [[GPIO]] pins, and external [[Ethernet]] [[MAC]], a display panel via a MIPI interface, or many other things.
- If our job is to create a custom [[Linux/Embedded/Kernel/Kernel|Kernel]] to control all of that, we may have some choices
	- User-space code
	- [[Linux/Embedded/Kernel/Kernel|Kernel]] [[Device Driver]]
- If we want to use the [[Device Driver]], it is suggested to look for an available one first before trying to write a new one, we can look for it via
	- Manufacturer's website, or ask them for the code (not very worth)
	- Already support in our [[Linux/Embedded/Kernel/Kernel|Kernel]] version, since the current mainline [[Linux]] has supported thousands of drivers and there are many vendor-specific drivers in the vendor [[Linux/Embedded/Kernel/Kernel|Kernel]]s.
		- Begin by running `make menuconfig`, and search for the product name or number, or using `grep` through the code in the drivers directory.
	- Looking for online open-source drivers.
## IV. Device driver in user-space
- Before starting to write a [[Device Driver]], we should consider whether it is really necessary, since there are generic [[Device Driver]]s for many common types of devices that allow us to interact with hardware directly from user-space without having to write a line of [[Linux/Embedded/Kernel/Kernel|Kernel]] code.
- These drivers fall into 2 broad categories
	- Control through files in `sysfs`, e.g. GPIO, LED, ...
	- Serial buses that expose a generic interface through a device node, such as [[I2C]], [[SPI]], ...
### 1. GPIO
- **General Purpose I/O** ([[GPIO]]) is the simplest form of digital interface since it gives us direct access to individual pins, each of which can be configured as input or output.
	- GPIO can even be used to create higher level interfaces such as [[I2C]] or [[SPI]] by manipulating each bit in the software (a technique called bit banging, but limited by the resolution of timing and the speed of the software loops).
	- Most common use cases of GPIO are for reading push buttons and digital sensors and controlling LEDs, motors and relays
- Most [[SoC]]s have a lot of GPIO bits which are grouped together in GPIO registers, usually `32-bit` per register and on-chip GPIO bits are routed through to GPIO pins on the chip package via a multiplexer, known as pin mux.
	- There may be additional GPIO bits available off-chip in the power management chip, and in dedicated GPIO extenders, connected through [[I2C]] or [[SPI]] buses, and all of this diversity is handled by a [[Linux/Embedded/Kernel/Kernel|Kernel]] subsystem known as `gpiolib`, which is not actually a library but the infrastructure GPIO drivers use to expose IO in a consistent way.
- Application can interact with `gpiolib` through files in `/sys/class/gpio` directory
![[Pasted image 20260221104429.png]]
- To control a GPIO bit from user-space, we must first have to export it from [[Linux/Embedded/Kernel/Kernel|Kernel]] space, which we would do by writing the GPIO number to `/sys/class/gpio/export`, for example
![[Pasted image 20260221104547.png]]
![[Pasted image 20260221104724.png]]
	- The pin begins as an input by default, and to change it into output, we need to write `out` to the `direction` file.
	- The file `value` contains the current state of the pin, which is 0 or 1, and if the pin is an output, we can change the state by writing 0 or 1 to the `value`.
	- We can also remove a GPIO from user-space control by writing the GPIO number to `/sys/class/gpio/unexport`.
- In many cases, a GPIO input can be configured to generate an interrupt when it changes state, which allow us to wait for the interrupt rather than polling in an inefficient software loop.
	- If the GPIO bit can generate interrupts. the file name `edge` will exist, and initially, it has the value `none`, meaning that it does not generate interrupts, and to enable interrupts, we must set another values
		- `rising`: interrupt on rising edge
		- `falling`: interrupt on falling edge
		- `both`: interrupt on both rising and falling edges
		- `none`: no interrupt
	- We can wait for an interrupt using the `poll` function with `POLLPRI`  as the event, for example
	```sh
	$ echo 48 > /sys/class/gpio/export
	$ echo rising > /sys/class/gpio/gpio48/edge
	```
	![[Pasted image 20260221105838.png]]
### 2. LEDs
- LEDs are often controlled through a GPIO pin, but there is another [[Linux/Embedded/Kernel/Kernel|Kernel]] subsystem that offers more specialized control specific to the purpose.
- The `leds` kernel subsystem adds the ability to set the brightness, should the LED have that ability, and can handle LEDs connected in other ways rather than just simple GPIO pins.
	- It can be configured to trigger the LED on an event such as [[Block Device]] access or just a heartbeat to show that the device is actually working.
- Similar to [[GPIO]], LEDs are controlled through an interface in `sysfs`, in `/sys/class/leds`, each of which have names in the form `devicename:color:function`
![[Pasted image 20260221110425.png]]
![[Pasted image 20260221110445.png]]
- The `brightness` file controls the brightness of the LED can can be a number between 0 and `max_brightness`, and if the LED doesn't support the intermediate brightness, any non-zero value will turn it on and zero will turn it off.
- The file `trigger` lists the events that trigger the LED to turn on, the list of triggers implementation-dependent
	- The current selected trigger source is shown in the square bracket, and we can change it by writing one of other trigger source to the file.
		- If we want to control the LED fully via `brightness`, set `none` value.
		- If we set the trigger source to `timer`, there will 2 extra files appear that allow us to set the one and off times in `ms`
![[Pasted image 20260221110653.png]]
![[Pasted image 20260221110913.png]]
- If the LED has on-chip timer hardware, the blinking takes place without interrupting the CPU.
### 3. I2C
- [[I2C]] is a simple low speed 2-write bus that is common on embedded boards, typically used to access peripherals, which are not on the [[SoC]] board such as display controllers, camera sensors, GPIO extenders, ...
	- There are related standard called **SMBus** (system management bus) that is found on PCs, that is used to access temperature and voltage sensors
- [[I2C]] is a master-slave protocol, with the master being one or more host controllers on the [[SoC]]
	- Slave has `7-bit` address in normal mode and `11-bit` address in extended mode.
	- The bus speed is `100 KHz` in standard mode, `400 KHz` in fast mode and `1 MHz` in high speed mode.
- The protocol allows read and write transaction between the master and slave of up to 32 bytes, and usually the first byte is used to specify the register on the peripheral and the remaining bytes are the data read from or written to that register.
![[Pasted image 20260221111944.png]]
- The device interface provides a series of `ioctl` command that query the host controller and send `read | write` commands to [[I2C]] slaves, and there is a package called `i2c-tools` which uses this interface to provide basic command line tools to interact with [[I2C]] devices
	- `i2cdetec`: list the [[I2C]] adapters and probes the bus.
	- `i2cdump`: dumps data from all the registers of an I2C peripheral.
	- `i2cget`: read data from an [[I2C]] slave.
	- `i2cset`: write data to [[I2C]] slave.
- We can also use the `i2c-dev.h` from the `i2c-tools` package to interface with the [[I2C]] peripherals from user-space
![[Pasted image 20260221112335.png]]
### 4. SPI
- The **Serial Peripheral Interface** ([[SPI]]) bus is similar to that of [[I2C]], but it is a lot faster, up to `2-4 MHz`
	- It uses at least 4 wires: `SDI, SDO, SCK, CS` and in case of parallel connection we must have 1 `CS` wire for each different peripheral.
	- It is commonly used to connect to touchscreen sensors, display controller and serial NOR flash devices.
- As similar to [[I2C]], it is a master-slave protocol, with most [[Process]] implementing one or more host controllers.
- There is a generic [[SPI]] [[Device Driver]] which we can enable through the [[Linux/Embedded/Kernel/Kernel|Kernel]] configuration `CONFIG_SPI_SPIDEV`, to create a [[Device Node]] for each SPI controller which allows us to access SPI chips from user-space
![[Pasted image 20260221112842.png]]
## V. Writing a kernel device driver
- Only after we have exhausted all the user-space options above, we will find ourselves having to write a [[Device Driver]] to access a piece of hardware attached to our device.
- [[Character Device]] are the most flexible and should cover 90% of all our needs, network devices apply if we are working with a network interface, and [[Block Device]] are for mass storage.
### 1. Design a character device interface
- The main [[Character Device]] interface is based on a stream of bytes, as we would have with a serial port.
	- However, many other devices don't fit this description, a controller for a robot arm needs functions to move and rotate each joint.
- Luckily, there are other ways to communicate with [[Device Driver]]s than just `read | write`
	- `ioctl`: this function allows us to pass 2 arguments to our driver which can have any meaning that we like.
		- The first argument is a command which selects one of several functions in our driver.
		- The second argument is a pointer to a structure which serves as a container for the input and output parameters.
		- **However, `ioctl` is deprecated in the [[Linux/Embedded/Kernel/Kernel|Kernel]] and we will find it hard to get any drivers with new uses of `ioctl` accepted upstream, since it makes the [[Linux/Embedded/Kernel/Kernel|Kernel]] code and application code too interdependent and it is hard to keep both of them in step across [[Linux/Embedded/Kernel/Kernel|Kernel]] versions and architectures**.
	- `sysfs`: the preferred way now, a good example being the GPIO interface above.
		- The advantage of it is that it is self-documenting, so long as we choose descriptive names for the files. It is also scriptable because the file contain are ASCII strings.
		- However, the requirements for each file to contain a single value at a time make it hard to achieve atomicity if we need to change more than 1 value at a time.
	- `mmap`: we can get direct access to [[Linux/Embedded/Kernel/Kernel|Kernel]] buffers and hardware registers by mapping [[Linux/Embedded/Kernel/Kernel|Kernel]] memory into user-space, bypassing the [[Linux/Embedded/Kernel/Kernel|Kernel]], but we still need some [[Linux/Embedded/Kernel/Kernel|Kernel]] code to handle interrupts and DMA.
		- There is a subsystem that encapsulate this idea, known as `uio`, short for user I/O.
	- `sigio`: we can send a signal from a driver using the [[Linux/Embedded/Kernel/Kernel|Kernel]] function `kill_fasync()` to notify applications of an event such as input becoming ready or an interrupt being received.
		- By convention, signal SISO is used, but it could be anyone, **but the main problem is that it is difficult to write reliable signal handlers and so it remains a little-used facility**.
	- `debugfs`: this is another pseudo filesystem that represents [[Linux/Embedded/Kernel/Kernel|Kernel]] data as files and directories, similar to [[proc and sysfs]].
		- The main distinction is that `debugfs` must not contain information that is needed for the normal operation of the OS
		- It is for debug and trace information only, and is mounted as `mount -t debugfs /sys/kernel/debug`.
	- `proc`: [[proc and sysfs]]
	- `netlink`: this is a socket protocol family `AF_NETLINK` that creates a sockets which can links [[Linux/Embedded/Kernel/Kernel|Kernel]] space and user-space.
		- **It was originally created so that network tools could communicate with the [[Linux]] network code to access the routing tables and other details**.
		- It is also used by `udev` to pass events from the [[Linux/Embedded/Kernel/Kernel|Kernel]] to the `udev` daemon process.
		- It is rarely used in general device drivers.
### 2. Structure of a device driver
![[Pasted image 20260222112610.png]]
![[Pasted image 20260222112644.png]]
- At the end of the code, the 2 macros `module_init` and `module_exit` specify the functions to be called when the module is loaded and unloaded.
	- The point at which it becomes a [[Character Device]] by calling `register_chrdev`, passing a pointer to `struct file_operations` containing pointers to the 4 functions that the driver implements.
	- Why the `register_chrdev` tells the [[Linux/Embedded/Kernel/Kernel|Kernel]] that there is a driver with major number 42, it doesn't say anything about the type of driver it is, so it will not create an entry in `/sys/class`, and the [[Device Manager]] will not be able to create [[Device Node]]. Thus, the few lines of code later is used to create a device class `dummy`, and 4 devices that class called `dummy0 - dummy3`.
		- The result is the `/sys/class/dummy` directory, containing the `dummy0 - dummy3` subdirectories, each containing a file `dev`, with the major and minor number of the device. All of this is required for the [[Device Manager]] to create [[Device Node]] `/dev/dummy0 - /dev/dummy3`.
- The `exit` function has to release the resources claimed by the `init` function which, here, means freeing up the device class and major number.
### 3. Compile and load
- After writing the kernel code, we can copy it into the kernel source tree and modify the [[Makefile]] to build it, or we can compile it as a module out of the tree, as below
```sh
LINUXDIR := $(HOME)/MELP/build/linux

obj-m := dummy.o
all:
	make ARCH=arm CROSS_COMPILE=arm-cortex_a8-linux-gnueabihf -C $(LINUXDIR) M=$(shell pwd)
clean:
	make -C $(LINUXDIR) M=$(shell pwd) clean
```
- Set the `LINUXDIR` to the directory of the [[Linux/Embedded/Kernel/Kernel|Kernel]] for our target device that we will run the module one.
- The code `obj-m := dummy.o` will invoke the [[Linux/Embedded/Kernel/Kernel|Kernel]] build rule to take the source file `dummy.c` and create [[Kernel Module]] `dummy.ko`.
	- Note that the [[Kernel Module]] are not binary compatible between [[Linux/Embedded/Kernel/Kernel|Kernel]] releases and configuration, and the module will only load on the [[Linux/Embedded/Kernel/Kernel|Kernel]] it was compiled with.
- If we want to build a driver in the [[Linux/Embedded/Kernel/Kernel|Kernel]] source tree, the procedure is quite simple
	- Choose a directory appropriate to the type of driver we have, which is a basic [[Character Device]], so I would out `dummy.c` in `/drivers/char`.
	- Then, edit the [[Makefile]] in that directory and add a line to build the driver unconditionally as a module
	```sh
	obj-m += dummy.o
	```
- If we want to make the driver optional, we can add a menu option to the [[Kconfig]] file and make the compilation conditional on the configuration option.
### 4. Loading the module
- We can load, unload and list modules using the simple `insmod`, `lsmod`, `rmmod` commands.
```sh
$ insmod /lib/module/4.1.10/kernel/drivers/dummy.ko
$ lsmod
dummy 1248 0 - Live 0xbf00900
$ rmmod dummy
```
- If the modules is placed in a subdirectory in `/lib/modules/<kernel release>`, as in the example, we can create a module dependency database using the command `depmod`
![[Pasted image 20260222133635.png]]
- The information in `module.*` is used by the command `modprobe` to locate a module by name rather then the full path.
- The module dependency information is also used by the [[Device Manager]], `udev` to look for a module that has registered those IDs, similar to the product IDs of the newly connected hardware. If it found, it is loaded using `modprobe`.
## V. Hardware configuration
- The dummy driver demonstrates the structure of a [[Device Driver]], but it lacks interaction with real hardware since it only manipulates memory structures.
- [[Device Driver]] are usually written to interact with hardware and part of that is being able to discover the hardware in the first place, bearing in mind that it may be at different addresses in different configurations.
	- In some cases, the hardware provides the information itself.
	- Devices on a discoverable bus such as [[PCI]] or [[USB]] have a query mode with returns resource requirements and a unique ID.
		- The [[Linux/Embedded/Kernel/Kernel|Kernel]] matches the ID and possibly other characteristics with the [[Device Driver]] and match them over.
	- However, most of the hardware blocks on an [[SoC]] do not have such ID, and we have to provide the information ourselves in the form of a [[Device Tree]] or as C structure known as the platform data.
- In standard driver model for [[Linux]], [[Device Driver]] register themselves with the appropriate subsystem: [[PCI]], [[USB]], open firmware ([[Device Tree]]), platform device and so on.
	- **The registration includes an ID and a callback function called a probe function that is called if there is a match between the ID of the hardware and the ID of the driver**.
	- For [[PCI]] and [[USB]], the ID is based on the vendor and the product IDs of the devices, for [[Device Tree]] and platform devices, it is a name in ASCII string.
### 1. Hardware description
- Below is the implementation of hardware description of a [[Ethernet]] adapter using [[Device Tree]] and platform data
	- Device Tree
	![[Pasted image 20260222135727.png]]
	- Platform data
	![[Pasted image 20260222135820.png]]
### 2. Linking hardware with device drivers
- Below is a [[Device Driver]] module code for the above [[Ethernet]] adapter
![[Pasted image 20260222135949.png]]
![[Pasted image 20260222140007.png]]
- When the driver is initialized, it calls `platform_driver_register()`, pointing to `struct paltform_driver`, in which there is a callback to a probe function, a driver name `smc91x`, and a pointer to `struct of_device_id`
- If this driver has been configured by the [[Device Tree]], the [[Linux/Embedded/Kernel/Kernel|Kernel]] will look for a match between the `compatible` property of the [[Device Tree]] node and the string pointed to by the compatible structure element, and for each match, it calls the `probe` function.
- On the other hand, if it was configured through `platform data`, the `probe` function will be called for each match on the string pointed to by the `driver.name`
	- This `probe` function will extract information about the interface
		- The calls to `platform_get_resource()` extract the memory and `irq` information from wither the [[Device Tree]] or the platform data, and it is up to the driver to map the memory and install the interrupt handler.
		![[Pasted image 20260222142037.png]]
		![[Pasted image 20260222142129.png]]
- [[Device Tree]] allow us to configure more than just basic memory ranges and interrupts, however. There is a section of code in the `probe` function that extracts optional parameters from the [[Device Tree]], for example it get the `register-io-width` property
![[Pasted image 20260222142255.png]]
- The main thing to remember is that drivers should register a `probe` function and enough information for the [[Linux/Embedded/Kernel/Kernel|Kernel]] to call the `probe` as it finds matches with the hardware it knows about.
	- The linkage between the hardware described by the [[Device Tree]] and the [[Device Driver]] is through the `compatible` property.
	- The platform data and the [[Device Driver]] is linked via the name.