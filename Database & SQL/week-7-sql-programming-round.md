---
title: "Week 7 — SQL Programming Round"
track: "database"
week: 7
order: 8
type: "module"
hours: 8
summary: "SQL coding interview problems by pattern: top-N per group, running totals, deduplication, gaps and islands, funnels, pivots, recursive CTEs, set operations, percentiles, and cohorts — with correctness and performance notes."
tags: ["interview", "programming-round", "sql", "coding", "window-functions", "cte", "patterns"]
---

# Week 7 — SQL Programming Round

**Goal by Friday:** you can take an unseen SQL prompt, identify its pattern in under a minute,
say the grain out loud, write the smallest correct query, and then name the index and the
failure mode before the interviewer asks. This module is practiced under time pressure, not
browsed: 20 minutes per problem, then compare your answer with the one below.

The programming round is different from the design round. Nobody asks you to shard a table;
they hand you a schema and a question and watch how you handle ties, NULLs, row counts and
window frames. Strong candidates are not the ones who memorise the most syntax — they are
the ones who state assumptions, test their own query against edge cases, and notice when a
join has quietly doubled a sum.

> **Dialect note.** Solutions target **PostgreSQL 16+**. Where MySQL 8, SQL Server 2022+ or
> SQLite would change the answer — `QUALIFY`, `DISTINCT ON`, `FILTER`, `PERCENTILE_CONT`,
> `GENERATE_SERIES`, recursive limits — the module says so at the point where it matters.

---

## 1. How to run a SQL programming round

Follow the same six moves for every prompt. They are deliberately boring; that is the point.

1. **Restate the question in rows and grain.** What does one row of the result represent?
   "One row per user" and "one row per order" need different queries even when the question
   sounds identical. Nothing gets typed until you can answer this.
2. **say the grain out loud before you write a single JOIN** — the interviewer is grading this
   step as much as the SQL. Then state whether the result is **one row per group or one row
   per event**, and whether it is allowed to be empty for groups with no activity.
3. **Clarify NULL and tie handling out loud.** "Should a NULL country be its own bucket or
   'unknown'?" "If two orders tie for third place, do we return both or exactly three rows?"
   These are not pedantic questions; each has a different correct query (`RANK` vs
   `ROW_NUMBER`, `LEFT JOIN` vs inner join, `COALESCE` vs bare `GROUP BY`).
4. **Write the smallest correct query first.** One CTE at a time, each with a one-line
   comment naming its grain. Run it on three rows you can check by hand. Correctness is a
   prerequisite for performance; a fast wrong query is a failed round.
5. **Then discuss performance and index assumptions.** Say what is scanned, where the sort
   appears, which composite index would remove it, and what that index costs on writes.
   "I would check with `EXPLAIN (ANALYZE, BUFFERS)` before adding it" is always a good close.
6. **Close with the expected row count.** "This returns at most one row per user, so five
   rows on the seed data." If your query returns more than you predicted, the grain is wrong.

A workable time-box: 2–3 minutes clarifying, 8–12 minutes writing and testing, 2–3 minutes
on performance and dialect notes. If you are stuck, go back to step 1 — almost every stuck
moment is an unclear grain.

### Pattern-selection table: "when you see X → think Y"

| When you see… | Think… | The deciding question |
| --- | --- | --- |
| Top-N per group | `ROW_NUMBER()` / `RANK()` over `PARTITION BY` | Exactly N rows, or all rows tied at rank N? |
| Running total / moving average | `SUM OVER` / `AVG OVER` with an explicit frame | `ROWS` (physical rows) or `RANGE` (peer values)? |
| Dedupe, keep latest | `ROW_NUMBER() PARTITION BY key ORDER BY ts DESC` (=1) | What breaks the tie when timestamps match? |
| Consecutive days / sessions | Gaps and islands (`date - rn`, or `lag` + cumulative flag) | Is a gap defined by calendar days or elapsed time? |
| Conversion funnel | Conditional aggregation (`FILTER`, `CASE`) over per-user steps | Is the denominator all signups or only users who converted once? |
| Org chart / date series | Recursive CTE; `generate_series` for dense ranges | Is there a cycle guard and a depth limit? |
| "Records in A not in B" | `NOT EXISTS` with NULL-safe comparison | Can the compared column be NULL? Then never `NOT IN`. |
| Median / p90 | `PERCENTILE_CONT` / `PERCENTILE_DISC` | Interpolated value or an actual row value? |
| Retention by signup week | Cohort self-join / grouped activity with month index | Is the denominator the whole cohort or only survivors? |
| Pivot rows to columns | Conditional aggregation or `crosstab` | Are the column values known at write time? |
| Set difference across periods | `EXCEPT` / `EXCEPT ALL`, or one-scan `FILTER` | Does deduplication change the answer? |
| Second / Nth value | `DENSE_RANK` / `RANK` vs `LIMIT ... OFFSET` | Nth row or Nth *distinct* value? |

---

## 2. The shared sample schema

These are the five tables used throughout the track. Run this once so every problem below is
executable; the Week 1 seed rows (users 1–5, orders 10–14, products 1–2, three events) are
assumed, including user 5's NULL country and the deliberate `orders.total` vs item-sum
mismatch.

```sql
CREATE TABLE users (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  email text NOT NULL UNIQUE,
  country text,
  created_at timestamptz NOT NULL DEFAULT now(),
  status text NOT NULL CHECK (status IN ('active','suspended','deleted'))
);
CREATE TABLE products (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name text NOT NULL, category text NOT NULL,
  price numeric(12,2) NOT NULL CHECK (price >= 0)
);
CREATE TABLE orders (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  user_id bigint NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
  total numeric(12,2) NOT NULL CHECK (total >= 0),
  status text NOT NULL CHECK (status IN ('pending','paid','cancelled')),
  order_date date NOT NULL DEFAULT CURRENT_DATE
);
CREATE TABLE order_items (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  order_id bigint NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
  product_id bigint NOT NULL REFERENCES products(id) ON DELETE RESTRICT,
  quantity integer NOT NULL CHECK (quantity > 0),
  unit_price numeric(12,2) NOT NULL CHECK (unit_price >= 0)
);
CREATE TABLE events (
  user_id bigint NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  event_at timestamptz NOT NULL DEFAULT now(), kind text NOT NULL
);
```

One optional extension table is needed for the hierarchy problem (Problem 9). It is the same
table Week 2 uses:

```sql
CREATE TABLE user_managers (
  user_id    bigint PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,
  manager_id bigint REFERENCES users(id) ON DELETE SET NULL
);
INSERT INTO user_managers (user_id, manager_id) VALUES
  (1,NULL), (2,1), (3,1), (4,2), (5,2);
CREATE INDEX idx_managers_manager ON user_managers (manager_id);
```

To follow along and measure the correlated-subquery escalation in Problem 11:

```bash
psql -d shop -f week-1-seed.sql
psql -d shop -c "CREATE INDEX idx_orders_user ON orders (user_id);"
psql -d shop -c "ANALYZE users; ANALYZE orders; ANALYZE events;"
```

---

## 3. Top-N per group (Problems 1–2)

### Problem 1 — Top three orders per user by total, including ties

**Question.** "For each user, return their three largest orders by `total`. If two orders tie
at the cut-off, show both." You may assume ties on `total` are common in this dataset.

**Grain.** One row per qualifying **order**, at most three per user (but possibly more when
ties are included).

**Say this out loud.** "I will rank orders inside each user partition. There are two readings
of 'three': exactly three rows, which is `ROW_NUMBER` with a unique tie-break, or every order
tied at the third position, which is `RANK`. The question says show ties, so I use `RANK`.
For an exactly-three report I would add `id` to the sort and keep `ROW_NUMBER`."

```sql
WITH ranked AS (
  SELECT o.id AS order_id, o.user_id, o.order_date, o.total,
         row_number() OVER (PARTITION BY o.user_id
                            ORDER BY o.total DESC, o.id) AS rn,
         rank()       OVER (PARTITION BY o.user_id
                            ORDER BY o.total DESC)      AS rnk
  FROM orders o
)
SELECT user_id, order_id, order_date, total, rnk
FROM ranked
WHERE rnk <= 3                 -- change to rn <= 3 for exactly three rows per user
ORDER BY user_id, rnk, order_id;
```

`dense_rank()` would give a third meaning: with totals 100, 100, 80, 70, `RANK` at the cut-off
is 1, 1, 3 (70 is included), while `DENSE_RANK` is 1, 1, 2, 3 (80 is included too). Pick
explicitly; never let the engine pick for you.

| Function | Ties at 100, 100, 80, 70 | Rows when you filter `<= 2` |
| --- | --- | --- |
| `row_number()` with `ORDER BY total DESC, id` | 1, 2, 3, 4 | 2 |
| `rank()` | 1, 1, 3, 4 | 2 |
| `dense_rank()` | 1, 1, 2, 3 | 3 |

**Trap.** The classic wrong answer is `ORDER BY total DESC LIMIT 3` — that is global top 3, not
per group. The second trap is trying `WHERE row_number() ... <= 3` in the same `SELECT`:
window functions are evaluated after `WHERE`, so you must wrap them in a CTE or subquery.
Third trap: `ROW_NUMBER` with no unique tie-break makes the chosen row nondeterministic.

**Cost / performance.** One scan of `orders` plus a sort per partition; no index can remove
the ranking sort entirely, but `(user_id, total DESC, id)` lets the planner read partitions in
order and often avoid a separate sort. At hundreds of millions of rows, wide partitions spill
to disk — cap the candidate set with a date filter before ranking if the question allows it.

**Interviewer follow-up.** "Now do it without a window function." Answer: a correlated
`WHERE o.total <= (SELECT ...)` is possible but slow; keep the window and explain why.

### Problem 2 — Each user's second-highest *distinct* total

**Question.** "Return every user's second-highest distinct order total; NULL if they have fewer
than two distinct totals. Also say how you would fetch the globally second-highest order."

**Grain.** One row per user, with a nullable numeric column.

**Say this out loud.** "Distinct is the operative word: I need `DENSE_RANK`, not the second
row. If a user's two biggest orders are both 120, their second-highest *distinct* total is
whatever comes next, not 120. I will aggregate the ranked rows back to one row per user."

```sql
WITH ranked AS (
  SELECT o.user_id, o.total,
         dense_rank() OVER (PARTITION BY o.user_id ORDER BY o.total DESC) AS dr
  FROM orders o
)
SELECT user_id,
       max(total) FILTER (WHERE dr = 2) AS second_highest_total
FROM ranked
GROUP BY user_id
ORDER BY user_id;

-- Global 2nd ROW (wrong for "2nd distinct value" when the top value is tied):
SELECT total FROM orders ORDER BY total DESC LIMIT 1 OFFSET 1;
-- Global 2nd DISTINCT value:
SELECT DISTINCT total FROM orders ORDER BY total DESC LIMIT 1 OFFSET 1;
```

All rows with `dr = 2` share the same `total`, so `max()` is just a deterministic way to
collapse them to one value.

**Trap.** `LIMIT 1 OFFSET 1` returns the second *row*, which equals the highest value when the
top is duplicated. `GROUP BY user_id` plus `ORDER BY total DESC LIMIT 1 OFFSET 1` is not legal
per-group logic at all. And `FILTER` is PostgreSQL/SQLite 3.30+ — MySQL and SQL Server use
`MAX(CASE WHEN dr = 2 THEN total END)`.

**Cost / performance.** Same partition sort as Problem 1, plus a hash aggregate over the
ranked rows. An index on `(user_id, total DESC)` helps feed the window; nothing avoids reading
all orders because the second-highest needs the full distribution.

**Interviewer follow-up.** "Why not a correlated subquery per user?" Because it is one index
probe per user and re-reads the same order rows; the window scans once. See Problem 11 for a
measured comparison of the same mistake.

---

## 4. Running totals and frames (Problem 3)

### Problem 3 — Daily revenue, running total, and 7-day moving average

**Question.** "Show paid revenue per day, a cumulative running total, and a trailing 7-day
moving average. Ignore cancelled and pending orders."

**Grain.** One row per day **that has at least one paid order**. To include empty days, see
Problem 10.

**Say this out loud.** "I filter to paid orders before aggregating so the denominator is real
revenue. I aggregate to one row per day *first*, otherwise joining `order_items` would fan out
and multiply `total` by the number of items. Then I use an explicit `ROWS` frame: 6 preceding
rows plus the current row is seven days only because the daily CTE has no gaps and no
duplicates."

```sql
WITH daily AS (
  SELECT order_date AS day, sum(total) AS revenue
  FROM orders
  WHERE status = 'paid'
  GROUP BY order_date
)
SELECT day, revenue,
       sum(revenue) OVER (ORDER BY day
             ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total,
       round(avg(revenue) OVER (ORDER BY day
             ROWS BETWEEN 6 PRECEDING AND CURRENT ROW), 2)     AS avg_7d
FROM daily
ORDER BY day;
```

**Trap.** `ROWS BETWEEN 7 PRECEDING AND CURRENT ROW` is an eight-row window — the most common
off-by-one in this pattern. The second trap is omitting the frame: the default is
`RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`, and if the ordered column had duplicate
values, `RANGE` would include *all* peers at the current value, jumping the running total.
Grouping to one row per day removes that risk here, which is another reason to aggregate first.

**Cost / performance.** One filtered scan of `orders` plus a sort by day. A B-tree on
`(order_date)` supports the range filter and the ordering; adding `total` as an `INCLUDE`
column can make it an index-only scan after `VACUUM`. A 7-row frame is cheap; an unbounded
frame over hundreds of millions of daily rows still needs a full ordered pass.

**Interviewer follow-up.** "What if a day has no orders?" Answer: left-join a `generate_series`
calendar (Problem 10) and `COALESCE(revenue, 0)` *before* the window, or use a `RANGE` frame with
an interval. With `ROWS`, missing days silently shift the average.

---

## 5. Deduplication (Problems 4–5)

### Problem 4 — Keep the latest event per user (and, alternatively, the earliest)

**Question.** "The `events` table has no primary key and can contain repeated rows. Return the
most recent event per user; then show how you would return the earliest instead."

**Grain.** One row per user with at least one event.

**Say this out loud.** "Deduping with `GROUP BY user_id` and `max(event_at)` loses `kind`,
unless I join back — and joining back on `event_at` fans out when two events share a timestamp.
I rank within each user instead. Because `events` has no natural unique key, I add `ctid` as a
last-resort physical tie-break and note that a real schema should have an identity column."

```sql
WITH ranked AS (
  SELECT e.user_id, e.event_at, e.kind,
         row_number() OVER (PARTITION BY e.user_id
                            ORDER BY e.event_at DESC, e.kind, e.ctid) AS rn
  FROM events e
)
SELECT user_id, event_at, kind
FROM ranked
WHERE rn = 1
ORDER BY user_id;
```

```sql
-- Earliest event: identical shape, sort direction flipped.
WITH ranked AS (
  SELECT e.user_id, e.event_at, e.kind,
         row_number() OVER (PARTITION BY e.user_id
                            ORDER BY e.event_at ASC, e.kind, e.ctid) AS rn
  FROM events e
)
SELECT user_id, event_at, kind
FROM ranked
WHERE rn = 1
ORDER BY user_id;
```

**Trap.** The `max(event_at)` + join-back answer duplicates rows on timestamp ties. A second
trap is ranking by `event_at DESC` alone and assuming determinism — with no tie-break, which
of two identical timestamps wins is unspecified and can change between runs.

**Cost / performance.** Full scan of `events` plus a partition sort. An index on
`(user_id, event_at DESC)` lets the planner walk each partition in order and stop early in some
plans; on hundreds of millions of events, dedupe at ingest (upsert into a "latest state"
table) rather than in every report.

**Interviewer follow-up.** "What if you need the latest event *of each kind* per user?" Answer:
add `e.kind` to `PARTITION BY`.

### Problem 5 — The same dedupe with `DISTINCT ON`

**Question.** "Rewrite the latest-event query using PostgreSQL's `DISTINCT ON`, and explain why
it is not portable."

**Grain.** One row per user, identical to Problem 4.

**Say this out loud.** "`DISTINCT ON (user_id)` keeps the first row of each group *as defined by
the ORDER BY*. So the sort must start with the `DISTINCT ON` key, then put the newest event
first. It is shorter than `ROW_NUMBER`, but it is PostgreSQL-only and the ordering rule is a
frequent source of bugs."

```sql
SELECT DISTINCT ON (e.user_id) e.user_id, e.event_at, e.kind
FROM events e
ORDER BY e.user_id, e.event_at DESC, e.kind, e.ctid;
```

**Trap.** `ORDER BY e.event_at DESC, e.user_id` fails with "DISTINCT ON expressions must match
initial ORDER BY expressions" — the partition key must lead the sort. Also, changing the
final `ORDER BY` to please a presentation requirement changes *which row survives*; wrap the
query in a subquery if you need a different display order.

**Cost / performance.** Typically the same sort as `ROW_NUMBER`, sometimes slightly cheaper
because the top row per group can be emitted early. The same `(user_id, event_at DESC)` index
applies. MySQL and SQL Server have no `DISTINCT ON`: use `ROW_NUMBER` in a subquery.

**Interviewer follow-up.** "When would you prefer `ROW_NUMBER` anyway?" Answer: when you need
the rank values themselves (e.g. keep top two), when the display sort differs, or when the
query must run on more than one engine.

---

## 6. Gaps and islands (Problem 6)

### Problem 6 — Longest streak of consecutive active days per user

**Question.** "An 'active day' is a calendar day with at least one event of any kind. Find each
user's longest streak of consecutive active days, with its start and end date."

**Grain.** One row per user who has at least one event.

**Say this out loud.** "I collapse events to distinct `(user, day)` rows first — otherwise
multiple events on one day create phantom gaps. Then I number the days per user and subtract a
day-count from the date: consecutive dates produce a constant `island_key`. Finally I take the
longest run per user. I will cast `event_at` with an explicit time zone so the day boundary
does not depend on the session's `TimeZone`."

```sql
WITH active_days AS (
  SELECT DISTINCT e.user_id, (e.event_at AT TIME ZONE 'UTC')::date AS day
  FROM events e
),
numbered AS (
  SELECT user_id, day,
         row_number() OVER (PARTITION BY user_id ORDER BY day) AS rn
  FROM active_days
),
islands AS (
  SELECT user_id, day,
         (day - (rn * INTERVAL '1 day'))::date AS island_key
  FROM numbered
),
runs AS (
  SELECT user_id, island_key,
         min(day) AS start_day, max(day) AS end_day, count(*) AS streak_days
  FROM islands
  GROUP BY user_id, island_key
)
SELECT DISTINCT ON (user_id)
       user_id, start_day, end_day, streak_days
FROM runs
ORDER BY user_id, streak_days DESC, start_day;
```

Using `(rn - 1)` instead of `rn` in the island key is harmless — it shifts every key by the
same constant. What matters is that the subtracted sequence increases by exactly one per
distinct day.

**Trap.** Skipping the `DISTINCT` step turns three events on Monday into three numbered rows,
so Monday appears 'consecutive' with itself and the streak length is inflated. Another trap:
`count(*)` over raw events rather than over deduplicated days. A third: relying on the server's
default time zone for `event_at::date`, which moves the day boundary for global products.

**Cost / performance.** A distinct + sort over `events`, then a small aggregate. An index on
`(user_id, event_at)` supplies the first ordering. At hundreds of millions of events the
distinct set `(user, day)` is the real cost driver; maintain a daily active-user table instead
of recomputing streaks from raw events.

**Interviewer follow-up.** "How would you allow a one-day grace gap?" Answer: after deduping,
compare `day` to `lag(day)` and start a new island only when the difference exceeds two days.

---

## 7. Funnels (Problem 7)

### Problem 7 — Signup → first order → second order conversion by country

**Question.** "For each country, report signups, how many placed a first order, how many placed
a second, and the two conversion rates. Users with status 'deleted' are excluded. NULL country
should be reported as 'unknown'."

**Grain.** One row per country bucket.

**Say this out loud.** "The denominator is **all** non-deleted signups, including users who
never ordered, so the user table drives the query and orders arrive through a `LEFT JOIN`. I
rank each user's orders to identify order #1 and #2, collapse to one row per user, then count
with `FILTER`. I guard the second rate with `NULLIF` so countries with no first orders do not
divide by zero."

```sql
WITH signups AS (
  SELECT id, coalesce(country, 'unknown') AS country
  FROM users
  WHERE status <> 'deleted'
),
orders_ranked AS (
  SELECT o.user_id, o.order_date,
         row_number() OVER (PARTITION BY o.user_id
                            ORDER BY o.order_date, o.id) AS ord
  FROM orders o
),
per_user AS (
  SELECT user_id,
         min(order_date) FILTER (WHERE ord = 1) AS first_order_date,
         min(order_date) FILTER (WHERE ord = 2) AS second_order_date
  FROM orders_ranked
  GROUP BY user_id
)
SELECT s.country,
       count(*)                                AS signups,
       count(p.first_order_date)               AS first_orders,
       count(p.second_order_date)              AS second_orders,
       round(count(p.first_order_date)::numeric / count(*), 3) AS signup_to_first,
       round(count(p.second_order_date)::numeric
             / nullif(count(p.first_order_date), 0), 3)        AS first_to_second
FROM signups s
LEFT JOIN per_user p ON p.user_id = s.id
GROUP BY s.country
ORDER BY s.country;
```

**Trap.** Starting from `orders` with an inner join drops every user who never ordered and
inflates conversion toward 100 %. Joining `order_items` to compute anything here fans out and
duplicates order rows. A subtler trap: counting `ord <= 2` as "second order" counts first
orders too — you need `ord = 2`.

**Cost / performance.** Scans `users` and `orders` once each, plus a partition sort and two
hash aggregates. `(user_id, order_date, id)` on `orders` feeds the ranking. MySQL/SQL Server
must replace `FILTER` with `MIN(CASE WHEN ord = 1 THEN order_date END)`.

**Interviewer follow-up.** "What if 'first order' means first *paid* order?" Answer: add
`WHERE status = 'paid'` inside `orders_ranked`; keep the denominator unchanged.

---

## 8. Conditional aggregation and pivots (Problem 8)

### Problem 8 — Orders by status as columns per month

**Question.** "Produce a monthly report with paid, pending and cancelled order counts as
separate columns, plus paid revenue. Show months that exist in `orders` only."

**Grain.** One row per calendar month.

**Say this out loud.** "This is a pivot, but I do not need the `PIVOT` operator or self-joins.
I aggregate with a predicate inside each aggregate so one scan produces all columns. For
counts I use `count(*) FILTER`; for sums I `COALESCE` to zero because an empty `SUM` is NULL."

```sql
SELECT date_trunc('month', o.order_date)::date AS month,
       count(*) FILTER (WHERE o.status = 'paid')              AS paid_orders,
       count(*) FILTER (WHERE o.status = 'pending')           AS pending_orders,
       count(*) FILTER (WHERE o.status = 'cancelled')         AS cancelled_orders,
       coalesce(sum(o.total) FILTER (WHERE o.status = 'paid'), 0) AS paid_revenue
FROM orders o
GROUP BY 1
ORDER BY 1;
```

**Trap.** Filtering `WHERE status = 'paid'` before `GROUP BY` makes the other three columns
meaningless. With the `CASE` spelling, `AVG(CASE WHEN ... THEN total ELSE 0 END)` is wrong —
the zeros drag the average down; the `ELSE` must be `NULL`. Also, `GROUP BY 1` is PostgreSQL
shorthand; use the full expression in engines that disallow ordinals.

**Cost / performance.** Single scan plus a hash or group aggregate; no window sort. If the
report always covers a date window, an index on `order_date` turns a full scan into a range
scan. A `crosstab` pivot needs the `tablefunc` extension and a fixed column list; conditional
aggregation is easier to read and to extend.

**Interviewer follow-up.** "Show months with zero orders too." Answer: cross-join the month
series from Problem 10 and `LEFT JOIN` this aggregate, then `COALESCE` the counts.

---

## 9. Recursive CTEs and generated series (Problems 9–10)

### Problem 9 — Org chart path from `manager_id`

**Question.** "Using `user_managers`, list each person with their depth under the root and a
text path such as `1 > 2 > 4`. The data may contain a cycle."

**Grain.** One row per reachable node per path; with a cycle guard, one row per simple path.

**Say this out loud.** "A recursive CTE needs an anchor, `UNION ALL`, and a recursive term that
joins children back to the current row. I carry an array path for display, check that a child
is not already in it, and cap depth. I use `UNION ALL`, not `UNION`: `UNION` would deduplicate
and hide the cycle instead of stopping it."

```sql
WITH RECURSIVE tree AS (
  SELECT m.user_id, m.manager_id, 1 AS depth,
         ARRAY[m.user_id] AS path
  FROM user_managers m
  WHERE m.manager_id IS NULL                       -- anchor: roots
  UNION ALL
  SELECT c.user_id, c.manager_id, t.depth + 1,
         t.path || c.user_id
  FROM tree t
  JOIN user_managers c ON c.manager_id = t.user_id
  WHERE t.depth < 20
    AND NOT (c.user_id = ANY(t.path))              -- cycle guard
)
SELECT depth, user_id, manager_id,
       array_to_string(path, ' > ') AS path_text
FROM tree
ORDER BY path;
```

**Trap.** A missing depth guard on cyclic data runs until the server runs out of memory or
hits a limit. Forgetting the `ANY(path)` check leaves the same row reachable forever. Defining
the root as "any user not in `user_managers`" rather than `manager_id IS NULL` silently drops
people whose manager row is missing.

**Cost / performance.** One indexed lookup per level; the index on `manager_id` is essential —
without it every level does a sequential scan of the table. PostgreSQL 14+ also offers
`CYCLE user_id SET is_cycle USING cycle_path`. SQL Server defaults to 100 levels
(`OPTION (MAXRECURSION 0)` disables it); MySQL defaults to `cte_max_recursion_depth = 1000`;
SQLite relies entirely on your guard.

**Interviewer follow-up.** "Why not store the whole path as a materialised column?" Answer: a
closure table is faster to query for ancestors/descendants but costs `O(depth)` writes per
insert and is harder to keep correct across re-parenting.

### Problem 10 — Generate a dense date series and fill missing days

**Question.** "Produce one row for every day from 1 January to 31 March 2026, with paid revenue
on each day (zero when there are no orders)."

**Grain.** One row per calendar day, including days with no orders.

**Say this out loud.** "This is the 'dense axis' pattern: generate the dates first, aggregate
the facts to one row per date, then left-join. Generating a series is cleaner than filtering to
days that happen to exist in `orders`, and it makes a following running total honest because
`ROWS` then means actual calendar days."

```sql
WITH bounds AS (
  SELECT DATE '2026-01-01' AS d0, DATE '2026-03-31' AS d1
),
calendar AS (
  SELECT gs::date AS day
  FROM bounds b
  CROSS JOIN LATERAL generate_series(b.d0::timestamp,
                                     b.d1::timestamp,
                                     INTERVAL '1 day') AS gs
),
daily AS (
  SELECT o.order_date AS day, sum(o.total) AS revenue
  FROM orders o
  WHERE o.status = 'paid' AND o.order_date BETWEEN DATE '2026-01-01' AND DATE '2026-03-31'
  GROUP BY o.order_date
)
SELECT c.day, coalesce(d.revenue, 0) AS revenue,
       sum(coalesce(d.revenue, 0)) OVER (ORDER BY c.day
             ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total
FROM calendar c
LEFT JOIN daily d ON d.day = c.day
ORDER BY c.day;
```

```sql
-- Same series without generate_series (portable recursive spelling).
WITH RECURSIVE days AS (
  SELECT TIMESTAMP '2026-01-01 00:00:00' AS d
  UNION ALL
  SELECT d + INTERVAL '1 day'
  FROM days
  WHERE d < TIMESTAMP '2026-03-31 00:00:00'
)
SELECT d::date AS day FROM days;
```

**Trap.** `BETWEEN DATE '2026-01-01' AND DATE '2026-03-31'` is safe for a `date` column but
becomes an off-by-one for `timestamptz` (it excludes most of 31 March); use a half-open range
on timestamp columns. A second trap: putting `COALESCE(revenue, 0)` *inside* the `daily` CTE —
it is the calendar side that is missing days, so the default belongs after the join.

**Cost / performance.** The series is cheap (90 rows here). The join to `daily` is a hash or
merge join; a range index on `order_date` keeps the fact scan small. SQL Server 2022+ has
`GENERATE_SERIES`; SQL Server 2019 and earlier and MySQL 8 need a recursive CTE or a tally
table. Never generate millions of days without an explicit upper bound.

**Interviewer follow-up.** "How would you generate one row per user per day?" Answer:
`CROSS JOIN` the calendar with `users`, then left-join the daily facts — and say the row count
out loud before doing it.

---

## 10. Anti-joins and set operations (Problems 11–12)

### Problem 11 — Users with no orders: correlated subquery → set-based, with measurement

**Question.** "List every user who has never placed an order. Then explain why your first
answer would be slow on a large table and how you would prove the improvement."

**Grain.** One row per user with zero matching orders.

**Say this out loud.** "The safe spelling is `NOT EXISTS`: it is NULL-safe, stops at the first
match, and the planner turns it into an anti-join. I will write the slow correlated `COUNT`
version first because that is what candidates reach for, measure both, then keep the fast one.
`NOT IN` is tempting but breaks if the subquery column can be NULL."

```sql
-- SLOW: correlated count, one index probe (or one scan) per user.
SELECT u.id, u.email
FROM users u
WHERE (SELECT count(*) FROM orders o WHERE o.user_id = u.id) = 0;

-- FAST: NOT EXISTS maps to a hash anti-join / anti-join with a semi-join short-circuit.
SELECT u.id, u.email
FROM users u
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.user_id = u.id);

-- ALTERNATIVE when you also need NULL-extended columns:
SELECT u.id, u.email
FROM users u
LEFT JOIN orders o ON o.user_id = u.id
WHERE o.id IS NULL;
```

The NULL trap is worth demonstrating explicitly. `orders.user_id` is `NOT NULL`, so `NOT IN`
happens to work here — but `user_managers.manager_id` is nullable:

```sql
-- WRONG: any NULL in the subquery makes the whole predicate UNKNOWN -> zero rows.
SELECT id FROM users
WHERE id NOT IN (SELECT manager_id FROM user_managers);

-- CORRECT: EXISTS compares row by row and ignores NULL non-matches safely.
SELECT u.id FROM users u
WHERE NOT EXISTS (SELECT 1 FROM user_managers m WHERE m.manager_id = u.id);
```

**Measure it.** Run both under `EXPLAIN (ANALYZE, BUFFERS)` on the seeded database:

```bash
psql -d shop -c "EXPLAIN (ANALYZE, BUFFERS) SELECT u.id, u.email FROM users u WHERE (SELECT count(*) FROM orders o WHERE o.user_id = u.id) = 0;"
psql -d shop -c "EXPLAIN (ANALYZE, BUFFERS) SELECT u.id, u.email FROM users u WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.user_id = u.id);"
```

Illustrative excerpts (your numbers will differ; the shape will not):

```text
-- Correlated count: the inner scan repeats once per outer row (loops=5).
Nested Loop  (actual time=0.05..842.31 rows=4 loops=1)
  ->  Seq Scan on users u  (actual rows=5 loops=1)
  ->  Aggregate  (actual rows=1 loops=5)
        ->  Seq Scan on orders o  (actual rows=40000 loops=5)
              Filter: (user_id = u.id)
              Rows Removed by Filter: ~39995
Execution Time: 842.51 ms

-- NOT EXISTS after CREATE INDEX idx_orders_user ON orders (user_id):
Hash Anti Join  (actual time=0.12..6.40 rows=4 loops=1)
  ->  Seq Scan on users u  (actual rows=5 loops=1)
  ->  Seq Scan on orders o  (actual rows=40000 loops=1)
Execution Time: 6.62 ms
```

Watch `loops` on the inner node, not just `cost`: multiplying `actual rows × loops` reveals the
true work. `EXPLAIN ANALYZE` executes the query — for a write, wrap it in `BEGIN; ... ROLLBACK;`.

**Trap.** Beyond `NOT IN` with NULL, the frequent mistake is putting a predicate on the right
table into `WHERE` after a `LEFT JOIN`, which silently converts it to an inner join and makes
the `IS NULL` test useless. Another is `EXCEPT SELECT user_id FROM orders`, which deduplicates
(no problem here, but surprising when multiplicities matter).

**Cost / performance.** The correlated version is `O(U × index_probe)` — fine for five users,
catastrophic for ten million. `NOT EXISTS` is one pass over each input with a hash anti-join,
or a nested loop with an indexed inner probe. The index on `orders(user_id)` is the lever;
compare estimated vs actual rows before adding it.

**Interviewer follow-up.** "When would the correlated version be acceptable?" Answer: when the
outer set is tiny and a highly selective index exists on the inner key — and only after the
plan shows a handful of probes.

### Problem 12 — Churn by set operation: ordered in March but not February

**Question.** "Which users ordered in March 2026 but not in February 2026?"

**Grain.** One row per distinct user.

**Say this out loud.** "This is a set difference, so `EXCEPT` is the direct translation and it
dedupes for free. I will also show the single-scan conditional-aggregation version, because at
large scale two range scans plus a hash dedupe cost more than one scan with two `FILTER`
counts. Both use half-open date ranges."

```sql
SELECT user_id
FROM orders
WHERE order_date >= DATE '2026-03-01' AND order_date < DATE '2026-04-01'
EXCEPT
SELECT user_id
FROM orders
WHERE order_date >= DATE '2026-02-01' AND order_date < DATE '2026-03-01'
ORDER BY user_id;

-- One scan, same answer:
SELECT user_id
FROM orders
WHERE order_date >= DATE '2026-02-01' AND order_date < DATE '2026-04-01'
GROUP BY user_id
HAVING count(*) FILTER (WHERE order_date >= DATE '2026-03-01'
                         AND order_date < DATE '2026-04-01') > 0
   AND count(*) FILTER (WHERE order_date >= DATE '2026-02-01'
                         AND order_date < DATE '2026-03-01') = 0;
```

**Trap.** `EXCEPT` removes duplicates from both sides before comparing; use `EXCEPT ALL` only
if you want to keep multiplicity, and remember `EXCEPT ALL` can return a row for a user who
ordered twice in March and once in February. `BETWEEN` on a timestamp column misses the last
day's afternoon. Also, `NOT IN` here would inherit the NULL trap from Problem 11.

**Cost / performance.** Two indexed range scans plus a hash for `EXCEPT`, versus one range scan
plus a group aggregate. An index on `order_date` (or `(order_date, user_id)` for an index-only
scan) is the relevant lever.

**Interviewer follow-up.** "Now find users active in *both* months." Answer: `INTERSECT`, or
change the two `FILTER` predicates to `> 0`.

---

## 11. Percentiles (Problem 13)

### Problem 13 — Median paid order total per country

**Question.** "Report the median and 90th-percentile paid order total per country, treating
NULL country as its own 'unknown' bucket. Include the order count."

**Grain.** One row per country bucket.

**Say this out loud.** "Median is not `AVG`. I use an ordered-set aggregate: `PERCENTILE_CONT`
interpolates between values and works on numerics, while `PERCENTILE_DISC` returns an actual
row value. I join `users` many-to-one, so there is no fan-out, and I cast the result to
`numeric` because `round(double precision, int)` does not exist in PostgreSQL."

```sql
SELECT coalesce(u.country, 'unknown') AS country,
       count(*) AS paid_orders,
       round((percentile_cont(0.5) WITHIN GROUP (ORDER BY o.total))::numeric, 2)
         AS median_total,
       round((percentile_cont(0.9) WITHIN GROUP (ORDER BY o.total))::numeric, 2)
         AS p90_total,
       percentile_disc(0.5) WITHIN GROUP (ORDER BY o.total) AS median_actual_row
FROM orders o
JOIN users u ON u.id = o.user_id
WHERE o.status = 'paid'
GROUP BY coalesce(u.country, 'unknown')
ORDER BY country;
```

**Trap.** Returning `avg(total)` and calling it a median. Second trap: grouping by bare
`u.country` while selecting `coalesce(...)` — PostgreSQL requires the exact grouping
expression. Third: `percentile_cont` on an integer column returns interpolated doubles, so
`percentile_disc` is the right choice when the answer must be an existing value.

**Cost / performance.** An ordered-set aggregate sorts the values within each group; with few
groups and many rows it is a per-group sort that spills at scale. Since `country` lives on
`users`, a covering index cannot eliminate the sort — pre-aggregate by user or denormalise
country onto `orders` only if the workload justifies it. SQL Server spells this
`PERCENTILE_CONT(0.5) WITHIN GROUP (...) OVER ()` with `SELECT DISTINCT`; MySQL has no exact
percentile function; SQLite needs two `row_number()` ranks and an average.

**Interviewer follow-up.** "How would you compute p99 over a billion events?" Answer: approximate
with a t-digest / sketch or `approx_percentile` in an analytical engine, and say you trade exact
rank for bounded memory.

---

## 12. Cohort retention (Problem 14)

### Problem 14 — Users by signup month and their month-1 / month-3 activity

**Question.** "Group users by the month they signed up. For each cohort, report its size and
how many distinct users placed an order one month and three months after signup, with rates."

**Grain.** One row per signup-month cohort.

**Say this out loud.** "The cohort is fixed at signup, so the denominator includes users who
never ordered — that is what makes retention a rate rather than a survivor count. I compute a
month index from the order date minus the cohort month, count distinct users in indexes 1 and
3, and left-join those counts back to the cohort sizes so empty cohorts still appear."

```sql
WITH cohort AS (
  SELECT id AS user_id,
         date_trunc('month', created_at)::date AS cohort_month
  FROM users
),
activity AS (
  SELECT c.cohort_month, c.user_id,
         ((date_part('year', o.order_date) - date_part('year', c.cohort_month)) * 12
          + (date_part('month', o.order_date) - date_part('month', c.cohort_month)))::int
           AS month_index
  FROM cohort c
  JOIN orders o ON o.user_id = c.user_id
),
sizes AS (
  SELECT cohort_month, count(*) AS cohort_size
  FROM cohort
  GROUP BY cohort_month
),
active AS (
  SELECT cohort_month,
         count(DISTINCT user_id) FILTER (WHERE month_index = 1) AS m1_users,
         count(DISTINCT user_id) FILTER (WHERE month_index = 3) AS m3_users
  FROM activity
  GROUP BY cohort_month
)
SELECT s.cohort_month, s.cohort_size,
       coalesce(a.m1_users, 0) AS m1_users,
       coalesce(a.m3_users, 0) AS m3_users,
       round(coalesce(a.m1_users, 0)::numeric / s.cohort_size, 3) AS m1_retention,
       round(coalesce(a.m3_users, 0)::numeric / s.cohort_size, 3) AS m3_retention
FROM sizes s
LEFT JOIN active a USING (cohort_month)
ORDER BY s.cohort_month;
```

**Trap.** Defining the cohort by the user's *first order* answers a different question and
drops never-ordered users from the denominator. Computing `month_index` from month number alone
breaks across year boundaries — include the year difference. Using `count(*)` instead of
`count(DISTINCT user_id)` overcounts users with multiple orders in the same month.

**Cost / performance.** One scan of `users`, one of `orders`, a hash join and two aggregates.
An index on `orders(user_id)` helps the join; storing `cohort_month` on `users` avoids
recomputing `date_trunc`. At hundreds of millions of rows, pre-aggregate per user per month
first and build the cohort report from that much smaller table. MySQL uses `DATE_FORMAT` and
`TIMESTAMPDIFF`, SQL Server `DATEDIFF`, SQLite `strftime`.

**Interviewer follow-up.** "What is month 0?" Answer: the signup month itself; our `activity`
join only sees orders, so a user who orders in their signup month has `month_index = 0` and is
correctly excluded from months 1 and 3.

---

## 13. Sessionisation (Problem 15)

### Problem 15 — Group events into sessions with a 30-minute inactivity gap

**Question.** "From `events`, build sessions per user: a new session starts when the gap since
the previous event exceeds 30 minutes. Return session start, end and event count. An event
exactly 30 minutes after the previous one stays in the same session."

**Grain.** One row per `(user, session)`.

**Say this out loud.** "I compute the previous timestamp with `lag`, flag rows where the gap is
NULL (first event) or greater than 30 minutes, then take a cumulative `sum` of that flag to
create a session id. The cumulative sum uses an explicit `ROWS` frame: with duplicate
timestamps, the default `RANGE` frame would group peer rows together and break the count."

```sql
WITH lagged AS (
  SELECT e.user_id, e.event_at, e.kind, e.ctid,
         lag(e.event_at) OVER w AS prev_at
  FROM events e
  WINDOW w AS (PARTITION BY e.user_id
               ORDER BY e.event_at, e.kind, e.ctid)
),
marked AS (
  SELECT user_id, event_at, kind, ctid,
         CASE WHEN prev_at IS NULL
                OR event_at - prev_at > INTERVAL '30 minutes'
              THEN 1 ELSE 0 END AS is_new
  FROM lagged
),
grouped AS (
  SELECT user_id, event_at, is_new,
         sum(is_new) OVER (PARTITION BY user_id
                           ORDER BY event_at, kind, ctid
                           ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS session_id
  FROM marked
)
SELECT user_id, session_id,
       min(event_at) AS session_start,
       max(event_at) AS session_end,
       count(*) AS events_in_session
FROM grouped
GROUP BY user_id, session_id
ORDER BY user_id, session_start;
```

**Trap.** Forgetting the `prev_at IS NULL` branch: `NULL > interval` evaluates to NULL, so the
`CASE` falls through to `0` and the first event never starts a session. Using `>=` instead of
`>` puts exact-30-minute events into a new session. Using `row_number()` instead of the
cumulative flag gives one session per event. And omitting `ROWS` lets peer timestamps share a
frame under `RANGE`.

**Cost / performance.** The dominant cost is one ordered window over all events: `O(E log E)`
for the sort by `(user_id, event_at)`. An index on `(user_id, event_at)` removes the sort in
favour of an ordered index scan. At hundreds of millions of events this is the most expensive
pattern in the module; sessionise at ingest, or partition by day and handle cross-boundary
sessions separately. `ctid` is PostgreSQL-specific — a real events table should have a unique
`id` column.

**Interviewer follow-up.** "How do you handle a session spanning midnight when you partition by
day?" Answer: carry the last event of day D forward as an anchor for day D+1, or keep a small
overlap window and merge the boundary sessions.

---

## 14. Cost map: pattern → typical cost → what breaks at hundreds of millions of rows

| Pattern | Typical cost on 10–100M rows | What breaks at hundreds of millions |
| --- | --- | --- |
| Top-N per group | Full scan + sort per partition; `(group, sort DESC)` index helps | Wide partitions spill to disk; cap with a date predicate first |
| Running total / frame | One ordered pass; `ROWS` frame is cheap | Unbounded frame still needs a global sort; pre-aggregate to daily grain |
| Dedupe / DISTINCT ON | Partition sort over the whole table | Sort spill; dedupe on write into a "latest state" table |
| Gaps and islands | `DISTINCT` + sort per user, then small aggregate | `(user, day)` cardinality explodes; maintain a daily active table |
| Funnel | Two large scans + window + group | Repeated full scans; persist per-user step ordinals |
| Pivot | One scan + group aggregate | Static column list breaks on new statuses; sparse groups waste width |
| Recursive CTE | One indexed lookup per level | Deep chains, cycles, and memory growth; use a closure table or cap depth |
| Anti-join | Hash anti-join, or N index probes if correlated | Correlated form scales with outer rows; index the inner key |
| Set operations | Two indexed range scans + hash dedupe | Dedupe memory; use one-scan conditional aggregation |
| Percentile | Per-group ordered-set sort | Exact quantiles sort hundreds of millions of values; use an approximation sketch |
| Cohort retention | Users scan + orders scan + hash join | Join memory pressure; pre-aggregate per user-month |
| Sessionisation | Single ordered window over all events | Biggest sort in the deck; sessionise at ingest or partition by time |

Indexes help when they supply the `PARTITION BY` / `ORDER BY` order or the anti-join key; they
do not remove an aggregate or a window calculation. Always state the write cost: every index
above is another structure maintained on every `INSERT`.

### Dialect quick reference

| Feature | PostgreSQL 16+ | MySQL 8 | SQL Server 2022+ |
| --- | --- | --- | --- |
| `QUALIFY` | No — wrap in a CTE | No — wrap in a CTE | No — wrap in a CTE (BigQuery/Snowflake have it) |
| `DISTINCT ON` | Yes | No — use `ROW_NUMBER` | No — use `ROW_NUMBER` |
| `FILTER` | Yes (SQLite 3.30+ too) | No — `CASE` inside aggregate | No — `CASE` inside aggregate |
| `PERCENTILE_CONT` | Yes, ordered-set aggregate | No exact equivalent | Requires `OVER ()` + `SELECT DISTINCT` |
| `GENERATE_SERIES` | Yes | No — recursive CTE / tally table | Yes in 2022+; earlier needs recursive CTE |
| Recursive limit | Depth guard or `CYCLE` (14+) | `cte_max_recursion_depth` (1000) | `MAXRECURSION` (100) |

---

## 15. How this list was assembled (29 Nov 2026)

These are recurring **2026 SQL coding-round patterns** assembled from current interview guides
and candidate-reported prompts, then rewritten as original queries against the shared schema.
This is **not a transcript of any one employer's round**; problem wording, data and solutions
here are written for this module.

- [SQL interview questions 2026: window functions, optimization, advanced queries](https://techinterview.org/post/3233460377/sql-interview-questions-2026-window-functions-optimization-and-advanced-queries) — used as a check on which window-function and `EXPLAIN` topics still recur; no text copied.
- [Advanced SQL interview questions](https://sql-easy.com/learn/advanced-sql-interview-questions) — source of pattern categories (ranks, streaks, hierarchies, plans); all queries and traps here are original.
- [SQL interview questions and answers](https://sqlabhub.com/blog/sql-interview-questions) — cross-check on dialect notes and frequently reported prompt shapes; examples rewritten from scratch.

Revisit this section each term: the patterns are stable, but the dialect defaults and required
features move.

---

## 16. Lab, Break it, Deliver, Self-check

### Lab

1. Time-box each of the 15 problems to 20 minutes: clarify, write, test against the five seed
   users, then compare with the module solution. Record where you lost time.
2. Run Problems 1 and 2 with `ROW_NUMBER`, `RANK` and `DENSE_RANK` and hand-verify the tie rows.
3. Build the daily revenue report with and without the `generate_series` calendar; compare the
   7-day averages when a day is missing.
4. Dedupe `events` three ways: `ROW_NUMBER`, `DISTINCT ON`, and `max(event_at)` + join-back.
   Count the rows each returns after inserting two events with identical timestamps.
5. Insert a cycle into `user_managers`, run Problem 9 with and without the guard, and stop the
   runaway before it exhausts memory.
6. Insert a user with no orders and a NULL `manager_id`; confirm `NOT IN` returns zero rows and
   `NOT EXISTS` returns the right ones.
7. Capture `EXPLAIN (ANALYZE, BUFFERS)` for both versions of Problem 11 before and after
   `CREATE INDEX idx_orders_user ON orders (user_id);`.
8. Sessionise events with a 30-minute gap, then repeat with a 60-minute gap and with `>=`.

### Break it

1. Change `RANK` to `ROW_NUMBER` in Problem 1 with a tie at third place; explain which correct
   answer you lost.
2. Replace `ROWS BETWEEN 6 PRECEDING` with `ROWS BETWEEN 7 PRECEDING` and with the default
   frame; show the drift in the moving average.
3. Remove the `DISTINCT` in Problem 6 after adding three events on the same day; watch the
   streak length inflate.
4. Start the funnel in Problem 7 from `orders` with an inner join; quantify the inflated
   conversion rate.
5. Drop `ctid` from the sessionisation tie-break and insert two events at the same timestamp;
   run the query repeatedly to observe nondeterminism.
6. Replace `count(DISTINCT user_id)` with `count(*)` in Problem 14 and explain the drift.
7. Change `EXCEPT` to `EXCEPT ALL` in Problem 12 with a user who ordered three times in March.

### Deliver

- [ ] A `programming-round.sql` file with all 15 solutions, runnable against the Week 1 seed
- [ ] A one-line grain note above every CTE and an expected row count at the end of each query
- [ ] Before/after `EXPLAIN (ANALYZE, BUFFERS)` output for Problem 11
- [ ] A tie-handling table with example rows for `ROW_NUMBER`, `RANK`, `DENSE_RANK`
- [ ] A defect log: each broken variant, the wrong number it produced, and the fix
- [ ] Dialect notes for `FILTER`, `DISTINCT ON`, `QUALIFY`, percentiles and series generation

### Self-check

1. What is the difference between "one row per group" and "one row per event" for a top-N
   question?
2. When do you use `RANK` instead of `ROW_NUMBER`, and when `DENSE_RANK` instead of `RANK`?
3. Why must a moving average specify `ROWS` rather than trusting the default frame?
4. Why does `NOT IN` fail on a nullable column while `NOT EXISTS` does not?
5. Which index removes the sort in a dedupe query, and which index helps an anti-join?
6. Why does the cohort denominator come from `users` rather than from `orders`?
7. What breaks a gaps-and-islands query if you skip the `DISTINCT` step?
8. Why is `PERCENTILE_CONT` not interchangeable with `AVG`, and when is `PERCENTILE_DISC`
   the right answer?
9. In sessionisation, why is the first event's NULL `lag` a correctness problem?
10. Name two patterns that get dramatically more expensive above a hundred million rows and the
    pre-aggregation that would help each.

### Interview answer pattern

Open with the grain: *"This result is one row per user, so I will rank orders inside each user
partition and wrap the window in a CTE before filtering."* Name the tie rule: *"I'm using
`RANK` because the question wants every order tied at third place; `ROW_NUMBER` would give
exactly three rows."* Name the frame: *"`ROWS BETWEEN 6 PRECEDING AND CURRENT ROW` is seven
physical rows because I have already collapsed the data to one row per day."* Close with
performance: *"I would check the plan; an index on `(user_id, order_date)` feeds the window,
and a correlated count would do one probe per user instead of a single hash anti-join."* Finish
by stating the expected row count — that is the sentence that convinces the interviewer you
knew what the query would return before you ran it.
