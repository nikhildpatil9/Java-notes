No problem. Let’s restart **ThreadPool + ExecutorService** in very simple way.

# 1. First Problem: Creating Thread Again and Again

Bad approach:

```java
public class BadThreadExample {

    public static void main(String[] args) {

        // Creating new thread for task 1
        Thread t1 = new Thread(() -> {
            System.out.println("Task 1 running");
        });

        // Creating new thread for task 2
        Thread t2 = new Thread(() -> {
            System.out.println("Task 2 running");
        });

        // Starting thread 1
        t1.start();

        // Starting thread 2
        t2.start();
    }
}
```

Problem:

```text
For every task:
create thread → start thread → finish thread → destroy thread
```

This is expensive because each thread needs memory, stack, CPU scheduling, etc. The PPT also says threads are expensive and ThreadPool was created to solve this problem. 

---

# 2. What is Thread Pool?

Thread Pool means:

```text
Create limited threads once.
Reuse same threads for many tasks.
```

Diagram:

```text
Tasks Coming
   |
   v
+------------------+
|   Task Queue     |
+------------------+
   |
   v
+------------------+
|  Thread Pool     |
|                  |
|  Thread-1        |
|  Thread-2        |
|  Thread-3        |
+------------------+
```

Meaning:

```text
Task comes → goes into queue
Available thread picks task
Task finishes
Same thread picks next task
```

---

# 3. Simple ExecutorService Example

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class ExecutorSimpleExample {

    public static void main(String[] args) {

        // Create a thread pool with 3 threads
        ExecutorService executorService =
                Executors.newFixedThreadPool(3);

        // Submit task 1 to thread pool
        executorService.execute(() -> {
            System.out.println("Task 1 running by: "
                    + Thread.currentThread().getName());
        });

        // Submit task 2 to thread pool
        executorService.execute(() -> {
            System.out.println("Task 2 running by: "
                    + Thread.currentThread().getName());
        });

        // Submit task 3 to thread pool
        executorService.execute(() -> {
            System.out.println("Task 3 running by: "
                    + Thread.currentThread().getName());
        });

        // Submit task 4 to thread pool
        executorService.execute(() -> {
            System.out.println("Task 4 running by: "
                    + Thread.currentThread().getName());
        });

        // Shutdown means:
        // do not accept new tasks,
        // but complete already submitted tasks
        executorService.shutdown();
    }
}
```

Possible output:

```text
Task 1 running by: pool-1-thread-1
Task 2 running by: pool-1-thread-2
Task 3 running by: pool-1-thread-3
Task 4 running by: pool-1-thread-1
```

Notice:

```text
Only 3 threads were created.
But 4 tasks completed.
```

Because threads are reused.

---

# 4. execute() vs submit()

## execute()

Use when task does not return result.

```java
executorService.execute(() -> {
    System.out.println("Send email");
});
```

Meaning:

```text
Do this work.
I do not need any answer/result back.
```

---

## submit()

Use when task returns result.

```java
import java.util.concurrent.*;

public class SubmitExample {

    public static void main(String[] args) throws Exception {

        // Create thread pool with 2 threads
        ExecutorService executorService =
                Executors.newFixedThreadPool(2);

        // submit() accepts task and returns Future
        Future<String> future = executorService.submit(() -> {

            // This code runs in background thread
            Thread.sleep(2000);

            // Callable can return value
            return "Product data loaded";
        });

        // Main thread continues here
        System.out.println("Doing other work...");

        // get() waits until result is ready
        String result = future.get();

        // Print final result
        System.out.println(result);

        // Stop executor service
        executorService.shutdown();
    }
}
```

Important line:

```java
String result = future.get();
```

This blocks.

Meaning:

```text
Main thread waits here until background task finishes.
```

---

# 5. Future Simple Meaning

Future means:

```text
I do not have result now.
But I will get it in future.
```

Diagram:

```text
submit task
   |
   v
Future object returned immediately
   |
   v
Task runs in background
   |
   v
future.get() gives result later
```

---

# 6. Real Example: Product Service

Imagine product page needs:

```text
1. Product info
2. Product reviews
```

Without ExecutorService:

```text
Get product info → 2 sec
Get reviews      → 2 sec

Total = 4 sec
```

With ExecutorService:

```java
import java.util.concurrent.*;

public class ProductServiceExample {

    public static void main(String[] args) throws Exception {

        // Create thread pool with 2 threads
        ExecutorService executorService =
                Executors.newFixedThreadPool(2);

        // Task 1: get product info in background
        Future<String> productInfoFuture =
                executorService.submit(() -> {

                    // Simulate slow API call
                    Thread.sleep(2000);

                    // Return product info
                    return "iPhone 15, Black, 128GB";
                });

        // Task 2: get product reviews in background
        Future<String> reviewFuture =
                executorService.submit(() -> {

                    // Simulate slow API call
                    Thread.sleep(2000);

                    // Return reviews
                    return "Rating: 4.5, Reviews: 1200";
                });

        // Wait for product info result
        String productInfo = productInfoFuture.get();

        // Wait for review result
        String review = reviewFuture.get();

        // Combine both results
        String finalProduct =
                productInfo + " | " + review;

        // Print final response
        System.out.println(finalProduct);

        // Shutdown thread pool
        executorService.shutdown();
    }
}
```

Execution diagram:

```text
Thread-1 → Product Info → 2 sec
Thread-2 → Reviews      → 2 sec

Total ≈ 2 sec
```

Better than 4 seconds.

---

# 7. Main Limitation

ExecutorService improves performance, but `Future.get()` blocks.

```java
String productInfo = productInfoFuture.get();
String review = reviewFuture.get();
```

Meaning:

```text
Wait for product info.
Wait for review.
Then continue.
```

This is why Java 8 introduced:

```text
CompletableFuture
```

because it can combine results without writing blocking-style code.

---

# Final Simple Summary

```text
Thread:
Worker

Thread Pool:
Group of reusable workers

ExecutorService:
Manager that gives tasks to workers

execute():
Run task, no result needed

submit():
Run task, result needed

Future:
Result that will be available later

future.get():
Wait and collect result

shutdown():
Stop accepting new tasks
```

Next we can do **one practical mega example of ExecutorService** with `Runnable`, `Callable`, `Future`, `submit`, `execute`, `shutdown`, and `awaitTermination`.
# Runnable vs Callable (Deep Comparison)

Think of both as **"work/tasks that can be executed by a Thread or ExecutorService."**

---

# Real Life Analogy

Suppose your manager gives you a task.

## Runnable

```text
Manager:
Send an email to customer.
```

After sending:

```text
No result expected.
```

Just do the work.

---

## Callable

```text
Manager:
Calculate total sales for today.
```

After calculation:

```text
Need result back.
```

Example:

```text
Today's Sales = ₹50,000
```

---

# Interface Definitions

## Runnable

```java
@FunctionalInterface
public interface Runnable {

    void run();
}
```

Characteristics:

```text
Returns Nothing
Cannot Return Value
Cannot Throw Checked Exception
```

---

## Callable

```java
@FunctionalInterface
public interface Callable<V> {

    V call() throws Exception;
}
```

Characteristics:

```text
Returns Value
Can Return Any Object
Can Throw Checked Exception
```

---

# Complete Difference Table

| Feature             | Runnable            | Callable                   |
| ------------------- | ------------------- | -------------------------- |
| Introduced          | Java 1              | Java 5                     |
| Package             | java.lang           | java.util.concurrent       |
| Method              | run()               | call()                     |
| Return Type         | void                | Generic Type T             |
| Return Value        | No                  | Yes                        |
| Checked Exception   | Not Allowed         | Allowed                    |
| Used With execute() | Yes                 | No                         |
| Used With submit()  | Yes                 | Yes                        |
| Future Returned     | No                  | Yes                        |
| Best For            | Fire & Forget Tasks | Tasks That Produce Results |

---

# Runnable Example

## Requirement

```text
Send Email
```

No result needed.

---

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class RunnableExample {

    public static void main(String[] args) {

        // Create thread pool with 2 threads
        ExecutorService executor =
                Executors.newFixedThreadPool(2);

        // Runnable task
        Runnable emailTask = () -> {

            // Current thread executing task
            String threadName =
                    Thread.currentThread().getName();

            System.out.println(
                    "Sending email using : "
                            + threadName);

        };

        // Execute task
        executor.execute(emailTask);

        // Shutdown pool
        executor.shutdown();
    }
}
```

Output:

```text
Sending email using : pool-1-thread-1
```

---

# What Happens Internally?

Diagram:

```text
Runnable Task
      |
      v

ExecutorService
      |
      v

Thread Pool
      |
      v

Thread Executes run()
      |
      v

Task Finished
```

No result returned.

---

# Callable Example

## Requirement

```text
Calculate Total Salary
```

Need result.

---

```java
import java.util.concurrent.*;

public class CallableExample {

    public static void main(String[] args)
            throws Exception {

        // Create thread pool
        ExecutorService executor =
                Executors.newFixedThreadPool(2);

        // Callable task
        Callable<Integer> salaryTask = () -> {

            // Simulate calculation
            Thread.sleep(2000);

            // Return result
            return 50000;
        };

        // Submit task
        Future<Integer> future =
                executor.submit(salaryTask);

        System.out.println(
                "Calculation started..."
        );

        // Wait and get result
        Integer result = future.get();

        System.out.println(
                "Salary : " + result
        );

        executor.shutdown();
    }
}
```

Output:

```text
Calculation started...

Salary : 50000
```

---

# Internal Flow of Callable

Diagram:

```text
Callable
   |
   v

ExecutorService

   |
   v

Thread Pool

   |
   v

call()

   |
   v

Result Produced

   |
   v

Future

   |
   v

future.get()
```

---

# Runnable with submit()

Many developers don't know this.

Runnable can also be submitted.

```java
Runnable task = () -> {
    System.out.println("Hello");
};

Future<?> future =
        executor.submit(task);
```

Return:

```text
Future<?> 
```

But result is:

```java
future.get();
```

returns:

```text
null
```

Because Runnable doesn't produce a value.

---

# Runnable vs Callable Memory Trick

```text
Runnable
=
Run some work
No answer needed

Callable
=
Call and give answer back
```

---

# Real Production Examples

## Runnable

Good For:

```text
Send Email
Write Log
Send Notification
Clear Cache
Upload File
```

Example:

```java
executor.execute(
    () -> sendEmail()
);
```

No result required.

---

## Callable

Good For:

```text
Database Query
REST API Call
Price Calculation
Report Generation
User Details Retrieval
```

Example:

```java
Future<User> userFuture =
        executor.submit(
            () -> getUser()
        );
```

Need result.

---

# Interview Question

### Why does Callable return Future?

Because:

```text
Task runs asynchronously.
```

Result isn't available immediately.

So Java gives:

```text
Future
```

which represents:

```text
Result available later.
```

Diagram:

```text
Submit Callable

      |
      v

Future

      |
Task Running

      |
Result Ready

      |
future.get()
```

---

# Mega Comparison Diagram

```text
RUNNABLE
=================================================

Runnable Task

       |
       v

run()

       |
       v

No Result

       |
       v

Finished



CALLABLE
=================================================

Callable Task

       |
       v

call()

       |
       v

Produces Result

       |
       v

Future

       |
       v

future.get()

       |
       v

Result
```

---

## Summary

```text
Runnable
---------
Method : run()
Return : void
Exception : No checked exception
Use : execute()
Purpose : Fire and Forget

Callable
---------
Method : call()
Return : T
Exception : Can throw checked exception
Use : submit()
Purpose : Produce Result

Future
---------
Holds result of Callable
future.get() waits for result
```

Now you are ready for the next PPT topic:

**Fork/Join Framework (Java 7)** — the foundation of Parallel Streams and Data Parallelism. This is where Java starts using the Divide-and-Conquer algorithm to fully utilize multiple CPU cores. 

## Fork/Join Framework — Interview Format

Based on the PPT: Fork/Join was introduced in **Java 7**, designed for **Data Parallelism**, using **divide and conquer**, `ForkJoinPool`, `RecursiveTask`, `RecursiveAction`, and **work stealing**. 

---

## Q1. What is Fork/Join Framework?

**Answer:**

Fork/Join Framework is used to split one big task into small subtasks, execute them in parallel, and join results.

```text
Big Task
   |
 fork
   |
Small Tasks
   |
execute in parallel
   |
 join
   |
Final Result
```

---

## Q2. Where is it used?

**Answer:**

Use it when:

```text
One big data task can be divided into smaller independent parts.
```

Examples:

```text
Sum of large array
Image processing
Large report generation
Parallel Stream internal working
```

---

## Q3. Difference between ExecutorService and ForkJoinPool?

| Point            | ExecutorService     | ForkJoinPool                    |
| ---------------- | ------------------- | ------------------------------- |
| Java Version     | Java 5              | Java 7                          |
| Best For         | Separate tasks      | One big splittable task         |
| Parallelism Type | Task parallelism    | Data parallelism                |
| Work stealing    | No                  | Yes                             |
| Task Classes     | Runnable / Callable | RecursiveTask / RecursiveAction |

---

## Q4. RecursiveTask vs RecursiveAction

| Type               | Returns Value? | Example                |
| ------------------ | -------------- | ---------------------- |
| `RecursiveTask<T>` | Yes            | Sum, count, max        |
| `RecursiveAction`  | No             | Print, update, convert |

---

# Implementation Example: Sum from 1 to 8

Expected result:

```text
1 + 2 + 3 + 4 + 5 + 6 + 7 + 8 = 36
```

## Diagram

```text
                 [1,2,3,4,5,6,7,8]
                           |
                         fork
              ---------------------------
              |                         |
          [1,2,3,4]                [5,6,7,8]
              |                         |
            fork                      fork
        -----------              -----------
        |         |              |         |
      [1,2]     [3,4]          [5,6]     [7,8]
        |         |              |         |
        3         7              11        15
        \         /              \         /
          join=10                  join=26
                  \              /
                    final join=36
```

---

## Code with Comments

```java
import java.util.concurrent.ForkJoinPool;
import java.util.concurrent.RecursiveTask;

// RecursiveTask<Integer> because this task returns Integer result
class SumTask extends RecursiveTask<Integer> {

    private final int[] numbers;
    private final int start;
    private final int end;

    // If range size is small, calculate directly
    private static final int THRESHOLD = 2;

    public SumTask(int[] numbers, int start, int end) {
        this.numbers = numbers; // original array
        this.start = start;     // starting index
        this.end = end;         // ending index
    }

    @Override
    protected Integer compute() {

        // If task is small enough, do normal calculation
        if (end - start <= THRESHOLD) {

            int sum = 0;

            // Calculate sum from start index to end index
            for (int i = start; i < end; i++) {
                sum += numbers[i];
            }

            // Return partial result
            return sum;
        }

        // Find middle index to split task
        int mid = (start + end) / 2;

        // Left subtask: first half
        SumTask leftTask =
                new SumTask(numbers, start, mid);

        // Right subtask: second half
        SumTask rightTask =
                new SumTask(numbers, mid, end);

        // fork() means run left task asynchronously
        leftTask.fork();

        // compute right task directly in current thread
        int rightResult = rightTask.compute();

        // join() waits for left task result
        int leftResult = leftTask.join();

        // Combine both results
        return leftResult + rightResult;
    }
}

public class ForkJoinExample {

    public static void main(String[] args) {

        int[] numbers = {1,2,3,4,5,6,7,8};

        // ForkJoinPool manages worker threads
        ForkJoinPool pool = new ForkJoinPool();

        // Main task covering full array
        SumTask task =
                new SumTask(numbers, 0, numbers.length);

        // invoke() starts task and returns final result
        int result = pool.invoke(task);

        System.out.println("Sum = " + result);
    }
}
```

Output:

```text
Sum = 36
```

---

## Q5. What is Work Stealing?

**Answer:**

In ForkJoinPool, each worker thread has its own task queue. If one worker becomes free, it can steal tasks from another busy worker.

```text
Worker-1 Queue: [T1][T2][T3]
Worker-2 Queue: []
Worker-3 Queue: [T4]

Worker-2 steals T3 from Worker-1
```

Purpose:

```text
Keep all CPU cores busy.
```

---

## Final Interview Answer

```text
Fork/Join Framework is Java 7 framework for data parallelism.
It splits a big task into smaller subtasks using fork(),
executes them using ForkJoinPool, and combines results using join().
RecursiveTask returns a result, RecursiveAction does not.
It uses work stealing to improve CPU utilization.
Parallel Streams internally use ForkJoinPool.
```
# Concept 6: Streams API & Parallel Streams (Java 8)

This is the most important topic after Fork/Join because:

```text
parallelStream()
       ↓
ForkJoinPool
       ↓
Fork/Join Framework
```

PPT spends a large portion on Parallel Streams because they make Data Parallelism very easy. 

---

# Interview Question 1

## What is Stream API?

Introduced in:

```text
Java 8
```

Definition:

```text
A Stream is a pipeline used to process data
from collections in a functional style.
```

Without Stream:

```java
List<String> result = new ArrayList<>();

for(String name : names){
    result.add(name.toUpperCase());
}
```

With Stream:

```java
List<String> result =
        names.stream()
             .map(String::toUpperCase)
             .toList();
```

Benefits:

```text
Less Code
Functional Style
Readable
Supports Parallelism
```

---

# Stream Pipeline

Every Stream has:

```text
Source
↓
Intermediate Operations
↓
Terminal Operation
```

Diagram:

```text
List
 ↓
stream()
 ↓
map()
 ↓
filter()
 ↓
collect()
```

---

# Example

```java
List<String> names =
        List.of("Bob","Jamie","Jill");
```

Pipeline:

```java
List<String> result =
        names.stream()

        // Intermediate operation
        .map(String::toUpperCase)

        // Intermediate operation
        .filter(name -> name.length() > 3)

        // Terminal operation
        .toList();
```

Output:

```text
[JAMIE, JILL]
```

---

# Interview Question 2

## What are Intermediate Operations?

Characteristics:

```text
Return another Stream
Lazy
Do not execute immediately
```

Examples:

```java
map()
filter()
sorted()
distinct()
limit()
skip()
peek()
```

Example:

```java
names.stream()
     .map(String::toUpperCase);
```

Still not executed.

---

# Interview Question 3

## What are Terminal Operations?

Characteristics:

```text
Trigger execution
Produce final result
```

Examples:

```java
collect()
reduce()
count()
forEach()
toList()
findFirst()
findAny()
```

Example:

```java
.toList()
```

Now execution starts.

---

# Interview Question 4

## What is Parallel Stream?

Normal Stream:

```java
stream()
```

Single thread.

Parallel Stream:

```java
parallelStream()
```

Multiple threads.

---

# Sequential Stream Example

```java
List<String> result =
        names.stream()

        .map(String::toUpperCase)

        .toList();
```

Execution:

```text
Thread-1

Bob
 ↓
Jamie
 ↓
Jill
 ↓
Rick
```

One by one.

---

# Parallel Stream Example

```java
List<String> result =
        names.parallelStream()

        .map(String::toUpperCase)

        .toList();
```

Execution:

```text
Core1 -> Bob

Core2 -> Jamie

Core3 -> Jill

Core4 -> Rick
```

Parallel processing.

---

# How Parallel Stream Works Internally?

PPT explains three phases. 

```text
1. Split
2. Execute
3. Combine
```

---

## Step 1: Split

Input:

```text
[1,2,3,4,5,6,7,8]
```

Split:

```text
[1,2,3,4]

[5,6,7,8]
```

Done by:

```text
Spliterator
```

---

## Step 2: Execute

ForkJoinPool executes chunks.

```text
Core1 -> First Chunk

Core2 -> Second Chunk
```

---

## Step 3: Combine

Results merged.

```text
Partial Result 1

Partial Result 2

↓

Final Result
```

---

# Complete Diagram

```text
Original List

[1,2,3,4,5,6,7,8]

           |
         Split

   ----------------

[1,2,3,4]

[5,6,7,8]

   |             |

Execute      Execute

   |             |

Result1      Result2

      \      /

       Combine

          |

     Final Result
```

---

# Practical Example

Multiply numbers by 2.

```java
List<Integer> result =

        List.of(1,2,3,4,5,6,7,8)

        .parallelStream()

        // Process each element independently
        .map(num -> num * 2)

        .toList();
```

Output:

```text
[2,4,6,8,10,12,14,16]
```

---

# Interview Question 5

## Does parallelStream() create one thread per element?

Answer:

❌ No

Many developers think:

```text
100 elements
=
100 threads
```

Wrong.

Actual flow:

```text
Split Data
↓
Create Chunks
↓
ForkJoinPool Workers Process Chunks
```

---

# Interview Question 6

## Which Pool is used by Parallel Streams?

Answer:

```text
Common ForkJoinPool
```

Diagram:

```text
parallelStream()

       ↓

Common ForkJoinPool

       ↓

Worker Threads

       ↓

Parallel Execution
```

---

# Interview Question 7

## When should we use Parallel Streams?

Use when:

```text
Large Dataset
CPU Intensive Work
Independent Operations
Multiple CPU Cores
```

Examples:

```java
Image Processing
Report Generation
Big Calculations
Data Analytics
```

---

# Interview Question 8

## When should we NOT use Parallel Streams?

PPT specifically mentions: 

### Small Collections

```java
List.of(1,2,3)
```

Overhead is higher than benefit.

---

### iterate()

```java
Stream.iterate(...)
```

Hard to split efficiently.

---

### limit()

```java
limit()
```

Poor parallel performance.

---

### Heavy Boxing/Unboxing

```java
Integer i = 10;
```

Extra conversion overhead.

---

# Interview Question 9

## Is Parallel Stream always faster?

Answer:

❌ No

Because Java performs:

```text
Splitting
Scheduling
Thread Switching
Combining
```

For small datasets:

```text
Overhead > Benefit
```

Sequential Stream may be faster.

---

# Interview Question 10

## stream() vs parallelStream()

| Feature      | stream()   | parallelStream() |
| ------------ | ---------- | ---------------- |
| Execution    | Sequential | Parallel         |
| Threads      | One        | Multiple         |
| ForkJoinPool | No         | Yes              |
| Small Data   | Better     | Worse            |
| Large Data   | Slower     | Faster           |
| Complexity   | Low        | Higher           |

---

# Real Production Example

Imagine:

```text
1 Million Transactions
```

Need:

```text
Calculate Tax
```

Sequential:

```java
transactions.stream()
            .map(this::calculateTax)
            .toList();
```

One CPU core.

---

Parallel:

```java
transactions.parallelStream()
            .map(this::calculateTax)
            .toList();
```

Multiple CPU cores.

Huge performance improvement.

---

# Interview Summary

```text
Stream
=
Sequential Data Processing

Parallel Stream
=
Parallel Data Processing

Uses:
ForkJoinPool

Internal Steps:
1. Split
2. Execute
3. Combine

Benefits:
Easy Parallelism

Avoid:
Small Collections
iterate()
limit()
Heavy Boxing/Unboxing

Not Always Faster
Benchmark First
```

### Next PPT Concept:

**Spliterator + sequential() vs parallel() + Ordering in Parallel Streams** (very important interview topics because they explain how splitting and ordering actually work behind Parallel Streams). 
# Concept 7: Spliterator + sequential() vs parallel() + Ordering

This topic explains **how Parallel Stream actually splits data internally**. The PPT specifically discusses Spliterator and sequential()/parallel() behavior. 

---

# Interview Question 1

## What is Spliterator?

Definition:

```text
Spliterator = Split + Iterator
```

Normal Iterator:

```java
Iterator<String> iterator =
        names.iterator();
```

Works:

```text
One element at a time
```

---

Spliterator:

```java
Spliterator<String> spliterator =
        names.spliterator();
```

Works:

```text
Can split collection into smaller parts
for parallel processing.
```

---

# Why Spliterator?

Without splitting:

```text
[1,2,3,4,5,6,7,8]

Single Thread
```

With Spliterator:

```text
[1,2,3,4]
[5,6,7,8]
```

Now ForkJoinPool can process both chunks simultaneously.

---

# Internal Parallel Stream Flow

```text
parallelStream()

      ↓

Spliterator

      ↓

Split Data

      ↓

ForkJoinPool

      ↓

Parallel Execution

      ↓

Combine Results
```

---

# Diagram

```text
ArrayList

[1,2,3,4,5,6,7,8]

          |
          |

     Spliterator

          |

 ------------------

[1,2,3,4]

[5,6,7,8]

          |

     ForkJoinPool

          |

Parallel Execution
```

---

# Interview Question 2

## Does every Collection have same Spliterator?

❌ No

Each collection has its own implementation.

Examples:

```text
ArrayList       -> ArrayListSpliterator
HashSet         -> HashSetSpliterator
TreeSet         -> TreeSetSpliterator
LinkedList      -> LinkedListSpliterator
```

PPT mentions performance depends on Spliterator implementation. 

---

# Interview Question 3

## Why is ArrayList faster than LinkedList in Parallel Streams?

### ArrayList

Internal structure:

```text
[0][1][2][3][4][5]
```

Array.

Easy splitting:

```text
First Half
Second Half
```

Diagram:

```text
ArrayList

[1,2,3,4,5,6,7,8]

      ↓

[1,2,3,4]
[5,6,7,8]
```

Fast.

---

### LinkedList

Internal structure:

```text
1 -> 2 -> 3 -> 4 -> 5
```

To reach middle:

```text
Must traverse nodes
```

Diagram:

```text
1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 7 -> 8

Need traversal to find middle
```

Slower splitting.

---

# Interview Question 4

## What does parallel() do?

```java
stream().parallel()
```

Converts stream pipeline into parallel mode.

Example:

```java
List<String> result =
        names.stream()

             // Convert entire pipeline
             // into parallel execution
             .parallel()

             .map(String::toUpperCase)

             .toList();
```

---

# Interview Question 5

## What does sequential() do?

Forces stream pipeline back to sequential mode.

Example:

```java
List<String> result =
        names.parallelStream()

             // Disable parallel execution
             .sequential()

             .map(String::toUpperCase)

             .toList();
```

Now only one thread executes.

---

# Important Rule

Both affect the entire pipeline.

Example:

```java
names.parallelStream()
     .map(...)
     .filter(...)
     .sequential()
     .toList();
```

Final execution:

```text
Sequential
```

because last setting wins.

---

# Example

```java
List<Integer> result =

        List.of(1,2,3,4,5)

        .stream()

        .parallel()

        .map(num -> num * 2)

        .toList();
```

Execution:

```text
Parallel
```

---

Now:

```java
List<Integer> result =

        List.of(1,2,3,4,5)

        .parallelStream()

        .sequential()

        .map(num -> num * 2)

        .toList();
```

Execution:

```text
Sequential
```

---

# Interview Question 6

## Why use sequential()?

Mostly for benchmarking.

Example:

```java
long start = System.currentTimeMillis();

list.parallelStream()
    .map(this::process)
    .toList();

long end = System.currentTimeMillis();
```

Compare with:

```java
list.stream()
    .map(this::process)
    .toList();
```

Measure:

```text
Sequential vs Parallel Performance
```

---

# Interview Question 7

## Does Parallel Stream preserve order?

Answer:

```text
Depends on Collection
```

PPT explicitly discusses this. 

---

# Ordered Collection Example

```java
List<String> names =
        List.of("Bob","Jamie","Jill","Rick");
```

ArrayList is ordered.

Output:

```text
BOB
JAMIE
JILL
RICK
```

Order preserved.

---

# Diagram

```text
Input

Bob
Jamie
Jill
Rick

Parallel Processing

Thread1 -> Bob
Thread2 -> Jamie
Thread3 -> Jill
Thread4 -> Rick

Combine

BOB
JAMIE
JILL
RICK
```

---

# Unordered Collection Example

```java
Set<String> names =
        Set.of("Bob","Jamie","Jill","Rick");
```

Output may be:

```text
JILL
BOB
RICK
JAMIE
```

or

```text
BOB
RICK
JAMIE
JILL
```

No guarantee.

---

# Why?

Depends on:

```text
Collection Type
+
Spliterator Implementation
```

Exactly as mentioned in PPT. 

---

# Interview Question 8

## How to preserve order in Parallel Stream?

Use:

```java
forEachOrdered()
```

Example:

```java
List.of("Bob","Jamie","Jill","Rick")

    .parallelStream()

    .map(String::toUpperCase)

    .forEachOrdered(System.out::println);
```

Output always:

```text
BOB
JAMIE
JILL
RICK
```

---

# Interview Question 9

## Does preserving order impact performance?

✅ Yes

Because Java must coordinate results.

```text
More synchronization
More coordination
Less parallel benefit
```

---

# Interview Summary

```text
Spliterator
=
Splits data for Parallel Streams

ArrayList
=
Best splitting performance

LinkedList
=
Poor splitting performance

parallel()
=
Enable parallel execution

sequential()
=
Enable sequential execution

Last call wins

Ordering depends on:
1. Collection Type
2. Spliterator

Ordered Collection:
ArrayList

Unordered Collection:
HashSet

forEachOrdered()
=
Preserve order in parallel stream
```

### Next PPT Concept:

**Collect() vs Reduce()** — one of the most important Stream interview topics, including mutable reduction, immutable reduction, identity value, associative operations, and how reduce() works internally with Parallel Streams. 

# Concept 8: collect() vs reduce()

This is one of the most important Stream and Parallel Stream interview topics. The PPT covers both in detail because **collect()** and **reduce()** are used in the **combine phase** of Parallel Streams. 

---

# Interview Question 1

## What is collect()?

Definition:

```text
collect() is a terminal operation
used to collect stream elements
into a mutable result container.
```

Examples:

```java
collect(Collectors.toList())

collect(Collectors.toSet())

collect(Collectors.toMap())
```

---

# Example 1 : collect()

Input:

```java
List<String> names =
        List.of("Bob","Jamie","Jill");
```

Need:

```text
[BOB,JAMIE,JILL]
```

Implementation:

```java
List<String> result =

        names.stream()

             // Convert each name to uppercase
             .map(String::toUpperCase)

             // Collect into List
             .collect(Collectors.toList());

System.out.println(result);
```

Output:

```text
[BOB, JAMIE, JILL]
```

---

# How collect() Works?

Diagram:

```text
Bob
 ↓
BOB

Jamie
 ↓
JAMIE

Jill
 ↓
JILL

      ↓

Collect Into List

      ↓

[BOB,JAMIE,JILL]
```

---

# Interview Question 2

## What is reduce()?

Definition:

```text
reduce() combines all elements
into a single value.
```

Examples:

```text
Sum
Average
Maximum
Minimum
Multiplication
```

---

# Example 2 : Sum Using reduce()

Input:

```java
List<Integer> numbers =
        List.of(1,2,3,4);
```

Implementation:

```java
Integer sum =

        numbers.stream()

               // Identity = 0
               .reduce(
                       0,
                       (x,y) -> x+y
               );

System.out.println(sum);
```

Output:

```text
10
```

---

# How reduce() Works?

Diagram:

```text
Identity = 0

0 + 1 = 1

1 + 2 = 3

3 + 3 = 6

6 + 4 = 10

Result = 10
```

---

# Understanding Identity (Very Important)

PPT specifically discusses identity. 

Identity means:

```text
A value that doesn't change result.
```

---

## Addition Identity

```text
0
```

Because:

```text
0 + 5 = 5

0 + 100 = 100
```

---

## Multiplication Identity

```text
1
```

Because:

```text
1 * 5 = 5

1 * 100 = 100
```

---

# Example : Product of Numbers

```java
Integer product =

        List.of(1,2,3,4)

            .stream()

            // Identity = 1
            .reduce(
                    1,
                    (x,y)->x*y
            );

System.out.println(product);
```

Output:

```text
24
```

Calculation:

```text
1 * 1 = 1

1 * 2 = 2

2 * 3 = 6

6 * 4 = 24
```

---

# collect() vs reduce()

| Feature           | collect()               | reduce()             |
| ----------------- | ----------------------- | -------------------- |
| Purpose           | Build Collection/Object | Produce Single Value |
| Result            | Mutable                 | Immutable            |
| Output            | List, Set, Map          | Sum, Max, Min        |
| Parallel Friendly | Yes                     | Yes                  |
| Common Use        | toList(), toSet()       | Sum, Count, Product  |

---

# Real Project Example

Suppose:

```java
List<Order> orders;
```

Need:

```text
List of order IDs
```

Use:

```java
List<Long> ids =

        orders.stream()

              .map(Order::getId)

              .collect(Collectors.toList());
```

collect() because:

```text
Need Collection
```

---

Need:

```text
Total Order Amount
```

Use:

```java
Double total =

        orders.stream()

              .map(Order::getAmount)

              .reduce(
                      0.0,
                      Double::sum
              );
```

reduce() because:

```text
Need Single Value
```

---

# Parallel Stream + reduce()

This is the most important part from PPT.

Input:

```java
List.of(1,2,3,4,5,6,7,8)
```

Need:

```text
36
```

---

## Step 1 : Split

```text
[1,2,3,4]

[5,6,7,8]
```

---

## Step 2 : Reduce Independently

Chunk 1:

```text
0+1+2+3+4

=
10
```

Chunk 2:

```text
0+5+6+7+8

=
26
```

---

## Step 3 : Combine

```text
10 + 26

=
36
```

---

# Diagram

```text
[1,2,3,4,5,6,7,8]

          Split

----------------------

[1,2,3,4]

[5,6,7,8]

     ↓

Reduce

10

26

     ↓

Combine

36
```

Exactly the process shown in PPT. 

---

# Interview Question 3

## Why does reduce() work well with Parallel Streams?

Because operations are:

```text
Associative
```

---

# Associative Operations

Good:

```text
Addition

(a+b)+c

=

a+(b+c)
```

Example:

```text
(1+2)+3 = 6

1+(2+3) = 6
```

---

Good:

```text
Multiplication
```

---

Bad:

```text
Subtraction
```

Example:

```text
(10-5)-2 = 3

10-(5-2) = 7
```

Different results.

Not associative.

---

# Interview Question 4

## Why is collect() preferred for List creation?

Bad:

```java
stream.reduce(...)
```

to create List.

Because:

```text
Many object creations
Poor performance
```

Good:

```java
collect(Collectors.toList())
```

Optimized.

---

# Interview Summary

```text
collect()
---------
Used to create Collection/Object

Examples:
toList()
toSet()
toMap()

reduce()
---------
Used to create single value

Examples:
Sum
Product
Max
Min

Identity
---------
Addition -> 0
Multiplication -> 1

Parallel Stream
---------
Split
Reduce Partial Results
Combine Results

Best For reduce()
---------
Associative Operations
```

### Next PPT Concept:

**Common ForkJoinPool + Parallel Stream Performance + Boxing/Unboxing Issues + When Parallel Streams Become Slow**. This section explains why parallelStream() is not always faster and is very important for real-world interviews and performance tuning. 
# Concept 9: Common ForkJoinPool & Parallel Stream Performance

This is one of the most important real-world topics because many developers think:

```java
parallelStream()
```

means:

```text
Always Faster
```

❌ Wrong.

The PPT specifically explains when Parallel Streams help and when they hurt performance. 

---

# Interview Question 1

## Which Thread Pool is used by parallelStream()?

Answer:

```text
Common ForkJoinPool
```

Internal Flow:

```text
parallelStream()
       |
       v
Common ForkJoinPool
       |
       v
Worker Threads
       |
       v
Parallel Execution
```

---

# Diagram

```text
Common ForkJoinPool

+--------------------+
| Worker Thread-1    |
| Worker Thread-2    |
| Worker Thread-3    |
| Worker Thread-4    |
+--------------------+

        ↑
        |

parallelStream()
```

---

# Interview Question 2

## How many threads does Common ForkJoinPool create?

Default:

```java
Runtime.getRuntime()
       .availableProcessors()
```

Suppose machine has:

```text
8 CPU Cores
```

Pool size:

```text
7 Worker Threads
```

(Java keeps one thread for caller/main thread)

---

# Check Parallelism

```java
import java.util.concurrent.ForkJoinPool;

public class Demo {

    public static void main(String[] args) {

        System.out.println(
            ForkJoinPool
                .getCommonPoolParallelism()
        );
    }
}
```

Output:

```text
7
```

(on 8-core machine)

---

# Interview Question 3

## How can we see threads being used?

Example:

```java
List.of("Bob","Jamie","Jill","Rick")

    .parallelStream()

    .map(name -> {

        // Print thread name
        System.out.println(
                Thread.currentThread().getName()
        );

        return name.toUpperCase();
    })

    .toList();
```

Possible Output:

```text
ForkJoinPool.commonPool-worker-1

ForkJoinPool.commonPool-worker-2

ForkJoinPool.commonPool-worker-3

main
```

Notice:

```text
Multiple Threads
```

---

# Interview Question 4

## Why isn't parallelStream() always faster?

Because Java performs extra work.

For Sequential Stream:

```text
Process Data
```

For Parallel Stream:

```text
Split Data
Create Tasks
Schedule Threads
Context Switching
Combine Results
```

Extra overhead.

---

# Example

Small Data:

```java
List.of(1,2,3,4,5)
```

Sequential:

```java
stream()
```

Parallel:

```java
parallelStream()
```

Result:

```text
Sequential often faster
```

because splitting cost is bigger than actual work.

---

# Practical Example

Bad Candidate:

```java
List.of(1,2,3,4,5)

    .parallelStream()

    .map(x -> x * 2)

    .toList();
```

Reason:

```text
Very Small Dataset
Very Small Computation
```

Parallel overhead > benefit.

---

# Good Candidate

```java
1 Crore Records

Heavy Tax Calculation

Complex Computation
```

Example:

```java
transactions.parallelStream()
            .map(this::calculateTax)
            .toList();
```

Now parallelism helps.

---

# Interview Question 5

## What is Boxing and Unboxing?

PPT specifically mentions this performance issue. 

---

## Boxing

Primitive → Wrapper

```java
int number = 10;

Integer value = number;
```

Internally:

```text
10
↓
Integer(10)
```

---

## Unboxing

Wrapper → Primitive

```java
Integer value = 10;

int num = value;
```

Internally:

```text
Integer(10)
↓
10
```

---

# Why is it expensive?

Example:

```java
List<Integer> numbers =
        IntStream.rangeClosed(1,10000000)
                 .boxed()
                 .toList();
```

Each element:

```text
int
↓
Integer Object
```

Millions of objects created.

Extra:

```text
Memory
Garbage Collection
CPU Usage
```

---

# Better Alternative

Use Primitive Streams.

```java
IntStream.rangeClosed(1,10000000)
         .parallel()
         .sum();
```

Benefits:

```text
No Boxing
Less Memory
Faster
```

---

# Interview Question 6

## Why are Primitive Streams faster?

Bad:

```java
Stream<Integer>
```

Good:

```java
IntStream
LongStream
DoubleStream
```

Reason:

```text
No Wrapper Objects
No Boxing
No Unboxing
```

---

# Example

Bad:

```java
Integer sum =

    numbers.parallelStream()

           .reduce(0,Integer::sum);
```

Good:

```java
int sum =

    IntStream.rangeClosed(1,1000000)

             .parallel()

             .sum();
```

---

# Interview Question 7

## Why does limit() perform poorly?

Example:

```java
Stream.iterate(1,n -> n+1)

      .parallel()

      .limit(10)

      .toList();
```

Problem:

```text
Need to maintain order
Need coordination
Poor splitting
```

---

# Interview Question 8

## Why does iterate() perform poorly?

Example:

```java
Stream.iterate(
        1,
        n -> n+1
)
```

Unlike ArrayList:

```text
No random access
Cannot split efficiently
```

So parallel performance suffers.

---

# Interview Question 9

## When should Parallel Streams be used?

### Good Cases

```text
Large Dataset
CPU Intensive Tasks
Independent Operations
Multi-Core Machine
```

Examples:

```java
Image Processing
Tax Calculation
Report Generation
Analytics
Encryption
```

---

# Interview Question 10

## When should Parallel Streams NOT be used?

### Avoid For

```text
Small Dataset
Simple Computation
Heavy Boxing/Unboxing
iterate()
limit()
I/O Calls
Database Calls
REST Calls
```

---

# Important Real World Interview Question

## Should I use parallelStream() for Database Calls?

Example:

```java
orders.parallelStream()
      .map(order ->
          database.getOrder(order.getId())
      )
      .toList();
```

Answer:

❌ No

Reason:

```text
Parallel Stream is for CPU work.

Database Calls are I/O work.
```

Use:

```text
CompletableFuture
```

which is the next topic in the PPT.

---

# Performance Decision Diagram

```text
Need Parallel Stream?

            |
            |
            v

Is Dataset Large?

      No ----------> Use stream()

      Yes
       |
       v

CPU Intensive?

      No ----------> Use CompletableFuture

      Yes
       |
       v

Independent Tasks?

      No ----------> Use stream()

      Yes
       |
       v

Use parallelStream()
```

---

# Interview Summary

```text
parallelStream()
        ↓
Common ForkJoinPool

Not Always Faster

Good For:
---------
Large Dataset
CPU Intensive Work

Avoid For:
----------
Small Dataset
iterate()
limit()
DB Calls
REST Calls

Performance Killers:
--------------------
Boxing
Unboxing
Object Creation

Use Primitive Streams:
----------------------
IntStream
LongStream
DoubleStream
```

### Next PPT Concept:

**CompletableFuture (Java 8)** — why Future API was limited, asynchronous programming, `supplyAsync()`, `runAsync()`, `thenApply()`, `thenAccept()`, `thenCombine()`, `thenCompose()`, exception handling, and real microservice examples. This is the biggest section of the PPT. 
s