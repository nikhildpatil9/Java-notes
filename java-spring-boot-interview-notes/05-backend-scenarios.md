# Backend design and production scenarios

**An API's p99 latency doubled. Where do you start?** Compare endpoint, error rate, traffic, and deployment timing. Break traces into application, connection acquisition, SQL, and downstream spans. Check CPU, GC, worker saturation, and connection pool waits. Low CPU with high pool waits suggests investigating blocked work and dependency latency before adding workers.

**A database pool regularly reaches capacity. What do you measure?** Compare active, idle, pending, acquisition time, timeout count, query durations, and transaction lifetimes. Look for locks, slow queries, leaked connections, and time spent calling other services inside transactions. Verify the database can handle additional concurrent connections before changing the pool size.

**When would you use HTTP vs Kafka?** A synchronous call fits requests that need an immediate answer. Messaging fits durable asynchronous processing and fan-out when the workflow can tolerate delayed completion. Kafka orders records within a partition. A stable key can group related events. Plan for retries, duplicate deliveries, schema evolution, and lag.

**How does an outbox prevent a database/event dual-write gap?** Write the domain change and outbox row in one database transaction. Publish committed events using a relay or change data capture. The relay can publish twice after a crash, so consumers need a stable event ID and idempotent processing.

**How do you keep retries from making an outage worse?** Use deadlines and limited retries with backoff and jitter, and retry only suitable operations. A circuit breaker can avoid repeated calls to a failing dependency. Bulkheads protect independent workloads. Track retry volume and define what the caller sees when recovery fails.

**How would you make order creation safe to retry?** Use a client-supplied idempotency key scoped to the caller. Persist the key, request fingerprint, and outcome with appropriate uniqueness and transaction guarantees. Handle concurrent matching requests and reject reuse with a different payload. A server-generated resource often uses POST. PUT usually updates or creates a resource at a client-known URI and is idempotent by semantics.

**How would you package and operate a Boot service?** Build an immutable image, pass configuration at runtime, run as a non-root user, and make shutdown graceful. Describe health checks, resource limits, and how logs, metrics, and traces are collected. During an interview, explain one real trade-off and the observable outcome.
