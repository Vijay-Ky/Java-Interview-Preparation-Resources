# 📦 Java Collections & Stream API Interview Guide

> A deep-dive, searchable Markdown guide covering **Java Collections internals**, **Big-O trade-offs**, **concurrent collections**, **Stream API**, and **Optional best practices** for Core Java interviews.

---

## 📑 Table of Contents
1. [HashMap Internals (Java 8+ Treeification)](#1-hashmap-internals-java-8-treeification)
2. [ConcurrentHashMap Internals](#2-concurrenthashmap-internals)
3. [ArrayList vs. LinkedList](#3-arraylist-vs-linkedlist)
4. [Comparable vs. Comparator](#4-comparable-vs-comparator)
5. [Fail-Fast vs. Fail-Safe Iterators](#5-fail-fast-vs-fail-safe-iterators)
6. [Stream API: map vs. flatMap, groupingBy & Pitfalls](#6-stream-api-map-vs-flatmap-groupingby--pitfalls)
7. [Optional Best Practices](#7-optional-best-practices)
8. [Rapid-Fire Interview Q&A](#8-rapid-fire-interview-qa)

---

## 1. HashMap Internals (Java 8+ Treeification)

### How `HashMap` Stores Entries
- Backed by an array of `Node<K, V>[] table` (default initial capacity **16**, load factor **0.75**, resize threshold = `16 * 0.75 = 12`).
- **Hashing & Index Calculation:**
  1. Computes `key.hashCode()` and applies bit-spreading: `(h = key.hashCode()) ^ (h >>> 16)` so high bits influence low-bit bucket selection.
  2. Bucket index is `(n - 1) & hash` (requires capacity `n` to always be a power of 2).
- **Collision Handling (Java 8+ Red-Black Treeification):**
  - When multiple keys land in the same bucket, entries form a singly linked list.
  - If a bucket's linked list exceeds `TREEIFY_THRESHOLD = 8` **and** the table capacity is at least `MIN_TREEIFY_CAPACITY = 64`, the bucket converts into a **balanced Red-Black Tree** (`TreeNode`), reducing worst-case lookup from **O(n)** to **O(log n)**.
  - During resizing, if a tree bucket shrinks to `UNTREEIFY_THRESHOLD = 6` or fewer nodes, it converts back to a linked list.

### `equals()` and `hashCode()` Contract
- If `a.equals(b) == true`, then `a.hashCode() == b.hashCode()` **must** be true.
- The reverse is not required (hash collisions are allowed).
- **Mutable key trap:** Always use **immutable** objects (e.g., `String`, `Integer`, `record`) as `HashMap` keys; mutating a key after insertion changes its hash code and makes the entry unreachable.

---

## 2. ConcurrentHashMap Internals

| Feature | `HashMap` | `Hashtable` / `Collections.synchronizedMap` | `ConcurrentHashMap` (Java 8+) |
| :--- | :--- | :--- | :--- |
| **Thread Safety** | Not thread-safe | Coarse lock on entire map | Lock-free reads + bucket-level locking |
| **Null Keys / Values** | 1 null key, many null values | Not allowed | **Not allowed** (throws `NullPointerException`) |
| **Write Locking** | None | Whole map | **CAS** for empty bucket; `synchronized` on head `Node` of colliding bucket |
| **Iterator** | Fail-Fast | Fail-Fast | **Weakly Consistent** (Fail-Safe) |

**Why does `ConcurrentHashMap` disallow `null` keys and values?**
In concurrent code, `map.get(key) == null` would be ambiguous—you wouldn't know if the key is absent or mapped to `null`, and `containsKey()` followed by `get()` is not atomic.

```java
ConcurrentHashMap<String, Long> counts = new ConcurrentHashMap<>();
// Atomic thread-safe update without external synchronization
counts.merge("java", 1L, Long::sum);
counts.computeIfAbsent("spring", k -> loadExpensiveDefault(k));
```

---

## 3. ArrayList vs. LinkedList

| Operation / Property | `ArrayList` | `LinkedList` |
| :--- | :--- | :--- |
| **Backing Structure** | Resizable `Object[]` array | Doubly-linked nodes (`prev`, `item`, `next`) |
| **Random Access (`get(i)`)** | **O(1)** | **O(n)** |
| **Append at End (`add(e)`)** | **O(1)** amortized (O(n) on resize) | **O(1)** |
| **Insert / Delete at Middle** | **O(n)** (array copy shift) | **O(n)** to traverse + **O(1)** pointer update |
| **Insert / Delete at Head** | **O(n)** | **O(1)** |
| **Memory & CPU Cache** | Compact, **cache-friendly** contiguous memory | Higher memory (node wrappers), poor cache locality |

> **Interview Rule of Thumb:** Prefer `ArrayList` (or `ArrayDeque` for queues/deques) in ~95% of real-world cases because CPU cache locality usually outperforms `LinkedList` even on moderate insertions.

---

## 4. Comparable vs. Comparator

| Aspect | `Comparable<T>` | `Comparator<T>` |
| :--- | :--- | :--- |
| **Package** | `java.lang` | `java.util` |
| **Method** | `int compareTo(T o)` | `int compare(T o1, T o2)` |
| **Purpose** | **Natural ordering** (single default sort) | **Custom / multiple orderings** without modifying the class |
| **Use Case** | `String`, `Integer`, `LocalDate` | Sorting `Employee` by salary, name, or hireDate |

```java
record Employee(String name, String dept, double salary) {}

List<Employee> sorted = employees.stream()
    .sorted(Comparator.comparing(Employee::dept)
        .thenComparing(Comparator.comparingDouble(Employee::salary).reversed())
        .thenComparing(Employee::name))
    .toList();
```

---

## 5. Fail-Fast vs. Fail-Safe Iterators

### Fail-Fast Iterators (`ArrayList`, `HashMap`, `HashSet`)
- Maintain an internal `modCount` (modification counter).
- On creation, the iterator records `expectedModCount = modCount`.
- If the collection is structurally modified outside `iterator.remove()` during iteration, the iterator immediately throws `ConcurrentModificationException`.
- **Correct safe removal:** Use `iterator.remove()` or `collection.removeIf(predicate)`.

### Fail-Safe (Weakly Consistent) Iterators (`CopyOnWriteArrayList`, `ConcurrentHashMap`)
- Do **not** throw `ConcurrentModificationException`.
- `CopyOnWriteArrayList` iterates over an immutable **snapshot array** created when the iterator was constructed (great for read-heavy, rare-write listener lists; expensive for frequent writes).
- `ConcurrentHashMap` uses **weakly consistent** iterators that reflect some or all updates made after creation without throwing.

---

## 6. Stream API: `map` vs. `flatMap`, `groupingBy` & Pitfalls

### Lazy Evaluation
Intermediate operations (`filter`, `map`, `sorted`, `flatMap`) do **not** execute until a **terminal operation** (`toList`, `collect`, `count`, `findFirst`, `forEach`) is invoked.

### `map()` vs. `flatMap()`
- **`map(T -> R)`:** One-to-one transformation (`Stream<T>` → `Stream<R>`).
- **`flatMap(T -> Stream<R>)`:** One-to-many transformation + flattening (`Stream<List<R>>` → `Stream<R>`).

```java
List<List<String>> skills = List.of(List.of("Java", "Spring"), List.of("Kafka", "Redis"));

// flatMap flattens nested lists into a single Stream<String>
List<String> flatSkills = skills.stream()
    .flatMap(Collection::stream)
    .distinct()
    .toList(); // ["Java", "Spring", "Kafka", "Redis"]
```

### Powerful `Collectors.groupingBy` Patterns
```java
// 1. Group employees by department
Map<String, List<Employee>> byDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::dept));

// 2. Count employees per department
Map<String, Long> countByDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::dept, Collectors.counting()));

// 3. Highest-paid employee per department
Map<String, Optional<Employee>> topByDept = employees.stream()
    .collect(Collectors.groupingBy(
        Employee::dept,
        Collectors.maxBy(Comparator.comparingDouble(Employee::salary))
    ));

// 4. Handle duplicate keys safely in Collectors.toMap
Map<String, Double> maxSalaryByName = employees.stream()
    .collect(Collectors.toMap(
        Employee::name,
        Employee::salary,
        Double::max // merge function prevents IllegalStateException on duplicate keys
    ));
```

### Parallel Stream Pitfalls (`.parallelStream()`)
1. **Shared ForkJoinPool:** All parallel streams share `ForkJoinPool.commonPool()` by default. Blocking I/O inside a parallel stream starves the entire JVM's common pool!
2. **Thread-safety bugs:** Mutating shared external collections (e.g., `list.add()` inside `forEach`) causes race conditions—use `collect()` instead.
3. **Splitting & Boxing Overhead:** `LinkedList` splits poorly; small datasets or `Stream<Integer>` boxing overhead can make parallel streams **slower** than sequential streams. Prefer `IntStream` / `LongStream` for CPU-heavy numeric work on large arrays.

---

## 7. Optional Best Practices

1. **Use `Optional<T>` as a return type** for methods that may legitimately return "no result" (e.g., repository lookups).
2. **Do NOT use `Optional`** for class fields (not `Serializable`), method parameters, or collection elements (`List<Optional<T>>`—return empty lists instead).
3. **Never call `.get()` blindly:** Use `.orElseThrow()`, `.orElse(defaultVal)`, or `.orElseGet(supplier)`.
4. **Know `orElse()` vs. `orElseGet()`:**
   - `orElse(createDefault())` **eagerly evaluates** `createDefault()` even when the `Optional` is present!
   - `orElseGet(() -> createDefault())` evaluates the supplier **lazily** only when empty.

```java
// Good: lazy evaluation + functional chaining
String city = findUserById(id)
    .map(User::address)
    .map(Address::city)
    .orElseGet(() -> fetchDefaultCity());
```

---

## 8. Rapid-Fire Interview Q&A

- **Q1: Why is `HashMap` capacity always a power of 2?**
  Because `(n - 1) & hash` is a fast bitwise mask equivalent to `hash % n` only when `n` is a power of 2, distributing entries evenly.
- **Q2: What happens if you try to reuse a `Stream` after a terminal operation?**
  It throws `IllegalStateException: stream has already been operated upon or closed`.
- **Q3: `List.of()` vs. `Arrays.asList()`?**
  `List.of()` (Java 9+) is **truly immutable** and **disallows `null`**; `Arrays.asList()` returns a fixed-size view backed by the array—`set()` works and `null` is allowed, while `add()`/`remove()` throw `UnsupportedOperationException`.
- **Q4: `HashSet` vs. `LinkedHashSet` vs. `TreeSet`?**
  `HashSet` = O(1), unordered; `LinkedHashSet` = O(1), insertion order; `TreeSet` = O(log n) Red-Black Tree, sorted order (disallows `null`).
