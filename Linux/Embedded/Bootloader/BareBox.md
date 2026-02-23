## I. Overview
- [[BareBox]] has the same root as [[U-Boot]] and considered as [[U-Boot]]v2 in the early days, but it actually takes a new approach to [[Bootloader]].
- [[BareBox]] aims to combine the best part of [[U-Boot]] and [[Linux]], including a [[POSIX]] like [[API]] and mountable filesystems.
## II. Using BareBox
### 1. Getting BareBox
- We are recommended to clone the [[BareBox]] from its official [[Git]] archive and checkout to our dedicated version
```sh
$ git clone git://git.pengutronix.de/git/barebox.git
$ cd barebox
$ git checkout v2014.12.0
```
### 2. Building BareBox
- Similar to the latest release of [[U-Boot]], [[BareBox]] has applied [[Kconfig]] for a long time, and there are default configuration file in `arch/[architecture]/configs`
- Suppose we want to use [[BareBox]] as the [[Bootloader]] for [[BeagleBone]] board, we will need the [[SPL]] and the [[TPL]] binary
```sh
# Build MLO
$ make ARCH=arm CROSS_COMPILE=arm-cortex_a8-linux-gnueabiomap3530_beagle_xload_defconfig
$ make ARCH=arm CROSS_COMPILE=arm-cortex_a8-linux-gnueabi

# Build BareBox TPL
$ make ARCH=arm CROSS_COMPILE=arm-cortex_a8-linux-gnueabiomap3530_beagle_defconfig
$ make ARCH=arm CROSS_COMPILE=arm-cortex_a8-linux-gnueabi

# Copy both to the microSD
$ cp MLO /media/boot/
$ cp barebox-flash-image /media/boot/barebox.bin

# Then insert the microSD to the board and power up
```
- Compare to [[U-Boot]], [[BareBox]] lacks of the hardware supports, but actually rising as a viable alternative to [[U-Boot]] in the future of [[Bootloader]].
