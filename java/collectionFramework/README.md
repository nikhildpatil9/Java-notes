# Java Multithreading & Concurrency — Complete Tutorial

A practical, end-to-end guide to Java threading, from creating the first thread to designing concurrent applications using locks, atomic operations, thread pools, asynchronous pipelines and virtual threads.

**Target versions:** Java 8–25. Most fundamental examples work on Java 8; examples requiring a later Java release are explicitly marked. The complete project targets Java 17+, and the virtual-thread examples target Java 21+.

**Verification:** The 50 standalone examples targeting Java 21 or earlier were compiled and executed with JDK 21. The Java 25-only ScopedValue example was not run; smaller illustrative fragments and Mermaid diagrams were not individually rendered or compiled.

**How to use this guide**

- Follow the chapters in order if you are new to concurrency.
- Copy each complete example into the matching `.java` file in its own folder. Some examples deliberately illustrate unsafe behavior; do not use those patterns in production.
- Examples without a filename are snippets, intended to be placed inside an appropriate class or method with imports as needed.
- Where output order is not specified, it may differ between executions.
- Mermaid diagrams render natively in GitHub Markdown. If a viewer does not support Mermaid, the underlying diagram source is still readable.

---

## Table of contents

1. [Fundamentals](#1-fundamentals)
2. [Creating threads](#2-creating-threads)
3. [Thread lifecycle](#3-thread-lifecycle)
4. [Thread class methods](#4-thread-class-methods)
5. [Scheduling, priority and daemon threads](#5-scheduling-priority-and-daemon-threads)
6. [Synchronization and thread safety](#6-synchronization-and-thread-safety)
7. [Inter-thread communication](#7-inter-thread-communication)
8. [Deadlock, starvation and livelock](#8-deadlock-starvation-and-livelock)
9. [Java Memory Model](#9-java-memory-model)
10. [Explicit locks](#10-explicit-locks)
11. [Atomic classes and CAS](#11-atomic-classes-and-cas)
12. [Concurrent collections](#12-concurrent-collections)
13. [Executor Framework and thread pools](#13-executor-framework-and-thread-pools)
14. [Callable, Future and CompletionService](#14-callable-future-and-completionservice)
15. [CompletableFuture](#15-completablefuture)
16. [Advanced synchronizers](#16-advanced-synchronizers)
17. [Fork/Join and parallel streams](#17-forkjoin-and-parallel-streams)
18. [ThreadLocal and ScopedValue](#18-threadlocal-and-scopedvalue)
19. [Virtual threads and structured concurrency](#19-virtual-threads-and-structured-concurrency)
20. [Exceptions, interruption and cancellation](#20-exceptions-interruption-and-cancellation)
21. [Debugging and performance](#21-debugging-and-performance)
22. [Complete project: concurrent order processing](#22-complete-project-concurrent-order-processing)
23. [Java version history](#23-java-version-history)
24. [Advanced: VarHandle and Flow](#24-advanced-varhandle-and-flow)
25. [Choosing the right concurrency mechanism](#25-choosing-the-right-concurrency-mechanism)
26. [Interview questions and answers](#26-interview-questions-and-answers)
27. [Exercises and study plan](#27-exercises-and-study-plan)
28. [Official references](#28-official-references)

---

## 1. Fundamentals

### 1.1 Program, process and thread

A **program** is a passive set of instructions. A **process** is a running instance of a program with its own virtual address space and operating-system resources. A **thread** is an independent flow of execution inside a process.

Running `java Main` starts a JVM process. The JVM begins the application's ordinary entry point on the main thread, and it may maintain auxiliary threads for garbage collection, compilation and other services.

```mermaid
flowchart TB
    OS["Operating system"] --> P1["JVM process A"]
    OS --> P2["Process B"]
    subgraph JVM["Inside JVM process A"]
        H["Shared heap: objects and arrays"]
        M["Shared class metadata and process resources"]
        T1["Thread 1"] --> S1["Private stack and execution state"]
        T2["Thread 2"] --> S2["Private stack and execution state"]
        T3["Thread 3"] --> S3["Private stack and execution state"]
        T1 --- H
        T2 --- H
        T3 --- H
        T1 --- M
        T2 --- M
        T3 --- M
    end
    P1 --> JVM
```

| Property | Process | Thread |
|---|---|---|
| Definition | Running program | Independent execution flow |
| Memory | Generally separate address space | Shares process address space |
| Creation cost | Usually higher | Usually lower (especially virtual threads) |
| Communication | Inter-process mechanisms | Shared objects or message passing |
| Failure isolation | Stronger | Weaker; memory is shared |
| Context switching | Typically more costly | Typically less costly |

A thread's stack contains method frames and local variables. A local reference can point to a heap object shared by other threads; local variables alone do not guarantee object confinement. The conceptual stack model applies to both platform and virtual threads, though their storage and scheduling mechanisms differ.

### 1.2 Multitasking, multiprocessing and multithreading

- **Multitasking:** Multiple tasks make progress over overlapping periods.
- **Multiprocessing:** Multiple processes execute using the available computing resources.
- **Multithreading:** Multiple execution flows operate within one process.
- **Concurrency:** The organization and coordination of overlapping tasks.
- **Parallelism:** Simultaneous execution on multiple execution resources.

```text
Concurrency on one core:
Time ────────────────────────────────────────>
Core 1   [A][B][A][C][B][C][A][B][C]

Parallelism on three cores:
Time ────────────────────────────────────────>
Core 1   [          Task A                 ]
Core 2   [          Task B                 ]
Core 3   [          Task C                 ]
```

Both can be useful independently. An application can handle concurrent requests on one core, but true CPU parallelism requires multiple execution resources.

### 1.3 Context switching and workload types

When switching platform threads, the operating system saves one execution context and restores another. Switching too frequently adds scheduling and cache overhead. Java virtual threads instead use JVM-managed scheduling and may suspend without occupying a carrier platform thread during supported blocking operations.

| CPU-bound work | I/O-bound work |
|---|---|
| Image processing, encryption, computation | HTTP calls, JDBC, network and file operations |
| Limited primarily by CPU capacity | Limited primarily by waiting and external services |
| Often uses bounded parallelism | Often benefits from more concurrent tasks |
| Adding threads beyond capacity can hurt throughput | Virtual threads can improve scalability |

**Benefits:** responsiveness, concurrency, better utilization of resources and sometimes lower latency.

**Costs:** race conditions, deadlocks, scheduling overhead, memory consumption, complex debugging and resource contention.

---

## 2. Creating threads

### 2.1 Main thread

```java
// MainThreadDemo.java
public class MainThreadDemo {
    public static void main(String[] args) {
        // currentThread() returns the thread executing this method.
        Thread current = Thread.currentThread();

        System.out.println(current.getName());     // Usually "main"
        System.out.println(current.getPriority()); // Usually 5
        System.out.println(current.getState());    // RUNNABLE
    }
}
```

### 2.2 Extending Thread

```java
// ExtendThreadDemo.java
public class ExtendThreadDemo {

    // Extending Thread combines the task and its execution mechanism.
    static class MyThread extends Thread {
        MyThread(String name) {
            super(name); // Assign a useful name for debugging.
        }

        @Override
        public void run() {
            // This method executes on the new thread after start().
            for (int i = 1; i <= 5; i++) {
                System.out.println(getName() + ": " + i);
            }
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Thread t1 = new MyThread("Worker-A");
        Thread t2 = new MyThread("Worker-B");

        t1.start(); // Starts independent execution; does not wait.
        t2.start(); // Both threads can now make progress concurrently.

        t1.join(); // Wait until A terminates.
        t2.join(); // Wait until B terminates.

        System.out.println("Both threads finished");
    }
}
```

The JVM arranges execution of `run()` for a newly started thread. Java allows only one superclass, so extending Thread also limits reuse of the task.

### 2.3 Implementing Runnable

`Runnable` is a functional interface whose abstract method is `void run()`. It separates the work from the thread performing it.

```java
// RunnableDemo.java
public class RunnableDemo {
    static class MyTask implements Runnable {
        @Override
        public void run() {
            // The same task object can be executed by multiple threads.
            System.out.println("Executing on " +
                    Thread.currentThread().getName());
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Runnable task = new MyTask();
        Thread t1 = new Thread(task, "Worker-1");
        Thread t2 = new Thread(task, "Worker-2");

        t1.start();
        t2.start();

        t1.join();
        t2.join();
    }
}
```

The task above has no mutable shared fields. If both threads share a Runnable with mutable fields, those fields may require synchronization.

### 2.4 Lambda expression (Java 8+)

```java
// LambdaThreadDemo.java
public class LambdaThreadDemo {
    public static void main(String[] args) throws InterruptedException {
        // Lambda supplies the implementation of Runnable.run().
        Runnable task = () -> System.out.println(
                "Executed by " + Thread.currentThread().getName());

        Thread worker = new Thread(task, "Lambda-Worker");
        worker.start();
        worker.join();
    }
}
```

### 2.5 start() vs run()

```java
// StartVsRunDemo.java
public class StartVsRunDemo {
    public static void main(String[] args) throws InterruptedException {
        Thread worker = new Thread(() ->
                System.out.println(Thread.currentThread().getName()),
                "Worker");

        // Ordinary method invocation; the task runs on the main thread.
        worker.run();

        // Starts the actual thread and executes the task independently.
        worker.start();
        worker.join();

        // worker.start(); // IllegalThreadStateException: cannot restart.
    }
}
```

Expected output:

```text
main
Worker
```

```mermaid
sequenceDiagram
    participant M as Main thread
    participant W as Worker thread
    M->>M: worker.run()
    Note right of M: Task executes on main
    M->>W: worker.start()
    par Independent execution
        M->>M: Continue main logic
    and
        W->>W: Execute run()
    end
    M->>M: worker.join() waits if necessary
    W-->>M: Worker terminates
    M->>M: Continue after join
```

| Thread | Runnable |
|---|---|
| Class representing execution | Interface representing a task |
| Extend the class | Implement the interface |
| Couples task to execution | Separates task and execution |
| One superclass only | Can extend another class |
| Useful for custom thread behavior | Preferred for reusable tasks and executors |

A Thread object can be started only once, even after it terminates. Reuse a task by submitting it again or creating a new Thread object. For virtual threads, do not directly invoke the Thread object's `run()` to execute its task; use `start()` or the thread builder APIs.

---

## 3. Thread lifecycle

Java defines six states in the `Thread.State` enum. These are JVM states rather than operating-system scheduler states.

```mermaid
stateDiagram-v2
    [*] --> NEW
    NEW --> RUNNABLE: start()
    RUNNABLE --> BLOCKED: Monitor unavailable
    BLOCKED --> RUNNABLE: Monitor acquired
    RUNNABLE --> WAITING: wait(), join(), park()
    RUNNABLE --> TIMED_WAITING: sleep(), timed wait or join
    WAITING --> BLOCKED: Object.wait awakens and needs monitor
    TIMED_WAITING --> BLOCKED: Timed Object.wait needs monitor
    WAITING --> RUNNABLE: Other wait ends
    TIMED_WAITING --> RUNNABLE: Timeout or other wakeup
    RUNNABLE --> TERMINATED: run exits
    TERMINATED --> [*]
```

| State | Meaning | Common example |
|---|---|---|
| NEW | Object created, not started | `new Thread(task)` |
| RUNNABLE | Executing or eligible to execute | After `start()` |
| BLOCKED | Waiting for an intrinsic monitor | Entering a contended synchronized block |
| WAITING | Waiting indefinitely for another action | `wait()`, `join()`, `park()` |
| TIMED_WAITING | Waiting for a limited time | `sleep(1000)`, timed `wait()` |
| TERMINATED | Task finished or uncaught failure | `run()` returned |

Java does not define separate official READY and RUNNING states. Both are represented by RUNNABLE. ReentrantLock contention typically uses parking and need not appear as BLOCKED.

```java
// LifecycleDemo.java
public class LifecycleDemo {
    public static void main(String[] args) throws InterruptedException {
        Thread worker = new Thread(() -> {
            try {
                // A sleeping thread normally enters TIMED_WAITING.
                Thread.sleep(500);
            } catch (InterruptedException e) {
                // Preserve the cancellation request for surrounding code.
                Thread.currentThread().interrupt();
            }
        }, "Lifecycle-Worker");

        System.out.println(worker.getState()); // NEW
        worker.start();

        Thread.sleep(50); // Demonstration only; does not guarantee state.
        System.out.println(worker.getState()); // Often TIMED_WAITING

        worker.join(); // Guarantees worker has finished.
        System.out.println(worker.getState()); // TERMINATED
    }
}
```

Thread states are snapshots. Do not use them to make thread-safety decisions; use synchronization primitives.

---

## 4. Thread class methods

| Method | What it does |
|---|---|
| `start()` | Begins independent thread execution |
| `run()` | Task entry point |
| `sleep(long millis)` | Pauses the currently executing thread |
| `join()` | Waits for target thread to terminate |
| `join(long millis)` | Waits up to a duration; zero means indefinitely |
| `yield()` | Gives a scheduling hint without guarantees |
| `currentThread()` | Returns current thread |
| `getName()`, `setName()` | Reads or sets thread name |
| `threadId()` | Returns thread ID (Java 19+) |
| `getId()` | Older thread ID method; deprecated since Java 19 |
| `getPriority()`, `setPriority()` | Reads or changes platform-thread priority |
| `getState()` | Returns JVM state snapshot |
| `isAlive()` | True between start and termination |
| `interrupt()` | Requests interruption |
| `isInterrupted()` | Checks interrupt status without clearing it |
| `interrupted()` | Static method; checks and clears current thread's status |
| `setDaemon()`, `isDaemon()` | Configures/checks daemon status |
| `getStackTrace()` | Returns execution stack snapshot |
| `setUncaughtExceptionHandler()` | Configures handler for uncaught exceptions |
| `isVirtual()` | Identifies virtual threads (Java 21+) |
| `onSpinWait()` | Hints a short spin loop to the runtime (Java 9+) |

### 4.1 sleep() vs join() vs yield()

```java
// ThreadMethodsDemo.java
public class ThreadMethodsDemo {
    public static void main(String[] args) throws InterruptedException {
        Thread worker = new Thread(() -> {
            try {
                // sleep() pauses THIS thread, without releasing its locks.
                Thread.sleep(250);
                System.out.println("Worker finished");
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        worker.start();

        // yield() is merely a scheduling hint, not synchronization.
        Thread.yield();

        // Wait for the worker rather than guessing its completion time.
        worker.join();

        System.out.println("Main finished");
    }
}
```

```mermaid
sequenceDiagram
    participant Main
    participant Worker
    Main->>Worker: start()
    Main->>Main: join()
    Note over Main: Waiting
    Worker->>Worker: sleep and execute
    Worker-->>Main: Termination
    Main->>Main: Continue
```

`sleep()` is static, so even writing `worker.sleep(1000)` would pause the **calling** thread, not worker. Use `Thread.sleep(1000)` to avoid misleading readers.

`join()` does not propagate a worker's failure. Use a Future for the result or error.

### 4.2 Obsolete thread-control methods

`stop()`, `suspend()` and `resume()` are unsafe legacy APIs. They were deprecated, disabled or removed across modern Java releases. They can break consistency or hold locks indefinitely. Use cooperative interruption, cancellation flags and coordination primitives instead.

---

## 5. Scheduling, priority and daemon threads

The scheduler decides how runnable work gets execution time. Platform threads are typically scheduled by the OS; virtual threads are JVM-scheduled onto carrier threads. Starting A before B does not guarantee that A executes first.

Platform priorities range from 1 (MIN_PRIORITY) to 10 (MAX_PRIORITY); NORM_PRIORITY is 5. Priorities are hints whose effect is platform-dependent. Virtual threads have fixed priority.

```java
// DaemonDemo.java
public class DaemonDemo {
    public static void main(String[] args) throws InterruptedException {
        Thread background = new Thread(() -> {
            // Background thread cooperatively responds to interruption.
            try {
                while (!Thread.currentThread().isInterrupted()) {
                    System.out.println("Background heartbeat");
                    Thread.sleep(100);
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }, "Heartbeat");

        // Must configure a platform thread's daemon status before start().
        background.setDaemon(true);
        background.setPriority(Thread.MIN_PRIORITY);
        background.start();

        // For this example we explicitly stop the background thread.
        Thread.sleep(250);
        background.interrupt();
        background.join();
    }
}
```

| Non-daemon thread | Daemon thread |
|---|---|
| Keeps JVM alive | Does not independently keep JVM alive |
| Ordinary application work | Optional background work |
| Must terminate for ordinary JVM shutdown | May not finish when JVM exits |

Virtual threads are always daemon threads. Explicitly join them or close the owning executor when completion matters. Never rely on daemon status for critical persistence or transaction cleanup.

---

## 6. Synchronization and thread safety

### 6.1 Race conditions and lost updates

A race condition occurs when correctness depends on the timing or interleaving of concurrent activities. A **data race** is a more specific memory-model concept: conflicting memory accesses, at least one a write, without the required happens-before ordering.

`count++` looks like one operation but actually reads, calculates and writes.

```mermaid
sequenceDiagram
    participant A as Thread A
    participant C as Shared counter = 10
    participant B as Thread B
    A->>C: Read 10
    B->>C: Read 10
    Note over A: Calculate 11
    Note over B: Calculate 11
    A->>C: Write 11
    B->>C: Write 11
    Note over C: Actual 11, expected 12
```

```java
// RaceConditionDemo.java
public class RaceConditionDemo {
    static class Counter {
        private int count;

        void increment() {
            // UNSAFE: read-modify-write is not one atomic operation.
            count++;
        }

        int get() {
            return count;
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Counter counter = new Counter();

        Runnable task = () -> {
            // Two threads repeatedly modify the same counter object.
            for (int i = 0; i < 100_000; i++) {
                counter.increment();
            }
        };

        Thread a = new Thread(task);
        Thread b = new Thread(task);

        a.start();
        b.start();
        a.join();
        b.join();

        // join makes completed writes visible, but cannot recover lost updates.
        System.out.println("Expected: 200000");
        System.out.println("Actual: " + counter.get());
    }
}
```

Actual result may be less than 200000, although a run can also produce the expected value. The bug is the absence of protection, not any single observed result.

### 6.1.1 Deterministic lost update demonstration

A latch can make both threads read the same value before either writes, demonstrating the lost-update interleaving without depending on timing.

```java
// DeterministicRaceDemo.java
import java.util.concurrent.CountDownLatch;

public class DeterministicRaceDemo {
    private static int count = 10;

    public static void main(String[] args) throws InterruptedException {
        CountDownLatch bothRead = new CountDownLatch(2);

        Runnable task = () -> {
            // Capture the same original value in both threads.
            int previous = count;
            bothRead.countDown();

            try {
                // Neither thread can write until BOTH have read count.
                bothRead.await();

                // UNSAFE: both threads write 11; one update is lost.
                count = previous + 1;
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        };

        Thread a = new Thread(task);
        Thread b = new Thread(task);
        a.start();
        b.start();
        a.join();
        b.join();

        System.out.println("Expected: 12, actual: " + count);
    }
}
```

The latch deliberately coordinates the two read operations; it does not make the updates atomic. In normal, uninterrupted execution this produces 11.


### 6.2 Critical section and synchronized methods

A critical section is code that accesses shared state and must be protected against conflicting access.

```java
// SynchronizedCounterDemo.java
public class SynchronizedCounterDemo {
    static class Counter {
        private int count;

        synchronized void increment() {
            // Acquires the intrinsic monitor of this Counter instance.
            // Only one thread at a time can execute code guarded by it.
            count++;
        }

        synchronized int get() {
            // Use the same monitor for related reads as well as writes.
            return count;
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Counter counter = new Counter();

        Runnable task = () -> {
            for (int i = 0; i < 100_000; i++) {
                counter.increment();
            }
        };

        Thread a = new Thread(task);
        Thread b = new Thread(task);
        a.start();
        b.start();
        a.join();
        b.join();

        System.out.println(counter.get()); // Guaranteed 200000
    }
}
```

```mermaid
flowchart LR
    A["Thread A"] --> L{"Same object monitor"}
    B["Thread B"] --> L
    C["Thread C"] --> L
    L -->|"One owner"| CS["Critical section"]
    L -->|"Other contenders"| W["Wait to acquire monitor"]
    CS --> R["Automatic release on exit"]
    R --> L
```

The intrinsic lock is automatically released when the synchronized code exits, even due to an exception. There is no guaranteed FIFO acquisition order.

### 6.3 Synchronized blocks

```java
// Use a private, final monitor to avoid exposing locking to callers.
private final Object lock = new Object();
private int count;

public void increment() {
    // Non-critical setup can happen before the lock.
    synchronized (lock) {
        count++; // Only protect the state that needs synchronization.
    }
}

public int getCount() {
    synchronized (lock) {
        return count;
    }
}
```

Both methods must use the **same lock**. Locking two unrelated objects does not protect one shared field.

### 6.4 Instance-level vs class-level locks

```java
// Same as synchronized (this).
public synchronized void instanceMethod() {
    // Locks the instance on which this method was called.
}

// Same as synchronized (Example.class) for class Example.
public static synchronized void staticMethod() {
    // Locks the Class object for this loaded class.
}
```

```mermaid
flowchart TB
    A["Instance A"] --> LA["Monitor: A"]
    B["Instance B"] --> LB["Monitor: B"]
    C["Class object"] --> LC["Monitor: Example.class"]
    LA --> IA["Instance method on A"]
    LB --> IB["Instance method on B"]
    LC --> SM["Static synchronized method"]
```

Different instance monitors allow operations on different instances to execute concurrently. Static and instance synchronization use different monitors and do not automatically coordinate.

### 6.5 Reentrancy

```java
class ReentrantExample {
    synchronized void first() {
        // This thread already holds this object's intrinsic monitor.
        second();
    }

    synchronized void second() {
        // Reentrant acquisition succeeds for the same owning thread.
        System.out.println("Nested synchronized call");
    }
}
```

### 6.6 Thread safety and design strategies

A class is thread-safe when it satisfies its contract under permitted concurrent use.

- Prefer immutable objects and final fields where possible.
- Confine mutable state to one owner thread.
- Protect all accesses to an invariant using the same synchronization mechanism.
- Use concurrent collections and atomic compound operations.
- Prefer existing concurrency primitives over custom locking.
- Do not assume several individually thread-safe method calls form an atomic transaction.

---

## 7. Inter-thread communication

Synchronization protects shared state. Coordination enables a thread to wait until a particular condition becomes true.

`Object.wait()`, `notify()` and `notifyAll()` are monitor operations, not methods of Thread. The caller must own the object's monitor, otherwise IllegalMonitorStateException occurs.

### 7.1 wait(), notify() and notifyAll()

| Method | Behavior |
|---|---|
| `wait()` | Releases the object's monitor and waits; reacquires before returning |
| `wait(timeout)` | Like wait, but may wake after timeout |
| `notify()` | Selects one waiting thread to awaken |
| `notifyAll()` | Awakens all threads in that object's wait set |

Notification does not immediately release the notifier's lock. Awakened threads must reacquire it. A waiting thread releases only the monitor on which it invokes wait, not other locks it owns.

### 7.2 Producer-consumer using a one-item buffer

```mermaid
sequenceDiagram
    participant P as Producer
    participant M as Buffer monitor
    participant C as Consumer
    C->>M: Acquire; buffer empty
    C->>M: wait() releases monitor
    P->>M: Acquire and store item
    P->>M: notifyAll()
    P-->>M: Release monitor
    C->>M: Reacquire and recheck condition
    C->>M: Read item; mark empty
    C->>M: notifyAll(); release monitor
```

```java
// WaitNotifyDemo.java
public class WaitNotifyDemo {
    static class Buffer {
        private int value;
        private boolean available;

        synchronized void put(int item) throws InterruptedException {
            // Do not overwrite an item that is not yet consumed.
            while (available) {
                wait(); // Frees this monitor so the consumer can enter.
            }

            value = item;
            available = true;

            // Wake consumers that may now be able to proceed.
            notifyAll();
        }

        synchronized int take() throws InterruptedException {
            // The loop handles spurious wakeups and competing consumers.
            while (!available) {
                wait();
            }

            int item = value;
            available = false;

            // Wake producers waiting for space.
            notifyAll();
            return item;
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Buffer buffer = new Buffer();

        Thread producer = new Thread(() -> {
            try {
                for (int i = 1; i <= 5; i++) {
                    buffer.put(i);
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        Thread consumer = new Thread(() -> {
            try {
                for (int i = 1; i <= 5; i++) {
                    System.out.println("Consumed: " + buffer.take());
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        producer.start();
        consumer.start();
        producer.join();
        consumer.join();
    }
}
```

Output (normal execution):

```text
Consumed: 1
Consumed: 2
Consumed: 3
Consumed: 4
Consumed: 5
```

Always check the condition using `while`, not `if`. A thread can wake spuriously, or another thread may consume the item before the awakened thread reacquires the monitor. A production buffer also needs a shutdown and peer-cancellation protocol; this finite demonstration assumes both participants complete normally.

### 7.3 sleep() vs wait() vs join()

| Property | sleep() | wait() | join() |
|---|---|---|---|
| Declared in | Thread | Object | Thread |
| Purpose | Pause current thread | Wait for condition | Wait for another thread |
| Releases monitor | No | Target object's monitor | Does not release unrelated monitors |
| Requires monitor ownership | No | Yes | No |
| Interruptible | Yes | Yes | Yes |

Prefer a BlockingQueue when implementing typical producer-consumer workloads.

---

## 8. Deadlock, starvation and livelock

### 8.1 Deadlock

Deadlock occurs when participants cannot progress due to a cycle of resource dependencies.

```mermaid
flowchart LR
    A["Thread A"] -->|"Waits for"| LB["Lock B"]
    LB -->|"Held by"| B["Thread B"]
    B -->|"Waits for"| LA["Lock A"]
    LA -->|"Held by"| A
```

The four classical necessary conditions are mutual exclusion, hold-and-wait, no preemption and circular wait.

```java
// Unsafe example: this interleaving can deadlock.
Thread a = new Thread(() -> {
    synchronized (lockA) {
        // Thread A holds lockA while requesting lockB.
        synchronized (lockB) {
            // Perform operation.
        }
    }
});

Thread b = new Thread(() -> {
    synchronized (lockB) {
        // Thread B holds lockB while requesting lockA.
        synchronized (lockA) {
            // Perform operation.
        }
    }
});
```

### 8.2 Prevention: consistent lock ordering

```java
// LockOrderDemo.java
public class LockOrderDemo {
    private static final Object A = new Object();
    private static final Object B = new Object();

    static void work() {
        // Every caller acquires A before B, preventing this lock cycle.
        synchronized (A) {
            synchronized (B) {
                System.out.println(Thread.currentThread().getName());
            }
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Thread first = new Thread(LockOrderDemo::work);
        Thread second = new Thread(LockOrderDemo::work);
        first.start();
        second.start();
        first.join();
        second.join();
    }
}
```

Other techniques include short critical sections, avoiding nested locks when possible, using timed lock acquisition and avoiding external callbacks while holding a lock.

### 8.3 Starvation

A thread repeatedly fails to obtain a needed resource while others continue progressing. Fair locks can reduce some acquisition starvation, but do not guarantee fair OS scheduling and may reduce throughput.

### 8.4 Livelock

Threads continue acting but fail to achieve progress (e.g. repeatedly backing away from the same shared resource when each detects the other's attempt). Avoid uncontrolled retries; use deterministic ordering, randomized backoff or bounded retries as appropriate.

| Deadlock | Starvation | Livelock |
|---|---|---|
| Circular dependency prevents progress | One participant repeatedly loses access | Participants respond but do not advance |
| Often all involved are blocked | Other participants may finish | Participants remain active |

---

## 9. Java Memory Model

The Java Memory Model (JMM) defines which shared-memory observations are legal. It covers **atomicity**, **visibility** and **ordering** and is not merely a description of physical CPU caches.

### 9.1 Atomicity, visibility and ordering

- **Atomicity:** An operation appears indivisible. A standalone int read/write is atomic, but count++ is not.
- **Visibility:** A thread observes the writes it is guaranteed to observe by memory-ordering rules.
- **Ordering:** Compiler, JVM and CPU optimizations may reorder actions where legal. Unsynchronized access can produce surprising observations.

### 9.2 volatile

```java
// VolatileDemo.java — Java 9+ (onSpinWait)
public class VolatileDemo {
    private static volatile boolean ready;
    private static int data;

    public static void main(String[] args) throws InterruptedException {
        Thread reader = new Thread(() -> {
            // Repeated volatile reads observe publication of the flag.
            while (!ready) {
                Thread.onSpinWait(); // Hint only; not synchronization itself.
            }

            // Seeing the volatile publication also makes prior data visible.
            System.out.println("Data: " + data);
        });

        reader.start();

        data = 100;   // Ordinary write performed BEFORE publishing the flag.
        ready = true; // Volatile write safely publishes preceding writes.

        reader.join();
    }
}
```

Output: `Data: 100`.

This example uses a spin loop to demonstrate the JMM. Prefer blocking coordination for waits of uncertain length.

```mermaid
sequenceDiagram
    participant A as Writer
    participant B as Reader
    Note over A: Ordinary data = 100
    A->>A: Volatile ready = true
    A-->>B: Happens-before publication
    B->>B: Read ready as true
    Note over B: Guaranteed data = 100
```

A volatile reference does not make all operations on the referenced object thread-safe. Volatile also cannot make `count++` atomic.

### 9.3 synchronized vs volatile

| synchronized | volatile |
|---|---|
| Mutual exclusion and visibility | Visibility and ordering; no mutual exclusion |
| Protects compound updates/invariants | Appropriate for independent flags or published references |
| Can block for monitor | Does not acquire a monitor |
| Requires consistent monitor usage | Requires consistent use of the volatile field |

### 9.4 Happens-before

| Event A | Event B that follows through synchronization |
|---|---|
| Unlock monitor | Later acquisition of the same monitor |
| Write volatile field | Subsequent read of that field |
| Actions before Thread.start() | Started thread's actions |
| Thread's completed actions | Successful join that observes termination |
| Actions before executor submission | Submitted task's actions |
| Task actions | Successful Future.get() of result |
| Actions before insertion in concurrent collection | Subsequent access/removal of that element |
| Actions before countDown()/release() | Corresponding successful await()/acquire() |

Happens-before is transitive. Without these or equivalent guarantees, shared mutable data may be observed incorrectly.

### 9.5 Safe publication and double-checked locking

Safe publication means exposing an object with appropriate initialization visibility. Use static initialization, volatile reference publication, consistent locking, executor submission or concurrent collection transfer. Avoid leaking `this` from a constructor.

```java
class Singleton {
    // volatile is required for correct double-checked locking.
    private static volatile Singleton instance;

    private Singleton() {}

    static Singleton getInstance() {
        if (instance == null) {
            synchronized (Singleton.class) {
                // Another thread may have initialized it while we waited.
                if (instance == null) {
                    instance = new Singleton();
                }
            }
        }
        return instance;
    }
}
```

For ordinary lazy singleton initialization, prefer a static holder idiom or an enum when it fits the use case.

---

## 10. Explicit locks

The java.util.concurrent.locks package provides synchronization primitives with capabilities beyond intrinsic monitors.

### 10.1 ReentrantLock

```java
// ReentrantLockDemo.java
import java.util.concurrent.locks.Lock;
import java.util.concurrent.locks.ReentrantLock;

public class ReentrantLockDemo {
    static class Counter {
        private int value;
        private final Lock lock = new ReentrantLock();

        void increment() {
            // Acquire before the try block; release only if acquired.
            lock.lock();
            try {
                value++;
            } finally {
                // Even if the critical section fails, ownership is released.
                lock.unlock();
            }
        }

        int get() {
            lock.lock();
            try {
                return value;
            } finally {
                lock.unlock();
            }
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Counter counter = new Counter();
        Runnable task = () -> {
            for (int i = 0; i < 10_000; i++) {
                counter.increment();
            }
        };

        Thread a = new Thread(task);
        Thread b = new Thread(task);
        a.start();
        b.start();
        a.join();
        b.join();
        System.out.println(counter.get()); // 20000
    }
}
```

| Method | Behavior |
|---|---|
| `lock()` | Acquires lock, waiting when needed |
| `unlock()` | Releases lock |
| `tryLock()` | Immediately attempts acquisition |
| `tryLock(time, unit)` | Attempts acquisition within timeout |
| `lockInterruptibly()` | Allows interruption while acquiring |
| `newCondition()` | Returns a condition associated with the lock |

```java
// Imports: java.util.concurrent.TimeUnit
// The timed method throws InterruptedException.
if (lock.tryLock(2, TimeUnit.SECONDS)) {
    try {
        // Only run this code if acquisition succeeded.
        performOperation();
    } finally {
        lock.unlock();
    }
} else {
    // Report contention or retry with an appropriate policy.
    System.out.println("Could not acquire lock");
}
```

| synchronized | ReentrantLock |
|---|---|
| Releases monitor automatically | Requires manual unlock |
| Reentrant | Reentrant |
| No monitor-acquisition timeout | Supports timed tryLock |
| No interruptible monitor acquisition | Supports lockInterruptibly |
| One wait set per monitor | Multiple Condition objects |
| No selectable fairness | Optional fairness policy |

Use synchronized for simple cases; use explicit locks when their additional features are genuinely useful.

### 10.2 Condition

Conditions allow threads to wait for different predicates associated with one lock. For a bounded buffer, separate notEmpty and notFull conditions can reduce unnecessary wakeups.

```java
// ConditionDemo.java
import java.util.concurrent.locks.*;

public class ConditionDemo {
    static class Signal {
        private final Lock lock = new ReentrantLock();
        private final Condition readyCondition = lock.newCondition();
        private boolean ready;

        void awaitReady() throws InterruptedException {
            lock.lock();
            try {
                while (!ready) {
                    // Releases associated lock and reacquires before return.
                    readyCondition.await();
                }
            } finally {
                lock.unlock();
            }
        }

        void markReady() {
            lock.lock();
            try {
                ready = true;
                // Wake all interested waiters; they recheck the predicate.
                readyCondition.signalAll();
            } finally {
                lock.unlock();
            }
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Signal signal = new Signal();

        Thread waiter = new Thread(() -> {
            try {
                signal.awaitReady();
                System.out.println("Ready");
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        waiter.start();
        signal.markReady();
        waiter.join();
    }
}
```

| Object monitor | Condition |
|---|---|
| wait() | await() |
| notify() | signal() |
| notifyAll() | signalAll() |

### 10.3 ReadWriteLock

A read lock allows concurrent readers. A write lock excludes other readers and writers. This may benefit read-heavy state only when read-lock overhead and contention justify it.

```mermaid
flowchart TB
    R1["Reader A"] --> RL["Shared read lock"]
    R2["Reader B"] --> RL
    R3["Reader C"] --> RL
    RL --> D["Shared data"]
    W["Writer"] --> WL["Exclusive write lock"]
    WL --> D
    RL -. "Mutually exclusive with write lock" .- WL
```

```java
// ReadWriteLockDemo.java
import java.util.*;
import java.util.concurrent.locks.*;

public class ReadWriteLockDemo {
    static class Cache {
        private final Map<String, String> map = new HashMap<>();
        private final ReadWriteLock lock = new ReentrantReadWriteLock();

        String get(String key) {
            // Many readers can acquire the read lock concurrently.
            lock.readLock().lock();
            try {
                return map.get(key);
            } finally {
                lock.readLock().unlock();
            }
        }

        void put(String key, String value) {
            // A write requires exclusive access to the HashMap.
            lock.writeLock().lock();
            try {
                map.put(key, value);
            } finally {
                lock.writeLock().unlock();
            }
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Cache cache = new Cache();
        cache.put("language", "Java");

        Thread reader = new Thread(() ->
                System.out.println(cache.get("language")));
        Thread writer = new Thread(() ->
                cache.put("language", "Java 21"));

        reader.start();
        writer.start();
        reader.join();
        writer.join();
    }
}
```

Do not attempt to acquire the write lock while retaining only the read lock of ReentrantReadWriteLock; upgrading that way can wait indefinitely.

### 10.4 StampedLock (Java 8+)

StampedLock supports read locks, write locks and optimistic reads. It is not reentrant. An optimistic reader must validate the stamp before trusting the values read.

```java
// StampedLockDemo.java
import java.util.concurrent.locks.StampedLock;

public class StampedLockDemo {
    static class Position {
        private double x, y;
        private final StampedLock lock = new StampedLock();

        void move(double newX, double newY) {
            long stamp = lock.writeLock(); // Exclusive write ownership.
            try {
                x = newX;
                y = newY;
            } finally {
                lock.unlockWrite(stamp);
            }
        }

        double distance() {
            long stamp = lock.tryOptimisticRead();
            double localX = x;
            double localY = y;

            // Optimistic read could have overlapped a write.
            if (!lock.validate(stamp)) {
                stamp = lock.readLock();
                try {
                    // Re-read consistently under the real read lock.
                    localX = x;
                    localY = y;
                } finally {
                    lock.unlockRead(stamp);
                }
            }
            return Math.hypot(localX, localY);
        }
    }

    public static void main(String[] args) {
        Position position = new Position();
        position.move(3, 4);
        System.out.println(position.distance()); // 5.0
    }
}
```

```mermaid
flowchart TD
    A["tryOptimisticRead()"] --> B["Copy fields locally"]
    B --> C{"validate(stamp)?"}
    C -->|Yes| D["Use copied values"]
    C -->|No| E["Acquire read lock"]
    E --> F["Re-read fields"]
    F --> G["Release read lock"]
    G --> D
```

Optimistic reads require care: intermediate values may be inconsistent before validation, so do not perform operations that depend on those values being valid before verifying them.

### 10.5 AbstractQueuedSynchronizer and LockSupport

AQS is a framework for synchronizers such as ReentrantLock, Semaphore and CountDownLatch. It maintains synchronization state and manages an acquisition queue. Implementations define what successful shared or exclusive acquisition means.

```mermaid
flowchart TB
    A["ReentrantLock"] --> Q["AbstractQueuedSynchronizer"]
    B["Semaphore"] --> Q
    C["CountDownLatch"] --> Q
    Q --> S["Atomic synchronization state"]
    Q --> W["Waiting acquisition queue"]
    W --> P["LockSupport park / unpark"]
```

LockSupport provides a permit-based mechanism to park and unpark threads. Park can return for reasons other than an unpark, so callers must check a condition in a loop. Most application code should use higher-level utilities. Internal queue mechanics are implementation details and not a promise of strict FIFO fairness.

---

## 11. Atomic classes and CAS

### 11.1 AtomicInteger

```java
// AtomicCounterDemo.java
import java.util.concurrent.atomic.AtomicInteger;

public class AtomicCounterDemo {
    public static void main(String[] args) throws InterruptedException {
        AtomicInteger counter = new AtomicInteger();

        Runnable task = () -> {
            for (int i = 0; i < 100_000; i++) {
                // Atomic read-modify-write; no explicit monitor required.
                counter.incrementAndGet();
            }
        };

        Thread a = new Thread(task);
        Thread b = new Thread(task);

        a.start();
        b.start();
        a.join();
        b.join();

        System.out.println(counter.get()); // 200000
    }
}
```

| AtomicInteger operation | Result |
|---|---|
| get() / set(value) | Read or set |
| getAndSet(value) | Set and return old value |
| incrementAndGet() | Increment, return new value |
| getAndIncrement() | Increment, return old value |
| decrementAndGet() | Decrement, return new value |
| getAndDecrement() | Decrement, return old value |
| addAndGet(delta) | Add, return new value |
| getAndAdd(delta) | Add, return old value |
| compareAndSet(expected, update) | Update only when expected matches |
| updateAndGet(function) | Atomic function-based update |

### 11.2 Compare-And-Set (CAS)

CAS checks an expected value and atomically replaces it when it matches. If another thread changes the value first, retry or report contention.

```mermaid
flowchart TD
    A["Read current value"] --> B["Calculate new value"]
    B --> C{"CAS(expected, new) succeeded?"}
    C -->|Yes| D["Return"]
    C -->|No| A
```

```java
// CasDemo.java
import java.util.concurrent.atomic.AtomicInteger;

public class CasDemo {
    static void increment(AtomicInteger number) {
        int expected;
        int update;

        do {
            expected = number.get(); // Snapshot used as expected value.
            update = expected + 1;
            // If another thread changed number, retry with the new value.
        } while (!number.compareAndSet(expected, update));
    }

    public static void main(String[] args) {
        AtomicInteger value = new AtomicInteger(10);

        System.out.println(value.compareAndSet(10, 20)); // true
        System.out.println(value.compareAndSet(10, 30)); // false
        increment(value);
        System.out.println(value.get()); // 21
    }
}
```

Atomic operation implementations may use processor instructions and JVM intrinsics. Their exact internals are not guaranteed by the API. CAS retry loops can become expensive under contention. Update functions may be called multiple times, so they should be side-effect-free.

### 11.3 ABA problem

```text
Thread A reads reference A
Thread B changes A -> B -> A
Thread A compares against A: CAS may succeed without detecting the change
```

When detecting changes matters, use a version stamp:

```java
AtomicStampedReference<String> ref =
        new AtomicStampedReference<>("A", 0);

// Update both the reference and its version atomically.
boolean changed = ref.compareAndSet("A", "B", 0, 1);
```

AtomicStampedReference compares reference identity, not equals().

### 11.4 Other atomic types

| Class | Use |
|---|---|
| AtomicInteger / AtomicLong | Atomic numeric operations |
| AtomicBoolean | Atomic flag operations |
| AtomicReference | Atomically replace object references |
| AtomicIntegerArray / AtomicLongArray | Atomic per-element operations |
| AtomicStampedReference | Reference plus version stamp |
| AtomicMarkableReference | Reference plus boolean marker |
| LongAdder / DoubleAdder | Scalable metrics accumulation |
| LongAccumulator / DoubleAccumulator | Scalable custom accumulation |

```java
// Java 8+: distribute contended metric updates across internal cells.
LongAdder requests = new LongAdder();
requests.increment();
requests.add(5);
System.out.println(requests.sum()); // 6 when there are no concurrent updates
```

LongAdder.sum() is not an atomic snapshot while updates are in flight. Use AtomicLong when an exact atomic read/update of the counter is required. Separate atomic variables do not automatically protect multi-field invariants.

---

## 12. Concurrent collections

Ordinary collections such as ArrayList and HashMap are not designed for unsynchronized concurrent mutation.

| Ordinary collection | Concurrent alternative |
|---|---|
| ArrayList | CopyOnWriteArrayList |
| HashMap | ConcurrentHashMap |
| HashSet | ConcurrentHashMap.newKeySet() |
| TreeMap / TreeSet | ConcurrentSkipListMap / ConcurrentSkipListSet |
| Queue | ConcurrentLinkedQueue |
| Deque | ConcurrentLinkedDeque |
| Bounded producer-consumer queue | ArrayBlockingQueue / bounded LinkedBlockingQueue |

### 12.1 Synchronized wrappers

```java
List<Integer> list = Collections.synchronizedList(new ArrayList<>());

// Iteration must lock the wrapper, not the original underlying list.
synchronized (list) {
    for (Integer value : list) {
        System.out.println(value);
    }
}
```

Individual operations are synchronized, but check-then-act sequences or traversal can still need external synchronization.

### 12.2 ConcurrentHashMap

```java
// ConcurrentMapDemo.java
import java.util.concurrent.ConcurrentHashMap;

public class ConcurrentMapDemo {
    public static void main(String[] args) throws InterruptedException {
        ConcurrentHashMap<String, Integer> counts =
                new ConcurrentHashMap<>();

        Runnable task = () -> {
            for (int i = 0; i < 1000; i++) {
                // merge performs this update atomically for the key.
                counts.merge("requests", 1, Integer::sum);
            }
        };

        Thread a = new Thread(task);
        Thread b = new Thread(task);
        a.start();
        b.start();
        a.join();
        b.join();

        System.out.println(counts.get("requests")); // 2000
    }
}
```

Avoid:

```java
// UNSAFE compound operation: another thread can insert between calls.
if (!map.containsKey("user")) {
    map.put("user", 1);
}
```

Prefer:

```java
map.putIfAbsent("user", 1);                 // Insert only if absent.
map.computeIfAbsent("user", key -> 1);    // Compute missing value.
map.computeIfPresent("user", (k, v) -> v + 1);
map.merge("user", 1, Integer::sum);        // Insert or combine.
map.replace("user", 1, 2);                 // Conditional replacement.
```

Modern JDK implementations use techniques such as CAS, per-bin synchronization and tree bins under certain collision conditions, rather than the fixed segment design of older JDKs. Reads are generally non-blocking; entire-map observations are not atomic snapshots. Null keys and values are prohibited. Iterators are weakly consistent. Keep mapping functions short and do not recursively modify the same map from them.

### 12.3 CopyOnWriteArrayList

```mermaid
flowchart LR
    I["Existing iterator"] --> A["Original array: A, B, C"]
    L["List"] --> B["New array: A, B, C, D"]
    A -. "Copy on applicable write" .-> B
    N["New iterator"] --> B
```

```java
// CopyOnWriteDemo.java
import java.util.*;
import java.util.concurrent.CopyOnWriteArrayList;

public class CopyOnWriteDemo {
    public static void main(String[] args) {
        CopyOnWriteArrayList<String> list = new CopyOnWriteArrayList<>();
        list.add("A");
        list.add("B");

        Iterator<String> snapshot = list.iterator();
        list.add("C"); // Creates a new backing array.

        // Old iterator still sees the previous snapshot.
        snapshot.forEachRemaining(System.out::println); // A, B
        System.out.println(list); // [A, B, C]
    }
}
```

Ideal for small, read-heavy collections such as event listeners. Frequent mutation or large arrays makes copying expensive.

### 12.4 BlockingQueue

| Operation | Throws/returns immediately | Waits indefinitely | Waits with timeout |
|---|---|---|---|
| Insert | add(), offer() | put() | offer(time, unit) |
| Remove | remove(), poll() | take() | poll(time, unit) |
| Examine | element(), peek() | — | — |

| Implementation | Behavior |
|---|---|
| ArrayBlockingQueue | Bounded FIFO array |
| LinkedBlockingQueue | Optionally bounded FIFO linked queue |
| PriorityBlockingQueue | Logically unbounded priority queue |
| SynchronousQueue | Direct handoff, zero storage capacity |
| DelayQueue | Obtains elements after their delay expires |

```mermaid
flowchart LR
    P["Producer"] -->|"put()"| Q["Bounded BlockingQueue"]
    Q -->|"take()"| C["Consumer"]
    Q -. "Full: producer waits" .-> P
    Q -. "Empty: consumer waits" .-> C
```

```java
// BlockingQueueDemo.java
import java.util.concurrent.*;

public class BlockingQueueDemo {
    public static void main(String[] args) throws InterruptedException {
        BlockingQueue<Integer> queue = new ArrayBlockingQueue<>(3);

        Thread producer = new Thread(() -> {
            try {
                for (int i = 1; i <= 10; i++) {
                    // Blocks only while the bounded queue has no space.
                    queue.put(i);
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        Thread consumer = new Thread(() -> {
            try {
                for (int i = 1; i <= 10; i++) {
                    // Blocks while the queue is empty; no manual wait/notify.
                    System.out.println("Consumed: " + queue.take());
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        producer.start();
        consumer.start();
        producer.join();
        consumer.join();
    }
}
```

This finite example assumes both sides complete their agreed count. A production queue workflow should also coordinate cancellation, producer closure and consumer termination.

---

## 13. Executor Framework and thread pools

### 13.1 Why use executors?

Creating a platform thread per task can exhaust memory and OS resources. An executor separates task submission from execution and can reuse workers, queue work, reject excess work or create one virtual thread per task.

```mermaid
flowchart LR
    T1["Task A"] --> Q["Task queue"]
    T2["Task B"] --> Q
    T3["Task C"] --> Q
    Q --> W1["Worker 1"]
    Q --> W2["Worker 2"]
    Q --> W3["Worker 3"]
    W1 --> R["Results / completion"]
    W2 --> R
    W3 --> R
```

### 13.2 Type hierarchy

```mermaid
classDiagram
    class Executor {
        <<interface>>
        +execute(Runnable)
    }
    class ExecutorService {
        <<interface>>
        +submit()
        +shutdown()
    }
    class ScheduledExecutorService {
        <<interface>>
        +schedule()
    }
    class AbstractExecutorService
    class ThreadPoolExecutor
    class ScheduledThreadPoolExecutor
    class ForkJoinPool
    Executor <|-- ExecutorService
    ExecutorService <|-- ScheduledExecutorService
    ExecutorService <|.. AbstractExecutorService
    AbstractExecutorService <|-- ThreadPoolExecutor
    AbstractExecutorService <|-- ForkJoinPool
    ThreadPoolExecutor <|-- ScheduledThreadPoolExecutor
    ScheduledExecutorService <|.. ScheduledThreadPoolExecutor
```

Executors is a utility class, not the executor interface. Executor.execute() does not guarantee asynchronous execution: implementations choose how and where tasks run.

| ExecutorService method | Purpose |
|---|---|
| execute(Runnable) | Run task without returned Future |
| submit(Runnable/Callable) | Submit task and return Future |
| invokeAll(tasks) | Wait for all submitted tasks |
| invokeAny(tasks) | Return one successful result, if available |
| shutdown() | Reject new work; finish accepted work |
| shutdownNow() | Attempt interruption, return tasks not started |
| awaitTermination() | Wait for termination up to timeout |
| isShutdown() / isTerminated() | Inspect lifecycle |

### 13.3 Executor factories

| Factory | Characteristics |
|---|---|
| newFixedThreadPool(n) | Fixed workers, unbounded queue |
| newCachedThreadPool() | Grows worker count as needed, direct handoff |
| newSingleThreadExecutor() | One worker, sequential tasks, unbounded queue |
| newScheduledThreadPool(n) | Delayed and periodic tasks |
| newWorkStealingPool() | Work-stealing executor |
| newVirtualThreadPerTaskExecutor() | One virtual thread per task (Java 21+) |

```java
// FixedPoolDemo.java
import java.util.concurrent.*;

public class FixedPoolDemo {
    public static void main(String[] args) throws InterruptedException {
        ExecutorService pool = Executors.newFixedThreadPool(3);

        try {
            for (int i = 1; i <= 8; i++) {
                final int id = i; // Capture an effectively final task ID.
                pool.execute(() -> {
                    System.out.println("Task " + id + " on " +
                            Thread.currentThread().getName());
                });
            }
        } finally {
            // Stop accepting new tasks while allowing queued tasks to finish.
            pool.shutdown();
            if (!pool.awaitTermination(5, TimeUnit.SECONDS)) {
                pool.shutdownNow(); // Request cancellation on timeout.
            }
        }
    }
}
```

The provided fixed pool is suitable for this finite workload. Unbounded queues can grow without limit under sustained overload; cached pools can create too many platform threads. Configure explicit limits for production.

### 13.4 ThreadPoolExecutor configuration

```java
// BoundedPoolDemo.java
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;

public class BoundedPoolDemo {
    public static void main(String[] args) throws InterruptedException {
        AtomicInteger workerId = new AtomicInteger();

        // A named thread factory makes worker identification easier.
        ThreadFactory factory = task ->
                new Thread(task, "order-worker-" + workerId.incrementAndGet());

        ThreadPoolExecutor executor = new ThreadPoolExecutor(
                2,                         // Core pool size
                4,                         // Maximum pool size
                30, TimeUnit.SECONDS,      // Idle timeout for excess workers
                new ArrayBlockingQueue<>(6), // Bounded pending work
                factory,
                new ThreadPoolExecutor.CallerRunsPolicy() // Backpressure
        );

        try {
            for (int i = 1; i <= 14; i++) {
                final int id = i;
                executor.execute(() -> {
                    System.out.println("Task " + id + ": " +
                            Thread.currentThread().getName());
                });
            }
        } finally {
            executor.shutdown();
            if (!executor.awaitTermination(5, TimeUnit.SECONDS)) {
                executor.shutdownNow();
            }
        }
    }
}
```

```mermaid
flowchart TD
    A["Submit task"] --> B{"Executor running?"}
    B -->|No| X["Reject"]
    B -->|Yes| C{"Workers below core size?"}
    C -->|Yes| D["Create worker"]
    C -->|No| E{"Queue accepts task?"}
    E -->|Yes| F["Enqueue task"]
    E -->|No| G{"Workers below maximum?"}
    G -->|Yes| H["Create extra worker"]
    G -->|No| X
    F --> I["Worker takes pending task"]
```

The real implementation rechecks executor state after enqueueing and handles races with worker termination; the diagram summarizes the usual acceptance path.

**Example:** core = 2, max = 4, queue = 6. If 14 long-lived tasks arrive before any completes, ordinarily 4 occupy workers, 6 wait in the queue and 4 reach the rejection handler. CallerRunsPolicy can then execute those rejected tasks in the submitter, which slows further submissions.

| Rejection policy | Behavior |
|---|---|
| AbortPolicy | Throws RejectedExecutionException |
| CallerRunsPolicy | Runs task in caller unless executor is shut down |
| DiscardPolicy | Silently drops task |
| DiscardOldestPolicy | Drops queue head and retries |

Silent rejection policies are unsafe for important work whose completion must be tracked (e.g. submitted Future may never complete). CallerRunsPolicy may be inappropriate for event loops or request threads that must stay responsive.

### 13.5 Thread pool sizing and backpressure

CPU-bound: begin near available processors and benchmark.

```java
int cores = Runtime.getRuntime().availableProcessors();
```

I/O-bound platform-thread pool rough starting estimate:

```text
threads ≈ cores × target CPU utilization × (1 + wait time / compute time)

Example: 8 cores, 80 ms waiting, 20 ms computing, target = 1.0
8 × (1 + 80/20) = 40 threads (starting estimate, not a guarantee)
```

Measure real contention, queue time, memory limits, timeouts, connection pool size and downstream capacity. Limit outstanding submissions. With virtual threads, constrain scarce resources directly instead of pooling the virtual threads themselves.

### 13.6 ScheduledExecutorService

```java
// ScheduledDemo.java
import java.util.concurrent.*;

public class ScheduledDemo {
    public static void main(String[] args) throws InterruptedException {
        ScheduledExecutorService scheduler =
                Executors.newScheduledThreadPool(1);

        try {
            // Execute once after a delay.
            scheduler.schedule(() -> System.out.println("One-time task"),
                    100, TimeUnit.MILLISECONDS);

            // Execute periodically, targeting scheduled start times.
            ScheduledFuture<?> periodic = scheduler.scheduleAtFixedRate(
                    () -> System.out.println("Heartbeat"),
                    0, 100, TimeUnit.MILLISECONDS);

            Thread.sleep(350); // Demonstration observation period.
            periodic.cancel(false); // Stop future runs.
        } finally {
            scheduler.shutdown();
            if (!scheduler.awaitTermination(2, TimeUnit.SECONDS)) {
                scheduler.shutdownNow();
            }
        }
    }
}
```

```text
Task duration: 2 seconds; period / delay: 5 seconds

Fixed rate:
start 0s [work] 5s [work] 10s [work] 15s [work]

Fixed delay:
start 0s [work] 7s [work] 14s [work] 21s [work]
```

Fixed rate targets a periodic schedule; fixed delay measures from completion to the next start. Successive executions of a periodic task do not overlap. If a run throws an uncaught exception, subsequent periodic executions are normally suppressed.

### 13.7 Graceful shutdown

```java
// A reusable bounded shutdown pattern.
static void shutdown(ExecutorService executor) {
    executor.shutdown(); // No new work accepted.

    try {
        if (!executor.awaitTermination(30, TimeUnit.SECONDS)) {
            executor.shutdownNow(); // Interrupt running tasks, drain queued work.

            if (!executor.awaitTermination(30, TimeUnit.SECONDS)) {
                System.err.println("Executor did not terminate");
            }
        }
    } catch (InterruptedException e) {
        executor.shutdownNow();
        Thread.currentThread().interrupt(); // Do not swallow interruption.
    }
}
```

shutdownNow() does not force an uncooperative task to terminate. Track and explicitly cancel pending Future objects when callers need cancellation outcomes. Since Java 19, ExecutorService implements AutoCloseable, so try-with-resources can manage its lifetime; close waits for termination.

---

## 14. Callable, Future and CompletionService

Runnable.run() returns void and cannot declare checked exceptions. Callable.call() returns a result and can declare checked exceptions.

### 14.1 Callable and Future

```java
// CallableDemo.java
import java.util.concurrent.*;

public class CallableDemo {
    public static void main(String[] args) throws Exception {
        ExecutorService executor = Executors.newSingleThreadExecutor();

        try {
            Callable<Integer> task = () -> {
                // A Callable can throw checked exceptions.
                Thread.sleep(100);
                return 10 + 20;
            };

            Future<Integer> future = executor.submit(task);

            // Main may do unrelated work here before requesting result.
            System.out.println("Task submitted");

            // Wait for successful completion; failure is wrapped.
            System.out.println(future.get()); // 30
        } finally {
            executor.shutdown();
        }
    }
}
```

| Runnable | Callable |
|---|---|
| run() | call() |
| void return | Generic result V |
| No declared checked exceptions | May throw Exception |
| Thread or executor | Usually executor or FutureTask |

| Future method | Meaning |
|---|---|
| get() | Wait for result |
| get(timeout, unit) | Wait up to timeout |
| isDone() | Success, failure or cancellation completed |
| isCancelled() | Task was cancelled |
| cancel(mayInterruptIfRunning) | Attempt cancellation |
| state() | Inspect completion state (Java 19+) |
| resultNow() / exceptionNow() | Obtain already available outcome (Java 19+) |

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Running
    Running --> Success
    Running --> Failure
    Pending --> Cancelled
    Running --> Cancelled: cancellation succeeds
    Success --> [*]
    Failure --> [*]
    Cancelled --> [*]
```

This is a conceptual task lifecycle, not a list of the official Future.State enum values. Cancellation can mark the Future complete before underlying work physically stops.

```java
try {
    // Timeout limits this waiting call, not the task's lifetime.
    Integer result = future.get(2, TimeUnit.SECONDS);
} catch (TimeoutException e) {
    // Cooperatively request interruption of a running FutureTask.
    future.cancel(true);
}
```

### 14.2 FutureTask

```java
// FutureTaskDemo.java
import java.util.concurrent.FutureTask;

public class FutureTaskDemo {
    public static void main(String[] args) throws Exception {
        // FutureTask implements both Runnable and Future.
        FutureTask<Integer> task = new FutureTask<>(() -> 100);

        Thread worker = new Thread(task);
        worker.start();

        // Retrieve the Callable's result after execution.
        System.out.println(task.get()); // 100
        worker.join();
    }
}
```

### 14.3 ExecutorCompletionService

Retrieves completed tasks in completion order rather than submission order.

```java
// CompletionServiceDemo.java
import java.util.concurrent.*;

public class CompletionServiceDemo {
    public static void main(String[] args) throws Exception {
        ExecutorService executor = Executors.newFixedThreadPool(3);

        try {
            CompletionService<Integer> service =
                    new ExecutorCompletionService<>(executor);

            service.submit(() -> { Thread.sleep(200); return 10; });
            service.submit(() -> { Thread.sleep(100); return 20; });
            service.submit(() -> 30);

            // Each take waits for the next completed Future.
            for (int i = 0; i < 3; i++) {
                System.out.println(service.take().get());
            }
        } finally {
            executor.shutdown();
        }
    }
}
```

Useful when successful or failed task outcomes should be processed as soon as they become available.

---

## 15. CompletableFuture

CompletableFuture (Java 8+) combines Future with CompletionStage, allowing transformations, asynchronous dependencies, recovery and independent task composition.

```mermaid
flowchart LR
    A["supplyAsync: fetch user"] --> B["thenApply: transform"]
    B --> C["thenCompose: fetch dependent data"]
    C --> D["thenAccept: consume result"]
    A -. "Failure" .-> E["exceptionally / handle"]
    B -. "Failure" .-> E
    C -. "Failure" .-> E
```

### 15.1 Creation, transformation and consumption

```java
// CompletablePipelineDemo.java
import java.util.concurrent.*;

public class CompletablePipelineDemo {
    public static void main(String[] args) {
        ExecutorService executor = Executors.newFixedThreadPool(2);

        try {
            CompletableFuture<Void> log = CompletableFuture.runAsync(
                    () -> System.out.println("Started"), executor);

            CompletableFuture<Integer> result = CompletableFuture
                    // supplyAsync produces a result using our executor.
                    .supplyAsync(() -> 10, executor)

                    // thenApply transforms a successful result.
                    .thenApply(value -> value * 2)
                    .thenApply(value -> value + 5);

            // thenAccept consumes a result; returns CompletableFuture<Void>.
            CompletableFuture<Void> display =
                    result.thenAccept(System.out::println); // 25

            // thenRun ignores the previous value and runs only on success.
            CompletableFuture<Void> finished =
                    display.thenRun(() -> System.out.println("Completed"));

            CompletableFuture.allOf(log, finished).join();
        } finally {
            executor.shutdown();
        }
    }
}
```

### 15.2 thenCompose vs thenApply

```java
CompletableFuture<Integer> userId =
        CompletableFuture.completedFuture(101);

// thenApply maps T -> U. Here U itself is another CompletableFuture.
CompletableFuture<CompletableFuture<String>> nested =
        userId.thenApply(id ->
                CompletableFuture.completedFuture("User-" + id));

// thenCompose flattens T -> CompletionStage<U> into CompletionStage<U>.
CompletableFuture<String> flat =
        userId.thenCompose(id ->
                CompletableFuture.completedFuture("User-" + id));

System.out.println(flat.join()); // User-101
```

### 15.3 Combining independent tasks

```mermaid
flowchart TB
    P["Price = 100"] --> C["thenCombine(Integer::sum)"]
    T["Tax = 18"] --> C
    C --> R["Total = 118"]
    R --> F["thenAccept"]
```

```java
// CompletableCombineDemo.java
import java.util.concurrent.*;

public class CompletableCombineDemo {
    public static void main(String[] args) {
        ExecutorService executor = Executors.newFixedThreadPool(2);

        try {
            CompletableFuture<Integer> price =
                    CompletableFuture.supplyAsync(() -> 100, executor);
            CompletableFuture<Integer> tax =
                    CompletableFuture.supplyAsync(() -> 18, executor);

            // Both computations are independent; combine on success.
            CompletableFuture<Integer> total =
                    price.thenCombine(tax, Integer::sum);

            System.out.println(total.join()); // 118

            // allOf completes after all input futures finish.
            CompletableFuture.allOf(price, tax).join();

            // anyOf completes with the first outcome, success or failure.
            Object first = CompletableFuture.anyOf(price, tax).join();
            System.out.println("One completed value: " + first);
        } finally {
            executor.shutdown();
        }
    }
}
```

allOf returns CompletableFuture<Void>; retrieve typed results individually after it completes. anyOf does not automatically cancel remaining work.

### 15.4 Exception handling

```java
// CompletableErrorDemo.java
import java.util.concurrent.*;

public class CompletableErrorDemo {
    public static void main(String[] args) {
        CompletableFuture<Integer> failure =
                CompletableFuture.supplyAsync(() -> {
                    throw new IllegalStateException("Service unavailable");
                });

        // exceptionally runs only when an upstream stage fails.
        CompletableFuture<Integer> recovered =
                failure.exceptionally(ex -> -1);

        // handle can transform either a successful result or a failure.
        CompletableFuture<String> description =
                failure.handle((result, error) ->
                        error == null ? "Result: " + result : "Fallback");

        // whenComplete observes outcome and normally preserves it.
        CompletableFuture<Integer> observed = failure.whenComplete(
                (result, error) -> System.out.println(
                        error == null ? "Success" : "Failure observed"));

        System.out.println(recovered.join());   // -1
        System.out.println(description.join()); // Fallback

        try {
            observed.join();
        } catch (CompletionException e) {
            System.out.println(e.getCause().getMessage());
        }
    }
}
```

| Method | Success | Failure |
|---|---|---|
| exceptionally | Passes value through | Returns recovery value |
| handle | Transforms value | Transforms exception |
| whenComplete | Observes value | Observes exception; normally preserves failure |

### 15.5 Async vs non-Async stages

Non-Async dependent actions may run on the thread completing the previous stage or another participating caller thread. Async variants use the default async executor (normally the common ForkJoinPool) unless an executor is supplied.

```java
future.thenApply(value -> value * 2); // No explicit executor.
future.thenApplyAsync(value -> value * 2); // Default async executor.
future.thenApplyAsync(value -> value * 2, executor); // Dedicated executor.
```

Avoid accidentally blocking shared common-pool workers with long network/database calls. Choose a suitable execution mechanism; do not assume every stage starts a brand-new thread.

### 15.6 get(), join() and timeouts

| get() | join() |
|---|---|
| Checked ExecutionException | Unchecked CompletionException |
| Interruptible wait | No declared InterruptedException |
| Timed overload exists | No timed overload |
| Available on Future | Available on CompletableFuture |

CancellationException can be thrown directly if cancelled.

```java
// Java 9+: complete exceptionally on timeout.
future.orTimeout(3, TimeUnit.SECONDS);

// Alternative: complete the future normally with a fallback on timeout.
otherFuture.completeOnTimeout("Default", 3, TimeUnit.SECONDS);
```

Timeout methods change future completion behavior. They do not guarantee cancellation of the underlying operation. Apply actual I/O deadlines and cancellation separately.

---

## 16. Advanced synchronizers

### 16.1 Semaphore — limited concurrent access

A semaphore tracks permits. acquire() waits until a permit is available; release() makes one available. It limits concurrency, not requests per second.

```mermaid
flowchart LR
    A["Thread A"] --> P1["Permit 1"]
    B["Thread B"] --> P2["Permit 2"]
    C["Thread C"] --> W["Wait"]
    P1 --> S["Resource"]
    P2 --> S
    S -. "release()" .-> W
```

```java
// SemaphoreDemo.java
import java.util.concurrent.*;

public class SemaphoreDemo {
    public static void main(String[] args) throws InterruptedException {
        Semaphore limiter = new Semaphore(2);
        ExecutorService pool = Executors.newFixedThreadPool(4);

        try {
            for (int i = 1; i <= 6; i++) {
                final int id = i;

                pool.submit(() -> {
                    try {
                        limiter.acquire(); // Wait for one of two permits.
                        try {
                            // Only two tasks may be inside at once.
                            System.out.println("Access: " + id);
                            Thread.sleep(50);
                        } finally {
                            // Release ONLY after successful acquisition.
                            limiter.release();
                        }
                    } catch (InterruptedException e) {
                        Thread.currentThread().interrupt();
                    }
                });
            }
        } finally {
            pool.shutdown();
            if (!pool.awaitTermination(5, TimeUnit.SECONDS)) {
                pool.shutdownNow();
            }
        }
    }
}
```

Use for limiting simultaneous external calls, file access or another scarce resource. Unlike ReentrantLock, permits do not have thread ownership.

### 16.2 CountDownLatch — one-time event coordination

```mermaid
sequenceDiagram
    participant M as Waiting main thread
    participant L as Latch count = 3
    participant A as Worker A
    participant B as Worker B
    participant C as Worker C
    M->>L: await()
    A->>L: countDown() -> 2
    B->>L: countDown() -> 1
    C->>L: countDown() -> 0
    L-->>M: Continue
```

```java
// LatchDemo.java
import java.util.concurrent.*;

public class LatchDemo {
    public static void main(String[] args) throws InterruptedException {
        CountDownLatch latch = new CountDownLatch(3);

        Runnable initialize = () -> {
            try {
                // An actual task might initialize an application service.
                System.out.println("Task finished");
            } finally {
                // Always report completion, even if an operation throws.
                latch.countDown();
            }
        };

        for (int i = 0; i < 3; i++) {
            new Thread(initialize).start();
        }

        latch.await(); // Wait for all three completion events.
        System.out.println("All tasks completed");
    }
}
```

CountDownLatch cannot be reset. Count reaching zero indicates that its events were signaled, not necessarily that every task succeeded.

### 16.3 CyclicBarrier — reusable rendezvous

```mermaid
sequenceDiagram
    participant A as Worker A
    participant B as Worker B
    participant C as Worker C
    participant G as Barrier (3 parties)
    A->>G: await after phase 1
    B->>G: await after phase 1
    C->>G: await after phase 1
    Note over G: All parties arrived; execute barrier action
    G-->>A: Start phase 2
    G-->>B: Start phase 2
    G-->>C: Start phase 2
```

```java
// BarrierDemo.java
import java.util.concurrent.*;

public class BarrierDemo {
    public static void main(String[] args) throws InterruptedException {
        CyclicBarrier barrier = new CyclicBarrier(3,
                () -> System.out.println("All arrived at barrier"));

        Runnable task = () -> {
            try {
                System.out.println("Phase 1 complete");

                // Each participant waits until all three arrive.
                barrier.await(2, TimeUnit.SECONDS);

                System.out.println("Phase 2 started");
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            } catch (BrokenBarrierException | TimeoutException e) {
                System.err.println("Coordination failed");
            }
        };

        Thread[] workers = new Thread[3];

        for (int i = 0; i < workers.length; i++) {
            workers[i] = new Thread(task);
            workers[i].start();
        }
        for (Thread worker : workers) {
            worker.join();
        }
    }
}
```

After a successful trip, the barrier can be reused. A timeout or interruption can break a barrier and release other waiting participants exceptionally.

### 16.4 Phaser — dynamic, reusable phases

```java
// PhaserDemo.java
import java.util.concurrent.Phaser;

public class PhaserDemo {
    public static void main(String[] args) throws InterruptedException {
        Phaser phaser = new Phaser(1); // Register main as one participant.

        Thread[] workers = new Thread[3];

        for (int i = 0; i < workers.length; i++) {
            phaser.register(); // Dynamically register each worker.

            workers[i] = new Thread(() -> {
                try {
                    System.out.println("Phase 1 work");

                    // Wait for registered participants to finish phase 0.
                    phaser.arriveAndAwaitAdvance();

                    System.out.println("Phase 2 work");
                } finally {
                    // Signal arrival and remove worker from future phases.
                    phaser.arriveAndDeregister();
                }
            });
            workers[i].start();
        }

        phaser.arriveAndAwaitAdvance();
        phaser.arriveAndDeregister();

        for (Thread worker : workers) {
            worker.join();
        }
    }
}
```

Use Phaser when participants can join or leave multi-phase computations. arriveAndAwaitAdvance() itself is not interruptible; interruptible/timed phase waiting is available through other Phaser methods.

### 16.5 Exchanger — two-thread handoff

```java
// ExchangerDemo.java
import java.util.concurrent.*;

public class ExchangerDemo {
    public static void main(String[] args) throws InterruptedException {
        Exchanger<String> exchange = new Exchanger<>();

        Thread a = new Thread(() -> {
            try {
                // Offer A and wait for the other participant's value.
                System.out.println("A received: " + exchange.exchange("A"));
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        Thread b = new Thread(() -> {
            try {
                System.out.println("B received: " + exchange.exchange("B"));
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        a.start();
        b.start();
        a.join();
        b.join();
    }
}
```

| Utility | Use case | Reusable? |
|---|---|---|
| Semaphore | Limit concurrent access | Yes |
| CountDownLatch | Wait until N events occur | No |
| CyclicBarrier | Fixed group rendezvous | Yes |
| Phaser | Flexible phase coordination | Yes |
| Exchanger | Pairwise handoff | Yes |
| Condition | Wait for a predicate under a lock | Yes |

---

## 17. Fork/Join and parallel streams

### 17.1 Fork/Join Framework (Java 7+)

A divide-and-conquer framework for CPU-intensive tasks that can be partitioned into smaller independent subtasks. Workers use work stealing to balance available work.

```mermaid
flowchart TD
    A["Sum 1..8"] --> B["Sum 1..4"]
    A --> C["Sum 5..8"]
    B --> D["1+2=3"]
    B --> E["3+4=7"]
    C --> F["5+6=11"]
    C --> G["7+8=15"]
    D --> H["10"]
    E --> H
    F --> I["26"]
    G --> I
    H --> J["36"]
    I --> J
```

| Class | Role |
|---|---|
| ForkJoinPool | Executes work-stealing tasks |
| RecursiveTask<V> | Recursive result-producing task |
| RecursiveAction | Recursive task without return |
| ForkJoinTask | Base task abstraction |

```java
// ForkJoinDemo.java
import java.util.concurrent.*;
import java.util.stream.IntStream;

public class ForkJoinDemo {
    static class SumTask extends RecursiveTask<Long> {
        private static final int THRESHOLD = 1000;
        private final int[] data;
        private final int start, end;

        SumTask(int[] data, int start, int end) {
            this.data = data;
            this.start = start;
            this.end = end;
        }

        @Override
        protected Long compute() {
            // Base case: compute a small range sequentially.
            if (end - start <= THRESHOLD) {
                long sum = 0; // long prevents int overflow for this example.
                for (int i = start; i < end; i++) {
                    sum += data[i];
                }
                return sum;
            }

            int mid = start + (end - start) / 2;
            SumTask left = new SumTask(data, start, mid);
            SumTask right = new SumTask(data, mid, end);

            // Make one half available for another worker.
            left.fork();

            // Work on the other half in the current worker.
            long rightResult = right.compute();

            // Join the forked task, then combine the independent results.
            return left.join() + rightResult;
        }
    }

    public static void main(String[] args) {
        int[] data = IntStream.rangeClosed(1, 100_000).toArray();
        ForkJoinPool pool = new ForkJoinPool();

        try {
            System.out.println(pool.invoke(
                    new SumTask(data, 0, data.length))); // 5000050000
        } finally {
            pool.shutdown();
        }
    }
}
```

### 17.2 Work stealing

```mermaid
flowchart LR
    WA["Worker A"] --> QA["A's deque: many tasks"]
    WB["Worker B"] --> QB["B's deque: few tasks"]
    WC["Idle worker C"] --> QC["Empty deque"]
    WC -. "Steal available task" .-> QA
```

Avoid unnecessarily blocking fork/join workers. Recursive decomposition and task thresholds matter; extremely tiny tasks may add more overhead than useful work.

### 17.3 Parallel streams (Java 8+)

```java
// ParallelStreamDemo.java
import java.util.*;
import java.util.stream.Collectors;

public class ParallelStreamDemo {
    public static void main(String[] args) {
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);

        // Independent transformation and associative reduction.
        int sum = numbers.parallelStream()
                .mapToInt(n -> n * 2)
                .sum();

        System.out.println(sum); // 30

        // Collector combines partial results safely.
        List<Integer> result = numbers.parallelStream()
                .map(n -> n * 2)
                .collect(Collectors.toList());

        System.out.println(result); // [2, 4, 6, 8, 10]

        // DO NOT do this with an ordinary ArrayList:
        // numbers.parallelStream().forEach(sharedList::add);
    }
}
```

Parallel stream operations typically use the common ForkJoinPool in ordinary contexts. Avoid non-thread-safe shared mutation, side effects, expensive blocking calls and unjustified use for small data sets. forEach() may ignore encounter order; forEachOrdered() respects it when defined.

---

## 18. ThreadLocal and ScopedValue

### 18.1 ThreadLocal

A ThreadLocal stores a separate binding per accessing thread.

```mermaid
flowchart TB
    TL["One ThreadLocal key"] --> A["Thread A: request-101"]
    TL --> B["Thread B: request-102"]
    TL --> C["Thread C: request-103"]
```

```java
// ThreadLocalDemo.java
public class ThreadLocalDemo {
    private static final ThreadLocal<String> CONTEXT = new ThreadLocal<>();

    static void process(String requestId) {
        // Set the value associated with the executing thread.
        CONTEXT.set(requestId);
        try {
            printContext();
        } finally {
            // Crucial when executor workers are reused by later tasks.
            CONTEXT.remove();
        }
    }

    static void printContext() {
        System.out.println(Thread.currentThread().getName()
                + ": " + CONTEXT.get());
    }

    public static void main(String[] args) throws InterruptedException {
        Thread a = new Thread(() -> process("request-101"), "A");
        Thread b = new Thread(() -> process("request-102"), "B");
        a.start();
        b.start();
        a.join();
        b.join();
    }
}
```

Use ThreadLocal.withInitial(supplier) for initial values. ThreadLocal is not a general context-propagation mechanism across executor submissions or async stages.

### 18.2 Memory retention

Platform pool workers may remain alive for a long time. Forgetting remove() can leave old context associated with a reused worker, causing memory retention or request-context leakage. Thread-local internals use weak keys, but values can remain strongly retained until stale entries are removed. Always clean up in finally when using ThreadLocal for task context.

InheritableThreadLocal supplies an initial inherited value when a child thread is created; it does not automatically propagate a fresh binding into an existing pool worker for each task. Mutable inherited values can still be shared.

### 18.3 ScopedValue (finalized Java 25)

```java
// ScopedValueDemo.java — requires Java 25+
public class ScopedValueDemo {
    private static final ScopedValue<String> USER =
            ScopedValue.newInstance();

    static void process() {
        // Reads the binding provided by the enclosing dynamic scope.
        System.out.println(USER.get());
    }

    public static void main(String[] args) {
        // Binding exists during the run() scope and reverts on exit.
        ScopedValue.where(USER, "User-101").run(ScopedValueDemo::process);
        System.out.println(USER.isBound()); // false
    }
}
```

| ThreadLocal | ScopedValue |
|---|---|
| Mutable per-thread binding | Read-only binding in a bounded scope |
| Often requires manual cleanup | Scope automatically ends |
| Suitable for mutable thread-local state | Suitable for immutable request context |
| May persist for worker lifetime | Explicit dynamic lifetime |

ScopedValue does not make the referenced object itself immutable. Structured concurrency can propagate scoped bindings to its child tasks under the relevant rules.

---

## 19. Virtual threads and structured concurrency

### 19.1 Why virtual threads?

Platform threads are typically tied to one OS thread throughout their lifetime. Blocking a platform thread occupies that resource. A virtual thread is a Java Thread whose execution can be mounted on a carrier platform thread and suspended during supported blocking operations.

```mermaid
flowchart TB
    subgraph PT["Platform threads: usually 1:1"]
        P1["Java thread 1"] --> O1["OS thread 1"]
        P2["Java thread 2"] --> O2["OS thread 2"]
        P3["Java thread 3"] --> O3["OS thread 3"]
    end
    subgraph VT["Virtual threads: many to fewer carriers"]
        V1["VT 1"] --> S["JVM scheduler"]
        V2["VT 2"] --> S
        V3["VT 3"] --> S
        V4["VT 4"] --> S
        S --> C1["Carrier 1"]
        S --> C2["Carrier 2"]
    end
```

When a virtual thread blocks in supported I/O, the JVM can unmount it and use the carrier for other runnable virtual threads. When ready, it can resume on another carrier.

```mermaid
sequenceDiagram
    participant V1 as Virtual thread A
    participant C as Carrier
    participant V2 as Virtual thread B
    participant IO as I/O operation
    V1->>C: Mount and execute
    V1->>IO: Blocking I/O
    Note over V1,C: A unmounts where supported
    V2->>C: Mount and execute
    IO-->>V1: Ready to resume
    Note over V1,C: A may mount on any available carrier
    V1->>C: Continue
```

Virtual threads improve scalability for many blocking tasks, not the intrinsic speed of CPU-bound operations.

### 19.2 Creating a virtual thread (Java 21+)

```java
// VirtualThreadDemo.java — Java 21+
public class VirtualThreadDemo {
    public static void main(String[] args) throws InterruptedException {
        Thread first = Thread.startVirtualThread(() -> {
            System.out.println("Virtual: " +
                    Thread.currentThread().isVirtual()); // true
        });

        // Builder allows us to specify a useful thread name.
        Thread second = Thread.ofVirtual()
                .name("virtual-worker")
                .unstarted(() -> System.out.println("Named virtual thread"));

        second.start();

        // Virtual threads are daemon threads; explicitly wait for completion.
        first.join();
        second.join();
    }
}
```

### 19.3 Virtual-thread-per-task executor

```java
// VirtualExecutorDemo.java — Java 21+
import java.util.*;
import java.util.concurrent.*;

public class VirtualExecutorDemo {
    public static void main(String[] args) throws Exception {
        // Each task receives a new virtual thread, not a pooled virtual worker.
        try (ExecutorService executor =
                     Executors.newVirtualThreadPerTaskExecutor()) {

            List<Future<String>> results = new ArrayList<>();

            // A finite demo illustrating many concurrent blocking tasks.
            for (int i = 0; i < 1000; i++) {
                results.add(executor.submit(() -> {
                    Thread.sleep(50); // Simulates blocking I/O.
                    return "Completed";
                }));
            }

            for (Future<String> future : results) {
                future.get(); // Observe failures and completed results.
            }
            System.out.println("Completed: " + results.size());
        } // close() waits for accepted tasks to terminate.
    }
}
```

### 19.4 Limit resource usage, not virtual-thread count

```java
// VirtualLimitDemo.java — Java 21+
import java.util.*;
import java.util.concurrent.*;

public class VirtualLimitDemo {
    public static void main(String[] args) throws Exception {
        // Our external service can support at most 20 simultaneous calls.
        Semaphore limit = new Semaphore(20);

        try (ExecutorService executor =
                     Executors.newVirtualThreadPerTaskExecutor()) {

            List<Future<?>> results = new ArrayList<>();

            for (int i = 0; i < 100; i++) {
                results.add(executor.submit(() -> {
                    limit.acquire();

                    try {
                        // Only 20 tasks can perform this operation at once.
                        Thread.sleep(10);
                        return "OK";
                    } finally {
                        limit.release();
                    }
                }));
            }

            for (Future<?> result : results) {
                result.get();
            }
        }
    }
}
```

Do not create unlimited work: memory, queueing, service quotas, timeouts and database connection limits still matter. Use admission control and backpressure.

| Platform | Virtual |
|---|---|
| OS-thread-associated lifetime | JVM-managed carrier scheduling |
| Commonly use bounded pools | Usually one per task |
| Higher per-thread resource footprint | Lower per-thread resource footprint |
| CPU and blocking tasks | Especially large numbers of blocking tasks |
| Configurable priority and daemon flag | Fixed priority and always daemon |

### 19.5 Carrier pinning and Java version differences

In Java 21–23, blocking while executing synchronized code can pin a virtual thread to its carrier. Java 24 introduced JEP 491 to remove the main synchronization-related pinning limitation. Native or foreign-function scenarios can still prevent unmounting. Blocking while holding any lock can also cause ordinary lock contention, regardless of pinning.

Use JFR and workload testing to detect actual scalability problems. Do not rewrite every synchronized block solely for virtual-thread compatibility on Java 24+.

### 19.6 Structured concurrency

Related subtasks should ideally have one parent lifetime: start together as needed, join, handle failures and cancel siblings according to policy.

```mermaid
flowchart TB
    P["Request scope"] --> A["Fetch user"]
    P --> B["Fetch orders"]
    P --> C["Fetch notifications"]
    A --> J["Join related work"]
    B --> J
    C --> J
    J --> R["Compose result or handle failure"]
    R --> END["Close scope / clean up"]
```

StructuredTaskScope was still a preview API in Java 25 (fifth preview; JEP 505). Preview APIs can change between releases and require preview flags. Consult the documentation for your specific JDK. Virtual threads themselves are stable since Java 21.

---

## 20. Exceptions, interruption and cancellation

### 20.1 Exceptions in independent threads

A try-catch around Thread.start() does not catch exceptions that occur asynchronously inside run(). Handle failures in the task, use a thread exception handler, or retrieve failures through Future.

```java
// ThreadExceptionDemo.java
public class ThreadExceptionDemo {
    public static void main(String[] args) throws InterruptedException {
        Thread worker = new Thread(() -> {
            // This failure is not thrown on the thread calling start().
            throw new IllegalStateException("Unexpected failure");
        });

        worker.setUncaughtExceptionHandler((thread, error) -> {
            // Receives errors escaping this worker's run method.
            System.err.println(thread.getName() + ": " + error.getMessage());
        });

        worker.start();
        worker.join(); // Waits for termination; does not rethrow task failure.
    }
}
```

Thread.setDefaultUncaughtExceptionHandler(...) sets a fallback handler for unhandled exceptions.

### 20.2 execute() vs submit()

For a normal ThreadPoolExecutor, an uncaught runtime exception from an execute task may terminate the worker and reach its uncaught exception handler. submit typically wraps work in a FutureTask that records the failure. Always inspect important futures.

```java
// ExecutorFailureDemo.java
import java.util.concurrent.*;

public class ExecutorFailureDemo {
    public static void main(String[] args) throws InterruptedException {
        ExecutorService pool = Executors.newSingleThreadExecutor();

        try {
            Future<?> failed = pool.submit(() -> {
                throw new IllegalArgumentException("Invalid input");
            });

            try {
                failed.get(); // Observe the failure instead of ignoring it.
            } catch (ExecutionException e) {
                System.out.println(e.getCause().getMessage());
            }
        } finally {
            pool.shutdown();
        }
    }
}
```

### 20.3 Cooperative interruption

Interruption requests cooperation. It does not forcibly stop another thread. Some blocking methods respond with InterruptedException, which typically clears interrupt status. Propagate the exception or restore the status when you cannot propagate it.

```java
// InterruptionDemo.java
public class InterruptionDemo {
    public static void main(String[] args) throws InterruptedException {
        Thread worker = new Thread(() -> {
            try {
                while (!Thread.currentThread().isInterrupted()) {
                    System.out.println("Processing");
                    Thread.sleep(100); // Responds to interrupt while sleeping.
                }
            } catch (InterruptedException e) {
                // Preserve the cancellation signal for surrounding code.
                Thread.currentThread().interrupt();
            } finally {
                // Release owned resources even on cancellation.
                System.out.println("Cleanup completed");
            }
        });

        worker.start();

        Thread.sleep(250);
        worker.interrupt(); // Requests cancellation; does not kill it.
        worker.join();

        System.out.println("Worker stopped");
    }
}
```

| Method | Behavior |
|---|---|
| thread.interrupt() | Requests interruption |
| thread.isInterrupted() | Reads status without clearing |
| Thread.interrupted() | Reads and clears current thread's flag |

```java
Thread.currentThread().interrupt();
System.out.println(Thread.currentThread().isInterrupted()); // true
System.out.println(Thread.interrupted()); // true, clears the status
System.out.println(Thread.interrupted()); // false
```

### 20.4 Cancellation and timeouts

```mermaid
flowchart TD
    A["Caller requests cancellation"] --> B["Set interruption / cancellation signal"]
    B --> C{"Task checks signal or interruptible wait?"}
    C -->|Yes| D["Stop cooperatively"]
    D --> E["Release resources in finally"]
    E --> F["Terminate"]
    C -->|No| G["Task may continue running"]
```

Future.cancel(true) requests interruption in a typical executor-submitted FutureTask. cancel(false) attempts cancellation without interruption. CompletableFuture.cancel() records exceptional completion; it does not reliably interrupt its computation. Operation-specific timeouts and cancellation must be designed separately.

---

## 21. Debugging and performance

### 21.1 Common symptoms

| Symptom | Possible causes |
|---|---|
| Incorrect shared values | Race conditions, missing publication |
| Stuck threads | Deadlock, lock contention, missing notification |
| Slow requests | Pool exhaustion or downstream bottleneck |
| Growing memory | Unbounded queue, retained thread-local context |
| High CPU | Busy waiting, excessive work, contention |
| Missing failures | Ignored futures or exception handling |
| Virtual-thread throughput loss | Pinning in relevant JDKs, scarce-resource contention |

### 21.2 Thread dumps

Use a full JDK's diagnostic tools on a process you are authorized to inspect:

```bash
jps -l
jstack <PID>
jcmd <PID> Thread.print -l

# Modern JDK: virtual-thread-aware thread dump.
jcmd <PID> Thread.dump_to_file -format=json threads.json
```

Inspect thread names, states, stack traces, monitors and repeated blocking locations. Take multiple snapshots over time for intermittent problems.

### 21.3 Programmatic deadlock detection

```java
// ThreadMonitoringDemo.java
import java.lang.management.*;

public class ThreadMonitoringDemo {
    public static void main(String[] args) {
        ThreadMXBean bean = ManagementFactory.getThreadMXBean();

        System.out.println("Live platform threads: " + bean.getThreadCount());
        System.out.println("Peak platform threads: " + bean.getPeakThreadCount());

        // Finds certain monitor and ownable-synchronizer deadlocks.
        long[] ids = bean.findDeadlockedThreads();
        if (ids != null) {
            for (long id : ids) {
                System.out.println("Deadlocked platform thread: " + id);
            }
        } else {
            System.out.println("No detected deadlock");
        }
    }
}
```

ThreadMXBean does not monitor virtual threads like platform threads. A null deadlock result is not proof of absence of all liveness problems.

### 21.4 Java Flight Recorder

```bash
jcmd <PID> JFR.start name=threading duration=60s filename=threading.jfr
```

Open the JFR recording in JDK Mission Control. Analyze monitor contention, parking, CPU activity, GC and relevant virtual-thread events.

### 21.5 Testing and performance discipline

- Use CountDownLatch/barriers to deliberately arrange test interleavings rather than relying on sleep.
- Repeat concurrency tests and test failure, interruption and shutdown paths.
- Use OpenJDK JCStress for concurrency and memory ordering experiments.
- Use JMH for JVM microbenchmarks, with appropriate warmup and measurement.
- Use load tests for whole-system throughput, tail latency and overload behavior.
- Monitor active workers, pending tasks, rejection counts, task age, resource utilization and errors.
- Minimize shared state, lock duration and unnecessary context propagation.
- Separate CPU-heavy work from blocking I/O; avoid synchronous callbacks under locks.
- Prefer bounded admission, timeouts and clear ownership of executor lifetimes.

---

## 22. Complete project: concurrent order processing

### 22.1 Requirements

Process 15 orders for a product with 10 available units, without selling more than the stock. Use a bounded thread pool, atomic inventory reservation, limited simulated payment concurrency, result futures and metrics.

```mermaid
flowchart TD
    A["Incoming orders"] --> B["Bounded executor queue"]
    B --> W1["Worker 1"]
    B --> W2["Worker 2"]
    B --> W3["Other workers"]
    W1 --> I["Concurrent inventory / CAS reserve"]
    W2 --> I
    W3 --> I
    I --> C{"Stock reserved?"}
    C -->|No| F["Record failure"]
    C -->|Yes| P["Semaphore: 2 payment permits"]
    P --> S{"Simulated payment OK?"}
    S -->|Yes| G["Record success"]
    S -->|No| R["Release reserved stock"]
    R --> F
    F --> O["OrderResult + Future"]
    G --> O
```

### 22.2 Complete implementation (Java 17+)

```java
// OrderProcessingApp.java — Java 17+
// Educational, in-memory example. Not a distributed transaction system.
import java.util.*;
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;

public class OrderProcessingApp {

    // Records are immutable here: all fields are primitive values or String.
    record Order(int id, String product, int quantity) {}
    record OrderResult(int orderId, boolean success, String message) {}

    static class InventoryService {
        private final ConcurrentHashMap<String, AtomicInteger> stock =
                new ConcurrentHashMap<>();

        void addProduct(String product, int amount) {
            // Registration must not replace stock counters during processing.
            if (amount < 0 || stock.putIfAbsent(
                    product, new AtomicInteger(amount)) != null) {
                throw new IllegalArgumentException("Invalid product registration");
            }
        }

        boolean reserve(String product, int quantity) {
            AtomicInteger available = stock.get(product);

            // Reject unknown products and invalid quantities.
            if (available == null || quantity <= 0) {
                return false;
            }

            while (true) {
                int current = available.get();

                // Check stock before attempting reservation.
                if (current < quantity) {
                    return false;
                }

                // Compare-and-set makes check/update safe for this counter.
                // If another worker reserved stock first, retry the check.
                if (available.compareAndSet(current, current - quantity)) {
                    return true;
                }
            }
        }

        void release(String product, int quantity) {
            // Restore a reservation that our simulated payment did not use.
            stock.get(product).addAndGet(quantity);
        }

        int remaining(String product) {
            return stock.get(product).get();
        }
    }

    static class PaymentService {
        // The simulated dependency can handle only two requests concurrently.
        private final Semaphore permits = new Semaphore(2);

        void process(Order order) throws InterruptedException {
            permits.acquire();

            try {
                System.out.println("Payment: order " + order.id());

                // Simulate a blocking service with no real transaction.
                Thread.sleep(100);
            } finally {
                // Do not leak a permit on interrupted / failed calls.
                permits.release();
            }
        }
    }

    static class OrderService {
        private final InventoryService inventory;
        private final PaymentService payment;

        // Metrics have frequent concurrent updates; final reads occur
        // after all Future results have been collected.
        private final LongAdder successful = new LongAdder();
        private final LongAdder failed = new LongAdder();

        OrderService(InventoryService inventory, PaymentService payment) {
            this.inventory = inventory;
            this.payment = payment;
        }

        OrderResult process(Order order) {
            if (!inventory.reserve(order.product(), order.quantity())) {
                failed.increment();
                return new OrderResult(order.id(), false,
                        "Invalid order or insufficient stock");
            }

            try {
                payment.process(order);

                successful.increment();
                return new OrderResult(order.id(), true, "Order completed");
            } catch (InterruptedException e) {
                // Compensate reservation in this simulated service.
                inventory.release(order.product(), order.quantity());
                failed.increment();

                // Preserve interruption so callers can observe cancellation.
                Thread.currentThread().interrupt();
                return new OrderResult(order.id(), false, "Interrupted");
            } catch (RuntimeException e) {
                inventory.release(order.product(), order.quantity());
                failed.increment();
                return new OrderResult(order.id(), false, "Processing failed");
            }
        }

        long successfulCount() {
            return successful.sum();
        }

        long failedCount() {
            return failed.sum();
        }
    }

    public static void main(String[] args)
            throws InterruptedException, ExecutionException {

        InventoryService inventory = new InventoryService();
        inventory.addProduct("Laptop", 10);

        OrderService service = new OrderService(
                inventory, new PaymentService());

        ExecutorService executor = new ThreadPoolExecutor(
                3, 5, 30, TimeUnit.SECONDS,
                new ArrayBlockingQueue<>(10),
                new ThreadPoolExecutor.CallerRunsPolicy()
        );

        List<Future<OrderResult>> futures = new ArrayList<>();

        try {
            for (int i = 1; i <= 15; i++) {
                Order order = new Order(i, "Laptop", 1);

                // Callable task executes independently and returns its outcome.
                futures.add(executor.submit(() -> service.process(order)));
            }

            // Observe every result; task completion order may be different.
            for (Future<OrderResult> future : futures) {
                System.out.println(future.get());
            }

            System.out.println("Successful: " + service.successfulCount());
            System.out.println("Failed: " + service.failedCount());
            System.out.println("Stock remaining: " + inventory.remaining("Laptop"));

        } finally {
            // Graceful shutdown with a time limit and cancellation fallback.
            executor.shutdown();
            try {
                if (!executor.awaitTermination(30, TimeUnit.SECONDS)) {
                    executor.shutdownNow();
                }
            } catch (InterruptedException e) {
                executor.shutdownNow();
                Thread.currentThread().interrupt();
            }
        }
    }
}
```

Compile and run:

```bash
javac OrderProcessingApp.java
java OrderProcessingApp
```

Expected final summary for successful simulated payment calls:

```text
Successful: 10
Failed: 5
Stock remaining: 0
```

The identity and execution order of successful orders are not guaranteed.

| Requirement | Mechanism |
|---|---|
| Concurrent product lookup | ConcurrentHashMap |
| Prevent negative stock | AtomicInteger compareAndSet |
| Bound simultaneous payments | Semaphore |
| Bound platform workers and waiting work | ThreadPoolExecutor |
| Obtain results | Callable and Future |
| Concurrent counts | LongAdder |
| Cleanup | finally and shutdown |

**Production caveats:** This is a single-JVM learning project with a simulated payment service. Actual multi-instance inventory requires database transactions or appropriate distributed consistency. Real payments require idempotency, reconciliation, business-level failure handling and compensation; a timeout or interruption cannot establish that a real payment failed. Apply admission control, deadlines, explicit cancellation of outstanding futures and production-grade observability.

---

## 23. Java version history

| Version | Major threading / concurrency milestones |
|---|---|
| Java 1.0 | Thread, Runnable, synchronized, volatile, wait/notify |
| Java 1.2 | ThreadLocal |
| Java 5 | Revised JMM, executors, Future, Callable, locks, atomic classes, concurrent collections, synchronizers |
| Java 6 | ConcurrentSkipListMap and ConcurrentSkipListSet |
| Java 7 | Fork/Join, Phaser, ThreadLocalRandom |
| Java 8 | CompletableFuture, parallel streams, StampedLock, LongAdder, work stealing pool |
| Java 9 | Flow, VarHandle, Thread.onSpinWait, CompletableFuture timeout additions |
| Java 10–18 | Incremental concurrency and runtime improvements |
| Java 19 | Virtual threads preview; structured concurrency incubator; Future inspection; ExecutorService AutoCloseable |
| Java 20 | Virtual threads second preview; scoped values incubator |
| Java 21 | Virtual threads finalized; structured concurrency and scoped values preview |
| Java 22–23 | Further previews of structured concurrency and scoped values |
| Java 24 | JEP 491: synchronization-related virtual-thread pinning improvements |
| Java 25 | ScopedValue finalized; structured concurrency fifth preview |

This version history intentionally covers the major milestones through Java 25, not every release or minor enhancement.

---

## 24. Advanced: VarHandle and Flow

### 24.1 VarHandle (Java 9+)

VarHandle provides low-level, configurable memory-ordering and atomic access operations. Modes include plain, opaque, acquire, release, volatile and atomic read-modify-write.

```java
// VarHandleDemo.java — Java 9+
import java.lang.invoke.MethodHandles;
import java.lang.invoke.VarHandle;

public class VarHandleDemo {
    private int value;

    private static final VarHandle VALUE;

    static {
        try {
            // Obtain a typed handle to the instance field value.
            VALUE = MethodHandles.lookup()
                    .findVarHandle(VarHandleDemo.class, "value", int.class);
        } catch (ReflectiveOperationException e) {
            throw new ExceptionInInitializerError(e);
        }
    }

    void increment() {
        VALUE.getAndAdd(this, 1); // Atomic read-modify-write.
    }

    int get() {
        return (int) VALUE.getVolatile(this); // Volatile read semantics.
    }

    public static void main(String[] args) {
        VarHandleDemo counter = new VarHandleDemo();
        counter.increment();
        System.out.println(counter.get()); // 1
    }
}
```

Use established high-level atomics unless specialized memory-ordering semantics are required.

### 24.2 Flow API (Java 9+)

Flow provides interfaces for reactive publisher/subscriber communication with demand-based backpressure.

```mermaid
sequenceDiagram
    participant P as Publisher
    participant S as Subscriber
    P->>S: onSubscribe(subscription)
    S->>P: request(1)
    P->>S: onNext(item)
    S->>P: request(1)
    P->>S: onNext(item)
    P->>S: onComplete()
```

Main interfaces: Flow.Publisher, Subscriber, Subscription, Processor. SubmissionPublisher is a concrete publisher implementation. A subscriber requests demand through Subscription.request(n); publishers must respect the reactive-streams protocol.

```java
// FlowDemo.java — Java 9+
import java.util.concurrent.*;
import java.util.concurrent.Flow.*;

public class FlowDemo {
    public static void main(String[] args) throws InterruptedException {
        CountDownLatch finished = new CountDownLatch(1);

        try (SubmissionPublisher<Integer> publisher = new SubmissionPublisher<>()) {
            publisher.subscribe(new Subscriber<Integer>() {
                private Subscription subscription;

                @Override
                public void onSubscribe(Subscription s) {
                    subscription = s;
                    s.request(1); // Request the first item only.
                }

                @Override
                public void onNext(Integer item) {
                    System.out.println("Item: " + item);
                    subscription.request(1); // Ask for another item.
                }

                @Override
                public void onError(Throwable error) {
                    System.err.println(error.getMessage());
                    finished.countDown();
                }

                @Override
                public void onComplete() {
                    finished.countDown();
                }
            });

            publisher.submit(1);
            publisher.submit(2);
        } // Publisher completion is delivered asynchronously.

        finished.await(); // Wait for subscriber completion signal.
    }
}
```

---

## 25. Choosing the right concurrency mechanism

```mermaid
flowchart TD
    A["What problem are you solving?"] --> R{"Protect shared state?"}
    R -->|Yes| B{"Single atomic value?"}
    B -->|Yes| C["Atomic class / volatile flag"]
    B -->|No| D["synchronized, Lock or concurrent collection"]
    R -->|No| E{"Coordinate tasks?"}
    E -->|Yes| F["Latch, barrier, semaphore, BlockingQueue"]
    E -->|No| G{"Execute tasks?"}
    G -->|Yes| H{"Workload type"}
    H -->|CPU-bound| I["Bounded pool / ForkJoinPool"]
    H -->|Many blocking I/O tasks| J["Virtual threads"]
    H -->|Async dependent pipeline| K["CompletableFuture"]
    G -->|Scheduled tasks| L["ScheduledExecutorService"]
```

| Need | Recommended starting mechanism |
|---|---|
| Protect multiple related mutable fields | synchronized or ReentrantLock |
| Publish independent status flag | volatile or AtomicBoolean |
| Exact standalone atomic counter | AtomicInteger or AtomicLong |
| High-contention metrics | LongAdder |
| Concurrent map | ConcurrentHashMap |
| Producer-consumer | BlockingQueue |
| Bounded platform workers | ThreadPoolExecutor |
| Async transformations | CompletableFuture |
| Recursive CPU work | ForkJoinPool |
| Bound simultaneous resource access | Semaphore |
| Wait for task/event count | CountDownLatch |
| Repeated multi-stage synchronization | CyclicBarrier or Phaser |
| Many blocking I/O tasks | Virtual threads (Java 21+) |
| Recurring or delayed work | ScheduledExecutorService |
| Request context with bounded lifetime | ScopedValue (Java 25+) |

---

## 26. Interview questions and answers

| Question | Answer |
|---|---|
| Concurrency vs parallelism? | Overlapping progress vs simultaneous execution. |
| start() vs run()? | start begins independent thread execution; ordinary platform-thread run invocation does not. |
| Can a terminated thread restart? | No; use a new Thread or resubmit the task. |
| Why is count++ unsafe? | Read-modify-write is not atomic; updates can be overwritten. |
| Does volatile guarantee atomic increment? | No; visibility and ordering do not make compound operations atomic. |
| Can a monitor owner acquire it twice? | Yes; intrinsic locks are reentrant. |
| Static vs instance synchronized? | Different monitors: Class object vs individual instance. |
| Does sleep release locks? | No. |
| Why is wait in Object? | Waiting is associated with an object's monitor and wait set. |
| Does notify release the lock? | No; awakened thread must reacquire it. |
| Why use while around wait? | Recheck predicate after spurious wakeups or competing changes. |
| When would you use ReentrantLock? | Timed or interruptible acquisition, fairness, multiple conditions. |
| What is deadlock? | A cycle of resource dependencies that prevents progress. |
| What is starvation? | Repeated inability to obtain the resource needed for progress. |
| What is livelock? | Active participants fail to achieve useful progress. |
| How does CAS work? | Atomically update when current value matches expected. |
| Why ConcurrentHashMap? | Concurrent access and atomic per-key operations. |
| Does it protect stored mutable objects? | No; stored objects need their own thread-safety strategy. |
| What happens when a pool queue fills? | Typically attempts expansion to maximum worker count, then rejection. |
| execute vs submit? | submit returns Future and captures task failure; execute has no returned Future. |
| Does Future.get block? | It waits until task outcome if incomplete. |
| thenApply vs thenCompose? | Transform a value vs flatten a dependent async stage. |
| allOf vs anyOf? | Wait for all outcomes vs first completion. |
| CountDownLatch vs CyclicBarrier? | One-time event count vs reusable group rendezvous. |
| What is happens-before? | Formal visibility and ordering relationship in the JMM. |
| Can you forcibly stop threads safely? | Use cooperative cancellation and interruption instead. |
| Is CompletableFuture.cancel(true) guaranteed to interrupt? | No; cancellation is exceptional completion of the future. |
| What is ThreadLocal memory retention? | Long-lived workers may retain values if not removed. |
| What are virtual threads good for? | Large numbers of concurrent tasks that frequently wait for I/O. |
| Do they make CPU operations intrinsically faster? | No; CPU capacity remains the constraint. |
| What changed in Java 24? | Major synchronization-related virtual-thread pinning limitation was removed. |

### Quick self-test

1. What method starts a new thread?
2. Which operation releases the target object's monitor while waiting?
3. How can you implement a thread-safe integer increment?
4. Which executor creates a virtual thread per task?
5. What utility limits concurrent access using permits?
6. What method flattens nested CompletableFuture results?
7. Where should lock.unlock() be called after successful lock acquisition?
8. Which metric counter can reduce contention at the cost of a non-atomic sum?
9. Are virtual threads best for CPU-heavy or many blocking I/O tasks?
10. Which Java release finalized virtual threads?

<details>
<summary>Answers</summary>

1. start().
2. Object.wait().
3. AtomicInteger.incrementAndGet(), or an appropriate lock.
4. Executors.newVirtualThreadPerTaskExecutor().
5. Semaphore.
6. thenCompose().
7. In finally.
8. LongAdder.
9. Many blocking I/O tasks.
10. Java 21.

</details>

---

## 27. Exercises and study plan

### Practice exercises

- [ ] Create two threads that print even and odd numbers, then coordinate them to print in order.
- [ ] Demonstrate start() vs run().
- [ ] Observe lifecycle states using explicit coordination.
- [ ] Reproduce a shared-counter race; fix with synchronized, ReentrantLock and AtomicInteger.
- [ ] Implement producer-consumer with wait/notifyAll, then BlockingQueue.
- [ ] Demonstrate a deadlock in an isolated program and prevent it with lock ordering.
- [ ] Implement a read-heavy cache protected by ReadWriteLock.
- [ ] Create a bounded executor with a custom ThreadFactory and rejection handler.
- [ ] Collect results in completion order with ExecutorCompletionService.
- [ ] Fetch three independent simulated APIs using CompletableFuture and combine results.
- [ ] Implement a semaphore-limited virtual thread executor.
- [ ] Compare sequential, platform pool and virtual-thread approaches under the same measured workloads.
- [ ] Diagnose monitor contention using JFR and thread dumps.
- [ ] Build a bounded buffer using two Condition objects.
- [ ] Extend the order processing project with explicit deadlines, cancellation and failure tests.

### 14-day plan

| Day | Topic |
|---|---|
| 1 | Process, thread, concurrency and thread creation |
| 2 | Lifecycle, Thread methods, priority and daemon status |
| 3 | Synchronization and race conditions |
| 4 | Inter-thread communication |
| 5 | Liveness problems and JMM |
| 6 | Locks and synchronizers |
| 7 | Atomic operations and CAS |
| 8 | Concurrent collections |
| 9 | Executors and thread-pool design |
| 10 | Callable and Future |
| 11 | CompletableFuture |
| 12 | Fork/Join, parallel streams and context |
| 13 | Virtual threads, interruption and cancellation |
| 14 | Debugging, performance and complete project |

---

## 28. Official references

- [Java Thread API (Java 25)](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Thread.html)
- [Thread.State API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Thread.State.html)
- [Java Language Specification: Threads and Locks](https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html)
- [java.util.concurrent package](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/package-summary.html)
- [ExecutorService API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ExecutorService.html)
- [CompletableFuture API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CompletableFuture.html)
- [Virtual Threads guide](https://dev.java/learn/api/virtual-threads/)
- [JEP 444: Virtual Threads](https://openjdk.org/jeps/444)
- [JEP 491: Synchronize Virtual Threads without Pinning](https://openjdk.org/jeps/491)
- [JEP 506: Scoped Values](https://openjdk.org/jeps/506)
- [JEP 505: Structured Concurrency (Fifth Preview)](https://openjdk.org/jeps/505)
- [JDK 25 significant changes](https://docs.oracle.com/en/java/javase/25/migrate/significant-changes-jdk-25.html)
- [OpenJDK JMH](https://openjdk.org/projects/code-tools/jmh/)
- [OpenJDK JCStress](https://openjdk.org/projects/code-tools/jcstress/)

