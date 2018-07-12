## About Threaded Programming


<br><br>

## Thread Management


<br><br>
## Run Loops


<br><br>
## Synchronization

The presence of multiple threads in an application opens up potential issues regarding safe access to resources from multiple threads of execution. Two threads modifying the same resource might interfere with each other in unintended ways.

When it comes to thread safety, a good design is the best protection you have. Avoiding shared resources and minimizing the interactions between your threads makes it less likely for those threads to interfere with each other. A completely interference-free design is not always possible, however. In cases where your threads must interact, you need to use synchronization tools to ensure that when they interact, they do so safely


<br>

### Synchronization Tools
- Atomic Operation
    - Atomic operations are a simple form of synchronization that work on simple data types.
- Memory Barrier and Volatile Variables
    > - In order to achieve optimal performance, compilers often reorder assembly-level instructions to keep the instruction pipeline for the processor as full as possible. As part of this optimization, the compiler may reorder instructions that access main memory when it thinks doing so would not generate incorrect data. Unfortunately, it is not always possible for the compiler to detect all memory-dependent operations. If seemingly separate variables actually influence each other, the compiler optimizations could update those variables in the wrong order, generating potentially incorrect results.
    - A memory barrier is a type of nonblocking synchronization tool used to ensure that memory operations occur in the correct order
    - You might declare a variable as volatile if its value could be changed at any time by an external source that the compiler may not be able to detect.
    - Because both memory barriers and volatile variables decrease the number of optimizations the compiler can perform, they should be used sparingly and only where needed to ensure correctness.


- Locks
    - Locks are one of the most commonly used synchronization tools. You can use locks to protect a critical section of your code, which is a segment of code that only one thread at a time is allowed access.
    - type: Mutex, Recursive, read-write, distributed, spin, double-checked
        - read-write: This type of lock is typically used in larger-scale operations and can significantly improve performance if the protected data structure is read frequently and modified only occasionally.
    > - Note: Most types of locks also incorporate a memory barrier to ensure that any preceding load and store instructions are completed before entering the critical section.
<br>
- <img width="707" alt="screen shot 2018-07-12 at 11 18 44 am" src="https://user-images.githubusercontent.com/5119286/42609001-725a8b90-85c5-11e8-8e28-7900e38e84fa.png">



- Conditions
    > - A condition is another type of semaphore that allows threads to signal each other when a certain condition is true.
    - One way you might use a condition is to manage a pool of pending events. The event queue would use a condition variable to signal waiting threads when there were events in the queue. If one event arrives, the queue would signal the condition appropriately.
- Perform Selector Routines
    - Cocoa applications have a convenient way of delivering messages in a synchronized manner to a single thread. The NSObject class declares methods for performing a selector on one of the application’s active threads. These methods let your threads deliver messages asynchronously with the guarantee that they will be performed synchronously by the target thread. For example, you might use perform selector messages to deliver results from a distributed computation to your application’s main thread 


<br>

### Synchronization Costs and Performance
- Synchronization helps ensure the correctness of your code, but does so at the expense of performance. The use of synchronization tools introduces delays, even in uncontested cases
- When designing your concurrent tasks, correctness is always the most important factor, but you should also consider performance factors as well.



<br>

### Thread Safety and Signals
- When it comes to threaded applications, nothing causes more fear or confusion than the issue of handling signals. Signals are a low-level BSD mechanism that can be used to deliver information to a process or manipulate it in some way.
- In a multithreaded application, In other words, signals can be delivered to any thread of your application
- The first rule for implementing signal handlers in applications is to avoid assumptions about which thread is handling the signal. 

<br>

### Tips for Thread-Safe Designs
- Avoid Synchronization Altogether
    - The best way to implement concurrency is to reduce the interactions and inter-dependencies between your concurrent tasks. If each task operates on its own private data set, it does not need to protect that data using locks. Even in situations where two tasks do share a common data set, you can look at ways of partitioning that set or providing each task with its own copy. Of course, copying data sets has its costs too, so you have to weigh those costs against the costs of synchronization before making your decision.
- Understand the Limits of Synchronization
- Be Aware of Threats to Code Correctness
- Watch Out for Deadlocks and Livelocks
    - Any time a thread tries to take more than one lock at the same time, there is a potential for a deadlock to occur. A deadlock occurs when two different threads hold a lock that the other one needs and then try to acquire the lock held by the other thread. 
- Use Volatile Variables Correctly

<br>

### Using Atomic Operations

<img width="661" alt="screen shot 2018-07-12 at 11 26 12 am" src="https://user-images.githubusercontent.com/5119286/42609229-7f326b16-85c6-11e8-9ae8-8350b40b94a8.png">

<br>

### Using Locks
- Using a POSIX Mutex Lock
- Using the NSLock class
- Using the @sychrnoized Directive
- Using Other Cocoa Locks
    - NSRecursiveLock Object: 
        - The NSRecursiveLock class defines a lock that can be acquired multiple times by the same thread without causing the thread to deadlock.
    - NSConditionLock Object
        - An NSConditionLock object defines a mutex lock that can be locked and unlocked with specific values. 
    - NSDistributedLock Object
        - The NSDistributedLock class can be used by multiple applications on multiple hosts to restrict access to some shared resource, such as a file.
<br>

### Using Conditions
- Using the NSCondition Class
- Using POSIX Conditions


<br><br>
## Thread Safety Summary



<br>

### Cocoa

Guidelines for using Cocoa from multiple threads include the following:
* Immutable objects are generally thread-safe. Once you create them, you can safely pass these objects to and from threads. On the other hand, mutable objects are generally not thread-safe. To use mutable objects in a threaded application, the application must synchronize appropriately. 
* Many objects deemed “thread-unsafe” are only unsafe to use from multiple threads. Many of these objects can be used from any thread as long as it is only one thread at a time. Objects that are specifically restricted to the main thread of an application are called out as such.
* The main thread of the application is responsible for handling events. Although the Application Kit continues to work if other threads are involved in the event path, operations can occur out of sequence.
* If you want to use a thread to draw to a view, bracket all drawing code between the lockFocusIfCanDraw and unlockFocus methods of NSView.
* To use POSIX threads with Cocoa, you must first put Cocoa into multithreaded mode. For more information, see Using POSIX Threads in a Cocoa Application.


- Foundation Framework Thread Safety
    - Class Initialization
        - The Objective-C runtime system sends an initialize message to every class object before the class receives any other messages. This gives the class a chance to set up its runtime environment before it’s used. In a multithreaded application, the runtime guarantees that only one thread—the thread that happens to send the first message to the class—executes the initialize method. If a second thread tries to send messages to the class while the first thread is still in the initialize method, the second thread blocks until the initialize method finishes executing. Meanwhile, the first thread can continue to call other methods on the class. The initialize method should not rely on a second thread calling methods of the class; if it does, the two threads become deadlocked
- Application Kit Framework Thread Safety
    - Thread-Unsafe Classes: NSGraphicsContext, NSImage, NSResponder
    - Main Thread Only: NSCell, NSView
- 
- Core data Framework

<br> 

### Core Foundation

