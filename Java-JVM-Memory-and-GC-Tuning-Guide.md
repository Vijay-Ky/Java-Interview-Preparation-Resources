# JVM Memory & Garbage Collection Tuning Guide

A deep-dive interview and production guide to **JVM Architecture**, **Memory Areas**, **G1GC vs ZGC**, and **Memory Leak Diagnostics**.

---

## 1. JVM Memory Areas
- **Heap**: Shared across all threads; stores all object instances and arrays. Divided into Young Gen (Eden + S0/S1) and Old Gen.
- **Stack**: Per-thread; stores stack frames, local primitives, and object references (`StackOverflowError` when exceeded).
- **Metaspace** (Java 8+): Native memory storing class metadata (replaces PermGen; bounded by `-XX:MaxMetaspaceSize`).
- **Code Cache**: Stores JIT-compiled native machine code.

## 2. Garbage Collectors Compared
| Collector | Flag | Target | Pause Times |
| :--- | :--- | :--- | :--- |
| **G1GC** (Default Java 9+) | `-XX:+UseG1GC` | Balanced throughput & latency | ~10–200ms (`-XX:MaxGCPauseMillis=200`) |
| **ZGC (Generational in Java 21+)** | `-XX:+UseZGC -XX:+ZGenerational` | Ultra-low latency, multi-TB heaps | < 1ms |
| **Parallel GC** | `-XX:+UseParallelGC` | Max batch throughput | Higher |

## 3. Common Memory Leaks & Diagnostics
- **Unclosed resources** (`InputStream`, `Connection`), **static collections**, **unremoved `ThreadLocal`**, **improper `equals`/`hashCode` in `HashMap` keys**.
- **Diagnostics**:
  - `jcmd <pid> GC.heap_info`
  - `jcmd <pid> GC.heap_dump /tmp/heap.hprof`
  - `-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/var/log/heap.hprof`
