## I. Overview
![[Pasted image 20250901144644.png]]
- The [[Bootloader]] has 2 main tasks
	- Booting the system up.
	- Loading the [[Linux/Embedded/Kernel/Kernel|Kernel]] and transfer the system control to it.
- In fact, in the 1st job, we only need to get as much of the system working as it needed to load the [[Kernel]].
- During the initialization of the board after the **power-on-reset** , The system is in a very minimal state
	- The [[DRAM]] controller will have not been configured so storage accessed via **NAND** flash controllers, **MMC** controllers and so on, are also not usable.
	- ==The only resource operational at the beginning are a single CPU core and some on-chip static memory==.
=> ==System bootstrap consists of several phases of code==, each bringing more of the system in operation.
- The early boot phase stops when the interfaces required to load the [[Kernel]] are working, which includes main memory and the peripherals used to access the [[Kernel]] and other images.
	- The final act of the [[Bootloader]] is to load the [[Kernel]] into RAM and create an execution environment for it.
	- The detail of the interface between the [[Bootloader]] and the [[Kernel]] is architecture-specific, but in all case, it means 
		- **Passing a pointer to the information about the hardware system of the board**.
		- Passing a [[Kernel]] [[CLI]] containing essential information for [[Linux]].
- Besides, a subsidiary job of the [[Bootloader]] is to provide a maintenance mode for updating boot configurations, loading new boot images into memory and maybe running diagnostic, which is usually controlled by simple [[CLI]] via a serial interface such as [[UART]] or [[RS-232]].
## II. Booting sequence
![[Pasted image 20250901150335.png]]
- In more simple systems, such as some 16/32-bit [[MCU]]s, which imply the **linear addressable storage medium** such as NOR flash, we only need to place the [[Bootloader]] in non-volatile memory at the **reset vector** of the processor
	- During **power-on-reset**, there will be a jump instruction from the reset vector to the start of the [[Bootloader]] code.
	- From that point, it can initialize the memory controller so that the main memory, the DRAM, become available and copies itself into DRAM.
	- Once fully operational, it will load the [[Kernel]] from flash memory into DRAM and transfer control to it.
- On the other hand, the complex [[SoC]] nowadays, require a more modulable [[Bootloader]], which mainly includes 3 phases
### 1. ROM code
![[Pasted image 20250901153133.png]]
- Due to the lack of reliable external memory, the code that runs immediately after a **power-on-reset** has to be stored on-chip in the [[SoC]], which is known as the [[ROM code]].
- The [[ROM code]] can make very few assumption about any hardware that is not on the chip, because it will be different from one design to another, which is applied even to the DRAM chips used for the main system memory.
- Thus, the only RAM that the ROM code has access is the small amount of SRAM found in most [[SoC]] designs, whose size ranges from `4-a few hundred KiB` .
- The [[ROM code]]'s task is to load a small chunk of code from one of several preprogrammed locations (**may be decided by jump jack on board**) into the SRAM, which can be
	- The first few pages of NAND flash memory
	- Flash memory connected via [[SPI]]
	- From the first sector of the [[MMC]] device (eMMC chip or [[microSD]])
	- A file name **MLO** on the first partition of the [[MMC]] device.
	- If all the above reading fails, it will try reading a byte stream from [[Ethernet]], [[USB]] or [[UART]], which is mainly provided as a means of loading code into flash memory during production rather than for use in normal operation.
- Then the ROM code jump to the beginning of the just loaded code in the on-chip memory.
### 2. Secondary Programmable Loader (SPL)
![[Pasted image 20250901154511.png]]
- The [[SPL]] must set up the memory controller and other essential parts of the system preparatory to loading the **Third Stage Program Loader** ([[TPL]]) into the main memory or the DRAM.
- The functionality of the [[SPL]] is limited by size, which will
	- Read a list of storage devices, similar to the [[ROM code]]
	- Use preprogrammed offsets from the start of a flash device, or a well-known name `u-boot.bin`.
- The [[SPL]] usually doesn't allow the user interaction but it may print version information and progress messages to the console.
- The [[SPL]] may be open-source such as the **TI x-loader** from Texas Instrument or the **AT91Bootstrap** from Atmega, but it is quite common for it to contain proprietary code that is supplied by the manufacturer as a binary blob.
- At the end of the [[SPL]], the [[TPL]] has presented in DRAM, and the [[SPL]] can make jump to that area.
### 3. TPL
![[Pasted image 20250901155636.png]]
- At last, we are running a full [[Bootloader]] like [[U-Boot]] or [[BareBox]], or [[GRUB]]
- Usually, there is a simple [[CLI]] that will let us perform maintenance tasks such as loading new boot and kernel images into flash storage, loading and booting a [[Kernel]] and there is a way to load the [[Kernel]] automatically without user intervention.
- At the end of the [[TPL]], there is a [[Kernel]] in memory, waiting to be started, and the embedded [[Bootloader]] disappear from memory once the [[Kernel]] is running and perform not further part in the operation of the system.
## III. UEFI booting
- Most embedded [[x86-64]] PC and some [[ARM]] designs have firmware based on the **Universal Extensible Firmware Interface** ([[UEFI]]) standard, in which the boot sequence in general also consists of 3 phases
### 1. Phase 1
- The processor load the [[UEFI]] boot manager firmware from flash memory, such as
	- NOR flash memory
	- [[SPI]] flash memory.
- The boot manager is equivalent to the [[SPL]], but may allow user interaction through a text-based or graphical interface.
### 2. Phase 2
- The boot manager loads the boot firmware from the **EFI System Partition** ([[ESP]]) or a hard disk or SSD, or from a network server via PXE boot.
- If loading from a local disk drive, the [[ESP]] is identified by a well-known GUID value of `C12A7328-F81F-11D2-BA4B-00A0C93EC93B`.
	- The partition should be formatted with the [[FAT32]] format.
	- The [[TPL]] should be in a file name `<efi_system_partition>/boot/boot<machine_type_short_name>.efi`, for example `/efi/boot/bootx64. efi`.
### 3. Phase 3
- The [[TPL]] in this case has to be a [[Bootloader]] that is capable of loading a [[Linux]] [[Kernel]] and an optional [[Ramdisk]] into memory, which common choices are
	- [[GRUB]] 2: 
		- This is the **GNU Grand Unified Bootloader** version 2, and it is the most commonly used [[Linux]] [[Bootloader]] on PC platforms.
		- Under the [[GPL]]v3, which make it incompatible to secure booting, since the [[License]] requires the boot keys to be supplied with the code.
	- [[gummiboot]]: A simple [[UEFI]] compatible [[Bootloader]] which has since been integrated into `systemd`, and is licensed under L[[GPL]]v2.1
## IV. Moving from bootloader to kernel
- When the [[Bootloader]] transfer the control to the [[Linux/Embedded/Kernel/Kernel]], it has to pass some basic information to the [[Linux/Embedded/Kernel/Kernel]], which may include some of the following
	- On [[PowerPC]] or [[ARM]] architectures: a number unique to the type of the [[SoC]].
	- Basic detail of the hardware detected so far, including at least the size and location of the physical RAM and the CPU clock speed.
	- The [[Kernel]] [[CLI]], which control the behavior of [[Linux]] setting.
	- Optionally, the location and size of the [[Device Tree]]
	- Optionally, the location and size of an initial [[Ramdisk]].
- The way these information is passed is dependent on the architecture and has changed in recent years
	- For [[PowerPC]], the [[Bootloader]] simply used to pass a pointer to a board information structure.
	- With [[ARM]], 
		- It passed a pointer to list of **A tags** in the past, which leave the bulk of information to be discovered at runtime or hard-coded into the [[Kernel]] as `platform data`.
		- At the presence, pass the pointer to the [[Device Tree]].
## V. Bootloader selection
![[Pasted image 20250902140509.png]]
- The selection of a [[Bootloader]] must consider the
	- Simplicity
	- Customizable with lots of sample configurations for common development boards and devices.
- Here, we will take a look at 2 type of [[Bootloader]]
	- [[U-Boot]]: supports a good number of processor architectures and a large number of individual boards and devices with a good community support.
	- [[BareBox]]: having the same root as [[U-Boot]], but takes a new approach for [[Bootloader]].
