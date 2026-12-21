# Transactions, JPA, and SQL

**How does `@Transactional` work?** In ordinary proxy mode, a call through the Spring proxy enters a transaction interceptor. The transaction manager starts or joins a transaction according to propagation. The interceptor completes the boundary when the call returns or throws. A same-object call bypasses the interceptor, so the inner annotation cannot apply its own settings. If the outer method already started a transaction, the inner work can still participate in it.

![Spring transaction proxy and same-object calls](images/transactions.svg)

**Why might rollback fail?** The default rolls back for uncaught runtime exceptions and errors. Specify rollback rules if checked exceptions should trigger rollback. A caught exception may be invisible to the proxy unless the transaction is marked rollback-only or the persistence provider already did so. A transactional method commonly belongs on a separately injected service so calls enter through its proxy.

| Propagation | Behavior |
| --- | --- |
| `REQUIRED` | Joins an existing transaction or starts one. An inner rollback-only marker can cause unexpected rollback at the outer boundary. |
| `REQUIRES_NEW` | Suspends the outer transaction and uses an independent transaction, which may need another connection. |
| `NESTED` | Uses a savepoint inside an existing transaction when supported by the transaction manager and resource. |

**What does JPA track?** A persistence context manages entity identity and detects changes to managed entities. A flush synchronizes pending changes to the database. Commit completes the transaction. An entity can become detached after the context closes.

**What causes N+1 queries?** Loading a list with one query and then traversing an association can trigger a query per entity. Eager loading can still lead to secondary selects. Confirm with SQL logs or query counts. Fetch exactly the data a use case needs using a fetch join, entity graph, batch fetching, or DTO projection. For paging over parents with a collection fetch, consider paging IDs first and then fetching the selected graph.

**How do you handle lazy data in a REST endpoint?** Fetch or project the required fields inside the service boundary and map them to a DTO. Accessing an uninitialized association after detachment can throw `LazyInitializationException`. Test query counts as well as response shape.

**How can two requests update the same row safely?** Optimistic locking with `@Version` detects a conflicting write and allows the caller to retry or report a conflict. Pessimistic locking can serialize conflicting work at the cost of waiting and deadlocks. An atomic SQL update with a predicate can enforce simple rules, such as decrementing stock only when quantity remains positive.

**How would you diagnose slow SQL?** Start with an actual slow query and its execution plan. Check actual versus estimated rows, scans, join order, sorts, and lock waits. Design indexes around the filter and order requirements. For large pages, keyset pagination with a unique tie-breaker can avoid scanning an increasingly large offset.

**What do ACID and isolation buy you?** Atomicity groups writes, consistency preserves defined constraints, isolation controls visibility and interference, and durability preserves committed changes. Explain the anomaly you need to prevent and verify the database's actual isolation semantics before choosing a level.
