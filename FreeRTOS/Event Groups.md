## I. Overview
- Event groups is another feature of [[FreeRTOS]] that allow events to be communicated to tasks, aside of [[Queues]], [[Semaphore]], ...
- However, event groups allow a task to wait in the Blocked state for a combination of 1 or more events to occur, and ==it will unblock all the tasks waiting for the same event, or combination of events, when the event occurs==.
=> Suitable for synchronizing multiple tasks, broadcasting events to more than 1 task, and can be interchangeably used instead of many binary [[Semaphore]].
## II. Characteristics
### a. Components
- Event flag is a Boolean value used to indicate whether the events has occurred or not, and represented by the ==EventBits_t== variable type.
- Event group is a set of event flags, and the state of each event flag in an event group is represented by a single bit in a variable.
![[Pasted image 20250525114515.png]]
- ==The number of event bits an event group can hold is determined by the constant configTICK_TYPE_WIDTH_IN_BITS==
	- If ==configTICK_TYPE_WIDTH_IN_BITS== = TICK_TYPE_WIDTH_16_BITS, 8 usable event bits
	- If ==configTICK_TYPE_WIDTH_IN_BITS== = TICK_TYPE_WIDTH_32_BITS, 24 usable event bits
	- If ==configTICK_TYPE_WIDTH_IN_BITS== = TICK_TYPE_WIDTH_64_BITS, 56 usable event bits
### b. Access
- The event groups can be accessed by any task that know its existence, and any task can set bits or read bits from that event group.
## III. Operation
### 1. API
- To create an event group, we use the function
```c
EventGroupHandle_t xEventGroupCreate( void );
```
- To set 1 or more bits in the event group, we use the [[API]]
```c
EventBits_t xEventGroupSetBits( EventGroupHandle_t xEventGroup,
								const EventBits_t uxBitsToSet );

BaseType_t xEventGroupSetBitsFromISR( EventGroupHandle_t xEventGroup,
									  const EventBits_t uxBitsToSet, 
									  BaseType_t *pxHigherPriorityTaskWoken );
```
- To wait for 1 or more bits from the event group to be set
```c
EventBits_t xEventGroupWaitBits( EventGroupHandle_t xEventGroup,
								 const EventBits_t uxBitsToWaitFor,
								 const BaseType_t xClearOnExit,
								 const BaseType_t xWaitForAllBits,
								 TickType_t xTicksToWait );
```
## IV. Task synchronization
- In practice, sometimes it requires 2 or more task to synchronize with each other. For example, consider the situation where task A receives an event, then delegates some of the processing necessitated by the event to 3 other tasks B, C, D. If task A cannot receives another event until all 3 other tasks has completed their processing, then all these 4 task must be in [[synchronization]] to each other.
- However, using the above [[API]] for multiple tasks synchronization will not work since
	- When the last of the 3 processing tasks set its event bits, the other task will leave the Blocked state and clear for the event bits.
	- When that last task call the [[API]] to wait and synchronize with other tasks, all other tasks have left the synchronization point.
- To accomplish this task, [[FreeRTOS]] provides us some [[API]]
```c
EventBits_t xEventGroupSync( EventGroupHandle_t xEventGroup,
							 const EventBits_t uxBitsToSet,
							 const EventBits_t uxBitsToWaitFor, 
							 TickType_t xTicksToWait );
```
