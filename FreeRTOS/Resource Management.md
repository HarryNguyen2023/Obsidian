## I. Overview
- In multi-tasking system, when a task access a resource and leaves it in an inconsistent state when pre-empted by another higher priority task, which also access that resource, can lead to data corruption or other similar issues.
![[Pasted image 20250524183843.png]]
- Especially, when [[RSIC]] instruction type has emerged as the leading instruction type in many modern chip architecture such as ARM, operations of the processors are mostly ==non-atomic==, which means it takes more than 1 instruction to complete an operation.
```c
/* The C code being compiled. */
PORTA |= 0x01;

/* The assembly code produced when the C code is compiled. */
LOAD R1,[#PORTA] ; Read a value from PORTA into R1
MOVE R2,#0x01 ; Move the absolute constant 1 into R2
OR R1,R2 ; Bitwise OR R1 (PORTA) with R2 (constant 1)
STORE R1,[#PORTA] ; Store the new value back to PORTA
```
- A function is called [[reentrant]] if it is safe to call the function from more than 1 task, or from both tasks and interrupts, which is normally [[thread-safe]] due to their capability to be accessed from more than 1 thread of execution without the ==risk of data or logical operations becoming corrupted==.
	- A function is ==reentrant== and ==thread-safe== if it only access data stored on the its [[Stack]] or held in a register.
	- If the application uses the newlib C library, it must set the constant ==configUSE_NEWLIB_REENTRANT== in [[FreeRTOSConfig.h]] to ensure that the ==Thread Local Storage== required by the newlib is allocated correctly.
	- If the application uses the picolib C library, it must set the ==configUSE_PICOLIBC_TLS== in [[FreeRTOSConfig.h]] for the same reason.
	- If the application uses any other C library and it requires ==Thread Local Storage==, we must set the following constant
	```c
	configUSE_C_RUNTIME_TLS_SUPPORT = 1
	configTLS_BLOCK_TYPE - Type of the per task TLS block.
	configINIT_TLS_BLOCK - Initialize per task TLS block.
	configSET_TLS_BLOCK - Update current TLS block. Called during context switch to ensure that the correct TLS block is used.
	configDEINIT_TLS_BLOCK - Free the TLS block
	```
- Thus, we must invent some ==mutual exclusion== method, so that once a task access a shared resource that is not re-entrant and not thread-safe, the same task has exclusive access to the resource until the resource has been returned to the consistent state.
## II. Mutual exclusion methods
### 1. Critical sections
- Critical sections are regions of code that are surrounded by the call to the macro ==taskENTER_CRITICAL()== and ==taskEXIT_CRITICAL()==.
- This usage of critical section is a crude method of providing ==mutual exclusion==, which works by disabling interrupt, so as long as interrupts remain disabled, the task that called ==taskENTER_CRITICAL== is guaranteed to remain in the Running state until the critical section is exited.
- Thus, the basic critical sections must be kept very short, or it will affect the interrupt response time.
- ==It is safe for critical sections to become nested, since the kernel keeps a count of the nesting depth==.
- Calling the above 2 macros is also the only way for a task to alter the interrupt enable state of the processor on which the [[FreeRTOS]] is running.
###  2. Suspending the scheduler
- Basic critical sections protect a region of code from access by other tasks and by interrupts, thus by suspending the scheduler, no other tasks can pre-empt the task which want to implement ==mutual exclusion==.
- Thus we can do as follow
```c
void vPrintString( const char *pcString )
{
	/* Write the string to stdout, suspending the scheduler as a method of
mutual exclusion. */
	vTaskSuspendScheduler(); 
	{
		printf( "%s", pcString ); fflush( stdout );
	}
	xTaskResumeScheduler();
}
```
### 3. Mutexes (and binary semaphores)
- [[Mutex]] is a special type of binary [[Semaphore]], that is used to control access to a resource that is shared between multiple tasks. 
	- It can be considered as the token that is associated with the resource being shared.
	- ==The task want to access the resource must take that token and then give it back when finish using the resource==.
- In order to used mutex, we must set the constant ==configUSE_MUTEXES = 1== in [[FreeRTOSConfig.h]].
- The differences between mutex and binary semaphore
	- Mutex used for mutual exclusion, which prevents 2 tasks from accessing the same shared resource, task which take the mutex must give it back.
	- Binary semaphore used for [[synchronization]] between tasks, the task that take the binary semaphore normally doesn't give it back.
- The configuration flow for using a mutex
	- Creation of the mutex
	```c
	SemaphoreHandle_t xSemaphoreCreateMutex( void );
	```
	- Take the mutex
	```c
	BaseType_t xSemaphoreTake( SemaphoreHandle_t xSemaphore, TickType_t xTicksToWait );
	```
	- Give the mutex
	```c
	BaseType_t xSemaphoreGive( SemaphoreHandle_t xSemaphore );
	```
#### a. Priority inversion
- This is the situation that a higher priority task being delayed by the lower priority task which hold the token of the mutex.
- ==This undesirable behavior would be exaggerated further if a medium priority task started to execute while the high priority task is still waiting for the mutex, which that low priority task that holding it also cannot execute==.
![[Pasted image 20250524220142.png]]
#### b. Priority inheritance
- This is a critical difference between [[Mutex]] and binary [[Semaphore]], which is scheme that minimizes the negative effect of the priority inversion situation.
- It actually doesn't fix the problem, but merely lessen its impact by ensuring that the inversion is always time bounded, by ==temporarily raising the priority of the highest priority task that is attempting to obtain the same mutex==, thus, the low priority task that holds the mutex will inherit the priority of the task waiting for the mutex, and ==the priority of the mutex holder is reset automatically to its original value when it gives the mutex back==.
![[Pasted image 20250524221016.png]]
#### c. Deadlock
- Deadlock is the situation that 2 tasks cannot proceed because both were waiting for the mutexes hold by the other task.
- The best way to avoid deadlock is to consider its potential at system design time, and design it to ensure that deadlock cannot occur.
#### d. Recursive mutex
- It is also possible for a task to deadlock itself, if it try to take the same mutex more than once without first giving it back.
- This type of deadlock can be avoided by recursive mutex in place of a standard mutex, which allow it to be taken more than once by the same task, and will be returned only after 1 call to give.
```c
SemaphoreHandle_t xSemaphoreCreateRecursiveMutex( void );
```
### 4. Gatekeeper task
- This provide a clean method of implementing ==mutual exclusion== without the risk of priority inversion or deadlock.
- This task will have sole ownership of a resource, and only it can directly access the resource, while other task wanting to access the resource must use the service of the gatekeeper task.
- Tick hook is a function function, that is called by kernel during each tick interrupt, which will interact with other task wanting to access the resource via [[Queues]]
- To use the tick hook function
	- Set ==configUSE_TICK_HOOK = 1== in [[FreeRTOSConfig.h]]
	- Provide the implementation of the hook function
	```c
	void vApplicationTickHook( void );
	```
	- This tick hook function must be kept very short, and must use only a moderate amount of stack space and must not call any [[API]] which is not ==FromISR==.