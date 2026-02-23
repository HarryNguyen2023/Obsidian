## I. Overview
![[Pasted image 20250906112254.png]]
- The [[Linux]] [[Kernel Module]] is a dynamically loadable piece of code that can be added to or removed from the [[Linux]] [[Linux/Embedded/Kernel/Kernel|Kernel]] at runtime without requiring a system reboot.
- Since the [[Linux]] [[Linux/Embedded/Kernel/Kernel|Kernel]] is a [[Monolithic Kernel]], meaning it runs as a single large program in a privileged mode, to keep it lightweight and flexible, not all functionality is compiled directly into the [[Linux/Embedded/Kernel/Kernel|Kernel]] image. Instead, the [[Kernel Module]] is a good mechanism to allow for modularity of the [[Linux/Embedded/Kernel/Kernel|Kernel]] by enabling
	- **Dynamic Extension**: Add or remove functionality (e.g. [[Device Driver]] for new hardware) without having for recompile or reboot the [[Linux/Embedded/Kernel/Kernel|Kernel]].
	- **Reduce Memory Footprint**: Only load modules when needed, saving memory compared the the fully static [[Linux/Embedded/Kernel/Kernel|Kernel]].
	- **Customizability**: Allow the fast development of new hardware, file systems, or protocol without having to modify the core kernel.
	- **Ease of development**: can write and test kernel code as modules without having to alter the main [[Linux/Embedded/Kernel/Kernel|Kernel]] source, which reduce the risk of error.
- The main use case of the [[Linux]] [[Kernel Module]] are
	- [[Device Driver]] (e.g. [[GPU]], [[USB]] devices, [[NIC]]s)
	- File system (e.g. ext4, NTFS)
	- Network protocol support (e.g. IPv6 extensions)
	- Debugging or monitoring tools (e.g. [[System Call]] tracing)
- The key characteristics of the [[Kernel Module]] are
	- **Dynamic loading/unloading**: modules are loaded using `insmod` or `modprobe`, and unloaded by `rmmod`, during runtime
	- **Kernel space execution**: [[Kernel Module]] runs inside of the kernel space, with full privileged access to hardware and kernel data structures, requiring careful programming to avoid crashes or security issues.
	- **File format**: Modules are typically object files in the [[ELF]] format with a `.ko` suffix.
	- **Licensing**: Modules often use the [[GPL]], but proprietary modules are possible, though they may face compatibility or legal restrictions.
## II. Structure
### 1. Header files
- Essential header like `<linux/module.h` or `<linux/kernel.h>` must be included.
- Other headers depending on functionality (e.g. `<linux/fs.h>`, or `<linux/netdevice.h>`)
### 2. Initialization functions
- This function is used to initialize resources, register drivers, or hardware, and defined by using `module_init()` macro, which will be called when the module is loaded
```c
static int __init my_module_init(void) {
    printk(KERN_INFO "Module initialized\n");
    return 0;
}
```
### 3. Cleanup function
- This function is used to release resources, unregisters drives and clean up state, and defined by the `module_exit()` macro, which will be called when the module is unloaded
```c
static void __exit my_module_exit(void) {
    printk(KERN_INFO "Module unloaded\n");
}
```
### 4. Module metadata
- Some macros such as `MODULE_LICENSE(), MODULE_AUTHOR(), MODULE_DESCRIPTION()` are used to provide metadata of the [[Kernel Module]]
```c
MODULE_LICENSE("GPL");
MODULE_AUTHOR("Harry Nguyen");
MODULE_DESCRIPTION("A simple kernel module");
```
## III. Building the kernel module
- To develop and build the [[Kernel Module]], we need
	- **Kernel header**: Install the headers for the target [[Linux/Embedded/Kernel/Kernel|Kernel]] version (e.g. `linux-headers-$(uname -r)` on Debian-based system)
	- **[[Makefile]]**
```makefile
obj-m += mymodule.o
all:
    make -C /lib/modules/$(shell uname -r)/build M=$(PWD) modules
clean:
    make -C /lib/modules/$(shell uname -r)/build M=$(PWD) clean
```
- When typing `make`, it will generate the `mymodule.ko` file.
## IV. Interaction with kernel
- [[Kernel Module]] interacts with the kernel via
	- **Kernel symbols**: [[Kernel Module]] can use exported kernel functions (e.g. `printk` or `kmalloc`), in which the `/proc/kallsyms` file list available symbols
	- **Device Registration**: Module registers devices with the kernel (e.g. using `regster_chrdev` for character devices).
	- **Interrupt**: Modules can handle hardware interrupts using functions like `request_irq()`.
	- **Sysfs and Procfs**: Modules can expose information or control via `/sys` or `/proc`.
## V. Development process
- The development of the [[Kernel Module]] requires caution due to their privileged execution
	- **Stability**: A bug in the [[Kernel Module]] will crash the whole kernel
	- **Security**: Modules run in kernel space, so vulnerabilities can compromise the whole system.
		- On the newer [[Linux/Embedded/Kernel/Kernel|Kernel]], it requires [[Digital Signature]] of the [[Kernel Module]] to prevent loading untrusted modules
		- Only users with root right can load/unload the modules, reducing the unauthorized access risks.
	- **Concurrency**: Modules must also handle concurrent access using [[Spinlock]] or [[Mutex]]
	- **Memory management**: It must use kernel-specific functions like `kmalloc` or `kfree` for memory allocation instead of the standard C library functions.
	- **Debugging**: Tools like `printk, kdb, ftrace` help debugging modules, as the kernel logs `dmesg` are critical for troubleshooting.

