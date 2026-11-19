Below is **one mega Java multithreading example** using most important methods:

```java
class SharedPrinter {
    private boolean isDataAvailable = false;

    public synchronized void produce() {
        try {
            System.out.println(Thread.currentThread().getName() + " entered produce()");

            while (isDataAvailable) {
                wait(); // releases lock and waits
            }

            System.out.println("Producer produced data");
            isDataAvailable = true;

            notify(); // wakes one waiting thread

        } catch (InterruptedException e) {
            System.out.println("Producer interrupted");
        }
    }

    public synchronized void consume() {
        try {
            System.out.println(Thread.currentThread().getName() + " entered consume()");

            while (!isDataAvailable) {
                wait(); // waits until producer produces
            }

            System.out.println("Consumer consumed data");
            isDataAvailable = false;

            notify(); // wakes producer

        } catch (InterruptedException e) {
            System.out.println("Consumer interrupted");
        }
    }
}

class Producer extends Thread {
    private SharedPrinter printer;

    Producer(SharedPrinter printer) {
        super("Producer-Thread"); // set thread name
        this.printer = printer;
    }

    public void run() {
        for (int i = 1; i <= 3; i++) {
            printer.produce();

            try {
                Thread.sleep(1000); // pauses current thread
            } catch (InterruptedException e) {
                System.out.println(getName() + " interrupted during sleep");
            }
        }
    }
}

class Consumer implements Runnable {
    private SharedPrinter printer;

    Consumer(SharedPrinter printer) {
        this.printer = printer;
    }

    public void run() {
        Thread.currentThread().setName("Consumer-Thread");

        for (int i = 1; i <= 3; i++) {
            printer.consume();

            Thread.yield(); // gives chance to other threads
        }
    }
}

public class MultiThreadingMegaExample {
    public static void main(String[] args) throws InterruptedException {

        SharedPrinter printer = new SharedPrinter();

        Producer producer = new Producer(printer); // using Thread class

        Thread consumer = new Thread(new Consumer(printer)); // using Runnable

        System.out.println("Producer name: " + producer.getName());
        System.out.println("Consumer alive before start: " + consumer.isAlive());

        producer.setPriority(Thread.MAX_PRIORITY);
        consumer.setPriority(Thread.MIN_PRIORITY);

        System.out.println("Producer priority: " + producer.getPriority());
        System.out.println("Consumer priority: " + consumer.getPriority());

        producer.start(); // starts new thread, calls run()
        consumer.start();

        System.out.println("Consumer alive after start: " + consumer.isAlive());

        producer.join(); // main waits for producer to finish
        consumer.join(); // main waits for consumer to finish

        System.out.println("Producer state: " + producer.getState());
        System.out.println("Consumer state: " + consumer.getState());

        System.out.println("Main thread finished");
    }
}
```

## Mega Diagram

```text
┌─────────────────────────────────────────────────────────────────────┐
│                         MAIN THREAD                                  │
└─────────────────────────────────────────────────────────────────────┘
        │
        │ creates object
        ▼
┌──────────────────────────────┐
│ SharedPrinter Object          │
│------------------------------│
│ boolean isDataAvailable       │
│ synchronized produce()        │
│ synchronized consume()        │
└──────────────────────────────┘
        │
        ├──────────────────────────────────────┐
        │                                      │
        ▼                                      ▼
┌──────────────────────┐              ┌──────────────────────┐
│ Producer Thread       │              │ Consumer Thread       │
│ extends Thread        │              │ implements Runnable   │
└──────────────────────┘              └──────────────────────┘
        │                                      │
        │ start()                              │ start()
        ▼                                      ▼
      run()                                  run()
        │                                      │
        ▼                                      ▼
┌──────────────────────┐              ┌──────────────────────┐
│ produce()             │              │ consume()             │
│ synchronized method    │              │ synchronized method    │
└──────────────────────┘              └──────────────────────┘
        │                                      │
        │ lock acquired                        │ waits for lock
        ▼                                      ▼
┌─────────────────────────────────────────────────────────────────────┐
│                       LOCK ON SharedPrinter                         │
│                                                                     │
│ Only one thread can enter synchronized method at a time              │
└─────────────────────────────────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────────────────────────────┐
│ wait()    → thread releases lock and goes to waiting state           │
│ notify()  → wakes one waiting thread                                │
│ sleep()   → pauses thread but does not release lock                  │
│ yield()   → gives chance to another thread                          │
│ join()    → main waits until producer/consumer finish                │
└─────────────────────────────────────────────────────────────────────┘
```

## Methods Used

| Method            | Used In                   | Meaning                            |
| ----------------- | ------------------------- | ---------------------------------- |
| `start()`         | `producer.start()`        | Starts a new thread                |
| `run()`           | Producer / Consumer       | Code executed by thread            |
| `sleep()`         | Producer                  | Pauses current thread              |
| `join()`          | Main thread               | Waits for another thread to finish |
| `wait()`          | `produce()` / `consume()` | Thread waits and releases lock     |
| `notify()`        | `produce()` / `consume()` | Wakes one waiting thread           |
| `synchronized`    | Shared methods            | Allows only one thread at a time   |
| `currentThread()` | Producer / Consumer       | Gets currently running thread      |
| `getName()`       | Main / Producer           | Returns thread name                |
| `setName()`       | Consumer                  | Sets thread name                   |
| `isAlive()`       | Main                      | Checks if thread is running        |
| `setPriority()`   | Main                      | Sets thread priority               |
| `getPriority()`   | Main                      | Gets thread priority               |
| `yield()`         | Consumer                  | Gives other threads a chance       |
| `getState()`      | Main                      | Gets thread state                  |

## Flow Explanation

```text
Step 1:
main thread creates Producer and Consumer threads.

Step 2:
main calls start().
Never call run() directly for multithreading.

Step 3:
Producer enters synchronized produce().
It locks SharedPrinter object.

Step 4:
Producer produces data.
Then calls notify().

Step 5:
Consumer enters synchronized consume().
It consumes data.
Then calls notify().

Step 6:
If producer tries to produce again before consumer consumes,
producer calls wait().

Step 7:
If consumer tries to consume before data is produced,
consumer calls wait().

Step 8:
main thread calls join().
So main waits until both threads complete.

Step 9:
After both finish, main prints TERMINATED state.
```

## Important Concept

```text
start()  → creates new thread
run()    → contains thread logic
sleep()  → pause but lock not released
wait()   → pause and lock released
notify() → wake waiting thread
join()   → wait for thread completion
```

Most important difference:

```text
sleep() does NOT release lock
wait() releases lock
```

Final output order may change because thread scheduling is controlled by JVM and OS.
