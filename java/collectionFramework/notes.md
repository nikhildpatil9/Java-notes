![Arrays vs Collections Diagram](images/array-vs-collection.png)

# ☕ JAVA COLLECTION INTERFACE — MEGA README DIAGRAM

# Java Collection Interface — MEGA DIAGRAM

```text
╔══════════════════════════════════════════════════════════════════════════════════════════════════════╗
║                         JAVA COLLECTION INTERFACE — MEGA DIAGRAM                                   ║
╚══════════════════════════════════════════════════════════════════════════════════════════════════════╝


                                           JAVA COLLECTION FRAMEWORK
                                           ─────────────────────────

                                      java.lang.Iterable (I) [1.5V]
                                      ─────────────────────────────
                                      Purpose:
                                      → Enables object traversal
                                      → Introduced for Enhanced For-Loop
                                      → Parent of Collection interface

                                      Main Methods:
                                      → iterator()
                                      → forEach() [1.8V]
                                      → spliterator() [1.8V]

                                                    │
                                                    │ extends
                                                    ▼

╔══════════════════════════════════════════════════════════════════════════════════════════════════════╗
║                                  java.util.Collection (I) [1.2V]                                     ║
╠══════════════════════════════════════════════════════════════════════════════════════════════════════╣
║ PURPOSE                                                                                              ║
║ → Represents a group of individual objects as a single entity                                        ║
║ → Root interface of Collection Framework                                                             ║
║ → Provides common standard methods for all collections                                               ║
║ → Removes need for different APIs for different data structures                                      ║
║                                                                                                      ║
║ IMPORTANT FACTS                                                                                      ║
║ → NO concrete class directly implements Collection interface                                         ║
║ → Child interfaces implement actual behavior                                                         ║
║ → Supports Generic Type Safety [1.5V]                                                                ║
║ → Supports Enhanced For-Loop via Iterable                                                            ║
║ → Supports Stream API [1.8V]                                                                         ║
╚══════════════════════════════════════════════════════════════════════════════════════════════════════╝
                                                │
                                                |
                         ┌──────────────────────┬──────────────────────┬─
                         │                      │                      │
                         ▼                      ▼                      ▼

╔══════════════════════╗ ╔══════════════════════╗ ╔══════════════════════╗
║      List (I)        ║ ║       Set (I)        ║ ║      Queue (I)       ║
║       [1.2V]         ║ ║       [1.2V]         ║ ║       [1.5V]         ║
╠══════════════════════╣ ╠══════════════════════╣ ╠══════════════════════╣
║ Ordered Collection   ║ ║ Unique Elements      ║ ║ Processing Queue     ║
║ Insertion Order YES  ║ ║ No Duplicates        ║ ║ FIFO Processing      ║
║ Duplicates Allowed   ║ ║ Some Preserve Order  ║ ║ Priority Support     ║
║ Index Based Access   ║ ║ No Index Access      ║ ║ Queue Operations     ║
║ Null Allowed Mostly  ║ ║ Depends on Impl      ║ ║ Null Usually No      ║
╚══════════════════════╝ ╚══════════════════════╝ ╚══════════════════════╝


```


```text
┌──────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                 JAVA 8 FEATURES [1.8V]                                              │
├──────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ stream()                                                                                             │
│ → Functional processing                                                                              │
│ → Filter, Map, Reduce operations                                                                     │
│                                                                                                      │
│ parallelStream()                                                                                     │
│ → Multi-threaded processing                                                                          │
│ → Uses ForkJoinPool internally                                                                       │
│                                                                                                      │
│ removeIf(Predicate p)                                                                                │
│ → Conditional deletion                                                                               │
│ → Lambda support                                                                                     │
└──────────────────────────────────────────────────────────────────────────────────────────────────────┘



══════════════════════════════════════════════════════════════════════════════════════════════════════════
                             FEATURES SUPPORTED / NOT SUPPORTED
══════════════════════════════════════════════════════════════════════════════════════════════════════════

┌─────────────────────────────────────┬────────────────────────────────────────────────────────────────┐
│ SUPPORTED                           │ EXPLANATION                                                    │
├─────────────────────────────────────┼────────────────────────────────────────────────────────────────┤
│ Dynamic Data Storage                │ Collections grow automatically                                │
│ Generic Type Safety [1.5V]          │ Prevents ClassCastException                                   │
│ Enhanced For-Loop [1.5V]            │ Easy traversal                                                │
│ Stream API [1.8V]                   │ Functional programming                                        │
│ Bulk Operations                     │ addAll(), removeAll(), retainAll()                            │
│ Iterator Based Traversal            │ Universal iteration                                           │
└─────────────────────────────────────┴────────────────────────────────────────────────────────────────┘


┌─────────────────────────────────────┬────────────────────────────────────────────────────────────────┐
│ NOT SUPPORTED                       │ REASON                                                         │
├─────────────────────────────────────┼────────────────────────────────────────────────────────────────┤
│ get(index)                          │ Index belongs to List only                                    │
│ set(index, value)                   │ Collection has no positional concept                          │
│ Sorting Directly                    │ Depends on implementation                                     │
│ Key-Value Storage                   │ Map is separate hierarchy                                     │
│ Primitive Storage                   │ Only Objects allowed                                          │
└─────────────────────────────────────┴────────────────────────────────────────────────────────────────┘



══════════════════════════════════════════════════════════════════════════════════════════════════════════
                                     VERSION EVOLUTION
══════════════════════════════════════════════════════════════════════════════════════════════════════════

┌────────────┬─────────────────────────────────────────────────────────────────────────────────────────┐
│ JAVA 1.2   │ Collection Framework Introduced                                                        │
│            │ → Collection Interface                                                                 │
│            │ → List, Set, Map                                                                       │
│            │ → Iterator                                                                             │
├────────────┼─────────────────────────────────────────────────────────────────────────────────────────┤
│ JAVA 1.5   │ Generics + Enhanced For Loop                                                           │
│            │ → Collection<E>                                                                        │
│            │ → Type Safety                                                                          │
│            │ → Iterable Interface                                                                   │
├────────────┼─────────────────────────────────────────────────────────────────────────────────────────┤
│ JAVA 1.8   │ Functional Programming Enhancements                                                    │
│            │ → Stream API                                                                           │
│            │ → removeIf()                                                                           │
│            │ → forEach()                                                                            │
│            │ → parallelStream()                                                                     │
│            │ → spliterator()                                                                        │
├────────────┼─────────────────────────────────────────────────────────────────────────────────────────┤
│ JAVA 9+    │ Immutable Factory Methods                                                              │
│            │ → List.of()                                                                            │
│            │ → Set.of()                                                                             │
│            │ → Map.of()                                                                             │
└────────────┴─────────────────────────────────────────────────────────────────────────────────────────┘



══════════════════════════════════════════════════════════════════════════════════════════════════════════
                                 COLLECTION vs COLLECTIONS
══════════════════════════════════════════════════════════════════════════════════════════════════════════

┌────────────────────────────┬─────────────────────────────────────────────────────────────────────────┐
│ Collection                 │ Collections                                                            │
├────────────────────────────┼─────────────────────────────────────────────────────────────────────────┤
│ Interface                  │ Utility Class                                                          │
│ Root hierarchy             │ Helper methods                                                         │
│ Stores objects             │ Performs operations                                                    │
│ Example: List, Set         │ Example: sort(), reverse(), shuffle()                                 │
│ Object representation      │ Algorithm utility                                                      │
└────────────────────────────┴─────────────────────────────────────────────────────────────────────────┘



══════════════════════════════════════════════════════════════════════════════════════════════════════════
                                      IMPORTANT INTERVIEW POINTS
══════════════════════════════════════════════════════════════════════════════════════════════════════════

✔ Collection is ROOT interface of Collection Framework

✔ Collection extends Iterable

✔ Map is NOT child of Collection

✔ No concrete class directly implements Collection

✔ Collection supports generic programming [1.5V]

✔ Collection supports functional programming [1.8V]

✔ Collection does NOT support index-based operations

✔ Child interfaces:
   → List
   → Set
   → Queue

✔ Collection works only with Objects (Wrapper classes for primitives)

✔ Iterator is universal cursor for Collection traversal

```

```text
┌────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                  JAVA LIST FRAMEWORK COMPLETE MEGA HIERARCHY                                              │
└────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘



                                                      java.lang.Object
                                                               │
                                                               ▼
                                                        Iterable (I)
                                                         JDK 1.5
                                                               │
Methods:
--------------------------------------------------------------------------------------------------------------------
Iterator<T> iterator()                      → Returns iterator object
void forEach(Consumer action)              → Iterates all elements
Spliterator<T> spliterator()               → Creates spliterator for parallel traversal
--------------------------------------------------------------------------------------------------------------------
                                                               │
                                                               ▼
                                                       Collection (I)
                                                          JDK 1.2
                                                               │
Methods:
--------------------------------------------------------------------------------------------------------------------
boolean add(E e)                           → Adds element
boolean remove(Object o)                   → Removes object
boolean contains(Object o)                 → Checks element existence
boolean isEmpty()                          → Checks collection empty or not
int size()                                 → Returns collection size
void clear()                               → Removes all elements
boolean addAll(Collection c)               → Adds another collection
boolean removeAll(Collection c)            → Removes matching elements
boolean retainAll(Collection c)            → Keeps matching elements only
Object[] toArray()                         → Converts collection to array
Stream<E> stream()                         → Creates stream object
--------------------------------------------------------------------------------------------------------------------
                                                               │
                                                               ▼
                                                          List (I)
                                                         JDK 1.2
                                                               │
List Specific Methods:
--------------------------------------------------------------------------------------------------------------------
void add(int index,E element)              → Adds element at index
E get(int index)                           → Returns element at index
E set(int index,E element)                 → Replaces element at index
E remove(int index)                        → Removes element by index
int indexOf(Object o)                      → Returns first occurrence index
int lastIndexOf(Object o)                  → Returns last occurrence index
List<E> subList(int from,int to)           → Returns partial list
ListIterator<E> listIterator()             → Returns bidirectional iterator
void replaceAll(UnaryOperator<E> op)       → Replaces all elements
void sort(Comparator c)                    → Sorts list
- `void replaceAll(UnaryOperator<E> op)` – Updates every element using the given function.
  ```
  list.replaceAll(n -> n * 2);
  ```
- `void sort(Comparator<? super E> c)` – Sorts elements using the given comparator.
  ```
  list.sort(Comparator.naturalOrder());
  ```

Both are Java 8 default methods that modify the original list.
-----------------------------------------------------------------------------------------------------------
        ├──────────────────────────────┬──────────────────────────────┬──────────────────────────────┐
        ▼                              ▼                              ▼

┌────────────────────────────────┐ ┌────────────────────────────────┐ ┌────────────────────────────────┐
│ ArrayList (C)                  │ │ LinkedList (C)                 │ │ Vector (C)                     │
│ JDK 1.2                        │ │ JDK 1.2                        │ │ JDK 1.0                        │ 
├────────────────────────────────┤ ├────────────────────────────────┤ ├────────────────────────────────┤
│ Implements:                    │ │ Implements:                    │ │ LEGACY CLASS                   │
│                                │ │                                │ │                                │
│ List                           │ │ List                           │ │ List                           │
│ Cloneable                      │ │ Deque                          │ │ Cloneable                      │
│ Serializable                   │ │ Cloneable                      │ │ Serializable                   │
│ RandomAccess                   │ │ Serializable                   │ │ RandomAccess                   │
│                                │ │                                │ │                                │
├────────────────────────────────┤ ├────────────────────────────────┤ ├────────────────────────────────┤
│ Constructors:                  │ │ Constructors:                  │ │ Constructors:                  │
│                                │ │                                │ │                                │
│ ArrayList()                    │ │ LinkedList()                   │ │ Vector()                       │
│ → capacity = 10                │ │ → empty list                   │ │ → capacity = 10                │
│                                │ │                                │ │                                │
│ ArrayList(int cap)             │ │ LinkedList(Collection c)       │ │ Vector(int cap)                │
│ → custom capacity              │ │ → copies collection            │ │ → custom capacity              │
│                                │ │                                │ │                                │
│ ArrayList(Collection c)        │ │                                │ │ Vector(int cap,int inc)        │
│ → copies collection            │ │                                │ │ → custom increment             │
│                                │ │                                │ │                                │
│ Capacity Increment:            │ │ Capacity Increment:            │ │ Vector(Collection c)           │
│ newCap = old*3/2 + 1           │ │ No capacity concept            │ │ → copies collection            │
│                                │ │ (Node based DS)                │ │                                │
│ 10 → 16 → 25 → 38              │ │                                │ │ Capacity Increment:            │
│                                │ │                                │ │ default = old*2                │
│                                │ │                                │ │ custom = old + increment       │
│                                │ │                                │ │                                │
│ 10 → 20 → 40 → 80              │ │                                │ │ 10 → 20 → 40 → 80              │
│                                │ │                                │ │                                │
├────────────────────────────────┤ ├────────────────────────────────┤ ├────────────────────────────────┤
│ Important Methods:             │ │ Important Methods:             │ │ Important Methods:             │
│                                │ │                                │ │                                │
│ boolean add(E e)               │ │ void addFirst(E e)             │ │ synchronized boolean add(E e)  │
│ → Adds element at end          │ │ → Adds element at beginning    │ │ → Adds element at end          │
│                                │ │                                │ │                                │
│ void add(int idx,E e)          │ │ void addLast(E e)              │ │ synchronized void              │
│ → Adds element at index        │ │ → Adds element at end          │ │ addElement(E obj)              │
│                                │ │                                │ │ → Legacy add method            │
│ E get(int idx)                 │ │ E getFirst()                   │ │                                │
│ → Returns element by index     │ │ → Returns first element        │ │ synchronized E get(int idx)    │
│                                │ │                                │ │ → Returns element              │
│ E set(int idx,E e)             │ │ E getLast()                    │ │                                │
│ → Replaces element             │ │ → Returns last element         │ │ synchronized E set(int idx,E e)│
│                                │ │                                │ │ → Replaces element             │
│ E remove(int idx)              │ │ E removeFirst()                │ │                                │
│ → Removes by index             │ │ → Removes first element        │ │ synchronized boolean           │
│                                │ │                                │ │ removeElement(Object obj)      │
│ boolean remove(Object o)       │ │ E removeLast()                 │ │ → Removes given object         │
│ → Removes object               │ │ → Removes last element         │ │                                │
│                                │ │                                │ │ synchronized int capacity()    │
│ void ensureCapacity(int cap)   │ │ boolean offer(E e)             │ │ → Returns current capacity     │
│ → Increases capacity           │ │ → Adds as queue                │ │                                │
│                                │ │                                │ │ synchronized E firstElement()  │
│ void trimToSize()              │ │ E poll()                       │ │ → Returns first element        │
│ → Trims unused memory          │ │ → Removes head element         │ │                                │
│                                │ │                                │ │ synchronized E lastElement()   │
│ Object clone()                 │ │ void push(E e)                 │ │ → Returns last element         │
│ → Creates shallow copy         │ │ → Pushes as stack              │ │                                │
│                                │ │                                │ │ synchronized Object clone()    │
│                                │ │ E pop()                        │ │ → Creates shallow copy         │
│                                │ │ → Removes stack top            │ │                                │
│                                │ │                                │ │                                │
│                                │ │ E peek()                       │ │                                │
│                                │ │ → Returns stack top            │ │                                │
├────────────────────────────────┤ ├────────────────────────────────┤ ├────────────────────────────────┤
│ Facts:                         │ │ Facts:                         │ │ Facts:                         │
│                                │ │                                │ │                                │
│ DS → Dynamic Array             │ │ DS → Doubly LinkedList         │ │ DS → Dynamic Array             │
│ Ordered → YES                  │ │ Ordered → YES                  │ │ Ordered → YES                  │
│ Duplicate → YES                │ │ Duplicate → YES                │ │ Duplicate → YES                │
│ Null Allowed → YES             │ │ Null Allowed → YES             │ │ Null Allowed → YES             │
│ Thread Safe → NO               │ │ Thread Safe → NO               │ │ Thread Safe → YES              │
│ Random Access → FAST           │ │ Insert/Delete → FAST           │ │ Synchronized → YES             │
│ Performance → HIGH READ        │ │ Random Access → SLOW           │ │ Random Access → FAST           │
│ Best For → Retrieval           │ │ Best For → Insert/Delete       │ │ Performance → Slower           │
│ Memory → Less                  │ │ Memory → More                  │ │ Legacy Synchronization         │
└────────────────────────────────┘ └────────────────────────────────┘ └────────────────────────────────┘
                                                                         │
                                                                         ▼


                                                      ┌────────────────────────────────────┐
                                                      │ Stack (C)                          │
                                                      │ JDK 1.0                            │
                                                      ├────────────────────────────────────┤
                                                      │ LEGACY CLASS                       │
                                                      │                                    │
                                                      │ Extends → Vector                   │
                                                      │                                    │
                                                      │ Inherited Interfaces:              │
                                                      │                                    │
                                                      │ List                               │
                                                      │ Cloneable                          │
                                                      │ Serializable                       │
                                                      │ RandomAccess                       │
                                                      │                                    │
                                                      ├────────────────────────────────────┤
                                                      │ Constructor:                       │
                                                      │                                    │
                                                      │ Stack()                            │
                                                      │ → default capacity = 10            │
                                                      │                                    │
                                                      │ Capacity Increment:                │
                                                      │ same as Vector                     │
                                                      │ default = old*2                    │
                                                      │                                    │
                                                      │ 10 → 20 → 40 → 80                  │
                                                      │                                    │
                                                      ├────────────────────────────────────┤
                                                      │ Important Methods:                 │
                                                      │                                    │
                                                      │ E push(E item)                     │
                                                      │ → Pushes item to stack             │
                                                      │                                    │
                                                      │ E pop()                            │
                                                      │ → Removes top element              │
                                                      │                                    │
                                                      │ E peek()                           │
                                                      │ → Returns top element              │
                                                      │                                    │
                                                      │ boolean empty()                    │
                                                      │ → Checks stack empty               │
                                                      │                                    │
                                                      │ int search(Object o)               │
                                                      │ → Searches object position         │
                                                      ├────────────────────────────────────┤
                                                      │ Facts:                             │
                                                      │                                    │
                                                      │ Working Principle → LIFO           │
                                                      │ Ordered → YES                      │
                                                      │ Duplicate → YES                    │
                                                      │ Null Allowed → YES                 │
                                                      │ Thread Safe → YES                  │
                                                      │ Uses Vector Internally             │
                                                      └────────────────────────────────────┘

```
# Java List Implementations Detailed Comparison Table

| Feature / Facts            | ArrayList                                     | LinkedList                                    | Vector                                        | Stack                   |
| -------------------------- | --------------------------------------------- | --------------------------------------------- | --------------------------------------------- | ----------------------- |
| Introduced Version         | JDK 1.2                                       | JDK 1.2                                       | JDK 1.0                                       | JDK 1.0                 |
| Legacy Class               | ❌ No                                          | ❌ No                                          | ✔ Yes                                         | ✔ Yes                   |
| Underlying Data Structure  | Dynamic Resizable Array                       | Doubly Linked List                            | Dynamic Resizable Array                       | Dynamic Resizable Array |
| Implements                 | `List, RandomAccess, Cloneable, Serializable` | `List, Deque, Queue, Cloneable, Serializable` | `List, RandomAccess, Cloneable, Serializable` | Extends `Vector`        |
| Thread Safe                | ❌ No                                          | ❌ No                                          | ✔ Yes                                         | ✔ Yes                   |
| Synchronization            | Not synchronized                              | Not synchronized                              | Fully synchronized                            | Fully synchronized      |
| Memory Usage               | Low                                           | High                                          | Low                                           | Low                     |
| Random Access Speed        | Very Fast                                     | Slow                                          | Fast                                          | Fast                    |
| Insertion at Middle        | Slow                                          | Fast                                          | Slow                                          | Slow                    |
| Deletion at Middle         | Slow                                          | Fast                                          | Slow                                          | Slow                    |
| Best Use Case              | Searching & retrieval                         | Frequent insertion/deletion                   | Thread-safe operations                        | LIFO operations         |
| Maintains Insertion Order  | ✔ Yes                                         | ✔ Yes                                         | ✔ Yes                                         | ✔ Yes                   |
| Allows Duplicates          | ✔ Yes                                         | ✔ Yes                                         | ✔ Yes                                         | ✔ Yes                   |
| Allows Nulls               | ✔ Yes                                         | ✔ Yes                                         | ✔ Yes                                         | ✔ Yes                   |
| Capacity Concept           | ✔ Yes                                         | ❌ No                                          | ✔ Yes                                         | ✔ Yes                   |
| Default Capacity           | `10`                                          | No capacity                                   | `10`                                          | `10`                    |
| Growth Formula             | `old + old/2`                                 | Dynamic nodes                                 | Doubles size                                  | Same as Vector          |
| Index Based Access         | `O(1)`                                        | `O(n)`                                        | `O(1)`                                        | `O(1)`                  |
| Implements Deque           | ❌ No                                          | ✔ Yes                                         | ❌ No                                          | ❌ No                    |
| FIFO Support               | ❌ No                                          | ✔ Yes                                         | ❌ No                                          | ❌ No                    |
| LIFO Support               | ❌ No                                          | ✔ Via Deque                                   | ❌ No                                          | ✔ Native                |
| Traversal Speed            | Very Fast                                     | Moderate                                      | Moderate                                      | Moderate                |
| Iterator Support           | Iterator, ListIterator                        | Iterator, ListIterator, DescendingIterator    | Iterator, Enumeration                         | Iterator                |
| Recommended in Modern Java | ✔ Highly Recommended                          | ✔ Recommended                                 | ⚠ Rarely Used                                 | ⚠ Avoid Mostly          |
| Modern Alternative         | —                                             | —                                             | `Collections.synchronizedList()`              | `ArrayDeque`            |

---
```
┌────────────────────────────────────────────────────────────────────────────┐
│                          QUICK CONSTRUCTOR TABLE                           │
└────────────────────────────────────────────────────────────────────────────┘

Class         Constructor                              Capacity / Meaning
────────────────────────────────────────────────────────────────────────────
ArrayList    ArrayList()                               Default capacity 10
ArrayList    ArrayList(int initialCapacity)            User defined capacity
ArrayList    ArrayList(Collection c)                   Creates from collection
ArrayList    Growth                                    old * 3/2 + 1

LinkedList   LinkedList()                              Empty linked list
LinkedList   LinkedList(Collection c)                  Creates from collection
LinkedList   Capacity                                  No capacity, node based

Vector       Vector()                                  Default capacity 10
Vector       Vector(int initialCapacity)               User defined capacity
Vector       Vector(int initialCapacity, int increment) Custom increment
Vector       Vector(Collection c)                      Creates from collection
Vector       Growth                                    old * 2 by default

Stack        Stack()                                   Default Vector capacity 10
```

# Time Complexity Table

| Operation           | ArrayList | LinkedList | Vector | Stack  |
| ------------------- | --------- | ---------- | ------ | ------ |
| Add at End          | `O(1)`    | `O(1)`     | `O(1)` | `O(1)` |
| Add at Beginning    | `O(n)`    | `O(1)`     | `O(n)` | `O(n)` |
| Remove at Beginning | `O(n)`    | `O(1)`     | `O(n)` | `O(n)` |
| Remove at End       | `O(1)`    | `O(1)`     | `O(1)` | `O(1)` |
| Search              | `O(n)`    | `O(n)`     | `O(n)` | `O(n)` |
| Get by Index        | `O(1)`    | `O(n)`     | `O(1)` | `O(1)` |


# Important Internal Facts

| Class      | Internal Facts                                                |
| ---------- | ------------------------------------------------------------- |
| ArrayList  | Uses continuous memory locations                              |
| LinkedList | Each node stores:<br>`previous address + data + next address` |
| Vector     | Every method is synchronized                                  |
| Stack      | Extends Vector internally                                     |

---

# Interview Facts

| Topic                              | Fact                 |
| ---------------------------------- | -------------------- |
| Fastest Retrieval                  | ArrayList            |
| Fastest Insert/Delete              | LinkedList           |
| Thread-Safe Legacy List            | Vector               |
| Legacy Stack Class                 | Stack                |
| Modern Stack Replacement           | `ArrayDeque`         |
| Which uses more memory?            | LinkedList           |
| Which grows by 50%?                | ArrayList            |
| Which doubles capacity?            | Vector               |
| Which supports Queue operations?   | LinkedList           |
| Which implements Deque?            | LinkedList           |
| Which class extends another class? | Stack extends Vector |

---

# Quick Selection Guide

| Scenario                      | Recommended Collection |
| ----------------------------- | ---------------------- |
| Mostly Read Operations        | ArrayList              |
| Frequent Insert/Delete        | LinkedList             |
| Need Synchronization          | Vector                 |
| Need Stack Operations         | Stack / ArrayDeque     |
| Queue + Stack Together        | LinkedList             |
| Modern Production Application | ArrayList + ArrayDeque |




# ☕ JAVA SET FRAMEWORK — COMPLETE MEGA HIERARCHY

```text
┌────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                   JAVA SET FRAMEWORK COMPLETE MEGA HIERARCHY                                               │
└────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘



                                                      java.lang.Object
                                                               │
                                                               ▼
                                                        Iterable (I)
                                                         JDK 1.5
├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ Purpose:                                                                                                                  │
│ → Enables object traversal                                                                                                 │
│ → Parent of Collection interface                                                                                           │
│ → Supports Enhanced For Loop                                                                                               │
├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ Methods:                                                                                                                   │
│ Iterator<T> iterator()                 → Returns iterator                                                                  │
│ void forEach(Consumer c)               → Iterates all elements                                                             │
│ Spliterator<T> spliterator()           → Parallel traversal                                                                │
└───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
                                                               │
                                                               ▼
                                                       Collection (I)
                                                          JDK 1.2
├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ Purpose:                                                                                                                  │
│ → Root interface of Collection Framework                                                                                   │
│ → Represents group of objects                                                                                              │
│ → Provides standard collection operations                                                                                  │
├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ Methods:                                                                                                                   │
│ boolean add(E e)                      → Adds element                                                                       │
│ boolean remove(Object o)              → Removes object                                                                     │
│ boolean contains(Object o)            → Checks existence                                                                   │
│ int size()                            → Returns size                                                                       │
│ boolean isEmpty()                     → Checks empty                                                                       │
│ void clear()                          → Removes all                                                                        │
│ Object[] toArray()                    → Converts to array                                                                  │
│ Stream<E> stream()                    → Creates stream                                                                     │
└───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
                                                               │
                                                               ▼
                                                           Set (I)
                                                          JDK 1.2
├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ Extends:                                                                                                                   │
│ → Collection                                                                                                               │
├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ Purpose:                                                                                                                   │
│ → Stores UNIQUE elements                                                                                                   │
│ → Prevents duplicates                                                                                                      │
│ → Mathematical Set representation                                                                                          │
├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ Set Specific Methods:                                                                                                      │
│ boolean add(E e)                    → Adds unique element                                                                  │
│ boolean contains(Object o)          → Checks existence                                                                     │
│ boolean remove(Object o)            → Removes object                                                                       │
│ Iterator<E> iterator()              → Traversal                                                                            │
├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ Facts:                                                                                                                     │
│ Duplicate Allowed → NO                                                                                                     │
│ Index Based Access → NO                                                                                                    │
│ Ordering → Depends on implementation                                                                                        │
│ Sorting → Depends on implementation                                                                                         │
│ Uses hashCode() + equals()                                                                                                  │
│ Thread Safe → NO                                                                                                           │
└───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
                                                               │
               ┌───────────────────────────────────────────────┴───────────────────────────────────────────────┐
               │                                                                                               │
               ▼                                                                                               ▼

┌────────────────────────────────────────────────────┐                         ┌────────────────────────────────────────────────────┐
│ HashSet (C)                                        │                         │ SortedSet (I)                                      │
│ JDK 1.2                                            │                         │ JDK 1.2                                            │
├────────────────────────────────────────────────────┤                         ├────────────────────────────────────────────────────┤
│ Implements:                                        │                         │ Extends:                                           │
│ → Set                                              │                         │ → Set                                              │
│ → Cloneable                                        │                         ├────────────────────────────────────────────────────┤
│ → Serializable                                     │                         │ Purpose:                                           │
├────────────────────────────────────────────────────┤                         │ → Unique + Sorted elements                         │
│ Constructors:                                      │                         │ → Maintains sorted order                           │
│ HashSet()                                          │                         ├────────────────────────────────────────────────────┤
│ → capacity=16                                      │                         │ Methods:                                           │
│ → loadFactor=0.75                                  │                         │ Comparator comparator()                            │
│                                                    │                         │ E first()                                          │
│ HashSet(int cap)                                   │                         │ E last()                                           │
│ → custom capacity                                  │                         │ SortedSet subSet()                                 │
│                                                    │                         │ SortedSet headSet()                                │
│ HashSet(int cap,float lf)                          │                         │ SortedSet tailSet()                                │
│ → custom load factor                               │                         ├────────────────────────────────────────────────────┤
│                                                    │                         │ Facts:                                             │
│ HashSet(Collection c)                              │                         │ Duplicate Allowed → NO                             │
│ → copies collection                                │                         │ Sorting → YES                                      │
├────────────────────────────────────────────────────┤                         │ Null Allowed → NO                                  │
│ Important Methods:                                 │                         │ Index Access → NO                                  │
│ boolean add(E e)                                   │                         │ Thread Safe → NO                                   │
│ boolean contains(Object o)                         │                         └────────────────────────────────────────────────────┘
│ boolean remove(Object o)                           │                                               │
│ Object clone()                                     │                                               │ extends
├────────────────────────────────────────────────────┤                                               ▼
│ Facts:                                             │
│ DS → HashTable                                     │                        ┌────────────────────────────────────────────────────┐
│ Ordered → NO                                       │                        │ NavigableSet (I)                                   │
│ Sorting → NO                                       │                        │ JDK 1.6                                            │
│ Duplicate → NO                                     │                        ├────────────────────────────────────────────────────┤
│ Null Allowed → ONE                                 │                        │ Extends:                                           │
│ Thread Safe → NO                                   │                        │ → SortedSet                                        │
│ Search → O(1) avg                                  │                        ├────────────────────────────────────────────────────┤
│ Uses hashCode() + equals()                         │                        │ Purpose:                                           │
│ Backed by HashMap                                  │                        │ → Advanced navigation over sorted set              │
│ Best For → Fast retrieval                          │                        ├────────────────────────────────────────────────────┤
└────────────────────────────────────────────────────┘                        │ Methods:                                           │
               │                                                             │ E lower(E e)                                       │
               │ extends                                                     │ E floor(E e)                                       │
               ▼                                                             │ E ceiling(E e)                                     │
┌────────────────────────────────────────────────────┐                        │ E higher(E e)                                      │
│ LinkedHashSet (C)                                  │                        │ pollFirst()                                        │
│ JDK 1.4                                            │                        │ pollLast()                                         │
├────────────────────────────────────────────────────┤                        │ descendingSet()                                    │
│ Extends:                                           │                        ├────────────────────────────────────────────────────┤
│ → HashSet                                          │                        │ Facts:                                             │
├────────────────────────────────────────────────────┤                        │ Sorted Navigation → YES                            │
│ Implements:                                        │                        │ Reverse Traversal → YES                            │
│ → Set                                              │                        │ Range Operations → YES                             │
│ → Cloneable                                        │                        │ Closest Match Search → YES                         │
│ → Serializable                                     │                        └────────────────────────────────────────────────────┘
├────────────────────────────────────────────────────┤                                               │
│ Constructors:                                      │                                               │ implemented by
│ LinkedHashSet()                                    │                                               ▼
│ → capacity=16                                      │
│ → loadFactor=0.75                                  │                        ┌────────────────────────────────────────────────────┐
│                                                    │                        │ TreeSet (C)                                        │
│ LinkedHashSet(int cap)                             │                        │ JDK 1.2                                            │
│ → custom capacity                                  │                        ├────────────────────────────────────────────────────┤
│                                                    │                        │ Implements:                                        │
│ LinkedHashSet(int cap,float lf)                    │                        │ → NavigableSet                                     │
│ → custom load factor                               │                        │ → SortedSet                                        │
│                                                    │                        │ → Cloneable                                        │
│ LinkedHashSet(Collection c)                        │                        │ → Serializable                                     │
│ → copies collection                                │                        ├────────────────────────────────────────────────────┤
├────────────────────────────────────────────────────┤                        │ Constructors:                                      │
│ Important Methods:                                 │                        │ TreeSet()                                          │
│ boolean add(E e)                                   │                        │ → Natural sorting                                  │
│ boolean contains(Object o)                         │                        │                                                    │
│ boolean remove(Object o)                           │                        │ TreeSet(Comparator c)                              │
│ Iterator iterator()                                │                        │ → Custom sorting                                   │
├────────────────────────────────────────────────────┤                        │                                                    │
│ Facts:                                             │                        │ TreeSet(Collection c)                              │
│ DS → HashTable + Doubly LinkedList                 │                        │ → Copies collection                                │
│ Ordered → YES                                      │                        │                                                    │
│ Sorting → NO                                       │                        │ TreeSet(SortedSet s)                               │
│ Duplicate → NO                                     │                        │ → Copies sorted set                                │
│ Null Allowed → ONE                                 │                        ├────────────────────────────────────────────────────┤
│ Thread Safe → NO                                   │                        │ Important Methods:                                 │
│ Search → O(1) avg                                  │                        │ E first()                                          │
│ Predictable Iteration Order                        │                        │ E last()                                           │
│ Backed by LinkedHashMap                            │                        │ E higher(E e)                                      │
│ Best For → Ordered uniqueness                      │                        │ E lower(E e)                                       │
└────────────────────────────────────────────────────┘                        │ E ceiling(E e)                                     │
                                                                              │ E floor(E e)                                       │
                                                                              │ Comparator comparator()                            │
                                                                              ├────────────────────────────────────────────────────┤
                                                                              │ Facts:                                             │
                                                                              │ DS → Red Black Tree                                │
                                                                              │ Ordered → Sorted                                   │
                                                                              │ Sorting → YES                                      │
                                                                              │ Duplicate → NO                                     │
                                                                              │ Null Allowed → NO                                  │
                                                                              │ Thread Safe → NO                                   │
                                                                              │ Search → O(log n)                                  │
                                                                              │ Uses Comparable/Comparator                         │
                                                                              │ Backed by TreeMap                                  │
                                                                              │ Best For → Sorted unique data                      │
                                                                              └────────────────────────────────────────────────────┘
```

# ☕ SORTEDSET (I) — COMPLETE DETAILS

```text
┌────────────────────────────────────────────────────────────────────────────────────────────┐
│                                  SORTEDSET INTERFACE (I)                                  │
└────────────────────────────────────────────────────────────────────────────────────────────┘

JDK Version:
→ JDK 1.2

Parent:
→ Set (I)

Child:
→ NavigableSet (I)

Purpose:
→ Stores UNIQUE elements in SORTED order

Sorting:
→ Natural Sorting (Comparable)
→ Custom Sorting (Comparator)

Important Methods:
------------------------------------------------------------------------------------------------
Comparator comparator()              → Returns comparator object
E first()                            → Returns first element
E last()                             → Returns last element
SortedSet<E> headSet(E to)           → Elements smaller than given element
SortedSet<E> tailSet(E from)         → Elements greater/equal
SortedSet<E> subSet(E from,E to)     → Partial range
------------------------------------------------------------------------------------------------

Facts:
------------------------------------------------------------------------------------------------
Duplicate Allowed → NO
Null Allowed      → NO (mostly in TreeSet)
Ordering           → Sorted
Index Access       → NO
Thread Safe        → NO
Used By            → TreeSet
------------------------------------------------------------------------------------------------
```

# ☕ NAVIGABLESET (I) — COMPLETE DETAILS

```text
┌────────────────────────────────────────────────────────────────────────────────────────────┐
│                                NAVIGABLESET INTERFACE (I)                                 │
└────────────────────────────────────────────────────────────────────────────────────────────┘

JDK Version:
→ JDK 1.6

Parent:
→ SortedSet (I)

Implemented By:
→ TreeSet

Purpose:
→ Advanced navigation over sorted collection

Important Methods:
------------------------------------------------------------------------------------------------
E lower(E e)                       → Strictly smaller element
E floor(E e)                       → Smaller or equal element
E ceiling(E e)                     → Greater or equal element
E higher(E e)                      → Strictly greater element
E pollFirst()                      → Removes first element
E pollLast()                       → Removes last element
NavigableSet descendingSet()       → Reverse order set
Iterator descendingIterator()      → Reverse traversal
------------------------------------------------------------------------------------------------

Facts:
------------------------------------------------------------------------------------------------
Supports Range Navigation
Supports Reverse Traversal
Supports Closest Match Search
Used in Tree Based Searching
Provides Efficient Sorted Navigation
------------------------------------------------------------------------------------------------
```
# ☕ JAVA QUEUE FRAMEWORK — COMPLETE MEGA HIERARCHY

```text id="q8m2xp"
┌────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                  JAVA QUEUE FRAMEWORK COMPLETE MEGA HIERARCHY                                              │
└────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘



                                                      java.lang.Object
                                                               │
                                                               ▼
                                                        Iterable (I)
                                                         JDK 1.5
                                                               │
                                                               ▼
                                                       Collection (I)
                                                          JDK 1.2
                                                               │
                                                               ▼
                                                          Queue (I)
                                                          JDK 1.5
├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ Extends:                                                                                                                   │
│ → Collection                                                                                                               │
├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ Purpose:                                                                                                                   │
│ → Represents processing queue                                                                                              │
│ → Mainly FIFO based processing                                                                                              │
│ → Used in scheduling and buffering                                                                                          │
│ → Supports insertion/removal at ends                                                                                        │
├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ Queue Specific Methods:                                                                                                     │
│ boolean offer(E e)                 → Adds element                                                                           │
│ E poll()                           → Removes head                                                                           │
│ E peek()                           → Returns head                                                                           │
│ E remove()                         → Removes head with exception                                                            │
│ E element()                        → Returns head with exception                                                            │
├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ Facts:                                                                                                                      │
│ FIFO Processing → YES                                                                                                       │
│ Ordering → YES                                                                                                              │
│ Index Based Access → NO                                                                                                     │
│ Sorting → Depends on implementation                                                                                         │
│ Null Insertion → Mostly NOT Allowed                                                                                         │
│ Thread Safe → NO                                                                                                            │
│ Best For → Processing operations                                                                                            │
└───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
                                                               │
                ┌──────────────────────────────────────────────┴──────────────────────────────────────────────┐
                │                                                                                             │
                ▼                                                                                             ▼

┌────────────────────────────────────────────────────┐                        ┌────────────────────────────────────────────────────┐
│ Deque (I)                                          │                        │ PriorityQueue (C)                                   │
│ JDK 1.6                                            │                        │ JDK 1.5                                              │
├────────────────────────────────────────────────────┤                        ├────────────────────────────────────────────────────┤
│ Extends:                                           │                        │ Implements:                                          │
│ → Queue                                            │                        │ → Queue                                              │
├────────────────────────────────────────────────────┤                        │ → Serializable                                       │
│ Purpose:                                           │                        ├────────────────────────────────────────────────────┤
│ → Double Ended Queue                               │                        │ Constructors:                                        │
│ → Insert/Delete from both ends                     │                        │ PriorityQueue()                                      │
│ → FIFO + LIFO both supported                       │                        │ → default capacity = 11                              │
├────────────────────────────────────────────────────┤                        │                                                      │
│ Important Methods:                                 │                        │ PriorityQueue(int cap)                               │
│ void addFirst(E e)                                 │                        │ → custom capacity                                    │
│ void addLast(E e)                                  │                        │                                                      │
│ E removeFirst()                                    │                        │ PriorityQueue(Comparator c)                          │
│ E removeLast()                                     │                        │ → custom sorting                                     │
│ E getFirst()                                       │                        │                                                      │
│ E getLast()                                        │                        │ PriorityQueue(Collection c)                          │
│ void push(E e)                                     │                        │ → copies collection                                  │
│ E pop()                                            │                        ├────────────────────────────────────────────────────┤
├────────────────────────────────────────────────────┤                        │ Important Methods:                                   │
│ Facts:                                             │                        │ boolean offer(E e)                                   │
│ FIFO + LIFO → YES                                  │                        │ E poll()                                             │
│ Stack Operations → YES                             │                        │ E peek()                                             │
│ Queue Operations → YES                             │                        │ Comparator comparator()                              │
│ Best For → Queue + Stack                           │                        ├────────────────────────────────────────────────────┤
└────────────────────────────────────────────────────┘                        │ Facts:                                               │
                │                                                            │ DS → Binary Heap                                     │
                │                                                            │ Ordering → Priority Based                            │
                │                                                            │ FIFO → NOT Guaranteed                                │
                │                                                            │ Sorting → YES                                        │
                │                                                            │ Natural Sorting → YES                                │
                │                                                            │ Custom Sorting → YES                                 │
                │                                                            │ Duplicate → YES                                      │
                │                                                            │ Null Allowed → NO                                    │
                │                                                            │ Null Insertion → Throws NPE                          │
                │                                                            │ Heterogeneous Objects → NOT Allowed                  │
                │                                                            │ Comparable/Comparator Required                       │
                │                                                            │ Thread Safe → NO                                     │
                │                                                            │ Search → O(n)                                        │
                │                                                            │ Insert/Delete → O(log n)                             │
                │                                                            │ Head Element → Highest Priority                      │
                │                                                            │ Best For → Scheduling/Priority Tasks                 │
                │                                                            └────────────────────────────────────────────────────┘
                │
                ├──────────────────────────────────────┬──────────────────────────────────────┐
                ▼                                      ▼                                      ▼

┌────────────────────────────────────────────┐ ┌────────────────────────────────────────────┐ ┌────────────────────────────────────────────┐
│ ArrayDeque (C)                             │ │ LinkedList (C)                             │ │ PriorityBlockingQueue (C)                  │
│ JDK 1.6                                    │ │ JDK 1.2                                    │ │ JDK 1.5                                    │
├────────────────────────────────────────────┤ ├────────────────────────────────────────────┤ ├────────────────────────────────────────────┤
│ Implements:                                │ │ Implements:                                │ │ Implements:                                │
│ → Deque                                    │ │ → List                                     │ │ → BlockingQueue                            │
│ → Queue                                    │ │ → Queue                                    │ │ → Queue                                    │
│ → Serializable                             │ │ → Deque                                    │ │ → Serializable                             │
├────────────────────────────────────────────┤ │ → Cloneable                                │ ├────────────────────────────────────────────┤
│ Constructors:                              │ │ → Serializable                             │ │ Constructors:                              │
│ ArrayDeque()                               │ ├────────────────────────────────────────────┤ │ PriorityBlockingQueue()                    │
│ → default capacity = 16                    │ │ Constructors:                              │ │ → thread safe priority queue               │
│                                            │ │ LinkedList()                               │ ├────────────────────────────────────────────┤
│ ArrayDeque(int cap)                        │ │ → empty linked list                        │ │ Facts:                                     │
│ → custom capacity                          │ │                                            │ │ Thread Safe → YES                          │
├────────────────────────────────────────────┤ │ LinkedList(Collection c)                   │ │ Blocking Operations → YES                  │
│ Important Methods:                         │ │ → copies collection                        │ │ Priority Based → YES                       │
│ void addFirst(E e)                         │ ├────────────────────────────────────────────┤ │ Used in Concurrent Systems                 │
│ void addLast(E e)                          │ │ Important Methods:                         │ └────────────────────────────────────────────┘
│ E removeFirst()                            │ │ boolean offer(E e)                         │
│ E removeLast()                             │ │ E poll()                                   │
│ void push(E e)                             │ │ E peek()                                   │
│ E pop()                                    │ │ void push(E e)                             │
├────────────────────────────────────────────┤ │ E pop()                                    │
│ Facts:                                     │ ├────────────────────────────────────────────┤
│ DS → Dynamic Circular Array                │ │ Facts:                                     │
│ FIFO + LIFO → YES                          │ │ DS → Doubly LinkedList                     │
│ Queue Operations → FAST                    │ │ FIFO + LIFO → YES                          │
│ Stack Operations → FAST                    │ │ Ordered → YES                              │
│ Null Allowed → NO                          │ │ Duplicate → YES                            │
│ Null Insertion → Throws NPE                │ │ Null Allowed → YES                         │
│ Duplicate → YES                            │ │ Null Insertion → YES                       │
│ Thread Safe → NO                           │ │ Sorting → NO                               │
│ Sorting → NO                               │ │ Thread Safe → NO                           │
│ Faster than Stack                          │ │ Insert/Delete → FAST                       │
│ Faster than LinkedList for Queue           │ │ Random Access → SLOW                       │
│ Best Modern Stack Replacement              │ │ Best For → Frequent insert/delete          │
│ Best Modern Queue Replacement              │ └────────────────────────────────────────────┘
└────────────────────────────────────────────┘
```

# Java Queue Implementations Detailed Comparison Table

| Feature / Facts       | ArrayDeque           | LinkedList             | PriorityQueue  | PriorityBlockingQueue          |
| --------------------- | -------------------- | ---------------------- | -------------- | ------------------------------ |
| Introduced Version    | JDK 1.6              | JDK 1.2                | JDK 1.5        | JDK 1.5                        |
| Underlying DS         | Circular Array       | Doubly LinkedList      | Binary Heap    | Binary Heap                    |
| FIFO Support          | ✔ Yes                | ✔ Yes                  | ❌ No           | ❌ No                           |
| LIFO Support          | ✔ Yes                | ✔ Yes                  | ❌ No           | ❌ No                           |
| Ordering              | Insertion            | Insertion              | Priority Based | Priority Based                 |
| Sorting               | ❌ No                 | ❌ No                   | ✔ Yes          | ✔ Yes                          |
| Duplicate Allowed     | ✔ Yes                | ✔ Yes                  | ✔ Yes          | ✔ Yes                          |
| Null Allowed          | ❌ No                 | ✔ Yes                  | ❌ No           | ❌ No                           |
| Thread Safe           | ❌ No                 | ❌ No                   | ❌ No           | ✔ Yes                          |
| Best Use Case         | Modern Stack/Queue   | Frequent Insert/Delete | Scheduling     | Concurrent Priority Processing |
| Performance           | Very Fast            | Moderate               | O(log n)       | O(log n)                       |
| Modern Recommendation | ✔ Highly Recommended | ✔ Recommended          | ✔ Recommended  | ✔ Concurrent Systems           |

---

# Queue Important Interview Facts

| Topic                                  | Fact                      |
| -------------------------------------- | ------------------------- |
| Best Modern Queue                      | ArrayDeque                |
| Best Modern Stack                      | ArrayDeque                |
| Which supports Priority Scheduling?    | PriorityQueue             |
| Which is Thread Safe?                  | PriorityBlockingQueue     |
| Which allows null?                     | LinkedList                |
| Which does NOT allow null?             | ArrayDeque, PriorityQueue |
| Which uses Heap internally?            | PriorityQueue             |
| Which supports FIFO + LIFO?            | Deque                     |
| Which is fastest for queue operations? | ArrayDeque                |
| Which is best for scheduling systems?  | PriorityQueue             |
| Which supports blocking operations?    | PriorityBlockingQueue     |
