## I. Overview
- [[FreeRTOS]] is a collection of C libraries of a [[real-time]] [[FreeRTOS/Kernel]] and a set of modular libraries that implement complementary functionalities.
- It is suited for deeply embedded real-time applications that run on [[MCU]] or small [[MPU]]
	- ==Soft real-time requires to state a time deadline, but violating that deadline would not render the system to be useless. For example, mouse or keyboard interaction will look only annoying if it is unresponsive, but can not be considered to be unusable==.
	- ==Hard real-time also states a time deadline, and breaching that deadline would result in an absolute failure of the system. For example, air bag of automobiles==
- The FreeRTOS aims to enable applications to meet their hard real-time requirements, and each applications can be organized as a collection of independent threads of execution.
- FreeRTOS is free to use in any commercial applications and is maintained by professional engineers leaded by AWS.
- The advantages to FreeRTOS to [[bare-metal]]
	- Abstracting timing information
	- Maintainability/Extensibility
	- Modularity
	- Team development
	- Support testing
	- Code reuse
	- Improved efficiency
	- Idle time support
	- Power management
	- Flexible ISR
	- Mixed processing requirements
- In FreeRTOS, port is considered to be a typical type of MCU or MPU, and ==it can be built on approximately 20 different compilers and can run on more than 40 processor architectures==.

## II. File systems
### 1. [[FreeRTOSConfig.h]]
- This is the configuration file for all of the modules of FreeRTOS, by setting different value for pre-defined constants.
- ==In application code, only include FreeRTOS.h, not the FreeRTOSConfig.h, as the former will include the latter at a suitable time itself==.

### 2. Data types
- Each port of the FreeRTOS has a unique portmacro.h file that contains definitions for the 2 port-specific data types
	- ==Ticktype_t==: used to hold the tick count value (the number of ticks interrupt has occurred since the FreeRTOS application started), the range of this data type is define by ==configTICK_TYPE_WIDTH_IN_BITS== in [[FreeRTOSConfig.h]].
	![[Pasted image 20250517143022.png]]
	- ==BaseType_t==: defines the most efficient data type for the architecture, or also the size of the memory or the hardware architecture.

## III. Task management
### 1. Task functions
- Task function must takes the function prototype with the void pointer parameter and return void
```c
void vTaskFunction (void *pvParameters)
{
	...
	for(;;)
	{
		...
	}
}
```
- Each task is a small program running on its own, and has an entry point, which will normally run forever in an infinite loop and does not exit.
- ==A FreeRTOS [[Task]] must not be allowed to return from the function that implements it in anyway, and must not be allowed to execute past the end of the implementing function==.
- A single task function can be used to create any number of tasks where each created task is a separate execution instance, ==with its own stack and its own copy of any automatic variables defined within the task itself==.
	- Be careful with the scope of the parameters passed into the task creation, as the pointer can cause kernel panic if it loss of scope.

### 2. Task creation
- Each task requires 2 blocks of RAM, one is the Task Control Block (TCB) and one to store its [[Stack]].
- Some FreeRTOS support tasks running in a ==restricted== mode, which has a limited access to system's memory, while other tasks without the ==restricted== in the [[API]] used to create it can have unlimited access to the system memory map.
- On FreeRTOS ports that support Symmetric Multi processing ([[SMP]]) allow different tasks to run simultaneously on multiples cores on the same CPU => Use [[API]] with ==Affinity== in its name to specify the core to run the task.
```c
BaseType_t xTaskCreate (TaskFunction_t pvTaskCode,
						const char * const pcName,
						configSTACK_DEPTH_TYPE usStackDepth,
						void * pvParameters,
						UBaseType_t uxPriority,
						TaskHandle_t * pxCreatedTask );
```
- The TaskHandle_t parameters return the ID associated with the task, and can be used to implement it in other task [[API]].
- The usStackDepth value will actually allocate (usStackDepth x 4) bytes on 32-bit architecture.
### 3. Task state machine
![[Pasted image 20250517145605.png]]
#### a. Task priorities
- The FreeRTOS [[scheduler]] always ensures that the highest priority task will be selected to enter the ==Running== state in turn.
- The range of available priorities value can be specified by the constant ==configMAX_PRIORITIES== in [[FreeRTOSConfig.h]], with the valid priorities value is ==0 - (configMAX_PRIORITIES - 1)==.
#### b. Tick interrupt
- The FreeRTOS will executes at the end of each time slice to select the next task to be run => A periodic interrupt called the ==tick interrupt== is used for this purpose.
- The constant ==configTICK_RATE_HZ== in [[FreeRTOSConfig.h]] is used to set the period of the tick interrupt (normally ==configTICK_RATE_HZ = 1000== or tick interrupt occur every 1 ms)
- ==The end of the tick interrupt is not the only place where task switching occur, as the scheduler can select a new task to run immediately when the currently executing task enters the Blocked state, or when an interrupt moves a higher priority task into the Ready State==.
- To convert the miliseconds value into ticks, we use API
```c
TickType_t xTimeInTicks = pdMS_TO_TICKS(ms)
```
- And to put the task into Blocked state for a period of time, we use API (must set ==INCLUDE_vTaskDelay== in [[FreeRTOSConfig.h]])
```c
void vTaskDelay(ticks)
```
#### c. Idle task
- ==There must be always at least one task that can enter the Running state== => The scheduler will automatically create an idle task when we called the API
```c
void vtaskStartScheduler(void)
```
- The idle task has the lowest possible priority (0), to ensure it never prevent the higher priority tasks.
- If we create another task with priority 0, we should set the constant ==configIDLE_SHOULD_YIELD== in [[FreeRTOSConfig.h]] to ensure the idle task will switched to our 0 priority task if it is in Ready state.
- It is possible to add application specific functionality directly into the idle task using the idle task hook function (must set ==configUSE_IDLE_HOOK== in [[FreeRTOSConfig.h]]), whose common uses are
	- Executing low priority, background processing functionality.
	- Measuring the amount of spare processing capacity.
	- Placing the processor into a low power mode.
- Note that
	- ==The idle task hook function must never attempt to block itself.
	- If an application task use API to delete itself, the idle task hook function must always return to its caller within a reasonable time period, since it is responsible for cleaning up the kernel resources allocated to tasks that delete themselves.
	```c
	void vTaskDelete (void)
	```
- ==To apply the idle task hook function we must specify the function with the exact the same definition as below==
```c
void vApplicationIdleHook( void )
{
	...
}
```
#### d. Scheduling algorithms
- This is the software routine that decides which Ready state task to transition into the Running state.
- We can select the type of scheduling algorithms used in our applications by setting the value for 2 constants ==configUSE_PREEMPTION== and ==configUSE_TIME_SLICING== in [[FreeRTOSConfig.h]].
- The third constant affect the scheduling algorithm is ==configUSE_TICKLESS_IDLE==, if is set to 1 will result in the tick interrupt turned off completely for extended periods and is only suitable for low power consumption application.
![[Pasted image 20250517150720.png]]
- The default and also the most common scheduling algorithm is the ==Preemptive With Time Slicing==, in which
	- Higher priority task in Ready state will preempt the task in Running state.
	- Tasks with the same priority value will be grained similar processing time.
- There are 2 schedulers in FreeRTOS
	- Generic scheduler: written in C, and can be used with all architecture ports.
	- Architecture-Optimized scheduler: written in assembly and are more performant than the generic in C, we can select the type of scheduler using the constant ==configUSE_PORT_optimized_TASK_SELECTION== in [[FreeRTOSConfig.h]].