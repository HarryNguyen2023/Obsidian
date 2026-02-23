## I. Overview
![[Pasted image 20250525212831.png]]
- Instead of using the ==communication object== for task [[synchronization]] such as [[Queues]], [[Semaphore]], [[Event Groups]], ... [[Direct Task Notification]] allows direct [[communication]] between task without having to allocate memory for communication object
![[Pasted image 20250525212842.png]]
- To be able to use this feature, we must set the constant ==configUSE_TASK_NOTIFICATIONS== in [[FreeRTOSConfig.h]]
	- Then, each task will have at least 1 Notification State (Pending or Not-pending), and a Notification Value (32-bit unsigned integer)
	- Another constant ==configTASK_NOTIFICATION_ARRAY_ENTRIES== determine the number of Notification state each task can have, which allocate ==configTASK_NOTIFICATION_ARRAY_ENTRIES x 8== bytes for each task
- There are some pros and cons of [[Direct Task Notification]] compared to other synchronization methods
	- Pros
		- Smaller RAM footprint, since no communication object must be allocated
		- Faster operation in the [[Kernel]]
		- Easier determination for system design
	- Cons
		- ==Can not be used to send notification from a task to an ISR (only vice versa is acceptable)==
		- Can not enabling more than 1 task to be notified
		- Can only buffer 1 data items
		- Can not wait for the receiving task reset the notification state before sending the new notification.
## II. Operation
- To give the notification from the ISR
```c
void vTaskNotifyGiveFromISR( TaskHandle_t xTaskToNotify,
							 BaseType_t *pxHigherPriorityTaskWoken );

BaseType_t xTaskNotifyFromISR( TaskHandle_t xTaskToNotify,
							   uint32_t ulValue, eNotifyAction eAction,
							   BaseType_t *pxHigherPriorityTaskWoken );
```
- To take the notification from the task
```c
uint32_t ulTaskNotifyTake( BaseType_t xClearCountOnExit,
						   TickType_t xTicksToWait );
```
- Or a more capable version to take the notification
```c
BaseType_t xTaskNotifyWait (uint32_t ulBitsToClearOnEntry,
							uint32_t ulBitsToClearOnExit,
							uint32_t *pulNotificationValue,
							TickType_t xTicksToWait );
```
- To save the handle of the current task for notification
```c
TaskHandle_t xTaskGetCurrentTaskHandle (void);
```
- For a more visual system design of task notification, relate to [[Task notification model.canvas|Task notification model]]
