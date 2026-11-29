---
title: "Week 2 — Joins, CTEs & Window Functions"
track: "database"
week: 2
order: 2
type: "module"
hours: 16
summary: "Join row-count traps, conditional aggregation, recursive CTEs, gaps and islands, ranking, running totals, and cohort queries with window functions."
tags: ["joins", "cte", "recursive-cte", "window-functions", "gaps-and-islands", "cohorts", "analytics"]
---

# Week 2 — Joins, CTEs & Window Functions

**Goal by Friday:** you can turn "monthly cohort retention by signup month, deduplicated,
with a running total" into a readable query, and you can predict the row count at every step.

Uses the shared schema from Week 1 (`users`, `orders`, `order_items`, `products`, `events`).
One optional extension table appears in the hierarchy example:

```sql
CREATE TABLE user_managers (
  user_id    bigint PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,
  manager_id bigint REFERENCES users(id) ON DELETE SET NULL
);
INSERT INTO user_managers (user_id, manager_id) VALUES
  (1,NULL), (2,1), (3,1), (4,2), (5,2);
```

---

## 1. Join fan-out and inflated sums

A one-to-many join multiplies rows. Two one-to-many joins multiply them together. `SUM`
then counts the same fact several times, and `COUNT(DISTINCT)` cannot save a money total.

```sql
-- WRONG: orders x items x events. User 1's orders are duplicated per item/event row.
SELECT u.id, sum(o.total) AS revenue
FROM users u
JOIN orders o       ON o.user_id = u.id
JOIN order_items oi ON oi.order_id = o.id
JOIN events e       ON e.user_id = u.id
GROUP BY u.id;

-- RIGHT: aggregate each branch to one row per user before joining
WITH revenue AS (
  SELECT user_id, sum(total) AS revenue FROM orders GROUP BY user_id
), item_counts AS (
  SELECT o.user_id, count(*) AS items
  FROM order_items oi JOIN orders o ON o.id = oi.order_id GROUP BY o.user_id
)
SELECT u.id, coalesce(r.revenue,0) AS revenue, coalesce(i.items,0) AS items
FROM users u
LEFT JOIN revenue r     ON r.user_id = u.id
LEFT JOIN item_counts i ON i.user_id = u.id;
```

**Discipline:** name the grain ("one row per user"), pick one fact table, join dimensions
many-to-*one*, pre-aggregate one-to-many branches. Before trusting a number, swap `sum()` for
`count(*)`.

---

## 2. Filters: ON vs WHERE, and anti-joins

For a `LEFT JOIN`, a predicate on the right table changes meaning depending on its position:

```sql
-- Keep all users; paid count is zero when none exist.
SELECT u.email, count(o.id) AS paid_orders
FROM users u LEFT JOIN orders o
  ON o.user_id = u.id AND o.status = 'paid'
GROUP BY u.id, u.email;

-- WRONG for "every user": WHERE removes the NULL-extended rows -> inner join.
SELECT u.email FROM users u LEFT JOIN orders o ON o.user_id = u.id
WHERE o.status = 'paid';
```

"Rows in A with no match in B" is an **anti-join**. Three correct spellings:

```sql
SELECT u.email FROM users u
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.user_id = u.id);

SELECT u.email FROM users u
LEFT JOIN orders o ON o.user_id = u.id
WHERE o.id IS NULL;

SELECT id FROM users EXCEPT SELECT user_id FROM orders;
```

Prefer `NOT EXISTS`: it handles NULLs properly, stops at the first match, and maps to a
planner anti-join. Use the `LEFT JOIN ... IS NULL` form when you also need columns from the
right side that are absent (the NULLs are then explicit). `EXCEPT` deduplicates, which may
be a surprise.

---

## 3. Conditional aggregation and pivots

Aggregate with a predicate inside the aggregate to turn rows into columns — no self-joins,
no repeated scans:

```sql
SELECT u.country,
       count(*) FILTER (WHERE o.status = 'paid')    AS paid_orders,
       count(*) FILTER (WHERE o.status = 'pending') AS pending_orders,
       coalesce(sum(o.total) FILTER (WHERE o.status = 'paid'), 0) AS paid_revenue,
       round(avg(o.total) FILTER (WHERE o.status = 'paid'), 2)   AS avg_paid
FROM users u JOIN orders o ON o.user_id = u.id
GROUP BY u.country;
```

`FILTER` is PostgreSQL and SQLite 3.30+. In MySQL and SQL Server use
`SUM(CASE WHEN o.status='paid' THEN 1 ELSE 0 END)`; for `SUM`/`AVG`, use the `CASE` inside the
aggregate and `NULL` (not `0`) for the else branch when computing an average. This technique
is the standard answer to "pivot without a PIVOT operator" — SQL Server's `PIVOT` and Oracle's
`PIVOT` are syntax sugar over the same grouping.

---

## 4. CTE vs subquery vs view vs temporary table

| Construct | Lifetime | Materialised? | Indexes/stats | Use for |
| --- | --- | --- | --- | --- |
| CTE (`WITH`) | One statement | PostgreSQL 12+ inlines by default; `MATERIALIZED` forces a temp result; recursive CTEs are materialised | No | Readability, recursion, reusing a result twice |
| Subquery | One expression | Optimiser inlines or decorrelates | No | Small scalar/EXISTS checks |
| View | Stored definition, rows computed on read | No, unless `MATERIALIZED VIEW` (PostgreSQL) | No (indexed views in SQL Server) | Stable logical interface, permissions |
| Temp table | Session/connection | Yes, physically written | Yes — can index and `ANALYZE` | Multi-step work, repeated reuse, large intermediates |

```sql
WITH recent AS MATERIALIZED (
  SELECT user_id, total FROM orders WHERE order_date >= DATE '2026-02-01'
)
SELECT user_id, sum(total) FROM recent GROUP BY user_id;
```

PostgreSQL before 12 always materialised CTEs, an optimisation fence that could make queries
*slower* by blocking predicate pushdown. MySQL 8+ and SQL Server inline non-recursive CTEs;
SQL Server has no `MATERIALIZED` hint (use a `#temp` table). SQLite chooses at planning time.
PostgreSQL materialised views are real tables refreshed with `REFRESH MATERIALIZED VIEW
CONCURRENTLY`; MySQL has none.

---

## 5. Recursive CTEs: hierarchies and series

A recursive CTE has an anchor, `UNION ALL`, and a recursive term that references the CTE
itself. Column types must match exactly between the two halves.

```sql
WITH RECURSIVE tree AS (
  SELECT u.id, u.email, 1 AS depth, ARRAY[u.id] AS path
  FROM users u JOIN user_managers m ON m.user_id = u.id
  WHERE m.manager_id IS NULL                      -- anchor: roots
  UNION ALL
  SELECT c.id, c.email, t.depth + 1, t.path || c.id
  FROM tree t
  JOIN user_managers m ON m.manager_id = t.id
  JOIN users c ON c.id = m.user_id
  WHERE t.depth < 20 AND NOT c.id = ANY(t.path)   -- cycle guard
)
SELECT depth, email, path FROM tree ORDER BY path;
```

The array path is PostgreSQL; other engines usually keep only `depth`. Use `UNION ALL`, not
`UNION`: `UNION` deduplicates and can terminate a cycle while hiding the fact that you have
one. Always add a depth limit — PostgreSQL 14+ has `CYCLE ... SET`, SQL Server defaults to 100
levels (`OPTION (MAXRECURSION 0)` disables it), MySQL defaults to `cte_max_recursion_depth`
1000, and SQLite relies on your guard.

Generating a calendar is the other classic use:

```sql
WITH RECURSIVE days AS (
  SELECT DATE '2026-01-01' AS d
  UNION ALL
  SELECT d + INTERVAL '1 day' FROM days WHERE d < DATE '2026-01-07'
)
SELECT d::date AS day FROM days;
```

---

## 6. Window functions

A window function computes across a set of rows related to the current row **without**
collapsing the result set. `PARTITION BY` resets the window; `ORDER BY` defines its order;
the frame defines which peers are included.

```sql
SELECT o.id, o.user_id, o.order_date, o.total,
  row_number() OVER (PARTITION BY o.user_id ORDER BY o.order_date, o.id) AS rn,
  rank()       OVER (PARTITION BY o.user_id ORDER BY o.total DESC) AS rnk,
  dense_rank() OVER (PARTITION BY o.user_id ORDER BY o.total DESC) AS drnk,
  ntile(4)     OVER (ORDER BY o.total DESC) AS quartile,
  lag(o.total)  OVER (PARTITION BY o.user_id ORDER BY o.order_date, o.id) AS prev_total,
  lead(o.total) OVER (PARTITION BY o.user_id ORDER BY o.order_date, o.id) AS next_total,
  first_value(o.total) OVER (PARTITION BY o.user_id ORDER BY o.order_date, o.id
    ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) AS first_total,
  last_value(o.total)  OVER (PARTITION BY o.user_id ORDER BY o.order_date, o.id
    ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) AS last_total
FROM orders o;
```

| Function | Answers | Ties |
| --- | --- | --- |
| `row_number()` | Unique position within partition | Arbitrary unless ORDER BY is unique |
| `rank()` | Competition ranking | Ties share rank, next rank skips (1,1,3) |
| `dense_rank()` | Dense ranking | Ties share rank, no gap (1,1,2) |
| `ntile(n)` | Split into n near-equal buckets | Buckets differ by at most one row |
| `lag/lead(expr, offset, default)` | Previous/next row value | Requires deterministic ORDER BY |
| `first_value/last_value` | Endpoint of the frame | Depends entirely on the frame |

Running totals and sliding frames:

```sql
SELECT order_date, total,
  sum(total) OVER (ORDER BY order_date, id ROWS UNBOUNDED PRECEDING) AS running_total,
  sum(total) OVER (ORDER BY order_date, id
                   ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS last3
FROM orders;
```

Deduplication — keep the latest event per user and kind:

```sql
WITH ranked AS (
  SELECT e.*, row_number() OVER (PARTITION BY e.user_id, e.kind
                                 ORDER BY e.event_at DESC) AS rn
  FROM events e
)
SELECT user_id, event_at, kind FROM ranked WHERE rn = 1;
-- PostgreSQL shortcut: SELECT DISTINCT ON (user_id, kind) ... ORDER BY user_id, kind, event_at DESC
```

Window functions are evaluated after `WHERE`, `GROUP BY` and `HAVING`, and before the final
`ORDER BY`. You cannot refer to `rn` in the same query's `WHERE`: wrap it in a CTE. BigQuery
and Snowflake have `QUALIFY` for this; PostgreSQL, MySQL, SQL Server and SQLite do not.

---

## 7. Gaps, islands, median, cohorts

**Gaps and islands** — find consecutive date runs. Subtract a row number from the date; a
constant difference identifies an island:

```sql
WITH daily AS (SELECT DISTINCT user_id, order_date FROM orders),
numbered AS (
  SELECT user_id, order_date,
         row_number() OVER (PARTITION BY user_id ORDER BY order_date) AS rn
  FROM daily
), grouped AS (
  SELECT user_id, order_date, order_date - (rn * INTERVAL '1 day') AS island_key
  FROM numbered
)
SELECT user_id, min(order_date) AS start_date, max(order_date) AS end_date, count(*) AS days
FROM grouped GROUP BY user_id, island_key ORDER BY user_id, start_date;
```

**Median** — inverse distribution functions, not `AVG`:

```sql
SELECT percentile_cont(0.5) WITHIN GROUP (ORDER BY total) AS median_total FROM orders;
SELECT category, percentile_disc(0.5) WITHIN GROUP (ORDER BY price) AS median_price
FROM products GROUP BY category;
```

`percentile_cont` interpolates (works on numeric), `percentile_disc` returns an actual row
value. SQL Server spells it `PERCENTILE_CONT(0.5) WITHIN GROUP (...) OVER ()` with `SELECT
DISTINCT`; MySQL has no percentile function; SQLite needs two `row_number()` ranks and an average.

**Cohort retention** — denominator is the whole cohort, numerator is distinct active users:

```sql
WITH first_order AS (
  SELECT user_id, date_trunc('month', min(order_date)) AS cohort_month
  FROM orders GROUP BY user_id
), activity AS (
  SELECT o.user_id, f.cohort_month,
    (date_part('year',o.order_date) - date_part('year',f.cohort_month)) * 12
    + (date_part('month',o.order_date) - date_part('month',f.cohort_month)) AS month_index
  FROM orders o JOIN first_order f ON f.user_id = o.user_id
), sizes AS (
  SELECT cohort_month, count(*) AS cohort_size FROM first_order GROUP BY cohort_month
), active AS (
  SELECT cohort_month, month_index, count(DISTINCT user_id) AS active_users
  FROM activity GROUP BY cohort_month, month_index
)
SELECT a.cohort_month, a.month_index, a.active_users, s.cohort_size,
       round(a.active_users::numeric / s.cohort_size, 3) AS retention
FROM active a JOIN sizes s USING (cohort_month)
ORDER BY a.cohort_month, a.month_index;
```

`date_trunc`/`date_part` are PostgreSQL; MySQL uses `DATE_FORMAT`/`TIMESTAMPDIFF`, SQL Server
`DATEDIFF`, SQLite `strftime`.

---

## 8. Window frame pitfalls

- **Default frame is `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`** when `ORDER BY` is
  present. With tied sort keys, `RANGE` includes *all* peers at the current value; `ROWS`
  includes only physical rows. Use a unique `ORDER BY` (`..., id`) or say `ROWS` explicitly.
- **`last_value()` with the default frame returns the current row.** Add
  `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`, as above.
- A window's `ORDER BY` controls the calculation; the query's `ORDER BY` controls display.
  They are independent, and the final one does not fix a nondeterministic `row_number()`.
- `ntile(n)` splits row counts, not time; with sparse months it can mislead.
- Window functions cannot appear in `WHERE`; aggregates cannot appear in a window frame offset.

---

## 9. Lab, Break it, Deliver, Self-check

### Lab

1. Compute revenue per user from `orders` and item counts from `order_items`, joined without
   fan-out; verify user 1's numbers by hand.
2. Show users with zero paid orders three ways; confirm the `ON` vs `WHERE` difference.
3. Build a country pivot of paid/pending counts and paid revenue with conditional aggregation.
4. Print the management tree with depth and cycle guard; add an intentionally cyclic row.
5. Rank orders per user with all of `row_number`, `rank`, `dense_rank`, `ntile`, `lag`, `lead`,
   `first_value`, `last_value` — explain every difference in the output.
6. Deduplicate `events` by `(user_id, kind)` keeping the latest row.
7. Find consecutive-order islands and compute monthly cohort retention.

### Break it

1. Add a second event per user and watch the fan-out `SUM` change while the true revenue does not.
2. Move the `o.status='paid'` predicate from `ON` to `WHERE` and count the lost users.
3. Remove the depth guard from the recursive CTE after inserting a cycle; observe the runaway.
4. Replace `ROWS` with `RANGE` in the sliding total and add duplicate `order_date` values.
5. Compute retention with a row count instead of `count(DISTINCT user_id)` and explain the drift.

### Deliver

- [ ] One `.sql` file with all seven lab queries, runnable against the Week 1 seed
- [ ] A short note on the grain of every CTE
- [ ] Before/after output for each broken variant
- [ ] A table of which window functions change under ties, with example rows
- [ ] Dialect notes for `FILTER`, `MATERIALIZED`, recursive limits and percentiles

### Self-check

1. Why does `count(DISTINCT o.id)` not fix an inflated `SUM(o.total)`?
2. When does a `LEFT JOIN` filter belong in `ON` rather than `WHERE`?
3. Why prefer `NOT EXISTS` over `NOT IN` for anti-joins?
4. When is a CTE actually materialised, and when would you force it?
5. Why must a recursive CTE have a depth guard even with clean data today?
6. What does `last_value()` return with the default frame, and how do you fix it?
7. In a cohort query, why is the denominator computed in a separate CTE?

### Interview answer pattern

Begin with the grain: *"One row per user, so I will pre-aggregate the one-to-many tables
before joining — otherwise the SUM is multiplied."* For `ON` vs `WHERE`: *"ON decides which
right rows join; WHERE decides which result rows survive. After a LEFT JOIN, a right-side
WHERE filter turns it into an inner join."* For windows: *"row_number breaks ties arbitrarily,
rank leaves gaps, dense_rank does not; the frame controls running totals and last_value."*
For cohorts: *"I fix the cohort at first activity, then divide distinct active users by the
cohort size."* Always end by stating the expected row count.
