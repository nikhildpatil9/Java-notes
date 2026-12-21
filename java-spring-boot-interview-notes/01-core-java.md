# Core Java and collections

**What is the difference between `==`, `equals()`, and `hashCode()`?** For references, `==` tests identity. `equals()` defines logical equality when overridden. Equal objects must have equal hash codes. Unequal objects may collide. Override both together and keep the fields used by both stable while a key is in a map.

**Why can two strings compare equal using `==`?** Identical literals and string-valued compile-time constants can refer to the same interned object. `new String("abc")` creates a separate object. Use `equals()` for content. `intern()` returns a canonical reference. String immutability also makes shared values safe to reuse and keeps content-based keys stable.

**How does `HashMap.put()` work?** It derives a bucket from the key hash, checks candidate entries for an equal key, and replaces the value or inserts a new entry. A collision puts distinct keys in the same bucket. Modern OpenJDK implementations can convert long bins to trees when the table is sufficiently large. Resizing redistributes entries once the map crosses the resize threshold. State the usual expected constant-time lookup under good distribution and distinguish implementation details from the API contract.

![HashMap lookup and collision handling](images/hashmap.svg)

**What happens when a map key changes after insertion?** If its hash or equality changes, a lookup may search the wrong bucket or no longer match the entry. The old entry can remain allocated. Prefer immutable keys, such as a record whose equality-relevant components are immutable.

| Type | Use it when |
| --- | --- |
| `ArrayList` | You need indexed reads and efficient appends. Middle insertions shift elements. |
| `LinkedList` | You already hold an iterator and need local insertions or removals. Indexed access traverses nodes. |
| `ArrayDeque` | You need a stack or queue with efficient operations at both ends. |
| `HashSet` | You need uniqueness via equality and hashing. |
| `LinkedHashMap` | You need predictable insertion order or optional access order. |
| `TreeMap` | You need sorted keys, range queries, or neighboring keys. Comparison defines key equivalence for the map. |
| `ConcurrentHashMap` | Multiple threads need to read and update shared mappings. |

**How should a shared map be updated?** `ConcurrentHashMap` offers atomic per-key operations such as `compute`, `merge`, and `putIfAbsent`. A sequence of separate thread-safe operations can still race. Null keys and values are disallowed. Keep mapping functions short, and use separate coordination for invariants across keys.

**How do iterators behave during mutation?** A typical `ArrayList` iterator detects unexpected structural changes on a best-effort basis. `ConcurrentHashMap` iterators are weakly consistent and can reflect some updates. `CopyOnWriteArrayList` iterators observe a snapshot and suit read-heavy, write-light workloads.

**When do you use `Comparable` vs `Comparator`?** Use `Comparable` for a type's natural order and `Comparator` for alternate orders. A tie in a sorted set can collapse distinct objects, so check consistency with equality.

**What does PECS mean?** Use `? extends T` to read from a producer and `? super T` to write to a consumer. For example, a copy method reads from `List<? extends T>` and writes into `List<? super T>`.

**How do checked and unchecked exceptions differ?** Checked exceptions must be caught or declared. Runtime exceptions have no such compiler requirement. Catch at a boundary that can recover or translate the failure, and keep the original cause. Try-with-resources closes `AutoCloseable` resources in reverse declaration order and keeps cleanup failures as suppressed exceptions when the body already failed.

**Why do stream operations appear to do nothing until a terminal operation?** Intermediate operations are lazy. A terminal operation drives execution and may short-circuit. Use `map` for one result per input, `flatMap` to flatten nested results, and collectors for grouping or aggregation. Parallel streams work best for sufficiently large, splittable CPU work with associative reductions and no shared mutable state.
