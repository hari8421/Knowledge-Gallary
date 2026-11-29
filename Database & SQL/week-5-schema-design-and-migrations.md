---
title: "Week 5 — Schema Design & Migrations"
track: "database"
week: 5
order: 5
type: "module"
hours: 16
summary: "Normalization, denormalization, keys and constraints, many-to-many and hierarchical data, temporal tables, multi-tenancy, naming, and safe expand-and-contract migrations."
tags: ["schema-design", "normalization", "constraints", "hierarchies", "temporal-data", "multi-tenancy", "migrations"]
---

# Week 5 — Schema Design & Migrations

**Goal by Friday:** take a changing requirement, design a schema whose constraints enforce it,
and ship the migration while two application versions run — no downtime, no lost writes.

**Why this module matters:** a query can be rewritten in an afternoon; a schema is a contract
with time in it. The question is never "is this normalized?" but "what does this shape
guarantee, and what does it cost to change?"

> **Dialect note.** PostgreSQL 16+; MySQL/SQL Server differences are noted where they change
> the migration procedure.

---

## 1. Concepts (5 h)

### 1.1 1NF through BCNF

Schema: `users(id, email, country, created_at, status)`, `orders(id, user_id, total, status,
order_date)`, `order_items(id, order_id, product_id, quantity, unit_price)`,
`products(id, name, category, price)`, `events(user_id, event_at, kind)`.

| Form | Rule | Violation → fix |
| --- | --- | --- |
| **1NF** | One value per cell | `orders.product_ids='1,2,3'` → `order_items` rows |
| **2NF** | 1NF + full dependency on the key | In `(order_id, product_id)`, `products.name` depends only on `product_id` → put it in `products` |
| **3NF** | 2NF + no dependency between non-key columns | `users.country_name` from `users.country` → `countries` table |
| **BCNF** | Every determinant is a candidate key | `assignments(course, instructor)` with `instructor → course`, instructor not a key → split |

The nuance: `order_items.unit_price` deliberately breaks a naive 3NF reading. It is a
**historical snapshot** of `products.price` at order time, not a duplicate of current state.
Joining to `products.price` would silently rewrite old orders. Normalize current facts;
snapshot facts that must never change. Default to 3NF/BCNF, then denormalize with a named
reason and a named refresh mechanism.

### 1.2 When denormalization is right

| Situation | Pattern | Refresh | Cost |
| --- | --- | --- | --- |
| Aggregate on every read | `users.order_count`, `orders.total_cents` | Same transaction as child write, or trigger | Drift if a writer bypasses it |
| Read-heavy feed | Materialized view / projection | `REFRESH MATERIALIZED VIEW CONCURRENTLY` or CDC | Staleness window |
| Historical truth | Snapshot column (`unit_price`) | Never | None |
| Search/analytics | Separate read model | Outbox + CDC | Eventual consistency, reconciliation |

Rule: **one writer owns each derived value.** If two code paths can set it, it is not derived.

### 1.3 Keys

| | Surrogate (`BIGINT`/UUID `id`) | Natural (`email`, country code) |
| --- | --- | --- |
| Stability | Never changes; ideal FK target | Emails get changed or reassigned |
| Correctness | Needs `UNIQUE` on the real identifier | Uniqueness comes free |
| Storage | 8 bytes if identity; UUID v4 is wide and random in a B-tree | Often short and readable |
| Use for | Default entity keys | Small immutable standard codes |

```sql
CREATE TABLE users (
  id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  email CITEXT NOT NULL UNIQUE,               -- PostgreSQL extension; MySQL uses a collation
  country CHAR(2) NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  status TEXT NOT NULL DEFAULT 'active'
);
```

UUID v7 is time-ordered and avoids v4's B-tree locality problem. `CITEXT` makes comparisons
case-insensitive everywhere — know that before enabling it.

### 1.4 Constraints instead of application checks

```sql
ALTER TABLE orders ADD CONSTRAINT fk_orders_user
  FOREIGN KEY (user_id) REFERENCES users(id)
  ON DELETE RESTRICT ON UPDATE CASCADE;
ALTER TABLE users ADD COLUMN default_order_id BIGINT;
ALTER TABLE users ADD CONSTRAINT fk_users_default_order
  FOREIGN KEY (default_order_id) REFERENCES orders(id)
  DEFERRABLE INITIALLY DEFERRED;
CREATE DOMAIN country_code AS CHAR(2) CHECK (VALUE ~ '^[A-Z]{2}$');
ALTER TABLE orders ADD CONSTRAINT ck_orders_total CHECK (total >= 0);
ALTER TABLE orders ADD CONSTRAINT ck_orders_status
  CHECK (status IN ('pending','paid','shipped','cancelled'));
```

| FK action | Meaning | Use |
| --- | --- | --- |
| `RESTRICT` | Refuse parent delete | Users with orders: define account closure |
| `CASCADE` | Delete children | `order_items`, owned by the order |
| `SET NULL` | Null the reference | Optional assignee |
| `SET DEFAULT` | Placeholder | Move rows to "unknown" |

`DEFERRABLE INITIALLY DEFERRED` allows mutual references within one transaction (checks run
at `COMMIT`); MySQL parses but ignores it for InnoDB, SQL Server has no equivalent. On a large
table add checks as `NOT VALID`, then run `VALIDATE CONSTRAINT` separately. MySQL enforces
`CHECK` from 8.0.16; older versions ignored it; SQL Server always enforced it.

### 1.5 Many-to-many

```sql
CREATE TABLE product_tags (
  product_id BIGINT NOT NULL REFERENCES products(id) ON DELETE CASCADE,
  tag_id BIGINT NOT NULL REFERENCES tags(id) ON DELETE CASCADE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (product_id, tag_id)     -- uniqueness + index for tags of a product
);
CREATE INDEX idx_product_tags_tag ON product_tags (tag_id, product_id);
```

The composite PK enforces "no duplicate tag" and serves one direction; the reverse lookup
needs its own index — the most common omission. Relationship attributes (`quantity`,
`unit_price`) live on the junction row, exactly as in `order_items`.

### 1.6 Hierarchies

Extend the schema with `categories(id, parent_id, name)`.

| Model | Read | Write |
| --- | --- | --- |
| **Adjacency list** (`parent_id` self-FK) | Recursive CTE per subtree | Cheap insert/move |
| **Materialized path** (`/1/4/17/`) | Prefix index lookup | Moving a subtree rewrites descendants |
| **Closure table** (`ancestor, descendant, depth`) | One indexed join, no recursion | Many rows per insert |

```sql
WITH RECURSIVE tree AS (
  SELECT id, parent_id, name, 0 AS depth FROM categories WHERE id=4
  UNION ALL
  SELECT c.id, c.parent_id, c.name, t.depth+1
  FROM categories c JOIN tree t ON c.parent_id=t.id
)
SELECT * FROM tree ORDER BY depth, name;

SELECT c.id, c.name, cc.depth FROM category_closure cc
JOIN categories c ON c.id=cc.descendant
WHERE cc.ancestor=4 ORDER BY cc.depth;
```

Default to adjacency list; add closure only for subtree-heavy reads. Guard against cycles
with `CHECK (id <> parent_id)` and a descendant check on `parent_id` changes.

### 1.7 Temporal tables / SCD type 2

```sql
CREATE TABLE user_status_history (
  user_id BIGINT NOT NULL REFERENCES users(id),
  status TEXT NOT NULL,
  valid_from TIMESTAMPTZ NOT NULL,
  valid_to TIMESTAMPTZ,
  PRIMARY KEY (user_id, valid_from),
  CHECK (valid_to IS NULL OR valid_to > valid_from)
);
CREATE VIEW current_user_status AS
  SELECT * FROM user_status_history WHERE valid_to IS NULL;

SELECT status FROM user_status_history
WHERE user_id=7 AND valid_from <= $1 AND (valid_to > $1 OR valid_to IS NULL);
```

On each new status, close the open row (`SET valid_to=now() WHERE valid_to IS NULL`) in the
**same transaction**. PostgreSQL can enforce non-overlap with a `btree_gist` exclusion
constraint on `tstzrange(valid_from, valid_to)`; concurrent closes otherwise both succeed.
Bitemporal tables add *transaction time* (when we recorded it) to *valid time* (when it was
true) — build only when audit requires it.

### 1.8 Soft delete

```sql
ALTER TABLE orders ADD COLUMN deleted_at TIMESTAMPTZ;
CREATE UNIQUE INDEX uq_orders_active ON orders (user_id, order_date)
  WHERE deleted_at IS NULL;
```

You gain undelete and an audit trail; you pay with `WHERE deleted_at IS NULL` on every query,
partial unique indexes, FKs that still point at "deleted" rows, and unbounded bloat. Use it
for user-facing recovery; use history or archive tables for compliance, and always define
retention.

### 1.9 Multi-tenancy and RLS

| Strategy | Isolation | Cost |
| --- | --- | --- |
| Shared table + `tenant_id` | Logical | Cheapest; one migration |
| Schema per tenant | Stronger | Migration fan-out |
| Database per tenant | Strongest | Operational overhead |

```sql
ALTER TABLE orders ADD COLUMN tenant_id BIGINT NOT NULL;
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;
ALTER TABLE orders FORCE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON orders
  USING (tenant_id = current_setting('app.tenant_id')::bigint)
  WITH CHECK (tenant_id = current_setting('app.tenant_id')::bigint);
SET app.tenant_id = '42';   -- per transaction, from the app; clear on pool return
```

Put `tenant_id` in every tenant-owned table **and** its primary/unique/index keys. RLS is a
safety net, not a substitute. Use a dedicated non-RLS migration role. MySQL has no RLS; SQL
Server uses `SESSION_CONTEXT()` with security policies.

### 1.10 Naming conventions

Plural snake_case tables (`order_items`); `id` for PK; singular noun + `_id` for FKs
(`orders.user_id`); index prefixes such as `idx_orders_user_id`, plus `ck_`, `fk_`, `uq_`;
`*_at` for UTC
`TIMESTAMPTZ`; integer minor units or `NUMERIC` for money, never `FLOAT`. Consistency matters
more than the specific convention — write it down once.

### 1.11 Expand → contract: zero downtime

Two app versions run at once; every step must work for **both**.

| Phase | Step | Rule |
| --- | --- | --- |
| Expand | Add nullable column / table / index | Old code unaffected |
| Backfill | Fill in small batches | New code may read it |
| Dual write | Deploy code writing old + new | Verify agreement |
| Switch reads | New version reads new column | Keep old path for rollback |
| Contract | Drop old column in a later release | Old version gone everywhere |

```sql
ALTER TABLE orders ADD COLUMN total_cents BIGINT;      -- expand
UPDATE orders SET total_cents = round(total*100)       -- backfill, loop in batches
WHERE id IN (SELECT id FROM orders WHERE total_cents IS NULL ORDER BY id LIMIT 1000);
ALTER TABLE orders ALTER COLUMN total_cents SET NOT NULL;
ALTER TABLE orders DROP COLUMN total;                  -- contract, later release

CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_orders_user_created
  ON orders (user_id, order_date DESC);
-- Cannot run inside BEGIN/COMMIT. Failures leave an INVALID index:
SELECT indexrelid::regclass FROM pg_index WHERE NOT indisvalid;
DROP INDEX CONCURRENTLY IF EXISTS idx_orders_user_created;  -- then retry
```

MySQL: `ALTER TABLE ... ALGORITHM=INPLACE, LOCK=NONE` and check the outcome. SQL Server:
`CREATE INDEX ... WITH (ONLINE = ON)`. For huge `NOT NULL` additions on PostgreSQL, add with a
constant default, backfill, add a `NOT VALID` check, validate it, then set `NOT NULL` — this
avoids a rewrite on older versions.

---

## 2. Lab — migrate a live table (3 h)

**Spec:** rename `orders.total` to integer `total_cents` with two app versions and continuous
writes.

1. Add the nullable column; backfill 1,000 rows at a time, recording batch duration and
   replication lag. Deploy v2 writing both columns. Flip reads. Only then drop `total`.
   Write a rollback note for each phase: can it be undone without data loss?
2. Add checks (`total_cents >= 0`, valid `status`), first `NOT VALID` then validated on a
   seeded large table; capture the violation errors. Try mutual references with and without
   `DEFERRABLE`.
3. Seed 12 categories three levels deep; return a subtree via recursive CTE and closure
   table with `EXPLAIN ANALYZE`. Change an order's status and write the point-in-time query.

---

## 3. Break it on purpose (1.5 h)

| Break | Symptom |
| --- | --- |
| Delete a parent under `RESTRICT` | `foreign_key_violation`; no closure flow |
| Join `products.price` for old orders | Historical totals silently change |
| `ADD CHECK ... VALIDATE` in one statement | Long exclusive lock, write outage |
| Plain `CREATE INDEX` on a busy table | Writers blocked for the build |
| `tenant_id` missing from unique index | Cross-tenant collision |
| Soft delete without partial unique index | "Deleted" row blocks reuse of the key |
| `ON DELETE CASCADE` from `users` to `orders` | Financial history erased |
| `SET NOT NULL` before backfill | Failed migration; nothing else can write |

---

## 4. Deliver

- [ ] Five-phase plan with rollback and verification queries
- [ ] Batched backfill script with measured duration and lag
- [ ] PK/FK with explicit actions, checks, domain, partial unique index
- [ ] Junction table with composite PK and reverse index
- [ ] Adjacency + closure implementations with both plans
- [ ] `user_status_history` with a point-in-time query
- [ ] RLS demo showing two tenants seeing different rows
- [ ] Naming conventions applied to every object

## 5. Self-check

1. Walk 1NF → BCNF using the sample tables. Why may `unit_price` stay?
2. Surrogate or natural key for `users.id`? Defend both, then choose.
3. When is `CASCADE` right, and when is `RESTRICT`?
4. What does deferred referential integrity buy, and who ignores it?
5. Why does the junction table need a second index?
6. Compare the three hierarchy models for a subtree-heavy workload.
7. Valid time vs transaction time?
8. What breaks if soft delete ignores unique indexes?
9. How do you add `NOT NULL` to a 500M-row table with no downtime?
10. Why can't `CREATE INDEX CONCURRENTLY` run in a transaction block?

---

## 6. Interview answer pattern

> "Decision: current state in 3NF with surrogate keys and real constraints; snapshot only
> values that must stay fixed, like `unit_price`. Guarantee: the DB rejects invalid states no
> matter which service writes, and a composite junction key prevents duplicates. Failure mode:
> a migration that backfills under a lock or assumes one app version. I ship expand/contract —
> nullable add, batched backfill, dual write, read switch, later contract — with `CONCURRENTLY`
> indexes and a rollback at every phase. Assumption: one writer per derived value and
> `tenant_id` carried by every tenant query."

Say the shape, the guarantee, then the deployment failure you designed around.
