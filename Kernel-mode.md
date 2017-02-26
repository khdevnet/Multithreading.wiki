* Pros:
  * When a kernel-mode construct detects contention on a resource, Windows blocks the losing thread so that it is not spinning on a CPU, wasting processor resources.
  * can synchronize native and managed threads with each other.
  * can synchronize threads running in different processes on the same machine.
  * can have security applied to them to prevent unauthorized accounts from accessing them.
  * A thread can block until all kernel-mode constructs in a set are available or until any one kernel-mode construct in a set   has become available.
  * A thread can block on a kernel-mode construct specifying a timeout value; if the thread can’t have access to the resource it wants in the specified amount of time, then the thread is unblocked and can perform other tasks.
* Cons:
  * they are slower because they use the operating system kernel(Having threads transition from user mode to kernel mode and back incurs a big performance hit).

## Kernel Objects
Thread, Process, Job, File, Console input, Mutex, Semaphores, Timers, Events

### Semaphore approach

Is the number of free identical toilet keys. Example, say we have four toilets with identical locks and keys. The semaphore count - the count of keys - is set to 4 at beginning (all four toilets are free), then the count value is decremented as people are coming in. If all toilets are full, ie. there are no free keys left, the semaphore count is 0. Now, when eq. one person leaves the toilet, semaphore is increased to 1 (one free key), and given to the next person in the queue.

Officially: "A semaphore restricts the number of simultaneous users of a shared resource up to a maximum number. Threads can request access to the resource (decrementing the semaphore), and can signal that they have finished using the resource (incrementing the semaphore)." Ref: Symbian Developer Library

### Mutex approach

Is a key to a toilet. One person can have the key - occupy the toilet - at the time. When finished, the person gives (frees) the key to the next person in the queue.

Officially: "Mutexes are typically used to serialise access to a section of re-entrant code that cannot be executed concurrently by more than one thread. A mutex object only allows one thread into a controlled section, forcing other threads which attempt to gain access to that section to wait until the first thread has exited from that section." Ref: Symbian Developer Library

(A mutex is really a semaphore with value 1.)


## .Net Synchronization objects

**Semaphore class** Limits the number of threads that can access a resource or pool of resources concurrently.

**SemaphoreSlim class** Represents a lightweight alternative to Semaphore that limits the number of threads that can access a resource or pool of resources concurrently

**Monitor class** allows you to synchronize access to a region of code by taking and releasing a lock on a particular object by calling the Monitor.Enter, Monitor.TryEnter, and Monitor.Exit methods. Object locks provide the ability to restrict access to a block of code, commonly called a critical section. While a thread owns the lock for an object, no other thread can acquire that lock. You can also use the Monitor class to ensure that no other thread is allowed to access a section of application code being executed by the lock owner, unless the other thread is executing the code using a different locked object.
