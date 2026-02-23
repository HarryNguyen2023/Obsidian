## I. Overview
![[Pasted image 20251208151110.png]]
- A [[System Call]] is a controlled entry point into the [[Linux/Embedded/Kernel/Kernel|Kernel]], allowing a process to request that the kernel perform some action on the process's behalf. The [[Linux/Embedded/Kernel/Kernel|Kernel]] makes a range of services accessible to programs via providing [[System Call]] [[API]].
- Here some important points
	- A [[System Call]] changes the processor state from user mode to kernel mode, so that the [[CPU]] can access protected kernel memory.
	- The set of [[System Call]] is fixed, and each of them is identified by a unique number, which is normally not visible to the programs, which identify [[System Call]] by name.
	- Each [[System Call]] may have a set of arguments that specify information to be transferred from user space to the kernel space and vice versa.
## II. Operation
- From a programming point of view, invoking a [[System Call]] looks much like calling a C function. However, behind the scenes, many steps occur during the execution of a [[System Call]].
	1. The application program makes a [[System Call]] by invoking a wrapper library function.
	2. The wrapper function must make all of the [[System Call]] arguments available to the [[System Call]] `trap` handling routine, which is passed by the wrapper function via stack, but the [[Linux/Embedded/Kernel/Kernel|Kernel]] expects them in specific registers, so that the wrapper function copies the arguments to these registers.
	3. Then, the wrapper function copies the [[System Call]] ID into a specific CPU register `%eax`
	4. The wrapper function, next, executes a `trap` machine instruction `int 0x80`, which cause the processor to switch from user mode to kernel mode and execute code pointed to by location `0x80` to the system trap's vector.
		- Actually, for modern `x86_64` system, the processors use the `syscall` processor instruction.
	5. In response to the trap location `0x80`, the [[Linux/Embedded/Kernel/Kernel|Kernel]] invokes its `system_call()` routine to handle the trap.
		1. Save the registers value onto the [[Linux/Embedded/Kernel/Kernel|Kernel]] stack.
		2. Check the validity of the [[System Call]] number.
		3. Invokes the appropriate [[System Call]] service routine, in the `sys_call_table`
			1. Check the validity of the arguments
			2. The service routine then performs required task, which may involve modifying values at address specified in the given arguments and transferring data between user memory and the kernel memory `I/O operations`.
			3. Return the result status to the `system_call ()` routine.
	6. If the return value of the system call service routine indicated an `error`, the wrapper function sets the global variable `errno` using this value, and then return to the caller, providing an return value indicating the success or failure of the [[System Call]].
