## I. Overview
- There have been several well-publicized security flaws that may cause serious consequences for embedded [[Linux]] devices that are currently deployed, so that it is highly desirable to have a mechanism to update devices in the field so that we may fix security problems as they arise, as well as fixing bugs and updating other features.
- Any update mechanism must be
	- **robust**: it must not render the device inoperable.
		- Atomicity can be achieved by having duplicate of the things we want to update and switching to the new copy when safe to do so.
	- **failsafe**: it must handle interrupted updates gracefully.
		- Failsafe requires there to be mechanism to detect a failed update, such as a hardware [[Watchdog Timer]], and a known good copy of software to fall back on.
	- **secure**: must not allow unauthorized updates, otherwise it will become an attack mechanism.
		- Security can be achieved in the case of updates, that are local and attended through authentication by password or PIN code
		- But if the update is remote and automatic, some level of authentication via the network is required, such as a secure [[Bootloader]] and signed update binaries.
- Some components are easier to update then others.
	- The [[Bootloader]] is very difficult to update since there are usually hardware constraints that mean there can only be one [[Bootloader]] and so there cannot be a backup of the update fails.
	- On the other hand, [[Bootloader]] are not often cause of runtime bugs, and the best advice is to avoid [[Bootloader]] update in the field.
## II. Granularity: file, package or image ?
- This is a big question in [[Software Update]], depends on our overall system design and our desired level of robustness.
- File update can be made atomic: the technique is to write the new content to a temporary file in the same filesystem and then use the [[POSIX]] `rename` function to move it over the old file
	- This works because rename is guaranteed to be atomic, but this only one part of the problem because there will be dependencies between files which need to be considered.
- Updating at the level of packages (`RPM`, `dpkg`, or `ipk`) is a better option, assuming that we have a runtime package manager, which is how desktop distribution =s have been doing for years.
	- The [[Package Manager]] has a database of updates and packages has an update script that is designed to make sure the package update is atomic.
	- The great advantage is that we can update existing packages, install new ones and delete obsolete ones with ease.
	- If we are using a [[Root Filesystem]] that is mounted as read-only. we will have to temporarily remount read-write while updating, which opens up a small window for corruption.
	- [[Package Manager]] do have downsides as well, as they are not able to update [[Linux/Embedded/Kernel/Kernel|Kernel]] or other images in raw flash memory
		- After devices have been deployed and updated several times, we may end up with a large number of combinations of packages and package version, which will complicate QA for each new update cycle.
		- [[Package Manager]] is not the bulletproof in the event of power failure during update.
- The last option is to update the whole system images:
	- The [[Linux/Embedded/Kernel/Kernel|Kernel]]
	- The [[Root Filesystem]]
	- User applications and so on.
## III. Atomic image update
- In order to make the update atomic, we need 2 things: 
	- A second copy of the OS that can be used during the update, may be exactly the same as the first, resulting in the full redundancy of the current OS, or maybe a small OS dedicated to update the main one.
	- A mechanism in the [[Bootloader]] to select which copy of the operating system to load.
### 1. Full OS copy
![[Pasted image 20260220135620.png]]
- Initially, the boot flag is not set, so the [[Bootloader]] loads copy 1.
	- To install an update, the updater application, which is part of the OS, overwrites copy 2.
	- When complete, it sets the boot flag and reboots.
	- Now, the [[Bootloader]] will load the new OS, and when the further update is installed, the updater in copy 2 overwrites copy 1 and clears the boot flag so we will ping-pong between 2 copies.
- If an update fails, the boot flag is not changed and the last good OS is used.
	- Even if the update consists of several components, a [[Linux/Embedded/Kernel/Kernel|Kernel]] image, a DTB, a [[Root Filesystem]] and a system application filesystem, the whole update is atomic because the boot flag is only updated when all updates are completed.
- The main drawback of this scheme is that it requires storage for 2 copies of the OS which in some cases is very expensive on small embedded systems.
### 2. Minimal update OS
- We can reduce storage requirements by keeping a minimal OS purely for updating the main one
![[Pasted image 20260220140216.png]]
- When we want to install an update, set the boot flag and reboot.
	- Once the recovery OS is running, it starts the updated which overwrites the main OS images.
	- When done, it clears the boot flag and reboot again, this time loading the new main OS.
	- The recovery OS is usually a lot smaller then the main OS.
		- In fact, this is the scheme adopted by Android, in which the main OS is several hundred of `MB`, but the recovery mode OS is a simple `ramdisk` of only a few `MB`.