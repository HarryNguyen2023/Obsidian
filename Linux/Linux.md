## I. Overview
![[Pasted image 20250819214252.png]]
- The popularity of the [[Linux]] OS in every devices around us must absolutely associate with the ==Moore's Law==
`The density of components on a chip will double about every 2 years'
, which allows more complex application in combination with lower cost.
- There are some points that even more drive the adoption of [[Linux]]
	- ==Include necessary functionalities==
		- Good scheduler
		- Good network stack
		- Support [[USB]], [[Wifi]], [[Bluetooth]], ...
		- Has many kinds of storage media
		- Good support for multi-media devices
	- ==Support a wide range of processor architecture==: [[ARM]], [[MIPS]], [[x86-64]] and [[PowerPC]]
	- Open-source, allow flexible adjustments for the original code.
	- Has a large active community, which keeps it up-to-date with latest technologies.
- [[Linux]] should only be chosen to be the OS of your project only when
	- Have at least a 32/64-bit processor and a lot more memory
		- At least 16 MiB RAM
		- At least 8 MiB flash memory.
		- Debug port ([[RS-232]])
		- Loading software interface ([[JTAG]], [[microSD]], [[USB]], ...)
	- Programmers have the right skill set and understanding of the system
	- [[Real-time]] system can be handled by [[Linux]] if taken care strictly.
- The players behind the development of [[Linux]]
	- The open-source community
	- CPU architectures designers ([[ARM]], [[x86-64]], ...)
	- [[SoC]] vendors (Atmel, Broadcom, Intel, Qualcomm, Texas Instrument, ...)
	- Board vendors and OEMs: take the reference design from [[SoC]] vendors and build them into specific products (Apple, Samsung, Cisco, ...)
- Since the [[SoC]] vendors tend to actively develop open-source components only for their latest chips, meaning that support for any chip more then a couple of years old will be frozen and not receive any updates
	=> ==Most embedded designs are based on old versions of software, and may not receive security fixes, performances enhancements, or features that are in newer versions==.
## II. Project lifecycle
- An [[Linux]] embedded project may consists of these following phases
	- Set up the development environment and create a working platform for later phases.
	- System architecture and design choices selection
	- Writing embedded applications code
	- Debugging and optimizing performance
## III. Elements of embedded Linux
- [[Toolchain]]: consists of the [[Compiler]] and other tools needed to create code for your target device.
- [[Bootloader]]: Necessary to initiate the board and to load and boot the [[Linux]] [[Linux/Embedded/Kernel/Kernel]].
- [[Linux/Embedded/Kernel/Kernel]]: The heart of the OS, managing the resources and interfacing with the hardware and the user-space applications.
- [[Root Filesystem]]: Contains the libraries and programs that are run once the [[Linux/Embedded/Kernel/Kernel]] has completed its initialization.
## IV. License
- ==Open-source== software, apart from the meaning that you can develop and deploys systems for no charge, you can free to obtain the source code and modify it in any way you see fit and redeploy it in other systems.
- Open-source [[License]] fall broadly into 2 categories
	- [[GPL]] (**General Public [[License]]**): Your end users can obtain and modify our software, given that they do not modify the terms of the [[License]].
	- [[BSD]] (**Berkeley Software Distribution**): you can do whatever you want with the code, given that you do not modify the terms of the [[License]] in any way.