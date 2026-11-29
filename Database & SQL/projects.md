---
title: "Database & SQL Capstone"
track: "database"
week: 6
order: 7
type: "project"
hours: 12
summary: "Four portfolio artefacts: a query-tuning notebook, a zero-downtime migration plan, a concurrency incident report, and a sharded data design review."
tags: ["projects", "capstone", "query-tuning", "migrations", "concurrency", "sharding", "portfolio"]
---

# Database & SQL Capstone

**Goal by Sunday:** you have four artefacts that prove you can reason about data under
correctness, load, and change — not just write queries that return the right rows once.

Use the same sample database throughout:

```sql
-- PostgreSQL 16+
CREATE TABLE users (
    id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email       TEXT NOT NULL UNIQUE,
    country     TEXT,
    status      TEXT NOT NULL DEFAULT 'active',
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE orders (
    id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id     BIGINT NOT NULL REFERENCES users(id),
    total       NUMERIC(12,2) NOT NULL CHECK (total >= 0),
    status      TEXT NOT NULL,
    order_date  TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE order_items (
    id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    order_id    BIGINT NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
    product_id  BIGINT NOT NULL,
    quantity    INTEGER NOT NULL CHECK (quantity > 0),
    unit_price  NUMERIC(12,2) NOT NULL CHECK (unit_price >= 0)
);

CREATE TABLE events (
    user_id   BIGINT NOT NULL REFERENCES users(id),
    event_at  TIMESTAMPTZ NOT NULL,
    kind      TEXT NOT NULL
);

CREATE INDEX orders_user_date_idx ON orders (user_id, order_date DESC);
CREATE INDEX events_user_time_idx ON events (user_id, event_at);
```

Generate at least 100k orders and 500k events with `generate_series`; a large enough dataset
is what makes plans and indexes honest.

---

## 1. Query-tuning notebook

Write a Markdown notebook with **five slow queries** and a before/after plan for each.

At minimum include:

```sql
-- Query A: the join-fan-out trap
SELECT u.id, SUM(o.total) AS lifetime_value
FROM users u
JOIN orders o ON o.user_id = u.id
JOIN order_items oi ON oi.order_id = o.id
WHERE u.country = 'IN'
GROUP BY u.id;

-- Query B: function on indexed column
SELECT id, total FROM orders
WHERE date(order_date) = DATE '2026-01-15';

-- Query C: unbounded offset pagination
SELECT id, total FROM orders
ORDER BY order_date DESC
LIMIT 20 OFFSET 500000;
```

For each query record:

| Field | What to capture |
| --- | --- |
| Business question | One sentence, including what "counts" as revenue |
| Wrong answer | Why the first version over-counts, drops rows, or cannot use an index |
| `EXPLAIN (ANALYZE, BUFFERS)` | Actual vs estimated rows, scan type, join type, time |
| Change | Index, rewrite, or schema change — not all three at once |
| Measured result | Execution time and buffer hits before and after |
| Cost accepted | Write amplification, storage, or reduced flexibility |

Fix Query B with a half-open range, not an expression index:

```sql
SELECT id, total
FROM orders
WHERE order_date >= TIMESTAMPTZ '2026-01-15 00:00+00'
  AND order_date <  TIMESTAMPTZ '2026-01-16 00:00+00';
```

Fix Query C with keyset pagination:

```sql
SELECT id, total, order_date
FROM orders
WHERE order_date < $1
ORDER BY order_date DESC
LIMIT 20;
```

**Deliverable:** `01-query-tuning.md` with five complete before/after stories.

---

## 2. Zero-downtime migration plan

You must rename `users.country` to `users.billing_country` while old and new application
versions run side by side. Write the plan as an ordered runbook, not as a single `ALTER TABLE`.

```text
1. ADD COLUMN billing_country TEXT;
2. Dual-write in application v1.1: both columns receive the same value.
3. Backfill in batches of 10,000 rows, with a pause between batches.
4. Verify parity with a read-only query.
5. Switch reads in v1.2 to billing_country.
6. Add NOT NULL constraint only after parity is proven.
7. Drop country after v1.1 is gone from every environment.
```

Include:

- A parity query that returns zero mismatches.
- A rollback step for **each** phase.
- Why `DROP COLUMN` in the same deployment as the code change is unsafe.
- How `CREATE INDEX CONCURRENTLY` differs from a normal index build.

```sql
-- Parity check; NULL-safe comparison
SELECT count(*) AS mismatches
FROM users
WHERE country IS DISTINCT FROM billing_country;
```

**Deliverable:** `02-migration-runbook.md`.

---

## 3. Concurrency incident report

Reproduce two incidents locally, then write the postmortem.

**Incident A — lost update.** Two sessions read the same balance and both write back. Show
the interleaving as a table, then fix it with either `SELECT ... FOR UPDATE` or a version
column and a conditional update:

```sql
UPDATE accounts
SET balance = balance - :amount
WHERE id = :id AND balance >= :amount;
```

**Incident B — deadlock.** Two transactions update rows in opposite order. Capture the
actual PostgreSQL error, then fix it by imposing a global lock order.

```text
ERROR:  deadlock detected
DETAIL:  Process 22131 waits for ShareLock on transaction 8812; blocked by process 22133.
HINT:  See server log for query details.
```

Your report must include:

- Timeline with exact statements and timestamps.
- The guarantee each transaction thought it had.
- The lock or isolation mechanism that was missing.
- A regression test that fails before the fix and passes after.

**Deliverable:** `03-concurrency-incident.md`.

---

## 4. Sharded data design review

Design a multi-tenant events table expected to hold 20 billion rows. Write a design review
that answers:

1. What is the shard key, and why is it not `event_at` alone?
2. How do you avoid a tenant hotspot when one customer is 100× larger than the median?
3. Which queries require fan-out, and which can be routed to one shard?
4. How do you handle cross-shard pagination without lying about ordering?
5. What is the consistency model for writes, and what does the client see during a failure?
6. Where do read replicas help, and where do they create read-your-writes bugs?

```text
tenant_id + hash(user_id)  -> logical shard
logical shard              -> physical database
```

Cover CAP precisely: during a partition you choose between availability and linearizability
for a given operation — you do not "pick two" for the whole system forever.

**Deliverable:** `04-sharding-review.md`.

---

## Break it

| Break | What you should observe |
| --- | --- |
| Drop `orders_user_date_idx` | The plan flips to a sequential scan and latency rises |
| Set `default_transaction_isolation` to `SERIALIZABLE` | Conflicts increase; some transactions now abort and must be retried |
| Set the pool size to 200 on a 4-core database | Throughput falls as contention and context switching rise |
| Make replication asynchronous and kill the primary | Committed transactions can be missing on the promoted replica |
| Change the shard key to `event_at` | All writes land in one "hot" shard at any moment |

---

## Self-check

Answer out loud, without notes:

1. Why can a `LEFT JOIN` return more rows than the left table has?
2. When does `NOT IN` return zero rows even though matches exist?
3. What is the difference between `RANK()` and `DENSE_RANK()`?
4. Why does applying a function to an indexed column usually prevent an index scan?
5. What exactly does `READ COMMITTED` guarantee, and what does it not?
6. Why is MVCC not the same as "no locks"?
7. Why must an expand-and-contract migration span more than one deployment?
8. When is denormalisation the right answer?
9. What does `R + W > N` buy you in a quorum system?
10. Why do virtual threads in Java make connection-pool sizing more important, not less?

If you cannot explain the failure mode as well as the happy path, revisit that week's module.
