---
title: "Week 4 — Transactions & Concurrency"
track: "database"
week: 4
order: 4
type: "module"
hours: 16
summary: "ACID, isolation anomalies, MVCC, locks, deadlocks, optimistic and pessimistic concurrency, two-phase commit, and transaction design under real load."
tags: ["transactions", "acid", "isolation", "mvcc", "locks", "deadlocks", "concurrency"]
---

# Week 4 — Transactions & Concurrency

**Goal by Friday:** reproduce a lost update and a deadlock in two `psql` sessions, explain what
your isolation level actually guarantees, and fix both with a design that survives load.

> **Dialect note.** PostgreSQL 16+ examples; MySQL/SQL Server differences are called out where
> they change the answer.

---

## 1. Concepts (5 h)

### 1.1 ACID, precisely

| Letter | Promise | Does **not** promise |
| --- | --- | --- |
| **Atomicity** | All effects or none; abort undoes writes | Rollback of emails or HTTP calls |
| **Consistency** | Declared constraints hold at commit | Your unencoded business rules |
| **Isolation** | No uncommitted effects visible; degree is configurable | One-at-a-time execution unless serializable |
| **Durability** | Commits survive a crash via WAL + fsync | Protection from a broken write cache |

Read it this way: **C is your job** (constraints, correct SQL); **A/I/D are the engine's**.

### 1.2 The five anomalies

Schema: `users(id, email, country, created_at, status)`, `orders(id, user_id, total, status,
order_date)`, `order_items(id, order_id, product_id, quantity, unit_price)`,
`products(id, name, category, price)`, `events(user_id, event_at, kind)`.

| Anomaly | Shape |
| --- | --- |
| **Dirty read** | T1 sees T2's uncommitted order; T2 rolls back — the order never existed |
| **Non-repeatable read** | `orders.total` changes between two reads inside one transaction |
| **Phantom read** | `SELECT count(*) FROM orders WHERE status='open'` grows: T2 inserted a match |
| **Lost update** | Both sessions read 100, compute 110, write 110 — one increment vanishes |
| **Write skew** | Each writes a *different* row; individually valid, jointly invalid |

```sql
-- BROKEN: read, compute in app, write a literal
UPDATE orders SET total = 110 WHERE id = 1;
-- CORRECT at READ COMMITTED: current version, arithmetic in SQL
UPDATE orders SET total = total + 10 WHERE id = 1;
```

```sql
-- Invariant: at least one admin. Both T1 and T2 see 2 admins, then:
UPDATE users SET status = 'inactive' WHERE id = 1;  -- T1
UPDATE users SET status = 'inactive' WHERE id = 2;  -- T2
-- Both commit -> 0 admins. Snapshot isolation did not stop it.
```

A phantom differs from a non-repeatable read: the latter *updates* an existing row, the
former *adds* rows to a predicate result. PostgreSQL's `REPEATABLE READ` uses a snapshot, so a
newly committed order is invisible to the existing transaction; at `READ COMMITTED` the same
query sees it on the second run. Fix write skew with `SERIALIZABLE` or a shared guard row /
advisory lock.

### 1.3 Isolation levels and defaults

| Level | Dirty | Non-repeatable | Phantom | Lost update | Write skew |
| --- | --- | --- | --- | --- | --- |
| Read Committed | no | yes | yes | yes | yes |
| Repeatable Read | no | no | mostly (PG) | no | **yes** |
| Serializable | no | no | no | no | no |

| Engine | Default | Difference |
| --- | --- | --- |
| **PostgreSQL** | `READ COMMITTED` | `REPEATABLE READ` = true snapshot isolation; `SERIALIZABLE` = SSI, aborts one side with `40001` — you must retry |
| **MySQL/InnoDB** | `REPEATABLE READ` | Gap/next-key locks; more locks and deadlocks |
| **SQL Server** | `READ COMMITTED` | `READ_COMMITTED_SNAPSHOT=ON` switches to row versioning |
| **SQLite** | serializable | One writer; `database is locked` instead of deadlocks |

```sql
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT total FROM orders WHERE id=1;  -- fixed for the transaction
COMMIT;
```

Default to `READ COMMITTED` plus explicit locks/atomic SQL; use `SERIALIZABLE` for write-skew
invariants you can afford to retry.

### 1.4 PostgreSQL MVCC

`UPDATE` creates a new tuple; it does not overwrite in place.

| Field | Meaning |
| --- | --- |
| `xmin` / `xmax` | Creating / deleting transaction id |
| Snapshot | Statement start (READ COMMITTED) or transaction start (REPEATABLE READ) |
| Hint bits | Cached committed/aborted markers on the tuple |

Readers do not take row locks: each sees the version its snapshot is entitled to. A tuple is
dead once no active snapshot can see its `xmax`; hint bits cache the commit/abort outcome so
later readers do not have to consult the CLOG. `VACUUM` reclaims dead tuples and may prune
index entries; if an update touches only non-indexed columns, a HOT update can reuse the same
page and avoid new index entries. `VACUUM FULL` rewrites the whole table under an exclusive
lock — never run it casually in production. A long `idle in transaction` session freezes the
vacuum horizon: nothing newer than its snapshot can be removed, which is the classic cause of
"autovacuum runs but the table grows." READ COMMITTED re-evaluates the `WHERE` clause when the
target row changed mid-statement ("EvalPlanQual"), another reason to prefer `SET col = col+1`.

```bash
psql -c "SELECT pid, state, now()-xact_start AS age, LEFT(query,80) FROM pg_stat_activity
         WHERE state <> 'idle' ORDER BY age DESC NULLS LAST;"
psql -c "SELECT relname, n_dead_tup, last_autovacuum FROM pg_stat_user_tables
         ORDER BY n_dead_tup DESC LIMIT 10;"
psql -c "VACUUM (VERBOSE, ANALYZE) orders;"   # online; no exclusive lock
```

InnoDB keeps old versions in the undo log; SQL Server uses `tempdb` row versioning when
snapshot isolation is enabled.

### 1.5 Lock toolkit

```sql
SELECT * FROM orders WHERE id=1 FOR UPDATE;            -- exclusive row lock
SELECT * FROM orders WHERE id=1 FOR NO KEY UPDATE;     -- permits FK key-share
SELECT id FROM orders WHERE status='pending' ORDER BY id
  FOR UPDATE SKIP LOCKED LIMIT 1;                      -- work queue
SELECT pg_advisory_xact_lock(42, $1::integer);         -- app-level mutex
SET LOCAL lock_timeout = '2s';
```

`SKIP LOCKED` lets 100 workers claim different rows instead of blocking; skipped rows are
not deleted, and the pattern is for claiming work, not for delivery guarantees or strict FIFO.
Advisory locks are cooperative — code that ignores them still wins — so use them for resources
with no row (a tenant, a filename, an external API) and release them at transaction end via
`pg_advisory_xact_lock`. Use `FOR UPDATE` for read-modify-write that must not interleave;
`FOR NO KEY UPDATE`, `FOR SHARE` and `FOR KEY SHARE` are progressively weaker, with `KEY SHARE`
being what foreign-key checks take.

### 1.6 Deadlocks

```text
T1 holds users#1, wants orders#10
T2 holds orders#10, wants users#1  -> wait cycle
```

Postgres waits `deadlock_timeout` (1 s default), builds a wait graph, and aborts a victim
with `40P01`; InnoDB and SQL Server do the same. Prevent: lock in a fixed order (table, then
id), keep transactions short, prefer single-statement updates. Respond: retry the **whole
transaction** on `40P01`/`40001` with jittered backoff and a retry cap — never just the failed
statement.

### 1.7 Optimistic vs pessimistic

| | Pessimistic | Optimistic (`@Version`-style CAS) |
| --- | --- | --- |
| Mechanism | `FOR UPDATE` for the transaction | `UPDATE ... WHERE id=$1 AND version=$2` |
| Best for | High contention, critical invariants, short sections | Low contention, long UI think-time |
| Cost | Blocking, deadlocks | Wasted work; retry storm if contention rises |
| On conflict | Waits or dies | 0 rows updated → re-read, conflict, retry |

```sql
UPDATE users SET status=$2, version=version+1
 WHERE id=$1 AND version=$3;   -- 0 rows: someone else won
```

The retry must open a **new transaction** — otherwise `REPEATABLE READ` hands back the stale
snapshot.

### 1.8 Boundaries, idempotency, outbox

Never hold a transaction open across an HTTP call, publish, or user prompt.

```text
BAD:  BEGIN -> UPDATE orders -> call payment API -> COMMIT   (locks held during HTTP)
GOOD: BEGIN -> INSERT orders + INSERT outbox -> COMMIT -> relay -> idempotent consumer
```

State change and intent-to-notify commit together; the relay publishes at least once, so
consumers must deduplicate. An idempotency key is unique per logical operation, checked and
inserted in that same transaction, and kept longer than any retry window.

```sql
BEGIN;
INSERT INTO orders (user_id, total, status, order_date, idempotency_key)
VALUES ($1, $2, 'pending', now(), $3)
ON CONFLICT (idempotency_key) DO NOTHING;
INSERT INTO outbox (event_type, payload, created_at)
VALUES ('order.created', $4, now());
COMMIT;
-- A replay with the same key returns the original order instead of creating a second one.
```

### 1.9 Two-phase commit

```sql
PREPARE TRANSACTION 'order_paid_1';   -- on each participant; durable, locks held
COMMIT PREPARED 'order_paid_1';       -- or ROLLBACK PREPARED
```

2PC is atomic if the coordinator survives. In practice PostgreSQL defaults
`max_prepared_transactions = 0`; PREPARE leaves locks held while a coordinator is missing,
and every write costs extra round trips. Across services use saga + outbox + compensations;
inside distributed SQL, let the engine handle it.

### 1.10 Diagnosis

```sql
SELECT pid, wait_event_type, wait_event, pg_blocking_pids(pid), LEFT(query,60)
FROM pg_stat_activity WHERE wait_event_type='Lock';
SELECT l.pid, l.relation::regclass, l.mode, l.granted, a.state
FROM pg_locks l JOIN pg_stat_activity a USING (pid)
WHERE l.relation='orders'::regclass;
```

`wait_event='transactionid'` means "waiting for a transaction to finish"; `'tuple'` is a row
lock; `state='idle in transaction'` is an app bug. Enable `log_lock_waits`.

---

## 2. Lab — two races, two fixes (3 h)

Seed 100 users / 1,000 orders, `\timing on`, two terminals.

1. **Lost update:** both `BEGIN; SELECT total FROM orders WHERE id=1;` (both see 100). A:
   `UPDATE ... SET total=110; COMMIT;`; B the same. One increment is gone. Repeat with
   `total = total + 10`, then with a stale version column. Record all three outcomes.
2. **Deadlock:** run §1.6's two updates in opposite orders. Capture `40P01`, query
   `pg_stat_activity`/`pg_locks` while a third session is blocked, then fix with fixed order
   and `lock_timeout`.
3. **SKIP LOCKED:** seed 20 pending orders; hold row 1 locked in session A, claim from B —
   you should get a different id immediately. Write down both ids.

---

## 3. Break it on purpose (1.5 h)

| Break | Symptom |
| --- | --- |
| Leave `BEGIN` open in a GUI | `idle in transaction`; bloat grows |
| `SERIALIZABLE` with no retry | Random `40001` failures under load |
| Payment API call inside `BEGIN` | Lock waits; the boundary is wrong |
| Two workers claim the same row with plain `FOR UPDATE` | Second blocks; throughput collapses |
| Reverse the lock order in one code path | Deadlocks only at peak traffic |
| `VACUUM FULL` at 14:00 | Exclusive lock, outage |
| Trust `REPEATABLE READ` against write skew | Invariant breaks with no error |

---

## 4. Deliver

- [ ] Race results: lost update, atomic SQL, optimistic conflict
- [ ] Captured blocker/victim output from `pg_stat_activity` + `pg_locks`
- [ ] Optimistic locking with backoff + retry cap
- [ ] Diagram: what is inside the transaction, what goes to the outbox
- [ ] Decision table: `FOR UPDATE` vs atomic SQL vs `SERIALIZABLE`
- [ ] Bloat measurements before/after a long transaction is released

## 5. Self-check

1. State ACID precisely; which letter is partly your responsibility?
2. Why does write skew survive `REPEATABLE READ`?
3. What does PostgreSQL's default allow that MySQL's default prevents?
4. Why does `UPDATE` create a new tuple, and what cleans up the old one?
5. When is `SKIP LOCKED` better than `FOR UPDATE`?
6. Why is retrying only the failed `UPDATE` wrong?
7. Why is 2PC rare across services? What do you use instead?
8. A table grows despite autovacuum — what do you inspect first?

---

## 6. Interview answer pattern

> "Decision: default `READ COMMITTED`, atomic statements and version checks instead of global
> serializable. Guarantee: no lost updates; write skew still needs `SERIALIZABLE` with retries
> or a guard row. Failure mode: long transactions and remote calls hold locks and freeze the
> vacuum horizon — keep them short, use an outbox, set `lock_timeout`, retry whole transactions
> on `40001`/`40P01`. Assumption: one primary and idempotent consumers; two primaries change
> everything."

Answer the decision, the guarantee, the failure mode, and the assumption — in that order.
