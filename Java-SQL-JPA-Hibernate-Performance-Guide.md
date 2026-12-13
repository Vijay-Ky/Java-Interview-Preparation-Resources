# JPA, Hibernate & SQL Performance Guide

Essential interview Q&A and production tuning patterns for **Spring Data JPA**, **Hibernate**, and **PostgreSQL/MySQL**.

---

## 1. Solving the N+1 Query Problem
- **Problem**: Fetching `N` parent entities triggers `1` query for parents + `N` queries for lazy children.
- **Solutions**:
  1. `JOIN FETCH`: `@Query("SELECT o FROM Order o JOIN FETCH o.items WHERE o.id = :id")`
  2. `@EntityGraph(attributePaths = {"items"})`
  3. `@BatchSize(size = 50)` for paginated collections.

## 2. First-Level vs Second-Level Cache
- **L1 Cache**: `EntityManager` / `Session` scoped (enabled by default, cleared on `close()`/`clear()`).
- **L2 Cache**: `SessionFactory` scoped across transactions (e.g., Ehcache, Hazelcast, Redis).

## 3. Optimistic vs Pessimistic Locking
- **Optimistic (`@Version`)**: High concurrency, low contention; throws `OptimisticLockException` on conflict.
- **Pessimistic (`LockModeType.PESSIMISTIC_WRITE`)**: Issues `SELECT ... FOR UPDATE`; use when contention is high and retries are expensive.

## 4. Production Best Practices
- Set `spring.jpa.open-in-view=false` to avoid holding DB connections during view rendering.
- Use **DTO Projections** (`SELECT new com.example.OrderDto(...)`) for read-only queries to skip Hibernate dirty checking.
- Enable **JDBC Batching**: `spring.jpa.properties.hibernate.jdbc.batch_size=50`.
