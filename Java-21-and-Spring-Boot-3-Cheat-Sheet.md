# ☕ Java 21 & Spring Boot 3 Interview Cheat Sheet

> A fast, searchable Markdown reference for **Modern Java (Java 17 / 21 LTS)** features and **Spring Boot 3 / Microservices** backend interviews.

---

## 📑 Table of Contents
1. [Modern Java 17 & 21 Features](#1-modern-java-17--21-features)
   - [Virtual Threads (Project Loom)](#11-virtual-threads-project-loom-java-21)
   - [Records](#12-records-java-16--17)
   - [Sealed Classes & Interfaces](#13-sealed-classes--interfaces-java-17)
   - [Pattern Matching for instanceof, switch & Records](#14-pattern-matching-for-instanceof-switch--records-java-17--21)
   - [Sequenced Collections](#15-sequenced-collections-java-21)
   - [Text Blocks & Switch Expressions](#16-text-blocks--switch-expressions)
2. [Spring Boot 3 & Microservices Interview Q&A](#2-spring-boot-3--microservices-interview-qa)
   - [Spring Boot 3 Key Changes](#21-spring-boot-3-key-changes)
   - [Auto-Configuration & Bean Lifecycle](#22-auto-configuration--bean-lifecycle)
   - [Spring Data JPA, Transactions & N+1 Problem](#23-spring-data-jpa-transactions--n1-problem)
   - [Spring Security 6](#24-spring-security-6)
   - [Microservices Patterns & Resilience](#25-microservices-patterns--resilience)

---

## 1. Modern Java 17 & 21 Features

### 1.1 Virtual Threads (Project Loom, Java 21)
**What are Virtual Threads?**
Virtual threads are lightweight threads managed by the JVM rather than the OS kernel. Millions of virtual threads can run atop a small pool of OS carrier threads (`ForkJoinPool`).

- **Best suited for:** High-throughput **I/O-bound** workloads (HTTP calls, database queries, microservice orchestration).
- **Not meant for:** CPU-bound tasks (they do not make CPU computation faster than platform threads).
- **Key interview gotcha — Thread Pinning:** Inside a `synchronized` block/method (prior to Java 24 JEP 491), a virtual thread pins its OS carrier thread during blocking I/O. Use `ReentrantLock` for critical sections around blocking I/O in Java 21.

```java
// Creating a virtual thread directly
Thread vt = Thread.ofVirtual().name("worker-1").start(() -> {
    System.out.println("Running in: " + Thread.currentThread());
});

// Recommended for per-task concurrency (try-with-resources awaits completion)
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    executor.submit(() -> fetchUserProfile(userId));
    executor.submit(() -> fetchOrderHistory(userId));
}
```

> **Spring Boot 3.2+ Tip:** Enable virtual threads for Tomcat/Jetty & `@Async` tasks with `spring.threads.virtual.enabled=true`.

---

### 1.2 Records (Java 16 / 17)
**What is a Record?**
A `record` is a concise, implicitly `final`, shallowly immutable data-carrier class. The compiler automatically generates:
- Private `final` fields for every component
- A canonical constructor and accessor methods (`name()`, not `getName()`)
- `equals()`, `hashCode()`, and `toString()`

```java
public record UserDto(Long id, String email) {
    // Compact constructor for validation/normalization
    public UserDto {
        if (email == null || !email.contains("@")) {
            throw new IllegalArgumentException("Invalid email");
        }
        email = email.trim().toLowerCase();
    }
}
```

- **Interview Q:** *Can a record extend a class?* **No** (it implicitly extends `java.lang.Record` and is `final`), though it **can implement interfaces** and define static/instance methods.

---

### 1.3 Sealed Classes & Interfaces (Java 17)
**What are Sealed Classes?**
Sealed types restrict which classes or interfaces may extend or implement them via `permits`. Every permitted subtype must declare one of:
- `final` (cannot be extended further)
- `sealed` (restricts its own subtypes)
- `non-sealed` (re-opens the hierarchy for extension)

```java
public sealed interface PaymentResult permits Success, Failure, Pending {}

public record Success(String transactionId) implements PaymentResult {}
public record Failure(String reason) implements PaymentResult {}
public non-sealed class Pending implements PaymentResult {}
```

**Why do interviewers ask about Sealed Classes?** They enable **exhaustive pattern matching** in `switch` without needing a `default` fallback branch, giving compile-time safety when new subtypes are added.

---

### 1.4 Pattern Matching for `instanceof`, `switch` & Records (Java 17 / 21)
Java 21 combines type patterns, record deconstruction, guarded `when` clauses, and null handling inside `switch`:

```java
static String describePayment(PaymentResult result) {
    return switch (result) {
        case null -> "No payment result";
        case Success(String txId) when txId.startsWith("LIVE_") ->
            "Live payment succeeded: " + txId;
        case Success(String txId) ->
            "Test payment succeeded: " + txId;
        case Failure(var reason) ->
            "Payment failed: " + reason;
        case Pending p ->
            "Payment is still pending";
    };
}
```

- **Pattern Matching for `instanceof` (Java 16+):** `if (obj instanceof String s && !s.isBlank()) { ... }`

---

### 1.5 Sequenced Collections (Java 21)
Before Java 21, getting the first/last element or reversing differed across `List`, `Deque`, `LinkedHashSet`, and `SortedSet`. Java 21 introduced `SequencedCollection`, `SequencedSet`, and `SequencedMap`:

| Interface | Key Methods |
| :--- | :--- |
| `SequencedCollection<E>` | `addFirst(E)`, `addLast(E)`, `getFirst()`, `getLast()`, `removeFirst()`, `removeLast()`, `reversed()` |
| `SequencedSet<E>` | Inherits `SequencedCollection`, `reversed()` returns `SequencedSet<E>` |
| `SequencedMap<K, V>` | `firstEntry()`, `lastEntry()`, `pollFirstEntry()`, `pollLastEntry()`, `putFirst()`, `putLast()`, `reversed()` |

```java
List<String> items = new ArrayList<>(List.of("A", "B", "C"));
String first = items.getFirst();      // "A"
String last = items.getLast();        // "C"
List<String> rev = items.reversed();  // ["C", "B", "A"] (view backed by original list)
```

---

### 1.6 Text Blocks & Switch Expressions
- **Text Blocks (Java 15+):** Multi-line strings with `"""`, ideal for JSON/SQL templates without escape clutter.
- **Switch Expressions (Java 14+):** Arrow syntax `->` prevents fall-through bugs and returns a value directly (use `yield` inside multi-line blocks).

---

## 2. Spring Boot 3 & Microservices Interview Q&A

### 2.1 Spring Boot 3 Key Changes
**Q1: What are the major changes in Spring Boot 3 compared to Spring Boot 2?**
1. **Java 17 Baseline:** Minimum required JDK is Java 17 (full support for Java 21 & virtual threads in 3.2+).
2. **Jakarta EE 9/10 Migration:** Package names changed from `javax.*` to `jakarta.*` (e.g., `jakarta.persistence.*`, `jakarta.servlet.*`, `jakarta.validation.*`).
3. **GraalVM Native Image & AOT:** Built-in Ahead-Of-Time (AOT) processing for fast startup and lower memory footprint.
4. **Micrometer Observability:** Unified metrics and distributed tracing (replacing Spring Cloud Sleuth with Micrometer Tracing + OpenTelemetry/Brave).
5. **RFC 7807 `ProblemDetail`:** Standardized JSON error responses out of the box (`spring.mvc.problemdetails.enabled=true`).
6. **Declarative HTTP Interfaces:** Define typed REST clients using `@HttpExchange` interfaces (similar to Feign).

---

### 2.2 Auto-Configuration & Bean Lifecycle
**Q2: How does `@SpringBootApplication` work internally?**
It combines three annotations:
- `@SpringBootConfiguration` (marks the class as a configuration source)
- `@ComponentScan` (scans the current package and sub-packages for `@Component`, `@Service`, `@Repository`, `@Controller`)
- `@EnableAutoConfiguration` (reads `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` in Spring Boot 3, replacing `spring.factories`, and registers beans guarded by `@ConditionalOnClass`, `@ConditionalOnMissingBean`, and `@ConditionalOnProperty`)

**Q3: Difference between `@Controller` and `@RestController`?**
`@RestController` = `@Controller` + `@ResponseBody`, serializing return values directly to HTTP response bodies (typically JSON via Jackson) instead of resolving view templates.

---

### 2.3 Spring Data JPA, Transactions & N+1 Problem
**Q4: What is the N+1 query problem and how do you solve it?**
Fetching `N` parent entities triggers `1` query for parents plus `N` separate queries to lazily load each parent's child collection.
- **Solutions:**
  1. JPQL `JOIN FETCH` (`SELECT o FROM Order o JOIN FETCH o.items`)
  2. `@EntityGraph(attributePaths = {"items"})` on repository methods
  3. `@BatchSize(size = 20)` or DTO projections when only specific fields are needed

**Q5: Why does `@Transactional` fail on self-invocation?**
Spring AOP creates a proxy around the bean. Calling `this.innerMethod()` from inside the same class bypasses the proxy, so the transaction interceptor never runs. **Fix:** Extract the method into another bean or inject a self-reference.

**Q6: Optimistic vs. Pessimistic Locking in JPA?**
- **Optimistic (`@Version`):** Assumes rare conflicts; checks version column on `UPDATE` and throws `OptimisticLockException` on mismatch. Scales well for read-heavy APIs.
- **Pessimistic (`@Lock(LockModeType.PESSIMISTIC_WRITE)`):** Issues `SELECT ... FOR UPDATE` in the DB, blocking concurrent writers until the transaction commits.

---

### 2.4 Spring Security 6
**Q7: How do you configure Spring Security in Spring Boot 3?**
`WebSecurityConfigurerAdapter` was removed. Instead, expose a `SecurityFilterChain` `@Bean` using Lambda DSL:

```java
@Bean
SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    return http
        .csrf(csrf -> csrf.disable())
        .sessionManagement(sm -> sm.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/api/auth/**", "/actuator/health").permitAll()
            .anyRequest().authenticated()
        )
        .addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class)
        .build();
}
```

---

### 2.5 Microservices Patterns & Resilience
**Q8: How do you prevent cascading failures across microservices?**
Use **Resilience4j** patterns:
- **Circuit Breaker:** Trips to `OPEN` state after failure threshold is crossed, failing fast with a fallback method and probing in `HALF_OPEN` state.
- **Retry with Exponential Backoff + Jitter:** Retries transient network errors without causing thundering herds.
- **Bulkhead & Rate Limiter:** Isolates thread/semaphore pools per downstream dependency.
- **Timeouts:** Always configure connect + read timeouts on `RestClient` / `WebClient`.

**Q9: How do you handle distributed transactions without Two-Phase Commit (2PC)?**
Use the **Saga Pattern** (Choreography via domain events or Orchestration via a central coordinator) paired with compensating transactions on failure, and the **Transactional Outbox Pattern** (writing the business entity and outbox event in one local DB transaction, then publishing reliably via polling or Debezium CDC) to guarantee at-least-once event delivery.

**Q10: How do you make payment or order creation APIs idempotent?**
Require a client-generated `Idempotency-Key` header, store the key (with request hash and cached response) in Redis or a unique-constrained DB table, and return the original response on duplicate retries.
