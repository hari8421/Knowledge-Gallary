---
title: "Week 1 — Relational Model & Query Basics"
track: "database"
week: 1
order: 1
type: "module"
hours: 14
summary: "Tables, keys, constraints, NULL, the logical order of SELECT, joins, aggregation, set operations, and the first habits that make SQL correct."
tags: ["sql", "relational-model", "keys", "null", "joins", "aggregation", "select-order"]
---

# Week 1 — Relational Model & Query Basics

**Goal by Friday:** given a question in plain English and a five-table schema, you can write a
query that returns the right *rows* and the right *numbers*, and explain why a `LEFT JOIN`
plus a `WHERE` on the right table silently became an `INNER JOIN`.

Wrong SQL is rarely a syntax error: it is a duplicated row, a `NULL` that behaved like a
filter, or an aggregate computed earlier than you thought. Correctness comes from the
*logical* order of operations, not the order you typed the clauses.

---

## 1. Relational model vs document assumptions

| Document habit | Relational reality | Consequence |
| --- | --- | --- |
| Nest data where you use it | Normalise: one fact in one place, referenced by key | An order stores `user_id`, not a copy of the user |
| Arrays and maps in every row | Typed columns and constraints | The DB rejects invalid states instead of hoping the app does |
| Read object, mutate, write back | Set-based statements over many rows | One `UPDATE` changes a million rows atomically |
| Schema lives in application code | Schema lives in the catalogue, changed by migrations | `ALTER TABLE` is an event, not a side effect |

A relation is a *set*: no inherent row order, no duplicates unless allowed, hence `LIMIT 10`
without `ORDER BY` returns arbitrary rows. Normalisation removes update anomalies — a country
copied into 200 orders needs 200 updates and creates a window of disagreeing reports.
Denormalisation is a later, measured decision.

---

## 2. The shared sample schema

These five tables are used in all three modules. PostgreSQL-flavoured DDL:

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

Seed with predictable ids; note user 5's NULL country and the deliberate `orders.total` vs
item-sum mismatch:

```sql
INSERT INTO users (id,email,country,created_at,status) OVERRIDING SYSTEM VALUE VALUES
 (1,'ana@example.com','IN','2026-01-05','active'),
 (2,'bo@example.com','US','2026-01-05','active'),
 (3,'cy@example.com','US','2026-02-11','suspended'),
 (4,'di@example.com','DE','2026-03-01','active'),
 (5,'ed@example.com',NULL,'2026-03-01','active');
INSERT INTO orders (id,user_id,total,status,order_date) OVERRIDING SYSTEM VALUE VALUES
 (10,1,120.00,'paid','2026-01-20'), (11,1,80.00,'cancelled','2026-02-02'),
 (12,2,200.00,'paid','2026-02-14'), (13,3,50.00,'pending','2026-03-03'),
 (14,5,30.00,'paid','2026-03-10');
INSERT INTO products (id,name,category,price) OVERRIDING SYSTEM VALUE VALUES
 (1,'Keyboard','accessories',40.00), (2,'Monitor','displays',250.00);
INSERT INTO order_items (id,order_id,product_id,quantity,unit_price)
OVERRIDING SYSTEM VALUE VALUES
 (100,10,1,2,40.00), (101,10,2,1,250.00), (102,12,2,1,250.00);
INSERT INTO events (user_id,event_at,kind) VALUES
 (1,'2026-01-20 10:00:00+00','purchase'),
 (2,'2026-02-14 09:00:00+00','login'),
 (4,'2026-03-01 08:00:00+00','login');
```

**Dialects:** MySQL uses `AUTO_INCREMENT`, SQL Server `IDENTITY` (with `SET IDENTITY_INSERT
users ON`), SQLite `INTEGER PRIMARY KEY`; all accept explicit ids without PostgreSQL's
`OVERRIDING SYSTEM VALUE`.

---

## 3. DDL, DML, DQL, DCL, TCL

| Family | Meaning | Statements | Who runs it |
| --- | --- | --- | --- |
| DDL | Definition | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` | Migrations |
| DML | Manipulation | `INSERT`, `UPDATE`, `DELETE`, `MERGE` | Application writes |
| DQL | Query | `SELECT`, `WITH` | Everywhere |
| DCL | Control | `GRANT`, `REVOKE` | DBAs |
| TCL | Transactions | `BEGIN`, `COMMIT`, `ROLLBACK`, `SAVEPOINT` | App transaction boundaries |

```sql
BEGIN;
INSERT INTO orders (user_id,total,status,order_date) VALUES (2,15.00,'pending',CURRENT_DATE);
UPDATE users SET status='suspended' WHERE id=3;
COMMIT;  -- ROLLBACK would undo both; SAVEPOINT s1 lets you undo part of a transaction
GRANT SELECT ON orders TO analyst;  -- DCL
```

MySQL implicitly commits `TRUNCATE`; PostgreSQL and SQL Server allow it in a transaction.

---

## 4. Keys, constraints and referential integrity

| Constraint | Guarantees | Example |
| --- | --- | --- |
| PRIMARY KEY | Unique, non-NULL row identity | `users.id`, `orders.id` |
| FOREIGN KEY | Referenced row exists, or the column is NULL | `orders.user_id` |
| UNIQUE | No two rows share the value (NULLs are not equal) | `users.email` |
| CHECK | A predicate holds for every row | `quantity > 0` |
| NOT NULL | The column is never unknown | `orders.total` |

Foreign keys enforce both directions: you cannot insert an order for a missing user, and you
cannot delete a user who still has one. The action clause decides what happens to children:

| Action | Behaviour | Use when |
| --- | --- | --- |
| `RESTRICT` / `NO ACTION` | Refuse parent delete | Orders kept for accounting (`orders.user_id`) |
| `CASCADE` | Delete children with parent | `order_items`, `events` |
| `SET NULL` | Null the child column | Child survives parent loss (column must be nullable) |

```sql
DELETE FROM users WHERE id = 1;
-- ERROR: violates foreign key constraint orders_user_id_fkey on table "orders"
ALTER TABLE events ADD CONSTRAINT events_user_time_kind_uq
  UNIQUE (user_id, event_at, kind);
```

Case-insensitive uniqueness needs an expression index: `CREATE UNIQUE INDEX users_email_lower_uq
ON users (lower(email));` (PostgreSQL, MySQL 8.0.13+, SQLite; SQL Server: computed column).

---

## 5. NULL and three-valued logic

`NULL` means *unknown*, not empty and not zero. SQL has TRUE, FALSE and UNKNOWN; `WHERE`
keeps only TRUE rows.

| Expression | Result | Expression | Result |
| --- | --- | --- | --- |
| `NULL = NULL` | UNKNOWN | `NULL IS NULL` | TRUE |
| `NULL <> 'US'` | UNKNOWN | `NOT UNKNOWN` | UNKNOWN |
| `TRUE OR UNKNOWN` | TRUE | `FALSE AND UNKNOWN` | FALSE |

```sql
SELECT email FROM users WHERE country <> 'US';          -- 3 rows; user 5 (NULL) is dropped
SELECT email FROM users WHERE country IS DISTINCT FROM 'US';  -- 4 rows
SELECT count(*) AS rows_all, count(country) AS rows_known FROM users;  -- 5, 4
```

`IS DISTINCT FROM` is PostgreSQL and SQLite 3.39+; MySQL uses `<=>`, SQL Server needs an
explicit NULL-aware comparison. `COALESCE(a,b)` returns the first non-NULL argument everywhere.

Two traps: `SUM` over an empty set is `NULL`, not `0` — use `COALESCE(SUM(x),0)`; and
`x NOT IN (a, NULL)` is never TRUE, so **`NOT IN` with any NULL returns zero rows**.

---

## 6. The logical order of SELECT

| # | Clause | Sees |
| --- | --- | --- |
| 1 | `FROM` + `JOIN` | Base and joined rows |
| 2 | `WHERE` | Joined rows, before grouping; no `SELECT` aliases |
| 3 | `GROUP BY` | Groups |
| 4 | `HAVING` | Group aggregates |
| 5 | `SELECT` | Expressions, output aliases |
| 6 | `DISTINCT` | Projected rows |
| 7 | `ORDER BY` | Output columns, aliases or positions |
| 8 | `LIMIT` / `OFFSET` | Ordered rows |

```sql
SELECT u.country, count(*) AS users, sum(o.total) AS paid_total
FROM users u
LEFT JOIN orders o ON o.user_id = u.id AND o.status = 'paid'
WHERE u.status = 'active'
GROUP BY u.country
HAVING count(*) >= 1
ORDER BY paid_total DESC NULLS LAST
LIMIT 10;
```

An alias is unusable in `WHERE` but usable in `ORDER BY`; `HAVING` cannot resurrect a row
removed by `WHERE`; `DISTINCT` precedes `ORDER BY`, so `SELECT DISTINCT kind FROM events ORDER BY
event_at` is invalid in PostgreSQL. `NULLS LAST` is PostgreSQL/SQLite; for portability use
`ORDER BY CASE WHEN x IS NULL THEN 1 ELSE 0 END, x`.

---

## 7. Joins, all of them

```sql
SELECT u.email, o.id FROM users u JOIN orders o ON o.user_id = u.id;              -- INNER
SELECT u.email, o.id FROM users u LEFT JOIN orders o ON o.user_id = u.id;         -- LEFT
SELECT u.email, o.id FROM orders o RIGHT JOIN users u ON o.user_id = u.id;        -- RIGHT
SELECT u.email, o.id FROM users u FULL JOIN orders o ON o.user_id = u.id;         -- FULL
SELECT a.email AS a_email, b.email AS b_email FROM users a JOIN users b
  ON b.created_at = a.created_at AND b.id > a.id;                                 -- SELF
SELECT u.email, d.day::date FROM users u
  CROSS JOIN generate_series(DATE '2026-01-01', DATE '2026-01-03',
                             INTERVAL '1 day') AS d(day);                          -- CROSS
```

| Join | Keeps | Row-count rule |
| --- | --- | --- |
| `INNER` | Matching pairs | ≤ left × right |
| `LEFT` | Every left row | ≥ one per left row; `IS NULL` finds the missing ones |
| `RIGHT` | Every right row | Mirror of LEFT — usually just reorder to LEFT |
| `FULL` | Both sides | Matches + left-only + right-only |
| `SELF` | One table against itself | Two aliases plus a real predicate |
| `CROSS` | Every combination | Exactly left × right; use for calendars and scaffolding |

**The most common bug:** filtering the right table in `WHERE` after a `LEFT JOIN`.
`WHERE o.status='paid'` discards NULL-extended rows and turns it into an inner join; put the
condition in `ON` to keep users without paid orders.

`FULL OUTER JOIN` does not exist in MySQL — emulate with `LEFT JOIN` `UNION ALL` anti-join.
SQLite gained `RIGHT`/`FULL JOIN` in 3.39. `generate_series` is PostgreSQL; elsewhere use a
recursive CTE or a `calendar` table.

---

## 8. Predicates, grouping and set operations

**`IN` vs `EXISTS`.** `IN` compares a value with a list; `EXISTS` asks whether a correlated
subquery returns a row. `EXISTS` can stop at the first match and optimisers rewrite it into a
semi-join, so prefer it for subqueries.

```sql
SELECT u.email FROM users u WHERE EXISTS
  (SELECT 1 FROM orders o WHERE o.user_id=u.id AND o.status='paid');

SELECT email FROM users WHERE country NOT IN (SELECT country FROM users); -- ZERO rows
SELECT u.email FROM users u WHERE NOT EXISTS
  (SELECT 1 FROM orders o WHERE o.user_id=u.id);                          -- correct anti-join
```

`NOT IN` is safe only when the subquery column is `NOT NULL`. Alternatives: `NOT EXISTS`
(best), `LEFT JOIN ... IS NULL`, or `EXCEPT` (dedupes).

**`WHERE` vs `HAVING`:** row filters go in `WHERE`, group filters in `HAVING`; `HAVING` without
`GROUP BY` treats everything as one group. **`COUNT`:**

```sql
SELECT count(*) AS all_rows, count(o.id) AS non_null_ids,
       count(DISTINCT o.user_id) AS distinct_buyers,
       count(*) FILTER (WHERE o.status='paid') AS paid_rows FROM orders o;
```

`FILTER` is PostgreSQL and SQLite 3.30+; MySQL/SQL Server use
`SUM(CASE WHEN o.status='paid' THEN 1 ELSE 0 END)`.

**`GROUP BY`:** every selected expression must be a grouping key or aggregate. PostgreSQL
allows columns functionally dependent on a grouped primary key (`GROUP BY u.id`, select
`u.email`); SQLite returns an arbitrary value for non-grouped columns — never rely on it.

**`UNION` vs `UNION ALL`:** `UNION` removes duplicates (distinct + sort); `UNION ALL` keeps
them and is faster. Use `ALL` when branches are disjoint or duplicates are the answer.
Branches need the same column count and compatible types; `ORDER BY` belongs to the whole
compound and uses the first branch's output names:

```sql
SELECT id, email AS label FROM users
UNION ALL SELECT id, name FROM products
ORDER BY label;
```

`EXCEPT` is standard set difference; `EXCEPT ALL` is PostgreSQL only.

**Interview traps:** `COUNT(*)` vs `COUNT(col)`; `SUM` inflated by a one-to-many join;
`LEFT JOIN` + right-table `WHERE`; `NOT IN` with NULL; `LIMIT` without `ORDER BY`; joining on
email instead of a key; `DISTINCT` removes whole rows, not chosen columns.

---

## 9. Lab, Break it, Deliver, Self-check

### Lab

Run the DDL and seed; answer each question with one query. Check row counts before values.

1. Every user with their order count, including zero-order users.
2. Users with no paid order, written three ways: `NOT EXISTS`, `LEFT JOIN ... IS NULL`, `EXCEPT`.
3. Paid revenue and total order count per country in one query.
4. Pairs of users who registered on the same day.
5. All users and all orders including unmatched rows on both sides (emulate in MySQL).
6. Distinct event kinds with a count of users performing each.

### Break it

1. Move query 1's `ON` predicate into `WHERE`; name the rows that disappear.
2. Show `country <> 'US'` dropping user 5 while `IS DISTINCT FROM` keeps them.
3. Put a NULL in query 2's `NOT IN` subquery and watch every row vanish.
4. Join `orders` to `order_items` and `events`; compare `SUM(o.total)` before and after,
   then fix it with pre-aggregating CTEs.
5. Remove `ORDER BY` from a `LIMIT 5` query and run it ten times.

### Deliver

- [ ] One runnable `.sql` file: DDL, seed, six labelled answers
- [ ] Expected row count noted beside each answer
- [ ] Written explanation of the three broken variants and their fixes
- [ ] A `dialect.md` of MySQL/SQL Server/SQLite differences
- [ ] Actual output pasted under each query

### Self-check

1. Why is `NULL = NULL` not TRUE, and what do you use instead?
2. Which clause filters groups, and what happens to rows removed earlier?
3. When does a `LEFT JOIN` secretly become an `INNER JOIN`?
4. Why can `NOT IN (subquery)` return zero rows?
5. Which of `UNION` and `UNION ALL` for a combined feed, and why?
6. What does `count(o.id)` ignore that `count(*)` counts?

### Interview answer pattern

Start with the shape: *"All users means a LEFT JOIN; the status filter goes in ON or I lose
unmatched users."* For filtering: *"WHERE removes rows before grouping, HAVING removes groups
after."* For NULL: *"Comparisons yield UNKNOWN, which WHERE drops; I use IS NULL / IS DISTINCT
FROM, and NOT EXISTS instead of NOT IN over a nullable column."* For aggregation, ask the
grain: *"I check for one-to-many joins before I SUM, and pre-aggregate each branch when two
of them meet."* Close with a row-count sanity check.
