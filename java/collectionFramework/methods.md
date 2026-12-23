# Java 17 Collections — Public method reference

[Back to the illustrated guide](notes.md)

Signatures use the generic variables of the declaring type. Type bounds, throws clauses and methods inherited from Object are omitted. Overloads are shown separately.

## Iterable

[Open diagram](images/jdk17/Iterable.png)

Declared in Iterable

~~~text
forEach(Consumer<? super T>) → void
iterator() → Iterator<T>
spliterator() → Spliterator<T>
~~~

## Collection

[Open diagram](images/jdk17/Collection.png)

Declared in Collection

~~~text
add(E) → boolean
addAll(Collection<? extends E>) → boolean
clear() → void
contains(Object) → boolean
containsAll(Collection<?>) → boolean
equals(Object) → boolean
hashCode() → int
isEmpty() → boolean
iterator() → Iterator<E>
parallelStream() → Stream<E>
remove(Object) → boolean
removeAll(Collection<?>) → boolean
removeIf(Predicate<? super E>) → boolean
retainAll(Collection<?>) → boolean
size() → int
spliterator() → Spliterator<E>
stream() → Stream<E>
toArray() → Object[]
toArray(IntFunction<T[]>) → T[]
toArray(T[]) → T[]
~~~

Inherited from Iterable

~~~text
forEach(Consumer<? super T>) → void
~~~

## AbstractCollection

[Open diagram](images/jdk17/AbstractCollection.png)

Declared in AbstractCollection

~~~text
add(E) → boolean
addAll(Collection<? extends E>) → boolean
clear() → void
contains(Object) → boolean
containsAll(Collection<?>) → boolean
isEmpty() → boolean
iterator() → Iterator<E>
remove(Object) → boolean
removeAll(Collection<?>) → boolean
retainAll(Collection<?>) → boolean
size() → int
toArray() → Object[]
toArray(T[]) → T[]
toString() → String
~~~

Inherited from Collection

~~~text
parallelStream() → Stream<E>
removeIf(Predicate<? super E>) → boolean
spliterator() → Spliterator<E>
stream() → Stream<E>
toArray(IntFunction<T[]>) → T[]
~~~

Inherited from Iterable

~~~text
forEach(Consumer<? super T>) → void
~~~

## Iterator

[Open diagram](images/jdk17/Iterator.png)

Declared in Iterator

~~~text
forEachRemaining(Consumer<? super E>) → void
hasNext() → boolean
next() → E
remove() → void
~~~

## ListIterator

[Open diagram](images/jdk17/ListIterator.png)

Declared in ListIterator

~~~text
add(E) → void
hasNext() → boolean
hasPrevious() → boolean
next() → E
nextIndex() → int
previous() → E
previousIndex() → int
remove() → void
set(E) → void
~~~

Inherited from Iterator

~~~text
forEachRemaining(Consumer<? super E>) → void
~~~

## Spliterator

[Open diagram](images/jdk17/Spliterator.png)

Declared in Spliterator

~~~text
characteristics() → int
estimateSize() → long
forEachRemaining(Consumer<? super T>) → void
getComparator() → Comparator<? super T>
getExactSizeIfKnown() → long
hasCharacteristics(int) → boolean
tryAdvance(Consumer<? super T>) → boolean
trySplit() → Spliterator<T>
~~~

## Enumeration

[Open diagram](images/jdk17/Enumeration.png)

Declared in Enumeration

~~~text
asIterator() → Iterator<E>
hasMoreElements() → boolean
nextElement() → E
~~~

## RandomAccess

[Open diagram](images/jdk17/RandomAccess.png)

Marker interface with no methods.

## Collections

[Open diagram](images/jdk17/Collections.png)

Declared in Collections

~~~text
static addAll(Collection<? super T>, T...) → boolean
static asLifoQueue(Deque<T>) → Queue<T>
static binarySearch(List<? extends Comparable<? super T>>, T) → int
static binarySearch(List<? extends T>, T, Comparator<? super T>) → int
static checkedCollection(Collection<E>, Class<E>) → Collection<E>
static checkedList(List<E>, Class<E>) → List<E>
static checkedMap(Map<K, V>, Class<K>, Class<V>) → Map<K, V>
static checkedNavigableMap(NavigableMap<K, V>, Class<K>, Class<V>) → NavigableMap<K, V>
static checkedNavigableSet(NavigableSet<E>, Class<E>) → NavigableSet<E>
static checkedQueue(Queue<E>, Class<E>) → Queue<E>
static checkedSet(Set<E>, Class<E>) → Set<E>
static checkedSortedMap(SortedMap<K, V>, Class<K>, Class<V>) → SortedMap<K, V>
static checkedSortedSet(SortedSet<E>, Class<E>) → SortedSet<E>
static copy(List<? super T>, List<? extends T>) → void
static disjoint(Collection<?>, Collection<?>) → boolean
static emptyEnumeration() → Enumeration<T>
static emptyIterator() → Iterator<T>
static emptyList() → List<T>
static emptyListIterator() → ListIterator<T>
static emptyMap() → Map<K, V>
static emptyNavigableMap() → NavigableMap<K, V>
static emptyNavigableSet() → NavigableSet<E>
static emptySet() → Set<T>
static emptySortedMap() → SortedMap<K, V>
static emptySortedSet() → SortedSet<E>
static enumeration(Collection<T>) → Enumeration<T>
static fill(List<? super T>, T) → void
static frequency(Collection<?>, Object) → int
static indexOfSubList(List<?>, List<?>) → int
static lastIndexOfSubList(List<?>, List<?>) → int
static list(Enumeration<T>) → ArrayList<T>
static max(Collection<? extends T>) → T
static max(Collection<? extends T>, Comparator<? super T>) → T
static min(Collection<? extends T>) → T
static min(Collection<? extends T>, Comparator<? super T>) → T
static nCopies(int, T) → List<T>
static newSetFromMap(Map<E, Boolean>) → Set<E>
static replaceAll(List<T>, T, T) → boolean
static reverse(List<?>) → void
static reverseOrder() → Comparator<T>
static reverseOrder(Comparator<T>) → Comparator<T>
static rotate(List<?>, int) → void
static shuffle(List<?>) → void
static shuffle(List<?>, Random) → void
static singleton(T) → Set<T>
static singletonList(T) → List<T>
static singletonMap(K, V) → Map<K, V>
static sort(List<T>) → void
static sort(List<T>, Comparator<? super T>) → void
static swap(List<?>, int, int) → void
static synchronizedCollection(Collection<T>) → Collection<T>
static synchronizedList(List<T>) → List<T>
static synchronizedMap(Map<K, V>) → Map<K, V>
static synchronizedNavigableMap(NavigableMap<K, V>) → NavigableMap<K, V>
static synchronizedNavigableSet(NavigableSet<T>) → NavigableSet<T>
static synchronizedSet(Set<T>) → Set<T>
static synchronizedSortedMap(SortedMap<K, V>) → SortedMap<K, V>
static synchronizedSortedSet(SortedSet<T>) → SortedSet<T>
static unmodifiableCollection(Collection<? extends T>) → Collection<T>
static unmodifiableList(List<? extends T>) → List<T>
static unmodifiableMap(Map<? extends K, ? extends V>) → Map<K, V>
static unmodifiableNavigableMap(NavigableMap<K, ? extends V>) → NavigableMap<K, V>
static unmodifiableNavigableSet(NavigableSet<T>) → NavigableSet<T>
static unmodifiableSet(Set<? extends T>) → Set<T>
static unmodifiableSortedMap(SortedMap<K, ? extends V>) → SortedMap<K, V>
static unmodifiableSortedSet(SortedSet<T>) → SortedSet<T>
~~~

## List

[Open diagram](images/jdk17/List.png)

Declared in List

~~~text
add(E) → boolean
add(int, E) → void
addAll(Collection<? extends E>) → boolean
addAll(int, Collection<? extends E>) → boolean
clear() → void
contains(Object) → boolean
containsAll(Collection<?>) → boolean
equals(Object) → boolean
get(int) → E
hashCode() → int
indexOf(Object) → int
isEmpty() → boolean
iterator() → Iterator<E>
lastIndexOf(Object) → int
listIterator() → ListIterator<E>
listIterator(int) → ListIterator<E>
remove(Object) → boolean
remove(int) → E
removeAll(Collection<?>) → boolean
replaceAll(UnaryOperator<E>) → void
retainAll(Collection<?>) → boolean
set(int, E) → E
size() → int
sort(Comparator<? super E>) → void
spliterator() → Spliterator<E>
static copyOf(Collection<? extends E>) → List<E>
static of() → List<E>
static of(E) → List<E>
static of(E, E) → List<E>
static of(E, E, E) → List<E>
static of(E, E, E, E) → List<E>
static of(E, E, E, E, E) → List<E>
static of(E, E, E, E, E, E) → List<E>
static of(E, E, E, E, E, E, E) → List<E>
static of(E, E, E, E, E, E, E, E) → List<E>
static of(E, E, E, E, E, E, E, E, E) → List<E>
static of(E, E, E, E, E, E, E, E, E, E) → List<E>
static of(E...) → List<E>
subList(int, int) → List<E>
toArray() → Object[]
toArray(T[]) → T[]
~~~

Inherited from Collection

~~~text
parallelStream() → Stream<E>
removeIf(Predicate<? super E>) → boolean
stream() → Stream<E>
toArray(IntFunction<T[]>) → T[]
~~~

Inherited from Iterable

~~~text
forEach(Consumer<? super T>) → void
~~~

## AbstractList

[Open diagram](images/jdk17/AbstractList.png)

Declared in AbstractList

~~~text
add(E) → boolean
add(int, E) → void
addAll(int, Collection<? extends E>) → boolean
clear() → void
equals(Object) → boolean
get(int) → E
hashCode() → int
indexOf(Object) → int
iterator() → Iterator<E>
lastIndexOf(Object) → int
listIterator() → ListIterator<E>
listIterator(int) → ListIterator<E>
remove(int) → E
set(int, E) → E
subList(int, int) → List<E>
~~~

Inherited from AbstractCollection

~~~text
addAll(Collection<? extends E>) → boolean
contains(Object) → boolean
containsAll(Collection<?>) → boolean
isEmpty() → boolean
remove(Object) → boolean
removeAll(Collection<?>) → boolean
retainAll(Collection<?>) → boolean
size() → int
toArray() → Object[]
toArray(T[]) → T[]
toString() → String
~~~

Inherited from Collection

~~~text
parallelStream() → Stream<E>
removeIf(Predicate<? super E>) → boolean
stream() → Stream<E>
toArray(IntFunction<T[]>) → T[]
~~~

Inherited from Iterable

~~~text
forEach(Consumer<? super T>) → void
~~~

Inherited from List

~~~text
replaceAll(UnaryOperator<E>) → void
sort(Comparator<? super E>) → void
spliterator() → Spliterator<E>
~~~

## AbstractSequentialList

[Open diagram](images/jdk17/AbstractSequentialList.png)

Declared in AbstractSequentialList

~~~text
add(int, E) → void
addAll(int, Collection<? extends E>) → boolean
get(int) → E
iterator() → Iterator<E>
listIterator(int) → ListIterator<E>
remove(int) → E
set(int, E) → E
~~~

Inherited from AbstractCollection

~~~text
addAll(Collection<? extends E>) → boolean
contains(Object) → boolean
containsAll(Collection<?>) → boolean
isEmpty() → boolean
remove(Object) → boolean
removeAll(Collection<?>) → boolean
retainAll(Collection<?>) → boolean
size() → int
toArray() → Object[]
toArray(T[]) → T[]
toString() → String
~~~

Inherited from AbstractList

~~~text
add(E) → boolean
clear() → void
equals(Object) → boolean
hashCode() → int
indexOf(Object) → int
lastIndexOf(Object) → int
listIterator() → ListIterator<E>
subList(int, int) → List<E>
~~~

Inherited from Collection

~~~text
parallelStream() → Stream<E>
removeIf(Predicate<? super E>) → boolean
stream() → Stream<E>
toArray(IntFunction<T[]>) → T[]
~~~

Inherited from Iterable

~~~text
forEach(Consumer<? super T>) → void
~~~

Inherited from List

~~~text
replaceAll(UnaryOperator<E>) → void
sort(Comparator<? super E>) → void
spliterator() → Spliterator<E>
~~~

## ArrayList

[Open diagram](images/jdk17/ArrayList.png)

Declared in ArrayList

~~~text
add(E) → boolean
add(int, E) → void
addAll(Collection<? extends E>) → boolean
addAll(int, Collection<? extends E>) → boolean
clear() → void
clone() → Object
contains(Object) → boolean
ensureCapacity(int) → void
equals(Object) → boolean
forEach(Consumer<? super E>) → void
get(int) → E
hashCode() → int
indexOf(Object) → int
isEmpty() → boolean
iterator() → Iterator<E>
lastIndexOf(Object) → int
listIterator() → ListIterator<E>
listIterator(int) → ListIterator<E>
remove(Object) → boolean
remove(int) → E
removeAll(Collection<?>) → boolean
removeIf(Predicate<? super E>) → boolean
replaceAll(UnaryOperator<E>) → void
retainAll(Collection<?>) → boolean
set(int, E) → E
size() → int
sort(Comparator<? super E>) → void
spliterator() → Spliterator<E>
subList(int, int) → List<E>
toArray() → Object[]
toArray(T[]) → T[]
trimToSize() → void
~~~

Inherited from AbstractCollection

~~~text
containsAll(Collection<?>) → boolean
toString() → String
~~~

Inherited from Collection

~~~text
parallelStream() → Stream<E>
stream() → Stream<E>
toArray(IntFunction<T[]>) → T[]
~~~

## LinkedList

[Open diagram](images/jdk17/LinkedList.png)

Declared in LinkedList

~~~text
add(E) → boolean
add(int, E) → void
addAll(Collection<? extends E>) → boolean
addAll(int, Collection<? extends E>) → boolean
addFirst(E) → void
addLast(E) → void
clear() → void
clone() → Object
contains(Object) → boolean
descendingIterator() → Iterator<E>
element() → E
get(int) → E
getFirst() → E
getLast() → E
indexOf(Object) → int
lastIndexOf(Object) → int
listIterator(int) → ListIterator<E>
offer(E) → boolean
offerFirst(E) → boolean
offerLast(E) → boolean
peek() → E
peekFirst() → E
peekLast() → E
poll() → E
pollFirst() → E
pollLast() → E
pop() → E
push(E) → void
remove() → E
remove(Object) → boolean
remove(int) → E
removeFirst() → E
removeFirstOccurrence(Object) → boolean
removeLast() → E
removeLastOccurrence(Object) → boolean
set(int, E) → E
size() → int
spliterator() → Spliterator<E>
toArray() → Object[]
toArray(T[]) → T[]
~~~

Inherited from AbstractCollection

~~~text
containsAll(Collection<?>) → boolean
isEmpty() → boolean
removeAll(Collection<?>) → boolean
retainAll(Collection<?>) → boolean
toString() → String
~~~

Inherited from AbstractList

~~~text
equals(Object) → boolean
hashCode() → int
listIterator() → ListIterator<E>
subList(int, int) → List<E>
~~~

Inherited from AbstractSequentialList

~~~text
iterator() → Iterator<E>
~~~

Inherited from Collection

~~~text
parallelStream() → Stream<E>
removeIf(Predicate<? super E>) → boolean
stream() → Stream<E>
toArray(IntFunction<T[]>) → T[]
~~~

Inherited from Iterable

~~~text
forEach(Consumer<? super T>) → void
~~~

Inherited from List

~~~text
replaceAll(UnaryOperator<E>) → void
sort(Comparator<? super E>) → void
~~~

## Vector

[Open diagram](images/jdk17/Vector.png)

Declared in Vector

~~~text
add(E) → boolean
add(int, E) → void
addAll(Collection<? extends E>) → boolean
addAll(int, Collection<? extends E>) → boolean
addElement(E) → void
capacity() → int
clear() → void
clone() → Object
contains(Object) → boolean
containsAll(Collection<?>) → boolean
copyInto(Object[]) → void
elementAt(int) → E
elements() → Enumeration<E>
ensureCapacity(int) → void
equals(Object) → boolean
firstElement() → E
forEach(Consumer<? super E>) → void
get(int) → E
hashCode() → int
indexOf(Object) → int
indexOf(Object, int) → int
insertElementAt(E, int) → void
isEmpty() → boolean
iterator() → Iterator<E>
lastElement() → E
lastIndexOf(Object) → int
lastIndexOf(Object, int) → int
listIterator() → ListIterator<E>
listIterator(int) → ListIterator<E>
remove(Object) → boolean
remove(int) → E
removeAll(Collection<?>) → boolean
removeAllElements() → void
removeElement(Object) → boolean
removeElementAt(int) → void
removeIf(Predicate<? super E>) → boolean
replaceAll(UnaryOperator<E>) → void
retainAll(Collection<?>) → boolean
set(int, E) → E
setElementAt(E, int) → void
setSize(int) → void
size() → int
sort(Comparator<? super E>) → void
spliterator() → Spliterator<E>
subList(int, int) → List<E>
toArray() → Object[]
toArray(T[]) → T[]
toString() → String
trimToSize() → void
~~~

Inherited from Collection

~~~text
parallelStream() → Stream<E>
stream() → Stream<E>
toArray(IntFunction<T[]>) → T[]
~~~

## Stack

[Open diagram](images/jdk17/Stack.png)

Declared in Stack

~~~text
empty() → boolean
peek() → E
pop() → E
push(E) → E
search(Object) → int
~~~

Inherited from Collection

~~~text
parallelStream() → Stream<E>
stream() → Stream<E>
toArray(IntFunction<T[]>) → T[]
~~~

Inherited from Vector

~~~text
add(E) → boolean
add(int, E) → void
addAll(Collection<? extends E>) → boolean
addAll(int, Collection<? extends E>) → boolean
addElement(E) → void
capacity() → int
clear() → void
clone() → Object
contains(Object) → boolean
containsAll(Collection<?>) → boolean
copyInto(Object[]) → void
elementAt(int) → E
elements() → Enumeration<E>
ensureCapacity(int) → void
equals(Object) → boolean
firstElement() → E
forEach(Consumer<? super E>) → void
get(int) → E
hashCode() → int
indexOf(Object) → int
indexOf(Object, int) → int
insertElementAt(E, int) → void
isEmpty() → boolean
iterator() → Iterator<E>
lastElement() → E
lastIndexOf(Object) → int
lastIndexOf(Object, int) → int
listIterator() → ListIterator<E>
listIterator(int) → ListIterator<E>
remove(Object) → boolean
remove(int) → E
removeAll(Collection<?>) → boolean
removeAllElements() → void
removeElement(Object) → boolean
removeElementAt(int) → void
removeIf(Predicate<? super E>) → boolean
replaceAll(UnaryOperator<E>) → void
retainAll(Collection<?>) → boolean
set(int, E) → E
setElementAt(E, int) → void
setSize(int) → void
size() → int
sort(Comparator<? super E>) → void
spliterator() → Spliterator<E>
subList(int, int) → List<E>
toArray() → Object[]
toArray(T[]) → T[]
toString() → String
trimToSize() → void
~~~

## CopyOnWriteArrayList

[Open diagram](images/jdk17/CopyOnWriteArrayList.png)

Declared in CopyOnWriteArrayList

~~~text
add(E) → boolean
add(int, E) → void
addAll(Collection<? extends E>) → boolean
addAll(int, Collection<? extends E>) → boolean
addAllAbsent(Collection<? extends E>) → int
addIfAbsent(E) → boolean
clear() → void
clone() → Object
contains(Object) → boolean
containsAll(Collection<?>) → boolean
equals(Object) → boolean
forEach(Consumer<? super E>) → void
get(int) → E
hashCode() → int
indexOf(E, int) → int
indexOf(Object) → int
isEmpty() → boolean
iterator() → Iterator<E>
lastIndexOf(E, int) → int
lastIndexOf(Object) → int
listIterator() → ListIterator<E>
listIterator(int) → ListIterator<E>
remove(Object) → boolean
remove(int) → E
removeAll(Collection<?>) → boolean
removeIf(Predicate<? super E>) → boolean
replaceAll(UnaryOperator<E>) → void
retainAll(Collection<?>) → boolean
set(int, E) → E
size() → int
sort(Comparator<? super E>) → void
spliterator() → Spliterator<E>
subList(int, int) → List<E>
toArray() → Object[]
toArray(T[]) → T[]
toString() → String
~~~

Inherited from Collection

~~~text
parallelStream() → Stream<E>
stream() → Stream<E>
toArray(IntFunction<T[]>) → T[]
~~~

## Set

[Open diagram](images/jdk17/Set.png)

Declared in Set

~~~text
add(E) → boolean
addAll(Collection<? extends E>) → boolean
clear() → void
contains(Object) → boolean
containsAll(Collection<?>) → boolean
equals(Object) → boolean
hashCode() → int
isEmpty() → boolean
iterator() → Iterator<E>
remove(Object) → boolean
removeAll(Collection<?>) → boolean
retainAll(Collection<?>) → boolean
size() → int
spliterator() → Spliterator<E>
static copyOf(Collection<? extends E>) → Set<E>
static of() → Set<E>
static of(E) → Set<E>
static of(E, E) → Set<E>
static of(E, E, E) → Set<E>
static of(E, E, E, E) → Set<E>
static of(E, E, E, E, E) → Set<E>
static of(E, E, E, E, E, E) → Set<E>
static of(E, E, E, E, E, E, E) → Set<E>
static of(E, E, E, E, E, E, E, E) → Set<E>
static of(E, E, E, E, E, E, E, E, E) → Set<E>
static of(E, E, E, E, E, E, E, E, E, E) → Set<E>
static of(E...) → Set<E>
toArray() → Object[]
toArray(T[]) → T[]
~~~

Inherited from Collection

~~~text
parallelStream() → Stream<E>
removeIf(Predicate<? super E>) → boolean
stream() → Stream<E>
toArray(IntFunction<T[]>) → T[]
~~~

Inherited from Iterable

~~~text
forEach(Consumer<? super T>) → void
~~~

## SortedSet

[Open diagram](images/jdk17/SortedSet.png)

Declared in SortedSet

~~~text
comparator() → Comparator<? super E>
first() → E
headSet(E) → SortedSet<E>
last() → E
spliterator() → Spliterator<E>
subSet(E, E) → SortedSet<E>
tailSet(E) → SortedSet<E>
~~~

Inherited from Collection

~~~text
parallelStream() → Stream<E>
removeIf(Predicate<? super E>) → boolean
stream() → Stream<E>
toArray(IntFunction<T[]>) → T[]
~~~

Inherited from Iterable

~~~text
forEach(Consumer<? super T>) → void
~~~

Inherited from Set

~~~text
add(E) → boolean
addAll(Collection<? extends E>) → boolean
clear() → void
contains(Object) → boolean
containsAll(Collection<?>) → boolean
equals(Object) → boolean
hashCode() → int
isEmpty() → boolean
iterator() → Iterator<E>
remove(Object) → boolean
removeAll(Collection<?>) → boolean
retainAll(Collection<?>) → boolean
size() → int
toArray() → Object[]
toArray(T[]) → T[]
~~~

## NavigableSet

[Open diagram](images/jdk17/NavigableSet.png)

Declared in NavigableSet

~~~text
ceiling(E) → E
descendingIterator() → Iterator<E>
descendingSet() → NavigableSet<E>
floor(E) → E
headSet(E) → SortedSet<E>
headSet(E, boolean) → NavigableSet<E>
higher(E) → E
iterator() → Iterator<E>
lower(E) → E
pollFirst() → E
pollLast() → E
subSet(E, E) → SortedSet<E>
subSet(E, boolean, E, boolean) → NavigableSet<E>
tailSet(E) → SortedSet<E>
tailSet(E, boolean) → NavigableSet<E>
~~~

Inherited from Collection

~~~text
parallelStream() → Stream<E>
removeIf(Predicate<? super E>) → boolean
stream() → Stream<E>
toArray(IntFunction<T[]>) → T[]
~~~

Inherited from Iterable

~~~text
forEach(Consumer<? super T>) → void
~~~

Inherited from Set

~~~text
add(E) → boolean
addAll(Collection<? extends E>) → boolean
clear() → void
contains(Object) → boolean
containsAll(Collection<?>) → boolean
equals(Object) → boolean
hashCode() → int
isEmpty() → boolean
remove(Object) → boolean
removeAll(Collection<?>) → boolean
retainAll(Collection<?>) → boolean
size() → int
toArray() → Object[]
toArray(T[]) → T[]
~~~

Inherited from SortedSet

~~~text
comparator() → Comparator<? super E>
first() → E
last() → E
spliterator() → Spliterator<E>
~~~

## AbstractSet

[Open diagram](images/jdk17/AbstractSet.png)

Declared in AbstractSet

~~~text
equals(Object) → boolean
hashCode() → int
removeAll(Collection<?>) → boolean
~~~

Inherited from AbstractCollection

~~~text
add(E) → boolean
addAll(Collection<? extends E>) → boolean
clear() → void
contains(Object) → boolean
containsAll(Collection<?>) → boolean
isEmpty() → boolean
iterator() → Iterator<E>
remove(Object) → boolean
retainAll(Collection<?>) → boolean
size() → int
toArray() → Object[]
toArray(T[]) → T[]
toString() → String
~~~

Inherited from Collection

~~~text
parallelStream() → Stream<E>
removeIf(Predicate<? super E>) → boolean
stream() → Stream<E>
toArray(IntFunction<T[]>) → T[]
~~~

Inherited from Iterable

~~~text
forEach(Consumer<? super T>) → void
~~~

Inherited from Set

~~~text
spliterator() → Spliterator<E>
~~~

## HashSet

[Open diagram](images/jdk17/HashSet.png)

Declared in HashSet

~~~text
add(E) → boolean
clear() → void
clone() → Object
contains(Object) → boolean
isEmpty() → boolean
iterator() → Iterator<E>
remove(Object) → boolean
size() → int
spliterator() → Spliterator<E>
toArray() → Object[]
toArray(T[]) → T[]
~~~

Inherited from AbstractCollection

~~~text
addAll(Collection<? extends E>) → boolean
containsAll(Collection<?>) → boolean
retainAll(Collection<?>) → boolean
toString() → String
~~~

Inherited from AbstractSet

~~~text
equals(Object) → boolean
hashCode() → int
removeAll(Collection<?>) → boolean
~~~

Inherited from Collection

~~~text
parallelStream() → Stream<E>
removeIf(Predicate<? super E>) → boolean
stream() → Stream<E>
toArray(IntFunction<T[]>) → T[]
~~~

Inherited from Iterable

~~~text
forEach(Consumer<? super T>) → void
~~~

## LinkedHashSet

[Open diagram](images/jdk17/LinkedHashSet.png)

Declared in LinkedHashSet

~~~text
spliterator() → Spliterator<E>
~~~

Inherited from AbstractCollection

~~~text
addAll(Collection<? extends E>) → boolean
containsAll(Collection<?>) → boolean
retainAll(Collection<?>) → boolean
toString() → String
~~~

Inherited from AbstractSet

~~~text
equals(Object) → boolean
hashCode() → int
removeAll(Collection<?>) → boolean
~~~

Inherited from Collection

~~~text
parallelStream() → Stream<E>
removeIf(Predicate<? super E>) → boolean
stream() → Stream<E>
toArray(IntFunction<T[]>) → T[]
~~~

Inherited from HashSet

~~~text
add(E) → boolean
clear() → void
clone() → Object
contains(Object) → boolean
isEmpty() → boolean
iterator() → Iterator<E>
remove(Object) → boolean
size() → int
toArray() → Object[]
toArray(T[]) → T[]
~~~

Inherited from Iterable

~~~text
forEach(Consumer<? super T>) → void
~~~

## TreeSet

[Open diagram](images/jdk17/TreeSet.png)

Declared in TreeSet

~~~text
add(E) → boolean
addAll(Collection<? extends E>) → boolean
ceiling(E) → E
clear() → void
clone() → Object
comparator() → Comparator<? super E>
contains(Object) → boolean
descendingIterator() → Iterator<E>
descendingSet() → NavigableSet<E>
first() → E
floor(E) → E
headSet(E) → SortedSet<E>
headSet(E, boolean) → NavigableSet<E>
higher(E) → E
isEmpty() → boolean
iterator() → Iterator<E>
last() → E
lower(E) → E
pollFirst() → E
pollLast() → E
remove(Object) → boolean
size() → int
spliterator() → Spliterator<E>
subSet(E, E) → SortedSet<E>
subSet(E, boolean, E, boolean) → NavigableSet<E>
tailSet(E) → SortedSet<E>
tailSet(E, boolean) → NavigableSet<E>
~~~

Inherited from AbstractCollection

~~~text
containsAll(Collection<?>) → boolean
retainAll(Collection<?>) → boolean
toArray() → Object[]
toArray(T[]) → T[]
toString() → String
~~~

Inherited from AbstractSet

~~~text
equals(Object) → boolean
hashCode() → int
removeAll(Collection<?>) → boolean
~~~

Inherited from Collection

~~~text
parallelStream() → Stream<E>
removeIf(Predicate<? super E>) → boolean
stream() → Stream<E>
toArray(IntFunction<T[]>) → T[]
~~~

Inherited from Iterable

~~~text
forEach(Consumer<? super T>) → void
~~~

## EnumSet

[Open diagram](images/jdk17/EnumSet.png)

Declared in EnumSet

~~~text
clone() → EnumSet<E>
static allOf(Class<E>) → EnumSet<E>
static complementOf(EnumSet<E>) → EnumSet<E>
static copyOf(Collection<E>) → EnumSet<E>
static copyOf(EnumSet<E>) → EnumSet<E>
static noneOf(Class<E>) → EnumSet<E>
static of(E) → EnumSet<E>
static of(E, E) → EnumSet<E>
static of(E, E, E) → EnumSet<E>
static of(E, E, E, E) → EnumSet<E>
static of(E, E, E, E, E) → EnumSet<E>
static of(E, E...) → EnumSet<E>
static range(E, E) → EnumSet<E>
~~~

Inherited from AbstractCollection

~~~text
add(E) → boolean
addAll(Collection<? extends E>) → boolean
clear() → void
contains(Object) → boolean
containsAll(Collection<?>) → boolean
isEmpty() → boolean
iterator() → Iterator<E>
remove(Object) → boolean
retainAll(Collection<?>) → boolean
size() → int
toArray() → Object[]
toArray(T[]) → T[]
toString() → String
~~~

Inherited from AbstractSet

~~~text
equals(Object) → boolean
hashCode() → int
removeAll(Collection<?>) → boolean
~~~

Inherited from Collection

~~~text
parallelStream() → Stream<E>
removeIf(Predicate<? super E>) → boolean
stream() → Stream<E>
toArray(IntFunction<T[]>) → T[]
~~~

Inherited from Iterable

~~~text
forEach(Consumer<? super T>) → void
~~~

Inherited from Set

~~~text
spliterator() → Spliterator<E>
~~~

## CopyOnWriteArraySet

[Open diagram](images/jdk17/CopyOnWriteArraySet.png)

Declared in CopyOnWriteArraySet

~~~text
add(E) → boolean
addAll(Collection<? extends E>) → boolean
clear() → void
contains(Object) → boolean
containsAll(Collection<?>) → boolean
equals(Object) → boolean
forEach(Consumer<? super E>) → void
isEmpty() → boolean
iterator() → Iterator<E>
remove(Object) → boolean
removeAll(Collection<?>) → boolean
removeIf(Predicate<? super E>) → boolean
retainAll(Collection<?>) → boolean
size() → int
spliterator() → Spliterator<E>
toArray() → Object[]
toArray(T[]) → T[]
~~~

Inherited from AbstractCollection

~~~text
toString() → String
~~~

Inherited from AbstractSet

~~~text
hashCode() → int
~~~

Inherited from Collection

~~~text
parallelStream() → Stream<E>
stream() → Stream<E>
toArray(IntFunction<T[]>) → T[]
~~~

## ConcurrentSkipListSet

[Open diagram](images/jdk17/ConcurrentSkipListSet.png)

Declared in ConcurrentSkipListSet

~~~text
add(E) → boolean
ceiling(E) → E
clear() → void
clone() → ConcurrentSkipListSet<E>
comparator() → Comparator<? super E>
contains(Object) → boolean
descendingIterator() → Iterator<E>
descendingSet() → NavigableSet<E>
equals(Object) → boolean
first() → E
floor(E) → E
headSet(E) → NavigableSet<E>
headSet(E, boolean) → NavigableSet<E>
higher(E) → E
isEmpty() → boolean
iterator() → Iterator<E>
last() → E
lower(E) → E
pollFirst() → E
pollLast() → E
remove(Object) → boolean
removeAll(Collection<?>) → boolean
size() → int
spliterator() → Spliterator<E>
subSet(E, E) → NavigableSet<E>
subSet(E, boolean, E, boolean) → NavigableSet<E>
tailSet(E) → NavigableSet<E>
tailSet(E, boolean) → NavigableSet<E>
~~~

Inherited from AbstractCollection

~~~text
addAll(Collection<? extends E>) → boolean
containsAll(Collection<?>) → boolean
retainAll(Collection<?>) → boolean
toArray() → Object[]
toArray(T[]) → T[]
toString() → String
~~~

Inherited from AbstractSet

~~~text
hashCode() → int
~~~

Inherited from Collection

~~~text
parallelStream() → Stream<E>
removeIf(Predicate<? super E>) → boolean
stream() → Stream<E>
toArray(IntFunction<T[]>) → T[]
~~~

Inherited from Iterable

~~~text
forEach(Consumer<? super T>) → void
~~~

## Queue

[Open diagram](images/jdk17/Queue.png)

Declared in Queue

~~~text
add(E) → boolean
element() → E
offer(E) → boolean
peek() → E
poll() → E
remove() → E
~~~

Inherited from Collection

~~~text
addAll(Collection<? extends E>) → boolean
clear() → void
contains(Object) → boolean
containsAll(Collection<?>) → boolean
equals(Object) → boolean
hashCode() → int
isEmpty() → boolean
iterator() → Iterator<E>
parallelStream() → Stream<E>
remove(Object) → boolean
removeAll(Collection<?>) → boolean
removeIf(Predicate<? super E>) → boolean
retainAll(Collection<?>) → boolean
size() → int
spliterator() → Spliterator<E>
stream() → Stream<E>
toArray() → Object[]
toArray(IntFunction<T[]>) → T[]
toArray(T[]) → T[]
~~~

Inherited from Iterable

~~~text
forEach(Consumer<? super T>) → void
~~~

## Deque

[Open diagram](images/jdk17/Deque.png)

Declared in Deque

~~~text
add(E) → boolean
addAll(Collection<? extends E>) → boolean
addFirst(E) → void
addLast(E) → void
contains(Object) → boolean
descendingIterator() → Iterator<E>
element() → E
getFirst() → E
getLast() → E
iterator() → Iterator<E>
offer(E) → boolean
offerFirst(E) → boolean
offerLast(E) → boolean
peek() → E
peekFirst() → E
peekLast() → E
poll() → E
pollFirst() → E
pollLast() → E
pop() → E
push(E) → void
remove() → E
remove(Object) → boolean
removeFirst() → E
removeFirstOccurrence(Object) → boolean
removeLast() → E
removeLastOccurrence(Object) → boolean
size() → int
~~~

Inherited from Collection

~~~text
clear() → void
containsAll(Collection<?>) → boolean
equals(Object) → boolean
hashCode() → int
isEmpty() → boolean
parallelStream() → Stream<E>
removeAll(Collection<?>) → boolean
removeIf(Predicate<? super E>) → boolean
retainAll(Collection<?>) → boolean
spliterator() → Spliterator<E>
stream() → Stream<E>
toArray() → Object[]
toArray(IntFunction<T[]>) → T[]
toArray(T[]) → T[]
~~~

Inherited from Iterable

~~~text
forEach(Consumer<? super T>) → void
~~~

## AbstractQueue

[Open diagram](images/jdk17/AbstractQueue.png)

Declared in AbstractQueue

~~~text
add(E) → boolean
addAll(Collection<? extends E>) → boolean
clear() → void
element() → E
remove() → E
~~~

Inherited from AbstractCollection

~~~text
contains(Object) → boolean
containsAll(Collection<?>) → boolean
isEmpty() → boolean
iterator() → Iterator<E>
remove(Object) → boolean
removeAll(Collection<?>) → boolean
retainAll(Collection<?>) → boolean
size() → int
toArray() → Object[]
toArray(T[]) → T[]
toString() → String
~~~

Inherited from Collection

~~~text
parallelStream() → Stream<E>
removeIf(Predicate<? super E>) → boolean
spliterator() → Spliterator<E>
stream() → Stream<E>
toArray(IntFunction<T[]>) → T[]
~~~

Inherited from Iterable

~~~text
forEach(Consumer<? super T>) → void
~~~

Inherited from Queue

~~~text
offer(E) → boolean
peek() → E
poll() → E
~~~

## ArrayDeque

[Open diagram](images/jdk17/ArrayDeque.png)

Declared in ArrayDeque

~~~text
add(E) → boolean
addAll(Collection<? extends E>) → boolean
addFirst(E) → void
addLast(E) → void
clear() → void
clone() → ArrayDeque<E>
contains(Object) → boolean
descendingIterator() → Iterator<E>
element() → E
forEach(Consumer<? super E>) → void
getFirst() → E
getLast() → E
isEmpty() → boolean
iterator() → Iterator<E>
offer(E) → boolean
offerFirst(E) → boolean
offerLast(E) → boolean
peek() → E
peekFirst() → E
peekLast() → E
poll() → E
pollFirst() → E
pollLast() → E
pop() → E
push(E) → void
remove() → E
remove(Object) → boolean
removeAll(Collection<?>) → boolean
removeFirst() → E
removeFirstOccurrence(Object) → boolean
removeIf(Predicate<? super E>) → boolean
removeLast() → E
removeLastOccurrence(Object) → boolean
retainAll(Collection<?>) → boolean
size() → int
spliterator() → Spliterator<E>
toArray() → Object[]
toArray(T[]) → T[]
~~~

Inherited from AbstractCollection

~~~text
containsAll(Collection<?>) → boolean
toString() → String
~~~

Inherited from Collection

~~~text
parallelStream() → Stream<E>
stream() → Stream<E>
toArray(IntFunction<T[]>) → T[]
~~~

## PriorityQueue

[Open diagram](images/jdk17/PriorityQueue.png)

Declared in PriorityQueue

~~~text
add(E) → boolean
clear() → void
comparator() → Comparator<? super E>
contains(Object) → boolean
forEach(Consumer<? super E>) → void
iterator() → Iterator<E>
offer(E) → boolean
peek() → E
poll() → E
remove(Object) → boolean
removeAll(Collection<?>) → boolean
removeIf(Predicate<? super E>) → boolean
retainAll(Collection<?>) → boolean
size() → int
spliterator() → Spliterator<E>
toArray() → Object[]
toArray(T[]) → T[]
~~~

Inherited from AbstractCollection

~~~text
containsAll(Collection<?>) → boolean
isEmpty() → boolean
toString() → String
~~~

Inherited from AbstractQueue

~~~text
addAll(Collection<? extends E>) → boolean
element() → E
remove() → E
~~~

Inherited from Collection

~~~text
parallelStream() → Stream<E>
stream() → Stream<E>
toArray(IntFunction<T[]>) → T[]
~~~

## BlockingQueue

[Open diagram](images/jdk17/BlockingQueue.png)

Declared in BlockingQueue

~~~text
add(E) → boolean
contains(Object) → boolean
drainTo(Collection<? super E>) → int
drainTo(Collection<? super E>, int) → int
offer(E) → boolean
offer(E, long, TimeUnit) → boolean
poll(long, TimeUnit) → E
put(E) → void
remainingCapacity() → int
remove(Object) → boolean
take() → E
~~~

Inherited from Collection

~~~text
addAll(Collection<? extends E>) → boolean
clear() → void
containsAll(Collection<?>) → boolean
equals(Object) → boolean
hashCode() → int
isEmpty() → boolean
iterator() → Iterator<E>
parallelStream() → Stream<E>
removeAll(Collection<?>) → boolean
removeIf(Predicate<? super E>) → boolean
retainAll(Collection<?>) → boolean
size() → int
spliterator() → Spliterator<E>
stream() → Stream<E>
toArray() → Object[]
toArray(IntFunction<T[]>) → T[]
toArray(T[]) → T[]
~~~

Inherited from Iterable

~~~text
forEach(Consumer<? super T>) → void
~~~

Inherited from Queue

~~~text
element() → E
peek() → E
poll() → E
remove() → E
~~~

## BlockingDeque

[Open diagram](images/jdk17/BlockingDeque.png)

Declared in BlockingDeque

~~~text
add(E) → boolean
addFirst(E) → void
addLast(E) → void
contains(Object) → boolean
element() → E
iterator() → Iterator<E>
offer(E) → boolean
offer(E, long, TimeUnit) → boolean
offerFirst(E) → boolean
offerFirst(E, long, TimeUnit) → boolean
offerLast(E) → boolean
offerLast(E, long, TimeUnit) → boolean
peek() → E
poll() → E
poll(long, TimeUnit) → E
pollFirst(long, TimeUnit) → E
pollLast(long, TimeUnit) → E
push(E) → void
put(E) → void
putFirst(E) → void
putLast(E) → void
remove() → E
remove(Object) → boolean
removeFirstOccurrence(Object) → boolean
removeLastOccurrence(Object) → boolean
size() → int
take() → E
takeFirst() → E
takeLast() → E
~~~

Inherited from BlockingQueue

~~~text
drainTo(Collection<? super E>) → int
drainTo(Collection<? super E>, int) → int
remainingCapacity() → int
~~~

Inherited from Collection

~~~text
clear() → void
containsAll(Collection<?>) → boolean
equals(Object) → boolean
hashCode() → int
isEmpty() → boolean
parallelStream() → Stream<E>
removeAll(Collection<?>) → boolean
removeIf(Predicate<? super E>) → boolean
retainAll(Collection<?>) → boolean
spliterator() → Spliterator<E>
stream() → Stream<E>
toArray() → Object[]
toArray(IntFunction<T[]>) → T[]
toArray(T[]) → T[]
~~~

Inherited from Deque

~~~text
addAll(Collection<? extends E>) → boolean
descendingIterator() → Iterator<E>
getFirst() → E
getLast() → E
peekFirst() → E
peekLast() → E
pollFirst() → E
pollLast() → E
pop() → E
removeFirst() → E
removeLast() → E
~~~

Inherited from Iterable

~~~text
forEach(Consumer<? super T>) → void
~~~

## TransferQueue

[Open diagram](images/jdk17/TransferQueue.png)

Declared in TransferQueue

~~~text
getWaitingConsumerCount() → int
hasWaitingConsumer() → boolean
transfer(E) → void
tryTransfer(E) → boolean
tryTransfer(E, long, TimeUnit) → boolean
~~~

Inherited from BlockingQueue

~~~text
add(E) → boolean
contains(Object) → boolean
drainTo(Collection<? super E>) → int
drainTo(Collection<? super E>, int) → int
offer(E) → boolean
offer(E, long, TimeUnit) → boolean
poll(long, TimeUnit) → E
put(E) → void
remainingCapacity() → int
remove(Object) → boolean
take() → E
~~~

Inherited from Collection

~~~text
addAll(Collection<? extends E>) → boolean
clear() → void
containsAll(Collection<?>) → boolean
equals(Object) → boolean
hashCode() → int
isEmpty() → boolean
iterator() → Iterator<E>
parallelStream() → Stream<E>
removeAll(Collection<?>) → boolean
removeIf(Predicate<? super E>) → boolean
retainAll(Collection<?>) → boolean
size() → int
spliterator() → Spliterator<E>
stream() → Stream<E>
toArray() → Object[]
toArray(IntFunction<T[]>) → T[]
toArray(T[]) → T[]
~~~

Inherited from Iterable

~~~text
forEach(Consumer<? super T>) → void
~~~

Inherited from Queue

~~~text
element() → E
peek() → E
poll() → E
remove() → E
~~~

## ArrayBlockingQueue

[Open diagram](images/jdk17/ArrayBlockingQueue.png)

Declared in ArrayBlockingQueue

~~~text
add(E) → boolean
clear() → void
contains(Object) → boolean
drainTo(Collection<? super E>) → int
drainTo(Collection<? super E>, int) → int
forEach(Consumer<? super E>) → void
iterator() → Iterator<E>
offer(E) → boolean
offer(E, long, TimeUnit) → boolean
peek() → E
poll() → E
poll(long, TimeUnit) → E
put(E) → void
remainingCapacity() → int
remove(Object) → boolean
removeAll(Collection<?>) → boolean
removeIf(Predicate<? super E>) → boolean
retainAll(Collection<?>) → boolean
size() → int
spliterator() → Spliterator<E>
take() → E
toArray() → Object[]
toArray(T[]) → T[]
toString() → String
~~~

Inherited from AbstractCollection

~~~text
containsAll(Collection<?>) → boolean
isEmpty() → boolean
~~~

Inherited from AbstractQueue

~~~text
addAll(Collection<? extends E>) → boolean
element() → E
remove() → E
~~~

Inherited from Collection

~~~text
parallelStream() → Stream<E>
stream() → Stream<E>
toArray(IntFunction<T[]>) → T[]
~~~

## LinkedBlockingQueue

[Open diagram](images/jdk17/LinkedBlockingQueue.png)

Declared in LinkedBlockingQueue

~~~text
clear() → void
contains(Object) → boolean
drainTo(Collection<? super E>) → int
drainTo(Collection<? super E>, int) → int
forEach(Consumer<? super E>) → void
iterator() → Iterator<E>
offer(E) → boolean
offer(E, long, TimeUnit) → boolean
peek() → E
poll() → E
poll(long, TimeUnit) → E
put(E) → void
remainingCapacity() → int
remove(Object) → boolean
removeAll(Collection<?>) → boolean
removeIf(Predicate<? super E>) → boolean
retainAll(Collection<?>) → boolean
size() → int
spliterator() → Spliterator<E>
take() → E
toArray() → Object[]
toArray(T[]) → T[]
toString() → String
~~~

Inherited from AbstractCollection

~~~text
containsAll(Collection<?>) → boolean
isEmpty() → boolean
~~~

Inherited from AbstractQueue

~~~text
add(E) → boolean
addAll(Collection<? extends E>) → boolean
element() → E
remove() → E
~~~

Inherited from Collection

~~~text
parallelStream() → Stream<E>
stream() → Stream<E>
toArray(IntFunction<T[]>) → T[]
~~~

## LinkedBlockingDeque

[Open diagram](images/jdk17/LinkedBlockingDeque.png)

Declared in LinkedBlockingDeque

~~~text
add(E) → boolean
addAll(Collection<? extends E>) → boolean
addFirst(E) → void
addLast(E) → void
clear() → void
contains(Object) → boolean
descendingIterator() → Iterator<E>
drainTo(Collection<? super E>) → int
drainTo(Collection<? super E>, int) → int
element() → E
forEach(Consumer<? super E>) → void
getFirst() → E
getLast() → E
iterator() → Iterator<E>
offer(E) → boolean
offer(E, long, TimeUnit) → boolean
offerFirst(E) → boolean
offerFirst(E, long, TimeUnit) → boolean
offerLast(E) → boolean
offerLast(E, long, TimeUnit) → boolean
peek() → E
peekFirst() → E
peekLast() → E
poll() → E
poll(long, TimeUnit) → E
pollFirst() → E
pollFirst(long, TimeUnit) → E
pollLast() → E
pollLast(long, TimeUnit) → E
pop() → E
push(E) → void
put(E) → void
putFirst(E) → void
putLast(E) → void
remainingCapacity() → int
remove() → E
remove(Object) → boolean
removeAll(Collection<?>) → boolean
removeFirst() → E
removeFirstOccurrence(Object) → boolean
removeIf(Predicate<? super E>) → boolean
removeLast() → E
removeLastOccurrence(Object) → boolean
retainAll(Collection<?>) → boolean
size() → int
spliterator() → Spliterator<E>
take() → E
takeFirst() → E
takeLast() → E
toArray() → Object[]
toArray(T[]) → T[]
toString() → String
~~~

Inherited from AbstractCollection

~~~text
containsAll(Collection<?>) → boolean
isEmpty() → boolean
~~~

Inherited from Collection

~~~text
parallelStream() → Stream<E>
stream() → Stream<E>
toArray(IntFunction<T[]>) → T[]
~~~

## PriorityBlockingQueue

[Open diagram](images/jdk17/PriorityBlockingQueue.png)

Declared in PriorityBlockingQueue

~~~text
add(E) → boolean
clear() → void
comparator() → Comparator<? super E>
contains(Object) → boolean
drainTo(Collection<? super E>) → int
drainTo(Collection<? super E>, int) → int
forEach(Consumer<? super E>) → void
iterator() → Iterator<E>
offer(E) → boolean
offer(E, long, TimeUnit) → boolean
peek() → E
poll() → E
poll(long, TimeUnit) → E
put(E) → void
remainingCapacity() → int
remove(Object) → boolean
removeAll(Collection<?>) → boolean
removeIf(Predicate<? super E>) → boolean
retainAll(Collection<?>) → boolean
size() → int
spliterator() → Spliterator<E>
take() → E
toArray() → Object[]
toArray(T[]) → T[]
toString() → String
~~~

Inherited from AbstractCollection

~~~text
containsAll(Collection<?>) → boolean
isEmpty() → boolean
~~~

Inherited from AbstractQueue

~~~text
addAll(Collection<? extends E>) → boolean
element() → E
remove() → E
~~~

Inherited from Collection

~~~text
parallelStream() → Stream<E>
stream() → Stream<E>
toArray(IntFunction<T[]>) → T[]
~~~

## DelayQueue

[Open diagram](images/jdk17/DelayQueue.png)

Declared in DelayQueue

~~~text
add(E) → boolean
clear() → void
drainTo(Collection<? super E>) → int
drainTo(Collection<? super E>, int) → int
iterator() → Iterator<E>
offer(E) → boolean
offer(E, long, TimeUnit) → boolean
peek() → E
poll() → E
poll(long, TimeUnit) → E
put(E) → void
remainingCapacity() → int
remove(Object) → boolean
size() → int
take() → E
toArray() → Object[]
toArray(T[]) → T[]
~~~

Inherited from AbstractCollection

~~~text
contains(Object) → boolean
containsAll(Collection<?>) → boolean
isEmpty() → boolean
removeAll(Collection<?>) → boolean
retainAll(Collection<?>) → boolean
toString() → String
~~~

Inherited from AbstractQueue

~~~text
addAll(Collection<? extends E>) → boolean
element() → E
remove() → E
~~~

Inherited from Collection

~~~text
parallelStream() → Stream<E>
removeIf(Predicate<? super E>) → boolean
spliterator() → Spliterator<E>
stream() → Stream<E>
toArray(IntFunction<T[]>) → T[]
~~~

Inherited from Iterable

~~~text
forEach(Consumer<? super T>) → void
~~~

## SynchronousQueue

[Open diagram](images/jdk17/SynchronousQueue.png)

Declared in SynchronousQueue

~~~text
clear() → void
contains(Object) → boolean
containsAll(Collection<?>) → boolean
drainTo(Collection<? super E>) → int
drainTo(Collection<? super E>, int) → int
isEmpty() → boolean
iterator() → Iterator<E>
offer(E) → boolean
offer(E, long, TimeUnit) → boolean
peek() → E
poll() → E
poll(long, TimeUnit) → E
put(E) → void
remainingCapacity() → int
remove(Object) → boolean
removeAll(Collection<?>) → boolean
retainAll(Collection<?>) → boolean
size() → int
spliterator() → Spliterator<E>
take() → E
toArray() → Object[]
toArray(T[]) → T[]
toString() → String
~~~

Inherited from AbstractQueue

~~~text
add(E) → boolean
addAll(Collection<? extends E>) → boolean
element() → E
remove() → E
~~~

Inherited from Collection

~~~text
parallelStream() → Stream<E>
removeIf(Predicate<? super E>) → boolean
stream() → Stream<E>
toArray(IntFunction<T[]>) → T[]
~~~

Inherited from Iterable

~~~text
forEach(Consumer<? super T>) → void
~~~

## LinkedTransferQueue

[Open diagram](images/jdk17/LinkedTransferQueue.png)

Declared in LinkedTransferQueue

~~~text
add(E) → boolean
clear() → void
contains(Object) → boolean
drainTo(Collection<? super E>) → int
drainTo(Collection<? super E>, int) → int
forEach(Consumer<? super E>) → void
getWaitingConsumerCount() → int
hasWaitingConsumer() → boolean
isEmpty() → boolean
iterator() → Iterator<E>
offer(E) → boolean
offer(E, long, TimeUnit) → boolean
peek() → E
poll() → E
poll(long, TimeUnit) → E
put(E) → void
remainingCapacity() → int
remove(Object) → boolean
removeAll(Collection<?>) → boolean
removeIf(Predicate<? super E>) → boolean
retainAll(Collection<?>) → boolean
size() → int
spliterator() → Spliterator<E>
take() → E
toArray() → Object[]
toArray(T[]) → T[]
toString() → String
transfer(E) → void
tryTransfer(E) → boolean
tryTransfer(E, long, TimeUnit) → boolean
~~~

Inherited from AbstractCollection

~~~text
containsAll(Collection<?>) → boolean
~~~

Inherited from AbstractQueue

~~~text
addAll(Collection<? extends E>) → boolean
element() → E
remove() → E
~~~

Inherited from Collection

~~~text
parallelStream() → Stream<E>
stream() → Stream<E>
toArray(IntFunction<T[]>) → T[]
~~~

## ConcurrentLinkedQueue

[Open diagram](images/jdk17/ConcurrentLinkedQueue.png)

Declared in ConcurrentLinkedQueue

~~~text
add(E) → boolean
addAll(Collection<? extends E>) → boolean
clear() → void
contains(Object) → boolean
forEach(Consumer<? super E>) → void
isEmpty() → boolean
iterator() → Iterator<E>
offer(E) → boolean
peek() → E
poll() → E
remove(Object) → boolean
removeAll(Collection<?>) → boolean
removeIf(Predicate<? super E>) → boolean
retainAll(Collection<?>) → boolean
size() → int
spliterator() → Spliterator<E>
toArray() → Object[]
toArray(T[]) → T[]
toString() → String
~~~

Inherited from AbstractCollection

~~~text
containsAll(Collection<?>) → boolean
~~~

Inherited from AbstractQueue

~~~text
element() → E
remove() → E
~~~

Inherited from Collection

~~~text
parallelStream() → Stream<E>
stream() → Stream<E>
toArray(IntFunction<T[]>) → T[]
~~~

## ConcurrentLinkedDeque

[Open diagram](images/jdk17/ConcurrentLinkedDeque.png)

Declared in ConcurrentLinkedDeque

~~~text
add(E) → boolean
addAll(Collection<? extends E>) → boolean
addFirst(E) → void
addLast(E) → void
clear() → void
contains(Object) → boolean
descendingIterator() → Iterator<E>
element() → E
forEach(Consumer<? super E>) → void
getFirst() → E
getLast() → E
isEmpty() → boolean
iterator() → Iterator<E>
offer(E) → boolean
offerFirst(E) → boolean
offerLast(E) → boolean
peek() → E
peekFirst() → E
peekLast() → E
poll() → E
pollFirst() → E
pollLast() → E
pop() → E
push(E) → void
remove() → E
remove(Object) → boolean
removeAll(Collection<?>) → boolean
removeFirst() → E
removeFirstOccurrence(Object) → boolean
removeIf(Predicate<? super E>) → boolean
removeLast() → E
removeLastOccurrence(Object) → boolean
retainAll(Collection<?>) → boolean
size() → int
spliterator() → Spliterator<E>
toArray() → Object[]
toArray(T[]) → T[]
toString() → String
~~~

Inherited from AbstractCollection

~~~text
containsAll(Collection<?>) → boolean
~~~

Inherited from Collection

~~~text
parallelStream() → Stream<E>
stream() → Stream<E>
toArray(IntFunction<T[]>) → T[]
~~~

## Map

[Open diagram](images/jdk17/Map.png)

Declared in Map

~~~text
clear() → void
compute(K, BiFunction<? super K, ? super V, ? extends V>) → V
computeIfAbsent(K, Function<? super K, ? extends V>) → V
computeIfPresent(K, BiFunction<? super K, ? super V, ? extends V>) → V
containsKey(Object) → boolean
containsValue(Object) → boolean
entrySet() → Set<Map.Entry<K, V>>
equals(Object) → boolean
forEach(BiConsumer<? super K, ? super V>) → void
get(Object) → V
getOrDefault(Object, V) → V
hashCode() → int
isEmpty() → boolean
keySet() → Set<K>
merge(K, V, BiFunction<? super V, ? super V, ? extends V>) → V
put(K, V) → V
putAll(Map<? extends K, ? extends V>) → void
putIfAbsent(K, V) → V
remove(Object) → V
remove(Object, Object) → boolean
replace(K, V) → V
replace(K, V, V) → boolean
replaceAll(BiFunction<? super K, ? super V, ? extends V>) → void
size() → int
static copyOf(Map<? extends K, ? extends V>) → Map<K, V>
static entry(K, V) → Map.Entry<K, V>
static of() → Map<K, V>
static of(K, V) → Map<K, V>
static of(K, V, K, V) → Map<K, V>
static of(K, V, K, V, K, V) → Map<K, V>
static of(K, V, K, V, K, V, K, V) → Map<K, V>
static of(K, V, K, V, K, V, K, V, K, V) → Map<K, V>
static of(K, V, K, V, K, V, K, V, K, V, K, V) → Map<K, V>
static of(K, V, K, V, K, V, K, V, K, V, K, V, K, V) → Map<K, V>
static of(K, V, K, V, K, V, K, V, K, V, K, V, K, V, K, V) → Map<K, V>
static of(K, V, K, V, K, V, K, V, K, V, K, V, K, V, K, V, K, V) → Map<K, V>
static of(K, V, K, V, K, V, K, V, K, V, K, V, K, V, K, V, K, V, K, V) → Map<K, V>
static ofEntries(Map.Entry<? extends K, ? extends V>...) → Map<K, V>
values() → Collection<V>
~~~

## Map.Entry

[Open diagram](images/jdk17/Map.Entry.png)

Declared in Map.Entry

~~~text
equals(Object) → boolean
getKey() → K
getValue() → V
hashCode() → int
setValue(V) → V
static comparingByKey() → Comparator<Map.Entry<K, V>>
static comparingByKey(Comparator<? super K>) → Comparator<Map.Entry<K, V>>
static comparingByValue() → Comparator<Map.Entry<K, V>>
static comparingByValue(Comparator<? super V>) → Comparator<Map.Entry<K, V>>
static copyOf(Map.Entry<? extends K, ? extends V>) → Map.Entry<K, V>
~~~

## SortedMap

[Open diagram](images/jdk17/SortedMap.png)

Declared in SortedMap

~~~text
comparator() → Comparator<? super K>
entrySet() → Set<Map.Entry<K, V>>
firstKey() → K
headMap(K) → SortedMap<K, V>
keySet() → Set<K>
lastKey() → K
subMap(K, K) → SortedMap<K, V>
tailMap(K) → SortedMap<K, V>
values() → Collection<V>
~~~

Inherited from Map

~~~text
clear() → void
compute(K, BiFunction<? super K, ? super V, ? extends V>) → V
computeIfAbsent(K, Function<? super K, ? extends V>) → V
computeIfPresent(K, BiFunction<? super K, ? super V, ? extends V>) → V
containsKey(Object) → boolean
containsValue(Object) → boolean
equals(Object) → boolean
forEach(BiConsumer<? super K, ? super V>) → void
get(Object) → V
getOrDefault(Object, V) → V
hashCode() → int
isEmpty() → boolean
merge(K, V, BiFunction<? super V, ? super V, ? extends V>) → V
put(K, V) → V
putAll(Map<? extends K, ? extends V>) → void
putIfAbsent(K, V) → V
remove(Object) → V
remove(Object, Object) → boolean
replace(K, V) → V
replace(K, V, V) → boolean
replaceAll(BiFunction<? super K, ? super V, ? extends V>) → void
size() → int
~~~

## NavigableMap

[Open diagram](images/jdk17/NavigableMap.png)

Declared in NavigableMap

~~~text
ceilingEntry(K) → Map.Entry<K, V>
ceilingKey(K) → K
descendingKeySet() → NavigableSet<K>
descendingMap() → NavigableMap<K, V>
firstEntry() → Map.Entry<K, V>
floorEntry(K) → Map.Entry<K, V>
floorKey(K) → K
headMap(K) → SortedMap<K, V>
headMap(K, boolean) → NavigableMap<K, V>
higherEntry(K) → Map.Entry<K, V>
higherKey(K) → K
lastEntry() → Map.Entry<K, V>
lowerEntry(K) → Map.Entry<K, V>
lowerKey(K) → K
navigableKeySet() → NavigableSet<K>
pollFirstEntry() → Map.Entry<K, V>
pollLastEntry() → Map.Entry<K, V>
subMap(K, K) → SortedMap<K, V>
subMap(K, boolean, K, boolean) → NavigableMap<K, V>
tailMap(K) → SortedMap<K, V>
tailMap(K, boolean) → NavigableMap<K, V>
~~~

Inherited from Map

~~~text
clear() → void
compute(K, BiFunction<? super K, ? super V, ? extends V>) → V
computeIfAbsent(K, Function<? super K, ? extends V>) → V
computeIfPresent(K, BiFunction<? super K, ? super V, ? extends V>) → V
containsKey(Object) → boolean
containsValue(Object) → boolean
equals(Object) → boolean
forEach(BiConsumer<? super K, ? super V>) → void
get(Object) → V
getOrDefault(Object, V) → V
hashCode() → int
isEmpty() → boolean
merge(K, V, BiFunction<? super V, ? super V, ? extends V>) → V
put(K, V) → V
putAll(Map<? extends K, ? extends V>) → void
putIfAbsent(K, V) → V
remove(Object) → V
remove(Object, Object) → boolean
replace(K, V) → V
replace(K, V, V) → boolean
replaceAll(BiFunction<? super K, ? super V, ? extends V>) → void
size() → int
~~~

Inherited from SortedMap

~~~text
comparator() → Comparator<? super K>
entrySet() → Set<Map.Entry<K, V>>
firstKey() → K
keySet() → Set<K>
lastKey() → K
values() → Collection<V>
~~~

## AbstractMap

[Open diagram](images/jdk17/AbstractMap.png)

Declared in AbstractMap

~~~text
clear() → void
containsKey(Object) → boolean
containsValue(Object) → boolean
entrySet() → Set<Map.Entry<K, V>>
equals(Object) → boolean
get(Object) → V
hashCode() → int
isEmpty() → boolean
keySet() → Set<K>
put(K, V) → V
putAll(Map<? extends K, ? extends V>) → void
remove(Object) → V
size() → int
toString() → String
values() → Collection<V>
~~~

Inherited from Map

~~~text
compute(K, BiFunction<? super K, ? super V, ? extends V>) → V
computeIfAbsent(K, Function<? super K, ? extends V>) → V
computeIfPresent(K, BiFunction<? super K, ? super V, ? extends V>) → V
forEach(BiConsumer<? super K, ? super V>) → void
getOrDefault(Object, V) → V
merge(K, V, BiFunction<? super V, ? super V, ? extends V>) → V
putIfAbsent(K, V) → V
remove(Object, Object) → boolean
replace(K, V) → V
replace(K, V, V) → boolean
replaceAll(BiFunction<? super K, ? super V, ? extends V>) → void
~~~

## HashMap

[Open diagram](images/jdk17/HashMap.png)

Declared in HashMap

~~~text
clear() → void
clone() → Object
compute(K, BiFunction<? super K, ? super V, ? extends V>) → V
computeIfAbsent(K, Function<? super K, ? extends V>) → V
computeIfPresent(K, BiFunction<? super K, ? super V, ? extends V>) → V
containsKey(Object) → boolean
containsValue(Object) → boolean
entrySet() → Set<Map.Entry<K, V>>
forEach(BiConsumer<? super K, ? super V>) → void
get(Object) → V
getOrDefault(Object, V) → V
isEmpty() → boolean
keySet() → Set<K>
merge(K, V, BiFunction<? super V, ? super V, ? extends V>) → V
put(K, V) → V
putAll(Map<? extends K, ? extends V>) → void
putIfAbsent(K, V) → V
remove(Object) → V
remove(Object, Object) → boolean
replace(K, V) → V
replace(K, V, V) → boolean
replaceAll(BiFunction<? super K, ? super V, ? extends V>) → void
size() → int
values() → Collection<V>
~~~

Inherited from AbstractMap

~~~text
equals(Object) → boolean
hashCode() → int
toString() → String
~~~

## LinkedHashMap

[Open diagram](images/jdk17/LinkedHashMap.png)

Declared in LinkedHashMap

~~~text
clear() → void
containsValue(Object) → boolean
entrySet() → Set<Map.Entry<K, V>>
forEach(BiConsumer<? super K, ? super V>) → void
get(Object) → V
getOrDefault(Object, V) → V
keySet() → Set<K>
replaceAll(BiFunction<? super K, ? super V, ? extends V>) → void
values() → Collection<V>
~~~

Inherited from AbstractMap

~~~text
equals(Object) → boolean
hashCode() → int
toString() → String
~~~

Inherited from HashMap

~~~text
clone() → Object
compute(K, BiFunction<? super K, ? super V, ? extends V>) → V
computeIfAbsent(K, Function<? super K, ? extends V>) → V
computeIfPresent(K, BiFunction<? super K, ? super V, ? extends V>) → V
containsKey(Object) → boolean
isEmpty() → boolean
merge(K, V, BiFunction<? super V, ? super V, ? extends V>) → V
put(K, V) → V
putAll(Map<? extends K, ? extends V>) → void
putIfAbsent(K, V) → V
remove(Object) → V
remove(Object, Object) → boolean
replace(K, V) → V
replace(K, V, V) → boolean
size() → int
~~~

## TreeMap

[Open diagram](images/jdk17/TreeMap.png)

Declared in TreeMap

~~~text
ceilingEntry(K) → Map.Entry<K, V>
ceilingKey(K) → K
clear() → void
clone() → Object
comparator() → Comparator<? super K>
compute(K, BiFunction<? super K, ? super V, ? extends V>) → V
computeIfAbsent(K, Function<? super K, ? extends V>) → V
computeIfPresent(K, BiFunction<? super K, ? super V, ? extends V>) → V
containsKey(Object) → boolean
containsValue(Object) → boolean
descendingKeySet() → NavigableSet<K>
descendingMap() → NavigableMap<K, V>
entrySet() → Set<Map.Entry<K, V>>
firstEntry() → Map.Entry<K, V>
firstKey() → K
floorEntry(K) → Map.Entry<K, V>
floorKey(K) → K
forEach(BiConsumer<? super K, ? super V>) → void
get(Object) → V
headMap(K) → SortedMap<K, V>
headMap(K, boolean) → NavigableMap<K, V>
higherEntry(K) → Map.Entry<K, V>
higherKey(K) → K
keySet() → Set<K>
lastEntry() → Map.Entry<K, V>
lastKey() → K
lowerEntry(K) → Map.Entry<K, V>
lowerKey(K) → K
merge(K, V, BiFunction<? super V, ? super V, ? extends V>) → V
navigableKeySet() → NavigableSet<K>
pollFirstEntry() → Map.Entry<K, V>
pollLastEntry() → Map.Entry<K, V>
put(K, V) → V
putAll(Map<? extends K, ? extends V>) → void
putIfAbsent(K, V) → V
remove(Object) → V
replace(K, V) → V
replace(K, V, V) → boolean
replaceAll(BiFunction<? super K, ? super V, ? extends V>) → void
size() → int
subMap(K, K) → SortedMap<K, V>
subMap(K, boolean, K, boolean) → NavigableMap<K, V>
tailMap(K) → SortedMap<K, V>
tailMap(K, boolean) → NavigableMap<K, V>
values() → Collection<V>
~~~

Inherited from AbstractMap

~~~text
equals(Object) → boolean
hashCode() → int
isEmpty() → boolean
toString() → String
~~~

Inherited from Map

~~~text
getOrDefault(Object, V) → V
remove(Object, Object) → boolean
~~~

## EnumMap

[Open diagram](images/jdk17/EnumMap.png)

Declared in EnumMap

~~~text
clear() → void
clone() → EnumMap<K, V>
containsKey(Object) → boolean
containsValue(Object) → boolean
entrySet() → Set<Map.Entry<K, V>>
equals(Object) → boolean
get(Object) → V
hashCode() → int
keySet() → Set<K>
put(K, V) → V
putAll(Map<? extends K, ? extends V>) → void
remove(Object) → V
size() → int
values() → Collection<V>
~~~

Inherited from AbstractMap

~~~text
isEmpty() → boolean
toString() → String
~~~

Inherited from Map

~~~text
compute(K, BiFunction<? super K, ? super V, ? extends V>) → V
computeIfAbsent(K, Function<? super K, ? extends V>) → V
computeIfPresent(K, BiFunction<? super K, ? super V, ? extends V>) → V
forEach(BiConsumer<? super K, ? super V>) → void
getOrDefault(Object, V) → V
merge(K, V, BiFunction<? super V, ? super V, ? extends V>) → V
putIfAbsent(K, V) → V
remove(Object, Object) → boolean
replace(K, V) → V
replace(K, V, V) → boolean
replaceAll(BiFunction<? super K, ? super V, ? extends V>) → void
~~~

## WeakHashMap

[Open diagram](images/jdk17/WeakHashMap.png)

Declared in WeakHashMap

~~~text
clear() → void
containsKey(Object) → boolean
containsValue(Object) → boolean
entrySet() → Set<Map.Entry<K, V>>
forEach(BiConsumer<? super K, ? super V>) → void
get(Object) → V
isEmpty() → boolean
keySet() → Set<K>
put(K, V) → V
putAll(Map<? extends K, ? extends V>) → void
remove(Object) → V
replaceAll(BiFunction<? super K, ? super V, ? extends V>) → void
size() → int
values() → Collection<V>
~~~

Inherited from AbstractMap

~~~text
equals(Object) → boolean
hashCode() → int
toString() → String
~~~

Inherited from Map

~~~text
compute(K, BiFunction<? super K, ? super V, ? extends V>) → V
computeIfAbsent(K, Function<? super K, ? extends V>) → V
computeIfPresent(K, BiFunction<? super K, ? super V, ? extends V>) → V
getOrDefault(Object, V) → V
merge(K, V, BiFunction<? super V, ? super V, ? extends V>) → V
putIfAbsent(K, V) → V
remove(Object, Object) → boolean
replace(K, V) → V
replace(K, V, V) → boolean
~~~

## IdentityHashMap

[Open diagram](images/jdk17/IdentityHashMap.png)

Declared in IdentityHashMap

~~~text
clear() → void
clone() → Object
containsKey(Object) → boolean
containsValue(Object) → boolean
entrySet() → Set<Map.Entry<K, V>>
equals(Object) → boolean
forEach(BiConsumer<? super K, ? super V>) → void
get(Object) → V
hashCode() → int
isEmpty() → boolean
keySet() → Set<K>
put(K, V) → V
putAll(Map<? extends K, ? extends V>) → void
remove(Object) → V
replaceAll(BiFunction<? super K, ? super V, ? extends V>) → void
size() → int
values() → Collection<V>
~~~

Inherited from AbstractMap

~~~text
toString() → String
~~~

Inherited from Map

~~~text
compute(K, BiFunction<? super K, ? super V, ? extends V>) → V
computeIfAbsent(K, Function<? super K, ? extends V>) → V
computeIfPresent(K, BiFunction<? super K, ? super V, ? extends V>) → V
getOrDefault(Object, V) → V
merge(K, V, BiFunction<? super V, ? super V, ? extends V>) → V
putIfAbsent(K, V) → V
remove(Object, Object) → boolean
replace(K, V) → V
replace(K, V, V) → boolean
~~~

## Dictionary

[Open diagram](images/jdk17/Dictionary.png)

Declared in Dictionary

~~~text
elements() → Enumeration<V>
get(Object) → V
isEmpty() → boolean
keys() → Enumeration<K>
put(K, V) → V
remove(Object) → V
size() → int
~~~

## Hashtable

[Open diagram](images/jdk17/Hashtable.png)

Declared in Hashtable

~~~text
clear() → void
clone() → Object
compute(K, BiFunction<? super K, ? super V, ? extends V>) → V
computeIfAbsent(K, Function<? super K, ? extends V>) → V
computeIfPresent(K, BiFunction<? super K, ? super V, ? extends V>) → V
contains(Object) → boolean
containsKey(Object) → boolean
containsValue(Object) → boolean
elements() → Enumeration<V>
entrySet() → Set<Map.Entry<K, V>>
equals(Object) → boolean
forEach(BiConsumer<? super K, ? super V>) → void
get(Object) → V
getOrDefault(Object, V) → V
hashCode() → int
isEmpty() → boolean
keySet() → Set<K>
keys() → Enumeration<K>
merge(K, V, BiFunction<? super V, ? super V, ? extends V>) → V
put(K, V) → V
putAll(Map<? extends K, ? extends V>) → void
putIfAbsent(K, V) → V
remove(Object) → V
remove(Object, Object) → boolean
replace(K, V) → V
replace(K, V, V) → boolean
replaceAll(BiFunction<? super K, ? super V, ? extends V>) → void
size() → int
toString() → String
values() → Collection<V>
~~~

## Properties

[Open diagram](images/jdk17/Properties.png)

Declared in Properties

~~~text
clear() → void
clone() → Object
compute(Object, BiFunction<? super Object, ? super Object, ?>) → Object
computeIfAbsent(Object, Function<? super Object, ?>) → Object
computeIfPresent(Object, BiFunction<? super Object, ? super Object, ?>) → Object
contains(Object) → boolean
containsKey(Object) → boolean
containsValue(Object) → boolean
elements() → Enumeration<Object>
entrySet() → Set<Map.Entry<Object, Object>>
equals(Object) → boolean
forEach(BiConsumer<? super Object, ? super Object>) → void
get(Object) → Object
getOrDefault(Object, Object) → Object
getProperty(String) → String
getProperty(String, String) → String
hashCode() → int
isEmpty() → boolean
keySet() → Set<Object>
keys() → Enumeration<Object>
list(PrintStream) → void
list(PrintWriter) → void
load(InputStream) → void
load(Reader) → void
loadFromXML(InputStream) → void
merge(Object, Object, BiFunction<? super Object, ? super Object, ?>) → Object
propertyNames() → Enumeration<?>
put(Object, Object) → Object
putAll(Map<?, ?>) → void
putIfAbsent(Object, Object) → Object
remove(Object) → Object
remove(Object, Object) → boolean
replace(Object, Object) → Object
replace(Object, Object, Object) → boolean
replaceAll(BiFunction<? super Object, ? super Object, ?>) → void
save(OutputStream, String) → void
setProperty(String, String) → Object
size() → int
store(OutputStream, String) → void
store(Writer, String) → void
storeToXML(OutputStream, String) → void
storeToXML(OutputStream, String, Charset) → void
storeToXML(OutputStream, String, String) → void
stringPropertyNames() → Set<String>
toString() → String
values() → Collection<Object>
~~~

## ConcurrentMap

[Open diagram](images/jdk17/ConcurrentMap.png)

Declared in ConcurrentMap

~~~text
compute(K, BiFunction<? super K, ? super V, ? extends V>) → V
computeIfAbsent(K, Function<? super K, ? extends V>) → V
computeIfPresent(K, BiFunction<? super K, ? super V, ? extends V>) → V
forEach(BiConsumer<? super K, ? super V>) → void
getOrDefault(Object, V) → V
merge(K, V, BiFunction<? super V, ? super V, ? extends V>) → V
putIfAbsent(K, V) → V
remove(Object, Object) → boolean
replace(K, V) → V
replace(K, V, V) → boolean
replaceAll(BiFunction<? super K, ? super V, ? extends V>) → void
~~~

Inherited from Map

~~~text
clear() → void
containsKey(Object) → boolean
containsValue(Object) → boolean
entrySet() → Set<Map.Entry<K, V>>
equals(Object) → boolean
get(Object) → V
hashCode() → int
isEmpty() → boolean
keySet() → Set<K>
put(K, V) → V
putAll(Map<? extends K, ? extends V>) → void
remove(Object) → V
size() → int
values() → Collection<V>
~~~

## ConcurrentNavigableMap

[Open diagram](images/jdk17/ConcurrentNavigableMap.png)

Declared in ConcurrentNavigableMap

~~~text
descendingKeySet() → NavigableSet<K>
descendingMap() → ConcurrentNavigableMap<K, V>
headMap(K) → ConcurrentNavigableMap<K, V>
headMap(K, boolean) → ConcurrentNavigableMap<K, V>
keySet() → NavigableSet<K>
navigableKeySet() → NavigableSet<K>
subMap(K, K) → ConcurrentNavigableMap<K, V>
subMap(K, boolean, K, boolean) → ConcurrentNavigableMap<K, V>
tailMap(K) → ConcurrentNavigableMap<K, V>
tailMap(K, boolean) → ConcurrentNavigableMap<K, V>
~~~

Inherited from ConcurrentMap

~~~text
compute(K, BiFunction<? super K, ? super V, ? extends V>) → V
computeIfAbsent(K, Function<? super K, ? extends V>) → V
computeIfPresent(K, BiFunction<? super K, ? super V, ? extends V>) → V
forEach(BiConsumer<? super K, ? super V>) → void
getOrDefault(Object, V) → V
merge(K, V, BiFunction<? super V, ? super V, ? extends V>) → V
putIfAbsent(K, V) → V
remove(Object, Object) → boolean
replace(K, V) → V
replace(K, V, V) → boolean
replaceAll(BiFunction<? super K, ? super V, ? extends V>) → void
~~~

Inherited from Map

~~~text
clear() → void
containsKey(Object) → boolean
containsValue(Object) → boolean
equals(Object) → boolean
get(Object) → V
hashCode() → int
isEmpty() → boolean
put(K, V) → V
putAll(Map<? extends K, ? extends V>) → void
remove(Object) → V
size() → int
~~~

Inherited from NavigableMap

~~~text
ceilingEntry(K) → Map.Entry<K, V>
ceilingKey(K) → K
firstEntry() → Map.Entry<K, V>
floorEntry(K) → Map.Entry<K, V>
floorKey(K) → K
higherEntry(K) → Map.Entry<K, V>
higherKey(K) → K
lastEntry() → Map.Entry<K, V>
lowerEntry(K) → Map.Entry<K, V>
lowerKey(K) → K
pollFirstEntry() → Map.Entry<K, V>
pollLastEntry() → Map.Entry<K, V>
~~~

Inherited from SortedMap

~~~text
comparator() → Comparator<? super K>
entrySet() → Set<Map.Entry<K, V>>
firstKey() → K
lastKey() → K
values() → Collection<V>
~~~

## ConcurrentHashMap

[Open diagram](images/jdk17/ConcurrentHashMap.png)

Declared in ConcurrentHashMap

~~~text
clear() → void
compute(K, BiFunction<? super K, ? super V, ? extends V>) → V
computeIfAbsent(K, Function<? super K, ? extends V>) → V
computeIfPresent(K, BiFunction<? super K, ? super V, ? extends V>) → V
contains(Object) → boolean
containsKey(Object) → boolean
containsValue(Object) → boolean
elements() → Enumeration<V>
entrySet() → Set<Map.Entry<K, V>>
equals(Object) → boolean
forEach(BiConsumer<? super K, ? super V>) → void
forEach(long, BiConsumer<? super K, ? super V>) → void
forEach(long, BiFunction<? super K, ? super V, ? extends U>, Consumer<? super U>) → void
forEachEntry(long, Consumer<? super Map.Entry<K, V>>) → void
forEachEntry(long, Function<Map.Entry<K, V>, ? extends U>, Consumer<? super U>) → void
forEachKey(long, Consumer<? super K>) → void
forEachKey(long, Function<? super K, ? extends U>, Consumer<? super U>) → void
forEachValue(long, Consumer<? super V>) → void
forEachValue(long, Function<? super V, ? extends U>, Consumer<? super U>) → void
get(Object) → V
getOrDefault(Object, V) → V
hashCode() → int
isEmpty() → boolean
keySet() → ConcurrentHashMap.KeySetView<K, V>
keySet(V) → ConcurrentHashMap.KeySetView<K, V>
keys() → Enumeration<K>
mappingCount() → long
merge(K, V, BiFunction<? super V, ? super V, ? extends V>) → V
put(K, V) → V
putAll(Map<? extends K, ? extends V>) → void
putIfAbsent(K, V) → V
reduce(long, BiFunction<? super K, ? super V, ? extends U>, BiFunction<? super U, ? super U, ? extends U>) → U
reduceEntries(long, BiFunction<Map.Entry<K, V>, Map.Entry<K, V>, ? extends Map.Entry<K, V>>) → Map.Entry<K, V>
reduceEntries(long, Function<Map.Entry<K, V>, ? extends U>, BiFunction<? super U, ? super U, ? extends U>) → U
reduceEntriesToDouble(long, ToDoubleFunction<Map.Entry<K, V>>, double, DoubleBinaryOperator) → double
reduceEntriesToInt(long, ToIntFunction<Map.Entry<K, V>>, int, IntBinaryOperator) → int
reduceEntriesToLong(long, ToLongFunction<Map.Entry<K, V>>, long, LongBinaryOperator) → long
reduceKeys(long, BiFunction<? super K, ? super K, ? extends K>) → K
reduceKeys(long, Function<? super K, ? extends U>, BiFunction<? super U, ? super U, ? extends U>) → U
reduceKeysToDouble(long, ToDoubleFunction<? super K>, double, DoubleBinaryOperator) → double
reduceKeysToInt(long, ToIntFunction<? super K>, int, IntBinaryOperator) → int
reduceKeysToLong(long, ToLongFunction<? super K>, long, LongBinaryOperator) → long
reduceToDouble(long, ToDoubleBiFunction<? super K, ? super V>, double, DoubleBinaryOperator) → double
reduceToInt(long, ToIntBiFunction<? super K, ? super V>, int, IntBinaryOperator) → int
reduceToLong(long, ToLongBiFunction<? super K, ? super V>, long, LongBinaryOperator) → long
reduceValues(long, BiFunction<? super V, ? super V, ? extends V>) → V
reduceValues(long, Function<? super V, ? extends U>, BiFunction<? super U, ? super U, ? extends U>) → U
reduceValuesToDouble(long, ToDoubleFunction<? super V>, double, DoubleBinaryOperator) → double
reduceValuesToInt(long, ToIntFunction<? super V>, int, IntBinaryOperator) → int
reduceValuesToLong(long, ToLongFunction<? super V>, long, LongBinaryOperator) → long
remove(Object) → V
remove(Object, Object) → boolean
replace(K, V) → V
replace(K, V, V) → boolean
replaceAll(BiFunction<? super K, ? super V, ? extends V>) → void
search(long, BiFunction<? super K, ? super V, ? extends U>) → U
searchEntries(long, Function<Map.Entry<K, V>, ? extends U>) → U
searchKeys(long, Function<? super K, ? extends U>) → U
searchValues(long, Function<? super V, ? extends U>) → U
size() → int
static newKeySet() → ConcurrentHashMap.KeySetView<K, Boolean>
static newKeySet(int) → ConcurrentHashMap.KeySetView<K, Boolean>
toString() → String
values() → Collection<V>
~~~

## ConcurrentSkipListMap

[Open diagram](images/jdk17/ConcurrentSkipListMap.png)

Declared in ConcurrentSkipListMap

~~~text
ceilingEntry(K) → Map.Entry<K, V>
ceilingKey(K) → K
clear() → void
clone() → ConcurrentSkipListMap<K, V>
comparator() → Comparator<? super K>
compute(K, BiFunction<? super K, ? super V, ? extends V>) → V
computeIfAbsent(K, Function<? super K, ? extends V>) → V
computeIfPresent(K, BiFunction<? super K, ? super V, ? extends V>) → V
containsKey(Object) → boolean
containsValue(Object) → boolean
descendingKeySet() → NavigableSet<K>
descendingMap() → ConcurrentNavigableMap<K, V>
entrySet() → Set<Map.Entry<K, V>>
equals(Object) → boolean
firstEntry() → Map.Entry<K, V>
firstKey() → K
floorEntry(K) → Map.Entry<K, V>
floorKey(K) → K
forEach(BiConsumer<? super K, ? super V>) → void
get(Object) → V
getOrDefault(Object, V) → V
headMap(K) → ConcurrentNavigableMap<K, V>
headMap(K, boolean) → ConcurrentNavigableMap<K, V>
higherEntry(K) → Map.Entry<K, V>
higherKey(K) → K
isEmpty() → boolean
keySet() → NavigableSet<K>
lastEntry() → Map.Entry<K, V>
lastKey() → K
lowerEntry(K) → Map.Entry<K, V>
lowerKey(K) → K
merge(K, V, BiFunction<? super V, ? super V, ? extends V>) → V
navigableKeySet() → NavigableSet<K>
pollFirstEntry() → Map.Entry<K, V>
pollLastEntry() → Map.Entry<K, V>
put(K, V) → V
putIfAbsent(K, V) → V
remove(Object) → V
remove(Object, Object) → boolean
replace(K, V) → V
replace(K, V, V) → boolean
replaceAll(BiFunction<? super K, ? super V, ? extends V>) → void
size() → int
subMap(K, K) → ConcurrentNavigableMap<K, V>
subMap(K, boolean, K, boolean) → ConcurrentNavigableMap<K, V>
tailMap(K) → ConcurrentNavigableMap<K, V>
tailMap(K, boolean) → ConcurrentNavigableMap<K, V>
values() → Collection<V>
~~~

Inherited from AbstractMap

~~~text
hashCode() → int
putAll(Map<? extends K, ? extends V>) → void
toString() → String
~~~
