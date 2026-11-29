---
title: "Database & SQL — Start Here"
track: "database"
week: 0
order: 0
type: "overview"
hours: 2
summary: "A 7-week path from correct SQL to safe, fast data systems: query craft, window functions, indexes, transactions, schema design, distributed data, and a SQL coding round."
tags: ["database", "sql", "postgres", "indexes", "transactions", "schema-design", "interview"]
---

# Database & SQL — Start Here

**Who this is for.** Developers who can write `SELECT` but cannot yet explain why a query is
slow, why a transaction misbehaves, or why a schema change took production down. This is the
**data** path: it sits alongside the [`Java Developer`](../Java%20Developer) and
[`Spring Boot Developer`](../Spring%20Boot%20Developer) tracks and is useful for backend,
analytics, and system-design interviews.

**What you will be able to do.** By the end you can write a correct analytical query under
time pressure, read an execution plan, choose an index deliberately, reason about isolation
and MVCC, design a schema that survives migrations, and explain the trade-offs behind
replication and sharding.

> **Dialect note.** Examples use **PostgreSQL 16+** because it is the most common teaching
> target and has excellent introspection tools. Where MySQL, SQL Server, or SQLite differ in
> a way that changes the answer, the modules say so explicitly. The concepts are portable;
> the syntax is not always.

---

## The version landscape (November 2026)

| Engine | What it is good for | What to know |
| --- | --- | --- |
| **PostgreSQL 16/17** | Default choice for new relational work | MVCC, rich indexes, `EXPLAIN ANALYZE`, JSONB, RLS |
| MySQL 8 / MariaDB | Very common in existing services | `EXPLAIN`, InnoDB locks, different default isolation |
| SQL Server | Enterprise Microsoft stacks | `TOP`, `FORMAT`, `FOR JSON`, execution plans in SSMS |
| SQLite | Tests, local tools, embedded apps | No server, no `TRUNCATE`, limited concurrency |

**Learn one properly.** PostgreSQL is the recommended target here: once you understand its
plans and isolation behaviour, switching engines is a syntax-and-defaults exercise.

---

## The 7-week map

### Week 1 — Relational model & query basics
Tables, keys, constraints, NULL and three-valued logic, logical `SELECT` order, joins,
aggregation, and set operations.
- **Lab:** build a small e-commerce schema and answer twelve "correctness trap" queries.
- **Why first:** most wrong answers in SQL interviews come from row counts and NULLs, not from
  exotic features.

### Week 2 — Joins, CTEs & window functions
Join fan-out, conditional aggregation, recursive CTEs, ranking, running totals, gaps and
islands, medians, and cohort retention.
- **Lab:** a retention and streak report written without a single correlated subquery.
- **Why:** window functions are the clearest line between average and strong SQL candidates.

### Week 3 — Indexes & query plans
B-tree internals, `EXPLAIN ANALYZE`, composite/covering/partial indexes, sargability, stale
statistics, and a repeatable slow-query method.
- **Lab:** take a deliberately bad query from sequential scan to index scan and prove the
  improvement with measured timings.
- **Why:** "add an index" is not an answer. Knowing which index, and what it costs, is.

### Week 4 — Transactions & concurrency
ACID, isolation anomalies, MVCC, row locks, deadlocks, optimistic vs pessimistic concurrency,
short transactions, and two-phase commit.
- **Lab:** reproduce a lost update and a deadlock, then fix both.
- **Why:** correctness under concurrency is where database knowledge becomes engineering.

### Week 5 — Schema design & migrations
Normalization, denormalization, keys, constraints, many-to-many and hierarchical data,
temporal tables, multi-tenancy, and expand-and-contract migrations.
- **Lab:** migrate a schema with zero downtime while two application versions are running.
- **Why:** schemas are contracts with time in them, not just tables in a file.

### Week 6 — Scaling & distributed data
Replication, read replicas, partitioning, sharding, CAP, consistency models, quorum writes,
distributed SQL, pooling, and caching.
- **Lab:** design a sharded schema, then write the failure review for a replica-lag incident.
- **Why:** this is the level expected in senior backend and system-design interviews.

### Week 7 — SQL programming round
SQL coding problems by pattern: top-N per group, running totals, deduplication, gaps and
islands, funnels, pivots, recursive CTEs, anti-joins, percentiles, and cohorts.
- **Lab:** solve twelve problems against PostgreSQL with a time limit and explain each grain.
- **Why:** SQL rounds test correctness under NULLs and ties as much as syntax.

### Projects
See `projects.md` — a query-tuning notebook, a migration plan, a concurrency incident report,
and a capstone design review.

---

## How to answer database interview questions

Use the same shape in every round:

1. **State the decision.** What would you choose, and why?
2. **State the guarantee.** What does the database actually promise?
3. **State the failure mode.** What breaks under load, concurrency, or deployment?
4. **Say the assumption out loud.** Row counts, NULL handling, tie-breaking, freshness,
   dialect — these are usually the hidden points.

> The phrase that scores: **"answer the decision, the guarantee, and the failure mode."**

---

## Working rhythm

| Block | Time | What you do |
| --- | --- | --- |
| Read | 45 min | One section, notes only |
| Run | 45 min | Execute every query against a local PostgreSQL |
| Break | 30 min | Remove the index, change the isolation level, force the race |
| Explain | 15 min | Say the answer out loud without looking |
| Commit | 10 min | Push the SQL and the measurements |

**Rule:** never study a query you have not run. The optimiser is a better teacher than a blog
post, and it does not care what the answer key says.

---

## Sources used for this revision (checked 29 Nov 2026)

The questions and failure modes in this path reflect current interview guides and reference
material, then rewritten as hands-on labs:

- [SQL interview questions: window functions, optimization, advanced queries](https://techinterview.org/post/3233460377/sql-interview-questions-2026-window-functions-optimization-and-advanced-queries) — 2026 guide, especially the window-function and EXPLAIN sections.
- [Advanced SQL interview questions](https://sql-easy.com/learn/advanced-sql-interview-questions) — 29 advanced questions on ranks, streaks, hierarchies, plans, and isolation.
- [SQL interview questions and answers](https://sqlabhub.com/blog/sql-interview-questions) — 123 questions with real outputs and dialect notes.
- [Database systems staff-level interview questions](https://cpbrucemeena.github.io/interview-prep/cs-interview/database-systems/INTERVIEW_QUESTIONS) — storage, MVCC, isolation, sharding, locking, migrations, pooling.

---

## How to use this platform

- The left rail is the curriculum, in order. Progress is stored in your browser.
- Every module ends with a **Lab**, **Deliverable**, and **Self-check**.
- The markdown in this folder is the source of truth — edit it, keep it as your notes.
