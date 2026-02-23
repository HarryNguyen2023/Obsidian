## I. Overview
- Embedded [[real-time]] systems have to take actions in response to events originated from the surrounding environment, each of which has different processing overhead and response time requirement.
- [[FreeRTOS]] does not impose any specific event processing strategy on the application designer, but does provide some feature that allow the chosen strategy to be implemented in a simple and maintainable way.
- ==The interrupt service routine's lowest priority will interrupt the highest priority task, since it is the hardware that control the [[ISR]]==.
## II. Interrupt API
- If an API function is called from an ISR, there is no calling task that can be placed into the Blocked state
	=> We need to have 2 versions of [[API]]: one for use from tasks and one for use from ISRs.
- ==There is a scenario that the task running when the interrupt exits might be different than the task that was running when the ISR was entered==.
- If the priority of a task that is unblocked by a [[API]] function is higher than the priority of the task interrupted by the ISR, the context switch should occur, and it can be checked by ISR by using the parameter ==pxHigherPriorityTaskWoken== with any ==FromISR== [[API]]
- However, sometimes, the application designer does not want that context switch to be occurred for some following reasons
	- Avoiding unnecessary context switch
	- Control over the whole execution sequence
	- Portability
	- Efficiency
	- Execution in the RTOS tick interrupt
- Therefore, [[FreeRTOS]] has provided an [[API]] that allow the designer writer to decide whether to perform this context switching that ==should be called at the end of the ISR==
```c
portEND_SWITCHING_ISR( xHigherPriorityTaskWoken );

portYIELD_FROM_ISR( xHigherPriorityTaskWoken );
```
## III. Defer Interrupt Processing
![[Pasted image 20250524182050.png]]
- There are many reasons to keep the ISR as short as possible
	- No task can run if an interrupts is being serviced by the hardware
	- ISR adds jitter to both the start time and the execution time of as task
	- Some architecture does not allow new interrupts, while an ISR is executing.
	- Complication in system design.
	- Nested interrupt increase complexity and reduce predictability.
- Thus, in [[FreeRTOS]], it is best practice to perform any processing necessitated by the interrupt in a task, which allow the ISR to exit as quickly as possible => Defer ISR processing
- ==Notice that we must keep the priority of a task to which the interrupt processing is deferred is above the priority of any other task to ensure that the processing is performed immediately==.
## IV. Binary semaphore for [[synchronization]]
- The interrupt safe version of the Binary [[Semaphore]] can be used to unblock a task each time a particular interrupt occurs, effectively synchronizing the task with the interrupt for defer interrupt processing.
- ==However, it is actually more efficient to unblock a task from an interrupt suing a [[Direct Task Notification]] than using a binary semaphore.
![[Pasted image 20250524182140.png]]
- The configuration flow is as followed
	- Create the binary semaphore
	```c
	SemaphoreHandle_t xSemaphoreCreateBinary( void );
	```
	- Take the semaphore in the task to enter the Blocked state
	```c
	BaseType_t xSemaphoreTake( SemaphoreHandle_t xSemaphore,
							   TickType_t xTicksToWait);
	```
	- Give the semaphore from the ISR to deer the processing to the task that required to take the semaphore
	```c
	BaseType_t xSemaphoreGiveFromISR( SemaphoreHandle_t xSemaphore,
									  BaseType_t *pxHigherPriorityTaskWoken );
	```
	- Decide whether to perform the context switching after leaving the ISR
	```c
	portYIELD_FROM_ISR( xHigherPriorityTaskWoken );
	```
## V. Counting semaphore
- To be able to use counting semaphore we must set the constant ==configUSE_COUNTING_SEMAPHORES== in [[FreeRTOSConfig.h]]
- A counting semaphore can be considered as a queues, the number of items in the queue is the semaphore's count value, and each time a counting semaphore is "given", another space in its queue is used.
- Counting [[Semaphore]] are typically used for 2 applications
	- Counting events
	- Resources management
- To create the counting semaphore, we use the following [[API]]
```c
SemaphoreHandle_t xSemaphoreCreateCounting( UBaseType_t uxMaxCount,
											UBaseType_t uxInitialCount );
```
## Vi. Deferring work to the RTOS daemon task
- Instead of having to create an independent task for deferring the ISR processing, we can defer the ISR to the RTOS daemon task, or also called the timer service task.
- For more information about how timer task operating: [[Software Timer]]
- Pros & cons of deferring ISR to daemon task
	- Pros
		- Less resource usage
		- More simple system design (priority of the daemon task is set by ==configTIMER_TASK_PRIORITY==)
	- Cons
		- Less flexibility of ISR handling specific
		- Less determinism since the commands for executing the callback functions will be put to the back of the timer command queue, and it must be sequentially processed.
- In order to use this feature, we must use the following [[API]]
```c
BaseType_t xTimerPendFunctionCallFromISR( PendedFunction_t xFunctionToPend,
										  void *pvParameter1,
										  uint32_t ulParameter2,
										  BaseType_t *pxHigherPriorityTaskWoken );

void vPendableFunction( void *pvParameter1, uint32_t ulParameter2 );
```
## VII. Interrupt nesting
![[Pasted image 20250524182411.png]]
- Some most modern processor architectures support the nesting and ISR priorities, in which higher priority IS can pre-empt lower priority one
- In order to control interrupt nesting in FreeRTOS, we need to set value for the constants
	- ==configMAX_API_CALL_INTERRUPT_PRIORITY==: the highest priority from which the interrupt-safe [[API]] functions can be called
	- ==configKERNEL_INTERRUPT_PRIORITY==: the interrupt priority used by the ticked interrupt, which must be the ==lowest possible interrupt priority==.
- ==Notice that we should be careful when assign the value of the above 2 constants when using ARM Cortex M chips since they use the low numerical value to represent the high logical priority, and in the eight bits used to set the numerical priority value, we only use a subset of MSBs depending on the chip family, and all reserved LSBs must be set to 1==
- Thus, if the chip allow 4 in 8 bits to set ISR priority, then
	- ===configKERNEL_INTERRUPT_PRIORITY== = 255
	- ==configMAX_API_CALL_INTERRUPT_PRIORITY== = 15
	![[Pasted image 20250524182421.png]]
