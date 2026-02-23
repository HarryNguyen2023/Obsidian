## I. Overview
- Queue is a [[FreeRTOS/Kernel]] object, that allow task-to-task [[communication]] (similar to socket between processes).
- The queue can hold a finite number of fixed size data items, and length of the queue is the maximum number of items it can hold, in which both the size and the length must be specified when creating the queue.
- Queue is normally used as the FIFO buffer, where data is written to the tail and removed from the head.
![[Pasted image 20250518134333.png]]
- Queue can be implemented in 2 ways
	- Queue by copy: data sent to the queue is copied byte for byte into the queue.
	- Queue by reference: queue only holds the pointers to the data sent to the queue not the data itself.
- In FreeRTOS, queue is implemented by the 1st way, but it doesn't prevent the use of queue by reference since we also can copy the pointer into the queue. ==However, we must pay attention to the scope of the pointer passed into the queue as it can be deallocated before the other task received the message==.
- Queue can be accessed by any task or ISR that know its existence they can both read and write to the same queue.
## II. Queue API
### 1. Queue creation
```c
QueueHandle_t xQueueCreate( UBaseType_t uxQueueLength, UBaseType_t uxItemSize );
```
### 2. Send data to queue
```c
BaseType_t xQueueSendToFront( QueueHandle_t xQueue, const void * pvItemToQueue, TickType_t xTicksToWait );
BaseType_t xQueueSendToFrontFromISR( QueueHandle_t xQueue, const void * pvItemToQueue, TickType_t xTicksToWait );

BaseType_t xQueueSendToBack( QueueHandle_t xQueue, const void * pvItemToQueue, TickType_t xTicksToWait );
BaseType_t xQueueSendToBackFromISR( QueueHandle_t xQueue, const void * pvItemToQueue, TickType_t xTicksToWait );
```
### 3. Received from the queue
```c
BaseType_t xQueueReceive( QueueHandle_t xQueue, void * const pvBuffer, TickType_t xTicksToWait );
BaseType_t xQueueReceiveFromISR( QueueHandle_t xQueue, void * const pvBuffer, TickType_t xTicksToWait );
```
### 4. Get number of items in the queue
```c
UBaseType_t uxQueueMessagesWaiting( QueueHandle_t xQueue );
UBaseType_t uxQueueMessagesWaitingFromISR( QueueHandle_t xQueue );
```
## III. Some common use cases
### 1. Receiving data from multiple sources
![[Pasted image 20250518154548.png]]
- In order to receive data from multiple sources, we need to define an queue item so that we can differentiate between messages from different sources, for example, ==using a structure with hold both the data and the ID of the sender==.
```c
/* Define an enumerated type used to identify the source of the data. */

typedef enum
{
	eSender1,
	eSender2 
} DataSource_t;

/* Define the structure type that will be passed on the queue. */
typedef struct
{
	uint8_t ucValue;
	DataSource_t eDataSource;
} Data_t;

/* Declare two variables of type Data_t that will be passed on the queue. */
static const Data_t xStructsToSend[ 2 ] =
{
	{ 100, eSender1 }, /* Used by Sender1. */
	{ 200, eSender2 } /* Used by Sender2. */
};
```
### 2. Working with large or variable sized data
- To work with variable sized data, it is absolutely more efficient to ==use queue item as a [[pointer]]==. However, we must ensure some following conditions
	- ==The owner of the RAM being pointed to is clearly defined, and the value hold by the pointer is not modified during the communication of tasks==.
	- ==The RAM being pointed to remains valid, and only 1 task the take the responsibility of deallocating the data buffer==.
	- ==A pointer should never be used to access data that has been allocated on a task stack==.
```c
/* A subset of the enumerated types used in the TCP/IP stack to identify events. */
typedef enum
{
	eNetworkDownEvent = 0, /* The network interface has been lost, or needs (re)connecting. */
	eNetworkRxEvent, /* A packet has been received from the network. */
	eTCPAcceptEvent, /* FreeRTOS_accept() called to accept or wait for a new client. */
} eIPEvent_t;	

/* The structure that describes events, and is sent on a queue to the TCP/IP task. */
typedef struct IP_TASK_COMMANDS
{
	/* An enumerated type that identifies the event. See the eIPEvent_t
definition above. */
	eIPEvent_t eEventType;
	/* A generic pointer that can hold a value, or point to a buffer. */ 
	void *pvData;
} IPStackEvent_t;
```
### 3. Receiving from multiple queues
- To allow efficient operation when dealing with multiple queue, FreeRTOS allow us to create a queue set, to avoid polling on each queue in turn to determine which, if any, contains data.
- We can also add the [[Semaphore]] into the queue set.
- The configuration flow
	- Creating a queue set
	```c
	QueueSetHandle_t xQueueCreateSet( const UBaseType_t uxEventQueueLength);
	```
	- Adding queue to a set
	```c
	BaseType_t xQueueAddToSet( QueueSetMemberHandle_t xQueueOrSemaphore, 
							   QueueSetHandle_t xQueueSet );
	```
	- Reading from the queue set to determine which queues within the set contain data
	```c
	QueueSetMemberHandle_t xQueueSelectFromSet( QueueSetHandle_t xQueueSet, 
												const TickType_t xTicksToWait );
	```
### 4. Create a mailbox
- ==The mailbox is a queue with length of 1 and the data in the queue is not removed after it has been read==.
- There are 2 [[API]] functions that support creating a mailbox
	- Overwritten data in the mailbox
	```c
	BaseType_t xQueueOverwrite( QueueHandle_t xQueue,
								const void * pvItemToQueue );
	```
	- Read data from the mailbox without removing it
	```c
	BaseType_t xQueuePeek( QueueHandle_t xQueue,
						   void * const pvBuffer,
						   TickType_t xTicksToWait );
	```
