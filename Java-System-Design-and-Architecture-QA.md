# Java System Design & Backend Architecture Interview Q&A

A practical, interview-focused guide to **Distributed Systems & Backend Architecture** for **Java and Spring Boot engineers** — covering caching strategies, rate limiting, Kafka event-driven pipelines, database indexing & sharding, API gateways, distributed tracing, and high-availability patterns.

---

## Table of Contents
1. [Caching Strategies (Redis, Cache-Aside, Write-Through, Write-Behind)](#1-caching-strategies-redis-cache-aside-write-through-write-behind)
2. [Rate Limiting (Token Bucket, Leaky Bucket, Sliding Window)](#2-rate-limiting-token-bucket-leaky-bucket-sliding-window)
3. [Apache Kafka & Event-Driven Architecture](#3-apache-kafka--event-driven-architecture)
4. [Database Indexing, Partitioning & Sharding](#4-database-indexing-partitioning--sharding)
5. [API Gateway & Edge Routing](#5-api-gateway--edge-routing)
6. [Distributed Tracing & Observability](#6-distributed-tracing--observability)
7. [High Availability, Resilience & Microservices Patterns](#7-high-availability-resilience--microservices-patterns)
8. [High-Frequency System Design Interview Q&A](#8-high-frequency-system-design-interview-qa)

---

## 1. Caching Strategies (Redis, Cache-Aside, Write-Through, Write-Behind)

### Strategy Comparison

| Pattern | How Reads Work | How Writes Work | Pros | Cons / Risks |
| :--- | :--- | :--- | :--- | :--- |
| **Cache-Aside (Lazy Loading)** | Check Redis -> on miss, query DB -> populate Redis | Write to DB -> **invalidate** (delete) cache key | Resilient to cache failure; only caches hot data | Cache miss penalty; brief stale reads on concurrent update |
| **Read-Through** | App calls cache provider; cache loads from DB on miss | App writes to DB (or paired with Write-Through) | Simplifies application code | Cache library/provider coupled to DB schema |
| **Write-Through** | Read from cache (always warm) | App writes to cache -> cache synchronously writes to DB | Cache and DB stay strongly consistent | Higher write latency; caches infrequently read items |
| **Write-Behind (Write-Back)** | Read from cache | App writes to cache -> async batch flush to DB | Very high write throughput | Risk of data loss if cache node crashes before flush |

### Spring Boot + Redis Cache-Aside Example
```java
@Service
public class ProductService {

    private final ProductRepository repo;
    private final RedisTemplate<String, ProductDto> redis;

    public ProductDto getProduct(Long id) {
        String key = "product:" + id;
        ProductDto cached = redis.opsForValue().get(key);
        if (cached != null) {
            return cached;
        }
        ProductDto fresh = repo.findById(id)
                .map(ProductDto::from)
                .orElseThrow(() -> new ProductNotFoundException(id));
        redis.opsForValue().set(key, fresh, Duration.ofMinutes(15));
        return fresh;
    }

    @Transactional
    public ProductDto updateProduct(Long id, UpdateProductReq req) {
        ProductDto updated = saveToDb(id, req);
        redis.delete("product:" + id); // Invalidate rather than overwrite to avoid race conditions
        return updated;
    }
}
```

### Three Classic Cache Pitfalls & Fixes
1. **Cache Stampede (Thundering Herd):** Many requests miss a hot expired key simultaneously and overwhelm the DB.
   - *Fix:* Per-key distributed mutex/single-flight lock, probabilistic early expiration, or background refresh.
2. **Cache Penetration:** Requests for non-existent IDs (e.g., `id = -1`) bypass cache and hit DB every time.
   - *Fix:* Cache null/empty sentinel values with short TTL, or check a **Bloom Filter** before hitting DB.
3. **Cache Avalanche:** Large batch of keys expire at the exact same timestamp.
   - *Fix:* Add **random jitter** to TTLs (e.g., `15m + random(0..180s)`).

---

## 2. Rate Limiting (Token Bucket, Leaky Bucket, Sliding Window)

### Algorithm Comparison

| Algorithm | Mechanism | Burst Handling | Memory / Redis Cost | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **Token Bucket** | Tokens added at fixed rate `r` up to capacity `b`; request consumes 1 token | **Allows controlled bursts** up to `b` | Very low (2 fields: `tokens`, `lastRefill`) | Public REST APIs (AWS, Stripe style) |
| **Leaky Bucket** | Requests enter fixed queue and drain at constant rate | Smooths bursts into steady output | Low/Medium | Protecting fragile downstream services |
| **Fixed Window Counter** | Increment counter per time bucket (e.g., `key:12:01`) | Edge-boundary spike (2x burst across boundary) | Very low (`INCR` + `EXPIRE`) | Simple internal quotas |
| **Sliding Window Log** | Store request timestamps in Redis `ZSET`; prune older than `now - window` | Exact limit, no boundary spike | Higher (stores every request timestamp) | Strict security/auth endpoints |
| **Sliding Window Counter** | Weighted average of current + previous fixed windows | Smooths boundary spikes cleanly | Very low (2 counters) | High-scale distributed API Gateways |

### Distributed Token Bucket / Sliding Window in Redis
- Always use an **atomic Redis Lua script** (single round trip, race-free across multiple microservice instances) rather than separate `GET` + `SET` calls.
- Return standard headers: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `Retry-After`, and HTTP `429 Too Many Requests`.

---

## 3. Apache Kafka & Event-Driven Architecture

### Core Concepts
- **Topic & Partitions:** A topic is split into ordered, append-only partitions. Ordering is guaranteed **only within a single partition** (use a consistent partition key such as `orderId` or `userId`).
- **Consumer Group:** Each partition is assigned to **at most one consumer** inside a consumer group for parallel processing. Max useful consumers in a group = number of partitions.
- **Replication & ISR:** Leader handles reads/writes; followers replicate. With `acks=all` and `min.insync.replicas=2`, writes survive broker failure without data loss.

### Delivery Semantics & Outbox Pattern
- **At-Most-Once:** Commit offset before processing (fast, may lose messages on crash).
- **At-Least-Once (Standard):** Process message, then commit offset. Requires **idempotent consumers** (e.g., deduplicate via `event_id` unique constraint in DB or Redis).
- **Transactional Outbox Pattern (Dual-Write Fix):** Never write to PostgreSQL and publish to Kafka in two separate non-atomic steps. Instead:
  1. Write domain entity + an `outbox_events` row in the **same local DB transaction**.
  2. A relay (e.g., **Debezium CDC** or polling worker) publishes outbox rows to Kafka reliably.
- **Dead Letter Topic (DLT):** Route poison-pill messages after bounded retries with exponential backoff to `<topic>.DLT` for inspection and replay.

---

## 4. Database Indexing, Partitioning & Sharding

### B-Tree Indexing Essentials
- **Composite Index Leftmost Prefix Rule:** An index on `(tenant_id, status, created_at)` accelerates queries on `(tenant_id)`, `(tenant_id, status)`, and `(tenant_id, status, created_at)`, but **not** `(status)` alone.
- **Covering Index:** Include all `SELECT` columns in the index so the engine satisfies queries via an **Index-Only Scan** without fetching heap pages.
- **Keyset (Cursor) Pagination vs OFFSET:** `OFFSET 100000` scans and discards 100k rows; cursor pagination (`WHERE id > :lastId ORDER BY id LIMIT 20`) stays **O(log N)** at any depth.

### Partitioning vs Sharding
- **Vertical Partitioning:** Split wide tables by columns (e.g., move large BLOB/profile text into `user_details`).
- **Horizontal Partitioning:** Split rows across tables/partitions on the **same DB instance** (e.g., monthly partitions for `audit_logs`).
- **Sharding:** Split rows horizontally across **separate database servers**:
  - **Hash / Consistent Hashing:** Even write distribution; avoids hot shards; range scans require scatter-gather.
  - **Range-Based:** Easy range queries (`created_at`, `tenant_id` tier); risks hot-spot shards on latest range.
  - **Shard Key Selection:** Pick high-cardinality, query-aligned keys (`tenant_id`, `customer_id`) to keep single-request queries on **one shard**.

---

## 5. API Gateway & Edge Routing

Responsibilities of an API Gateway (**Spring Cloud Gateway**, Kong, Envoy):
1. **Routing & Load Balancing:** Path/header predicates, service discovery integration.
2. **Cross-Cutting Security:** JWT/OAuth2 validation at the edge, TLS termination, CORS, IP allowlists.
3. **Traffic Control:** Distributed rate limiting, request timeouts, circuit breaking, response caching.
4. **Protocol Translation & Aggregation:** REST/JSON externally, gRPC internally; BFF (Backend-for-Frontend) aggregation where needed.
5. **Avoid Business Logic in the Gateway:** Keep gateways thin and stateless so they do not become a deployment bottleneck or single point of failure.

---

## 6. Distributed Tracing & Observability

### The Three Pillars
1. **Metrics (Micrometer + Prometheus/Grafana):** Red/USE metrics — Request rate, Error rate, Duration percentiles (**p95 / p99**, never just averages).
2. **Structured Logs (JSON + MDC):** Inject `traceId`, `spanId`, `userId`, and `serviceName` into every log line for centralized aggregation (ELK / Loki).
3. **Distributed Tracing (OpenTelemetry / Micrometer Tracing):**
   - Propagates W3C `traceparent` header across HTTP, Kafka headers, and async executors.
   - Visualizes end-to-end waterfall latency across microservices to pinpoint N+1 DB calls, slow downstream APIs, or thread pool queuing.

---

## 7. High Availability, Resilience & Microservices Patterns

- **Circuit Breaker (Resilience4j):** `CLOSED` -> trips to `OPEN` when failure rate exceeds threshold (fails fast instead of exhausting threads) -> `HALF_OPEN` probes recovery.
- **Bulkhead Isolation:** Partition thread pools / semaphores per downstream dependency so one slow partner API cannot starve the entire JVM.
- **Timeouts + Retries with Exponential Backoff & Full Jitter:** Never retry blindly without timeouts; retries are safe only for **idempotent** operations (use `Idempotency-Key` headers for `POST` payments/orders).
- **Saga Pattern for Distributed Transactions:**
  - **Choreography:** Services react to domain events (loose coupling, harder to track complex flows).
  - **Orchestration:** Central coordinator drives steps and triggers **compensating transactions** on failure.
- **Multi-AZ Active-Active Deployment:** Stateless Spring Boot pods across availability zones, health checks (`/actuator/health/readiness` vs `liveness`), graceful shutdown (`server.shutdown=graceful`), and DB Primary + Read Replicas.

---

## 8. High-Frequency System Design Interview Q&A

**Q1: How do you prevent duplicate payment or order creation on network retries?**
Require a client-generated UUID `Idempotency-Key` header. Store `(idempotency_key, request_hash, response_payload)` in Redis/DB with a unique constraint inside the transaction so retries return the original result safely.

**Q2: How do you handle hot keys in Redis (e.g., celebrity profile or flash-sale item)?**
Combine a short-lived **local in-JVM L1 cache** (Caffeine) in front of Redis, or replicate the hot key across `N` suffixed keys (`item:42#1 .. item:42#N`) and read a random suffix to spread load across Redis cluster shards.

**Q3: When would you choose Kafka over RabbitMQ or Redis Streams?**
Choose **Kafka** for high-throughput ordered event streaming, log compaction, multi-consumer replayability, and long retention; choose **RabbitMQ** for complex per-message routing, priority queues, and traditional task-queue semantics.

**Q4: How do you migrate a monolith to microservices safely?**
Apply the **Strangler Fig Pattern**: place an API Gateway in front of the monolith, extract bounded contexts incrementally (starting with high-change or independent scaling domains), synchronize data temporarily via CDC/events, and avoid sharing the same database tables across services long-term.

---

*Related Guides: [Java 21 & Spring Boot 3 Cheat Sheet](./Java-21-and-Spring-Boot-3-Cheat-Sheet.md) | [Java Collections & Streams Guide](./Java-Collections-and-Streams-Guide.md) | [Java Multithreading & Concurrency Guide](./Java-Multithreading-and-Concurrency-Guide.md)*
