## I. Overview
- Interactive debugging using a source level debugger such as [[GDB]], can give us the insight into a way a program works, but it constraints our view into only a small body of code.
- Programmers and system designers are notoriously bad at guessing where bottlenecks are
	- So, if our system has performance issues, it is wise to start by looking at the full system and then work down, using more sophisticated tools.
- **But, before diving into tools, we must know that measuring a certain property affects the observation itself**.
	- Every system observer has a cost in CPU cycles and that resource is no longer spent on the application.
	- Measurement tools also mess up caching behavior, eat memory space and write to disk, which all make it worse.
- If we try to conduct the measurement on something approaching a real situation, the result may be misleading, so we should try to measure on the target, using release builds of the software, with a valid data set, using a few extra services as possible.
- Some tools require special [[Linux/Embedded/Kernel/Kernel|Kernel]] options, and we will probably have to build and deploy a new [[Linux/Embedded/Kernel/Kernel|Kernel]] for these tests.
	- Debug symbols are very helpful in translating raw program addresses into function names and lines of code.
		- Deploying executables with debug symbols does not change the execution of the code but it does require that we have copies of the binaries and the [[Linux/Embedded/Kernel/Kernel|Kernel]] compiled with `debug`, at least for the components we want to profile.
	- If we want a tool to generate call graphs, we may have to compile with stack frames enabled, and if we want the tool to attribute the addresses with line of code accurately, we may need to compile with lower levels of optimization.
	- Besides, some tools also require instrumentation to be inserted into the program to capture samples, so we will have to recompile with these components, for example the `gprof` for application, and [[Ftrace]] and [[LTTng]] for [[Linux/Embedded/Kernel/Kernel|Kernel]].
## II. Profiling
- Profiling is mainly used for statistical sampling of which programs does the CPU/resources spent on most, so that we can have the overview of the system and know where to approach when we want to optimize the system.
- When looking at the entire system, a good place to start is with a simple tool like `top`, which gives us an overview very quickly.
	- It shows how much memory is being used
	- Which processes are eating CPU cycles and how this is spread across different core and times.
	- If `top` shows a single application is using up all the CPU cycles in the user space, then we can profile that application using [[perf]].
	- If 2 or more processes have a high CPU usage, there is probably something that is coupling them together, perhaps data communication.
	- If a lot of cycles are spent in [[System Call]] or handling interrupts, then there may be an issue with the [[Linux/Embedded/Kernel/Kernel|Kernel]] configuration or with a [[Device Driver]], and in either case we can start to taking a profile of the whole system using [[perf]].
### 1. Top
- `top` is a simple tool that doesn't require any special [[Linux/Embedded/Kernel/Kernel|Kernel]] options or symbol tables
	- There is a basic version in [[BusyBox]] and more functional version in the `procps` package which is available in both [[Yocto]] Project and [[Buildroot]].
	- We may also want to consider using `htop` which is similar but have a better UI.
- Take a look at an example of using `top`
	- We see that 58% percent of time is spent in user mode.
	- A small amount of 4% in system mode.
![[Pasted image 20260228154756.png]]
- Here is another example
	- As the system is spending almost all of the time in kernel space, as the result of `cat` reading of `/dev/urandom`.
![[Pasted image 20260228154958.png]]
### 2. Perf
- [[perf]] is an abbreviation of the **Linux performance event counter subsystem**, which was originally developed for accessing registers of the **performance measurement unit** (PMU), a part of most modern processor cores.
- [[perf]] is a collection of event counters with rules about when they actively collect data
	- By setting the rules, we can capture data from the whole system, or just the [[Linux/Embedded/Kernel/Kernel|Kernel]], or just one [[Process]] and its children, and do it across all CPUs or just one CPU.
	- Since it is very flexible, we can start by looking at a whole system, then zero in on a [[Device Driver]] that seems to be causing problems, or an application that is running slowly, or a library function that seems to being taking longer than our thought.
- The code of the [[perf]] command-line tool is part of the [[Linux/Embedded/Kernel/Kernel|Kernel]] source code, in the `tools/perf`
	- The tool and the [[Linux/Embedded/Kernel/Kernel|Kernel]] subsystems are developed hand-in-hand, meaning that they must be from the same version of the [[Linux/Embedded/Kernel/Kernel|Kernel]] to be capable of working together.
#### a. Configuration the kernel for perf
- The relevant configuration for [[perf]] is
![[Pasted image 20260228224004.png]]
- The [[perf]] command has many dependencies, which make [[Cross-compilation]] of it become very messy, but fortunately that both [[Yocto]] and [[Buildroot]] have target packages for it.
- We will also need debug symbols on the target for the binaries that we are interesting in profiling, otherwise [[perf]] will not be able to resolve addresses to meaningful symbols.
#### b. Building perf
- If we are using the standard `linux-yocto` [[Linux/Embedded/Kernel/Kernel|Kernel]], then `perf_events` is enabled already, so we don't need to do anything else.
- To build the [[perf]] tool in [[Yocto]], we can add it explicitly to the target image dependencies, or we can add the tools-profile feature
![[Pasted image 20260228224936.png]]
- To build [[perf]] in [[Buildroot]], we must enable some of the following configuration options
![[Pasted image 20260228225022.png]]
#### c. Profiling with perf
- We can use [[perf]] to sample the state of program using one of the event counters and accumulate samples over a period of time to create a profile.
	- **The default event counter is called cycles, which is a generic hardware counter that is mapped to a PMU register representing a count of cycles at the core clock frequency**.
- Creating a profile using [[perf]] is a 2-stage process
	- `perf record` command captures samples and writes them into a file named `perf.data`
	- `perf report` analyzes the result.
- Both of these commands are run on the target and the samples being collected are filtered for the process and its children, for a command we specify, for example
```sh
$ perf record sh -c "find /usr/share | xargs grep linux > /dev/null"
[ perf record: Woken up 2 times to write data ]
[ perf record: Captured and wrote 0.368 MB perf.data (~16057 samples) ]

$ ls -l perf.data
-rw------- 1 root root 387360 Aug 25 2015 perf.data
```
- Then, we can show the results from `perf.data` using the command `perf report`, and there are 3 UI which we can select on the command line
	- `--stdio`: pure text
	- `--tui`: text-based menu interface.
	- `--gtk`: graphical UI.
	![[Pasted image 20260228225647.png]]
- [[perf]] is able to record the [[Linux/Embedded/Kernel/Kernel|Kernel]] functions executed on behalf of the processes because it collects samples in [[Linux/Embedded/Kernel/Kernel|Kernel]] space.
	- By default, [[perf]] records samples at the frequency of 1000Hz using the cycles counter, but we may set other frequency using `-F` option.
- We can also generate the back trace of functions being recorded by adding the `-g` option to `perf record`
	- Now, `perf report` shows a plus sign `+` where the function is part of a call chain, and we can expand the trace to see the functions lower down in that chain, for example
	![[Pasted image 20260228230122.png]]
#### d. perf annotate
- `perf annotate` allows us to step inside the actual code and have hit counts for each instruction.
- `perf annotate` requires symbol tables for the executables and `vmlinux`, for example
![[Pasted image 20260228231023.png]]
- If we want to see the source code interleaved with the assembler, we can copy the relevant parts to the target device.
	- If we use [[Yocto]] Project and build with the extra image feature `gdb-pkgs`, or have installed the individual `-dbg` package, then the source will have been installed for us in `/usr/src/debug`
![[Pasted image 20260228231148.png]]
### 3. Valgrind
- [[Valgrind]] is a tool for identifying memory problems using the `memcheck` tool, but has other useful tools for application profiling such as **Callgrind** and **Helgrind**
#### a. Callgrind
- The **Callgrind** is a call-graph generating profiler that also collects information about processor cache hit rate and branch prediction.
	- **It is only useful when our bottleneck is the CPU bound**.
	- **It is not useful when heavy I/O or multiple processes are involved**.
- [[Valgrind]] does not require [[Linux/Embedded/Kernel/Kernel|Kernel]] configuration, but it does need debug symbol.
	- It is available at the target package in both [[Yocto]] Project and [[Buildroot]].
- We can run **Callgrind** on the target by
	- This will create a file called `callgrind.out.<PID>`, which can be copied to the host and analyze using `callgrind_annotate`
	- **Callgrind** can simulate the processor L1/L2 cache and report on cache misses by enable option `--simulate-cache=yes`
```sh
$ valgrind --tool=callgrind <program_name>
```
#### b. Helgrind
- This is a thread error detector for detecting synchronization errors in C, C++ and Fortran programs that include [[POSIX]] threads.
	- It can detects 3 classes of error
		- Incorrect use of the [[API]]
		- Monitor the order which threads acquire locks thus detects potential deadlocks which could arise from the formation of cycles of locks.
		- Detects data races which can happen when 2 threads access a shared memory location without using suitable locks or other synchronization to ensure single-thread access.
- We can use **Helgrind** using this command
```sh
$ valgrind --tool=helgrind <program>
```
## III. Tracing events
- The profiling tools can give us the statistical sampling of our system, but we often want to know more about the ordering of events so that we can see their relevant to each other.
	- Thus, we will need the function tracing, which involves instrumenting the code with trace points which capture information about the event, and may include some or all of the following
		- Timestamp
		- Context, such as current PID
		- Function parameters and return value
		- Call stack
### 1. Ftrace
- The **kernel function tracer** [[Ftrace]], consists of a number of tracers that can log various type of activity in the [[Linux/Embedded/Kernel/Kernel|Kernel]],
	- The `function` tracer can instruments each [[Linux/Embedded/Kernel/Kernel|Kernel]] function so that calls can be recorded and timestamped, and we need to compile the kernel with the `-pg` switch to inject the instrumentation.
	- The `function_graph` tracer goes further and records both the entry and exit of functions so that it can create a call graph.
- [[Ftrace]] has a very embedded-friendly UI that is entirely implemented through virtual files in the `debugfs` filesystem, meaning that we do not have to install any tools on the target to make it work.
#### a. Preparing to use Ftrace
- [[Ftrace]] and its various options are configured in the [[Linux/Embedded/Kernel/Kernel|Kernel]] configuration menu
![[Pasted image 20260301095212.png]]
![[Pasted image 20260301095226.png]]
- Before being capable of using [[Ftrace]], we must mount the `debugfs` filesystem, which, by convention, goes in the `/sys/kernel/debug`
```sh
mount -t debugfs none /sys/kernel/debug

# Show the list of tracers available in the kernel
cat /sys/kernel/debug/tracing/available_tracers
blk function_graph function nop
```
- To capture the trace, select the tracer by writing the name of one of the available tracers to the `current_tracer`, then enable tracing for a short while, as shown here
	- During the 1 second, the trace buffer will have been filled with the details of every function called by the [[Linux/Embedded/Kernel/Kernel|Kernel]].
```sh
 echo function > /sys/kernel/debug/tracing/current_tracer
 echo 1 > /sys/kernel/debug/tracing/tracing_on
 sleep 1
 echo 0 > /sys/kernel/debug/tracing/tracing_on
```
- Then, we can read the trace buffer from the `trace` file
```sh
cat /sys/kernel/debug/tracing/trace
```
![[Pasted image 20260301100910.png]]
![[Pasted image 20260301100928.png]]
- As we can see, the `function` tracer has captured a large number of data points in 1 second, but it is difficult to make sense of a flat function list like this
	- So if we select to use the `function_graph` tracer, the result would look like this![[Pasted image 20260301101117.png]]![[Pasted image 20260301101134.png]]
#### b. Dynamic Ftrace and trace filters
- Enabling `CONFIG_DYNAMIC_FTRACE` allows [[Ftrace]] to modify the function `trace` sites at runtime, which has a couple of benefits
	- Trigger additional build-time processing of the trace function probes which allows the [[Ftrace]] subsystem to locate them at boot time and overwrite them with NOP instructions, which reduces the overhead of the function trace code to almost nothing and will not have impact on performance.
	- Enable function `trace sites` rather than trace everything, and the list of functions is put into `available_filter_funtions`, and there are several tens of thousands of them.
		- We can selectively enable function traces as we need them by copying the name from `available_filter_funtions` to `set_ftrace_filter`.
		- And we can also disable them by writing the function name to `set_ftrace_notrace`.
### 2. LTTng
- The [[Linux]] **Trace Toolkit** project is a mechanism for tracing [[Linux/Embedded/Kernel/Kernel|Kernel]] activity and was one of the first trace tools generally available for the mainline [[Linux]] [[Linux/Embedded/Kernel/Kernel|Kernel]]
	- It was then expanded to cover user space traces as well as the [[Linux/Embedded/Kernel/Kernel|Kernel]]
- [[LTTng]] consists of 3 components
	- A core session manager
	- A [[Linux/Embedded/Kernel/Kernel|Kernel]] tracer implemented as a group of [[Kernel Module]]
	- A user space tracer implemented as a library.
	- A trace viewer such as the **Babeltrace** or the **Eclipse Trace Compass** plug-in to display and filter the raw trace data on the host or the target.
- [[LTTng]] requires a [[Linux/Embedded/Kernel/Kernel|Kernel]] configuration with `CONFIG_TRACEPOINTS`
#### a. Yocto
- We need to add these packages to the target dependencies, for example in `conf/local.conf`
```sh
IMAGE_INSTALL_append = " lttng-tools lttng-modules lttng-ust"
```
- If we want to enable running the **Babeltrace** on the target, we also need to add package `babetrace`
#### b. Buildroot
- We need to enable the following configurations
![[Pasted image 20260308211034.png]]
- There is a package called `lttng-babetrace` for the target and [[Buildroot]] builds the host `babetrace` automatically and places it in `output/host/usr/bin/babetrace`
#### c. LTTng for kernel tracing
- Control interface for [[LTTng]] is the `lttng` command line
```sh
# List the kernel probes
$ lttng list --kernel
Kernel events:

-------------
writeback_nothread (loglevel: TRACE_EMERG (0)) (type: tracepoint) writeback_queue (loglevel: TRACE_EMERG (0)) (type: tracepoint)
writeback_exec (loglevel: TRACE_EMERG (0)) (type: tracepoint)
[...]

# Create the trace session
$ lttng create NAME
Session test created.
Traces will be written in /home/root/lttng-traces/test-20150824-140942

# List available trace session
$ lttng list
Available tracing sessions:
1) test (/home/root/lttng-traces/test-20150824-140942) [inactive]
   
# Enable events that we want to trace
$ lttng enable-event --kernel sched_switch,sched_process_fork

# Check if the test is ready
$ lttng list NAME
Tracing session test: [inactive]
	Trace path: /home/root/lttng-traces/test-20150824-140942
	Live timer interval (usec): 0

=== Domain: Kernel === 
Channels:
-------------
- channel0: [enabled]
  Attributes:
	overwrite mode: 0
	subbufers size: 26214
	number of subbufers: 4
	switch timer interval: 0
	read timer interval: 200000
	trace file count: 0
	trace file size (bytes): 0
	output: splice()

  Events:
	sched_process_fork (loglevel: TRACE_EMERG (0)) (type: tracepoint) [enabled]
	sched_switch (loglevel: TRACE_EMERG (0)) (type: tracepoint) [enabled]
	
# Start the trace session
$ lttng start

# Stop the trace session and the result of the session will be written to lttng-traces/<session>/kernel
$ lttng stop

# Use babeltrace to dump the raw trace data in text format on host compputer
$ babeltrace lttng-traces/test-20150824-140942/kernel
```
### 3. Strace
- [[Strace]] is a very simple tracer that captures the [[System Call]]s made by a program and, optionally, its children, which can be used to do the following
	- Lean which [[System Call]] a program makes.
	- Find the [[System Call]]s that fail together with the error code.
	- Find which files the program open.
	- Find out what [[System Call]] a running program is making, for example to check of it is stuck in a loop.
- [[Strace]] uses the `ptrace` function to hook call from user space to the [[Linux/Embedded/Kernel/Kernel|Kernel]]
```sh
# Running strace by strace ./<program_name>
$ strace ./helloworld
execve("./helloworld", ["./helloworld"], [/* 14 vars */]) = 0
brk(0) = 0x11000 
uname({sys="Linux", node="beaglebone", ...}) = 0
mmap2(NULL, 4096, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, - 1, 0) = 0xb6f40000
access("/etc/ld.so.preload", R_OK) = -1 ENOENT (No such file or directory) open("/etc/ld.so.cache", O_RDONLY|O_CLOEXEC) = 3
fstat64(3, {st_mode=S_IFREG|0644, st_size=8100, ...}) = 0
mmap2(NULL, 8100, PROT_READ, MAP_PRIVATE, 3, 0) = 0xb6f3e000
close(3) = 0
open("/lib/tls/v7l/neon/vfp/libc.so.6", O_RDONLY|O_CLOEXEC) = -1 ENOENT (No such file or directory) [...]
open("/lib/libc.so.6", O_RDONLY|O_CLOEXEC) = 3
read(3, "\177ELF\1\1\1\0\0\0\0\0\0\0\0\0\3\0(\0\1\0\0\0$`\1\0004\0\0\0"..., 512) = 512
fstat64(3, {st_mode=S_IFREG|0755, st_size=1291884, ...}) = 0
mmap2(NULL, 1328520, PROT_READ|PROT_EXEC, MAP_PRIVATE|MAP_DENYWRITE, 3, 0) = 0xb6df9000
mprotect(0xb6f30000, 32768, PROT_NONE) = 0
mmap2(0xb6f38000, 12288, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_FIXED|MAP_DENYWRITE, 3, 0x137000) = 0xb6f38000 mmap2(0xb6f3b000, 9608, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_FIXED|MAP_ANONYMOUS, -1, 0) = 0xb6f3b000
close(3)
[...]
write(1, "Hello, world!\n", 14Hello, world! ) = 14
exit_group(0) = ?
+++ exited with 0 +++
```
- Another common use of [[Strace]] is to discover which files a program tries to open at start up by restricting the [[System Call]]s to be traced by the `-e` option
```sh
$ strace -e open -o ssh-strace.txt ssh localhost
```
- We can also use [[Strace]] as a basic profile tool with the `-c` option
	- It will accumulate the time spent in [[System Call]]s and prints out a summary like this
```sh
$ strace -c grep linux /usr/lib/* > /dev/null
```
![[Pasted image 20260308215109.png]]
![[Pasted image 20260308215126.png]]

