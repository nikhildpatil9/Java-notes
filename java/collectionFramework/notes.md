![Arrays vs Collections Diagram](images/array-vs-collection.png)

## ☕ Java Collections — Method Diagrams (JDK 17)

Each diagram shows key operations, storage and capacity, ordering, null handling, thread safety, typical costs and the type hierarchy. Read each operation as a separate example. Growth sequences illustrate OpenJDK 17 defaults for ordinary single insertions and can vary by implementation. See the [public method reference](methods.md) for signatures and overloads. Storage examples follow the OpenJDK 17 sources for [ArrayList](https://github.com/openjdk/jdk17u/blob/master/src/java.base/share/classes/java/util/ArrayList.java), [HashMap](https://github.com/openjdk/jdk17u/blob/master/src/java.base/share/classes/java/util/HashMap.java) and [other collection types](https://github.com/openjdk/jdk17u/tree/master/src/java.base/share/classes/java/util).

| Topic | Individual diagrams |
| --- | --- |
| Core & traversal | [Iterable](images/jdk17/Iterable.png) · [Collection](images/jdk17/Collection.png) · [AbstractCollection](images/jdk17/AbstractCollection.png) · [Iterator](images/jdk17/Iterator.png) · [ListIterator](images/jdk17/ListIterator.png) · [Spliterator](images/jdk17/Spliterator.png) · [Enumeration](images/jdk17/Enumeration.png) · [RandomAccess](images/jdk17/RandomAccess.png) · [Collections](images/jdk17/Collections.png) |
| List & stack | [List](images/jdk17/List.png) · [AbstractList](images/jdk17/AbstractList.png) · [AbstractSequentialList](images/jdk17/AbstractSequentialList.png) · [ArrayList](images/jdk17/ArrayList.png) · [LinkedList](images/jdk17/LinkedList.png) · [Vector](images/jdk17/Vector.png) · [Stack](images/jdk17/Stack.png) · [CopyOnWriteArrayList](images/jdk17/CopyOnWriteArrayList.png) |
| Set | [Set](images/jdk17/Set.png) · [SortedSet](images/jdk17/SortedSet.png) · [NavigableSet](images/jdk17/NavigableSet.png) · [AbstractSet](images/jdk17/AbstractSet.png) · [HashSet](images/jdk17/HashSet.png) · [LinkedHashSet](images/jdk17/LinkedHashSet.png) · [TreeSet](images/jdk17/TreeSet.png) · [EnumSet](images/jdk17/EnumSet.png) · [CopyOnWriteArraySet](images/jdk17/CopyOnWriteArraySet.png) · [ConcurrentSkipListSet](images/jdk17/ConcurrentSkipListSet.png) |
| Queue & deque | [Queue](images/jdk17/Queue.png) · [Deque](images/jdk17/Deque.png) · [AbstractQueue](images/jdk17/AbstractQueue.png) · [ArrayDeque](images/jdk17/ArrayDeque.png) · [PriorityQueue](images/jdk17/PriorityQueue.png) · [BlockingQueue](images/jdk17/BlockingQueue.png) · [BlockingDeque](images/jdk17/BlockingDeque.png) · [TransferQueue](images/jdk17/TransferQueue.png) · [ArrayBlockingQueue](images/jdk17/ArrayBlockingQueue.png) · [LinkedBlockingQueue](images/jdk17/LinkedBlockingQueue.png) · [LinkedBlockingDeque](images/jdk17/LinkedBlockingDeque.png) · [PriorityBlockingQueue](images/jdk17/PriorityBlockingQueue.png) · [DelayQueue](images/jdk17/DelayQueue.png) · [SynchronousQueue](images/jdk17/SynchronousQueue.png) · [LinkedTransferQueue](images/jdk17/LinkedTransferQueue.png) · [ConcurrentLinkedQueue](images/jdk17/ConcurrentLinkedQueue.png) · [ConcurrentLinkedDeque](images/jdk17/ConcurrentLinkedDeque.png) |
| Map | [Map](images/jdk17/Map.png) · [Map.Entry](images/jdk17/Map.Entry.png) · [SortedMap](images/jdk17/SortedMap.png) · [NavigableMap](images/jdk17/NavigableMap.png) · [AbstractMap](images/jdk17/AbstractMap.png) · [HashMap](images/jdk17/HashMap.png) · [LinkedHashMap](images/jdk17/LinkedHashMap.png) · [TreeMap](images/jdk17/TreeMap.png) · [EnumMap](images/jdk17/EnumMap.png) · [WeakHashMap](images/jdk17/WeakHashMap.png) · [IdentityHashMap](images/jdk17/IdentityHashMap.png) · [Dictionary](images/jdk17/Dictionary.png) · [Hashtable](images/jdk17/Hashtable.png) · [Properties](images/jdk17/Properties.png) · [ConcurrentMap](images/jdk17/ConcurrentMap.png) · [ConcurrentNavigableMap](images/jdk17/ConcurrentNavigableMap.png) · [ConcurrentHashMap](images/jdk17/ConcurrentHashMap.png) · [ConcurrentSkipListMap](images/jdk17/ConcurrentSkipListMap.png) |

[Jump to the JDK 17 Map hierarchy](#map-hierarchy)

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
                                      → forEach(action) [1.8V]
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
Java 17 | [From X] points to the parent API, including methods a class implements or overrides.
Object methods referenced by the diagrams
boolean equals(Object o)    -> Tests equality
int hashCode()              -> Returns a hash code consistent with equality
String toString()           -> Returns a text representation
protected Object clone()    -> Classes marked "public clone" expose a shallow copy.

Methods:
--------------------------------------------------------------------------------------------------------------------
Iterator<T> iterator()                           → Returns an iterator
void forEach(Consumer<? super T> action)         → Visits each element
Spliterator<T> spliterator()                     → Supports traversal and splitting
--------------------------------------------------------------------------------------------------------------------
                                                               │
                                                               ▼
                                                       Collection (I)
                                                          JDK 1.2
                                                               │
[From Iterable] Traversal and iteration
Collection methods
--------------------------------------------------------------------------------------------------------------------
boolean add(E e)                                 → Returns true if the collection changed
boolean remove(Object o)                         → Removes one matching element
boolean contains(Object o)                       → Tests membership
boolean containsAll(Collection<?> c)             → Checks whether every element of c is present
boolean isEmpty()                                → Checks whether size is zero
int size()                                       → Returns the element count
void clear()                                     → Removes all elements
boolean addAll(Collection<? extends E> c)        → Adds elements from c
boolean removeAll(Collection<?> c)               → Removes all elements found in c
boolean retainAll(Collection<?> c)               → Keeps only elements found in c
boolean removeIf(Predicate<? super E> filter)    → Removes elements matching the predicate
Object[] toArray()                               → Copies elements into a new array
<T> T[] toArray(T[] a)                           → Uses a if it fits, otherwise allocates a typed array
<T> T[] toArray(IntFunction<T[]> generator)      → Uses an array factory such as String[]::new (Java 11+)
Stream<E> stream()                               → Creates a sequential stream
Stream<E> parallelStream()                       → Creates a possibly parallel stream
--------------------------------------------------------------------------------------------------------------------
                                                               │
                                                               ▼
                                                          List (I)
                                                         JDK 1.2
                                                               │
[From Collection] Common operations and traversal
List-specific methods
--------------------------------------------------------------------------------------------------------------------
void add(int index,E element)              → Adds element at index
boolean addAll(int index, Collection<? extends E> c) → Inserts elements starting at index
E get(int index)                           → Returns element at index
E set(int index,E element)                 → Replaces element at index
E remove(int index)                        → Removes element by index
int indexOf(Object o)                      → Returns first occurrence index
int lastIndexOf(Object o)                  → Returns last occurrence index
List<E> subList(int from,int to)           → Returns partial list
ListIterator<E> listIterator()             → Returns bidirectional iterator
ListIterator<E> listIterator(int index)     → Starts at the given cursor position
void replaceAll(UnaryOperator<E> op)       → Applies op to each element (Java 8+)
    list.replaceAll(n -> n * 2);
void sort(Comparator<? super E> c)         → Sorts in place (Java 8+)
    list.sort(Comparator.naturalOrder());
static <E> List<E> of(E... elements)       → Unmodifiable list (Java 9+, also fixed arities 0–10)
static <E> List<E> copyOf(Collection<? extends E> c) → Unmodifiable snapshot (Java 10+)
Both factories reject null elements. List operations that modify an unmodifiable list throw UnsupportedOperationException.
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
│ [From List]                    │ │ [From List]                    │ │ [From List]                    │
│ Indexed and bulk operations    │ │ Indexed and bulk operations    │ │ Indexed and bulk operations    │
│                                │ │ [From Queue]                   │ │                                │
│ Capacity management            │ │ boolean add(E e)               │ │ Vector methods                 │
│ void ensureCapacity(int cap)   │ │ boolean offer(E e)             │ │ synchronized void              │
│ → Increases capacity           │ │ E remove()                     │ │ addElement(E obj)              │
│                                │ │ E poll()                       │ │ → Legacy add method            │
│ void trimToSize()              │ │ E element()                    │ │ synchronized boolean           │
│ → Trims unused memory          │ │ E peek()                       │ │ removeElement(Object obj)      │
│                                │ │                                │ │ → Removes given object         │
│ [From Object] public clone     │ │ [From Deque]                   │ │ synchronized int capacity()    │
│ Returns Object                 │ │ void addFirst(E e)             │ │ → Returns current capacity     │
│ -> Creates a shallow copy      │ │ void addLast(E e)              │ │ synchronized E firstElement()  │
│                                │ │ boolean offerFirst(E e)        │ │ → Returns first element        │
│                                │ │ boolean offerLast(E e)         │ │ synchronized E lastElement()   │
│                                │ │ E removeFirst()                │ │ → Returns last element         │
│                                │ │ E removeLast()                 │ │ void ensureCapacity(int min)   │
│                                │ │ E pollFirst()                  │ │ void trimToSize()              │
│                                │ │ E pollLast()                   │ │ void setSize(int size)         │
│                                │ │ E getFirst()                   │ │ void copyInto(Object[] a)      │
│                                │ │ E getLast()                    │ │ Enumeration<E> elements()      │
│                                │ │ E peekFirst()                  │ │ E elementAt(int i)             │
│                                │ │ E peekLast()                   │ │ void setElementAt(E e, int i)  │
│                                │ │ void push(E e)                 │ │ void insertElementAt(E e,      │
│                                │ │ E pop()                        │ │ int i)                         │
│                                │ │ boolean removeFirstOccurrence( │ │ void removeElementAt(int i)    │
│                                │ │     Object o)                  │ │ void removeAllElements()       │
│                                │ │ boolean removeLastOccurrence(  │ │ int indexOf(Object o, int i)   │
│                                │ │     Object o)                  │ │ int lastIndexOf(Object o,      │
│                                │ │ Iterator<E>                    │ │ int i)                         │
│                                │ │     descendingIterator()       │ │ [From Object] public clone     │
│                                │ │                                │ │ Returns Object                 │
│                                │ │ [From Object] public clone     │ │ -> Creates a shallow copy      │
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
                                                      │ [From Vector] List and legacy API  │
                                                      │ Stack methods                      │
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
│ Iterator<T> iterator()                           → Returns an iterator                                                    │
│ void forEach(Consumer<? super T> action)         → Visits each element                                                    │
│ Spliterator<T> spliterator()                     → Supports traversal and splitting                                       │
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
│ [From Iterable] Traversal and iteration                                                                                   ││
│ boolean add(E e)                                 → Returns true if the collection changed                                 │
│ boolean remove(Object o)                         → Removes one matching element                                           │
│ boolean contains(Object o)                       → Tests membership                                                       │
│ boolean containsAll(Collection<?> c)             → Checks whether every element of c is present                           │
│ boolean isEmpty()                                → Checks whether size is zero                                            │
│ int size()                                       → Returns the element count                                              │
│ void clear()                                     → Removes all elements                                                   │
│ boolean addAll(Collection<? extends E> c)        → Adds elements from c                                                   │
│ boolean removeAll(Collection<?> c)               → Removes all elements found in c                                        │
│ boolean retainAll(Collection<?> c)               → Keeps only elements found in c                                         │
│ boolean removeIf(Predicate<? super E> filter)    → Removes elements matching the predicate                                │
│ Object[] toArray()                               → Copies elements into a new array                                       │
│ <T> T[] toArray(T[] a)                           → Uses a if it fits, otherwise allocates a typed array                   │
│ <T> T[] toArray(IntFunction<T[]> generator)      → Uses an array factory such as String[]::new (Java 11+)                 │
│ Stream<E> stream()                               → Creates a sequential stream                                            │
│ Stream<E> parallelStream()                       → Creates a possibly parallel stream                                     │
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
│ [From Collection] Membership, updates and traversal. Adding a duplicate leaves the set unchanged.                         ││
│ Static Set factories                                                                                                      ││
│ static <E> Set<E> of(E... elements)              → Rejects duplicates (Java 9+, also fixed arities 0–10)                  │
│ static <E> Set<E> copyOf(Collection<? extends E> c) → Keeps one representative per equal group (Java 10+)                 │
│ Both factories return unmodifiable sets and reject null elements.                                                         │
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
│ → capacity=16                                      │                        │ [From Set] Unique elements                         ││
│ → loadFactor=0.75                                  │                         │ Comparator<? super E> comparator()                 │
│                                                    │                         │ E first()                                          │
│ HashSet(int cap)                                   │                         │ E last()                                           │
│ → custom capacity                                  │                         │ SortedSet<E> subSet(E from, E to)                  │
│                                                    │                         │ SortedSet<E> headSet(E to)                         │
│ HashSet(int cap,float lf)                          │                         │ SortedSet<E> tailSet(E from)                       │
│ → custom load factor                               │                         ├────────────────────────────────────────────────────┤
│                                                    │                         │ Facts:                                             │
│ HashSet(Collection c)                              │                         │ Duplicate Allowed → NO                             │
│ → copies collection                                │                         │ Sorting → YES                                      │
├────────────────────────────────────────────────────┤                         │ Null Allowed → NO                                  │
│ [From Set] Unique elements                         │                         │ Index Access → NO                                  │
│ [From Collection] Updates and membership           │                         │ Thread Safe → NO                                   │
│ [From Iterable] Traversal                          │                         └────────────────────────────────────────────────────┘
│ [From Object] public clone                         │                                               │
│ Returns Object                                     │                                               │ extends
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
└────────────────────────────────────────────────────┘                        │ [From SortedSet] Ordering and range views          │
               │                                                             │ E lower(E e)                                       │
               │ extends                                                     │ E floor(E e)                                       │
               ▼                                                             │ E ceiling(E e)                                     │
┌────────────────────────────────────────────────────┐                        │ E higher(E e)                                      │
│ LinkedHashSet (C)                                  │                        │ E pollFirst()                                      │
│ JDK 1.4                                            │                        │ E pollLast()                                       │
├────────────────────────────────────────────────────┤                        │ NavigableSet<E> descendingSet()                    │
│                                                    │                        │ Iterator<E> descendingIterator()                   │
│                                                    │                        │ NavigableSet<E> headSet(E to, boolean inclusive)   │
│                                                    │                        │ NavigableSet<E> tailSet(E from, boolean inclusive) │
│                                                    │                        │ NavigableSet<E> subSet(E lo, boolean incLo,        │
│                                                    │                        │     E hi, boolean incHi)                           │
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
│ [From HashSet] All public instance methods         │                        │ TreeSet()                                          │
│ [From Set] Unique elements                         │                        │ → Natural sorting                                  │
│ [From Collection] Updates and membership           │                        │                                                    │
│ [From Iterable] Traversal in insertion order       │                        │ TreeSet(Comparator c)                              │
│ No new public methods in Java 17.                  │                        │ → Custom sorting                                   │
├────────────────────────────────────────────────────┤                        │                                                    │
│ Facts:                                             │                        │ TreeSet(Collection c)                              │
│ DS → HashTable + Doubly LinkedList                 │                        │ → Copies collection                                │
│ Ordered → YES                                      │                        │                                                    │
│ Sorting → NO                                       │                        │ TreeSet(SortedSet s)                               │
│ Duplicate → NO                                     │                        │ → Copies sorted set                                │
│ Null Allowed → ONE                                 │                        ├────────────────────────────────────────────────────┤
│ Thread Safe → NO                                   │                        │ [From NavigableSet]                                │
│ Search → O(1) avg                                  │                        │ Neighbor searches and reverse views                │
│ Predictable Iteration Order                        │                        │ [From SortedSet]                                   │
│ Backed by LinkedHashMap                            │                        │ Ordering, endpoints and range views                │
│ Best For → Ordered uniqueness                      │                        │ [From Set] Unique elements                         │
└────────────────────────────────────────────────────┘                        │ [From Collection] Updates and membership           │
                                                                              │ [From Iterable] Sorted traversal                   │
                                                                              │ [From Object] public clone                         │
                                                                              │ Returns Object                                     │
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

[From Set] Unique elements
SortedSet methods
------------------------------------------------------------------------------------------------
Comparator<? super E> comparator()   → Returns null for natural order
E first()                            → Returns first element
E last()                             → Returns last element
SortedSet<E> headSet(E to)           → Elements smaller than given element
SortedSet<E> tailSet(E from)         → Elements greater/equal
SortedSet<E> subSet(E from,E to)     → Backed view from inclusive to exclusive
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

[From SortedSet] Ordering, endpoints and range views
NavigableSet methods
------------------------------------------------------------------------------------------------
E lower(E e)                       → Strictly smaller element
E floor(E e)                       → Smaller or equal element
E ceiling(E e)                     → Greater or equal element
E higher(E e)                      → Strictly greater element
E pollFirst()                      → Removes first element
E pollLast()                       → Removes last element
NavigableSet<E> descendingSet()    → Backed reverse-order view
Iterator<E> descendingIterator()
NavigableSet<E> headSet(E to, boolean inclusive)
NavigableSet<E> tailSet(E from, boolean inclusive)
NavigableSet<E> subSet(E lo, boolean incLo,
    E hi, boolean incHi)
The boolean flags include (true) or exclude (false) each endpoint in the backed range view.
Navigation and polling return null when no matching element exists.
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
│ [From Collection] Insertion can throw IllegalStateException when a bounded queue is full.                                   │
│ boolean offer(E e)                               → Returns false if capacity prevents insertion                             │
│ E poll()                                         → Removes the head, returns null if empty                                  │
│ E peek()                                         → Reads the head, returns null if empty                                    │
│ E remove()                                       → Removes the head, throws NoSuchElementException if empty                 │
│ E element()                                      → Reads the head, throws NoSuchElementException if empty                   │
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
│ [From Queue] Insertion and head operations         │                        │ PriorityQueue(int cap)                               │
│ void addFirst(E e)                                 │                        │ → custom capacity                                    │
│ void addLast(E e)                                  │                        │                                                      │
│ E removeFirst()                                    │                        │ PriorityQueue(Comparator c)                          │
│ E removeLast()                                     │                        │ → custom sorting                                     │
│ E getFirst()                                       │                        │                                                      │
│ E getLast()                                        │                        │ PriorityQueue(Collection c)                          │
│ void push(E e)                                     │                        │ → copies collection                                  │
│ boolean offerFirst(E e)                            │                        │                                                      │
│ boolean offerLast(E e)                             │                        │                                                      │
│ E pollFirst()                                      │                        │                                                      │
│ E pollLast()                                       │                        │                                                      │
│ E peekFirst()                                      │                        │                                                      │
│ E peekLast()                                       │                        │                                                      │
│ boolean removeFirstOccurrence(Object o)            │                        │                                                      │
│ boolean removeLastOccurrence(Object o)             │                        │                                                      │
│ Iterator<E> descendingIterator()                   │                        │                                                      │
│ E pop()                                            │                        ├────────────────────────────────────────────────────┤
├────────────────────────────────────────────────────┤                        │ [From Queue] Insertion and head operations           │
│ Facts:                                             │                        │ [From Collection] Updates and membership             │
│ FIFO + LIFO → YES                                  │                        │ [From Iterable] Traversal in unspecified order       │
│ Stack Operations → YES                             │                        │ PriorityQueue method                                 │
│ Queue Operations → YES                             │                        │ Comparator<? super E> comparator()                   │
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
                │                                                                             BlockingQueue (I)
                ├──────────────────────────────────────┐                                      │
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
│ [From Deque]                               │ │ → copies collection                        │ │ Priority Based → YES                       │
│ End & stack operations                     │ ├────────────────────────────────────────────┤ │ Used in Concurrent Systems                 │
│ [From Queue] Head operations               │ │ [From List] Indexed operations             │ │ [From BlockingQueue]                       │
│ [From Collection] Updates and membership   │ │ [From Deque] See LinkedList under List     │ │ Blocking and timed operations,             │
│ [From Iterable] Traversal                  │ │ [From Queue] See LinkedList under List     │ │ capacity checks and bulk transfers         │
│                                            │ │ [From Collection] Updates and membership   │ │                                            │
│ [From Object] public clone                 │ │ [From Iterable] Traversal                  │ │ [From Queue]                               │
│ Returns ArrayDeque<E>                      │ │ [From Object] public clone                 │ │ Insertion and head operations              │
│ -> Creates a shallow copy                  │ │ Returns Object                             │ │                                            │
├────────────────────────────────────────────┤ │ -> Creates a shallow copy                  │ │ [From Collection] Updates and membership   │
│ Facts:                                     │ ├────────────────────────────────────────────┤ │ [From Iterable] Unordered traversal        │
│ DS → Dynamic Circular Array                │ │ Facts:                                     │ │                                            │
│ FIFO + LIFO → YES                          │ │ DS → Doubly LinkedList                     │ │ PriorityBlockingQueue method               │
│ Queue Operations → FAST                    │ │ FIFO + LIFO → YES                          │ │ Comparator<? super E> comparator()         │
│ Stack Operations → FAST                    │ │ Ordered → YES                              │ │                                            │
│ Null Allowed → NO                          │ │ Duplicate → YES                            │ │ Unbounded, so put never waits for space.   │
│ Null Insertion → Throws NPE                │ │ Null Allowed → YES                         │ │ take waits while empty.                    │
│ Duplicate → YES                            │ │ Null Insertion → YES                       │ └────────────────────────────────────────────┘
│ Thread Safe → NO                           │ │ Sorting → NO                               │
│ Sorting → NO                               │ │ Thread Safe → NO                           │
│ Faster than Stack                          │ │ Insert/Delete → FAST                       │
│ Faster than LinkedList for Queue           │ │ Random Access → SLOW                       │
│ Best Modern Stack Replacement              │ │ Best For → Frequent insert/delete          │
│ Best Modern Queue Replacement              │ └────────────────────────────────────────────┘
└────────────────────────────────────────────┘

BlockingQueue (I)  [From Queue] Insertion and head operations
--------------------------------------------------------------
void put(E e) throws InterruptedException
E take() throws InterruptedException
boolean offer(E e, long t, TimeUnit unit) throws InterruptedException
E poll(long t, TimeUnit unit) throws InterruptedException
int remainingCapacity()
int drainTo(Collection<? super E> c)
int drainTo(Collection<? super E> c,
int maxElements)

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

---

<a id="map-hierarchy"></a>

# ☕ JAVA MAP FRAMEWORK — COMPLETE MEGA HIERARCHY

## 01 · Interface hierarchy — what can I call?

Read downward. Each child interface extends its parent or parents. Each box shows selected methods or guarantees at that level.

```text
┌────────────────────────────────────────────────────────────────────────────────────┐
│                          JAVA MAP FRAMEWORK — JDK 17                               │
└────────────────────────────────────────────────────────────────────────────────────┘

                       ┌────────────────────────────────────┐
                       │ Map<K, V>                 JDK 1.2  │
                       │ put · get · remove · entrySet      │
                       └─────────────────┬──────────────────┘
                   ┌─────────────────────┴─────────────────────┐
                   ▼                                           ▼
┌─────────────────────────────────────┐     ┌─────────────────────────────────────┐
│ SortedMap                  JDK 1.2  │     │ ConcurrentMap              JDK 1.5  │
│ Keys in sorted order                │     │ Atomic conditional updates          │
│ firstKey · lastKey · subMap         │     │ putIfAbsent · replace · remove(k,v) │
└──────────────────┬──────────────────┘     └──────────────────┬──────────────────┘
                   ▼                                           │
┌─────────────────────────────────────┐                        │
│ NavigableMap               JDK 1.6  │                        │
│ Nearest keys and reverse traversal  │                        │
│ floorKey · ceilingKey · higherKey   │                        │
└──────────────────┬──────────────────┘                        │
                   └─────────────────────┬─────────────────────┘
                                         ▼
                       ┌────────────────────────────────────┐
                       │ ConcurrentNavigableMap    JDK 1.6  │
                       │ Sorted keys + concurrent updates   │
                       │ Range views stay concurrent        │
                       └────────────────────────────────────┘
```

**Why two parents?** A `ConcurrentNavigableMap` supports both `floorKey(k)` and atomic `putIfAbsent(k, v)`. Java 8 also added default methods such as `putIfAbsent` to `Map`. The ordinary `Map` contract alone gives no atomicity guarantee.

## 02 · Class hierarchy — where does each implementation fit?

Each indented class extends the class above it at the previous indentation level. The right column shows the most specific Map interface each class supports.

```text
CLASS INHERITANCE                                    MAP INTERFACE
─────────────────────────────────────────────────────────────────────────────────────
Object
├── AbstractMap (AC)                                → Map
│   ├── HashMap (C)                                 → Map
│   │   └── LinkedHashMap (C)                       → Map
│   ├── TreeMap (C)                                 → NavigableMap
│   ├── WeakHashMap (C)                             → Map
│   ├── IdentityHashMap (C)                         → Map
│   ├── EnumMap (C)                                 → Map via AbstractMap
│   ├── ConcurrentHashMap (C)                       → ConcurrentMap
│   └── ConcurrentSkipListMap (C)                   → ConcurrentNavigableMap
└── Dictionary (AC)                                 → No Map interface
    └── Hashtable (C)                               → Map
        └── Properties (C)                          → Map<Object, Object> via Hashtable

(I) → Interface       (AC) → Abstract Class       (C) → Concrete Class
```

## 03 · One object, four reference types

Follow the same object through both sides of the interface hierarchy. The declared type determines which calls the compiler accepts.

```java
var scores = new java.util.concurrent.ConcurrentSkipListMap<Integer, String>();
scores.put(10, "Asha");
scores.put(30, "Ravi");

java.util.Map<Integer, String> basic = scores;
java.util.NavigableMap<Integer, String> sorted = scores;
java.util.concurrent.ConcurrentMap<Integer, String> atomic = scores;
java.util.concurrent.ConcurrentNavigableMap<Integer, String> both = scores;
```

```text
REFERENCE       CALL IN EXECUTION ORDER          RESULT            SORTED KEYS
─────────       ───────────────────────          ──────            ───────────
basic    ──┐    basic.get(10)                    "Asha"            [10, 30]
sorted   ──┤    sorted.floorKey(25)              10                [10, 30]
atomic   ──┤    atomic.putIfAbsent(20, "Neha")   null              [10, 20, 30]
both     ──┤    both.floorKey(25)                20                [10, 20, 30]
           │    both.putIfAbsent(20, "Sam")      "Neha"            [10, 20, 30]
           ▼
   ONE ConcurrentSkipListMap
   ┌───────────┬───────────┬───────────┐
   │ 10 → Asha │ 20 → Neha │ 30 → Ravi │
   └───────────┴───────────┴───────────┘
```

`basic.floorKey(25)` fails at compile time because `Map` does not declare `floorKey`. The insertion through `atomic` is visible through `both` because all four references point to the same map.

## 04 · Which Map should I choose?

```text
What matters most?
│
├── Concurrent updates
│   ├── Sorted keys or range queries ──────────► ConcurrentSkipListMap
│   └── General lookup ────────────────────────► ConcurrentHashMap
│
├── Iteration order
│   ├── Sorted by key ─────────────────────────► TreeMap
│   ├── Insertion order ───────────────────────► LinkedHashMap
│   └── Least to most recently accessed ───────► LinkedHashMap (accessOrder = true)
│
├── Special key rules
│   ├── One enum type, declaration order ──────► EnumMap
│   ├── Compare references with == ────────────► IdentityHashMap
│   └── Allow unused keys to be collected ─────► WeakHashMap
│
├── Existing APIs and file formats
│   ├── API requires Hashtable ────────────────► Hashtable
│   └── Read or write .properties files ───────► Properties
│
└── General lookup, no order required ─────────► HashMap
```

## 05 · Map anatomy — keys, values and entries

```text
Map<K, V> (I)
─────────────────────────────────────────────────────────────────────────────────────
Package            → java.util (concurrent types are in java.util.concurrent)
K                  → Key type
V                  → Value type
Entry              → One key-value pair, represented by Map.Entry<K, V>
Unique Keys        → ✔ Yes. Each key maps to at most one value.
Duplicate Values   → ✔ Allowed
Null Keys / Values → Depends on the implementation
Ordering           → Depends on the implementation
Collection (I)     → Map is a separate hierarchy. It does not extend Collection.
Iterable (I)       → Iterate through keySet(), values() or entrySet().

Example → Map<Integer, String> students

      KEY        VALUE                  OPERATION                  RETURN VALUE
     ┌─────┬────────────┐               students.put(101, "Asha")  → null
     │ 101 │ Asha       │               students.put(102, "Ravi")  → null
     │ 102 │ Ravi       │               students.put(103, "Asha")  → null
     │ 103 │ Asha       │               students.put(102, "Neha")  → "Ravi"
     └─────┴────────────┘               students.get(102)          → "Neha"
     Before replacement                 students.size()            → 3
```

# ☕ MAP (I) — IMPORTANT METHODS

| Method | Purpose | Return Value |
| ------ | ------- | ------------ |
| `put(k, v)` | Insert or overwrite a mapping | Previous value or `null` |
| `putAll(map)` | Copy mappings, overwriting matching keys | `void` |
| `get(k)` | Look up a key | Mapped value or `null` |
| `getOrDefault(k, d)` | Use the default only if the key is absent | Mapped value, including `null`, or `d` |
| `containsKey(k)` | Check whether a key exists | `boolean` |
| `containsValue(v)` | Check whether any key maps to a value | `boolean` |
| `putIfAbsent(k, v)` | Insert if absent or mapped to `null` | Previous non-null value or `null` |
| `replace(k, v)` | Update an existing key only | Previous value or `null` |
| `replace(k, old, next)` | Update only if the old value matches | `boolean` |
| `remove(k)` | Delete a mapping | Previous value or `null` |
| `remove(k, v)` | Delete only if both key and value match | `boolean` |
| `size()` / `isEmpty()` | Count mappings / check for zero mappings | `int` / `boolean` |
| `clear()` | Remove all mappings | `void` |

# Java 8 Map Methods

| Method | When Does the Function Run? | Example |
| ------ | --------------------------- | ------- |
| `computeIfAbsent` | Key absent or value null | `groups.computeIfAbsent("Java", k -> new ArrayList<>()).add("Asha");` |
| `computeIfPresent` | Current value is non-null | `counts.computeIfPresent("tea", (k, v) -> v + 1);` |
| `compute` | Always, receiving the key and current value or null | `counts.compute("tea", (k, v) -> v == null ? 1 : v + 1);` |
| `merge` | Current value is non-null. Otherwise store the supplied non-null value directly | `counts.merge("tea", 1, Integer::sum);` |
| `replaceAll` | Once per mapping to replace each value | `counts.replaceAll((k, v) -> v * 2);` |
| `forEach` | Once per mapping to perform an action | `counts.forEach((k, v) -> System.out.println(k + "=" + v));` |

✔ A null result from the remapping function in `compute`, `computeIfPresent` or `merge` removes an existing mapping.  
✔ If the function in `computeIfAbsent` returns null, no new value is stored.

# Map Collection Views & Map.Entry

| Method | Return Type | Duplicate Elements | Best Use Case |
| ------ | ----------- | ------------------ | ------------- |
| `keySet()` | `Set<K>` | ❌ No | Process keys only |
| `values()` | `Collection<V>` | ✔ Yes | Process values only |
| `entrySet()` | `Set<Map.Entry<K, V>>` | ❌ No duplicate pairs | Read both key and value in one pass |

✔ These views reflect changes to the original map. Removing an entry through a supported view operation also removes the mapping.  
✔ Views do not support `add()` or `addAll()`. Use `put()` on a mutable map.  
✔ During iteration, `entry.getKey()` and `entry.getValue()` read the pair. Where supported, `entry.setValue(v)` updates the map.

```java
import java.util.*;

class MapDemo {
    public static void main(String[] args) {
        Map<String, Integer> counts = new LinkedHashMap<>();
        for (String word : List.of("tea", "coffee", "tea")) {
            counts.merge(word, 1, Integer::sum);
        }

        for (Map.Entry<String, Integer> entry : counts.entrySet()) {
            System.out.println(entry.getKey() + " = " + entry.getValue());
        }
        // tea = 2
        // coffee = 1

        Set<String> keys = counts.keySet();
        keys.remove("coffee");
        System.out.println(counts);                     // {tea=2}

        counts.put("milk", null);
        System.out.println(counts.getOrDefault("milk", 0));  // null
        System.out.println(counts.getOrDefault("water", 0)); // 0
    }
}
```

---

# ☕ SORTEDMAP (I) & NAVIGABLEMAP (I) — COMPLETE DETAILS

```text
SortedMap<K, V> extends Map<K, V>
─────────────────────────────────────────────────────────────────────────
Ordering     → Natural ordering of keys or a supplied Comparator
comparator() → Returns the comparator or null for natural ordering
firstKey()   → Lowest key  (throws NoSuchElementException if empty)
lastKey()    → Highest key (throws NoSuchElementException if empty)
headMap(to)  → Keys < to
tailMap(from)→ Keys >= from
subMap(a, b) → Keys >= a and < b

NavigableMap<K, V> extends SortedMap<K, V>
─────────────────────────────────────────────────────────────────────────
Example keys → 10, 20, 30, 40

lowerKey(20)    → 10     Greatest key strictly below 20
floorKey(20)    → 20     Greatest key less than or equal to 20
ceilingKey(20)  → 20     Smallest key greater than or equal to 20
higherKey(20)   → 30     Smallest key strictly above 20
higherKey(40)   → null   No matching key

lowerEntry / floorEntry / ceilingEntry / higherEntry → Return key-value pairs
firstEntry() / lastEntry()         → Read the first / last pair or null
pollFirstEntry() / pollLastEntry() → Remove and return the first / last pair or null
descendingMap()                    → Reverse-order view
navigableKeySet()                  → NavigableSet view of keys
subMap(10, false, 30, true)        → Keys 20 and 30 (exclude 10, include 30)
```

```java
import java.util.*;

class GradeDemo {
    public static void main(String[] args) {
        NavigableMap<Integer, String> grades = new TreeMap<>();
        grades.put(0, "F");
        grades.put(60, "C");
        grades.put(75, "B");
        grades.put(90, "A");

        // Find the highest qualifying threshold for a score of 82.
        System.out.println(grades.floorEntry(82).getValue()); // B
        System.out.println(grades.higherKey(82));             // 90

        SortedMap<Integer, String> middle = grades.subMap(60, 90);
        middle.put(75, "B+");
        System.out.println(grades.get(75));                   // B+
    }
}
```

✔ Range views are backed by the original map. Inserting a key outside the view's range throws `IllegalArgumentException`.  
✔ TreeMap treats two keys as the same when their comparison returns zero. Keep the ordering consistent with `equals()` to satisfy the Map contract.

---

# Java Map Implementations Detailed Comparison Table

| Feature / Facts | HashMap | LinkedHashMap | TreeMap | Hashtable | ConcurrentHashMap | ConcurrentSkipListMap |
| --------------- | ------- | ------------- | ------- | --------- | ----------------- | --------------------- |
| Introduced Version | JDK 1.2 | JDK 1.4 | JDK 1.2 | JDK 1.0 | JDK 1.5 | JDK 1.6 |
| Underlying DS | Hash table | Hash table + doubly linked list | Red-black tree | Hash table | Concurrent hash table | Concurrent skip list |
| Ordering | Unspecified | Insertion or access | Sorted keys | Unspecified | Unspecified | Sorted keys |
| Null Key | ✔ One | ✔ One | Only with a null-friendly comparator | ❌ No | ❌ No | ❌ No |
| Null Values | ✔ Yes | ✔ Yes | ✔ Yes | ❌ No | ❌ No | ❌ No |
| Thread Safe | ❌ No | ❌ No | ❌ No | ✔ Synchronized methods | ✔ Yes | ✔ Yes |
| Best Use Case | General lookup | Predictable iteration | Range queries | Legacy code | Shared lookups and updates | Concurrent range queries |

# Specialized Map Implementations

| Class | Important Internal Fact | Best Use Case |
| ----- | ----------------------- | ------------- |
| EnumMap | Array indexed by enum constants. Iterates in declaration order | One enum type as keys |
| WeakHashMap | Keys are weakly referenced. Entries can disappear after garbage collection if keys become weakly reachable | Metadata tied to the lifetime of an object |
| IdentityHashMap | Compares keys and values by reference identity (`==`). Departs from the usual Map equality contract | Tracking distinct objects during a deep copy |
| Properties | Extends Hashtable. Use `getProperty()` and `setProperty()` for strings | Application configuration |

# Time Complexity Table

| Operation | HashMap | LinkedHashMap | TreeMap | ConcurrentHashMap | ConcurrentSkipListMap |
| --------- | ------- | ------------- | ------- | ----------------- | --------------------- |
| get / containsKey | O(1) | O(1) | O(log n) | O(1) | O(log n) |
| put / remove | O(1) | O(1) | O(log n) | O(1) | O(log n) |
| containsValue | O(n + c) | O(n) | O(n) | O(n + c) | O(n) |
| Full iteration | O(n + c) | O(n) | O(n) | O(n + c) | O(n) |

`n` → Number of mappings. `c` → Hash table capacity. Hash operations assume well-distributed hashes and amortized insertion costs. Skip list costs are expected averages. Concurrent costs exclude contention.

# HashMap Important Internal Facts

```text
put(key, value) — OpenJDK 17
────────────────────────────────────────────────────────────────────────
       Calculate spread hash (null key → 0)
                         │
                         ▼
       Find bucket using (capacity - 1) & hash
                         │
            ┌────────────┴────────────┐
            ▼                         ▼
       Empty bucket              Occupied bucket
       Insert node               Search list / tree
                                      │
                         ┌────────────┴────────────┐
                         ▼                         ▼
                    Matching key              Different key
                    Replace value             Insert new node
                    Size unchanged            Size increases

Default capacity       → 16 buckets, allocated lazily
Default load factor    → 0.75
Resize threshold       → 16 × 0.75 = 12 (normally grows on the 13th distinct key)
Collision              → Different keys land in the same bucket
Treeification          → Adding to a list with 8 or more nodes can turn it
                         into a red-black tree if capacity is at least 64.
                         At smaller capacities, HashMap resizes instead.
```

✔ Equal keys must have equal hash codes. Different keys can share a hash code.  
✔ Keep fields used by `equals()` and `hashCode()` stable while a key is stored. Changing them can make the entry unreachable through `get()`.

# Map Important Interview Facts

| Question | Answer |
| -------- | ------ |
| How do you distinguish an absent key from a null value? | Check `containsKey(k)` when `get(k)` returns null. |
| Does replacing a key change insertion order? | In insertion-order LinkedHashMap, replacing a value keeps the original position. |
| How do you maintain access order? | Use `new LinkedHashMap<>(16, 0.75f, true)`. A successful `get()` moves the entry to the most recently accessed end. |
| Does access order automatically limit cache size? | ❌ No. Override `removeEldestEntry()` to enforce a size limit. |
| Is a separate get followed by put atomic? | ❌ No. For a shared counter, use `ConcurrentHashMap.merge(key, 1, Integer::sum)`. |
| How do concurrent iterators behave? | ConcurrentHashMap iterators are weakly consistent. They may reflect updates during traversal. |
| How do you create an unmodifiable map? | Java 9 added `Map.of()` and `Map.ofEntries()`. Both reject nulls and duplicate keys. |
| How does `Map.copyOf(map)` differ from `Collections.unmodifiableMap(map)`? | Java 10's `copyOf` captures the mappings and rejects nulls. The wrapper reflects later changes to the backing map. Neither deep-copies mutable values. |
