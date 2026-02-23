## I. Overview
- In [[FreeRTOS]], there are several object such as [[Task]], [[Queues]], [[Semaphore]] and [[Event Groups]], in which the RAM required to hold these objects can be allocated statically or dynamically at run time.
- Dynamic allocation helps to reduce the design and planning efforts, simplifies the [[API]] and minimizes the RAM footprint.
- Static allocation is more deterministic, removes the need to handle dynamic allocation failure and remove the risk of ==heap fragmentation==.
- Risks of using dynamic allocation
	- Not always available on small embedded systems
	- Implementation takes up valuable code space.
	- Rarely thread-safe.
	- Not deterministic
	- Suffer from fragmentation
	- Complicate the linker configuration
	- Source of difficult to debug errors
	- Memory leaks (==should perform sanity check==)

## II. Dynamic memory allocation scheme
- To enable the dynamic memory allocation in FreeRTOS, we must set the constant ==configSUPPORT_DYNAMIC_ALLOCATION== in [[FreeRTOSConfig.h]] or left it undefined.
### 1. Heap 1
- To avoid some issues of dynamic allocation, it is common for small, dedicated embedded systems (with limited resources) to ==only create tasks and other kernel objects before starting the scheduler==
	=> Memory remains allocated for the application's lifetime, and we will never need to free the memory.
- Some commercially critical and safety-critical (ex: NASA, ...) system that would prohibit the use of dynamic memory allocation will have the potential to use Heap 1 scheme.
- We use the constant ==configTOTAL_HEAP_SIZE== in [[FreeRTOSConfig.h]] to set the size of the initial total heap.
![[Pasted image 20250518115100.png]]
### 2. Heap 2
- This scheme has been superseded by Heap 4 in recent updates, and is only kept in the distribution of FreeRTOS for backward compatible, not for implementation.
- It uses the best-fit algorithm to allocate memory block that is closest in size to the number of bytes requested.
- ==However, since it does not combine adjacent free blocks into a single larger block, it is more susceptible to fragmentation than Heap 4==.
![[Pasted image 20250518115522.png]]
### 3. Heap 3
- Use the standard library malloc and free functions, so that the linker configuration that defines the heap size and the ==configTOTAL_HEAP_SIZE== constant is not used.
- ==This scheme makes the malloc and free to be thread-safe by temporarily suspend the scheduler for the duration of their execution==.
### 4. Heap 4
- This scheme uses the ==first-fit algorithm to allocate the memory==, and it ==combine adjacent free blocks of memory into a single larger block==
	=> Minimize the risk of fragmentation.
- ==Heap 4 only allow to allocate memory from a single memory array==.
![[Pasted image 20250518120006.png]]
### 5. Heap 5
- Uses the same first-fit algorithm as Heap 4, but ==it allow combination of memory from multiple separated memory spaces into a single heap== => Support for more advanced MCUs such as STM32F7, ESP32S
- To define this incontiguous memory map for the system, we must use the following [[API]]
```c
typedef struct HeapRegion
{
	/* The start address of a block of memory that will be part of the heap.*/
	uint8_t *pucStartAddress;

	/* The size of the block of memory in bytes. */
	size_t xSizeInBytes;
} HeapRegion_t;

void vPortDefineHeapRegions( const HeapRegion_t * const pxHeapRegions );
```
- ==However, since it is very hard to hard-coded the start of the memory heap in realistic, we can use a variable to represent the start address and the size of the first memory region, so that it will become part of the data allocated by the linker and it will be always be correct, without overlapping other memory regions==.
```c
/* Define the start address and size of the two RAM regions not used by the linker. */

#define RAM2_START_ADDRESS ( ( uint8_t * ) 0x00020000 )
#define RAM2_SIZE ( 32 * 1024 )

#define RAM3_START_ADDRESS ( ( uint8_t * ) 0x00030000 )
#define RAM3_SIZE ( 32 * 1024 )

/* Declare an array that will be part of the heap used by heap_5. The array will be placed in RAM1 by the linker. */

#define RAM1_HEAP_SIZE ( 30 * 1024 )
static uint8_t ucHeap[ RAM1_HEAP_SIZE ];

/* Create an array of HeapRegion_t definitions. Whereas in Listing 3.5 the first entry described all of RAM1, so heap_5 will have used all of RAM1, this time the first entry only describes the ucHeap array, so heap_5 will only use the part of RAM1 that contains the ucHeap array. The HeapRegion_t structures must still appear in start address order, with the structure that contains the lowest start address appearing first. */

const HeapRegion_t xHeapRegions[] = {
	{ ucHeap, RAM1_HEAP_SIZE },
	{ RAM2_START_ADDRESS, RAM2_SIZE },
	{ RAM3_START_ADDRESS, RAM3_SIZE },
	{ NULL, 0 } /* Marks the end of the array. */
};
```
## III. Static memory allocation
- To enable the static memory allocation in FreeRTOS, we set the constant ==configSUPPORT_STATIC_ALLOCATION== to 1 in [[FreeRTOSConfig.h]].