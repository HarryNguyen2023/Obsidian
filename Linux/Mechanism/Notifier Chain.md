## I. Overview
![[Pasted image 20250813211515.png]]
- [[Notifier Chain]] is a special mechanism of [[Linux/Embedded/Kernel/Kernel|Kernel]], which allows subsystems to alert each other in case of some events happen, by using the mechanism of ==subscribe/publish== that consists of many subscribers to 1 publisher.
- This mechanism is ==only for the communication happen inside== of the [[Linux/Embedded/Kernel/Kernel|Kernel]], but ==if used in combination with other mechanism such as [[Socket]]==, it can allow user-space application to know it that specific event has been happened.
- The mechanism is located in the ```include/linux/notifier.h | kernel/notifier.c```
- To implement the [[Notifier Chain]] for custom [[Linux/Embedded/Kernel/Kernel|Kernel]] [[Loadable Module]], refer to [[Notifier Chain for Loadable Module.canvas|Notifier Chain for Loadable Module]].
## II. Data structure
- The [[Notifier Chain]] mechanism represents a list of callback functions with priority, in which callback function with higher priority is closer to the head of the linked list.
	- However, this priority linked list is arranged in a linear way, in which inserting or deleting a callback from this list ==requires us to traverse linearly along the list via comparing the priority of the callbacks== to find the appropriate position.
- Meanwhile, all of the callback function are represented as
```c
typedef  int (*notifier_fn_t)(struct notifier_block *nb,
							  unsigned long action,
							  void *data);
```
- The main building block of the [[Notifier Chain]] mechanism is the ==notifier_block== structure
```c
struct notifier_block {
    notifier_fn_t notifier_call;
    struct notifier_block __rcu *next;
    int priority;
};
```
## III. Classification
- There are 4 types of notification chain in [[Linux/Embedded/Kernel/Kernel|Kernel]]
	- ==Blocking==: 
		- Callbacks will be executed in ==process context==, which means that ==the calls in a notification chain may be blocked==.
		- Use [[Reader-Writer Semaphore]] for the synchronization of chain links.
	- ==SRCU==:
		- Also run in ==process context== similar to ==Blocking== notifier chain.
		- Use special form of [[RCU]] mechanism which is permissible to block in an read-side critical section.
	- ==Atomic==:
		- Run in interrupt or ==atomic context== and protected by [[Spinlock]] synchronization primitive.
	- ==Raw==: (e.g. [[Netdev]] [[Notifier Chain]])
		- Having no locking restrictions on callbacks.
		- ==The protection rests on the shoulder of the caller side==.
- For example, the structure to manage the linked list of the ==Blocking== or the ==Atomic== [[Notifier Chain]]
```c
struct blocking_notifier_head {
    struct rw_semaphore rwsem;
    struct notifier_block __rcu *head;
};

struct atomic_notifier_head {
    spinlock_t lock;
    struct notifier_block __rcu *head;
};
```
- Before the notification producer is able to generate a notification, it should initialize the head of a [[Notifier Chain]], which may be initiated by the following macro
```c
static BLOCKING_NOTIFIER_HEAD(module_notify_list);

#define BLOCKING_INIT_NOTIFIER_HEAD(name) do {                  \
        init_rwsem(&(name)->rwsem);                             \
        (name)->head = NULL;                                    \
    } while (0)
```
## IV. Source code
- Below is the source code of the ==Blocking== [[Notifier Chain]] register callback.
```c
int blocking_notifier_chain_register(struct blocking_notifier_head *nh,
        struct notifier_block *n)
{
    int ret;

    if (unlikely(system_state == SYSTEM_BOOTING))
        return notifier_chain_register(&nh->head, n);

	/* Acquire write semaphore lock */
    down_write(&nh->rwsem);
    ret = notifier_chain_register(&nh->head, n);
    /* Release the write semaphore lock */
    up_write(&nh->rwsem);
    return ret;
}
```
- The source code of the main notifier callback register function
```c
static int notifier_chain_register(struct notifier_block **nl,
        struct notifier_block *n)
{
    while ((*nl) != NULL) {
        if (n->priority > (*nl)->priority)
            break;
        nl = &((*nl)->next);
    }
    n->next = *nl;
    rcu_assign_pointer(*nl, n);
    return 0;
}
```
- Function to call the callback functions in case of the event happen
```c
int __blocking_notifier_call_chain(struct blocking_notifier_head *nh,
                   unsigned long val, void *v,
                   int nr_to_call, int *nr_calls)
{
    int ret = NOTIFY_DONE;

    if (rcu_access_pointer(nh->head)) {
	    /* Acqquire the read semaphore */
        down_read(&nh->rwsem);
        ret = notifier_call_chain(&nh->head, val, v, nr_to_call,
                    nr_calls);
        /* Release the read semaphore */
        up_read(&nh->rwsem);
    }
    return ret;
}
```

