---
title: "Week 6 — Scaling & Distributed Data"
track: "database"
week: 6
order: 6
type: "module"
hours: 18
summary: "Replication, read replicas, partitioning, sharding, CAP and consistency models, quorum writes, distributed SQL, connection pooling, caching, and failure modes."
tags: ["replication", "sharding", "partitioning", "consistency", "cap", "distributed-sql", "pooling", "caching"]
---

# Week 6 — Scaling & Distributed Data

**Goal by Friday:** given a growing workload on the sample schema, name the actual bottleneck,
choose vertical scaling / replicas / partitioning / sharding with a written defence, and write
the failure review for a replica-lag incident.

**Why this comes last:** every earlier module assumed one database. Splitting it converts a
local problem into a distributed one — do it only after measuring what is full.

> **Dialect note.** PostgreSQL examples (`pg_stat_replication`, declarative partitioning,
> PgBouncer). MySQL uses binlog replication and `SHOW REPLICA STATUS`; SQL Server uses Always
> On. The trade-offs are the same; the commands are not.

---

## 1. Concepts (6 h)

### 1.1 Find the limit first

| Symptom | Limit | First move |
| --- | --- | --- |
| CPU pegged, plans fine | Query volume/complexity | Indexes, rewrite, materialize |
| High disk await | IOPS / cache misses | RAM, faster storage, better indexes |
| `too many connections` | Pool exhaustion, not DB capacity | Pooler, shorter transactions |
| Lock waits | Concurrency design | Week 4 |
| 2 TB table, 1 % touched | No pruning | Partition by the predicate column |
| One node write-saturated | Write throughput | Shard, batch, or change store |

**Vertical** scaling (bigger machine) is the first answer: no code change, no new failure
modes, but a hardware and price ceiling. **Horizontal** scaling raises the ceiling and adds
routing, resharding, cross-node joins and partial failures. A well-indexed single PostgreSQL
node handles surprising traffic — know that number before arguing for a cluster.

### 1.2 Replication and lag

```text
                     writes
                       |
              +-----------------+
              |  Leader (WAL)   |
              +--+-----------+--+
        sync  |             |  async
       +------v----+   +----v--------+
       | Replica A |   | Replica B   |
       | ack before|   | ack after   |
       | commit    |   | local commit|
       +-----------+   +-------------+
```

| Mode | Commit waits for | Gain | Cost |
| --- | --- | --- | --- |
| Synchronous | Replica flushed WAL | No acked commit lost | Latency of slowest replica |
| Asynchronous | Local WAL only | Low latency, high throughput | Failover loses recent commits; stale reads |
| Semi-synchronous | One of N replicas | Middle ground (MySQL) | Needs careful failover rules |

```sql
SELECT client_addr, state, sent_lsn, replay_lsn,
       pg_wal_lsn_diff(sent_lsn, replay_lsn) AS replay_lag_bytes
FROM pg_stat_replication;
```

Watch **replay lag**, not just network lag: a long query on the replica can block replay, and
an unconsumed replication slot pins WAL until the leader's disk fills — the classic "why is the
primary out of space?" incident. MySQL reports `Seconds_Behind_Source`.

### 1.3 Read replicas and read-your-writes

Replicas scale **reads, not writes**; each adds lag and another thing to monitor.

| Technique | How | Cost |
| --- | --- | --- |
| Leader read for 30 s after write | Sticky session flag | Leader takes more reads |
| LSN/version token | Client sends write LSN; replica waits for replay | Extra round trip |
| Sticky replica routing | Same user → same replica for a window | Uneven load; failover breaks affinity |

Choose per **feature**: the `events` feed may be seconds stale, a profile edit must be
read-your-writes, order status after checkout is a strong read. Related guarantees:
**monotonic reads** (never go backwards) and **monotonic writes** (a client's writes serialize)
also require routing discipline, not a vague "eventual consistency."

### 1.4 Partitioning vs sharding

| | Partitioning | Sharding |
| --- | --- | --- |
| Scope | One instance; logical table split into parts | Many instances |
| Routing | Planner automatic | Application/router chooses |
| Transactions/joins | Still local | Cross-shard = 2PC, saga, or no join |
| Cost | Low | Rebalancing, failover, schema rollout per shard |

```sql
CREATE TABLE events (
  user_id BIGINT NOT NULL, event_at TIMESTAMPTZ NOT NULL, kind TEXT NOT NULL
) PARTITION BY RANGE (event_at);
CREATE TABLE events_2026_11 PARTITION OF events
  FOR VALUES FROM ('2026-11-01') TO ('2026-12-01');
CREATE TABLE events_2026_12 PARTITION OF events
  FOR VALUES FROM ('2026-12-01') TO ('2027-01-01');

ALTER TABLE events DETACH PARTITION events_2026_11;   -- retention: metadata, not DELETE
DROP TABLE events_2026_11;
```

Confirm pruning with `EXPLAIN`: a `WHERE event_at >= now() - interval '7 days'` query should
touch only recent partitions. If it scans all of them, the predicate is not sargable.

### 1.5 Shard keys, hotspots, consistent hashing

```text
shard = hash(user_id) % N   -> even, single-shard user queries
shard = tenant_id % N       -> isolation, but a giant tenant = giant shard
shard = time bucket         -> easy retention, but hot day = hot shard
```

Ask of any key: (1) does the dominant query hit one shard? (2) is distribution even under
real traffic? (3) what happens when we re-shard? With **consistent hashing**, nodes and keys
sit on a ring; adding a node moves only one arc. In practice use 1,024 **virtual buckets**
mapped to physical shards: rebalancing moves buckets, and migration is dual write → backfill →
reconcile → cut over → retire the old owner. Fixed `% N` remaps nearly everything when N
changes. Hotspots survive hashing: a user writing 3,000 events/s still lands on one shard —
salt the key, batch, limit, or move that workload to a stream. Co-locate `orders` and
`order_items` under the same user-derived key; embed small reference data instead of joining
across shards.

### 1.6 CAP, precisely

> During a **network partition** you choose between **linearizable consistency** and
> **availability** (every non-failing node answers, though not necessarily with the newest
> value). Partitioning is not optional, so "pick 2 of 3" is the wrong frame. **PACELC** adds
> the normal case: **Else**, trade **L**atency against **C**onsistency.

| Feature | Choice | Why |
| --- | --- | --- |
| Payments ledger | CP — refuse writes | Wrong money beats downtime |
| Order reservation | CP for reservation, AP for display | Sell correctly, show approximately |
| `events` view count | AP | A two-second-old count is invisible |
| Unique username | CP / linearizable | Two successes for one name is a bug |

**Linearizability** means once a write completes, every later read sees it, with real-time
ordering. **Eventual consistency** only promises convergence after updates stop — hence a
unique constraint on one leader is easy and a unique username on a leaderless store is hard.

### 1.7 Quorum

```text
N=3: R+W>N guarantees every read overlaps a node that saw the write
R=2,W=2  balanced, tolerates 1 failure
R=1,W=3  fast reads, slow/fragile writes
R=3,W=1  fast writes, slow reads, durability risk
```

Quorum needs well-behaved nodes: last-write-wins with clock skew can still discard data, so
real systems use versions or vector clocks. Sloppy quorums and hinted handoff buy availability
at the cost of a weaker guarantee. Prefer a consensus-backed leader when correctness matters.

### 1.8 Leader election and split brain

Two leaders accepting writes diverge. Prevention: majority quorum (> N/2) so a minority cannot
elect; leases with **fencing tokens** so storage rejects an old leader's stalled writes; or
STONITH/watchdog to power off the old leader before promotion. Write the failover sequence
down, including in-flight clients and what happens when the old leader returns.

### 1.9 Distributed SQL / NewSQL

Spanner, CockroachDB and YugabyteDB provide SQL, serializable transactions, automatic
sharding and consensus replication.

| Gain | Cost |
| --- | --- |
| Cross-shard correctness without hand-rolled 2PC | Quorum round trips; cross-region latency is physical |
| Automatic rebalance/failover | Operational complexity; hot ranges still exist |

Use them when cross-shard correctness is real and the team can operate them — not to fix a
problem a single primary plus replicas would solve.

### 1.10 Pooling and caching

Each PostgreSQL connection is a process; hundreds cost memory and context switches.

```bash
psql -c "SELECT state, count(*) FROM pg_stat_activity GROUP BY state ORDER BY 2 DESC;"
psql -c "SELECT pid, now()-xact_start AS age, LEFT(query,80) FROM pg_stat_activity
         WHERE state='idle in transaction' ORDER BY age DESC;"
```

PgBouncer in **transaction pooling** shares backends but breaks session state (prepared
statements, `SET`, session advisory locks); use session pooling if you depend on those. Size
from measurement: 50 connections × 20 queries/s ≈ 1,000 qps; adding clients mostly adds
queueing. Set `statement_timeout`, `idle_in_transaction_session_timeout`, and a bounded
acquisition timeout.

| Cache failure | Fix |
| --- | --- |
| 10,000 requests miss one expired key | Single-flight / request coalescing |
| Cohort expires together | TTL jitter (300 s ± 30 s) |
| Stale after write | Write-through or invalidate via outbox in the same transaction |
| Cache down | Fail open to DB with bounded concurrency |
| Hot key never expires | Versioning + maximum TTL |

Cache-aside is fine for `products`; be careful caching `orders.status`, where a stale read is
a support ticket.

### 1.11 Failure drills

| Drill | Observe |
| --- | --- |
| Kill the leader | Election time, lost acks if async, client reconnects |
| Pause replication 5 min | Lag grows, WAL accumulates, stale reads |
| Fill the pool | Latency rises before errors; who times out first? |
| Partition two zones | CP side refuses writes; AP side diverges |
| Expire the hottest key | Stampede without coalescing |
| Add a shard with fixed `% N` | Nearly every key moves |

---

## 2. Lab — scale, then break (3 h)

**Spec:** sample schema, 5M `events`, 100k `orders`; 5,000 event writes/s, p99 reads < 100 ms.

```bash
pgbench -i -s 50 dbname=kg
pgbench -c 20 -j 4 -T 60 dbname=kg > bench-baseline.txt
psql -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM events
         WHERE user_id=42 AND event_at > now() - interval '7 days'
         ORDER BY event_at DESC LIMIT 50;"
```

Record TPS, p99 and plan; partition by month, re-run, prove pruning; drop the useful index and
feel the cost. In `scale-plan.md`, compare shard keys (`user_id`, `tenant_id`, time), choose
one with three reasons, set virtual bucket count and replication mode per shard, and write the
reshard sequence. Finally write a one-page incident review: a replica 4 s behind after a batch
job, stale `orders.status`, failover would lose 4 s of writes — detection, root cause, impact,
mitigation (leader-reads, throttle batch), prevention (1 s lag alert, slot monitoring, replica
load test).

---

## 3. Break it on purpose (1.5 h)

| Break | Symptom |
| --- | --- |
| All reads to an async replica | Stale order status right after checkout |
| Shard by `country` | Giant shard, hot spots |
| Fixed `hash(user_id) % N` | Adding a shard remaps everything |
| 1,000 direct clients | `too many connections`, latency cliff |
| Session state in transaction pooling | `SET`/prepared statements vanish randomly |
| Expire all cache keys together | Thundering herd; DB CPU spike |
| AP for payments | Divergent balances after partition |
| Ignore replication slots | Leader disk fills with WAL |

---

## 4. Deliver

- [ ] Baseline and post-partition `pgbench` numbers with explanation
- [ ] `EXPLAIN ANALYZE` proving pruning on `events`
- [ ] Scale plan: bottleneck, vertical/horizontal decision, shard key, replication mode
- [ ] Consistency table: feature → promise → mechanism
- [ ] Consistent-hashing sketch with reshard sequence
- [ ] Pool sizing calculation from measured rate and latency
- [ ] Cache invalidation design with stampede protection
- [ ] Replica-lag incident review and three failure-drill results

## 5. Self-check

1. Name four checks before proposing a sharded design.
2. Replication lag vs replication-slot WAL retention?
3. Three ways to get read-your-writes, and their costs?
4. When does partitioning help, and why is it not sharding?
5. Why does `hash(user_id) % N` break when N changes?
6. State CAP precisely. What does PACELC add when there is no partition?
7. With N=5, pick R and W with `R+W>N`; justify latency and durability.
8. Why do you need fencing tokens with leader leases?
9. What does distributed SQL give you, and what does it charge?
10. Why does transaction pooling break session state?

---

## 6. Interview answer pattern

> "Decision: stay on one indexed primary until the bottleneck is measured; add read replicas
> for reads and partition `events` by time. If writes are the limit, shard by hash of `user_id`
> with virtual buckets so `orders` and `order_items` stay co-located. Guarantee: reservations
> are linearizable on the leader; the feed is eventual with read-your-writes for 30 s. Failure
> mode: async replication loses acked commits and replicas lag — alert on replay lag, monitor
> slots, route strong reads to the leader; a partition forces a CP/AP choice per feature, never
> globally. Assumption: no tenant dominates the hash, verified with production-shaped load."

Name the bottleneck, the promise, the partition-time behaviour, and the assumption — in that
order. That is the senior-level answer.
