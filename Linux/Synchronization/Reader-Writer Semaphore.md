## I. Overview
![[Pasted image 20250818222429.png]]
- Actually, we mainly perform 2 types of operation on data: read and write. Usually (but not always), read operation is performed more then write operation.
- Thus, it is logical to lock the database in such a way, that ==some processes may read locked data in one time==, on condition that no one try to change the data. Meanwhile, ==when a process acquire the lock to write to database, all other processes which want to write or read the data will be blocked==, until the process acquiring the lock, releases it.
- ==Note that the secret of the [[Reader-Writer Semaphore]] is mostly based on the flexible signed value of the count field (type long)==
	- The most significant word of the ==count== represents the negated number of active writers
	- The less significant word of the ==count== represents the number of active locks.
- The implementation of the [[Reader-Writer Semaphore]] is based on the normal [[Semaphore]], notice that the kernel configuration ==CONFIG_RWSEM_GENERIC_SPINLOCK== is disabled, while the macro ==CONFIG_RWSEM_SPIN_ON_OWNER== is enabled by default on [[AMD64]] ([[x86-64]]) architecture.
	- Those the first 3 fields of the [[Reader-Writer Semaphore]] is similar to that of the normal [[Semaphore]], the data type of the ==count== field is different, which may represent those following values
		- ==0x0000000000000000 L==: unlocked state and no one is waiting for a lock.
		- ==0x000000000000000X L==: X readers are active or attempting to acquire a lock and no writer is waiting.
		- ==0xffffffff0000000X L==: may represent 3 cases
			- X readers active or attempting to acquire a lock with waiters for the lock.
			- 1 writer attempting for a lock, and no waiter for the lock.
			- 1 writer is active and no waiter for the lock.
		- ==0xffffffff00000001 L==: may represent 2 cases
			- 1 reader is active or attempting to acquire a lock and exists waiter for the lock.
			- 1 writer is active or attempting to acquire the lock and no waiters for the lock.
		- ==0xffffffff00000000 L==: there are readers or writers are queued, but no one is active or is in the process of acquire of a lock.
		- ==0xfffffffe00000001 L==: a writer is active or attempting to acquire a lock and waiters are in the queue.
```c
/* Normal semaphore */
struct semaphore {
    raw_spinlock_t      lock;
    unsigned int        count;
    struct list_head    wait_list;
};

/* Read/Write semaphore */
#ifdef CONFIG_RWSEM_GENERIC_SPINLOCK
#include <linux/rwsem-spinlock.h>
#else
struct rw_semaphore {
        long count;
        struct list_head wait_list;
        raw_spinlock_t wait_lock;
#ifdef CONFIG_RWSEM_SPIN_ON_OWNER
        struct optimistic_spin_queue osq;
        struct task_struct *owner;
#endif
#ifdef CONFIG_DEBUG_LOCK_ALLOC
        struct lockdep_map      dep_map;
#endif
};
```
## II. Kernel API
### 1. Initialization
- Normally, all synchronization primitives in [[Linux]] [[Linux/Embedded/Kernel/Kernel]] my be initialized in 2 ways
	- ==Statically==: We may initiate the ==rw_sempahore== structure in compile time using the macro ==DECLARE_RWSEM==
	```c
	/* Statically initiate the rw semaphore */
	#define DECLARE_RWSEM(name)  \
		struct rw_semaphore name = __RWSEM_INITIALIZER(name)

	/* Statically initiate the normal semaphore */
	#define __RWSEM_INITIALIZER(name)                          \
	{                                                          \
		.count = RWSEM_UNLOCKED_VALUE,                         \
		.wait_list = LIST_HEAD_INIT((name).wait_list),         \
		.wait_lock = __RAW_SPIN_LOCK_UNLOCKED(name.wait_lock)  \
		 __RWSEM_OPT_INIT(name)                                \
		 __RWSEM_DEP_MAP_INIT(name)
	}

	/* Initiated value of count field */
	#define RWSEM_UNLOCKED_VALUE            0x00000000L

	/* Initiate the MCS lock with unlocked state and initial owner of the lock to be NULL */
	#ifdef CONFIG_RWSEM_SPIN_ON_OWNER
	    #define __RWSEM_OPT_INIT(lockname) , .osq = OSQ_LOCK_UNLOCKED, .owner = NULL
	#else
	    #define __RWSEM_OPT_INIT(lockname)
	#endif
```
	- ==Dynamically==: Use ==init_rwsem== macro
	```c
	#define init_rwsem(sem)                         \
	do {                                                            \
	        static struct lock_class_key __key;                     \
	                                                                \
	        __init_rwsem((sem), #sem, &__key);                      \
	} while (0)
	```
	```c
	void __init_rwsem(struct rw_semaphore *sem, const char *name,
	                    struct lock_class_key *key)
	{
	#ifdef CONFIG_DEBUG_LOCK_ALLOC
	        debug_check_no_locks_freed((void *)sem, sizeof(*sem));
	        lockdep_init_map(&sem->dep_map, name, key, 0);
	#endif
	        sem->count = RWSEM_UNLOCKED_VALUE;
	        raw_spin_lock_init(&sem->wait_lock);
	        INIT_LIST_HEAD(&sem->wait_list);
	#ifdef CONFIG_RWSEM_SPIN_ON_OWNER
	        sem->owner = NULL;
	        osq_lock_init(&sem->osq);
	#endif
	}
	```
### 2. Lock/Unlock
- Here are the main [[API]] for lock/try lock/unlock of the [[Reader-Writer Semaphore]]
	- `void down_read(struct rw_semaphore *sem)` - lock for reading
	- `int down_read_trylock(struct rw_semaphore *sem)` - try lock for reading
	- `void down_write(struct rw_semaphore *sem)` - lock for writing
	- `int down_write_trylock(struct rw_semaphore *sem)` - try lock for writing
	- `void up_read(struct rw_semaphore *sem)` - release a read lock
	- `void up_write(struct rw_semaphore *sem)` - release a write lock
#### a. Lock
- Here is the contain of the ==down_write== function which try to lock for write operation
```c
void __sched down_write(struct rw_semaphore *sem)
{
	/* Print the stack trace if it was executed in atomic context with CONFIG_DEBUG_ATOMIC_SLEEP mcro enabled */
	might_sleep();
	/* Related to the lock validator of the Linux kernel */
	rwsem_acquire(&sem->dep_map, 0, 0, _RET_IP_);

	/* Do the lock job */
	LOCK_CONTENDED(sem, __down_write_trylock, __down_write);
	/* Update the owner of the lock */
	rwsem_set_owner(sem);
}
```
- The nested function inside of the macro ==LOCK_CONTENDED==
```c
static inline void __down_write(struct rw_semaphore *sem)
{
	__down_write_nested(sem, 0);
}

static inline void __down_write_nested(struct rw_semaphore *sem, int subclass)
{
	long tmp;

	/* Use assembly language */
	asm volatile("# beginning down_write\n\t"
				 LOCK_PREFIX "  xadd      %1,(%2)\n\t"
				 "  test " __ASM_SEL(%w1,%k1) "," __ASM_SEL(%w1,%k1) "\n\t"
				 "  jz        1f\n"
				 "  call call_rwsem_down_write_failed\n"
				 "1:\n"
				 "# ending down_write"
				 : "+m" (sem->count), "=d" (tmp)
				 : "a" (sem), "1" (RWSEM_ACTIVE_WRITE_BIAS)
				 : "memory", "cc");
}
```
- ==LOCK_PREFIX==: will be expanded into the ==LOCK== instruction
- ==xadd==: executes ==add== and ==exchange== operations to the ==RWSEM_ACTIVE_WRITE_BIAS==, or add ==0xffffffff00000001 L== to the ==rw_sempahore->count==.
- Next, check the active mask in the ==rw_semaphore->count==, if it was zero before (no-one writer), we acquire the lock.
	- Else, we call the ==call_rwsem_down_write_failed== function, which will can the ==rwsem_down_write_failed== function to return back the old value of the ==count==.
	- After this, we try to do ==optimistic_spinning== by the call of the ==rwsem_optimistic_spin==  function, which will check whether exist other task ready to run with higher priority, to add the current process to the MCS ==waitqueue== and start to spin in a loop until a lock will be able to acquire.
		- Else, if the ==optimistic_spinning== is disabled, a process will be added to the ==rw_semaphore->wait_list==.
```c
#define RWSEM_ACTIVE_WRITE_BIAS         (RWSEM_WAITING_BIAS + RWSEM_ACTIVE_BIAS)

#define RWSEM_WAITING_BIAS              (-RWSEM_ACTIVE_MASK-1)
#define RWSEM_ACTIVE_BIAS               0x00000001L

/* A writer process will go to sleep which didn't acquire a lock in the following loop */
while (true) {
    if (rwsem_try_write_lock(count, sem))
        break;
    raw_spin_unlock_irq(&sem->wait_lock);
    do {
        schedule();
        set_current_state(TASK_UNINTERRUPTIBLE);
    } while ((count = sem->count) & RWSEM_ACTIVE_MASK);
    raw_spin_lock_irq(&sem->wait_lock);
}
```
#### b. Unlock
- On the hand, take a look at the ==up_write== function to unlock a writer. which almost do the opposite of the above ==down_write== function
	- Subtract the ==RWSEM_ACTIVE_WRITE_BIAS== from the ==rw_sempahore->count==.
		- If it is not negative, a writer process released a lock and now it may be acquired by someone else.
		- Else, at least one write is in the wait queue, and the ==call_rwsem_wake== function will be called, which will store general purpose registers at the stack for preserving and call the ==rwsem_wake== function, which
			- Check if a spinner is present, and let it to acquire the lock which is just released by the lock owner.
			- Else, we need to wake the writer process at the top of the wait queue if it exists, or all the reader processes.
```c
void up_write(struct rw_semaphore *sem)
{
	rwsem_release(&sem->dep_map, 1, _RET_IP_);

	rwsem_clear_owner(sem);
	__up_write(sem);
}
```
- The ==up_read== function will do the similar to the ==up_write== function, except that it will subtract 1 from the ==rw_semaphore->count==, because less significant word of the ==count== contain number of active locks.
	- Next, it also check the sign of the ==count== and call the ==rwsem_wake== function, if the ==count== is negative, the lock is successfully released.