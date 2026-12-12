# ⚡ Java Multithreading & Concurrency Interview Guide

> A searchable Markdown reference covering **Java thread lifecycle**, **ExecutorService**, **CompletableFuture**, **Java Memory Model (JMM)**, **locks**, **synchronizers**, **deadlock & ThreadLocal leaks**, and **Virtual Threads**.

---

## 📑 Table of Contents
1. [Thread Lifecycle & States](#1-thread-lifecycle--states)
2. [ExecutorService & ThreadPoolExecutor](#2-executorservice--threadpoolexecutor)
3. [CompletableFuture Asynchronous Pipelines](#3-completablefuture-asynchronous-pipelines)
4. [synchronized vs. ReentrantLock](#4-synchronized-vs-reentrantlock)
5. [volatile, Happens-Before & Atomics](#5-volatile-happens-before--atomics)
6. [Deadlock Detection & Prevention](#6-deadlock-detection--prevention)
7. [ThreadLocal Memory Leaks](#7-threadlocal-memory-leaks)
8. [CountDownLatch vs. CyclicBarrier vs. Semaphore](#8-countdownlatch-vs-cyclicbarrier-vs-semaphore)
9. [Platform Threads vs. Virtual Threads (Java 21)](#9-platform-threads-vs-virtual-threads-java-21)

---

## 1. Thread Lifecycle & States

In `java.lang.Thread.State`, a thread transitions through six states:
1. **`NEW`:** Created (`new Thread(...)`), not yet started.
2. **`RUNNABLE`:** After `start()`; either actively running on CPU or ready in the OS scheduler queue.
3. **`BLOCKED`:** Waiting to acquire a monitor lock (`synchronized` block/method) held by another thread.
4. **`WAITING`:** Waiting indefinitely for another thread's signal (`Object.wait()`, `Thread.join()`, `LockSupport.park()`).
5. **`TIMED_WAITING`:** Waiting with a timeout (`Thread.sleep(ms)`, `wait(ms)`, `join(ms)`, `tryLock(timeout, unit)`).
6. **`TERMINATED`:** `run()` completed or threw an uncaught exception.

> **Interview Trap:** Calling `run()` directly executes on the **caller thread** synchronously; only `start()` spawns a new thread of execution.

---

## 2. `ExecutorService` & `ThreadPoolExecutor`

### Why Prefer `ThreadPoolExecutor` Over `Executors` Factory Methods in Production?
- `Executors.newFixedThreadPool(n)` and `newSingleThreadExecutor()` use an **unbounded `LinkedBlockingQueue`** (`Integer.MAX_VALUE`), which can cause `OutOfMemoryError` under traffic spikes.
- `Executors.newCachedThreadPool()` allows up to `Integer.MAX_VALUE` threads, risking thread/OOM exhaustion.

### `ThreadPoolExecutor` Task Execution Flow
1. If active threads < `corePoolSize`, create a new thread immediately.
2. Else enqueue the task into `workQueue` (e.g., bounded `ArrayBlockingQueue`).
3. If `workQueue` is full and active threads < `maximumPoolSize`, create a temporary worker thread (idle threads above core expire after `keepAliveTime`).
4. If both queue and max pool are full, run the `RejectedExecutionHandler` (`AbortPolicy`, `CallerRunsPolicy`, `DiscardPolicy`, `DiscardOldestPolicy`).

```java
ExecutorService pool = new ThreadPoolExecutor(
    4,                                      // corePoolSize
    8,                                      // maximumPoolSize
    60L, TimeUnit.SECONDS,                  // keepAliveTime
    new ArrayBlockingQueue<>(100),          // bounded queue
    new ThreadPoolExecutor.CallerRunsPolicy() // backpressure on caller
);
```

### Graceful Shutdown Pattern
```java
pool.shutdown(); // stops accepting new tasks
if (!pool.awaitTermination(30, TimeUnit.SECONDS)) {
    pool.shutdownNow(); // interrupts running workers
}
```

---

## 3. `CompletableFuture` Asynchronous Pipelines

| Method | Purpose | Analogy |
| :--- | :--- | :--- |
| `supplyAsync(Supplier, executor)` | Run async task returning a value | Always pass a custom `Executor` for I/O! |
| `thenApply(fn)` | Synchronous/async transform `T -> U` | `Stream.map()` |
| `thenCompose(fn)` | Flatten nested async call `T -> CompletableFuture<U>` | `Stream.flatMap()` |
| `thenCombine(other, biFn)` | Combine two independent futures when both finish | Parallel fan-out join |
| `allOf(f1, f2, ...)` | Wait for all futures to complete | Fan-out / fan-in barrier |
| `exceptionally(exFn)` | Recover from exception with fallback value | `catch` block |
| `handle((res, ex) -> ...)` | Runs on **both** success and failure | `try/catch` transform |

```java
CompletableFuture<OrderSummary> summaryFuture = CompletableFuture
    .supplyAsync(() -> userClient.getUser(userId), ioExecutor)
    .thenCompose(user -> CompletableFuture.supplyAsync(
        () -> orderClient.getLatestOrder(user.id()), ioExecutor))
    .thenCombine(
        CompletableFuture.supplyAsync(() -> promoClient.getDiscount(userId), ioExecutor),
        (order, discount) -> new OrderSummary(order, discount)
    )
    .orTimeout(2, TimeUnit.SECONDS)
    .exceptionally(ex -> OrderSummary.fallback(ex));
```

---

## 4. `synchronized` vs. `ReentrantLock`

| Feature | `synchronized` | `ReentrantLock` |
| :--- | :--- | :--- |
| **Syntax & Release** | Built-in keyword; auto-releases on exit/exception | Explicit `lock()` / `unlock()` inside `try/finally` |
| **Non-blocking Attempt** | Not supported | `tryLock()` and `tryLock(timeout, unit)` |
| **Interruptible Wait** | No (`BLOCKED` ignores `interrupt()`) | Yes (`lockInterruptibly()`) |
| **Fairness Policy** | Always non-fair | Configurable (`new ReentrantLock(true)`) |
| **Condition Queues** | Single monitor (`wait` / `notifyAll`) | Multiple `Condition` objects (`notFull`, `notEmpty`) |

> **Rule:** Use `synchronized` for simple, short critical sections; use `ReentrantLock` when you need timeouts, interruptibility, fairness, or multiple conditions (and with Java 21 Virtual Threads around blocking I/O).

---

## 5. `volatile`, Happens-Before & Atomics

### What `volatile` Guarantees (and What It Doesn't)
- **Visibility:** Writes to a `volatile` variable are immediately flushed to main memory, and reads always fetch from main memory (no stale CPU core caches).
- **Ordering (Happens-Before):** Prevents instruction reordering across the volatile write/read memory barrier.
- **NOT Atomic for Compound Operations:** `count++` is read-modify-write (3 steps), so `volatile int count` is **still unsafe** under concurrent increments!
  - **Fix:** Use `AtomicInteger` / `AtomicLong` (lock-free **CAS — Compare-And-Swap**) or `LongAdder` (best under heavy contention).

---

## 6. Deadlock Detection & Prevention

### Four Coffman Conditions (All 4 Must Hold for Deadlock)
1. **Mutual Exclusion** (resources cannot be shared)
2. **Hold and Wait** (holding one lock while waiting for another)
3. **No Preemption** (locks cannot be forcibly taken away)
4. **Circular Wait** (Thread A waits for B; Thread B waits for A)

### Prevention Techniques
- **Consistent Lock Ordering:** Always acquire locks in a deterministic global order (e.g., sort by account ID: `minId` before `maxId`).
- **Timed Lock Acquisition:** Use `ReentrantLock.tryLock(timeout, unit)` and release held locks if acquisition fails.
- **Minimize Lock Scope:** Avoid calling external services or nested locks while holding a lock.
- **Diagnosis in Production:** Capture thread dumps via `jstack <pid>` or `jcmd <pid> Thread.print` to inspect `Found one Java-level deadlock`.

---

## 7. `ThreadLocal` Memory Leaks

### Why `ThreadLocal` Leaks in Thread Pools
- Each `Thread` holds a `ThreadLocalMap` whose **keys** are `WeakReference<ThreadLocal<?>>`, while the **values** are **strong references**.
- Even if the `ThreadLocal` reference is nulled and GC'd, the entry's **value** stays strongly referenced as long as the pooled worker thread lives forever!
- Additionally, data from User A can accidentally leak to User B if the thread is reused without clearing.

```java
try {
    RequestContextHolder.set(currentUser);
    processRequest();
} finally {
    RequestContextHolder.remove(); // MANDATORY in thread-pooled environments
}
```

> **Modern Alternative (Java 21+ Preview/Standardizing):** `ScopedValue` provides immutable, automatically scoped context sharing for virtual threads without manual `remove()` cleanup.

---

## 8. `CountDownLatch` vs. `CyclicBarrier` vs. `Semaphore`

| Utility | Purpose | Reusable? | Typical Use Case |
| :--- | :--- | :---: | :--- |
| **`CountDownLatch`** | Main thread(s) wait until `N` `countDown()` calls reach `0` | **No** (one-shot) | Wait for 3 microservices/caches to warm up at startup |
| **`CyclicBarrier`** | `N` threads wait for each other at a common barrier point | **Yes** (resets automatically) | Parallel multi-phase simulation / batch processing steps |
| **`Semaphore`** | Controls access to `N` permits (rate/concurrency limit) | **Yes** (`acquire` / `release`) | Cap concurrent DB connections or external API calls |

---

## 9. Platform Threads vs. Virtual Threads (Java 21)

| Aspect | Platform Thread | Virtual Thread (Project Loom) |
| :--- | :--- | :--- |
| **OS Mapping** | 1:1 with OS kernel thread | M:N scheduled by JVM onto carrier threads |
| **Memory Overhead** | ~1 MB default stack | Few KB (stack chunks stored on heap) |
| **Scale** | Thousands | **Millions** |
| **Creation / Blocking Cost** | Expensive context switch | Cheap unmount/remount on I/O blocking |
| **Best For** | CPU-bound computation | High-concurrency **I/O-bound** servers (Spring Boot 3.2+) |

- **Avoid Pooling Virtual Threads:** Create a fresh virtual thread per task (`Executors.newVirtualThreadPerTaskExecutor()`); use a `Semaphore` if you need to limit downstream concurrency.
