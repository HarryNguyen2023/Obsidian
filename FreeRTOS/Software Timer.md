## I. Overview
- Software timers are used to schedule the execution of a function that is periodically repeated with a fixed frequency, or is expected to be performed at a specific time in the future.
- ==Software [[timer]] is under control of the kernel and not requires special hardware timer support, only system timer is enough==, which makes it suit complicated application on embedded systems with limited resources.
- To enable software timer, we should set 
	- ==configUSE_TIMERS = 1== in the [[FreeRTOSConfig.h]].
	- ==configTIMER_TASK_PRIORITY== as the priority of all the timer service tasks.
	- ==configTIMER_QUEUE_LENGTH== as the maximum number of unprocessed commands that the timer command queue can hold at any one time.
	- ==configTIMER_TASK_STACK_DEPTH== as the size of [[Stack]] (in words) allocated to the timer service task.
## II. Attributes and states
- Period is defined as the time between the software timer being started and the software timer's callback function executing.
- There are 2 types of software timer
	- One-shot timers: will execute its callback function once only.
	- Auto-reload timers: will periodically execute its callback function.
- Software timer has 2 states
	- Dormant: exists and can be referenced by its handle, but it is not running.
	- Running
	![[Pasted image 20250520211127.png]]
## III. Operation
### 1. Daemon (Time Service) task
- All of the software timer callback functions execute in the context of the same daemon task.
- ==This is a task that is created automatically when the scheduler is started, similar to the idle task => Callback function is not allows to call any [[API]] that block itself.==
- The priority and the stack size of this daemon task is defined by 2 constant ==configTIMER_TASK_PRIORITY== and ==configTIMER_TASK_STACK_DEPTH==.
### 2. Timer command queue
- Software timer [[API]] functions send commands from the calling task to the daemon task on a [[Queues]] called the timer command queue.
- It is also a standard FreeRTOS queue that is created automatically when the scheduler is started.
- Length of the queue is set by the constant ==configTIMER_QUEUE_LENGTH== in [[FreeRTOSConfig.h]]
### 3. Daemon task scheduling
- The daemon task is scheduled normally like any other task in FreeRTOS, in which its main function is processing API commands and execute timer callback function when it is the highest priority task able to run.
## IV. API
### 1. Create a software timer
- It can be created before the scheduler is running, or from a task after the scheduler has been started.
```c
TimerHandle_t xTimerCreate( const char * const pcTimerName,
							const TickType_t xTimerPeriodInTicks,
							const BaseType_t xAutoReload,
							void * const pvTimerID,  
							TimerCallbackFunction_t pxCallbackFunction);
```
### 2. Start/stop a timer
- Used to start a software timer in the Dormant state, or reset a software timer that is in the Running state.
```c
BaseType_t xTimerStart( TimerHandle_t xTimer, TickType_t xTicksToWait );
BaseType_t xTimerStop( TimerHandle_t xTimer, TickType_t xTicksToWait );
```
### 3. Timer callback function
- It is a normal C function that must return void and take a handle to a software timer as its only parameters.
```c
void ATimerCallback( TimerHandle_t xTimer );
```
- ==It should be kept as short as possible and must not enter the Blocked state==.
### 4. Change the timer period
- We can change the period of a Running timer, and the recalculated expiry time is relative to when the [[API]] function is called
```c
BaseType_t xTimerChangePeriod(TimerHandle_t xTimer,
							  TickType_t xNewPeriod,
							  TickType_t xTicksToWait );
```
### 5. Reset a timer
- It can be used interchangeably with the start [[API]]
```c
BaseType_t xTimerReset( TimerHandle_t xTimer, TickType_t xTicksToWait );
```
