Combining the user-mode and kernel-mode constructs. Hybrid constructs provide the performance benefit of the primitive user-mode constructs when there is no thread contention. Hybrid constructs also use the primitive kernel-mode constructs
to provide the benefit of not spinning (wasting CPU time) when multiple threads are contending for
the construct at the same time.

## .Net classes

**SemaphoreSlim class** Represents a lightweight alternative to Semaphore that limits the number of threads that can access a resource or pool of resources concurrently

**Monitor class** allows you to synchronize access to a region of code by taking and releasing a lock on a particular object by calling the Monitor.Enter, Monitor.TryEnter, and Monitor.Exit methods. Object locks provide the ability to restrict access to a block of code, commonly called a critical section. While a thread owns the lock for an object, no other thread can acquire that lock. You can also use the Monitor class to ensure that no other thread is allowed to access a section of application code being executed by the lock owner, unless the other thread is executing the code using a different locked object.