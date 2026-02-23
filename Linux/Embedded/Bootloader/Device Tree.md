## I. Overview
- [[Device Tree]] is a flexible way to define the hardware components of a computer system.
- It is normally loaded by the [[Bootloader]] and passed to the [[Linux/Embedded/Kernel/Kernel|Kernel]], although it is possible to bundle the [[Device Tree]] with the [[Linux/Embedded/Kernel/Kernel|Kernel]] image itself to cater the [[Bootloader]] that are not capable of handling them separately.
- The [[Device Tree]] format has been invented by **Sun Microsystems**, and then formalized as the **Open Firmware** specification, [[IEEE1275-1994]] standard.
## II. Operation
- The [[Linux]] [[Linux/Embedded/Kernel/Kernel|Kernel]] contains a large number of [[Device Tree]] source file in `arch/$ARCH/boot/dts` and in [[U-Boot]] source code in `arch/$ARCH/dts`.
- The [[Device Tree]] represents a computer system as a collection of components joined together in a hierarchy, like a tree.
	- Begins with a **root node**, represented by a forward slash `/` and contains subsequent nodes representing the hardware of the system.
	- Each node has a name and contains a number of properties in the form `name = "value"`.
```json
/dts-v1/; 
/{
	model = "TI AM335x BeagleBone";
	compatible = "ti,am33xx";
	#address-cells = <1>;
	#size-cells = <1>;
	cpus {
		#address-cells = <1>;
		#size-cells = <0>;
		cpu@0 {
			compatible = "arm,cortex-a8";
			device_type = "cpu";
			reg = <0>;
		};
	};
	memory@0x80000000 {
		device_type = "memory";
		reg = <0x80000000 0x20000000>; /* 512 MB */
	};
};
```
- It is common convention that the names of nodes include an @ followed by an address that distinguishes them from any other in the same system.
- The property `compatible` is used by [[Linux]] [[Linux/Embedded/Kernel/Kernel|Kernel]] to match against the string exported by the [[Device Driver]] in a `struct of_device_id`.
	- ==It combines the name of the manufacturer and the component name to avoid the confusion of similar devices made by different manufacturers==.
	- It is also quite common to have more than 1 value for the `compatible` property, when there is more than 1 driver that can handle this device.
- The property `device_type` is used to describe the class of device, which the node name is often derived from the `device_type`
### 1. Reg property
- The `reg` property refers to the range of units in register space, which consists of 2 value representing the start address and the size (length) of the range, both are written down as 0 or more 32-bit integers called **cells**.
- There are also other properties associated with the `req`
	- `#address-cells`: number of **cells** required to represent the start address
	- `#size-cells`: number of **cells** required to represent the size of the range.
```json
/ {
	#address-cells = <2>;
	#size-cells = <2>;
	memory@80000000 {
		device_type = "memory";
		reg = <0x00000000 0x80000000 0 0x80000000>;
	};
}
```
- The above example represents a device with 64-bit addressing, thus both the `#address-cells` and the `#size-cells` must be 2.
- Or in the root node example,
	- For CPU, like in a quad core device, they might be addressed as 0-3, and thought as 1 dimensional array without any depth so the `#address-cells = 1` and the `#size-cells = 0`.
	- For memory, it is a 32-bit device memory register, thus the `#address-cells = 1` and the `#size-cells = 1`.
### 2. Phandles & Interrupts
- The above examples assumes that there is a single hierarchy of components, whereas, in fact there are several.
- Besides, there are also data connections between a component and other parts of the system, for example to an interrupt controller, to a clock source and to a voltage regulator. We use the `phandles` to represent these connections.
```json
/dts-v1/;
{
	intc: interrupt-controller@48200000 {
		compatible = "ti,am33xx-intc";
		interrupt-controller;
		#interrupt-cells = <1>;
		reg = <0x48200000 0x1000>;
	};
	serial@44e09000 {
		compatible = "ti,omap3-uart";
		ti,hwmods = "uart1";
		clock-frequency = <48000000>;
		reg = <0x44e09000 0x2000>;
		interrupt-parent = <&intc>;
		interrupts = <72>;
	};
}
```
- Looking at the serial node in the above example, it has an `interrupt-parent` property which ==references the interrupt controller it is connected to==, by using its label, which is the `phandle`.
- The interrupt-controller node has the special property `#interrupt-cells` which tells how many 32-bit values are needed to represent an interrupt line
	- In the above example, we only have `interrupts = <72>` giving the IQR line number, but it is common to use additional values to characterize the interrupt, like `1 = low-to-high edge triggered, 2 = high-to-low edge triggered`.
### 3. Include files
- A lot of hardware is common between [[SoC]]s of the same family and between boards using the same [[SoC]], which is reflected in the [[Device Tree]] by splitting out common sections into `include` files, usually with the extension `.dtsi`.
- For example, looking at the `am335x-boneblack.dts` in the [[Linux/Embedded/Kernel/Kernel|Kernel]]
```json
#include "am33xx.dtsi"
#include "am335x-bone-common.dtsi"
```
- It may also contains normal C macros
```json
#define PULL_DISABLE (1 << 3)
#define INPUT_EN (1 << 5)
#define SLEWCTRL_SLOW (1 << 6)
#define SLEWCTRL_FAST 0
```
- All of these are resolved if the [[Device Tree]] sources are built using [[Linux/Embedded/Kernel/Kernel|Kernel]] [[Kbuild]], which first runs them through the C pre-processor `cpp`, where the `#include` and `#define` statements are processed into plain text, that is suitable for the [[Device Tree]] [[Compiler]]
- ==When files are included in this way, the node are overlaid on top of 1 another to create a composite tree in which the outer layer extend or modify the inner ones==.
```json
mmc1: mmc@48060000 {
	compatible = "ti,omap4-hsmmc";
	ti,hwmods = "mmc1";
	ti,dual-volt;
	ti,needs-special-reset;
	ti,needs-special-hs-handling;
	dmas = <&edma 24 &edma 25>;
	dma-names = "tx", "rx";
	interrupts = <64>;
	interrupt-parent = <&intc>;
	reg = <0x48060000 0x1000>;
	status = "disabled";
};
```
- In the `am335x-bone-common.dtsi`, which includes the above [[Device Tree]], the same node is referenced by its `phandle`
```json
&mmc1 {
	status = "okay";
	bus-width = <0x4>;
	pinctrl-names = "default";
	pinctrl-0 = <&mmc1_pins>;
	cd-gpios = <&gpio0 6 GPIO_ACTIVE_HIGH>;
	cd-inverted;
};
```
- Here, the `mmc1` is enabled with `status = "okay"` because it has the physical [[MMC]]1 device, and the `pinctrl` is established.
- Then, in the `am335x-boneblack.dts`, we will see another reference to `mmc1` which associates it with a voltage regulator
```json
&mmc1 {
	vmmc-supply = <&vmmcsd_fixed>;
};
```
- ==Thus, layering the [[Device Tree]] source files gives flexibility and reduces the need for duplicated code==.
### 4. Device tree compilation
- Since the [[Bootloader]] and the [[Linux/Embedded/Kernel/Kernel|Kernel]] require a binary representation of the [[Device Tree]], it has to be compiled using the [[Device Tree]] [[Compiler]] `dtc`, whose result is a file ending with `.dtb`, as [[Device Tree]] binary or [[Device Tree]] blob.
- There is a copy of the `dtc` in the [[Linux]] source, in `scripts/dtc/dtc`, and it is also available as a package on many [[Linux]] distribution, which can be used to compile a simple [[Device Tree]]
```sh
$ dtc simpledts-1.dts -o simpledts-1.dtb
DTC: dts->dts on file "simpledts-1.dts"
```
- Notice that the `dtc` ==does not give helpful error messages and it makes no checks other than on the basic syntax of the language==, which means that debugging a typing error in a source file can be a lengthy business.
- To build more complex [[Device Tree]], we must use the [[Linux/Embedded/Kernel/Kernel|Kernel]] [[Kbuild]].