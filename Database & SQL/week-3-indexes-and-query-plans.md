---
title: "Week 3 — Indexes & Query Plans"
track: "database"
week: 3
order: 3
type: "module"
hours: 16
summary: "B-tree internals, EXPLAIN ANALYZE, composite and covering indexes, partial indexes, sargability, statistics, and a repeatable slow-query method."
tags: ["indexes", "explain", "query-plan", "performance", "b-tree", "sargability", "statistics"]
---

# Week 3 — Indexes & Query Plans

**Goal by Friday:** given a slow query on the Week 1 schema, you can produce a measured
before/after: the plan, the row counts, the index you changed, and the write cost you accepted.

Uses the shared schema from Week 1 (`users`, `orders`, `order_items`, `products`, `events`).
Performance is not guesswork: `EXPLAIN` is the instrument, and the index is the lever.

---

## 1. Index structures and physical order

An index is a separate, ordered structure mapping search keys to row locations. The planner
uses it only when the benefit outweighs the extra pages it must read.

| Structure | Supports | PostgreSQL example | Notes |
| --- | --- | --- | --- |
| **B-tree** (default) | Equality, range, `ORDER BY`, prefix `LIKE` | `CREATE INDEX ... ON orders (user_id)` | Balanced, sorted, supports composite keys — the default choice |
| **Hash** | Equality only | `CREATE INDEX ... USING hash ON users (email)` | No range or ordering; no unique constraints; rarely better than B-tree |
| **GIN** | Containment: arrays, `jsonb`, full-text | `CREATE INDEX ... USING gin (email gin_trgm_ops)` | Inverted index; membership tests, not sorting |
| **GiST** | Geometry, ranges, full-text | `CREATE INDEX ... USING gist (...)` | Lossy, generalised search tree |
| **BRIN** | Min/max per block range | `CREATE INDEX ... USING brin (event_at)` | Tiny index for huge, naturally ordered append-only tables |

**Clustered vs non-clustered** is about where the *row* lives:

| Engine | Table layout | Consequence |
| --- | --- | --- |
| MySQL InnoDB | Primary key clusters the table; secondary indexes store the PK | PK choice affects everything; secondary lookups need two tree walks |
| SQL Server | A clustered index defines row order; nonclustered indexes store the clustering key | Choose the clustered key once, carefully |
| PostgreSQL | Heap is unordered; all indexes are non-clustered | `CLUSTER` is a one-time rewrite, not a maintained property |
| SQLite | `rowid` table, or `WITHOUT ROWID` clustered by PK | Integer rowid lookups are the fast path |

Random UUID primary keys spread inserts across B-tree pages; sequential keys append. That is
a real write-throughput difference, not a style preference.

---

## 2. EXPLAIN vs EXPLAIN ANALYZE

```sql
EXPLAIN
SELECT * FROM orders WHERE user_id = 1 AND status = 'paid' ORDER BY order_date DESC LIMIT 20;
-- Estimates only: no row is read. Safe on production writes.

EXPLAIN (ANALYZE, BUFFERS, VERBOSE)
SELECT * FROM orders WHERE user_id = 1 AND status = 'paid' ORDER BY order_date DESC LIMIT 20;
-- Actually executes the query: returns estimated AND actual rows/timing.

BEGIN;
EXPLAIN (ANALYZE, BUFFERS) UPDATE orders SET status = 'paid' WHERE id = 10;
ROLLBACK;   -- never ANALYZE a real write outside a transaction you can undo
```

Typical output:

```text
Limit  (cost=0.29..8.31 rows=20 width=64) (actual time=0.03..0.06 rows=4 loops=1)
  ->  Index Scan using idx_orders_user_date on orders
        (cost=0.29..8.31 rows=20 width=64) (actual time=0.03..0.05 rows=4 loops=1)
        Index Cond: (user_id = 1)
        Filter: (status = 'paid')
        Rows Removed by Filter: 3
Planning Time: 0.21 ms
Execution Time: 0.10 ms
Buffers: shared hit=5
```

| Field | Meaning | What to look for |
| --- | --- | --- |
| `cost=startup..total` | Planner's arbitrary cost units | Compare plans, never read it as milliseconds |
| `rows` estimated vs `actual rows` | Cardinality guess vs truth | A 100x gap means stale stats or a bad predicate estimate |
| `loops` | Times the node ran | Multiply actual rows by loops for the true count |
| `Filter` / `Rows Removed by Filter` | Rows read then discarded | High numbers mean the index or predicate is not selective |
| `Buffers: shared hit/read` | Pages in cache vs from disk | High `read` after warm-up means I/O pressure |

Common nodes:

| Node | When it appears | Verdict |
| --- | --- | --- |
| `Seq Scan` | Whole table read | Fine for small tables or unselective filters; suspicious on big ones |
| `Index Scan` | Selective predicate, then heap fetch | Usually good |
| `Index Only Scan` | All needed columns in the index | Best case; depends on visibility map and `VACUUM` |
| `Bitmap Heap Scan` | Many index matches, gathered in page order | Good middle ground between seq and index scan |
| `Nested Loop` | Outer row × inner lookup | Great with an index on the inner side, disastrous without |
| `Hash Join` | Build hash table on smaller input, probe with larger | Good for large unordered sets; memory-sensitive |
| `Merge Join` | Both inputs pre-sorted | Excellent when sort order already exists |

MySQL 8.0.18+ has `EXPLAIN ANALYZE` and `EXPLAIN FORMAT=TREE`; SQL Server uses *Actual
Execution Plan* plus `SET STATISTICS IO ON` (estimated plans do not show actual rows); SQLite
offers `EXPLAIN QUERY PLAN` with no execution statistics.

---

## 3. Composite indexes, column order, covering

```sql
CREATE INDEX idx_orders_user_date ON orders (user_id, order_date DESC);
CREATE INDEX idx_orders_cover
    ON orders (user_id, order_date) INCLUDE (status, total);
```

**Column order rule: equality columns first, then the sort/range column.** For
`WHERE user_id = 1 AND order_date >= ... ORDER BY order_date DESC LIMIT 20`, `(user_id,
order_date DESC)` serves the filter *and* the sort, so no separate `Sort` node appears.
Reverse the order and the index cannot seek on `user_id`.

- A composite index supports its **leftmost prefix**: `(user_id, order_date)` helps
  `WHERE user_id = 1`, but not `WHERE order_date = DATE '2026-03-01'` alone.
- A range on an earlier column limits later columns: `WHERE user_id BETWEEN 1 AND 10 AND
  order_date = ...` cannot seek on `order_date`.
- Indexing a boolean `status` alone is usually useless — two values, poor selectivity. Put it
  later in a composite key or use a partial index.
- **Covering** means the query is answered entirely from the index, avoiding heap fetches.
  PostgreSQL and SQL Server support `INCLUDE` for non-key payload columns; MySQL and SQLite
  have no `INCLUDE` — append the columns to the key instead, accepting larger index entries.

---

## 4. Partial and expression indexes

```sql
CREATE INDEX idx_orders_paid_user ON orders (user_id) WHERE status = 'paid';
CREATE INDEX idx_users_email_lower ON users (lower(email));

SELECT id FROM orders WHERE user_id = 1 AND status = 'paid';        -- can use partial index
SELECT id FROM users WHERE lower(email) = 'ana@example.com';        -- can use expression index
```

A partial index holds only rows matching its predicate: smaller tree, less write
amplification, better cache use. The planner must prove the query implies that predicate — a
literal `status = 'paid'` works, a generic parameter may not. Expression indexes require
**immutable** functions (`lower(email)` yes, `now()` no) and a syntactically matching query.
MySQL 8.0.13+ uses generated columns, SQL Server indexed computed columns, SQLite expression
indexes.

---

## 5. Sargability: making the index usable

Sargable means "search-argument capable": the predicate can be applied directly to an index
key. Wrapping the column in a function, casting it, or using a leading wildcard usually
forces a scan.

```sql
-- BAD: cast on the column
SELECT * FROM users WHERE created_at::date = DATE '2026-03-01';
-- GOOD: range on the raw column (use an explicit offset for timestamptz)
SELECT * FROM users
WHERE created_at >= TIMESTAMPTZ '2026-03-01 00:00:00+00'
  AND created_at <  TIMESTAMPTZ '2026-03-02 00:00:00+00';

-- BAD unless an expression index exists
SELECT * FROM users WHERE lower(email) = 'ana@example.com';
-- GOOD with a prefix: B-tree can seek
SELECT * FROM users WHERE email LIKE 'ana%';
-- BAD: leading wildcard cannot seek a B-tree
SELECT * FROM users WHERE email LIKE '%@example.com';

CREATE EXTENSION IF NOT EXISTS pg_trgm;
CREATE INDEX idx_users_email_trgm ON users USING gin (email gin_trgm_ops);
SELECT * FROM users WHERE email ILIKE '%example%';   -- now uses GIN
```

Other killers: implicit casts, mismatched collations, `OR` with an unindexed branch, and
arithmetic on the indexed column. PostgreSQL prefix `LIKE` index use also depends on collation;
`C` is the reliable case.

---

## 6. Pagination

```sql
-- Gets slower linearly: the engine still walks and discards 10,000 rows.
SELECT id, email FROM users ORDER BY created_at DESC, id DESC LIMIT 50 OFFSET 10000;

-- Keyset ("seek") pagination: constant-time with the right index.
CREATE INDEX idx_users_created_id ON users (created_at DESC, id DESC);
SELECT id, email, created_at FROM users
WHERE (created_at, id) < (TIMESTAMPTZ '2026-03-01 00:00:00+00', 100)
ORDER BY created_at DESC, id DESC LIMIT 50;
```

The composite sort key must be **unique** — add `id` so ties cannot skip or repeat rows.
Keyset pagination cannot jump to an arbitrary page number; for that, `OFFSET` or a cached
page boundary is the honest trade-off.

---

## 7. Write cost and statistics

Every index is another structure updated on writes: six indexes mean six write paths.
PostgreSQL HOT updates avoid index work when no indexed column changes and page space allows.
Unused indexes are pure cost; churn also bloats them.

```sql
SELECT relname, indexrelname, idx_scan
FROM pg_stat_user_indexes WHERE relname = 'orders' ORDER BY idx_scan;
-- Low/zero idx_scan on a write-heavy table: drop candidate.

ANALYZE orders;
VACUUM (ANALYZE) orders;
SELECT attname, n_distinct, correlation
FROM pg_stats WHERE tablename = 'orders';
-- n_distinct drives selectivity; correlation affects index vs seq scan cost.
```

The planner chooses from statistics, not from data. Stale stats after a bulk load are a
classic cause of a suddenly terrible plan; autovacuum usually handles this, but large loads
deserve an explicit `ANALYZE`. `REINDEX CONCURRENTLY` addresses bloat. MySQL uses `ANALYZE
TABLE`, SQL Server `UPDATE STATISTICS` and auto-update thresholds, SQLite `ANALYZE` with
`sqlite_stat1`. SQL Server's "parameter sniffing" is the same class of problem: a plan cached
for an atypical parameter value is reused for everyone.

---

## 8. A five-step slow-query checklist

1. **Reproduce and measure.** `EXPLAIN (ANALYZE, BUFFERS)` on the real query and real data;
   record execution time and buffers as the baseline.
2. **Compare estimated vs actual rows at every node.** The first large divergence is where
   the plan went wrong — usually statistics, a cast, or a correlation assumption.
3. **Inspect joins and scan nodes.** Look for nested loops with a sequential scan on the inner
   table, hash joins spilling, or large `Rows Removed by Filter`.
4. **Check sargability and selectivity.** Raw column on the left, equality columns first in
   composite indexes, no leading wildcards; ask whether the predicate returns 2 % or 40 % of rows.
5. **Change one thing and re-measure.** Add/change one index or rewrite one predicate, compare
   plans and timings, then check the write cost and `pg_stat_user_indexes` before keeping it.

**When an index is not used, and that is correct:** a tiny table (seq scan is cheaper), a
predicate matching most rows, a function or cast on the column, a leading wildcard, a missing
leftmost prefix, stale statistics, an `ORDER BY` incompatible with the key, or a cheaper
bitmap/seq path due to random I/O cost. "No index was used" is an observation, not a bug —
the question is *why*.

---

## 9. Lab, Break it, Deliver, Self-check

### Lab

1. Load realistic data (e.g. 100k orders, 300k items) and capture a baseline plan for:
   `SELECT * FROM orders WHERE user_id = 1 AND status = 'paid' ORDER BY order_date DESC LIMIT 20`.
2. Add `(user_id, order_date DESC)`, then a partial index, then a covering index; measure each.
3. Reproduce a nested-loop disaster: force a nested loop with `SET enable_hashjoin = off` and
   compare execution time with the default plan.
4. Rewrite `created_at::date = ...` as a half-open range; compare the plans.
5. Build keyset pagination and benchmark page 200 against `OFFSET`.
6. Bulk-insert 50k orders, run the same query before and after `ANALYZE`, and explain the change.
7. List index usage and identify one index you would drop, with the write-cost argument.

### Break it

1. Reverse the composite key order to `(order_date, user_id)` and watch the `Sort` node appear.
2. Query the partial index through a prepared statement with `status` as a parameter; note when
   the planner refuses it.
3. Add a function to the indexed column and confirm the index disappears from the plan.
4. Stop `VACUUM` on a heavily updated table and watch index-only scans degrade.
5. Add three more indexes to `orders`, measure `INSERT` throughput, and quantify the penalty.

### Deliver

- [ ] A `perf.md` with the five-step checklist applied to one query, with real numbers
- [ ] Before/after `EXPLAIN (ANALYZE, BUFFERS)` output in text blocks
- [ ] The final `CREATE INDEX` statements with a justification for each column
- [ ] A table of rejected indexes and why (write cost, low selectivity, unused)
- [ ] A note on which conclusions would change under MySQL, SQL Server or SQLite

### Self-check

1. Why does `EXPLAIN ANALYZE` execute the query, and how do you use it safely with an `UPDATE`?
2. What does a 100x gap between estimated and actual rows usually mean?
3. Why is equality-column order before the sort column important in a composite index?
4. What does `INCLUDE` buy, and which engines lack it?
5. Why can a partial index fail to be used with a prepared statement?
6. When is a sequential scan the right answer?
7. Why does `OFFSET 10000` get slower while keyset pagination does not?

### Interview answer pattern

Start with measurement: *"I would not guess — I capture `EXPLAIN (ANALYZE, BUFFERS)` and look
for the first node where estimated and actual rows diverge."* Then name the mechanism:
*"A B-tree supports equality, range and ordering, so my composite index puts the equality
column first and the sort column second."* On write cost: *"Every index is maintained on
writes; I check `idx_scan`, drop unused indexes, and never add a low-cardinality standalone
index."* On sargability: *"I keep the column bare — a cast, function or leading wildcard turns
a seek into a scan."* Close with the rule: *"No index used is not automatically wrong; I ask
what the planner estimated and whether it was right."*
