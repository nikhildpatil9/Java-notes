# ☕ Java Collections Interview Questions & Answers

**Java 17 · 50 questions · 3 coding exercises**

[Collection diagrams](notes.md) · [Method reference](methods.md) · [Coding exercises](#coding-exercises)

For a quick revision, start with the selection table. For a mock interview, cover each answer, choose a data structure and explain which operation drives your choice.

| Interview requirement | Starting choice | Follow-up to expect |
| --- | --- | --- |
| Frequent indexed reads | `ArrayList` | What happens when the array fills? |
| Unique elements in first-seen order | `LinkedHashSet` | Does a duplicate move to the end? |
| Find the nearest lower price | `TreeMap` | Should an exact match count? |
| FIFO work queue or LIFO undo history | `ArrayDeque` | Which end do you remove from? |
| Keep the largest k scores | `PriorityQueue` | Why keep the smallest retained score at the head? |
| Count words | `HashMap` | What happens on a hash collision? |
| Update a shared count | `ConcurrentHashMap` | Is a read followed by a write atomic? |
| Slow a producer when its buffer fills | `ArrayBlockingQueue` | Should the producer wait, time out or reject work? |

## 1–7 · Framework fundamentals

### 1. How do the main interfaces fit together?

```text
Iterable
└── Collection
    ├── List                 positions, duplicates
    ├── Set                  uniqueness
    │   └── SortedSet → NavigableSet
    └── Queue                head selected by a policy
        ├── Deque            operations at both ends
        └── BlockingQueue    operations that can wait

Map                          one value per key
├── SortedMap → NavigableMap
└── ConcurrentMap
```

This is a simplified Java 17 interface hierarchy. A class can implement several branches. For example, `LinkedList` implements both `List` and `Deque`.

### 2. How do Collection, Collections and the Collections Framework differ?

`Collection<E>` defines operations on a group of elements. `Collections` supplies static utilities such as `reverse`, `sort` and `synchronizedList`. The framework includes the interfaces, implementations and algorithms, including maps.

### 3. Why does Map have a separate hierarchy?

A map associates a key with a value. Iterating it requires a choice. Use `keySet()` for keys, `values()` for values or `entrySet()` for pairs. Values can repeat, so `values()` returns a `Collection<V>`.

### 4. When would you prefer an array?

Use an array for a fixed length or primitive storage such as `int[]`. A `List<Integer>` uses boxed values and offers collection operations. Whether the list can grow depends on its implementation.

### 5. Can an implementation reject add or remove?

Yes. Some operations are optional. For example, `List.of("A").add("B")` compiles but throws `UnsupportedOperationException`. Use `new ArrayList<>(source)` when the caller needs a resizable copy.

### 6. Why declare List<String> names = new ArrayList<>()?

The declared type expresses what callers need. They can use list operations without depending on array-specific details. Use a narrower contract such as `Deque` if callers specifically need both ends.

### 7. Why can't a List<Integer> be assigned to List<Number>?

That assignment would let someone insert a `Double` into the integer list. For a numeric source use `List<? extends Number>`. For a destination that accepts integers use `List<? super Integer>`. Remember **producer extends, consumer super**.

## 8–16 · Lists, capacity and views

[ArrayList diagram](images/jdk17/ArrayList.png) · [LinkedList diagram](images/jdk17/LinkedList.png) · [Vector diagram](images/jdk17/Vector.png)

### 8. How do size and capacity differ?

`new ArrayList<>(100)` reserves room for 100 references and contains zero elements. Calling `get(0)` throws `IndexOutOfBoundsException` until an element is added. `ensureCapacity` can reserve space without changing size.

### 9. How does a default ArrayList grow?

For individual appends, OpenJDK 17 typically follows this sequence.

```text
new ArrayList<>() → first add → 11th add → 16th add → 23rd add
backing slots   0          10         15         22         33
```

Growth allocates a larger array and copies references. A single resize costs O(n), while appending costs O(1) amortized. The exact growth factor is an implementation detail. [OpenJDK ArrayList source](https://github.com/openjdk/jdk17u/blob/master/src/java.base/share/classes/java/util/ArrayList.java)

### 10. Is LinkedList always faster for insertion?

No. Ask **how the insertion position is found**. A linked list can splice a node in O(1) once a list iterator is in position. Finding a middle index first costs O(n).

| Operation | ArrayList | LinkedList |
| --- | --- | --- |
| Read by index | O(1) | O(n) worst case |
| Append | O(1) amortized | O(1) |
| Remove first | O(n) | O(1) |
| Insert at a known middle index | O(n) shifts | O(n) traversal |
| Insert at an already positioned middle iterator | O(n) shifts | O(1) |

### 11. Why can an indexed loop over LinkedList be slow?

Each `get(i)` starts a new traversal from the nearer end. Reading every index this way costs O(n²). A for-each loop advances an iterator once per element and takes O(n).

### 12. What does RandomAccess tell an algorithm?

It is a marker interface with no methods. It signals that indexed access is fast. An algorithm can choose indexed traversal for an `ArrayList` and iterator traversal for a `LinkedList`.

### 13. How do ArrayList and Vector differ?

Both use arrays. `Vector` synchronizes individual operations and normally doubles its capacity unless configured with a positive increment. `ArrayList` has no built-in synchronization. Even with `Vector`, a check followed by an update can race.

### 14. What does remove(1) do to [10, 20, 1]?

For a mutable `List<Integer>`, the primitive argument selects `remove(int index)`. It returns 20 and leaves `[10, 1]`. Starting from the original list, `remove(Integer.valueOf(1))` selects the object overload, returns true and leaves `[10, 20]`.

### 15. Which list factories create views and which create copies?

| Expression | Replace an element | Add or remove | Later source changes visible? |
| --- | --- | --- | --- |
| `Arrays.asList(array)` | Yes | No | Yes, backed by the array |
| `Collections.unmodifiableList(list)` | No | No | Yes, backed by the list |
| `List.copyOf(list)` | No | No | No structural changes |
| `new ArrayList<>(list)` | Yes | Yes | No structural changes |
| `List.of("A", "B")` | No | No | No backing list supplied |

`List.of` and `List.copyOf` reject nulls. A shallow copy still shares mutable element objects. Also, `Arrays.asList(new int[]{1, 2})` creates a one-element `List<int[]>`.

### 16. Does subList copy elements?

`list.subList(1, 3)` is a backed view of positions 1 and 2. On a mutable list, `list.subList(1, 3).clear()` removes that range from the original. Structural changes through the original list outside the view make subsequent view behavior undefined. Copy the view if it must live independently.

## 17–23 · Sets and ordering

[HashSet diagram](images/jdk17/HashSet.png) · [TreeSet diagram](images/jdk17/TreeSet.png)

### 17. How would you choose a set?

| Set | Iteration | Lookup | Null |
| --- | --- | --- | --- |
| `HashSet` | Unspecified | Average O(1) | One allowed |
| `LinkedHashSet` | Insertion order | Average O(1) | One allowed |
| `TreeSet` | Sorted | O(log n) | Requires a comparator that supports null |

### 18. How does HashSet detect a duplicate?

OpenJDK stores each element as a key in a backing `HashMap` with a shared placeholder value. Adding an equal key again returns false and leaves the size unchanged.

### 19. How do you remove duplicates while preserving first occurrence?

`new ArrayList<>(new LinkedHashSet<>(items))` converts `[B, A, B, C]` to `[B, A, C]`. Reinserting B leaves its original position unchanged. Expected time is O(n).

### 20. How do Comparable and Comparator differ?

`Comparable<T>.compareTo` defines a type's natural ordering. A `Comparator<T>` supplies an external rule. Use `Comparator.comparing(Employee::name).thenComparingInt(Employee::id)` when employees with the same name must remain distinct by ID.

### 21. Why might a TreeSet keep only one of two unequal objects?

A comparison result of zero makes the objects equivalent for the tree. A comparator based only on string length treats `"cat"` and `"dog"` as the same entry. Add a tie-breaker when both must survive. Keep ordering consistent with equality to satisfy the Set contract.

### 22. What is the difference between sorted and navigable collections?

Sorted collections support ordered traversal and ranges. Navigable collections also find nearest matches. Given `[10, 20, 30]` and a search key of 20,

```text
lower(20)   → 10     floor(20)   → 20
higher(20)  → 30     ceiling(20) → 20
```

Use `floorEntry(score)` on a `TreeMap` to find the highest qualifying grade threshold. Handle null when no threshold qualifies.

### 23. When would you use EnumSet or EnumMap?

Use them when the element or key domain is a single enum type. `EnumSet` uses bits for membership. `EnumMap` stores values in an array indexed by enum constants. Both traverse in declaration order.

## 24–34 · Hashing and maps

[HashMap diagram](images/jdk17/HashMap.png) · [LinkedHashMap diagram](images/jdk17/LinkedHashMap.png) · [TreeMap diagram](images/jdk17/TreeMap.png)

### 24. Walk through a HashMap lookup.

```text
key → spread hash → bucket index → compare candidate keys
                                   ├── match → value
                                   └── no match → null
```

OpenJDK 17 computes the index with `(tableLength - 1) & hash`. Candidates with matching hashes are checked by identity or equality. Good hash distribution gives average O(1) lookup.

### 25. What contract connects equals and hashCode?

Equal objects must have equal hash codes. Unequal objects can share a hash code. If equality uses an employee ID but hashing uses object identity, a lookup using a second equal employee can miss the stored entry.

### 26. Why should map keys have stable equality?

Suppose a customer's email participates in the hash. Changing it after insertion can direct the next lookup to another bucket. Prefer an immutable ID as the key. If a key must change, remove it before mutation and insert it again afterward.

### 27. How do capacity and load factor affect resizing?

For a default OpenJDK 17 `HashMap` with well-distributed keys,

```text
16 buckets × 0.75 load factor = 12 mappings before normal growth
12 mappings + overwrite an existing key → still 12
12 mappings + insert a new key          → 13 mappings, 32 buckets
```

Capacity counts buckets. Size counts mappings. The default table is allocated lazily. Oversizing also has a cost because iteration scans the table as well as its entries.

### 28. Does a bucket become a tree as soon as it holds eight entries?

That shortcut misses two conditions. In the ordinary OpenJDK 17 `put` path, adding to a chain already containing eight nodes can request treeification. A table smaller than 64 buckets grows instead. These thresholds belong to the implementation. [OpenJDK HashMap source](https://github.com/openjdk/jdk17u/blob/master/src/java.base/share/classes/java/util/HashMap.java)

### 29. Which map fits which query?

| Map | Best fit | Typical key lookup |
| --- | --- | --- |
| `HashMap` | Direct lookup with no order requirement | Average O(1) |
| `LinkedHashMap` | Predictable insertion or access order | Average O(1) |
| `TreeMap` | Sorted keys, ranges and nearest matches | O(log n) |
| `ConcurrentHashMap` | Concurrent per-key updates | Typically O(1) with good hashes |

### 30. How can get return null for a present key?

A `HashMap` allows a null key and null values. After `map.put("A", null)`, both `get("A")` and `get("B")` can return null. Use `containsKey` to distinguish them. `getOrDefault("A", 5)` still returns null.

### 31. When should you use putIfAbsent, computeIfAbsent or merge?

| Need | Expression | Effect |
| --- | --- | --- |
| Supply an existing value | `map.putIfAbsent(k, v)` | Writes if missing or mapped to null |
| Build a group on demand | `groups.computeIfAbsent(k, x -> new ArrayList<>()).add(v)` | Creates a list when needed and appends |
| Accumulate a count | `counts.merge(k, 1, Integer::sum)` | Starts at 1 or increments |

If a merge function returns null, the existing mapping is removed. Atomicity depends on the map implementation.

### 32. How would you implement a small LRU cache?

Use `new LinkedHashMap<>(16, 0.75f, true)` for access order. Override `removeEldestEntry` to return `size() > limit`. With a limit of two, inserting A and B, reading A, then inserting C evicts B. Access order alone does not enforce a capacity limit.

### 33. Do changes to keySet affect the original map?

Yes. Removing a key through the backed view removes the mapping if supported. Use `entrySet()` when you need both keys and values in one pass. Copy keys with `new HashSet<>(map.keySet())` to obtain an independent set.

### 34. When are IdentityHashMap and WeakHashMap useful?

`IdentityHashMap` compares references with `==`. It can track objects during graph copying even when distinct objects compare equal. `WeakHashMap` lets entries disappear after keys become weakly reachable and are collected. A strong reference from a value back to its key can prevent that cleanup.

## 35–41 · Queues, stacks and heaps

[Queue diagram](images/jdk17/Queue.png) · [Deque diagram](images/jdk17/Deque.png) · [PriorityQueue diagram](images/jdk17/PriorityQueue.png)

### 35. Does every Queue follow FIFO?

No. A FIFO queue removes the earliest arrival. A priority queue selects the head by priority. Ask which item should leave next before choosing an implementation.

```text
FIFO     offer(D) → rear [ D | C | B | A ] front → poll() returns A
LIFO     push(D)  →  top [ D | C | B | A ]       → pop()  returns D
```

### 36. How do the paired Queue methods handle failure?

| Operation | Throws on full or empty | Returns a special result |
| --- | --- | --- |
| Insert when full | `add(e)` | `offer(e)` returns false |
| Remove when empty | `remove()` | `poll()` returns null |
| Inspect when empty | `element()` | `peek()` returns null |

This explains why null elements are a poor fit for queues. An insertion can still throw for an invalid element.

### 37. How can the same ArrayDeque act as a queue and a stack?

For FIFO, use `offerLast` and `pollFirst`. For LIFO, use `push` and `pop`, both at the first end. `ArrayDeque` uses a resizable circular array, rejects nulls and provides amortized O(1) end operations. Prefer it for a local stack over legacy `Stack`.

### 38. Why does printing a PriorityQueue sometimes show unsorted values?

The heap guarantees the head is a least element under the comparator. Its iterator does not promise sorted order. Repeatedly poll a copy for ordered output while preserving the original. `peek` costs O(1), while insertion and head removal cost O(log n).

### 39. How do you keep the largest k values in a stream?

Maintain a min-heap of at most k retained elements. Insert each value and remove the minimum when size exceeds k. The smallest retained value is the cutoff. This takes O(n log(k + 1)) time and O(k) extra space for positive k.

### 40. How does BlockingQueue handle a full buffer?

`put` waits for room, `offer` returns false immediately and timed `offer` waits up to a limit. On an empty queue, `take` waits for data. Waiting operations can throw `InterruptedException`. Propagate it or restore the interrupt flag when appropriate.

### 41. Which queue can prevent a producer from running too far ahead?

| Type | Storage | Interview use case |
| --- | --- | --- |
| `ArrayBlockingQueue` | Fixed capacity | Bound the buffer |
| `LinkedBlockingQueue` | Optional bound, default `Integer.MAX_VALUE` | Choose an explicit bound for backpressure |
| `SynchronousQueue` | Zero slots | Direct producer-to-consumer handoff |
| `PriorityBlockingQueue` | Logically unbounded | Wait for prioritized work, no capacity-based backpressure |

## 42–50 · Iteration and concurrency

[Iterator diagram](images/jdk17/Iterator.png) · [ConcurrentHashMap diagram](images/jdk17/ConcurrentHashMap.png)

### 42. How do Enumeration, Iterator and ListIterator differ?

`Enumeration` is a legacy forward cursor. `Iterator` supports forward traversal and optional removal. `ListIterator` adds reverse traversal, positions and optional insertion or replacement.

### 43. How can one thread cause ConcurrentModificationException?

A for-each loop uses an iterator. Directly adding or removing elements from the underlying `ArrayList` during that loop can invalidate the iterator. Detection is best effort. Never depend on the exception for correctness.

### 44. How do you safely remove matching elements during traversal?

For a mutable `ArrayList<Integer>`, use `numbers.removeIf(x -> x < 0)`. When removal depends on traversal state, call `iterator.remove()` after `next()` if supported. Calling it twice for the same returned element is illegal.

### 45. Is “fail-safe iterator” a precise Java term?

Describe the actual guarantee instead.

| Behavior | Example | What the iterator sees |
| --- | --- | --- |
| Fail-fast | `ArrayList` | Can detect unexpected structural changes and throw |
| Snapshot | `CopyOnWriteArrayList` | Array contents captured at iterator creation |
| Weakly consistent | `ConcurrentHashMap` | May reflect some concurrent updates without a fixed snapshot |

### 46. How do you iterate a synchronized list?

Use the wrapper for all access and hold its monitor for the entire traversal.

```java
List<String> names = Collections.synchronizedList(new ArrayList<>());
synchronized (names) {
    for (String name : names) {
        System.out.println(name);
    }
}
```

Individual synchronized calls leave gaps between operations. Iterating a synchronized map view similarly requires locking the map wrapper.

### 47. When does CopyOnWriteArrayList make sense?

A listener registry with many traversals and rare registrations is a good candidate. Writes usually copy the backing array. Existing iterators retain their snapshot and reject iterator mutation. Mutable objects inside the snapshot remain shared.

### 48. How does ConcurrentHashMap differ from Hashtable?

Both reject null keys and values. `Hashtable` synchronizes individual methods using a shared monitor. `ConcurrentHashMap` allows retrievals that generally do not block and supports concurrent updates. Java 17 uses finer-grained coordination. A fixed set of 16 segments is an outdated explanation.

### 49. Is counts.put(k, counts.getOrDefault(k, 0) + 1) thread-safe on ConcurrentHashMap?

Two threads can both read 4 and both write 5. One increment is lost. Use `counts.merge(k, 1, Integer::sum)` for an atomic update of that key. This does not make changes to several keys one transaction.

### 50. Does a concurrent map automatically protect its stored lists?

No. In `groups.computeIfAbsent(k, x -> new ArrayList<>()).add(v)`, a `ConcurrentHashMap` safely establishes the mapping. The following `add` still mutates an ordinary list. If FIFO semantics work, use a `ConcurrentLinkedQueue` as the value. If updates must coordinate with key removal, design a shared locking or per-key update strategy.

## Coding exercises

Try each problem before reading the solution. The three methods run together as one Java 17 file.

| Problem | Example | What to explain |
| --- | --- | --- |
| Count words in first-seen order | tea, coffee, tea → {tea=2, coffee=1} | Why insertion order matters |
| Find the first repeated value encountered | 4, 2, 2, 4 → 2 | Why checking the result of add avoids a second lookup |
| Return the largest k scores in descending order | 8, 1, 8, 5 with k=3 → [8, 8, 5] | Why duplicates must survive |

```java
import java.util.*;

class CollectionsPractice {
    static Map<String, Integer> countWords(List<String> words) {
        Map<String, Integer> counts = new LinkedHashMap<>();
        for (String word : words) {
            counts.merge(word, 1, Integer::sum);
        }
        return counts;
    }

    static OptionalInt firstRepeat(int[] values) {
        Set<Integer> seen = new HashSet<>();
        for (int value : values) {
            if (!seen.add(value)) return OptionalInt.of(value);
        }
        return OptionalInt.empty();
    }

    static List<Integer> largest(int[] scores, int k) {
        if (k <= 0) return List.of();
        Queue<Integer> heap = new PriorityQueue<>();
        for (int score : scores) {
            heap.offer(score);
            if (heap.size() > k) heap.poll();
        }
        List<Integer> result = new ArrayList<>(heap);
        result.sort(Comparator.reverseOrder());
        return result;
    }

    public static void main(String[] args) {
        System.out.println(countWords(List.of("tea", "coffee", "tea")));
        System.out.println(firstRepeat(new int[]{4, 2, 2, 4}).orElseThrow());
        System.out.println(largest(new int[]{8, 1, 8, 5}, 3));
        assert countWords(List.of()).isEmpty();
        assert firstRepeat(new int[]{1, 2, 3}).isEmpty();
        assert largest(new int[]{3}, 0).isEmpty();
        assert largest(new int[]{-5, -1}, 5).equals(List.of(-1, -5));
    }
}
```

Save as `CollectionsPractice.java` and run `java -ea CollectionsPractice.java` to enable the edge-case assertions. The first two algorithms take O(n) expected time and O(u) space for u unique items. The heap solution sorts only the retained scores.

## Sources and further reading

- [GeeksforGeeks Java Collections interview questions](https://www.geeksforgeeks.org/java/java-collections-interview-questions/) informed the interview topic selection.
- Oracle's Java 17 documentation covers [Collection](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html), [List](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html), [ArrayList](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/ArrayList.html) and [Collections](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collections.html).
- For ordering and storage, review [HashMap](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/HashMap.html), [TreeMap](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/TreeMap.html) and [PriorityQueue](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/PriorityQueue.html).
- For concurrent behavior, review [BlockingQueue](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/BlockingQueue.html), [CopyOnWriteArrayList](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/CopyOnWriteArrayList.html) and [ConcurrentHashMap](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html).
