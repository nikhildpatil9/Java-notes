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

## How to run the examples

Each question has its own example. Paste **one** example inside this Java 17 template. Save it as `Demo.java` and run `java -ea Demo.java`. The `-ea` option enables assertions. A successful assertion stays silent. The comments explain the expected state and any deliberately invalid calls stay commented out.

```java
import java.util.*;
import java.util.concurrent.*;

class Demo {
    public static void main(String[] args) throws Exception {
        // Paste one example here.
    }
}
```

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

**Worked example**

```java
// One object can satisfy several interfaces. Both references point to the same nodes.
LinkedList<String> jobs = new LinkedList<>();
List<String> byPosition = jobs;
Deque<String> byEnd = jobs;
byPosition.add("build");
byEnd.addFirst("test");          // Insert before build through the deque reference.
assert byPosition.get(0).equals("test");
// The declared type controls which methods the compiler accepts.
// byPosition.addFirst("run") would fail to compile on Java 17.
```

### 2. How do Collection, Collections and the Collections Framework differ?

`Collection<E>` defines operations on a group of elements. `Collections` supplies static utilities such as `reverse`, `sort` and `synchronizedList`. The framework includes the interfaces, implementations and algorithms, including maps.

**Worked example**

```java
// Collection is the contract. ArrayList supplies the storage.
Collection<Integer> marks = new ArrayList<>();
Collections.addAll(marks, 70, 90, 80);  // Static helper adds each value.
int best = Collections.max(marks);     // Scans once without rearranging marks.
assert best == 90 && marks.size() == 3;
// max needs only a Collection. reverse needs positions, so it requires a List.
// Collections.reverse(marks) fails at compile time with this declared type.
```

### 3. Why does Map have a separate hierarchy?

A map associates a key with a value. Iterating it requires a choice. Use `keySet()` for keys, `values()` for values or `entrySet()` for pairs. Values can repeat, so `values()` returns a `Collection<V>`.

**Worked example**

```java
// Each employee ID has one department. Several IDs can share a department.
Map<Integer, String> staff = new LinkedHashMap<>();
staff.put(101, "Sales");
staff.put(102, "Sales");
assert staff.keySet().size() == 2;
assert Collections.frequency(staff.values(), "Sales") == 2;
for (Map.Entry<Integer, String> pair : staff.entrySet()) {
    System.out.println(pair.getKey() + " -> " + pair.getValue());
}
// Prints 101 -> Sales, then 102 -> Sales because LinkedHashMap preserves insertion order.
// The entry already carries the value, so no second lookup is needed.
```

### 4. When would you prefer an array?

Use an array for a fixed length or primitive storage such as `int[]`. A `List<Integer>` uses boxed values and offers collection operations. Whether the list can grow depends on its implementation.

**Worked example**

```java
// A sensor always returns three readings. An array already has three positions.
int[] readings = new int[3];
assert readings[1] == 0;               // Primitive int slots start at zero.
readings[1] = 42;
// A list can represent just the readings received so far.
List<Integer> received = new ArrayList<>(3);
assert received.isEmpty();             // Reserving space creates no elements.
received.add(readings[1]);             // Java boxes the int into an Integer.
assert received.size() == 1 && received.get(0) == 42;
// A List<Integer> can also contain null if its implementation allows it.
// Unboxing that null into an int would throw NullPointerException.
```

### 5. Can an implementation reject add or remove?

Yes. Some operations are optional. For example, `List.of("A").add("B")` compiles but throws `UnsupportedOperationException`. Use `new ArrayList<>(source)` when the caller needs a resizable copy.

**Worked example**

```java
// The method exists on List, so the compiler accepts the call.
List<String> preset = List.of("read");
try {
    preset.add("write");               // The runtime implementation rejects mutation.
    throw new AssertionError("Expected an unmodifiable list");
} catch (UnsupportedOperationException expected) {
    assert preset.size() == 1;         // The failed call leaves the preset intact.
}
List<String> editable = new ArrayList<>(preset);
editable.add("write");                 // The new list has independent storage.
assert editable.size() == 2 && preset.size() == 1;
```

### 6. Why declare `List<String> names = new ArrayList<>()`?

The declared type expresses what callers need. They can use list operations without depending on array-specific details. Use a narrower contract such as `Deque` if callers specifically need both ends.

**Worked example**

```java
// Keep the method independent of the storage strategy.
class Report {
    String first(List<String> rows) {
        return rows.isEmpty() ? "(empty)" : rows.get(0);
    }
}
Report report = new Report();
assert report.first(new ArrayList<>(List.of("A"))).equals("A");
assert report.first(new LinkedList<>(List.of("B"))).equals("B");
// Both support indexed access. A parameter of type Collection would hide get().
// Requiring ArrayList instead would unnecessarily exclude LinkedList.
```

### 7. Why can't a `List<Integer>` be assigned to `List<Number>`?

That assignment would let someone insert a `Double` into the integer list. For a numeric source use `List<? extends Number>`. For a destination that accepts integers use `List<? super Integer>`. Remember **producer extends, consumer super**.

**Worked example**

```java
// The source could be a List<Integer>, List<Double> or another numeric list.
List<? extends Number> source = List.of(10, 20);
Number value = source.get(0);          // Every possible element is a Number.
// source.add(3.5) would be unsafe if the actual list stored integers.
List<Number> numbers = new ArrayList<>();
List<? super Integer> destination = numbers;
destination.add(42);                   // Every allowed destination accepts Integer.
Object readBack = destination.get(0);  // It might also hold other kinds of objects.
assert value.intValue() == 10 && readBack.equals(42);
// A List<Object> is also a valid destination. That explains the Object read type.
```

## 8–16 · Lists, capacity and views

[ArrayList diagram](images/jdk17/ArrayList.png) · [LinkedList diagram](images/jdk17/LinkedList.png) · [Vector diagram](images/jdk17/Vector.png)

### 8. How do size and capacity differ?

`new ArrayList<>(100)` reserves room for 100 references and contains zero elements. Calling `get(0)` throws `IndexOutOfBoundsException` until an element is added. `ensureCapacity` can reserve space without changing size.

**Worked example**

```java
// Capacity is room for future elements. Only size determines valid indexes.
ArrayList<String> seats = new ArrayList<>(100);
seats.ensureCapacity(200);             // Ask for space ahead of a large import.
assert seats.size() == 0;
// seats.set(0, "A") would fail because set only replaces an existing element.
seats.add("A");                        // Creates index 0.
String old = seats.set(0, "B");        // Replaces A without increasing size.
assert old.equals("A") && seats.size() == 1;
seats.trimToSize();                    // Release unused room after the import.
assert seats.get(0).equals("B");       // Trimming preserves the contents.
```

### 9. How does a default ArrayList grow?

For individual appends, OpenJDK 17 typically follows this sequence.

```text
new ArrayList<>() → first add → 11th add → 16th add → 23rd add
backing slots   0          10         15         22         33
```

Growth allocates a larger array and copies references. A single resize costs O(n), while appending costs O(1) amortized. The exact growth factor is an implementation detail. [OpenJDK ArrayList source](https://github.com/openjdk/jdk17u/blob/master/src/java.base/share/classes/java/util/ArrayList.java)

**Worked example**

```java
// This trace uses the no-argument constructor and one append per iteration.
ArrayList<Integer> ids = new ArrayList<>();
for (int i = 1; i <= 23; i++) {
    ids.add(i);
    // In OpenJDK 17 the first add allocates space for ten references.
    // The 11th copies ten references into 15 slots. The 16th grows to 22.
    // The 23rd grows to 33. Existing Integer objects are not cloned.
}
assert ids.size() == 23 && ids.get(0) == 1;
// size() exposes 23, not the internal array length. There is no capacity() here.
// If the final count is known, new ArrayList<>(23) avoids repeated growth.
```

### 10. Is LinkedList always faster for insertion?

No. Ask **how the insertion position is found**. A linked list can splice a node in O(1) once a list iterator is in position. Finding a middle index first costs O(n).

| Operation | ArrayList | LinkedList |
| --- | --- | --- |
| Read by index | O(1) | O(n) worst case |
| Append | O(1) amortized | O(1) |
| Remove first | O(n) | O(1) |
| Insert at a known middle index | O(n) shifts | O(n) traversal |
| Insert at an already positioned middle iterator | O(n) shifts | O(1) |

**Worked example**

```java
// Position the cursor once, between A and D.
LinkedList<String> letters = new LinkedList<>(List.of("A", "D"));
ListIterator<String> cursor = letters.listIterator(1);
cursor.add("B");                      // A B | D    The cursor now follows B.
cursor.add("C");                      // A B C | D  No new index search.
assert letters.equals(List.of("A", "B", "C", "D"));
// Repeating list.add(middleIndex, value) would locate the node each time.
// An ArrayList iterator avoids the search but still shifts the suffix.
```

### 11. Why can an indexed loop over LinkedList be slow?

Each `get(i)` starts a new traversal from the nearer end. Reading every index this way costs O(n²). A for-each loop advances an iterator once per element and takes O(n).

**Worked example**

```java
// With five nodes, get(0)..get(4) take 0, 1, 2, 1 and 0 link hops.
List<Integer> items = new LinkedList<>(List.of(2, 4, 6, 8, 10));
int indexed = 0;
for (int i = 0; i < items.size(); i++) {
    indexed += items.get(i);           // Each call starts again from an end.
}
int sequential = 0;
for (int item : items) {
    sequential += item;                // One iterator remembers its current node.
}
assert indexed == 30 && sequential == indexed;
// The sums agree. Doubling a large list roughly quadruples the indexed work.
```

### 12. What does RandomAccess tell an algorithm?

It is a marker interface with no methods. It signals that indexed access is fast. An algorithm can choose indexed traversal for an `ArrayList` and iterator traversal for a `LinkedList`.

**Worked example**

```java
List<Integer> array = new ArrayList<>(List.of(3, 4));
List<Integer> nodes = new LinkedList<>(array);
assert array instanceof RandomAccess;
assert !(nodes instanceof RandomAccess);
for (List<Integer> input : List.of(array, nodes)) {
    int sum = 0;
    if (input instanceof RandomAccess) {
        for (int i = 0; i < input.size(); i++) sum += input.get(i);
    } else {
        for (int x : input) sum += x;   // Avoid repeated node searches.
    }
    assert sum == 7;
}
// For a simple sum, a for-each loop works well for both.
// The marker matters when choosing between genuinely different algorithms.
```

### 13. How do ArrayList and Vector differ?

Both use arrays. `Vector` synchronizes individual operations and normally doubles its capacity unless configured with a positive increment. `ArrayList` has no built-in synchronization. Even with `Vector`, a check followed by an update can race.

**Worked example**

```java
Vector<Integer> v = new Vector<>(2);   // Start with two slots, default growth.
v.add(10);
v.add(20);
assert v.capacity() == 2;
v.add(30);                             // Full vector doubles its capacity.
assert v.size() == 3 && v.capacity() == 4;
synchronized (v) {
    if (!v.contains(40)) v.add(40);    // Hold one lock across both calls.
}
// Without the outer lock two writers could both observe that 40 is absent.
// If uniqueness is the main requirement, consider a concurrent set.
```

### 14. What does remove(1) do to [10, 20, 1]?

For a mutable `List<Integer>`, the primitive argument selects `remove(int index)`. It returns 20 and leaves `[10, 1]`. Starting from the original list, `remove(Integer.valueOf(1))` selects the object overload, returns true and leaves `[10, 20]`.

**Worked example**

```java
List<Integer> data = new ArrayList<>(List.of(10, 20, 1));
int removed = data.remove(1);          // int argument selects index 1.
assert removed == 20 && data.equals(List.of(10, 1));
boolean found = data.remove(Integer.valueOf(1)); // Selects remove(Object).
assert found && data.equals(List.of(10));
boolean again = data.remove(Integer.valueOf(1));
assert !again;                         // Missing value returns false.
// At this point remove(1) would throw because only index 0 exists.
```

### 15. Which list factories create views and which create copies?

| Expression | Replace an element | Add or remove | Later source changes visible? |
| --- | --- | --- | --- |
| `Arrays.asList(array)` | Yes | No | Yes, backed by the array |
| `Collections.unmodifiableList(list)` | No | No | Yes, backed by the list |
| `List.copyOf(list)` | No | No | No structural changes |
| `new ArrayList<>(list)` | Yes | Yes | No structural changes |
| `List.of("A", "B")` | No | No | No backing list supplied |

`List.of` and `List.copyOf` reject nulls. A shallow copy still shares mutable element objects. Also, `Arrays.asList(new int[]{1, 2})` creates a one-element `List<int[]>`.

**Worked example**

```java
String[] colors = {"red", "blue"};
List<String> fixed = Arrays.asList(colors);
List<String> view = Collections.unmodifiableList(fixed);
List<String> copy = List.copyOf(fixed);
fixed.set(0, "green");                 // Writes through to the original array.
assert colors[0].equals("green");
assert view.get(0).equals("green");    // Read-only window sees the change.
assert copy.get(0).equals("red");      // Snapshot kept the old reference.
// fixed.add("pink") would change length and is unsupported.
// view.set(0, "pink") would replace an element and is also unsupported.
assert Arrays.asList(new int[]{1, 2}).size() == 1; // One primitive array object.
```

### 16. Does subList copy elements?

`list.subList(1, 3)` is a backed view of positions 1 and 2. On a mutable list, `list.subList(1, 3).clear()` removes that range from the original. Structural changes through the original list outside the view make subsequent view behavior undefined. Copy the view if it must live independently.

**Worked example**

```java
List<String> all = new ArrayList<>(List.of("A", "B", "C", "D"));
List<String> middle = all.subList(1, 3); // Start included, end excluded.
List<String> saved = new ArrayList<>(middle);
middle.set(0, "X");                    // Local index 0 maps to parent index 1.
assert all.equals(List.of("A", "X", "C", "D"));
middle.clear();                        // Deletes X and C from the parent.
assert all.equals(List.of("A", "D"));
assert saved.equals(List.of("B", "C"));
// If the parent changes structurally elsewhere, obtain a new view before reuse.
```

## 17–23 · Sets and ordering

[HashSet diagram](images/jdk17/HashSet.png) · [TreeSet diagram](images/jdk17/TreeSet.png)

### 17. How would you choose a set?

| Set | Iteration | Lookup | Null |
| --- | --- | --- | --- |
| `HashSet` | Unspecified | Average O(1) | One allowed |
| `LinkedHashSet` | Insertion order | Average O(1) | One allowed |
| `TreeSet` | Sorted | O(log n) | Requires a comparator that supports null |

**Worked example**

```java
List<Integer> input = List.of(30, 10, 30, 20);
Set<Integer> hash = new HashSet<>(input);
Set<Integer> linked = new LinkedHashSet<>(input);
Set<Integer> sorted = new TreeSet<>(input);
assert hash.equals(sorted);            // Set equality compares membership.
assert new ArrayList<>(linked).equals(List.of(30, 10, 20));
assert new ArrayList<>(sorted).equals(List.of(10, 20, 30));
// Never assert a specific HashSet iteration order, even if a test happens to pass.
// Sorting costs extra work on updates but supports ordered queries.
```

### 18. How does HashSet detect a duplicate?

OpenJDK stores each element as a key in a backing `HashMap` with a shared placeholder value. Adding an equal key again returns false and leaves the size unchanged.

**Worked example**

```java
Set<String> tags = new HashSet<>();
boolean first = tags.add(new String("java"));
boolean second = tags.add(new String("java"));
assert first && !second && tags.size() == 1;
// The two String objects have different identities but equal contents.
// Equal hash codes direct them to the same bucket. Equality detects the duplicate.
assert "FB".hashCode() == "Ea".hashCode(); // A real String hash collision.
tags.add("FB");
tags.add("Ea");
assert tags.size() == 3;               // A matching hash alone cannot reject a key.
```

### 19. How do you remove duplicates while preserving first occurrence?

`new ArrayList<>(new LinkedHashSet<>(items))` converts `[B, A, B, C]` to `[B, A, C]`. Reinserting B leaves its original position unchanged. Expected time is O(n).

**Worked example**

```java
List<String> visits = List.of("B", "A", "B", "C");
Set<String> unique = new LinkedHashSet<>();
for (String page : visits) {
    unique.add(page);                  // [B] → [B,A] → [B,A] → [B,A,C]
}
List<String> result = new ArrayList<>(unique);
assert result.equals(List.of("B", "A", "C"));
// Copying restores indexed access. The original list still contains both visits.
// A TreeSet would sort the pages and lose the first-seen ordering.
```

### 20. How do Comparable and Comparator differ?

`Comparable<T>.compareTo` defines a type's natural ordering. A `Comparator<T>` supplies an external rule. Use `Comparator.comparing(Employee::name).thenComparingInt(Employee::id)` when employees with the same name must remain distinct by ID.

**Worked example**

```java
record Employee(int id, String name) implements Comparable<Employee> {
    public int compareTo(Employee other) {
        int byId = Integer.compare(id, other.id);
        return byId != 0 ? byId : name.compareTo(other.name);
    }
}
List<Employee> team = new ArrayList<>(List.of(
    new Employee(2, "Ana"), new Employee(1, "Zoe")));
Collections.sort(team);                // Natural order uses the smaller ID first.
assert team.get(0).name().equals("Zoe");
team.sort(Comparator.comparing(Employee::name).thenComparingInt(Employee::id));
assert team.get(0).name().equals("Ana"); // External rule changes only this sort.
// Integer.compare avoids overflow that subtraction can cause for extreme IDs.
```

### 21. Why might a TreeSet keep only one of two unequal objects?

A comparison result of zero makes the objects equivalent for the tree. A comparator based only on string length treats `"cat"` and `"dog"` as the same entry. Add a tie-breaker when both must survive. Keep ordering consistent with equality to satisfy the Set contract.

**Worked example**

```java
Comparator<String> length = Comparator.comparingInt(String::length);
Set<String> words = new TreeSet<>(length);
words.add("cat");
boolean added = words.add("dog");      // compare("cat", "dog") returns zero.
assert !added && words.size() == 1;
assert words.contains("fox");          // Even a lookup uses the same ordering!
Set<String> precise = new TreeSet<>(length.thenComparing(Comparator.naturalOrder()));
precise.addAll(List.of("cat", "dog"));
assert precise.size() == 2 && !precise.contains("fox");
// The alphabetical tie-breaker distinguishes different words of equal length.
```

### 22. What is the difference between sorted and navigable collections?

Sorted collections support ordered traversal and ranges. Navigable collections also find nearest matches. Given `[10, 20, 30]` and a search key of 20,

```text
lower(20)   → 10     floor(20)   → 20
higher(20)  → 30     ceiling(20) → 20
```

Use `floorEntry(score)` on a `TreeMap` to find the highest qualifying grade threshold. Handle null when no threshold qualifies.

**Worked example**

```java
NavigableMap<Integer, String> grades = new TreeMap<>();
grades.put(60, "C");
grades.put(75, "B");
grades.put(90, "A");
assert grades.floorEntry(75).getValue().equals("B"); // Equality qualifies.
assert grades.lowerKey(75) == 60;      // Strict comparison skips 75.
assert grades.ceilingKey(82) == 90;    // Next qualifying threshold above 82.
assert grades.floorEntry(52) == null;  // Dereferencing here would fail.
assert grades.subMap(60, true, 90, false).size() == 2;
// A range view shares the tree, so no separate copy of the grades is required.
```

### 23. When would you use EnumSet or EnumMap?

Use them when the element or key domain is a single enum type. `EnumSet` uses bits for membership. `EnumMap` stores values in an array indexed by enum constants. Both traverse in declaration order.

**Worked example**

```java
enum Permission { READ, WRITE, DELETE }
EnumSet<Permission> allowed = EnumSet.of(Permission.WRITE, Permission.READ);
EnumMap<Permission, String> labels = new EnumMap<>(Permission.class);
labels.put(Permission.READ, "View");
labels.put(Permission.WRITE, "Edit");
assert allowed.iterator().next() == Permission.READ; // Declared before WRITE.
assert labels.get(Permission.WRITE).equals("Edit");
EnumSet<Permission> denied = EnumSet.complementOf(allowed);
assert denied.equals(EnumSet.of(Permission.DELETE));
// The enum defines the complete universe, so a complement is well-defined.
```

## 24–34 · Hashing and maps

[HashMap diagram](images/jdk17/HashMap.png) · [LinkedHashMap diagram](images/jdk17/LinkedHashMap.png) · [TreeMap diagram](images/jdk17/TreeMap.png)

### 24. Walk through a HashMap lookup.

```text
key → spread hash → bucket index → compare candidate keys
                                   ├── match → value
                                   └── no match → null
```

OpenJDK 17 computes the index with `(tableLength - 1) & hash`. Candidates with matching hashes are checked by identity or equality. Good hash distribution gives average O(1) lookup.

**Worked example**

```java
// Inspect the first bucket calculation for the integer key 17.
int hash = Integer.hashCode(17);
int spread = hash ^ (hash >>> 16);     // Fold high bits into lower positions.
int index = (16 - 1) & spread;         // Example table length is a power of two.
assert index == 1;
Map<Integer, String> map = new HashMap<>();
map.put(1, "one");
map.put(17, "seventeen");              // Both keys select bucket 1 at length 16.
assert map.get(17).equals("seventeen");
assert map.get(33) == null;            // Same bucket does not imply a match.
// The public API exposes mappings. Bucket numbers are implementation details.
```

### 25. What contract connects equals and hashCode?

Equal objects must have equal hash codes. Unequal objects can share a hash code. If equality uses an employee ID but hashing uses object identity, a lookup using a second equal employee can miss the stored entry.

**Worked example**

```java
// A record derives equals and hashCode from the same components.
record EmployeeId(int number) {}
EmployeeId stored = new EmployeeId(7);
EmployeeId lookup = new EmployeeId(7);
assert stored != lookup && stored.equals(lookup);
assert stored.hashCode() == lookup.hashCode();
Map<EmployeeId, String> employees = new HashMap<>();
employees.put(stored, "Asha");
String old = employees.put(lookup, "Neha");
assert old.equals("Asha") && employees.size() == 1;
// Equal IDs represent one logical key even when constructed independently.
```

### 26. Why should map keys have stable equality?

Suppose a customer's email participates in the hash. Changing it after insertion can direct the next lookup to another bucket. Prefer an immutable ID as the key. If a key must change, remove it before mutation and insert it again afterward.

**Worked example**

```java
class Customer {
    int id = 1;
    public int hashCode() { return id; }
    public boolean equals(Object obj) {
        return obj instanceof Customer other && id == other.id;
    }
}
Customer key = new Customer();
Map<Customer, String> orders = new HashMap<>();
orders.put(key, "Order A");
String saved = orders.remove(key);     // Locate it while its original hash is valid.
key.id = 2;                            // Mutation is safe outside the map.
orders.put(key, saved);                // Recompute the hash for the new ID.
assert orders.get(key).equals("Order A");
// Mutating inside the map makes lookup behavior unspecified.
// Using an immutable Integer ID as the key removes this risk entirely.
```

### 27. How do capacity and load factor affect resizing?

For a default OpenJDK 17 `HashMap` with well-distributed keys,

```text
16 buckets × 0.75 load factor = 12 mappings before normal growth
12 mappings + overwrite an existing key → still 12
12 mappings + insert a new key          → 13 mappings, 32 buckets
```

Capacity counts buckets. Size counts mappings. The default table is allocated lazily. Oversizing also has a cost because iteration scans the table as well as its entries.

**Worked example**

```java
Map<Integer, Integer> scores = new HashMap<>();
for (int i = 1; i <= 12; i++) scores.put(i, i);
scores.put(12, 99);                    // Updates an existing mapping.
assert scores.size() == 12;
scores.put(13, 100);                   // Crosses the normal threshold of 12.
assert scores.size() == 13 && scores.get(12) == 99;
// At capacity 32 the next normal threshold is 32 × 0.75 = 24.
// A resize redistributes the bucket entries without changing logical keys.
// For 100 expected keys, ceil(100 / 0.75) = 134 is a sizing hint.
// OpenJDK rounds it to a power of two. Passing 100 alone may cause growth.
```

### 28. Does a bucket become a tree as soon as it holds eight entries?

That shortcut misses two conditions. In the ordinary OpenJDK 17 `put` path, adding to a chain already containing eight nodes can request treeification. A table smaller than 64 buckets grows instead. These thresholds belong to the implementation. [OpenJDK HashMap source](https://github.com/openjdk/jdk17u/blob/master/src/java.base/share/classes/java/util/HashMap.java)

**Worked example**

```java
// Deliberately use a poor hash to demonstrate one crowded bucket.
record Collision(int id) {
    public int hashCode() { return 1; }
}
Map<Collision, Integer> crowded = new HashMap<>(64);
for (int i = 1; i <= 9; i++) {
    crowded.put(new Collision(i), i);  // Distinct IDs remain unequal.
}
// The ninth ordinary put can convert the eight-node chain into a tree here.
// With a smaller table, the implementation first tries a resize.
assert crowded.size() == 9 && crowded.get(new Collision(3)) == 3;
// This verifies the observable result. It does not inspect private tree nodes.
// A constant hash is a teaching example and wastes the table's other buckets.
```

### 29. Which map fits which query?

| Map | Best fit | Typical key lookup |
| --- | --- | --- |
| `HashMap` | Direct lookup with no order requirement | Average O(1) |
| `LinkedHashMap` | Predictable insertion or access order | Average O(1) |
| `TreeMap` | Sorted keys, ranges and nearest matches | O(log n) |
| `ConcurrentHashMap` | Concurrent per-key updates | Typically O(1) with good hashes |

**Worked example**

```java
Map<Integer, String> arrivals = new LinkedHashMap<>();
arrivals.put(20, "B");
arrivals.put(10, "A");
assert arrivals.keySet().iterator().next() == 20; // First received.
NavigableMap<Integer, String> prices = new TreeMap<>(arrivals);
assert prices.firstKey() == 10;        // Lowest key.
assert prices.floorKey(18) == 10;      // Best price within a budget of 18.
Map<Integer, String> lookup = new HashMap<>(arrivals);
assert lookup.equals(prices);          // Map equality ignores iteration order.
// Choose by the question you ask most often, not only by the cost of get().
```

### 30. How can get return null for a present key?

A `HashMap` allows a null key and null values. After `map.put("A", null)`, both `get("A")` and `get("B")` can return null. Use `containsKey` to distinguish them. `getOrDefault("A", 5)` still returns null.

**Worked example**

```java
Map<String, Integer> stock = new HashMap<>();
stock.put("tea", null);                // Product exists, quantity unknown.
assert stock.containsKey("tea") && stock.get("tea") == null;
assert !stock.containsKey("milk") && stock.get("milk") == null;
Integer tea = stock.getOrDefault("tea", 0);
int milk = stock.getOrDefault("milk", 0);
assert tea == null && milk == 0;
// Assigning tea directly to int would attempt to unbox null.
// Decide whether unknown and zero have different meanings before defaulting.
```

### 31. When should you use putIfAbsent, computeIfAbsent or merge?

| Need | Expression | Effect |
| --- | --- | --- |
| Supply an existing value | `map.putIfAbsent(k, v)` | Writes if missing or mapped to null |
| Build a group on demand | `groups.computeIfAbsent(k, x -> new ArrayList<>()).add(v)` | Creates a list when needed and appends |
| Accumulate a count | `counts.merge(k, 1, Integer::sum)` | Starts at 1 or increments |

If a merge function returns null, the existing mapping is removed. Atomicity depends on the map implementation.

**Worked example**

```java
Map<String, List<String>> teams = new HashMap<>();
teams.computeIfAbsent("QA", k -> new ArrayList<>()).add("Asha");
teams.computeIfAbsent("QA", k -> new ArrayList<>()).add("Ravi");
// The second call reuses the list. The factory runs only when needed.
assert teams.get("QA").equals(List.of("Asha", "Ravi"));
Map<String, Integer> counts = new HashMap<>();
counts.putIfAbsent("QA", 1);
counts.putIfAbsent("QA", 9);           // Existing non-null 1 wins.
counts.merge("QA", 1, Integer::sum);   // Combine the old and supplied values.
assert counts.get("QA") == 2;
counts.merge("QA", 2, (old, amount) -> old.equals(amount) ? null : old - amount);
assert !counts.containsKey("QA");      // Returning null deleted the mapping.
```

### 32. How would you implement a small LRU cache?

Use `new LinkedHashMap<>(16, 0.75f, true)` for access order. Override `removeEldestEntry` to return `size() > limit`. With a limit of two, inserting A and B, reading A, then inserting C evicts B. Access order alone does not enforce a capacity limit.

**Worked example**

```java
class Cache extends LinkedHashMap<String, Integer> {
    Cache() { super(16, 0.75f, true); } // true selects access order.
    @Override
    protected boolean removeEldestEntry(Map.Entry<String, Integer> eldest) {
        return size() > 2;             // Checked after inserting a new mapping.
    }
}
Cache cache = new Cache();
cache.put("A", 1);
cache.put("B", 2);                     // Least to most recent is A, B.
cache.get("A");                        // Access changes the order to B, A.
cache.put("C", 3);                     // B, A, C exceeds two entries. Evict B.
assert new ArrayList<>(cache.keySet()).equals(List.of("A", "C"));
// The initial capacity 16 controls buckets. The eviction rule sets the limit.
// Even get can reorder this map, which matters when sharing it across threads.
```

### 33. Do changes to keySet affect the original map?

Yes. Removing a key through the backed view removes the mapping if supported. Use `entrySet()` when you need both keys and values in one pass. Copy keys with `new HashSet<>(map.keySet())` to obtain an independent set.

**Worked example**

```java
Map<String, Integer> cart = new HashMap<>();
cart.put("tea", 2);
Set<String> live = cart.keySet();
Set<String> snapshot = new HashSet<>(live);
cart.put("milk", 1);                   // Appears in the backed view immediately.
assert live.contains("milk") && !snapshot.contains("milk");
live.remove("tea");                    // Removes the entire key-value pair.
assert !cart.containsKey("tea") && snapshot.contains("tea");
// live.add("sugar") is unsupported because no associated value was supplied.
// Use cart.put("sugar", 1) when adding a new mapping.
```

### 34. When are IdentityHashMap and WeakHashMap useful?

`IdentityHashMap` compares references with `==`. It can track objects during graph copying even when distinct objects compare equal. `WeakHashMap` lets entries disappear after keys become weakly reachable and are collected. A strong reference from a value back to its key can prevent that cleanup.

**Worked example**

```java
String a = new String("same");
String b = new String("same");
Map<String, Integer> identity = new IdentityHashMap<>();
identity.put(a, 1);
identity.put(b, 2);
assert identity.size() == 2;           // a != b even though a.equals(b).
Map<Object, String> metadata = new WeakHashMap<>();
Object document = new Object();
metadata.put(document, "preview");
assert metadata.containsKey(document);
document = null;                       // No remaining strong reference here.
// The entry may disappear later. There is no guaranteed collection time.
// A test that expects size() == 0 immediately would be unreliable.
```

## 35–41 · Queues, stacks and heaps

[Queue diagram](images/jdk17/Queue.png) · [Deque diagram](images/jdk17/Deque.png) · [PriorityQueue diagram](images/jdk17/PriorityQueue.png)

### 35. Does every Queue follow FIFO?

No. A FIFO queue removes the earliest arrival. A priority queue selects the head by priority. Ask which item should leave next before choosing an implementation.

```text
FIFO     offer(D) → rear [ D | C | B | A ] front → poll() returns A
LIFO     push(D)  →  top [ D | C | B | A ]       → pop()  returns D
```

**Worked example**

```java
Queue<Integer> fifo = new ArrayDeque<>();
Queue<Integer> priority = new PriorityQueue<>();
for (int job : List.of(30, 10, 20)) {
    fifo.offer(job);
    priority.offer(job);
}
assert fifo.peek() == 30;              // First arrival goes first.
assert priority.peek() == 10;          // Smallest number goes first.
assert fifo.size() == 3 && priority.size() == 3;
// peek observes without consuming. The same interface supports different policies.
```

### 36. How do the paired Queue methods handle failure?

| Operation | Throws on full or empty | Returns a special result |
| --- | --- | --- |
| Insert when full | `add(e)` | `offer(e)` returns false |
| Remove when empty | `remove()` | `poll()` returns null |
| Inspect when empty | `element()` | `peek()` returns null |

This explains why null elements are a poor fit for queues. An insertion can still throw for an invalid element.

**Worked example**

```java
Queue<String> inbox = new ArrayBlockingQueue<>(1);
boolean accepted = inbox.offer("A");
boolean full = inbox.offer("B");       // No space. A remains untouched.
assert accepted && !full;
assert inbox.element().equals("A");    // Reads the head without removing it.
String next = inbox.remove();          // Consumes A and frees the slot.
assert next.equals("A") && inbox.peek() == null;
String missing = inbox.poll();
assert missing == null;                // remove() here would throw NoSuchElementException.
// Choose poll when an empty inbox is expected during normal processing.
```

### 37. How can the same ArrayDeque act as a queue and a stack?

For FIFO, use `offerLast` and `pollFirst`. For LIFO, use `push` and `pop`, both at the first end. `ArrayDeque` uses a resizable circular array, rejects nulls and provides amortized O(1) end operations. Prefer it for a local stack over legacy `Stack`.

**Worked example**

```java
Deque<String> work = new ArrayDeque<>();
work.offerLast("A");
work.offerLast("B");                   // First [A, B] last.
String oldest = work.pollFirst();      // FIFO removes A.
assert oldest.equals("A");
work.push("C");                        // Same as addFirst. Now [C, B].
String newest = work.pop();            // Same as removeFirst. Removes C.
assert newest.equals("C") && work.peekFirst().equals("B");
// pollFirst returns null on empty. pop throws, which can flag a broken assumption.
```

### 38. Why does printing a PriorityQueue sometimes show unsorted values?

The heap guarantees the head is a least element under the comparator. Its iterator does not promise sorted order. Repeatedly poll a copy for ordered output while preserving the original. `peek` costs O(1), while insertion and head removal cost O(log n).

**Worked example**

```java
Queue<Integer> jobs = new PriorityQueue<>(List.of(5, 1, 4, 2));
Queue<Integer> copy = new PriorityQueue<>(jobs);
List<Integer> ordered = new ArrayList<>();
while (!copy.isEmpty()) {
    ordered.add(copy.poll());          // Remove root and restore heap order.
}
assert ordered.equals(List.of(1, 2, 4, 5));
assert jobs.size() == 4;               // Only the copy was drained.
// Traversing jobs visits heap storage order. Sorting every position is
// unnecessary when the only requirement is to locate the next minimum.
```

### 39. How do you keep the largest k values in a stream?

Maintain a min-heap of at most k retained elements. Insert each value and remove the minimum when size exceeds k. The smallest retained value is the cutoff. This takes O(n log(k + 1)) time and O(k) extra space for positive k.

**Worked example**

```java
int k = 2;
Queue<Integer> best = new PriorityQueue<>();
for (int score : new int[]{4, 9, 2, 7}) {
    best.offer(score);
    if (best.size() > k) best.poll();  // Discard the worst of the k+1 candidates.
}
// 4 → keep {4}. 9 → keep {4,9}. 2 → discard 2. 7 → discard 4.
assert best.size() == 2 && best.peek() == 7;
// The root is the second-largest score. The maximum, 9, also remains.
// Using a max-heap with this removal rule would discard the best score.
```

### 40. How does BlockingQueue handle a full buffer?

`put` waits for room, `offer` returns false immediately and timed `offer` waits up to a limit. On an empty queue, `take` waits for data. Waiting operations can throw `InterruptedException`. Propagate it or restore the interrupt flag when appropriate.

**Worked example**

```java
BlockingQueue<String> buffer = new ArrayBlockingQueue<>(1);
buffer.put("A");                       // Free slot, so no waiting is needed.
boolean sent = buffer.offer("B", 5, TimeUnit.MILLISECONDS);
assert !sent;                          // No consumer frees the slot in this example.
String consumed = buffer.take();       // A leaves and one slot becomes available.
buffer.put("B");                       // Now the producer can proceed.
assert consumed.equals("A") && buffer.remainingCapacity() == 0;
// A second put before take would block this single thread indefinitely.
// This example lets InterruptedException propagate to the caller.
```

### 41. Which queue can prevent a producer from running too far ahead?

| Type | Storage | Interview use case |
| --- | --- | --- |
| `ArrayBlockingQueue` | Fixed capacity | Bound the buffer |
| `LinkedBlockingQueue` | Optional bound, default `Integer.MAX_VALUE` | Choose an explicit bound for backpressure |
| `SynchronousQueue` | Zero slots | Direct producer-to-consumer handoff |
| `PriorityBlockingQueue` | Logically unbounded | Wait for prioritized work, no capacity-based backpressure |

**Worked example**

```java
BlockingQueue<Integer> bounded = new ArrayBlockingQueue<>(2);
bounded.add(1);
bounded.add(2);
assert bounded.remainingCapacity() == 0;
boolean buffered = bounded.offer(3);    // Caller can retry or reject the request.
assert !buffered;
BlockingQueue<Integer> handoff = new SynchronousQueue<>();
boolean delivered = handoff.offer(1);  // No waiting receiver and no storage slot.
assert !delivered && handoff.isEmpty();
// A bounded queue absorbs short bursts. A handoff requires a ready partner.
// Choosing put instead of offer makes the producer wait rather than reject work.
```

## 42–50 · Iteration and concurrency

[Iterator diagram](images/jdk17/Iterator.png) · [ConcurrentHashMap diagram](images/jdk17/ConcurrentHashMap.png)

### 42. How do Enumeration, Iterator and ListIterator differ?

`Enumeration` is a legacy forward cursor. `Iterator` supports forward traversal and optional removal. `ListIterator` adds reverse traversal, positions and optional insertion or replacement.

**Worked example**

```java
Vector<String> names = new Vector<>(List.of("A", "C"));
Enumeration<String> legacy = names.elements();
String first = legacy.nextElement();   // Forward read, no removal operation.
Iterator<String> forward = names.iterator();
String same = forward.next();          // Independent cursor starts at A too.
assert first.equals(same);
ListIterator<String> edit = names.listIterator(1);
edit.add("B");                         // A B | C
String previous = edit.previous();     // A | B C
edit.set("b");                         // Replace the last element returned.
assert previous.equals("B") && names.equals(List.of("A", "b", "C"));
// The insertion changed the vector structurally. Discard the older cursors.
```

### 43. How can one thread cause ConcurrentModificationException?

A for-each loop uses an iterator. Directly adding or removing elements from the underlying `ArrayList` during that loop can invalidate the iterator. Detection is best effort. Never depend on the exception for correctness.

**Worked example**

```java
List<String> names = new ArrayList<>(List.of("A", "B", "C"));
Iterator<String> cursor = names.iterator();
cursor.next();                         // Iterator expects the original list structure.
names.add("D");                        // Bypasses cursor and changes the list.
try {
    cursor.next();                     // OpenJDK 17 ArrayList detects the mismatch here.
    throw new AssertionError("Expected modification detection");
} catch (ConcurrentModificationException expected) {
    assert names.size() == 4;          // Detection does not undo the insertion.
}
// Only one thread ran this code. The conflict was between two access paths.
// Catching this exception is a demonstration, not a traversal strategy.
```

### 44. How do you safely remove matching elements during traversal?

For a mutable `ArrayList<Integer>`, use `numbers.removeIf(x -> x < 0)`. When removal depends on traversal state, call `iterator.remove()` after `next()` if supported. Calling it twice for the same returned element is illegal.

**Worked example**

```java
List<Integer> numbers = new ArrayList<>(List.of(-1, 2, -3, 4));
Iterator<Integer> it = numbers.iterator();
while (it.hasNext()) {
    int value = it.next();             // Establish which element remove refers to.
    if (value < 0) it.remove();        // Iterator updates its position after deletion.
}
assert numbers.equals(List.of(2, 4));
numbers.removeIf(x -> x > 3);          // A predicate is simpler for a single rule.
assert numbers.equals(List.of(2));
// Iterator removal is optional. A snapshot iterator rejects this operation.
```

### 45. Is “fail-safe iterator” a precise Java term?

Describe the actual guarantee instead.

| Behavior | Example | What the iterator sees |
| --- | --- | --- |
| Fail-fast | `ArrayList` | Can detect unexpected structural changes and throw |
| Snapshot | `CopyOnWriteArrayList` | Array contents captured at iterator creation |
| Weakly consistent | `ConcurrentHashMap` | May reflect some concurrent updates without a fixed snapshot |

**Worked example**

```java
CopyOnWriteArrayList<String> snapshot = new CopyOnWriteArrayList<>(List.of("A"));
Iterator<String> old = snapshot.iterator();
snapshot.add("B");
List<String> seen = new ArrayList<>();
old.forEachRemaining(seen::add);
assert seen.equals(List.of("A"));      // Snapshot gives a precise result.
ConcurrentMap<String, Integer> live = new ConcurrentHashMap<>();
live.put("A", 1);
Iterator<String> weak = live.keySet().iterator();
live.put("B", 2);
Set<String> observed = new HashSet<>();
weak.forEachRemaining(observed::add);
assert observed.contains("A");         // A was present throughout traversal.
// Do not rely on whether this iterator also observes the later insertion of B.
```

### 46. How do you iterate a synchronized list?

A synchronized wrapper protects individual calls. Traversal spans several calls, so another thread could modify the list between them. Hold the wrapper's monitor until the traversal finishes. When using a synchronized map's key or entry view, lock the map wrapper itself.

**Worked example**

```java
List<String> names = Collections.synchronizedList(new ArrayList<>());
names.add("Asha");
names.add("Ravi");
List<String> snapshot;
synchronized (names) {
    // Hold the wrapper monitor for the entire traversal and copy.
    snapshot = new ArrayList<>();
    for (String name : names) snapshot.add(name);
}
names.add("Neha");                     // Changes the live list after copying.
assert snapshot.equals(List.of("Asha", "Ravi"));
// Slow work can now run on the private copy without holding the shared lock.
// Writers must use the same wrapper for this coordination to work.
```

### 47. When does CopyOnWriteArrayList make sense?

A listener registry with many traversals and rare registrations is a good candidate. Writes usually copy the backing array. Existing iterators retain their snapshot and reject iterator mutation. Mutable objects inside the snapshot remain shared.

**Worked example**

```java
CopyOnWriteArrayList<String> listeners = new CopyOnWriteArrayList<>();
listeners.add("email");
Iterator<String> currentEvent = listeners.iterator();
listeners.add("sms");                  // Publishes a new array for later readers.
List<String> notified = new ArrayList<>();
currentEvent.forEachRemaining(notified::add);
assert notified.equals(List.of("email"));
assert listeners.equals(List.of("email", "sms"));
// The next event can reach both listeners. The old iterator retains the old array.
// Frequent writes or long-lived iterators can increase memory and copying costs.
```

### 48. How does ConcurrentHashMap differ from Hashtable?

Both reject null keys and values. `Hashtable` synchronizes individual methods using a shared monitor. `ConcurrentHashMap` allows retrievals that generally do not block and supports concurrent updates. Java 17 uses finer-grained coordination. A fixed set of 16 segments is an outdated explanation.

**Worked example**

```java
ConcurrentMap<String, String> owners = new ConcurrentHashMap<>();
String first = owners.putIfAbsent("job", "worker-A");
String second = owners.putIfAbsent("job", "worker-B");
assert first == null && second.equals("worker-A");
// The first call installed its value. The next caller learned who already owns it.
boolean released = owners.remove("job", "worker-B");
assert !released && owners.get("job").equals("worker-A");
// Conditional removal prevents a stale worker from removing another owner's job.
// Hashtable also offers synchronized operations, but coordinates on one monitor.
```

### 49. Is counts.put(k, counts.getOrDefault(k, 0) + 1) thread-safe on ConcurrentHashMap?

Two threads can both read 4 and both write 5. One increment is lost. Use `counts.merge(k, 1, Integer::sum)` for an atomic update of that key. This does not make changes to several keys one transaction.

**Worked example**

```java
ConcurrentMap<String, Integer> counts = new ConcurrentHashMap<>();
counts.put("tea", 4);
// Simulate a possible ordering of two workers without relying on thread timing.
int readA = counts.get("tea");          // Worker A reads 4.
int readB = counts.get("tea");          // Worker B also reads 4.
counts.put("tea", readA + 1);           // A writes 5.
counts.put("tea", readB + 1);           // B overwrites 5 with 5.
assert counts.get("tea") == 5;
counts.put("tea", 4);                   // Replay from the same starting point.
counts.merge("tea", 1, Integer::sum);
counts.merge("tea", 1, Integer::sum);
assert counts.get("tea") == 6;          // Each merge sees the prior completed update.
```

### 50. Does a concurrent map automatically protect its stored lists?

No. In `groups.computeIfAbsent(k, x -> new ArrayList<>()).add(v)`, a `ConcurrentHashMap` safely establishes the mapping. The following `add` still mutates an ordinary list. If FIFO semantics work, use a `ConcurrentLinkedQueue` as the value. If updates must coordinate with key removal, design a shared locking or per-key update strategy.

**Worked example**

```java
ConcurrentMap<String, ConcurrentLinkedQueue<String>> groups = new ConcurrentHashMap<>();
Queue<String> a = groups.computeIfAbsent("QA", key -> new ConcurrentLinkedQueue<>());
Queue<String> b = groups.computeIfAbsent("QA", key -> new ConcurrentLinkedQueue<>());
assert a == b;                          // Both callers obtained the same queue.
a.offer("Asha");
b.offer("Ravi");                        // Queue operations have their own thread safety.
assert groups.get("QA").size() == 2;
groups.remove("QA");                    // The map no longer points to this queue.
a.offer("Neha");                        // The old reference is still usable.
assert !groups.containsKey("QA") && a.size() == 3;
// A thread-safe queue cannot restore a removed mapping. If removal must exclude
// writes, coordinate the entire update using the same per-key protocol.
```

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
        // Keep each word in the position where it first appeared.
        Map<String, Integer> counts = new LinkedHashMap<>();
        for (String word : words) {
            // Start missing words at one and increment existing counts.
            counts.merge(word, 1, Integer::sum);
        }
        return counts;
    }

    static OptionalInt firstRepeat(int[] values) {
        Set<Integer> seen = new HashSet<>();
        for (int value : values) {
            // A failed insertion identifies the first repeat in encounter order.
            if (!seen.add(value)) return OptionalInt.of(value);
        }
        return OptionalInt.empty();
    }

    static List<Integer> largest(int[] scores, int k) {
        // No scores qualify when the requested count is zero or negative.
        if (k <= 0) return List.of();
        Queue<Integer> heap = new PriorityQueue<>();
        for (int score : scores) {
            heap.offer(score);
            // Remove the minimum only when the new score exceeds the space limit.
            if (heap.size() > k) heap.poll();
        }
        List<Integer> result = new ArrayList<>(heap);
        // Heap traversal is unordered. Sort the retained values for the caller.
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
