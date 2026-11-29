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

**Goal by Friday:** you can read an unfamiliar SQL question, spot its pattern in under a minute,
say the grain out loud, write the smallest query that is correct, and name the index and the
likely failure before the interviewer asks. Practise this under time pressure: 20 minutes per
problem, then compare your answer with the one below.

The programming round is not the design round. Nobody asks you to shard a table. They give you a
schema and a question, then watch how you handle ties, NULLs, row counts and window frames.
Strong candidates are not the ones who remember the most syntax. They are the ones who state
their assumptions, test their own query on edge cases, and notice when a join has quietly
doubled a total.

> **Dialect note.** Solutions target **PostgreSQL 16+**. Where MySQL 8, SQL Server 2022+ or
> SQLite would change the answer — `QUALIFY`, `DISTINCT ON`, `FILTER`, `PERCENTILE_CONT`,
> `GENERATE_SERIES`, recursive limits — the module says so at the point where it matters.

---

## Plain-English glossary

- **Grain** — what one row of the answer stands for.
- **CTE** — a named temporary result used inside one query (common table expression).
- **Window function** — a calculation that reads other rows without merging them.
- **PARTITION BY** — the clause that splits rows into separate groups for a window calculation.
- **Window frame** — the set of rows the calculation reads for one row.
- **ROW_NUMBER** — gives each row in a group a unique position number.
- **RANK** — gives tied rows the same number and leaves gaps after a tie.
- **DENSE_RANK** — gives tied rows the same number without leaving gaps.
- **DISTINCT ON** — PostgreSQL's shortcut for keeping the first row of each group.
- **Fan-out** — when a join multiplies rows and makes a total too large.
- **Anti-join** — a join that keeps only rows with no match on the other side.
- **NULL** — a missing value that is not equal to anything, not even another NULL.
- **Island** — a run of consecutive days with no gap, like a streak in a habit tracker.
- **Percentile** — the value below which a given share of the data falls.
- **Cohort** — a group of users who started in the same time period.
- **Sessionisation** — splitting a user's events into groups separated by a long pause.

---

## 1. How to run a SQL programming round

Use the same six moves for every question. They are deliberately boring. That is the point.

1. **Restate the question in rows and grain.** Grain means what one row of the result
   represents. "One row per user" and "one row per order" need different queries, even when
   the question sounds the same. Do not type anything until you can answer this.
2. **Say your plan out loud.** Remember: say the grain out loud before you write a single JOIN.
   The interviewer is grading this step as much as the SQL. Then say whether you want one row
   per group or one row per event. Also say whether groups with no activity may appear at all.
3. **Clarify NULL and tie handling out loud.** Ask whether a NULL country is its own bucket or
   'unknown'. Ask whether two orders tied for third place both appear, or only three rows do.
   Each answer needs different SQL: `RANK` versus `ROW_NUMBER`, `LEFT JOIN` versus inner join,
   `COALESCE` versus a plain `GROUP BY`.
4. **Write the smallest correct query first.** Use one CTE (a named temporary result inside
   the query) at a time. Put a one-line grain comment on each. Test it on three rows you can
   check by hand. Correctness comes before speed; a fast wrong query fails the round.
5. **Then discuss performance and index assumptions.** Say what gets scanned, where the sort
   appears, which composite index could remove it, and what that index costs on writes.
   Say: "I would check with `EXPLAIN (ANALYZE, BUFFERS)` (a command that shows the plan and
   the real work) before adding the index."
6. **Close with the expected row count.** For example: "This returns at most one row per user,
   so five rows on the seed data." If you get more rows than you predicted, the grain is wrong.

A workable time-box: 2–3 minutes clarifying, 8–12 minutes writing and testing, 2–3 minutes on
performance and dialect notes. If you get stuck, go back to step 1. Almost every stuck moment
comes from an unclear grain.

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
executable. The Week 1 seed rows are assumed: users 1–5, orders 10–14, products 1–2, three
events, user 5's NULL country, and the deliberate mismatch between `orders.total` and the sum of
its items.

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

One extra table is needed for the hierarchy problem (Problem 9). It is the same table Week 2
uses:

```sql
CREATE TABLE user_managers (
  user_id    bigint PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,
  manager_id bigint REFERENCES users(id) ON DELETE SET NULL
);
INSERT INTO user_managers (user_id, manager_id) VALUES
  (1,NULL), (2,1), (3,1), (4,2), (5,2);
CREATE INDEX idx_managers_manager ON user_managers (manager_id);
```

To follow along and measure the slow correlated subquery in Problem 11:

```bash
psql -d shop -f week-1-seed.sql
psql -d shop -c "CREATE INDEX idx_orders_user ON orders (user_id);"
psql -d shop -c "ANALYZE users; ANALYZE orders; ANALYZE events;"
```

---

## 3. Top-N per group (Problems 1–2)

### Problem 1 — Top three orders per user by total, including ties

**In short:** Show each user's three biggest orders, and keep every order tied at third place.

**Question.** "For each user, return their three largest orders by `total`. If two orders tie
at the cut-off, show both." You may assume ties on `total` are common in this dataset.

**Grain.** One row per qualifying **order**, at most three per user — but more when ties are
included.

**Say this out loud.** "I will rank each user's orders as their own group. 'Three' can mean two
things. It can mean exactly three rows, which needs `ROW_NUMBER` (a unique position number) and
a tie-break. Or it can mean every order tied at third place, which needs `RANK` (equal numbers
for ties, with gaps after them). The question asks for ties, so I use `RANK`. For an exactly
three report, I would add `id` to the sort and keep `ROW_NUMBER`."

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

`DENSE_RANK` (equal numbers for ties, no gaps) gives a third meaning. With totals 100, 100, 80,
70, `RANK` gives 1, 1, 3 and includes 70. `DENSE_RANK` gives 1, 1, 2, 3 and includes 80 too.
Choose one on purpose. Never let the engine choose for you.

| Function | Ties at 100, 100, 80, 70 | Rows when you filter `<= 2` |
| --- | --- | --- |
| `row_number()` with `ORDER BY total DESC, id` | 1, 2, 3, 4 | 2 |
| `rank()` | 1, 1, 3, 4 | 2 |
| `dense_rank()` | 1, 1, 2, 3 | 3 |

**Trap.** `ORDER BY total DESC LIMIT 3` gives the global top three, not the top three per user.
Also, you cannot filter on `row_number()` in the same `SELECT`. A window function (a calculation
that reads other rows without merging them) is worked out after `WHERE`, so wrap it in a CTE or
subquery first. Finally, `ROW_NUMBER` without a unique tie-break picks a row unpredictably.

**Cost / performance.** One scan of `orders`, plus a sort inside each user group. No index can
remove the ranking sort completely. An index on `(user_id, total DESC, id)` lets the database
read each group in order and often skips a separate sort. With huge groups, the sort spills to
disk. Add a date filter before ranking if the question allows it.

**Interviewer follow-up.** "Now do it without a window function." A correlated subquery (one
that runs again for each outer row) can do it, but it is slow. Keep the window and say why.

### Problem 2 — Each user's second-highest *distinct* total

**In short:** Give each user their second-highest different order total, or NULL if there is
none.

**Question.** "Return every user's second-highest distinct order total; NULL if they have fewer
than two distinct totals. Also say how you would fetch the globally second-highest order."

**Grain.** One row per user, with a numeric column that may be NULL.

**Say this out loud.** "Distinct is the key word here. I need `DENSE_RANK` (equal numbers for
ties, no gaps), not the second row. If a user's two biggest orders are both 120, their second
different total is the next value down, not 120. I rank the rows, then use `FILTER` (keep only
rows that pass a test) to pick rank two and collapse back to one row per user."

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

All rows with `dr = 2` hold the same `total`. `max()` is just a stable way to turn them into one
value.

**Trap.** `LIMIT 1 OFFSET 1` returns the second *row*. If the top value is duplicated, that row
is still the highest value. `GROUP BY user_id` with `LIMIT 1 OFFSET 1` is not valid per-group
logic at all. And `FILTER` works in PostgreSQL and SQLite 3.30+, but MySQL and SQL Server need
`MAX(CASE WHEN dr = 2 THEN total END)`.

**Cost / performance.** Same sort by user as Problem 1, plus a hash aggregate (the engine groups
rows in memory). An index on `(user_id, total DESC)` feeds the sort. Nothing avoids reading all
orders, because finding a second-highest value needs the full picture.

**Interviewer follow-up.** "Why not a subquery per user?" That means one index probe per user
and re-reads the same orders. The window scans the table once. Problem 11 measures this same
mistake.

---

## 4. Running totals and frames (Problem 3)

### Problem 3 — Daily revenue, running total, and 7-day moving average

**In short:** Show paid revenue per day, a total that keeps adding up, and a seven-day average.

**Question.** "Show paid revenue per day, a cumulative running total, and a trailing 7-day
moving average. Ignore cancelled and pending orders."

**Grain.** One row per day **with at least one paid order**. For empty days, see Problem 10.

**Say this out loud.** "I filter to paid orders first, so the numbers are real revenue. Then I
collapse to one row per day before anything else. If I joined `order_items` first, a day's total
would be multiplied by its number of items. After that I use an explicit `ROWS` frame (the set
of rows the calculation reads): six rows before plus the current one. That is seven days only
because the daily result has no gaps and no duplicates."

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

**Trap.** `ROWS BETWEEN 7 PRECEDING AND CURRENT ROW` covers eight rows. That is the classic
off-by-one here. Leaving out the frame is the other trap: the default is `RANGE` (include rows
that share the sort value), which would pull in every row tied at the current value and jump
the running total. Grouping to one day per row removes that risk, which is another reason to
aggregate first.

**Cost / performance.** One filtered scan of `orders` plus a sort by day. A B-tree index (the
standard index type) on `(order_date)` supports both the filter and the sort. Adding `total` as
an `INCLUDE` column can allow an index-only scan after `VACUUM`. A seven-row frame is cheap. An
unbounded frame over hundreds of millions of daily rows still needs a full ordered pass.

**Interviewer follow-up.** "What if a day has no orders?" Add a `generate_series` calendar
(Problem 10), left-join it, and use `COALESCE(revenue, 0)` (turn NULL into zero) *before* the
window. Or use a `RANGE` frame with an interval. With `ROWS`, missing days quietly shift the
average.

---

## 5. Deduplication (Problems 4–5)

### Problem 4 — Keep the latest event per user (and, alternatively, the earliest)

**In short:** Keep one event per user — the newest, or the oldest if asked.

**Question.** "The `events` table has no primary key and can contain repeated rows. Return the
most recent event per user; then show how you would return the earliest instead."

**Grain.** One row per user who has at least one event.

**Say this out loud.** "Deduping (keeping one row from each set of repeats) with `GROUP BY` and
`max(event_at)` loses the event type. Joining back to recover it fans out (multiplies rows)
when two events share a timestamp. So I rank inside each user instead. The table has no unique
key, so I use `ctid` (PostgreSQL's internal row address) as a last-resort tie-break. A real
schema should have an identity column."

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

**Trap.** `max(event_at)` plus a join-back duplicates rows on timestamp ties. Ranking by
`event_at DESC` alone is also unsafe: with no tie-break, which of two identical timestamps wins
is unclear and can change between runs.

**Cost / performance.** A full scan of `events` plus a sort per user. An index on
`(user_id, event_at DESC)` lets the database walk each group in order and may stop early. At
hundreds of millions of events, dedupe when the data arrives, into a "latest state" table,
instead of in every report.

**Interviewer follow-up.** "What if you need the latest event *of each kind* per user?" Add
`e.kind` to `PARTITION BY`.

### Problem 5 — The same dedupe with `DISTINCT ON`

**In short:** Get the same one-row-per-user answer with PostgreSQL's shorter `DISTINCT ON`
trick.

**Question.** "Rewrite the latest-event query using PostgreSQL's `DISTINCT ON`, and explain why
it is not portable."

**Grain.** One row per user, exactly as in Problem 4.

**Say this out loud.** "`DISTINCT ON (user_id)` (keep the first row for each user) follows the
`ORDER BY` exactly. So the sort must start with `user_id`, then put the newest event first. It is
shorter than `ROW_NUMBER`, but it only works in PostgreSQL, and the sort rule causes bugs. If I
need a different display order, I wrap it in a subquery."

```sql
SELECT DISTINCT ON (e.user_id) e.user_id, e.event_at, e.kind
FROM events e
ORDER BY e.user_id, e.event_at DESC, e.kind, e.ctid;
```

**Trap.** `ORDER BY e.event_at DESC, e.user_id` fails with "DISTINCT ON expressions must match
initial ORDER BY expressions" — the group key must lead the sort. Changing the final sort to
please a report also changes *which row survives*. Use a subquery for a different display order.

**Cost / performance.** Usually the same sort as `ROW_NUMBER`, sometimes a little cheaper
because the top row per group can be returned early. The same `(user_id, event_at DESC)` index
applies. MySQL and SQL Server have no `DISTINCT ON`; use `ROW_NUMBER` in a subquery.

**Interviewer follow-up.** "When would you prefer `ROW_NUMBER` anyway?" When you need the rank
values themselves (say, keep the top two), when the display sort differs, or when the query must
run on more than one engine.

---

## 6. Gaps and islands (Problem 6)

### Problem 6 — Longest streak of consecutive active days per user

**In short:** Find each user's longest run of days with activity, with its start and end date.

**Question.** "An 'active day' is a calendar day with at least one event of any kind. Find each
user's longest streak of consecutive active days, with its start and end date."

**Grain.** One row per user who has at least one event.

**Say this out loud.** "A streak is a run of days with no gaps, like a habit tracker. SQL calls
each streak an island (a run of consecutive days with no gap). I collapse events to one row per
user and day first, or several events on Monday create phantom gaps. Then I number the days per
user and subtract that number from the date. Days in the same streak get the same key. I take
the longest run per user. I cast `event_at` with an explicit time zone so the day boundary does
not depend on the session's `TimeZone`."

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

Using `(rn - 1)` instead of `rn` is harmless — it shifts every key by the same amount. What
matters is that the subtracted sequence grows by exactly one per distinct day.

**Trap.** Skip the `DISTINCT` and three events on Monday become three numbered rows. Monday then
looks 'consecutive' with itself and the streak grows too long. Counting raw events instead of
deduplicated days does the same. So does relying on the server's default time zone for
`event_at::date`, which moves the day boundary for global products.

**Cost / performance.** A distinct and sort over `events`, then a small aggregate. An index on
`(user_id, event_at)` supplies the first ordering. At huge scale, the distinct set of
`(user, day)` is the real cost. Keep a daily active-user table instead of rebuilding streaks
from raw events.

**Interviewer follow-up.** "How would you allow a one-day grace gap?" After deduping, compare
each day with `lag(day)` (the previous row's value). Start a new island only when the difference
is more than two days.

---

## 7. Funnels (Problem 7)

### Problem 7 — Signup → first order → second order conversion by country

**In short:** Per country, count signups, first orders and second orders, then show two
conversion rates.

**Question.** "For each country, report signups, how many placed a first order, how many placed
a second, and the two conversion rates. Users with status 'deleted' are excluded. NULL country
should be reported as 'unknown'."

**Grain.** One row per country bucket.

**Say this out loud.** "A funnel (counts of how many users reach each step) needs every signup
in the denominator, including people who never ordered. So `users` drives the query and orders
arrive through a `LEFT JOIN` (keep all left rows, even without a match). I rank each user's
orders to find order one and order two, collapse to one row per user, then count with `FILTER`.
I use `NULLIF` (turn zero into NULL) on the second rate so countries with no first orders do not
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

**Trap.** Starting from `orders` with an inner join drops everyone who never ordered and pushes
conversion toward 100 %. Joining `order_items` here multiplies order rows. Counting `ord <= 2`
as a "second order" also counts first orders; you need `ord = 2`.

**Cost / performance.** One scan each of `users` and `orders`, plus a sort per user and two
groupings. `(user_id, order_date, id)` on `orders` feeds the ranking. MySQL and SQL Server must
replace `FILTER` with `MIN(CASE WHEN ord = 1 THEN order_date END)`.

**Interviewer follow-up.** "What if 'first order' means first *paid* order?" Add
`WHERE status = 'paid'` inside `orders_ranked`. Leave the denominator alone.

---

## 8. Conditional aggregation and pivots (Problem 8)

### Problem 8 — Orders by status as columns per month

**In short:** One row per month, with paid, pending and cancelled counts in separate columns.

**Question.** "Produce a monthly report with paid, pending and cancelled order counts as
separate columns, plus paid revenue. Show months that exist in `orders` only."

**Grain.** One row per calendar month.

**Say this out loud.** "This is a pivot (turning row values into columns), but I do not need the
`PIVOT` operator or self-joins. I put a condition inside each aggregate, so one scan builds all
the columns. For counts I use `count(*) FILTER`. For sums I use `COALESCE` to zero, because an
empty `SUM` returns NULL."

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

**Trap.** Filtering `WHERE status = 'paid'` before `GROUP BY` makes the other columns mean
nothing. With the `CASE` spelling, `AVG(CASE WHEN ... THEN total ELSE 0 END)` is wrong because
the zeros drag the average down; `ELSE` must be `NULL`. Also, `GROUP BY 1` is PostgreSQL
shorthand. Use the full expression in engines that disallow ordinals.

**Cost / performance.** One scan plus a grouping step; no window sort. If the report always
covers a date window, an index on `order_date` turns a full scan into a range scan. `crosstab`
needs the `tablefunc` extension and a fixed column list, so conditional aggregation is easier to
read and extend.

**Interviewer follow-up.** "Show months with zero orders too." Cross-join the month series from
Problem 10, left-join this aggregate to it, then `COALESCE` the counts.

---

## 9. Recursive CTEs and generated series (Problems 9–10)

### Problem 9 — Org chart path from `manager_id`

**In short:** Walk the manager chain and show each person's depth and path, such as `1 > 2 > 4`.

**Question.** "Using `user_managers`, list each person with their depth under the root and a
text path such as `1 > 2 > 4`. The data may contain a cycle."

**Grain.** One row per reachable person per path; with the cycle guard, one row per simple path.

**Say this out loud.** "A recursive CTE (a query that calls itself to walk levels) needs an
anchor (the starting rows), `UNION ALL`, and a recursive step that joins children to the current
row. I carry an array path for display, refuse to add someone already in it, and cap the depth.
I use `UNION ALL`, not `UNION`: `UNION` would hide a cycle by removing duplicates instead of
stopping it."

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

**Trap.** With cyclic data and no depth guard, the query runs until the server runs out of
memory or hits a limit. Without the `ANY(path)` check, the same person stays reachable forever.
Defining the root as "anyone missing from `user_managers`" instead of `manager_id IS NULL`
silently drops people whose manager row is missing.

**Cost / performance.** One indexed lookup per level. The index on `manager_id` matters:
without it, every level scans the whole table. PostgreSQL 14+ also offers `CYCLE user_id SET
is_cycle USING cycle_path`. SQL Server stops at 100 levels by default (`OPTION (MAXRECURSION 0)`
removes the cap); MySQL defaults to `cte_max_recursion_depth = 1000`; SQLite relies on your
guard alone.

**Interviewer follow-up.** "Why not store the whole path as a column?" A closure table (a table
of every ancestor–descendant pair) is faster to query, but it costs `O(depth)` writes per insert
and is harder to fix when someone changes manager.

### Problem 10 — Generate a dense date series and fill missing days

**In short:** Print every day in a date range, with paid revenue on each day and zero when there
are no orders.

**Question.** "Produce one row for every day from 1 January to 31 March 2026, with paid revenue
on each day (zero when there are no orders)."

**Grain.** One row per calendar day, including days with no orders.

**Say this out loud.** "This is the dense axis pattern: like laying down an empty calendar grid
before filling in the numbers. I generate the dates first, collapse the facts to one row per
date, then left-join. Generating the dates is cleaner than keeping only days found in `orders`.
It also makes a running total honest, because `ROWS` then counts real calendar days."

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

**Trap.** `BETWEEN DATE '2026-01-01' AND DATE '2026-03-31'` is fine for a `date` column. On a
`timestamptz` column it is off by one, because most of 31 March is excluded. Use a half-open
range (start included, end excluded) for timestamps. Another trap: putting `COALESCE(revenue,
0)` inside `daily`. The missing days are on the calendar side, so the default belongs after the
join.

**Cost / performance.** The series is cheap — 90 rows here. The join to `daily` is a hash or
merge join, and a range index on `order_date` keeps the fact scan small. SQL Server 2022+ has
`GENERATE_SERIES`; earlier SQL Server and MySQL 8 need a recursive CTE or a tally table. Never
generate millions of days without an upper bound.

**Interviewer follow-up.** "How would you generate one row per user per day?" Cross-join the
calendar with `users`, then left-join the daily facts. Say the row count out loud before doing
it.

---

## 10. Anti-joins and set operations (Problems 11–12)

### Problem 11 — Users with no orders: correlated subquery → set-based, with measurement

**In short:** List users who never ordered, then show why the obvious version is slow and how to
prove the faster one wins.

**Question.** "List every user who has never placed an order. Then explain why your first answer
would be slow on a large table and how you would prove the improvement."

**Grain.** One row per user with zero matching orders.

**Say this out loud.** "The safe spelling is `NOT EXISTS`: it handles NULLs well, stops at the
first match, and becomes an anti-join (a join that keeps only unmatched rows). I will write the
slow correlated `COUNT` version first, because that is what candidates reach for. Then I measure
both and keep the fast one. `NOT IN` is tempting, but it breaks if the subquery column can be
NULL."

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

The NULL trap is worth showing. `orders.user_id` is `NOT NULL`, so `NOT IN` happens to work.
But `user_managers.manager_id` can be NULL:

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

Illustrative excerpts. Your numbers will differ; the shape will not:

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

Watch `loops` on the inner node, not just `cost`. Actual rows times loops is the real work.
`EXPLAIN ANALYZE` runs the query: for a write, wrap it in `BEGIN; ... ROLLBACK;`.

**Trap.** Beyond `NOT IN` with NULL, the common mistake is putting a condition on the right-hand
table in `WHERE` after a `LEFT JOIN`. That silently turns it into an inner join and makes `IS
NULL` useless. `EXCEPT SELECT user_id FROM orders` also removes duplicates. That is fine here,
but surprising when the number of rows matters.

**Cost / performance.** The correlated version runs once per user: fine for five users, terrible
for ten million. `NOT EXISTS` makes one pass over each table with a hash anti-join, or a nested
loop with an indexed lookup. The index on `orders(user_id)` is the lever. Compare estimated and
actual rows before adding it.

**Interviewer follow-up.** "When is the correlated version acceptable?" When the outer set is
tiny and a selective index exists on the inner key — and only after the plan shows a handful of
probes.

### Problem 12 — Churn by set operation: ordered in March but not February

**In short:** Find users who ordered in March 2026 but had no order in February 2026.

**Question.** "Which users ordered in March 2026 but not in February 2026?"

**Grain.** One row per distinct user.

**Say this out loud.** "This is a set difference (rows from one list that are absent from
another), so `EXCEPT` is the direct translation and it removes duplicates for free. I will also
show a one-scan version with `FILTER`, because two range scans plus deduplication cost more than
one scan at scale. Both use half-open ranges: start included, end excluded."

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

**Trap.** `EXCEPT` removes duplicates on both sides before comparing. Use `EXCEPT ALL` only when
you want to keep counts. It can then return a user who ordered twice in March and once in
February. `BETWEEN` on a timestamp column misses the last afternoon. `NOT IN` here inherits the
NULL trap from Problem 11.

**Cost / performance.** Two indexed range scans plus deduplication for `EXCEPT`, against one
range scan plus grouping for the other version. An index on `order_date`, or on `(order_date,
user_id)` for an index-only scan, is the lever.

**Interviewer follow-up.** "Now find users active in *both* months." Use `INTERSECT`, or change
both `FILTER` conditions to `> 0`.

---

## 11. Percentiles (Problem 13)

### Problem 13 — Median paid order total per country

**In short:** Per country, show the median and 90th-percentile paid order total, plus the order
count.

**Question.** "Report the median and 90th-percentile paid order total per country, treating
NULL country as its own 'unknown' bucket. Include the order count."

**Grain.** One row per country bucket.

**Say this out loud.** "A percentile (the value below which a share of the data falls) is not an
average. I use an ordered-set aggregate (an aggregate that sorts values inside each group).
`PERCENTILE_CONT` interpolates between values and works on numerics; `PERCENTILE_DISC` returns a
value that really exists in the data. The join to `users` is many-to-one, so no rows are
multiplied. I cast to `numeric` because PostgreSQL has no `round(double precision, int)`."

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

**Trap.** Do not return `avg(total)` and call it a median. If you select `coalesce(...)` then
group by bare `u.country`, PostgreSQL complains: the expressions must match exactly.
`percentile_cont` on an integer column returns interpolated doubles, so use `percentile_disc`
when the answer must be an existing value.

**Cost / performance.** An ordered-set aggregate sorts the values inside each group. With few
groups and many rows, those sorts spill to disk at scale. `country` lives on `users`, so a
covering index cannot remove the sort. Pre-aggregate by user, or denormalise country onto
`orders`, only if the workload justifies it. SQL Server spells this `PERCENTILE_CONT(0.5)
WITHIN GROUP (...) OVER ()` with `SELECT DISTINCT`. MySQL has no exact percentile function;
SQLite needs two `row_number()` ranks and an average.

**Interviewer follow-up.** "How would you compute p99 over a billion events?" Use an approximate
sketch such as t-digest or `approx_percentile` in an analytical engine. Say plainly that you
trade an exact rank for bounded memory.

---

## 12. Cohort retention (Problem 14)

### Problem 14 — Users by signup month and their month-1 / month-3 activity

**In short:** Group users by signup month, then count how many order one and three months later,
with rates.

**Question.** "Group users by the month they signed up. For each cohort, report its size and
how many distinct users placed an order one month and three months after signup, with rates."

**Grain.** One row per signup-month cohort.

**Say this out loud.** "A cohort (a group of users who started in the same month) is fixed at
signup. So the denominator includes users who never ordered; that is what makes this a rate, not
a count of survivors. I work out a month index from the order date minus the cohort month. Then
I count distinct users at indexes 1 and 3, and left-join those counts to the cohort sizes so
empty cohorts still appear."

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

**Trap.** Defining the cohort by the first order answers a different question and drops users
who never ordered from the denominator. Using only the month number for `month_index` breaks at
a year boundary; include the year difference. Use `count(DISTINCT user_id)`, not `count(*)`, or
a user with several orders in one month is counted several times.

**Cost / performance.** One scan of `users`, one of `orders`, a hash join, and two groupings.
An index on `orders(user_id)` helps the join. Storing `cohort_month` on `users` avoids
recomputing `date_trunc`. At huge scale, pre-aggregate per user per month and build the report
from that smaller table. MySQL uses `DATE_FORMAT` and `TIMESTAMPDIFF`, SQL Server `DATEDIFF`,
SQLite `strftime`.

**Interviewer follow-up.** "What is month 0?" The signup month itself. The `activity` join only
sees orders, so an order in the signup month has `month_index = 0` and is correctly left out of
months 1 and 3.

---

## 13. Sessionisation (Problem 15)

### Problem 15 — Group events into sessions with a 30-minute inactivity gap

**In short:** Split each user's events into sessions. A pause over 30 minutes starts a new one.

**Question.** "From `events`, build sessions per user: a new session starts when the gap since
the previous event exceeds 30 minutes. Return session start, end and event count. An event
exactly 30 minutes after the previous one stays in the same session."

**Grain.** One row per `(user, session)`.

**Say this out loud.** "Sessionisation (splitting events into groups separated by a pause) is
like chopping a timeline at every long silence. I use `lag` to fetch the previous timestamp,
flag rows where the gap is NULL (the first event) or more than 30 minutes, then take a cumulative
sum (a running total) of that flag as the session id. I give the sum an explicit `ROWS` frame:
with duplicate timestamps, the default `RANGE` frame would group peer rows and break the count."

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

**Trap.** Forget the `prev_at IS NULL` branch and the first event never starts a session:
`NULL > interval` is NULL, so the `CASE` falls through to 0. Using `>=` puts exact-30-minute
events into a new session. Using `row_number()` instead of the running flag gives one session per
event. Leaving out `ROWS` lets peer timestamps share a frame under `RANGE`.

**Cost / performance.** The main cost is one ordered window over all events: `O(E log E)` to
sort by `(user_id, event_at)`. An index on those columns replaces the sort with an ordered index
scan. At hundreds of millions of events this is the most expensive pattern here. Sessionise at
ingest, or partition by day and handle cross-boundary sessions separately. `ctid` is
PostgreSQL-specific; a real events table should have a unique `id`.

**Interviewer follow-up.** "How do you handle a session spanning midnight when you partition by
day?" Carry the last event of day D forward as an anchor for day D+1, or keep a small overlap
window and merge the boundary sessions.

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

Indexes help when they supply the grouping and sort order, or the anti-join key. They do not
remove an aggregate or a window calculation. Always state the write cost: each index is another
structure maintained on every `INSERT`.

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

These are recurring **2026 SQL coding-round patterns**. They come from current interview guides
and prompts candidates report, then were rewritten as original queries against the shared
schema. This is **not a transcript of any one employer's round**; the wording, data and solutions
here are written for this module.

- [SQL interview questions 2026: window functions, optimization, advanced queries](https://techinterview.org/post/3233460377/sql-interview-questions-2026-window-functions-optimization-and-advanced-queries) — used as a check on which window-function and `EXPLAIN` topics still recur; no text copied.
- [Advanced SQL interview questions](https://sql-easy.com/learn/advanced-sql-interview-questions) — source of pattern categories (ranks, streaks, hierarchies, plans); all queries and traps here are original.
- [SQL interview questions and answers](https://sqlabhub.com/blog/sql-interview-questions) — cross-check on dialect notes and frequently reported prompt shapes; examples rewritten from scratch.

Revisit this section each term. The patterns stay stable, but dialect defaults and supported
features move.

---

## 16. Lab, Break it, Deliver, Self-check

### Lab

1. Give each of the 15 problems 20 minutes: clarify, write, test on the five seed users, then
   compare with the module answer. Record where you lost time.
2. Run Problems 1 and 2 with `ROW_NUMBER`, `RANK` and `DENSE_RANK`. Hand-check the tied rows.
3. Build the daily revenue report with and without the `generate_series` calendar. Compare the
   7-day averages when a day is missing.
4. Dedupe `events` three ways: `ROW_NUMBER`, `DISTINCT ON`, and `max(event_at)` plus a join-back.
   Insert two events with the same timestamp and count the rows each query returns.
5. Insert a cycle into `user_managers`. Run Problem 9 with and without the guard, and stop the
   runaway before it exhausts memory.
6. Insert a user with no orders and a NULL `manager_id`. Confirm `NOT IN` returns zero rows and
   `NOT EXISTS` returns the right ones.
7. Capture `EXPLAIN (ANALYZE, BUFFERS)` for both versions of Problem 11, before and after
   `CREATE INDEX idx_orders_user ON orders (user_id);`.
8. Sessionise events with a 30-minute gap, then repeat with 60 minutes and with `>=`.

### Break it

1. Change `RANK` to `ROW_NUMBER` in Problem 1 with a tie at third place. Which correct answer did
   you lose?
2. Replace `ROWS BETWEEN 6 PRECEDING` with `ROWS BETWEEN 7 PRECEDING`, then with the default
   frame. Show how the moving average drifts.
3. Remove the `DISTINCT` in Problem 6 after adding three events on one day. Watch the streak
   grow.
4. Start the funnel in Problem 7 from `orders` with an inner join. Work out the inflated rate.
5. Drop `ctid` from the sessionisation tie-break and insert two events at the same timestamp. Run
   the query repeatedly and watch the answer change.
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

1. For a top-N question, what changes between one row per group and one row per event?
2. When do you use `RANK` instead of `ROW_NUMBER`, and `DENSE_RANK` instead of `RANK`?
3. Why must a moving average specify `ROWS` instead of trusting the default frame?
4. Why does `NOT IN` fail on a nullable column while `NOT EXISTS` does not?
5. Which index removes the sort in a dedupe query, and which index helps an anti-join?
6. Why does the cohort denominator come from `users` rather than from `orders`?
7. What breaks a gaps-and-islands query if you skip the `DISTINCT` step?
8. Why is `PERCENTILE_CONT` not the same as `AVG`, and when is `PERCENTILE_DISC` right?
9. In sessionisation, why is the first event's NULL `lag` a correctness problem?
10. Name two patterns that get much more expensive above a hundred million rows, and the
    pre-aggregation that would help each.

### Interview answer pattern

Open with the grain: *"This result is one row per user, so I will rank orders inside each user
group and wrap the window in a CTE before filtering."* Name the tie rule: *"I'm using `RANK`
because the question wants every order tied at third place; `ROW_NUMBER` would give exactly three
rows."* Name the frame: *"`ROWS BETWEEN 6 PRECEDING AND CURRENT ROW` is seven physical rows
because I have already collapsed the data to one row per day."* Close with performance: *"I would
check the plan; an index on `(user_id, order_date)` feeds the window. A correlated count would do
one probe per user instead of a single hash anti-join."* Finish by stating the expected row count.
That is the sentence that convinces the interviewer you knew the answer before you ran it.
