## I. Overview
![[Pasted image 20250831152903.png]]
- The linking of libraries is performed by the [[Linker]] at the linking phase of the C compilation process.
- Any application, whether written in C or C++, will be linked with the C library, **libc**, by default. Other libraries that we want to link with have to be explicitly named through the `-l` option in [[GNU Make]].
- There are 2 type of [[Linking library]]
	- **Static**: all the library functions and their dependencies are pulled from the library archive and bound into the executables.
	- **Dynamic**: references to the library files and functions in those files are generated in the code but the actual linking is done dynamically at runtime.
## II. Classification
### 1. Static linking
- This type of linking is useful in a few circumstance, for example, if we are building a small system which consists of only [[BusyBox]] and some script files, it is simpler to link the [[BusyBox]] statically and avoid having to copy the runtime library files and [[Linker]].
- [[Static linking]] is also useful if we need to run a program before the filesystem that holds the runtime libraries is available.
```sh
# Tell the cross compilation GCC to link the library statically using -static
$ arm-cortex_a8-linux-gnueabihf-gcc -static helloworld.c -o helloworld-static

# Creating a static library
$ arm-cortex_a8-linux-gnueabihf-gcc -c test1.c
$ arm-cortex_a8-linux-gnueabihf-gcc -c test2.c
# Use the 2 aboves C files to build a static library name libtest.a
$ arm-cortex_a8-linux-gnueabihf-ar rc libtest.a test1.o test2.o

# Building an executable linked to the libtest.a
$ arm-cortex_a8-linux-gnueabihf-gcc helloworld.c -ltest -L../libs - I../libs -o helloworld
```
### 2. Dynamic linking
- A more common way to deploy libraries is as shared objects that are linked at runtime, since
	- Reduce the size of the executables and makes more efficient use of storage and system memory.
	- Easier to update library files without having to re-link all the programs that use them.
- The object code for a shared library must be position-independent so that the runtime [[Linker]] is free to locate it in memory at the next free address
```sh
# Add the -fPIC parameter to GCC and then link it using the -shared option to create the shared library named libtest.so
$ arm-cortex_a8-linux-gnueabihf-gcc -fPIC -c test1.c
$ arm-cortex_a8-linux-gnueabihf-gcc -fPIC -c test2.c
$ arm-cortex_a8-linux-gnueabihf-gcc -shared -o libtest.so test1.o test2.o

# Building an executable linked to the libtest.so, is similar to the static case above
$ arm-cortex_a8-linux-gnueabihf-gcc helloworld.c -ltest -L../libs - I../libs -o helloworld
```
- Normally, the runtime [[Linker]] will loke for the `libtest.so` in the default search path `/lib` or `/usr/lib`
	- If we want it to look for libraries in other directories as well, we can place a colon-separated list of paths in the [[Shell]] variable ==LD_LIBRARY_PATH==.
```sh
export LD_LIBRARY_PATH=/opt/lib:/opt/usr/lib
```
## III. Shared library version number
- ==One of the benefit of the shared library is that they can be updated independently of the program that use them==.
- Normally, library updates belongs to 2 types
	- Bug fix or add new functions in a backward-compatible way
	- Break compatibility with existing application
- Each shared library has a release version and an interface number called the `soname`, which encodes the interface number when the library was built.
- When the runtime [[Linker]] loads the library, it will format the library name as `<library name>.so.<interface number>`, thus it can take the right backward-compatible version of the library with the symbolic link.