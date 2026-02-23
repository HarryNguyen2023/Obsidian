## I. Overview
![[Pasted image 20250901110020.png]]
- The **Application Binary Interface** ([[ABI]]), is a set of rules and conventions that allows binary code (compiled programs or libraries) to interact with other components, such as the [[OS]], libraries or hardware, in a standardized way.
- [[ABI]] ==defines how programs communicate at the binary level==, to ensure that a compiled program can run on a system or link with libraries without needing to be recompiled as long as the [[ABI]] is compatible.
- In [[Linux]], the [[ABI]] is crucial for
	- ==Portability==: Ensuring binaries work across different [[Linux]] distribution or hardware architectures.
	- ==Interoperability==: Allowing different software components to work together.
	- ==Stability==: Providing a consistent interface for developers to rely on, even as the underlying system evolves.
## II. Components
### 1. Calling convention
- Specifies how the functions are called in binary code, including
	- How arguments are passed to functions (e.g. via registers or the [[Stack]])
	- How return values are handled
	- How the [[Stack]] is managed (e.g. Stack alignment, frame pointers)
- For example, on [[x86-64]] [[Linux]], the **System V AMD64 ABI** (used by most Unix-like system) dictates that the first 6 integer/pointer arguments are passed in registers, with additional arguments on the [[Stack]].
### 2. Object file format
- Defines the structure of executable and object file, such as **Executable and Linkable Format** ([[ELF]]), which is the standard in [[Linux]]
- [[ELF]] specifies sections like `.text` (code), `.data` (initialized data), `.bss` (uninitialized data), and symbol table for [[Linking library]] of shared library.
- The [[ABI]] ensures that [[Compiler]], [[Linker]] and loaders understand this format consistency.
### 3. System call interface
- Defines how user-space programs request services from the [[Linux]] [[Kernel]] via [[System Call]] (e.g. file operations, memory allocation, process management)
- [[System Call]]s are invoked using specific instructions (e.g. `syscall` on [[x86-64]]) and follow a standardized numbering scheme (e.g. `write` is [[System Call]] number 1).
- The [[ABI]] specifies how arguments are passed to the [[Kernel]] and how results are returned.
### 4. Instruction set architecture
- The [[ABI]] is tied to the CPU architecture as it defines the [[Instruction set]] and register usage.
### 5. Memory layout
- Defines how the memory is organized for a running program, including 
	- [[Stack]] layout
	- [[Heap]] allocation
	- Locations for code, data and shared libraries
- For example, the [[x86-64]] [[Linux]] [[ABI]] requires 16-byte [[Stack]] alignment for compatibility with certain instructions.
### 6. Library interface
- Specify how the program is linked to the libraries.
- Includes conventions for function names, symbol versioning and dynamic linking.
- For example, the ==glibc== library provides a stable [[ABI]] for common functions like `printf` or `malloc`.
### 7. Data representation
- Defines how data types (e.g. integer, floating number, structure, ...) are represented in memory.
- Includes details like
	- **Endianness**
	- **Size and alignment of data types**
	- **Structure padding and alignment rules**.
### 8. Exception handling
- Specifies how exception are handled at the binary level.
- For example, the **Debugging With Attributed Record Formats** ([[DWARF]]) standard is used for stack unwinding in exception handling.
## III. ABI vs API
|**Aspect**|**ABI**|**API**|
|---|---|---|
|**Level**|Binary (compiled code)|Source code|
|**Purpose**|Defines binary compatibility|Defines programming interface|
|**Example**|Register usage, system call numbers|Function signatures in a header file|
|**Stability**|Critical for backward compatibility|Can change without breaking binaries|
