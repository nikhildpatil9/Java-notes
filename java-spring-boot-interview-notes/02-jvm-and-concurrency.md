# JVM, concurrency, and modern Java

**Where does Java store runtime data?** Each thread has its own stack of method frames. The heap holds objects and arrays in the JVM memory model. HotSpot stores most class metadata in native Metaspace. Direct buffers and native thread stacks also consume process memory. JIT optimization can eliminate some allocations.

**How does GC decide what to reclaim?** It traces reachability from GC roots such as live thread references and static references through loaded classes. An unreachable cycle can be collected. A memory leak occurs when otherwise useless objects remain reachable, for example through an unbounded cache.

**How do you investigate memory or latency problems?** Identify the exact error and examine heap, Metaspace, native memory, GC pauses, and allocation rate. For heap retention, compare after-GC occupancy and inspect dominators and paths to GC roots in a heap dump. For latency, align GC events and thread dumps with request timestamps. G1, ZGC, and Parallel GC target different throughput and pause goals. Compare them with the service's workload and latency targets.

**What does `volatile` guarantee?** A write happens-before a subsequent read of the same volatile variable, enabling visibility and safe publication under the right pattern. It leaves compound operations such as `count++` open to races. Use `AtomicInteger` for atomic increments or a lock for multi-field invariants.

**When does a lock help?** `synchronized` manages monitor acquisition and release automatically. `ReentrantLock` adds options such as timed acquisition, interruptible acquisition, and multiple conditions. Release it in `finally`. Acquire multiple locks in a consistent order. Call `wait()` with the monitor held and recheck the condition in a loop after waking.

**How do you distinguish deadlock, contention, and slow I/O?** Take several thread dumps. A cycle of threads waiting on each other's locks suggests deadlock. Many threads repeatedly blocked behind one owner suggest contention. Repeated socket or connection pool waits suggest a downstream or capacity issue. Correlate with per-pool and downstream metrics.

**What do `ExecutorService`, `Future`, and `CompletableFuture` provide?** An executor controls task scheduling and lifecycle. A `Future` lets a caller wait for or cancel a task. A `CompletableFuture` also composes stages. Use `thenCompose` for dependent async work and `thenCombine` for independent results. Pass an explicit executor for blocking calls where appropriate, bound resource use, and define both timeout and failure behavior.

**What changes with virtual threads?** Java 21 finalized virtual threads. They are JVM-scheduled threads that can park during many blocking operations, freeing carrier threads. They help throughput for highly concurrent blocking I/O and are still limited by CPU or downstream capacity. Use a semaphore or connection pool to limit scarce resources. Java 24 removed most pinning caused by `synchronized`. Native calls can still pin.

**What do records and sealed types solve?** Records provide a fixed component list, accessors, and generated value methods. Their components can still refer to mutable objects, so use defensive copies where necessary. Sealed classes and interfaces limit which types can extend or implement them and make closed domain hierarchies easier to model.

**What can go wrong with `ThreadLocal`?** A pooled worker can outlive a request. Clear request-scoped values with `remove()` in a `finally` block when you manage the thread-local yourself. Work submitted to another executor can run on a different thread, so propagate required context intentionally.
