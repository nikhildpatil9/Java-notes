# Java Multithreading & Concurrency — Complete Tutorial

Java Multithreading चा beginner ते advanced tutorial. प्रत्येक concept म्हणजे काय, त्याची गरज कधी पडते, तो कसा काम करतो आणि Java code मध्ये कसा वापरायचा हे उदाहरणांसह समजून घेऊ.

Technical terms (Thread, Lock, Race Condition, Executor, Future, JVM इ.) English मध्येच ठेवले आहेत, म्हणजे Java documentation वाचताना आणि interview मध्ये बोलताना अडचण येणार नाही.

**Java versions:** मूलभूत examples Java 8 वर चालतात. नंतरच्या version ची गरज असलेल्या examples वर ती version नमूद केली आहे. Complete project Java 17+ आणि virtual thread examples Java 21+ साठी आहेत; guide मध्ये Java 25 पर्यंतचे प्रमुख बदल आहेत.

**Code verification:** मूळ tutorial मधील Java 21 किंवा त्यापूर्वीच्या versions साठी असलेले 50 standalone examples JDK 21 वर compile व execute केले होते. या revision मध्ये executable code बदललेला नाही. Java 25 चा ScopedValue example, illustrative snippets आणि Mermaid diagram rendering स्वतंत्रपणे verify केलेले नाही.

**हा tutorial कसा शिकायचा? / How to use this guide**

- Beginner असल्यास chapters sequence ने शिकावेत. Concept वाचा, diagram समजून घ्या आणि मग Java example चालवा.
- प्रत्येक complete example दिलेल्या filename च्या `.java` file मध्ये copy करून run करा. काही examples मुद्दाम unsafe code दाखवतात; production मध्ये तसे code वापरू नका.
- Filename नसलेले छोटे snippets योग्य class/method आणि imports सोबत वापरावेत.
- Multithreading मध्ये output order बदलू शकतो; guaranteed output आणि possible output यात फरक लक्षात ठेवा.
- GitHub मध्ये Mermaid diagrams render होतात. Mermaid support नसल्यास diagram चा source text दिसेल.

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

Multithreading शिकताना सगळ्यात आधी एक गोष्ट लक्षात ठेवा: एका application मध्ये किती कामे आहेत आणि ती कामे कोण execute करत आहे, हे दोन वेगळे प्रश्न आहेत. उदाहरणार्थ, एका restaurant मध्ये kitchen, cashier आणि delivery अशी वेगवेगळी कामे होतात. Restaurant म्हणजे process, तर ती वेगवेगळी कामे करणारे workers म्हणजे threads अशी कल्पना करा. एकाच worker ने सगळे काम केले तर ती कामे क्रमाने होतील; अनेक workers मुळे ती एकाच कालावधीत पुढे जाऊ शकतात.

या chapter मध्ये आपण **Process → Thread → Concurrency → Parallelism** हा फरक समजून घेऊ.

### 1.1 Program, process and thread

**Program** म्हणजे लिहिलेला code. तो file मध्ये असताना अजून कोणतेही काम करत नाही. **Process** म्हणजे तो program सुरू केल्यावर OS ने तयार केलेले running environment. **Thread** म्हणजे त्या process मध्ये instructions execute करणारा एक स्वतंत्र execution flow.

समजा आपण `java Main` चालवले. JVM process तयार होतो आणि `main()` method main thread वर execute होते. त्याच JVM मध्ये database कामासाठी दुसरा thread तयार करता येतो. दोघांचे स्वतंत्र call stacks असतात, पण heap मधील objects share होऊ शकतात.

महत्त्वाचे: local variable एका thread च्या stack मधील असला तरी त्यात ठेवलेला object reference दुसऱ्या thread कडेही असू शकतो. म्हणून local reference आहे म्हणजे object thread-safe आहे असे नाही.

JVM मध्ये main thread व्यतिरिक्त garbage collection, JIT compilation आणि इतर background services साठी auxiliary threads असू शकतात.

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
| Definition | Execute होत असलेला program | Process मधील स्वतंत्र execution flow |
| Memory | साधारणपणे independent address space | Process च्या memory ला share करतो |
| Creation cost | साधारण जास्त | साधारण कमी, विशेषतः virtual threads |
| Communication | Inter-process communication आवश्यक | Shared objects किंवा message passing |
| Failure isolation | जास्त; processes वेगळे असतात | कमी; memory share होते |
| Context switching | साधारण जास्त खर्चिक | साधारण कमी खर्चिक |

Thread च्या stack मध्ये method frames आणि local variables असतात. Platform आणि virtual threads दोन्हींना हा conceptual execution-stack model लागू होतो; मात्र त्यांची storage व scheduling पद्धत वेगळी असू शकते.

### 1.2 Multitasking, multiprocessing and multithreading

**Concurrent** म्हणजे अनेक कामे एकाच कालावधीत progress करतात; ती प्रत्येक क्षणी एकत्र execute होतीलच असे नाही. **Parallel** म्हणजे अनेक कामे खरोखर एकाच वेळी वेगवेगळ्या CPU cores वर execute होतात.

उदाहरण: एक cashier थोडे ग्राहक A चे काम करतो, मग B चे, मग पुन्हा A चे — concurrency. दोन cashiers स्वतंत्रपणे A आणि B चे काम करतात — parallelism. Multitasking हा व्यापक शब्द आहे; multiprocessing मध्ये अनेक processes असतात, तर multithreading मध्ये एकाच process मधील अनेक threads असतात.

Single-core CPU वर multithreading शक्य आहे, पण CPU-bound कामांचे खरे parallel execution करण्यासाठी अनेक execution resources आवश्यक आहेत.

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

### 1.3 Context switching and workload types

**Context switch** म्हणजे एका thread चे सध्याचे execution थांबवून दुसऱ्या thread चे execution सुरू करण्यासाठी आवश्यक state save/restore करणे. सतत switch होत असल्यास actual कामापेक्षा scheduling वर जास्त वेळ जाऊ शकतो.

- **CPU-bound task:** गणिती calculations, image resize. Thread बहुतेक वेळ CPU वापरतो; threads वाढवले म्हणजे cores वाढत नाहीत.
- **I/O-bound task:** HTTP request, database query. Thread बराच वेळ response ची वाट पाहतो; त्या काळात दुसरे काम करू शकतो.

म्हणून thread count ठरवण्यापूर्वी task कोणत्या प्रकारचा आहे हे समजून घ्यावे. Virtual threads I/O waiting असलेल्या कामांसाठी विशेष उपयोगी आहेत.

Platform threads switch करताना OS execution state save आणि restore करते. Virtual threads मध्ये JVM scheduling करते; काही supported blocking operations दरम्यान carrier ला occupy न करता virtual thread suspend होऊ शकतो.

| CPU-bound work | I/O-bound work |
|---|---|
| Image processing, encryption, calculations | HTTP calls, JDBC, network व file operations |
| मुख्यतः CPU capacity वर अवलंबून | मुख्यतः waiting time आणि external services वर अवलंबून |
| मर्यादित CPU parallelism उपयोगी | जास्त concurrent tasks उपयुक्त ठरू शकतात |
| गरजेपेक्षा जास्त threads ने throughput कमी होऊ शकतो | Virtual threads scalability सुधारू शकतात |

**फायदे:** Application responsive राहू शकते, concurrent tasks handle करता येतात, resources चा योग्य वापर होऊ शकतो आणि काही परिस्थितींमध्ये latency कमी होते.

**तोटे:** Race conditions, deadlocks, scheduling overhead, जास्त memory, debugging ची गुंतागुंत आणि resource contention.

---

## 2. Creating threads

Thread बनवण्याचे मुख्य दोन भाग आहेत: **काय काम करायचे?** (task) आणि **ते कोण execute करणार?** (thread किंवा executor). सुरुवातीला `Thread` आणि `Runnable` वापरू; पुढे task scheduling आणि result मिळवण्यासाठी executors शिकू.

उदाहरण: `Runnable` म्हणजे एखाद्या worker ला दिलेली कामांची यादी आणि `Thread` म्हणजे ती यादी execute करणारा worker.

### 2.1 Main thread

आपण explicitly thread तयार केला नाही तरी Java program मध्ये main thread असतो. `Thread.currentThread()` ने सध्या code कोणत्या thread वर चालतोय हे मिळते. खालील code मधील `getName()` नाव, `getPriority()` priority आणि `getState()` सध्याची JVM state दाखवतात.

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

`Thread` class extend करून `run()` method override करतो. `run()` मध्ये actual काम लिहायचे. Object तयार करणे म्हणजे thread अजून सुरू झाला नाही. `start()` केल्यावर स्वतंत्र execution सुरू होते.

Example मधील Worker-A आणि Worker-B आपापले numbers print करतात. A चे सर्व numbers आधी येतील असे नाही. दोन्ही `join()` calls मुळे main thread पुढील print करण्यापूर्वी workers संपण्याची वाट पाहतो. या पद्धतीत task आणि Thread class यांचा संबंध घट्ट असल्यामुळे पुढे `Runnable` जास्त flexible वाटेल.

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

### 2.3 Implementing Runnable

`Runnable` interface मध्ये फक्त एक abstract method आहे: `void run()`. इथे आपण task लिहितो आणि तो `new Thread(task)` ला देतो. फायदा म्हणजे त्याच task ला दुसऱ्या thread किंवा thread pool मध्ये देता येते; Java चे single inheritance limitation येत नाही.

पण दोन threads ना तोच mutable task object दिला तर त्यातील fields shared असू शकतात. अशा fields साठी synchronization आवश्यक असू शकते.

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

### 2.4 Lambda expression (Java 8+)

Lambda हा `Runnable` लिहिण्याचा छोटा मार्ग आहे. `() -> { ... }` म्हणजे parameter नसलेली आणि काम execute करणारी implementation. Lambda लिहिल्याने नवीन thread तयार होत नाही; प्रत्यक्ष स्वतंत्र execution करण्यासाठी `start()` किंवा executor आवश्यक आहे.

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

हा interview मध्ये खूप विचारला जाणारा फरक आहे. `thread.run()` directly call केला तर तो साधा method call होतो (ordinary platform thread च्या example मध्ये). म्हणून `main` print होतो. `thread.start()` ने JVM नवीन thread schedule करते, म्हणून `Worker` print होतो.

**लक्षात ठेवा:** आपण एकाच Thread object वर `start()` पुन्हा call करू शकत नाही. Task पुन्हा चालवायचा असल्यास नवीन Thread बनवा किंवा executor ला पुन्हा submit करा.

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

**Expected output:**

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
| Execution दर्शवणारी class | काम दर्शवणारा functional interface |
| Class extend करावी लागते | Interface implement करावा लागतो |
| Task आणि execution एकत्र बांधले जातात | Task आणि execution वेगळे ठेवता येतात |
| एकच superclass extend करता येतो | आणखी एक class extend करता येते |
| Custom thread behavior साठी उपयोगी | Reusable tasks आणि executor साठी अधिक flexible |

Virtual thread चे task चालवण्यासाठी त्याच्या Thread object वर direct run() call करू नका; start() किंवा virtual thread builder API वापरा.

---

## 3. Thread lifecycle

Thread lifecycle म्हणजे thread तयार झाल्यापासून त्याचे काम संपेपर्यंत तो कोणत्या स्थितीत असतो. Java मध्ये 6 official states आहेत. खालील diagram व table मध्ये lifecycle दाखवली आहे.

`getState()` हा केवळ त्या क्षणाचा snapshot आहे. तो घेतल्यावर लगेच state बदलू शकते. `sleep()` किंवा `getState()` वर thread-safe coordination साठी अवलंबून राहू नका.

या सर्व states `Thread.State` enum मधील JVM states आहेत; त्या OS scheduler च्या states शी तंतोतंत जुळतीलच असे नाही.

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

| State | अर्थ | कधी येते? |
|---|---|---|
| NEW | Thread तयार केला, पण start केलेला नाही | `new Thread(task)` |
| RUNNABLE | Thread execute होत आहे किंवा CPU मिळण्यास तयार आहे | `start()` नंतर |
| BLOCKED | Intrinsic monitor मिळण्याची वाट पाहत आहे | दुसऱ्या thread कडे synchronized monitor असल्यास |
| WAITING | एखादी action होईपर्यंत indefinite wait | `wait()`, `join()`, `park()` |
| TIMED_WAITING | ठरावीक वेळेपर्यंत wait | `sleep(1000)`, timed `wait()` |
| TERMINATED | Task पूर्ण झाला किंवा uncaught failure मुळे thread संपला | `run()` संपल्यावर |

Java मध्ये READY आणि RUNNING या दोन वेगळ्या official states नाहीत; दोन्ही RUNNABLE मध्ये येतात. ReentrantLock साठी wait करणारा thread साधारण parking वापरू शकतो, त्यामुळे त्याची state नेहमी BLOCKED दिसेलच असे नाही.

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

---

## 4. Thread class methods

या chapter मध्ये Thread class च्या methods चा उपयोग समजून घ्या. Method कोणत्या thread वर परिणाम करते हे महत्त्वाचे आहे: `Thread.sleep()` **calling thread** pause करते; `worker.join()` calling thread ला worker पूर्ण होईपर्यंत wait करायला लावते; `worker.interrupt()` worker ला interruption request देते.

खाली method चे exact नाव आणि ती कशासाठी वापरायची ते दिले आहे.

| Method | कशासाठी व कसा वापरायचा? |
|---|---|
| `start()` | नवीन thread चे स्वतंत्र execution सुरू करण्यासाठी |
| `run()` | Thread ने execute करायचे actual काम इथे लिहायचे |
| `sleep(long millis)` | सध्या execute होणाऱ्या thread ला ठरावीक वेळ pause करण्यासाठी |
| `join()` | Target thread चे काम संपेपर्यंत calling thread ने wait करण्यासाठी |
| `join(long millis)` | दिलेल्या वेळेपर्यंत wait; zero दिल्यास indefinite wait |
| `yield()` | Scheduler ला दुसऱ्या thread ला संधी देण्याची suggestion; guarantee नाही |
| `currentThread()` | सध्या code कोणत्या thread वर चालतो आहे ते मिळवण्यासाठी |
| `getName()`, `setName()` | Thread चे नाव मिळवण्यासाठी किंवा बदलण्यासाठी |
| `threadId()` | Thread चा ID मिळवण्यासाठी (Java 19+) |
| `getId()` | जुनी thread ID method; Java 19 पासून deprecated |
| `getPriority()`, `setPriority()` | Platform thread ची priority पाहण्यासाठी किंवा बदलण्यासाठी |
| `getState()` | Thread ची त्या क्षणाची JVM state मिळवण्यासाठी |
| `isAlive()` | Thread start झाला असून अजून terminated नाही का हे तपासण्यासाठी |
| `interrupt()` | Thread ला interruption/cancellation request देण्यासाठी |
| `isInterrupted()` | Interrupt flag clear न करता तपासण्यासाठी |
| `interrupted()` | Static method; current thread चा interrupt flag तपासून clear करते |
| `setDaemon()`, `isDaemon()` | Thread चा daemon status सेट किंवा तपासण्यासाठी |
| `getStackTrace()` | त्या क्षणी thread कोणत्या methods मध्ये execute होत आहे ते पाहण्यासाठी |
| `setUncaughtExceptionHandler()` | Thread मधील uncaught exception handle करण्यासाठी |
| `isVirtual()` | Thread virtual आहे का तपासण्यासाठी (Java 21+) |
| `onSpinWait()` | छोट्या busy-spin loop बद्दल runtime ला hint देण्यासाठी (Java 9+) |

### 4.1 sleep() vs join() vs yield()

- `sleep(1000)`: सध्याचा thread साधारण एक सेकंद pause होतो; त्याच्याकडे lock असल्यास तो release होत नाही.
- `join()`: दुसऱ्या thread चे execution संपेपर्यंत calling thread wait करतो. उदाहरण: file download पूर्ण झाल्यावरच file process करणे.
- `yield()`: scheduler ला दुसऱ्या runnable thread ला संधी देण्याची suggestion. ती guarantee नाही.

खाली worker sleep करतो, पण main thread त्यावर `join()` करतो. म्हणून normal execution मध्ये Worker finished आधी आणि Main finished नंतर print होईल.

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

`sleep()` static method आहे. `worker.sleep(1000)` असे लिहिले तरी worker नव्हे, तर ज्याने method call केली तो thread pause होतो. गोंधळ टाळण्यासाठी नेहमी `Thread.sleep(1000)` लिहा.

`join()` ने target thread चा exception caller कडे येत नाही. Result किंवा task failure मिळवण्यासाठी Future वापरा.

### 4.2 Obsolete thread-control methods

जुने `stop()`, `suspend()`, `resume()` methods वापरू नयेत. समजा thread पैसे debit केल्यानंतर credit करण्याच्या आधी forcibly थांबवला; data inconsistent राहू शकतो. Modern Java मध्ये यांची availability बदलली आहे. Thread ला स्वतः सुरक्षितपणे थांबता यावे म्हणून `interrupt()`, cancellation flag आणि cleanup वापरा.

---

## 5. Scheduling, priority and daemon threads

Thread scheduler कोणत्या runnable thread ला execution ची संधी द्यायची हे ठरवतो. `t1.start()` आधी लिहिले तरी t1 चे काम t2 च्या आधी होईलच असे नाही. Priority वाढवणे म्हणजे execution order निश्चित करणे नाही.

**Daemon thread** म्हणजे background काम करणारा thread ज्याच्यामुळे JVM स्वतंत्रपणे चालू राहत नाही. सर्व non-daemon threads संपल्यावर JVM daemon thread पूर्ण होण्याची वाट पाहायलाच हवी असे नाही.

उदाहरण: background heartbeat optional असू शकतो; पण database मध्ये data save करणे महत्त्वाचे असल्यास त्या कामाचे completion explicit रीतीने wait करा. Virtual threads नेहमी daemon असतात.

Platform thread ची priority 1 (MIN_PRIORITY) ते 10 (MAX_PRIORITY) असते, default NORM_PRIORITY 5 आहे. OS/JVM नुसार priority चा प्रभाव बदलतो. Virtual thread ची priority fixed असते.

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
| JVM चालू ठेवतो | एकटा JVM चालू ठेवत नाही |
| मुख्य application tasks साठी | Optional background tasks साठी |
| सामान्य JVM shutdown पूर्वी non-daemon threads संपतात | JVM exit झाल्यास काम अर्धवट राहू शकते |

---

## 6. Synchronization and thread safety

Multithreading मधील सर्वात महत्त्वाचा प्रश्न: दोन threads एकाच वेळी **shared mutable data** बदलत असतील तर data बरोबर कसा ठेवायचा? Synchronization म्हणजे अशा conflicting operations ना योग्य नियम लावणे.

उदाहरण: दोन customer एकाच वेळी शेवटचे movie ticket book करतात. दोघांनी उपलब्ध seats 1 वाचले आणि दोघे booking successful म्हणाले, तर problem होईल. Availability तपासणे आणि booking करणे ही दोन्ही कामे एकत्र सुरक्षित ठेवावी लागतात.

### 6.1 Race conditions and lost updates

`count++` दिसायला एक statement आहे, पण त्याचे तीन logical steps आहेत: read → add → write. दोन threads नी count = 10 एकाच वेळी वाचला, दोघांनी 11 calculate केला आणि 11 store केला, तर दोन increments असूनही result 11 होतो. याला **lost update** म्हणतात.

Race condition म्हणजे program चा correct result thread timing वर अवलंबून राहतो. Data race हा JMM मधील अधिक विशिष्ट शब्द आहे. `join()` मुळे worker चे पूर्ण काम दिसण्याची guarantee मिळते, पण आधीच हरवलेला update परत मिळत नाही.

**Data race** ची formal definition: दोन conflicting memory accesses पैकी कमीत कमी एक write आहे आणि त्यांच्या दरम्यान आवश्यक happens-before ordering नाही. Race condition हा यापेक्षा व्यापक correctness problem आहे.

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

पहिला unsafe example चालवताना 200000 पेक्षा कमी result येऊ शकतो; कधी 200000 सुद्धा मिळू शकतो. योग्य result एकदा दिसणे म्हणजे code safe नाही.

### 6.1.1 Deterministic lost update demonstration

कधी साधा race example चालवल्यावर expected output 200000 सुद्धा मिळतो. त्यावरून code safe आहे असे ठरत नाही. म्हणून या example मध्ये `CountDownLatch` वापरून दोन्ही threads नी जुनी value 10 वाचली आहे हे निश्चित करतो. दोघे नंतर 11 write करतात; normal execution मध्ये expected 12 ऐवजी 11 मिळतो.

हे मुद्दाम unsafe demo आहे. Latch वापरल्याने प्रत्येक increment atomic होत नाही; तो केवळ चुकीचा interleaving दाखवण्यासाठी आहे.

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

### 6.2 Critical section and synchronized methods

**Critical section** म्हणजे shared data वर असे काम जे conflicting thread पासून protect करावे लागते. `synchronized` method मध्ये प्रवेश करण्यासाठी संबंधित object चा monitor मिळवावा लागतो. एका monitor चा owner एका वेळी एकच thread असतो.

Bank मधील एका locker ची एकच key आहे अशी कल्पना करा. A कडे key असताना B ला wait करावे लागते. A ने काम पूर्ण केल्यावर key release होते. तसाच `Counter` चा lock एका thread ला increment सुरक्षितपणे करू देतो. Method संपताना किंवा exception आल्यावर Java lock आपोआप release करते.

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

Java intrinsic monitor acquisition चा FIFO order guarantee करत नाही.

### 6.3 Synchronized blocks

पूर्ण method lock करण्याची गरज नसल्यास फक्त shared data चा छोटा भाग `synchronized (lock)` मध्ये ठेवा. `private final Object lock` वापरल्याने बाहेरील code सहज तो lock घेऊ शकत नाही आणि lock reference चुकून बदलत नाही.

महत्त्वाचे: read आणि write वेगवेगळ्या unrelated locks ने protect केले तर synchronization चा अपेक्षित फायदा मिळणार नाही. Related operations साठी एकच locking policy वापरा.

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

### 6.4 Instance-level vs class-level locks

Instance synchronized method म्हणजे `synchronized(this)`. प्रत्येक object ला स्वतंत्र monitor असतो. Static synchronized method class च्या `Class` object वर lock घेतो.

उदाहरण: दोन वेगवेगळे Counter objects आहेत तर दोघांवरील instance methods एकाच वेळी चालू शकतात. पण त्या एकाच loaded class वरील static synchronized methods एकच class lock share करतात. Static आणि instance lock हे वेगळे आहेत.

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

### 6.5 Reentrancy

Reentrant म्हणजे lock आधीच घेतलेल्या thread ला पुन्हा **तोच** lock घेता येतो. `first()` synchronized method ने lock घेतला आणि त्यामधून `second()` synchronized method call केला, तरी तो स्वतःशी deadlock होत नाही. बाहेरील दुसरा thread मात्र monitor उपलब्ध होईपर्यंत wait करतो.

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

Thread-safe class म्हणजे अनेक threads वापरत असताना तिचा promised result योग्य राहतो. त्यासाठी नेहमी lock घेणे आवश्यक नाही: shared state नसणे, immutable objects, thread confinement यामुळेही समस्या टाळता येते.

एक rule: collection thread-safe आहे म्हणून तिच्यातील objects किंवा `if (check) { update(); }` सारखे अनेक calls मिळून बनलेले काम आपोआप atomic होत नाही. संपूर्ण invariant protect करा.

- शक्य असल्यास immutable objects व final fields वापरा.
- Mutable state एका owner thread पुरती ठेवण्याचा प्रयत्न करा.
- Related data invariant protect करणारे सर्व accesses एकाच synchronization mechanism ने सांभाळा.
- Concurrent collections आणि atomic compound operations वापरा.
- Custom locks बनवण्यापेक्षा उपलब्ध concurrency primitives वापरा.
- Individually thread-safe methods ची sequence आपोआप atomic transaction होत नाही.

---

## 7. Inter-thread communication

Synchronization ने एकावेळी कोणाला shared data access मिळेल हे ठरते. **Inter-thread communication** ने thread ला कोणती condition पूर्ण होईपर्यंत wait करायचे आणि condition बदलल्यावर पुढे कसे जायचे ते ठरते.

उदाहरण: kitchen मध्ये item तयार नसेल तर delivery worker कडे काही काम नाही. Producer item तयार झाल्यावर consumer ला signal देतो. Consumer ला सतत CPU वापरून check करण्याची गरज पडत नाही.

`wait()`, `notify()` किंवा `notifyAll()` call करताना संबंधित object चा monitor नसल्यास IllegalMonitorStateException येतो.

### 7.1 wait(), notify() and notifyAll()

`wait()` करणाऱ्या thread ने संबंधित object चा monitor आधी घेतला पाहिजे. `wait()` वर तो **त्या object चा lock release** करतो, त्यामुळे दुसरा thread condition बदलू शकतो. `notify()` एक waiting thread निवडतो तर `notifyAll()` सर्व waiters जागे करतो.

पण notify केले म्हणजे waiter लगेच चालू होत नाही. Notifier synchronized block सोडतो, waiter lock पुन्हा acquire करतो आणि condition recheck करतो. `wait()`, `notify()`, `notifyAll()` हे Object class मधील methods असल्याचे कारण म्हणजे ते monitor शी संबंधित आहेत.

| Method | कशासाठी वापरतात? |
|---|---|
| `wait()` | Object चा monitor release करून condition साठी थांबतो; return होण्यापूर्वी monitor पुन्हा घेतो |
| `wait(timeout)` | Wait करतो; timeout झाल्यानंतरही जागा होऊ शकतो |
| `notify()` | त्या object वर wait करणाऱ्या threads मधील एकाला जागे करतो |
| `notifyAll()` | त्या object च्या wait set मधील सर्व threads ना जागे करतो |

Wait करणारा thread फक्त ज्या object वर wait केले त्याचाच monitor release करतो; इतर locks धरून असतील तर ते release होत नाहीत.

### 7.2 Producer-consumer using a one-item buffer

Buffer हा producer आणि consumer दरम्यानची जागा आहे. खाली एक item ठेवता येणारा buffer आहे.

1. Producer पाहतो: buffer full आहे का? असल्यास wait.
2. रिकामा असेल तर item ठेवतो, available = true करतो.
3. `notifyAll()` ने consumer ला condition बदलली असू शकते हे सांगतो.
4. Consumer जागा झाल्यावर lock मिळवतो, item आहे का ते पुन्हा तपासतो; item घेतल्यावर available = false करतो.
5. Producer ला पुन्हा जागा मिळू शकते.

`while` आवश्यक आहे कारण wakeup नंतर condition बदललेली असू शकते; कधी spurious wakeup सुद्धा होतो. Production मध्ये queue आणि cancellation protocol वापरणे जास्त सोपे आहे.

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

**Normal execution मधील output:**

```text
Consumed: 1
Consumed: 2
Consumed: 3
Consumed: 4
Consumed: 5
```

Production buffer मध्ये producer आणि consumer दोघांसाठी shutdown, cancellation आणि peer failure handle करण्याची व्यवस्था असावी. हा finite example दोन्ही participants normal रीतीने पूर्ण होतात असे गृहीत धरतो.

### 7.3 sleep() vs wait() vs join()

`sleep()` म्हणजे थोडा वेळ pause; `wait()` म्हणजे shared condition साठी monitor सोडून wait; `join()` म्हणजे target thread चे completion wait. तिन्ही methods interrupt होऊ शकतात. Sleep monitor release करत नाही, म्हणून lock धरून मोठा sleep टाळा. Join केल्याने calling thread कडे असलेले unrelated locks release होत नाहीत.

| Property | sleep() | wait() | join() |
|---|---|---|---|
| कोणत्या class मध्ये? | Thread | Object | Thread |
| उपयोग | Current thread pause करणे | Condition साठी wait करणे | दुसरा thread पूर्ण होईपर्यंत wait |
| Monitor सोडतो का? | नाही | Target object चा monitor सोडतो | Unrelated monitors सोडत नाही |
| Monitor ownership आवश्यक? | नाही | हो | नाही |
| Interruptible? | हो | हो | हो |

---

## 8. Deadlock, starvation and livelock

Thread-safe code असूनही प्रत्येक thread पुढे जाईल याची हमी नसते. याला **liveness problem** म्हणतात. Deadlock मध्ये cycle मुळे काम अडकते; starvation मध्ये एखाद्या thread ला सतत संधी मिळत नाही; livelock मध्ये threads चालू आहेत पण useful काम होत नाही.

### 8.1 Deadlock

उदाहरण: A कडे pen आहे आणि B कडे notebook आहे. A ला notebook हवी आहे, B ला pen हवा आहे. दोघे आपली वस्तू न सोडता दुसऱ्याची वाट पाहत राहिले तर दोघांचे काम बंद. Locks मध्येही A ने lockA घेऊन lockB ची वाट पाहिली आणि B ने lockB घेऊन lockA ची वाट पाहिली तर deadlock शक्य आहे.

चार conditions: exclusive resource, resource धरून दुसऱ्याची वाट पाहणे, resource जबरदस्तीने काढून न घेणे, आणि circular wait. त्यातील आवश्यक condition मोडल्यास त्या प्रकारचा deadlock टाळता येतो.

```mermaid
flowchart LR
    A["Thread A"] -->|"Waits for"| LB["Lock B"]
    LB -->|"Held by"| B["Thread B"]
    B -->|"Waits for"| LA["Lock A"]
    LA -->|"Held by"| A
```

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

दोन्ही threads नी नेहमी A नंतर B असा lock क्रम follow केला, तर B आधी घेऊन A साठी वाट पाहणारा thread राहणार नाही. त्यामुळे या lock pair चा cycle तयार होत नाही. संपूर्ण application मध्ये एक consistent lock ordering policy ठेवा. `tryLock(timeout)` ने काही परिस्थितींमध्ये indefinite waiting टाळता येते; timeout handle करणेही आवश्यक आहे.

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

Critical sections छोटे ठेवा; unnecessary nested locks आणि lock धरून external callbacks करणे टाळा.

### 8.3 Starvation

Starvation म्हणजे काही threads नी resource सतत मिळवल्यामुळे दुसऱ्या thread ला बराच काळ progress करता न येणे. उदाहरण: queue मध्ये नेहमी नवीन लोक पुढे घुसतात आणि एक ग्राहक शेवटीच राहतो. Fair lock काही परिस्थितींमध्ये मदत करू शकतो, पण CPU scheduling किंवा प्रत्येक operation ची हमी देत नाही.

Fair locking काही starvation कमी करू शकते, पण OS fairness guarantee देत नाही आणि throughput कमी होऊ शकतो.

### 8.4 Livelock

Livelock मध्ये threads active असतात; ते सतत एकमेकांना respond करतात पण काम पूर्ण होत नाही. उदाहरण: corridor मध्ये दोन लोक एकमेकांना वाट देताना दोघे वारंवार एकाच दिशेने सरकतात. Deadlock मध्ये ते थांबून राहतात, livelock मध्ये हालचाल सुरू असते. योग्य retry policy, ordering किंवा backoff वापरा.

| Deadlock | Starvation | Livelock |
|---|---|---|
| Circular dependency मुळे progress बंद | एका participant ला वारंवार resource मिळत नाही | Participants active असतात पण progress नाही |
| Involved threads अनेकदा blocked असतात | इतर participants काम पूर्ण करू शकतात | Participants सतत retry/respond करत राहतात |

---

## 9. Java Memory Model

Java Memory Model (JMM) समजण्यासाठी कल्पना करा: दोन workers shared notice board वर माहिती लिहितात/वाचतात. एखादी update दुसऱ्याला कधी आणि कोणत्या नियमाने दिसेल? Operation मध्ये मध्ये दुसरा worker intervene करू शकतो का? Compiler/CPU optimizations असूनही काय guarantee आहे?

JMM हे shared memory चे **rules** सांगते. ते फक्त cache किंवा RAM मध्ये data कुठे आहे याच्या diagram सारखे नाही.

### 9.1 Atomicity, visibility and ordering

- **Atomicity:** operation अर्धवट दिसत नाही. `count++` मध्ये तीन steps असल्यामुळे ते atomic नाही.
- **Visibility:** A ने केलेला बदल B ला आवश्यक synchronization नंतर दिसणे.
- **Ordering:** काही operations compiler/JVM/CPU optimize करू शकतात; पण JMM ने दिलेल्या guarantees मोडू शकत नाहीत.

Thread safety साठी योग्य ठिकाणी तिन्ही बाबी विचारात घ्याव्या लागतात. उदाहरण: stop flag साठी visibility महत्त्वाची, counter update साठी atomicity महत्त्वाची.

एका साध्या int field चा individual read किंवा write atomic असतो; compound increment atomic नाही.

Compiler, JVM आणि CPU चे permitted reordering unsynchronized shared data मध्ये unexpected result देऊ शकते.

### 9.2 volatile

`volatile` field वर write आणि subsequent read यांना visibility व ordering guarantees मिळतात. खाली `data = 100` आधी आणि `ready = true` नंतर आहे. Reader ला volatile `ready` true दिसल्यावर त्यापूर्वी publish झालेली data ची value 100 दिसण्याची guarantee मिळते.

`volatile` lock देत नाही. `volatile int count; count++;` अजूनही unsafe आहे. Demo मधील spin loop CPU वापरतो; सामान्य लांब wait साठी latch/queue/condition वापरा.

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

**Output:** `Data: 100`.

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

Volatile reference असला तरी त्याने referenced mutable object वरील सर्व operations thread-safe होत नाहीत.

### 9.3 synchronized vs volatile

`volatile boolean running` हा worker stop flag साठी उपयोगी ठरू शकतो. पण account balance तपासून त्यातून amount कमी करणे हे अनेक steps चे काम आहे, म्हणून `synchronized` किंवा योग्य atomic design लागतो.

Short rule: स्वतंत्र flag/reference publish करायचा असेल तर volatile योग्य असू शकतो; अनेक operations एकत्र protect करायचे असल्यास lock किंवा atomic operation निवडा.

| synchronized | volatile |
|---|---|
| Mutual exclusion आणि visibility देते | Visibility व ordering देते, पण mutual exclusion नाही |
| Compound updates आणि invariants protect करता येतात | Independent flags किंवा reference publish करण्यासाठी योग्य |
| Monitor मिळवताना block होऊ शकतो | Monitor acquire करत नाही |
| सर्व related accesses साठी same monitor हवा | त्याच volatile field चा consistent वापर हवा |

### 9.4 Happens-before

**Happens-before** म्हणजे Java च्या memory model मधील formal relation. A happens-before B असेल तर A ची संबंधित writes B ला visibility आणि ordering च्या नियमाप्रमाणे दिसतात. याचा अर्थ प्रत्येक instruction physical वेळेत नेहमी त्या exact क्रमानेच execute होतो असा नाही.

उदाहरण: main thread ने object initialize केला, नंतर worker.start() केले. start पूर्वीच्या updates worker च्या actions साठी safely प्रकाशित होतात. Worker ने updates केले आणि main ने त्याचे termination `join()` ने पाहिले तर ते updates main ला दिसतात. यामुळे arbitrary sleep न वापरता correctness ठरवता येते.

| Event A | Event B — happens-before संबंध |
|---|---|
| Monitor unlock करणे | नंतर त्याच monitor चे acquisition |
| Volatile field वर write | नंतर त्याच field चा read |
| Thread.start() आधीचे actions | सुरू झालेल्या thread चे actions |
| Thread मधील completed actions | Termination observe करणारा successful join |
| Executor ला submit करण्यापूर्वीच्या actions | Submitted task चे actions |
| Task मधील actions | Successful Future.get() नंतर result वापरणे |
| Concurrent collection मध्ये item ठेवण्याआधीचे actions | नंतर त्या item चा access किंवा removal |
| countDown()/release() आधीच्या actions | संबंधित successful await()/acquire() नंतरचे actions |

Happens-before transitive आहे: A happens-before B आणि B happens-before C असेल तर A happens-before C. योग्य synchronization शिवाय shared mutable data चुकीचा observe होऊ शकतो.

### 9.5 Safe publication and double-checked locking

Object बनवणे आणि इतर thread ला त्याचा reference देणे या वेगवेगळ्या गोष्टी आहेत. Safe publication मुळे दुसऱ्या thread ला योग्य initialize झालेला object दिसतो. Static initialization, volatile reference, same lock किंवा concurrent queue असे मार्ग वापरता येतात.

Double-checked locking मध्ये पहिली null check unnecessary locking कमी करते; lock घेतल्यावर दुसरी check कारण दरम्यान कुणीतरी object तयार केला असू शकतो. Reference volatile असणे आवश्यक आहे. साध्या singleton साठी static holder किंवा enum बऱ्याचदा अधिक स्पष्ट पर्याय असतो.

Constructor पूर्ण होण्यापूर्वी `this` reference दुसऱ्या thread ला expose करणे टाळा.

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

---

## 10. Explicit locks

`synchronized` ने basic mutual exclusion मिळते. पण काही वेळा आपण lock मिळण्याची ठरावीक वेळच वाट पाहू इच्छितो, wait करताना interruption handle करायचे असते किंवा दोन वेगवेगळ्या conditions साठी स्वतंत्र waiters ठेवायचे असतात. अशावेळी `java.util.concurrent.locks` मधील explicit locks उपयुक्त ठरतात.

### 10.1 ReentrantLock

`ReentrantLock` मध्ये आपल्यालाच explicitly lock acquire आणि release करावा लागतो. `lock.lock()` नंतर `try` मध्ये protected code आणि `finally` मध्ये `lock.unlock()` लिहा. Exception आला तरी lock गळून पडत नाही किंवा कायम धरून राहणार नाही याची काळजी आपण या pattern ने घेतो.

`tryLock()` लगेच प्रयत्न करते; मिळाला नाही तर false. `tryLock(2, SECONDS)` जास्तीत जास्त त्या वेळेची वाट पाहते. `lockInterruptibly()` lock ची वाट पाहताना interruption स्वीकारू शकते. Simple critical section मध्ये synchronized सोपे असते. Advanced control आवश्यक असल्यास ReentrantLock.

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

| Method | कधी व कशासाठी वापरतात? |
|---|---|
| `lock()` | Lock acquire करण्यासाठी; unavailable असल्यास wait |
| `unlock()` | घेतलेला lock release करण्यासाठी |
| `tryLock()` | Wait न करता lock मिळतो का ते तपासण्यासाठी |
| `tryLock(time, unit)` | मर्यादित वेळेत lock मिळवण्याचा प्रयत्न करण्यासाठी |
| `lockInterruptibly()` | Lock acquire करताना interruption स्वीकारण्यासाठी |
| `newCondition()` | त्याच lock शी संबंधित condition तयार करण्यासाठी |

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
| Monitor आपोआप release होतो | unlock() explicitly करावा लागतो |
| Reentrant आहे | Reentrant आहे |
| Monitor acquisition साठी timeout नाही | Timed tryLock उपलब्ध |
| Monitor acquisition interruptible नाही | lockInterruptibly उपलब्ध |
| एका monitor ला एक wait set | अनेक Condition objects बनवता येतात |
| Fairness policy निवडता येत नाही | Optional fairness policy उपलब्ध |

### 10.2 Condition

Condition म्हणजे explicit lock सोबत specific predicate ची वाट पाहण्याचा मार्ग. जसे buffer रिकामा नाही (`notEmpty`) किंवा buffer भरलेला नाही (`notFull`). एका lock शी अनेक Condition objects जोडता येतात.

Example मध्ये waiter `ready == false` असल्यास `await()` करतो; संबंधित lock temporarily release होतो. दुसरा thread ready true करून `signalAll()` करतो. Waiting thread lock पुन्हा मिळवल्यावर condition तपासतो. इथेही `while` loop जरूरी आहे.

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

Library मध्ये अनेक लोक पुस्तक वाचू शकतात, पण त्यातील मजकूर बदलताना editor ला exclusive access हवा आहे. ReadWriteLock तसा विचार करतो: अनेक readers एकत्र, पण writer आला की संबंधित read/write access exclusive.

Cache मध्ये read lock ने `get()`, write lock ने `put()` protect केले आहे. अनेक read operations असल्यास फायदा होऊ शकतो; पण lock overhead मुळे नेहमीच performance वाढते असे नाही. Read lock धरून write lock घेण्याचा unsafe upgrade प्रयत्न करू नका.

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

ReentrantReadWriteLock मध्ये read lock धरूनच write lock घेण्याचा प्रयत्न indefinite wait होऊ शकतो; असा upgrade करू नका.

### 10.4 StampedLock (Java 8+)

StampedLock मध्ये optimistic read म्हणजे आधी value चा local snapshot घेणे आणि नंतर त्या दरम्यान writer ने write केले का हे stamp validate करून तपासणे.

1. `tryOptimisticRead()` ने stamp मिळवा.
2. x आणि y local variables मध्ये copy करा.
3. `validate(stamp)` true असेल तर त्या snapshot चा वापर करा.
4. false असेल तर read lock घ्या आणि values पुन्हा वाचा.

हा फायदा read-mostly workloads मध्ये असू शकतो. Validation होण्याआधी copied data consistent आहे असे समजू नका. StampedLock reentrant नाही.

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

Optimistic read validate होण्यापूर्वी मिळालेल्या inconsistent values वर अवलंबून operation करू नका (उदा. चुकीच्या index ने array access करणे).

### 10.5 AbstractQueuedSynchronizer and LockSupport

AQS (AbstractQueuedSynchronizer) हे ready-made low-level framework आहे. ReentrantLock, Semaphore, CountDownLatch सारखे synchronizers यावर स्वतःचे state rules बांधतात. Lock घेतल्यावर कोणाला प्रवेश मिळेल, न मिळाल्यास कोण wait करेल आणि release झाल्यावर कोण पुढे जाईल यासाठी atomic state व waiting queue वापरली जाते.

`LockSupport.park()` thread ला थांबवू शकतो, `unpark(thread)` permit देतो. Park इतर कारणांनीही return होऊ शकतो; म्हणून low-level code मध्ये predicate पुन्हा तपासावी लागते. Application development मध्ये स्वतः synchronizer बनवण्यापेक्षा standard classes निवडा.

AQS आधारित प्रत्येक synchronizer त्याचा successful shared किंवा exclusive acquisition चा नियम ठरवतो.

```mermaid
flowchart TB
    A["ReentrantLock"] --> Q["AbstractQueuedSynchronizer"]
    B["Semaphore"] --> Q
    C["CountDownLatch"] --> Q
    Q --> S["Atomic synchronization state"]
    Q --> W["Waiting acquisition queue"]
    W --> P["LockSupport park / unpark"]
```

AQS च्या internal queue चा exact mechanism implementation detail आहे; strict FIFO fairness ची promise नाही.

---

## 11. Atomic classes and CAS

Atomic classes अशा operations देतात ज्या shared value वर indivisible update करतात. Counter वाढवताना प्रत्येक thread ने जुनी value read करून स्वतंत्र write करण्याऐवजी `AtomicInteger.incrementAndGet()` वापरतो. Atomic class वापरली म्हणजे संपूर्ण class automatically thread-safe झाली असे नाही; अनेक related values एकत्र consistent ठेवण्याची स्वतंत्र गरज असू शकते.

### 11.1 AtomicInteger

`AtomicInteger` एक int value safely update करण्यासाठी आहे. `incrementAndGet()` आधी increment करतो आणि नवीन value देतो; `getAndIncrement()` जुनी value return करून increment करतो. दोघांमधील return value चा हा फरक लक्षात ठेवा.

खाली दोन threads प्रत्येकी 100000 increments करतात. `join()` नंतर normal execution मध्ये 200000 मिळते. Explicit synchronized block लिहावा लागत नाही.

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

| AtomicInteger operation | काय होते? |
|---|---|
| get() / set(value) | Value वाचतो किंवा set करतो |
| getAndSet(value) | नवीन value set करून जुनी value return करतो |
| incrementAndGet() | 1 वाढवून नवीन value return करतो |
| getAndIncrement() | जुनी value return करून 1 वाढवतो |
| decrementAndGet() | 1 कमी करून नवीन value return करतो |
| getAndDecrement() | जुनी value return करून 1 कमी करतो |
| addAndGet(delta) | Delta add करून नवीन value return करतो |
| getAndAdd(delta) | जुनी value return करून delta add करतो |
| compareAndSet(expected, update) | Current value expected शी match असेल तरच update |
| updateAndGet(function) | Function वापरून atomic update करून नवीन value return करतो |

### 11.2 Compare-And-Set (CAS)

CAS म्हणजे Compare-And-Set. समजा stock 10 आहे. आपण 10 वाचून 9 करणार आहोत. CAS म्हणतो: current value अजून 10 असेल तरच 9 करा; नसेल तर update नाकारून पुन्हा fresh value वाचा.

यामुळे दुसऱ्या thread चा update overwrite होण्यापासून संरक्षण मिळते. Retry loop मध्ये update function अनेकदा चालू शकतो म्हणून त्यामध्ये payment, email किंवा इतर side effect ठेवू नये.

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

Atomic operations processor instructions आणि JVM intrinsics वापरू शकतात. API त्यांच्या exact implementation ची हमी देत नाही. Contention जास्त असल्यास CAS retries महाग पडू शकतात.

### 11.3 ABA problem

ABA problem म्हणजे value मध्ये A → B → A असा बदल झाला, पण पुन्हा A दिसल्यामुळे CAS ला मध्ये change झाल्याचे कळत नाही. प्रत्येक update सोबत version stamp ठेवला तर (A, 0) आणि (A, 2) वेगळे ओळखता येतात. `AtomicStampedReference` त्यासाठी उपयोगी आहे. Reference ची identity तुलना होते, `equals()` नाही.

```text
Thread A reads reference A
Thread B changes A -> B -> A
Thread A compares against A: CAS may succeed without detecting the change
```

मध्ये बदल झाला हे ओळखणे गरजेचे असेल तर असा version stamp वापरा:

```java
AtomicStampedReference<String> ref =
        new AtomicStampedReference<>("A", 0);

// Update both the reference and its version atomically.
boolean changed = ref.compareAndSet("A", "B", 0, 1);
```

### 11.4 Other atomic types

AtomicBoolean flag साठी, AtomicLong मोठ्या counter साठी आणि AtomicReference object reference safely बदलण्यासाठी उपयुक्त आहे. `LongAdder` अनेक concurrent updates वेगवेगळ्या internal cells मध्ये distribute करतो, त्यामुळे एका counter वरची contention कमी होऊ शकते.

Request count सारख्या metrics साठी LongAdder चांगला पर्याय; पण ongoing updates असताना `sum()` हा atomic snapshot नाही. Exact check-and-update आवश्यक असल्यास AtomicLong किंवा appropriate lock वापरा.

| Class | कशासाठी वापरतात? |
|---|---|
| AtomicInteger / AtomicLong | Integer किंवा long च्या atomic numeric operations साठी |
| AtomicBoolean | Flag वर atomic operations साठी |
| AtomicReference | Object reference atomically बदलण्यासाठी |
| AtomicIntegerArray / AtomicLongArray | Array मधील प्रत्येक element वर atomic operations साठी |
| AtomicStampedReference | Reference सोबत version stamp ठेवण्यासाठी |
| AtomicMarkableReference | Reference सोबत boolean marker ठेवण्यासाठी |
| LongAdder / DoubleAdder | जास्त contention असलेल्या metrics चे accumulation करण्यासाठी |
| LongAccumulator / DoubleAccumulator | Custom accumulation function सोबत scalable updates साठी |

```java
// Java 8+: distribute contended metric updates across internal cells.
LongAdder requests = new LongAdder();
requests.increment();
requests.add(5);
System.out.println(requests.sum()); // 6 when there are no concurrent updates
```

---

## 12. Concurrent collections

ArrayList आणि HashMap normal use मध्ये synchronized नसतात; दोन threads एकाच वेळी structure बदलत असतील तर समस्या येऊ शकते. Concurrent collections safe concurrent access साठी तयार केलेल्या आहेत. कोणती collection निवडायची ते read/write प्रमाण, ordering, capacity आणि waiting behavior वर ठरते.

| सामान्य collection | Concurrent पर्याय |
|---|---|
| ArrayList | CopyOnWriteArrayList |
| HashMap | ConcurrentHashMap |
| HashSet | ConcurrentHashMap.newKeySet() |
| TreeMap / TreeSet | ConcurrentSkipListMap / ConcurrentSkipListSet |
| Queue | ConcurrentLinkedQueue |
| Deque | ConcurrentLinkedDeque |
| मर्यादित capacity असलेला producer-consumer queue | ArrayBlockingQueue / bounded LinkedBlockingQueue |

### 12.1 Synchronized wrappers

`Collections.synchronizedList()` wrapper प्रत्येक सामान्य method synchronized करतो. पण पूर्ण iteration ही अनेक operations ची sequence असल्यामुळे traversal दरम्यान wrapper वर lock घेणे गरजेचे आहे. एकावेळी फक्त एक thread access करू शकतो, त्यामुळे contention वाढू शकते. मूळ backing list चा थेट unsynchronized वापर करू नका.

```java
List<Integer> list = Collections.synchronizedList(new ArrayList<>());

// Iteration must lock the wrapper, not the original underlying list.
synchronized (list) {
    for (Integer value : list) {
        System.out.println(value);
    }
}
```

### 12.2 ConcurrentHashMap

ConcurrentHashMap चा फायदा म्हणजे पूर्ण map प्रत्येक update साठी एका common lock ने बंद करावी लागत नाही. Modern implementations CAS आणि काही bins वर synchronization वापरू शकतात. `merge()` ने एका key चे value atomic रीतीने combine करता येते.

उदाहरण: `containsKey()` नंतर `put()` मध्ये दोन स्वतंत्र operations आहेत. मध्ये दुसरा thread insertion करू शकतो. `putIfAbsent()` हे check आणि insert एकत्र safely करते. लक्षात ठेवा: map thread-safe असली तरी त्यातील mutable List किंवा object आपण वेगळा protect करावा.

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

**असा वापर टाळा:**

```java
// UNSAFE compound operation: another thread can insert between calls.
if (!map.containsKey("user")) {
    map.put("user", 1);
}
```

**त्याऐवजी योग्य पद्धत:**

```java
map.putIfAbsent("user", 1);                 // Insert only if absent.
map.computeIfAbsent("user", key -> 1);    // Compute missing value.
map.computeIfPresent("user", (k, v) -> v + 1);
map.merge("user", 1, Integer::sum);        // Insert or combine.
map.replace("user", 1, 2);                 // Conditional replacement.
```

जुन्या JDK मध्ये ConcurrentHashMap चा segment-based design होता; modern implementations मध्ये fixed segments नसतात. Reads साधारण non-blocking असतात. संपूर्ण map चा atomic snapshot हमखास मिळत नाही. Null keys किंवा values चालत नाहीत. Iterators weakly consistent असतात. compute/merge mapping functions छोटे ठेवा; त्यातून त्याच map ला recursively modify करू नका.

### 12.3 CopyOnWriteArrayList

CopyOnWriteArrayList म्हणजे बदल झाल्यावर backing array ची नवी आवृत्ती तयार होते. जुना iterator त्याचा old snapshot वाचत राहू शकतो. Listener list सारख्या data मध्ये वाचन जास्त आणि changes कमी असतील तर उपयोगी. पण प्रत्येक मोठ्या बदलासाठी array copy करावी लागल्याने write-heavy collection साठी हा महाग पर्याय ठरतो.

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

### 12.4 BlockingQueue

BlockingQueue म्हणजे producer आणि consumer मधील thread-safe buffer. `put()` full असल्यास थांबतो, `take()` empty असल्यास थांबतो. Manual wait/notify code लिहिण्याची गरज कमी होते.

उदाहरण: 3 items चा buffer भरलेला आहे. Producer ने चौथा item द्यायचा प्रयत्न केला तर जागा मिळेपर्यंत wait. Consumer एक item घेतो, मग producer पुढे जाऊ शकतो. Bounded queue overload मध्ये useful backpressure देऊ शकते.

| Operation | लगेच return किंवा exception | गरजेपर्यंत wait | Timeout सह wait |
|---|---|---|---|
| Item टाकणे | add(), offer() | put() | offer(time, unit) |
| Item काढणे | remove(), poll() | take() | poll(time, unit) |
| Item न काढता पाहणे | element(), peek() | — | — |

| Implementation | कसे काम करते? |
|---|---|
| ArrayBlockingQueue | मर्यादित capacity असलेली FIFO array queue |
| LinkedBlockingQueue | Capacity देऊन bounded करता येणारी linked FIFO queue |
| PriorityBlockingQueue | Priority नुसार items; logically unbounded queue |
| SynchronousQueue | Storage capacity zero; producer आणि consumer मध्ये direct handoff |
| DelayQueue | Item चा delay संपल्यावरच तो retrieve करता येतो |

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

हा example producer आणि consumer दोघेही ठरलेली item count पूर्ण करतात असे गृहीत धरतो. Actual queue workflow मध्ये producer बंद होणे, consumer termination आणि cancellation coordinate करावी लागते.

---

## 13. Executor Framework and thread pools

मोठ्या application मध्ये प्रत्येक request साठी नवीन platform thread तयार करणे खर्चिक असू शकते. Executor Framework मध्ये task submit करायचे, आणि कोणता worker ते execute करेल हे executor ठरवतो. Thread pool म्हणजे पुन्हा पुन्हा वापरता येणारे workers. यामुळे thread creation आणि resource limits manage करता येतात.

### 13.1 Why use executors?

समजा restaurant मध्ये 3 cooks आहेत आणि 10 orders येतात. प्रत्येक order साठी नवीन cook ठेवण्याऐवजी 3 workers orders क्रमाने उचलतात. Pending orders queue मध्ये राहतात. पण queue अमर्याद वाढली तर ग्राहक बराच वेळ वाट पाहतील; म्हणून queue capacity आणि rejection policy महत्त्वाची आहेत.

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

Executor हा मूलभूत interface असून `execute(Runnable)` देतो. ExecutorService त्यावर submit, returned Future आणि shutdown lifecycle जोडतो. ScheduledExecutorService delayed आणि periodic tasks देते. ThreadPoolExecutor, ScheduledThreadPoolExecutor आणि ForkJoinPool implementations आहेत.

`Executors` (शेवटी s) utility class आहे, जी common executors तयार करण्यासाठी factory methods देते. `execute()` म्हणजे नेहमी नवीन thread निर्माण होणार असा अर्थ नाही.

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

`Executor.execute()` asynchronous असेलच याची हमी नाही; implementation task कुठे आणि कसा execute करायचा ते ठरवते.

| ExecutorService method | कशासाठी वापरतात? |
|---|---|
| execute(Runnable) | Future return न करता task execute करण्यासाठी |
| submit(Runnable/Callable) | Task submit करून result किंवा completion साठी Future मिळवण्यासाठी |
| invokeAll(tasks) | सर्व submitted tasks पूर्ण होईपर्यंत wait करण्यासाठी |
| invokeAny(tasks) | उपलब्ध असेल तर एखाद्या successful task चा result मिळवण्यासाठी |
| shutdown() | नवीन काम नाकारून स्वीकारलेले काम पूर्ण होऊ देण्यासाठी |
| shutdownNow() | चालू tasks interrupt करण्याचा प्रयत्न; सुरू न झालेले tasks return होतात |
| awaitTermination() | दिलेल्या वेळेपर्यंत executor termination ची वाट पाहण्यासाठी |
| isShutdown() / isTerminated() | Executor lifecycle तपासण्यासाठी |

### 13.3 Executor factories

Fixed pool मध्ये workers ची संख्या ठरलेली; single-thread executor एकावेळी एक task; cached pool demand प्रमाणे threads वाढवू शकतो; scheduled pool भविष्यातील किंवा periodic tasks साठी; virtual-thread executor प्रत्येक task साठी नवीन virtual thread देतो.

Fixed pool ची default queue unbounded असते. अचानक load आला आणि work पूर्ण होण्यापेक्षा जास्त tasks submit झाले तर queue वाढू शकते. Cached pool मध्ये platform threads जास्त होण्याचा धोका आहे. त्यामुळे production मध्ये explicit limits ठरवा.

| Factory method | कसा pool तयार होतो? |
|---|---|
| newFixedThreadPool(n) | निश्चित worker count आणि unbounded queue असलेला pool |
| newCachedThreadPool() | गरजेनुसार workers वाढतात; direct handoff |
| newSingleThreadExecutor() | एका worker वर tasks क्रमाने; unbounded queue |
| newScheduledThreadPool(n) | Delayed आणि periodic कामांसाठी pool |
| newWorkStealingPool() | Work-stealing वापरणारा executor |
| newVirtualThreadPerTaskExecutor() | प्रत्येक task साठी स्वतंत्र virtual thread (Java 21+) |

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

### 13.4 ThreadPoolExecutor configuration

ThreadPoolExecutor च्या तीन महत्त्वाच्या limits आहेत: core pool size, max pool size आणि queue capacity.

समजा core = 2, max = 4, queue = 6. कोणताही task अजून पूर्ण झाला नाही, असा burst आहे:
1. पहिल्या 2 tasks साठी core workers.
2. पुढील 6 tasks queue मध्ये.
3. Queue full झाल्यावर 2 extra workers (max 4 पर्यंत).
4. उरलेले 4 tasks rejection handler कडे.

CallerRunsPolicy मध्ये executor running असेल तर submitting thread स्वतः काम करतो, त्यामुळे नवीन submissions slow होऊ शकतात. AbortPolicy exception देते; discard policies काम silently drop करू शकतात. Rejection handler निवडताना काम गमावणे चालेल का ते पहा. Real executor state recheck करतो; diagram simplified आहे.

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

Real ThreadPoolExecutor task queue मध्ये टाकल्यानंतर executor state पुन्हा तपासतो आणि worker termination ची race handle करतो. Diagram मध्ये मुख्य flow सोपा करून दाखवला आहे.

| Rejection policy | Task accept झाला नाही तर काय होते? |
|---|---|
| AbortPolicy | RejectedExecutionException throw होते |
| CallerRunsPolicy | Executor shutdown नसेल तर caller स्वतः task execute करतो |
| DiscardPolicy | Task silently drop होतो |
| DiscardOldestPolicy | Queue मधील पहिला task drop करून नवीन task पुन्हा submit केला जातो |

Discard policy वापरल्यास submit केलेला Future कधीच complete न होण्याची शक्यता आहे. CallerRunsPolicy मध्ये event-loop किंवा responsive request thread स्वतः कामात अडकू शकतो; म्हणून context पाहून वापरा.

### 13.5 Thread pool sizing and backpressure

CPU-bound कामात threads च्या तुलनेत cores कमी असतील तर खूप switching होऊ शकते. म्हणून उपलब्ध CPU cores जवळचा starting count घ्या आणि benchmark करा. I/O waiting जास्त असेल तर platform threads जास्त ठेवणे काही परिस्थितींमध्ये उपयोगी पडू शकते.

खालील formula अंदाजासाठी आहे; database connection limit 20 असून 200 tasks एकाच वेळी database ला पाठवले तरी 200 connections मिळणार नाहीत. Memory, queue waiting, timeout आणि downstream capacity मोजा. Virtual threads वापरताना scarce resource वर semaphore/connection pool ने limit लावा.

CPU-bound tasks साठी उपलब्ध CPU cores जवळचा worker count सुरुवातीला निवडून benchmark करा.

```java
int cores = Runtime.getRuntime().availableProcessors();
```

I/O-bound platform-thread pool ची सुरुवातीची approximate sizing formula:

```text
threads ≈ cores × target CPU utilization × (1 + wait time / compute time)

Example: 8 cores, 80 ms waiting, 20 ms computing, target = 1.0
8 × (1 + 80/20) = 40 threads (starting estimate, not a guarantee)
```

### 13.6 ScheduledExecutorService

ScheduledExecutorService ने काम वेळेनंतर किंवा interval ने करता येते. `schedule()` एक delayed task; `scheduleAtFixedRate()` target start interval; `scheduleWithFixedDelay()` मागील काम संपल्यानंतरचा delay.

उदाहरण: कामाला 2 सेकंद आणि period 5 सेकंद. Fixed rate start times साधारण 0, 5, 10. Fixed delay 0, 7, 14. Actual scheduling उशिरा होऊ शकते. त्याच periodic task ची दोन successive executions overlap होत नाहीत.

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

Periodic task ने uncaught exception throw केल्यास त्याच task च्या पुढील scheduled executions साधारण suppress होतात.

### 13.7 Graceful shutdown

Executor तयार केल्यावर त्याचे shutdown कोण करणार हे स्पष्ट ठेवा. `shutdown()` नवीन tasks नाकारतो, स्वीकारलेले tasks पूर्ण होऊ देतो. `awaitTermination()` थांबण्याची मर्यादा देते. `shutdownNow()` चालू tasks interrupt करण्याचा प्रयत्न करतो आणि सुरू न झालेले tasks परत देतो; जबरदस्तीने threads मारत नाही.

Java 19 पासून ExecutorService try-with-resources मध्ये वापरता येतो; close काम termination ची वाट पाहतो. जर task interruption ignore करत असेल तर स्वतंत्र cancellation strategy आवश्यक असू शकते.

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

shutdownNow() नंतर queue मधून काढलेले Future objects आपोआप cancelled होतीलच असे नाही. Caller ला cancellation outcome हवा असल्यास pending Futures explicitly track आणि cancel करा.

---

## 14. Callable, Future and CompletionService

समजा worker ने database मधून count काढला आणि main thread ला तो result हवा आहे. Runnable void return करते, म्हणून result आणि checked exception साठी Callable वापरता येते. Future म्हणजे submit केलेल्या कामाची receipt: result तयार झाला आहे का, result काय, failure झाली का किंवा cancellation झाली का ते कळते.

Runnable.run() checked exception declare करू शकत नाही; Callable.call() checked exceptions declare करू शकतो.

### 14.1 Callable and Future

Callable चा `call()` return value देतो. `executor.submit(callable)` ने लगेच Future मिळतो; actual result कदाचित अजून तयार नसेल. `future.get()` केल्यावर caller result तयार होईपर्यंत wait करू शकतो. Task मध्ये exception आला तर ExecutionException मधून cause मिळते.

`get(timeout, unit)` चा timeout म्हणजे waiting call संपला, task बंद झाला असे नाही. Task नको असल्यास cancel आणि संबंधित operation deadline विचारात घ्या.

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
| कोणतीही value return होत नाही (void) | Generic result V return होतो |
| Method checked exceptions declare करू शकत नाही | Method Exception declare करू शकतो |
| Thread किंवा executor वर execute करता येतो | साधारण executor किंवा FutureTask सोबत वापरतात |

| Future method | उपयोग |
|---|---|
| get() | Result तयार होईपर्यंत wait |
| get(timeout, unit) | दिलेल्या timeout पर्यंत result ची वाट पाहणे |
| isDone() | Success, failure किंवा cancellation यापैकी completion झाले का तपासणे |
| isCancelled() | Task cancel झाला का तपासणे |
| cancel(mayInterruptIfRunning) | Task cancellation चा प्रयत्न करणे |
| state() | Completion state तपासणे (Java 19+) |
| resultNow() / exceptionNow() | आधीच उपलब्ध result किंवा exception मिळवणे (Java 19+) |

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

हा diagram task चा conceptual lifecycle आहे, official Future.State enum ची यादी नाही. Cancellation मुळे Future complete/cancelled दाखवू शकतो, पण actual task अजून काम करत असू शकतो.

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

FutureTask हा Runnable आणि Future दोन्ही roles पूर्ण करतो. म्हणून Callable ला FutureTask मध्ये wrap करून साध्या Thread वर execute करता येते. Thread चा `join()` completion सांगतो; FutureTask चा `get()` actual result किंवा failure देतो.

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

तीन independent कामे 200ms, 100ms आणि कमी वेळ घेतात. Submission order प्रमाणे प्रत्येक future.get() केले तर पहिल्या संथ task ची वाट पाहावी लागू शकते. CompletionService मधील `take()` ने **जो task पूर्ण झाला आहे त्याचा** Future आधी process करता येतो. Order हमखास timing प्रमाणेच असेल असे नाही.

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

---

## 15. CompletableFuture

CompletableFuture म्हणजे dependent asynchronous कामांची साखळी तयार करण्याचे साधन. Future एक result मिळवण्यासाठी चांगला; पण पुढील result वर transformation, दुसरी API call किंवा दोन स्वतंत्र results combine करण्यासाठी CompletableFuture अधिक flexible.

उदाहरण: user मिळवा → userId वरून orders मिळवा → summary बनवा. प्रत्येक stage मागील stage च्या completion नंतर पुढे जाऊ शकतो. सर्व stages साठी नवीन threads आवश्यक नाहीत.

CompletableFuture (Java 8+) हे Future आणि CompletionStage दोन्ही capabilities एकत्र देते.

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

`runAsync()` result न देता काम करते, `supplyAsync()` result देते. `thenApply()` मागच्या successful result वर नवीन value बनवते (map सारखे). `thenAccept()` result वापरते पण नवीन value देत नाही. `thenRun()` मागची value न वापरता successful completion नंतर काम करते.

Example मध्ये 10 → 20 → 25 असे transform होते. शेवटी display आणि finished stage ची completion wait केली आहे. Explicit executor निवडल्यामुळे कोणत्या pool वर asynchronous task चालेल हे नियंत्रित करता येते.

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

जर function value देत असेल तर thenApply: `User -> String`. पण function स्वतः asynchronous future देत असेल तर thenCompose: `User -> CompletableFuture<Orders>`.

thenApply वापरल्यास nested CompletableFuture तयार होऊ शकतो, म्हणजे future च्या आत future. thenCompose ने तो flatten करून single result future मिळतो. Sequential dependent async operation साठी thenCompose लक्षात ठेवा.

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

दोन API calls एकमेकांवर अवलंबून नसतील तर एकाच वेळी सुरू करून `thenCombine()` ने दोन्ही results मिळाल्यावर output तयार करता येतो. `allOf()` सर्व futures पूर्ण होण्याची वाट पाहणारा Void future देते; typed values वेगळ्या get/join करा. `anyOf()` पहिल्या completion ला follow करते, ती failure असू शकते. उरलेली कामे आपोआप cancel होत नाहीत.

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

allOf() चा return type CompletableFuture<Void> आहे; typed results नंतर individual futures मधून घ्या.

### 15.4 Exception handling

Asynchronous chain मध्ये एखादी stage fail झाली तर error handle करण्याचा मार्ग हवा.

- `exceptionally()` failure वर fallback value देते.
- `handle()` success किंवा failure दोन्ही transform करू शकते.
- `whenComplete()` outcome पाहण्यासाठी/logging साठी useful; सामान्यतः original outcome preserve करते.

Fallback देताना error लपवू नका; operation critical असल्यास failure योग्य caller पर्यंत पोहोचली पाहिजे.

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

| Method | Success आल्यावर | Failure आल्यावर |
|---|---|---|
| exceptionally | Value जसाची तशी पुढे जाते | Recovery value देते |
| handle | Value transform करू शकते | Exception वरून नवीन value देऊ शकते |
| whenComplete | Value observe करते | Exception observe करते; साधारण failure preserve होते |

### 15.5 Async vs non-Async stages

Non-Async `thenApply()` मागील stage पूर्ण करणाऱ्या thread वर किंवा participating caller वर execute होऊ शकते. Async variant स्वतंत्र scheduling करते; executor दिला नाही तर साधारण common pool वापरला जातो. Logical async pipeline आहे म्हणून प्रत्येक callback स्वतंत्र thread वर चालतो असे समजू नका.

Blocking JDBC किंवा HTTP calls common CPU-oriented pool मध्ये मोठ्या प्रमाणात ठेवल्यास इतर कामांना अडथळा येऊ शकतो. योग्य executor किंवा virtual thread design निवडा.

```java
future.thenApply(value -> value * 2); // No explicit executor.
future.thenApplyAsync(value -> value * 2); // Default async executor.
future.thenApplyAsync(value -> value * 2, executor); // Dedicated executor.
```

### 15.6 get(), join() and timeouts

get() checked exceptions वापरते, join() task failure साठी unchecked CompletionException देते. दोन्ही incomplete future वर wait करू शकतात. `orTimeout()` future timeout वर exception ने complete करते; `completeOnTimeout()` fallback देऊ शकते. पण underlying network request बंद होईलच असे नाही. Actual HTTP/database timeout वेगळा configure करणे आवश्यक आहे.

| get() | join() |
|---|---|
| Task failure साठी checked ExecutionException | Task failure साठी unchecked CompletionException |
| Wait interruptible आहे | InterruptedException declare करत नाही |
| Timed overload उपलब्ध | Timed overload नाही |
| Future मध्ये उपलब्ध | CompletableFuture मध्ये उपलब्ध |

Future cancel झाल्यास get()/join() कडून CancellationException थेट मिळू शकतो.

```java
// Java 9+: complete exceptionally on timeout.
future.orTimeout(3, TimeUnit.SECONDS);

// Alternative: complete the future normally with a fallback on timeout.
otherFuture.completeOnTimeout("Default", 3, TimeUnit.SECONDS);
```

---

## 16. Advanced synchronizers

सर्व concurrency problems साठी एकच lock वापरणे योग्य नाही. काही वेळा किती threads एका resource वर जाऊ शकतात हे limit करायचे असते; काही वेळा अनेक tasks पूर्ण होण्याची वाट पाहायची असते; काही वेळा group मधील सर्व threads एका point वर येईपर्यंत थांबवायचे असते. Java ने यासाठी ready-made synchronizers दिले आहेत.

### 16.1 Semaphore — limited concurrent access

Semaphore म्हणजे parking साठी उपलब्ध passes. Parking capacity 2 असल्यास पहिल्या दोन cars ना pass मिळतो; तिसरी car pass release होईपर्यंत wait करते. तसेच Semaphore(2) दोन concurrent tasks ना resource वापरू देतो.

`acquire()` यशस्वी झाल्यावरच `release()` in finally करा. हा resource वापरणाऱ्या tasks ची संख्या limit करतो, प्रति सेकंद requests ची संख्या थेट limit करत नाही. Database/API access च्या limits साठी उपयुक्त.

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

Semaphore permits ला ReentrantLock सारखी thread ownership नसते. चुकीचा release केल्यास resource limit मोडू शकते.

### 16.2 CountDownLatch — one-time event coordination

CountDownLatch म्हणजे countdown counter. Application सुरू करण्यापूर्वी 3 services initialization पूर्ण व्हायला हव्यात असे समजा. Latch(3) तयार करा; प्रत्येक task पूर्ण झाल्यावर countDown; main ने await केले की counter zero होईपर्यंत थांबतो.

CountDownLatch पुन्हा reset करता येत नाही. Task ने finally मधून countDown केले तरी task successful होता अशी हमी नाही; actual failure वेगळा handle करा.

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

### 16.3 CyclicBarrier — reusable rendezvous

CyclicBarrier म्हणजे group मधील सर्व सदस्यांनी एक checkpoint गाठेपर्यंत कुणालाही पुढे जाऊ न देणे. तीन workers नी Phase 1 पूर्ण केला; आता तीनही barrier.await() वर आले की Phase 2 सुरू. CountDownLatch मध्ये मुख्य thread इतरांच्या events ची वाट पाहू शकतो; CyclicBarrier मध्ये workers स्वतः एकमेकांची वाट पाहतात. Barrier trip झाल्यावर पुन्हा वापरता येतो. Timeout किंवा interruption ने barrier break होऊ शकतो.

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

Barrier break झाल्यास waiting participants ना exception मिळू शकतो.

### 16.4 Phaser — dynamic, reusable phases

Phaser हा flexible barrier आहे. एखाद्या multi-stage कामात काही workers नंतर register होतील किंवा पुढच्या phase मधून बाहेर पडतील, तर fixed participant count पुरेसा नाही. Phaser मधील `register()` participant जोडतो; `arriveAndAwaitAdvance()` phase पूर्ण होईपर्यंत wait; `arriveAndDeregister()` arrival नोंदवून future phases मधून participant काढतो.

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

arriveAndAwaitAdvance() स्वतः interruptible नाही. Interruptible किंवा timed wait आवश्यक असल्यास Phaser च्या संबंधित इतर methods वापरा.

### 16.5 Exchanger — two-thread handoff

Exchanger मध्ये दोन threads एकमेकांना data देतात. उदाहरण: A कडे भरलेला buffer आणि B कडे रिकामा buffer आहे. दोघे exchange() या point वर भेटतात, एकमेकांचे references मिळवतात आणि काम पुढे करतात. एका participant ने exchange केले आणि दुसरा आला नाही तर पहिला wait करू शकतो; production मध्ये interruption किंवा timed exchange उपयोगी ठरू शकते.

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

| Utility | कशासाठी वापरतात? | पुन्हा वापरता येते? |
|---|---|---|
| Semaphore | एकाच वेळी resource वापरणाऱ्यांची संख्या limit करणे | हो |
| CountDownLatch | N events पूर्ण होईपर्यंत wait | नाही |
| CyclicBarrier | ठरावीक group एकाच checkpoint वर येईपर्यंत wait | हो |
| Phaser | बदलत्या participants सोबत phase-wise coordination | हो |
| Exchanger | दोन threads मध्ये data exchange | हो |
| Condition | Lock अंतर्गत specific condition true होईपर्यंत wait | हो |

---

## 17. Fork/Join and parallel streams

मोठ्या CPU calculation चे छोटे independent भाग करता येत असतील तर ते CPU cores वर parallel process करणे उपयुक्त ठरू शकते. Fork/Join Framework task divide, execute आणि results join करते. Parallel streams हे अनेक data transformations साठी high-level abstraction आहेत.

### 17.1 Fork/Join Framework (Java 7+)

समजा 1 ते 100000 numbers चा sum काढायचा आहे. पूर्ण array एकाच thread ने process करण्याऐवजी दोन halves करा. प्रत्येक half अजून मोठा असेल तर पुन्हा divide करा. लहान range आल्यावर sequential sum, आणि शेवटी partial results add करा.

`fork()` subtask scheduling साठी उपलब्ध करते, `compute()` ने current worker दुसऱ्या half वर काम करतो आणि `join()` fork केलेला result मिळवतो. प्रत्येक single element साठी task करणे खर्चिक; म्हणून threshold वापरला आहे.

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

| Class | भूमिका |
|---|---|
| ForkJoinPool | Work-stealing वापरून tasks execute करतो |
| RecursiveTask<V> | Recursively छोटे tasks करून result return करतो |
| RecursiveAction | Recursive task; result return करत नाही |
| ForkJoinTask | Fork/Join tasks साठी base abstraction |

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

Work stealing म्हणजे एखाद्या worker कडे काम संपले तर दुसऱ्या worker च्या deque मधील available task घेणे. एका worker कडे खूप काम पडून इतर idle राहण्यापेक्षा load balance होऊ शकतो. Long blocking I/O tasks मुळे workers अडकू शकतात, म्हणून CPU-oriented work साठी हे framework समजून वापरा.

```mermaid
flowchart LR
    WA["Worker A"] --> QA["A's deque: many tasks"]
    WB["Worker B"] --> QB["B's deque: few tasks"]
    WC["Idle worker C"] --> QC["Empty deque"]
    WC -. "Steal available task" .-> QA
```

Tasks खूप छोटे केल्यास fork/join scheduling overhead actual calculation पेक्षा जास्त होऊ शकतो; म्हणून योग्य threshold ठरवा.

### 17.3 Parallel streams (Java 8+)

Sequential stream सामान्यतः elements क्रमाने process करते; parallelStream independent भागांमध्ये computation चालवू शकतो. उदाहरण: प्रत्येक element ला 2 ने multiply करून sum काढणे.

पण एका shared ArrayList मध्ये अनेक threads ना `add()` करायला देणे unsafe आहे. `map()` आणि योग्य collector/reduction वापरा. Small list किंवा blocking external calls मध्ये parallel stream नेहमी faster नसतो. Output order जर आवश्यक असेल तर operation ची ordering guarantee तपासा.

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

Parallel streams सामान्य execution context मध्ये common ForkJoinPool वापरतात. `forEach()` encounter order ignore करू शकतो; `forEachOrdered()` defined encounter order preserve करतो.

---

## 18. ThreadLocal and ScopedValue

एकाच thread pool मध्ये अनेक requests process होत असताना प्रत्येक request चे context (request ID, log ID) वेगळे ठेवायचे असते. ThreadLocal प्रत्येक thread साठी वेगळा value binding ठेवतो. ScopedValue आधुनिक Java मध्ये bounded scope मध्ये immutable context share करण्यासाठी उपयुक्त आहे.

### 18.1 ThreadLocal

एकच ThreadLocal object आहे, पण Worker-A ला request-101 आणि Worker-B ला request-102 मिळते. प्रत्येक thread स्वतःचा value set/get करतो. म्हणून दुसऱ्या thread चा context अचानक दिसू नये यासाठी ही सुविधा आहे.

परंतु ThreadLocal value हे दुसऱ्या thread ला automatically copy होत नाही. Async task किंवा pool मध्ये request context propagate करायचा असल्यास योग्य context propagation policy पाहावी.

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

Default per-thread value हवी असल्यास `ThreadLocal.withInitial(supplier)` वापरा.

### 18.2 Memory retention

Thread pool worker पुन्हा वापरला जातो. Request A संपल्यावर ThreadLocal.remove() केले नाही तर request B ला जुना value मिळण्याची किंवा memory retain होण्याची शक्यता निर्माण होऊ शकते. त्यामुळे set केल्यावर `try/finally` मध्ये remove करणे महत्त्वाचे.

InheritableThreadLocal नवीन child thread तयार होताना initial value inherit करू शकतो; आधीपासून चालू असलेल्या worker pool मध्ये प्रत्येक नवीन task साठी तो context automatically update होत नाही.

Thread-local internals मध्ये keys weak references असतात. Stale entry cleanup होईपर्यंत values strongly referenced राहू शकतात; म्हणून thread pool मध्ये finally मधील remove महत्त्वाचा आहे.

Inherited mutable value स्वतः shared असू शकतो; InheritableThreadLocal त्याला copy किंवा thread-safe करत नाही.

### 18.3 ScopedValue (finalized Java 25)

ScopedValue हे context ला bounded lifetime देते. `ScopedValue.where(USER, "User-101").run(...)` च्या execution scope मध्ये USER binding मिळते; scope बाहेर ती binding संपते किंवा मागची binding restore होते. त्यामुळे manually remove करण्याची गरज कमी होते.

Binding read-only असते, पण त्यातील object mutable असेल तर तो object automatically immutable होत नाही. Java 25 मध्ये ScopedValue final झाले. Java 21 वरील या API चा preview वेगळा होता; त्या version मध्ये final code तसाच चालेल असे समजू नका.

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
| प्रत्येक thread साठी mutable binding | मर्यादित scope मध्ये read-only binding |
| अनेकदा manually remove करणे आवश्यक | Scope संपल्यावर binding आपोआप संपते |
| Mutable thread-local state साठी योग्य | Immutable request context साठी योग्य |
| Worker च्या lifetime पर्यंत value राहू शकते | ठरावीक dynamic scope ची lifetime |

Structured concurrency मध्ये संबंधित rules नुसार scoped bindings child tasks मध्ये propagate होऊ शकतात.

---

## 19. Virtual threads and structured concurrency

मोठ्या server application मध्ये अनेक users एकाच वेळी request करतात. अनेक requests database/network response ची वाट पाहतात. प्रत्येक request साठी भारी platform thread ठेवणे महाग होऊ शकते. Virtual threads ही JVM-managed lightweight execution सुविधा आहे. Java 21 पासून finalized feature आहे.

### 19.1 Why virtual threads?

Platform thread हा साधारण एक OS thread lifetime भर वापरतो. Virtual thread एखाद्या **carrier** platform thread वर mount होऊन code execute करतो. Supported blocking I/O ला wait करताना virtual thread unmount होऊ शकतो आणि carrier दुसऱ्या virtual thread चे काम करू शकतो. Response आल्यावर तो उपलब्ध carrier वर resume होतो.

उदाहरण: 10,000 customers च्या orders ची वाट पाहण्यासाठी 10,000 dedicated workers ठेवण्याची नेहमी गरज नाही. Waiting orders बाजूला ठेवून उपलब्ध workers दुसरे ready काम करू शकतात. पण physical CPU cores किंवा database capacity वाढत नाही.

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

### 19.2 Creating a virtual thread (Java 21+)

`Thread.startVirtualThread(task)` लगेच virtual thread सुरू करते. `Thread.ofVirtual().name(...).unstarted(task)` ने configure केलेला thread तयार करून नंतर start करता येतो. `Thread.currentThread().isVirtual()` ने तो virtual thread आहे का ते तपासता येते.

Virtual threads daemon असल्यामुळे main ने आवश्यक काम पूर्ण होण्यासाठी `join()` किंवा executor lifecycle वापरावे. Virtual thread हा Java Thread आहे; race conditions, Java Memory Model आणि interruption चे rules अजूनही लागू होतात.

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

`Executors.newVirtualThreadPerTaskExecutor()` प्रत्येक submitted task साठी नवीन virtual thread बनवते. हा conventional fixed pool नाही. Example मध्ये 1000 tasks प्रत्येक काही वेळ wait करतात. Java runtime अनेक waiting virtual threads कमी carriers वर manage करू शकतो.

Future.get() मुळे errors लक्षात येतात आणि try-with-resources मध्ये executor close त्याचे accepted काम terminate होण्याची वाट पाहतो. हे finite learning demo आहे — अमर्याद tasks submit करणे योग्य ठरेलच असे नाही.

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

Virtual threads खूप आहेत म्हणून बाहेरील API 10,000 simultaneous requests स्वीकारेलच असे नाही. उदाहरणार्थ database pool मध्ये 20 connections आहेत. `Semaphore(20)` ने database/API operation चा concurrent limit ठरवता येतो. Virtual thread permit मिळण्याची वाट पाहू शकतो.

Thread pool करणे आणि resource limit करणे यात फरक आहे. Virtual threads साधारण per-task तयार करा; external bottleneck, pending requests, timeouts आणि admission control वेगळे सांभाळा.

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

| Platform thread | Virtual thread |
|---|---|
| साधारण संपूर्ण lifetime एका OS thread शी जोडलेली | JVM carriers वर scheduling करते |
| अनेकदा bounded pools मध्ये वापरतात | साधारण प्रत्येक task साठी एक |
| प्रत्येक thread चा resource खर्च जास्त | प्रत्येक thread चा resource खर्च कमी |
| CPU व blocking tasks साठी | प्रामुख्याने मोठ्या संख्येने blocking tasks साठी |
| Priority व daemon flag configure करता येतात | Fixed priority आणि नेहमी daemon |

### 19.5 Carrier pinning and Java version differences

Pinning म्हणजे virtual thread blocking असताना carrier पासून unmount होऊ शकत नाही. मग carrier इतर virtual threads साठी उपलब्ध राहत नाही. Java 21 ते 23 मध्ये synchronized code मधील काही blocking behavior मुळे ही समस्या येऊ शकते. Java 24 च्या JEP 491 मुळे synchronization-related प्रमुख pinning limitation काढली गेली. Native/foreign-function cases मध्ये pinning राहू शकते.

Lock धरून महाग blocking call केला तर इतर threads ना lock मिळण्यात उशीर होऊ शकतो; हा सामान्य contention चा मुद्दा आहे, virtual-thread pinning पेक्षा वेगळा.

Actual scalability problem समजण्यासाठी JFR आणि load test वापरा. Java 24+ मध्ये फक्त virtual thread compatibility साठी प्रत्येक synchronized block बदलणे आवश्यक नाही.

### 19.6 Structured concurrency

एक API request user profile, orders आणि notifications मिळवण्यासाठी 3 concurrent child tasks सुरू करते असे समजा. एक task fail झाल्यानंतर बाकी काम उगाच चालू राहू नये; parent request संपली तर related child work देखील योग्य पद्धतीने पूर्ण/cancel व्हायला हवे. Structured concurrency ही related tasks ना एका logical scope मध्ये manage करण्याची संकल्पना आहे.

Java 25 मध्ये StructuredTaskScope अजून preview होते. म्हणजे version बदलताना API signature बदलू शकते. Virtual threads stable आहेत; structured concurrency च्या examples साठी संबंधित JDK documentation तपासा.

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

Java 25 मधील StructuredTaskScope हा JEP 505 चा fifth preview आहे. Preview API साठी संबंधित JDK चे preview flags लागतात आणि version बदलताना signature बदलू शकते.

---

## 20. Exceptions, interruption and cancellation

Thread सुरू करणे जितके महत्त्वाचे आहे, तितकेच ते सुरक्षितपणे पूर्ण किंवा cancel करणे महत्त्वाचे आहे. Exception एका thread मध्ये आला तर दुसऱ्या thread चा try-catch त्याला automatically पकडत नाही. तसेच interruption request आली तरी task ने cooperate केले पाहिजे.

### 20.1 Exceptions in independent threads

main ने thread.start() केले आणि worker ने स्वतंत्र execution मध्ये exception throw केला तर main च्या start भोवतीचा try-catch तो exception पकडणार नाही. Worker च्या run मध्ये exception handling करा किंवा UncaughtExceptionHandler लावा. Future.submit केल्यास Future.get() मधून failure मिळू शकते. join ने termination कळते, failure स्वतः propagate होत नाही.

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

सर्व unhandled thread exceptions साठी fallback handler हवा असल्यास `Thread.setDefaultUncaughtExceptionHandler(...)` वापरता येतो.

### 20.2 execute() vs submit()

`execute()` वर ordinary ThreadPoolExecutor मध्ये uncaught runtime exception worker पर्यंत पोहोचू शकतो; `submit()` मध्ये Future कामाचा result/failure store करते. म्हणून submit result ignore केला तर failure लक्षात न येण्याची शक्यता असते. महत्त्वाचे Future objects observe करा किंवा completion/error handler ठेवा.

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

`interrupt()` हा stop signal आहे, जबरदस्तीने thread kill करणे नाही. Worker sleep/wait/join मध्ये असल्यास InterruptedException येऊ शकतो. CPU loop चालू असेल तर code ने interrupt status check करावा. Exception पकडल्यानंतर त्याला higher level पर्यंत throw करू शकत नसाल तर सामान्यतः `Thread.currentThread().interrupt()` करून signal preserve करा.

finally block मध्ये lock/resource cleanup करा. `Thread.interrupted()` static method flag check करून clear करतो, `isInterrupted()` flag clear करत नाही.

Sleep, wait, join सारख्या blocking methods नी InterruptedException throw केल्यास interrupt flag साधारण clear होतो. Exception propagate करा किंवा शक्य नसल्यास status restore करा.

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

| Method | काय होते? |
|---|---|
| thread.interrupt() | Target thread ला interruption request देते |
| thread.isInterrupted() | Flag clear न करता status वाचते |
| Thread.interrupted() | Current thread चा flag वाचून clear करते |

```java
Thread.currentThread().interrupt();
System.out.println(Thread.currentThread().isInterrupted()); // true
System.out.println(Thread.interrupted()); // true, clears the status
System.out.println(Thread.interrupted()); // false
```

### 20.4 Cancellation and timeouts

`future.cancel(true)` सामान्य FutureTask मध्ये running task ला interruption request करू शकते. Task ते ignore करत असेल तर actual काम चालू राहू शकते. `cancel(false)` execution ला interrupt करण्याचा प्रयत्न करत नाही. CompletableFuture.cancel() future ला cancelled म्हणून complete करते; underlying supplier थांबेलच असे नाही.

Timeout म्हणजे आपण किती वेळ wait करायचे त्याचा नियम; cancellation म्हणजे काम थांबवण्याचा प्रयत्न. Connection/request deadline आणि cleanup सोबत योग्य design करा.

```mermaid
flowchart TD
    A["Caller requests cancellation"] --> B["Set interruption / cancellation signal"]
    B --> C{"Task checks signal or interruptible wait?"}
    C -->|Yes| D["Stop cooperatively"]
    D --> E["Release resources in finally"]
    E --> F["Terminate"]
    C -->|No| G["Task may continue running"]
```

---

## 21. Debugging and performance

Application मध्ये thread issue आल्यावर random sleep किंवा thread count वाढवण्यापेक्षा evidence पहा. CPU जास्त आहे का? Queue वाढते आहे का? सर्व threads एका lock वर अडकले आहेत का? Future failure ignore झाली आहे का? Thread dump आणि Java Flight Recorder यासाठी मदत करतात.

### 21.1 Common symptoms

Wrong counter value दिसणे race condition चे symptom असू शकते. एका request ला खूप वेळ लागत असेल तर lock contention, exhausted pool किंवा downstream database slow असल्याचा विचार करा. Memory वाढत असल्यास queue capacity आणि ThreadLocal cleanup पहा. Symptom पाहून लगेच root cause ठरवू नका; measurements घ्या.

| Symptom | शक्य कारणे |
|---|---|
| Shared values चुकीच्या मिळतात | Race condition किंवा safe publication नसणे |
| Threads अडकतात | Deadlock, lock contention किंवा notification missing |
| Requests slow होतात | Pool exhaustion किंवा downstream bottleneck |
| Memory वाढते | Unbounded queue किंवा retain झालेले ThreadLocal context |
| CPU usage जास्त | Busy waiting, जास्त काम किंवा contention |
| Failures दिसत नाहीत | Futures किंवा exception handling ignore केले |
| Virtual-thread throughput कमी | लागू JDK मध्ये pinning किंवा scarce resource वर contention |

### 21.2 Thread dumps

Thread dump म्हणजे त्या क्षणी threads कुठल्या method/stack मध्ये आहेत आणि कोणत्या lock/waiting state मध्ये आहेत याचा snapshot. `jps -l` process ID शोधण्यासाठी; `jstack PID` किंवा `jcmd PID Thread.print -l` dump घेण्यासाठी. Virtual threads असलेल्या modern JDK साठी योग्य dump command वापरा. एका dump मधून timing समस्या नेहमी समजेलच असे नाही; अंतराने अनेक snapshots घ्या.

ज्या Java process वर diagnostic access करण्याची परवानगी आहे, त्यासाठी full JDK ची commands वापरा:

```bash
jps -l
jstack <PID>
jcmd <PID> Thread.print -l

# Modern JDK: virtual-thread-aware thread dump.
jcmd <PID> Thread.dump_to_file -format=json threads.json
```

### 21.3 Programmatic deadlock detection

ThreadMXBean वापरून platform threads ची live count, peak count आणि काही deadlocks programmatically शोधता येतात. Result null आला म्हणजे सर्व प्रकारची concurrency problems नाहीत असा निष्कर्ष काढू नये. Virtual threads साठी traditional ThreadMXBean मध्ये मर्यादा आहेत.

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

### 21.4 Java Flight Recorder

Java Flight Recorder (JFR) हे execution दरम्यान relevant runtime events record करणारे tool आहे. JDK Mission Control मधून recording पाहून CPU usage, blocking, lock contention, GC आणि applicable virtual-thread events चा अभ्यास करता येतो. यामुळे कुठल्या भागात खरा bottleneck आहे ते निवडण्यास मदत होते.

```bash
jcmd <PID> JFR.start name=threading duration=60s filename=threading.jfr
```

JFR ची recording JDK Mission Control मध्ये उघडून monitor contention, parking, CPU activity, GC आणि virtual-thread events तपासा.

### 21.5 Testing and performance discipline

Concurrency test एकदा pass झाला म्हणजे code नेहमी correct असे नाही, कारण thread scheduling बदलू शकते. Latch/barrier वापरून expected interleaving तयार करा. Repeated tests, cancellation/failure cases, JMH microbenchmarks, JCStress आणि realistic load testing वापरा. Performance optimization करण्याआधी throughput, latency आणि memory measure करा.

- Sleep वर अवलंबून न राहता CountDownLatch किंवा barrier ने test interleaving तयार करा.
- Concurrency tests वारंवार चालवा आणि failure, interruption व shutdown cases सुद्धा तपासा.
- Concurrency आणि memory-ordering experiments साठी OpenJDK JCStress वापरा.
- JVM microbenchmark साठी JMH मध्ये योग्य warmup आणि measurements वापरा.
- संपूर्ण system चा throughput, tail latency आणि overload behavior तपासण्यासाठी load tests करा.
- Active workers, pending tasks, rejection counts, task age, resource usage आणि errors monitor करा.
- Shared state, lock duration आणि unnecessary context propagation कमी ठेवा.
- CPU-heavy आणि blocking I/O काम वेगळे ठेवा. Lock धरून synchronous callbacks करू नका.
- Bounded admission, timeouts आणि executor lifetime चा स्पष्ट owner ठेवा.

---

## 22. Complete project: concurrent order processing

आता आतापर्यंतचे concepts एकत्र वापरू. एक product 10 units stock मध्ये आहे, पण 15 independent orders एकाच वेळी येतात. एकूण 10 पेक्षा जास्त orders successful होता कामा नयेत. Payment service एकावेळी दोन calls स्वीकारेल अशी simulated limit आहे.

### 22.1 Requirements

आपण order process करणारे स्वतंत्र tasks executor मध्ये submit करू. प्रत्येक task ने stock reserve करणे atomic असले पाहिजे. Availability 1 असताना दोघांनी simultaneously reserve केले तरी फक्त एक CAS successful होईल. Semaphore payment access limit करेल. Payment fail/interrupted झाल्यास या simulation मध्ये stock restore करतो. Future प्रत्येक order चा outcome देतो आणि LongAdder success/failure metrics जमा करतो.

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

Code वाचण्याचा सोपा sequence:

1. **Order / OrderResult:** input आणि result immutable records.
2. **InventoryService:** ConcurrentHashMap मधून product चा counter शोधतो. AtomicInteger च्या compareAndSet loop ने available stock ची check आणि update safe करते.
3. **PaymentService:** Semaphore(2) ने एकावेळी दोन tasks आत येऊ देता येतात. finally मध्ये permit release.
4. **OrderService:** stock reserve झाला नाही तर failure. Reserve झाला तर payment simulation. Failure/interruption असल्यास reservation compensate करतो.
5. **main:** bounded ThreadPoolExecutor → 15 Callable tasks submit → प्रत्येक Future.get() ने result → summary → shutdown.

Normal successful payment simulation मध्ये 10 successful, 5 failed आणि remaining stock 0 असे येईल. कोणते order IDs successful ठरतील ते scheduling वर अवलंबून आहे. हा learning project आहे; real multi-JVM application मध्ये database transactions आणि real payment साठी idempotency/reconciliation आवश्यक आहे.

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

**Compile आणि run करण्यासाठी:**

```bash
javac OrderProcessingApp.java
java OrderProcessingApp
```

**Simulated payments successful असताना expected final summary:**

```text
Successful: 10
Failed: 5
Stock remaining: 0
```

| Requirement | कोणते mechanism वापरले? |
|---|---|
| Concurrent product शोधण्यासाठी | ConcurrentHashMap |
| Stock negative होऊ नये म्हणून | AtomicInteger compareAndSet |
| Simultaneous payments limit करण्यासाठी | Semaphore |
| Platform workers आणि waiting tasks limit करण्यासाठी | ThreadPoolExecutor |
| Task result मिळवण्यासाठी | Callable आणि Future |
| Concurrent success/failure counts साठी | LongAdder |
| Cleanup साठी | finally आणि shutdown |

**Production मध्ये महत्त्वाचे:** एका JVM मधील atomic stock हा distributed inventory चा पर्याय नाही. अनेक instances असल्यास database transaction किंवा distributed consistency आवश्यक आहे. Real payment चा timeout किंवा interruption म्हणजे payment fail झाला हे निश्चित होत नाही; idempotency, reconciliation आणि compensation आवश्यक आहेत. Admission control, deadlines, outstanding futures ची cancellation आणि monitoring सुद्धा design करा.

---

## 23. Java version history

Java threading जुनी feature असली तरी त्यावर अनेक नव्या APIs आल्या आहेत. Java 5 ने Executor Framework आणि concurrency utilities दिल्या; Java 8 ने CompletableFuture आणि parallel streams; Java 21 ने virtual threads final केले; Java 24 ने monitor-related pinning सुधारले; Java 25 ने ScopedValue final केले. खाली version-wise reference आहे. Code copy करताना तुमच्या JDK मध्ये संबंधित method उपलब्ध आहे का ते तपासा.

| Java version | महत्त्वाचे threading / concurrency बदल |
|---|---|
| Java 1.0 | Thread, Runnable, synchronized, volatile, wait/notify या मूलभूत सुविधा |
| Java 1.2 | ThreadLocal ने per-thread value ठेवण्याची सुविधा |
| Java 5 | सुधारित JMM; executors, Future, Callable, locks, atomic classes, concurrent collections आणि synchronizers |
| Java 6 | ConcurrentSkipListMap आणि ConcurrentSkipListSet उपलब्ध |
| Java 7 | Fork/Join, Phaser आणि ThreadLocalRandom आले |
| Java 8 | CompletableFuture, parallel streams, StampedLock, LongAdder, work-stealing pool |
| Java 9 | Flow, VarHandle, Thread.onSpinWait, CompletableFuture मध्ये timeout सुविधा |
| Java 10–18 | Concurrency आणि runtime मध्ये incremental improvements |
| Java 19 | Virtual threads preview; structured concurrency incubator; Future inspection; ExecutorService AutoCloseable |
| Java 20 | Virtual threads दुसरे preview; scoped values incubator |
| Java 21 | Virtual threads finalized; structured concurrency व scoped values preview |
| Java 22–23 | Structured concurrency आणि scoped values चे पुढील previews |
| Java 24 | JEP 491: synchronization-related virtual-thread pinning मध्ये सुधारणा |
| Java 25 | ScopedValue finalized; structured concurrency fifth preview |

या table मध्ये Java 25 पर्यंतचे प्रमुख milestones आहेत; प्रत्येक minor release मधील सुधारणा समाविष्ट केलेली नाही.

---

## 24. Advanced: VarHandle and Flow

Advanced concurrency libraries मध्ये memory ordering वर fine-grained control किंवा reactive streams सारखी वेगळी coordination models आवश्यक असू शकतात. Ordinary business code साठी यापूर्वी शिकलेल्या high-level utilities अनेकदा पुरेशा असतात. VarHandle आणि Flow हे पुढील पातळीचे concepts आहेत.

### 24.1 VarHandle (Java 9+)

VarHandle म्हणजे एखाद्या field किंवा array element वर वेगवेगळ्या access modes ने operation करण्याचा typed low-level handle. Plain, acquire, release, volatile आणि CAS सारखी semantics निवडता येतात. उदाहरणात MethodHandles.lookup() ने value field साठी handle मिळवला आणि getAndAdd() atomic increment करते.

ही powerful API आहे; पण चुकीच्या memory mode ने correctness बिघडू शकते. साध्या counter साठी AtomicInteger अधिक readable आहे.

VarHandle मध्ये plain, opaque, acquire, release, volatile आणि atomic read-modify-write असे modes आहेत. योग्य ordering semantics आवश्यक असतील तेव्हाच low-level access वापरा.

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

### 24.2 Flow API (Java 9+)

Flow म्हणजे publisher आणि subscriber मध्ये data पाठवताना subscriber किती items handle करू शकतो हे demand ने सांगणे. Publisher data produce करतो; Subscriber `request(1)` ने एक item मागतो, onNext ने item घेतो, नंतर पुढील मागतो. याला demand-based backpressure म्हणतात.

SubmissionPublisher हा concrete implementation आहे. onComplete/onError हे asynchronous signals असू शकतात; example मधील latch subscriber completion पर्यंत main ला wait करतो. हा model thread creation पेक्षा stream coordination आणि demand साठी आहे.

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

Flow च्या मुख्य interfaces: Flow.Publisher, Subscriber, Subscription आणि Processor. Publisher ने subscriber च्या Subscription.request(n) मधून सांगितलेल्या demand चे protocol follow करावे.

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

कोणती class वापरायची हे प्रश्नावर ठरवा, API च्या popular नावावर नाही. Shared single counter साठी atomic variable, compound business rule साठी lock/transaction, producer-consumer साठी BlockingQueue, multiple API tasks साठी executor किंवा CompletableFuture, I/O-heavy concurrency साठी virtual threads, आणि external resource limit साठी Semaphore.

खाली decision diagram आणि reference table आहेत. उदाहरणार्थ 100 database tasks virtual threads वर असल्या तरी 20 connections असतील तर concurrency limit database capacity नुसार ठरवावी.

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

| काय problem सोडवायचा आहे? | कोणता mechanism निवडावा? |
|---|---|
| Related mutable fields एकत्र protect करणे | synchronized किंवा ReentrantLock |
| स्वतंत्र status flag publish करणे | volatile किंवा AtomicBoolean |
| Exact atomic counter update करणे | AtomicInteger किंवा AtomicLong |
| High-contention metrics जमा करणे | LongAdder |
| Concurrent map वापरणे | ConcurrentHashMap |
| Producer-consumer coordination | BlockingQueue |
| Platform workers मर्यादित ठेवणे | ThreadPoolExecutor |
| Async results transform किंवा combine करणे | CompletableFuture |
| Recursive CPU work | ForkJoinPool |
| Simultaneous resource access limit करणे | Semaphore |
| Task/event count पूर्ण होईपर्यंत wait | CountDownLatch |
| Repeated multi-stage synchronization | CyclicBarrier किंवा Phaser |
| खूप blocking I/O tasks execute करणे | Virtual threads (Java 21+) |
| Recurring किंवा delayed काम | ScheduledExecutorService |
| ठरावीक scope मध्ये request context | ScopedValue (Java 25+) |

---

## 26. Interview questions and answers

Interview मध्ये definitions पाठ करण्यापेक्षा कारण, example आणि limitation सांगा. उदा. volatile म्हणजे visibility; पण count++ atomic बनत नाही. synchronized म्हणजे same monitor वर mutual exclusion; वेगवेगळे locks घेतल्यास एकच shared invariant सुरक्षित होत नाही. Future timeout म्हणजे task cancel असेही नाही.

खाली interview मधील महत्त्वाचे प्रश्न आणि त्यांची थोडक्यात उत्तरे दिली आहेत. उत्तर समजून घेतल्यावर स्वतःच्या शब्दांत English मध्ये सांगण्याचा सराव करा.

| प्रश्न | उत्तर |
|---|---|
| Concurrency आणि parallelism मध्ये फरक काय? | Concurrency: अनेक tasks ची progress एकाच काळात. Parallelism: tasks खरोखर एकाच वेळी execute. |
| start() आणि run() मध्ये फरक काय? | start() नवीन execution सुरू करते; सामान्य platform thread चा run() direct call केल्यास calling thread वरच code चालतो. |
| Terminated thread पुन्हा start करता येतो का? | नाही. नवीन Thread object बनवा किंवा काम executor ला पुन्हा द्या. |
| count++ thread-safe का नाही? | Read, add, write या steps मध्ये दुसरा thread update करू शकतो; म्हणून lost update. |
| volatile ने atomic increment मिळतो का? | नाही. Volatile visibility/ordering देते आणि independent accesses atomic असतात; compound increment atomic नाही. |
| Monitor owner त्याच monitor ला पुन्हा acquire करू शकतो का? | हो. त्याच thread ला स्वतःचा monitor पुन्हा घेता येतो. |
| Static आणि instance synchronized मध्ये फरक काय? | Instance synchronized म्हणजे object monitor; static synchronized म्हणजे Class object monitor. |
| sleep() lock release करते का? | नाही. sleep करणारा thread त्याचा lock ठेवतो. |
| wait() Object class मध्ये का आहे? | wait हा त्या object च्या monitor आणि wait set शी संबंधित आहे. |
| notify() lock release करते का? | नाही. notify करणारा thread lock सोडेपर्यंत जागा झालेला waiter पुढे जाऊ शकत नाही. |
| wait() भोवती while loop का वापरतात? | Wakeup झाल्यावर actual condition बदललेली असू शकते; while ने पुन्हा check. |
| ReentrantLock कधी वापरायचा? | Timeout, interruption, fairness किंवा multiple conditions हव्या असतील तर. |
| Deadlock म्हणजे काय? | Threads एकमेकांच्या resource ची circular wait करत असल्यामुळे progress बंद. |
| Starvation म्हणजे काय? | एखाद्या thread ला आवश्यक resource वारंवार मिळत नाही. |
| Livelock म्हणजे काय? | Threads active आहेत पण त्यांची कामे पुढे जात नाहीत. |
| CAS कसे काम करते? | Expected value अजून current असेल तरच atomic update; अन्यथा update fail. |
| ConcurrentHashMap का वापरायचा? | Concurrent reads/updates आणि putIfAbsent/merge सारखे atomic per-key operations मिळतात. |
| ConcurrentHashMap मधील mutable objects automatically thread-safe होतात का? | नाही. Map मधील mutable values वेगळ्या protect कराव्या लागतात. |
| Thread pool queue full झाल्यास काय होते? | Queue full असल्यास pool साधारण max worker count पर्यंत वाढतो; नंतर rejection handler. |
| execute() आणि submit() मध्ये फरक काय? | submit ने Future मिळते व task failure retrieve करता येते; execute ला returned Future नाही. |
| Future.get() block होतो का? | हो. Result तयार नसेल तर caller wait करतो. |
| thenApply() आणि thenCompose() मध्ये फरक काय? | thenApply value transform करते; thenCompose dependent future flatten करते. |
| allOf() आणि anyOf() मध्ये फरक काय? | allOf सर्व complete झाल्यावर; anyOf पहिल्या completion वर (failure सुद्धा). |
| CountDownLatch आणि CyclicBarrier मध्ये फरक काय? | Latch एकदाच countdown; barrier group ला पुन्हा पुन्हा एका checkpoint वर synchronize करते. |
| Happens-before म्हणजे काय? | JMM मधील required visibility आणि ordering relation. |
| Thread safely कसा stop करायचा? | जबरदस्ती stop नको; interrupt किंवा cooperative cancellation वापरा. |
| CompletableFuture.cancel(true) underlying computation interrupt करतेच का? | नाही. CompletableFuture cancelled होतो; underlying work interrupt होईलच असे नाही. |
| ThreadLocal मुळे memory retention कसे होते? | Pool worker जिवंत असल्याने जुने per-thread values retain होऊ शकतात; remove वापरा. |
| Virtual threads कशासाठी उपयोगी आहेत? | खूप blocking I/O tasks कमी carrier resources वर concurrent manage करण्यासाठी. |
| Virtual threads ने CPU operations faster होतात का? | नाही. CPU cores आणि processing capacity तसेच राहतात. |
| Java 24 मध्ये virtual threads संदर्भात काय बदलला? | Java 24 मध्ये synchronization-related प्रमुख carrier pinning limitation काढली. |

### Quick self-test

प्रत्येक प्रश्नाचे उत्तर आधी notebook मध्ये स्वतः लिहा; नंतर खाली answers उघडून check करा.

1. नवीन thread सुरू करण्यासाठी कोणती method वापरतात?
2. Wait करताना target object चा monitor कोणती operation release करते?
3. Thread-safe integer increment कसा कराल?
4. प्रत्येक task साठी virtual thread कोणता executor तयार करतो?
5. Permits वापरून concurrent access कोणती utility limit करते?
6. Nested CompletableFuture flatten करण्यासाठी कोणती method वापरतात?
7. Lock successful acquire झाल्यावर lock.unlock() कुठे लिहायचे?
8. कोणता metric counter contention कमी करू शकतो, पण त्याचा sum atomic snapshot नाही?
9. Virtual threads CPU-heavy कामासाठी की अनेक blocking I/O tasks साठी जास्त उपयुक्त आहेत?
10. कोणत्या Java version मध्ये virtual threads final झाले?

<details>
<summary>Answers</summary>

1. start().
2. Object.wait().
3. AtomicInteger.incrementAndGet() किंवा योग्य lock.
4. Executors.newVirtualThreadPerTaskExecutor().
5. Semaphore.
6. thenCompose().
7. finally block मध्ये.
8. LongAdder.
9. अनेक blocking I/O tasks साठी.
10. Java 21.

</details>

---

## 27. Exercises and study plan

फक्त वाचल्याने concurrency पूर्ण समजत नाही. छोटे examples स्वतः run करा, output order बदलतो का ते पाहा. Unsafe counter चा result योग्य आला तरी race condition शक्य का आहे हे explain करा. नंतर प्रत्येक problem साठी synchronized, atomic classes, queue किंवा executor यापैकी योग्य approach निवडा.

14 दिवसांचा plan हा suggestion आहे; difficult topics साठी अतिरिक्त वेळ घेऊ शकता. प्रत्येक दिवशी एक diagram समजून घ्या, एक runnable example execute करा आणि interview मध्ये concept स्वतःच्या शब्दांत explain करा.

### Practice exercises

प्रत्येक exercise साठी एक स्वतंत्र Java class बनवा. सुरुवातीला expected output लिहा, नंतर actual output आणि possible race conditions तपासा.

- [ ] Even आणि odd numbers print करणारे दोन threads बनवा; योग्य order मध्ये output येण्यासाठी coordinate करा.
- [ ] start() आणि run() मधला फरक runnable example ने दाखवा.
- [ ] Explicit coordination वापरून thread lifecycle states observe करा.
- [ ] Shared counter मध्ये race दाखवा; synchronized, ReentrantLock आणि AtomicInteger वापरून fix करा.
- [ ] wait/notifyAll वापरून producer-consumer बनवा; नंतर BlockingQueue ने तोच problem सोडवा.
- [ ] स्वतंत्र test program मध्ये deadlock दाखवा आणि lock ordering ने तो prevent करा.
- [ ] ReadWriteLock वापरून read-heavy thread-safe cache बनवा.
- [ ] Custom ThreadFactory आणि rejection handler सोबत bounded executor बनवा.
- [ ] ExecutorCompletionService वापरून completion order मध्ये results मिळवा.
- [ ] CompletableFuture वापरून 3 independent simulated API calls करा व results combine करा.
- [ ] Semaphore ने concurrent access मर्यादित केलेला virtual thread executor बनवा.
- [ ] त्याच workload वर sequential, platform pool आणि virtual-thread execution मोजून तुलना करा.
- [ ] JFR आणि thread dumps ने monitor contention diagnose करा.
- [ ] दोन Condition objects वापरून bounded buffer तयार करा.
- [ ] Order processing project मध्ये deadlines, cancellation आणि failure tests जोडा.

### 14-day plan

दररोज 30–60 मिनिटे concept व diagram, 60 मिनिटे Java code practice आणि 15 मिनिटे revision असा flexible sequence ठेवू शकता.

| दिवस | शिकण्याचा topic |
|---|---|
| 1 | Process, thread, concurrency आणि thread creation |
| 2 | Lifecycle, Thread methods, priority आणि daemon status |
| 3 | Synchronization आणि race conditions |
| 4 | Threads मधील communication |
| 5 | Liveness problems आणि JMM |
| 6 | Locks आणि synchronizers |
| 7 | Atomic operations आणि CAS |
| 8 | Concurrent collections |
| 9 | Executors आणि thread-pool design |
| 10 | Callable आणि Future |
| 11 | CompletableFuture |
| 12 | Fork/Join, parallel streams आणि context propagation |
| 13 | Virtual threads, interruption आणि cancellation |
| 14 | Debugging, performance आणि complete project |

---

## 28. Official references

हे official Java docs advanced topics ची exact behavior, signatures आणि version requirements तपासण्यासाठी वापरा. Marathi-English explanations concept समजण्यासाठी आहेत; concurrency correctness साठी API contract आणि Java Memory Model हे authoritative technical references आहेत.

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

