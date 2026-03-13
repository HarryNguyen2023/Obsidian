## II. Overview
- The [[Kernel Scheduler]] has queue of threads that are ready to run and its job is to schedule them on CPU as they become available.
- Each thread will have a scheduling policy which may be **timeshared** or **real-time**.
	- A **timeshared** thread have a niceness value which increase or reduces their entitlement to CPU time.
	- The **real-time** threads have a priority such that a higher priority thread will preempt a lower one.
- The [[Kernel Scheduler]] works with threads, not [[Process]]es
	- Each thread is scheduled regardless of which process it is running in.
- The [[Kernel Scheduler]] runs when
	- A thread is blocked by calling `sleep ()` or blocking I/O call.
	- A **timeshared** thread exhausts its time slice.
	- An interrupt causes a thread to be unblocked, for example, because of I/O completing.
## II.  Fairness vs determinism
- **Timeshared** policies are based on the principal of fairness
	- They are designed to make sure that each thread gets a fair amount of processing time, and no thread can hog the system.
	- If a thread runs too long, it will be put to the back of the queue, so that others can have a go.
	- At the same time, a fairness policy needs to adjust to threads that are doing a lot of work and give them the resources to get the job done.
	- **Timeshared** policy is good because of the way it automatically adjust to a wide range of workloads.
- On the other hand, the fairness is not helpful in case of **real-time** program, and we will need a policy that is deterministic, instead.
	- **Real-time** policies must give us at least minimal guarantees that our **real-time** threads will be scheduled at the right time, so that they will not meet their deadlines.
	- **Real-time** threads must preempt **timeshared** threads.
	- **Real-time** threads also have a static priority that the scheduler can use to choose between them when there are several of them to run at once.
	- The [[Linux]] [[Kernel Scheduler]] implements a fairly standard algorithm, which runs the highest priority **real-time** thread first, which is similar to the [[FreeRTOS]] [[FreeRTOS/Kernel|Kernel]].
- In practice, timeshared polices satisfy the majority of computing workloads
	- Thread that are I/O bound spent a lot of time in blocked state and so always have some spare entitlement in hand.
		- When unblocked, they can be scheduled almost immediately.
	- Meanwhile, CPU-bound threads will naturally take up any CPU cycles left over.
		- Positive nice value can be applied to the less important threads and negative values to the more important ones.
- If more deterministic behavior is expected, then real-time policies will be required, and the properties of the real-time threads may be
	- It has a deadline by which it must generate an output.
	- Missing that deadline would compromise the effectiveness of the system.
	- It is event-driven
	- It is not compute bound.
- Some practical example of the real-time threads are servo robotic arm, multimedia processing, and communication processing.
## III. Timeshare policies
### 1. Introduction
- **Timeshared** policies are designed for fairness, and from [[Linux]] `2.3.23` onwards, the [[Kernel Scheduler]] used has been the **Completely Fair Scheduler** ([[CFS]])
	- It does not use time slices in the normal sense, but 
		- It calculate a running tally of the length of time a thread would be entitled to run if it had its fair share  of the CPU time.
		- It balances that with the actual amount of time it has actually run.
			- If it exceed the entitlement, and there are other timeshare threads waiting to be run, the [[Kernel Scheduler]] will suspend the thread and run a waiting thread instead.
- There are current 3 **timeshared** policies in [[Linux]]
	- `SCHED_NORMAL` (or also known as `SCHED_OTHER`): is the default policy and the vast majority of [[Linux]] use this.
	- `SCHED_BATCH`: similar to `SCHED_NORMAL` except that threads are scheduled with a larger granularity (they run for longer, but also have to wait a longer time)
		- This is intended to reduce the number of context switches for background processing (batch jobs) and so reduce the amount of CPU cache miss.
	- `SCHED_IDLE`: the threads are run only when there are not threads of any other policy ready to run, which means **it has the lowest priority**.
- There are 2 pairs of functions to get and set the policy and priority of the thread
```c
# Take PID as the parameter and affecs the main thread in a process
struct sched_param {
	...
	int sched_priority;
	...
}; 

int sched_setscheduler(pid_t pid, int policy, const struct sched_param *param); 
int sched_getscheduler(pid_t pid);

# Operate on POSIX thread and change the parameters of the other threads in a process
pthread_setschedparam(pthread_t thread, int policy, const struct sched_param *param);
pthread_getschedparam(pthread_t thread, int *policy, struct sched_param *param);
```
### 2. Niceness
- Some timeshared threads are more important than others
	- We can indicate that with the `nice` value, which multiplies a thread's CPU entitlement by a scaling factor.
	- A thread become `nice` by reducing its load on the system, or moves in the opposite direction by increasing it.
	- The range of value is from `19 -> -20`, and the average default value is `0`.
- To reduce the niceness, which increase the CPU loads, we need the capability `CAP_SYS_NICE`, which is available to the root user only.
## IV. Real-time policies
### 1. Introduction
- Real-time policies are intended for determinism
	- The real-time scheduler will always run the highest priority real-time thread that is ready to run.
	- A **real-time** thread will always preempt **timeshared** threads.
	- Each real-time thread is assigned a static priority number of `1-99 (higher is higher priority)`
- There are 2 types of real-time policies
	- `SCHED_FIFO`: this is a run to completion algorithm, which means that, once the thread starts to run, it will continue only until it is preempted by a higher priority real-time thread or blocks in a [[System Call]] or terminate.
	- `SCHED_RR`: round-robin algorithm which will cycle between threads of the same priority if they exceed their time slice, which, by default by `100 ms`, and perform similar to `SCHED_FIFO` for the rest part.
- To give a thread the real-time policies, we need the `CAP_SYS_NICE`, which is only given to root user.
- A trivial problem with the preempt capability of the real-time thread is that, of a bug occur, it may block the whole system completely.
	- Since [[Linux]] `2.6.25`, the scheduler, has by default, reserved 5% of CPU time for non real-time threads, so that even a runaway real-time thread cannot completely halt the system.
	- This can be configured via 2 files
		- `/proc/sys/kernel/sched_rt_period_us` (default `1000000`)
		- `/proc/sys/kernel/sched_rt_runtime_us` (default `950000`)
### 2. Selection
- Choosing the real-time priorities that work for all expected workloads is a tricky business and a good reason for avoiding real-time policies in the first place.
- The most widely used procedure for choosing the priorities is known as **Rate Monotonic Analysis**, which is applied to the real-time systems with periodic threads and the goal is to balance the load so that all threads can complete their execution phase before the next period
	- The highest priorities are given to the threads with shortest period.
	- The total utilization, sum of all the individual utilization, is less then 69%.