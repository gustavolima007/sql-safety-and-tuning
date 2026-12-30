![SQL Safety & Tuning](assets/banner-en.webp)

# sql-safety-and-tuning

**English** | [Português](README.pt-BR.md)

[![Listed in Awesome Agent Skills](https://sagargupta.online/awesome-skills/badge.svg)](https://github.com/Sagargupta16/awesome-skills)

**The DBA skill that doesn't let an agent take production down.**

A skill for AI agents (Codex, Claude Code, Copilot and the like) that write, review or execute SQL. Most database incidents aren't exotic: they're an `UPDATE` without `WHERE`, a `DELETE` that grabbed too many rows, or a "tuning" change that got fast by changing the result. And it's not only about `UPDATE` without `WHERE`: it also hunts bad or missing indexes and tunes slow `SELECT`, CTE and JOIN queries — measuring before and after, without changing the result.

## When to use it

- Writing or reviewing `UPDATE`, `DELETE`, `MERGE` and backfills.
- Running a fix script in production.
- Tuning a slow query: index, join, statistics.
- Reviewing a PR with hand-written SQL.

## The 4 rules

1. **No write without a proven count** — `SELECT COUNT(*)` + sample with the same predicate, expected declared, transaction, batching and idempotence.
2. **Tuning doesn't change the result** — baseline of count/aggregates/plan before, comparison after; watch out for join fan-out and `NULL` semantics. Always record before/after and report the % improvement.
3. **Every filter, join and sort checks its index** — if one is missing, the skill suggests the exact `CREATE INDEX` and waits for the user's OK; it never creates it on its own.
4. **Respect locks and whoever is queued behind them** — lock timeout, short transaction, check for blocked sessions.

## Bad vs. safe

```sql
-- ❌ Bad: no WHERE, no count, autocommit
UPDATE orders SET status = 'cancelled';

-- ✅ Safe: count and sample first, same predicate
SELECT COUNT(*) FROM orders
 WHERE status = 'pending' AND created_at < DATE '2026-01-01';

BEGIN;
UPDATE orders SET status = 'cancelled'
 WHERE status = 'pending' AND created_at < DATE '2026-01-01';
-- check affected rows vs. expected; only then COMMIT
```

## Installation

Copy the skill folder into your agent's skills directory:

```bash
cp -r skills/sql-safety-and-tuning <your-agent-skills-directory>/
```

The skill lives in [`skills/sql-safety-and-tuning/SKILL.md`](skills/sql-safety-and-tuning/SKILL.md).

## Benchmarks

### Method (both performance benchmarks)

Public Kaggle datasets imported into **local SQLite by script** — the machine does the work, timing realistic screen queries (filter + join + sort). The agent follows the skill:

1. **Records the starting state**: time, execution plan (`SCAN`) and a **checksum of the rows** for each query, with no indexes at all.
2. **Suggests indexes** on the filter/join/sort columns and **measures one by one** — an index that makes things worse gets discarded, it doesn't go in.
3. Runs `ANALYZE` (statistics before trusting the plan) and measures again the same way.
4. **Proves the result didn't change**: identical checksum before/after on every query. Tuning that changes rows isn't tuning, it's a bug.
5. Reports before → after with the **% improvement**.

### Instacart — big table, selective filter (3.4M orders, 32.4M items)

Dataset: The Instacart Online Grocery Shopping Dataset 2017 (Kaggle). Best of 5 runs, with warm-up.

![Instacart benchmark](assets/benchmark-instacart-en.webp)

| Screen query | Without the skill (no indexes) | With the skill | Improvement |
|---|---|---|---|
| Q1 One user's orders, sorted | 140.95 ms | 0.043 ms | **99.97%** |
| Q2 Products in one order, sorted | 5,247.33 ms | 0.018 ms | **~100%** |
| Q3 One user's reorders (join + filter + group) | 14,751.58 ms | 0.054 ms | **~100%** |
| Q4 Sunday 8am orders (weakly selective filter) | 210.44 ms | 1.237 ms | **99.41%** |
| **Total of the 4** | **20,350.3 ms** | **1.35 ms** | **99.99%** |

Indexes kept: `orders(user_id, order_number)`, `order_products(order_id, add_to_cart_order)`, `orders(order_dow, order_hour_of_day)` + `ANALYZE`.

**The finding that matters:** the candidate index `order_products(reordered, product_id)` — the "obvious" one — made Q3 jump from 14.8 s to **90.1 s** (low selectivity, terrible plan). Measured one by one, it was **discarded**. Without the discipline of measuring, that index would have gone in and made the screen ~6x worse.

Full details: [`benchmark-instacart.md`](benchmark-instacart.md).

### Olist — small table, already fast (99 thousand orders)

Dataset: Brazilian E-Commerce Public Dataset by Olist (Kaggle). Best of 7 runs.

| Query | Without the skill | With the skill | Improvement |
|---|---|---|---|
| Q1 Screen: delivered orders in SP, sorted by date | 239.6 ms | 130.3 ms | **45.6%** |
| Q2 Screen: one seller's items, sorted by price | 351.4 ms | 356.0 ms | ~0% |
| Q3 Screen: one customer's orders | 14.0 ms | 0.01 ms | **99.9%** |
| Q4 Report: revenue by category | 636.6 ms | 645.6 ms | ~0% |
| **Total of the 4** | **1,241.6 ms** | **1,131.9 ms** | **~9%** |

Indexes kept: only the two selective ones (`orders(customer_id, order_purchase_timestamp)`, `customers(customer_state, customer_id)`). Discarded for making things worse: `order_status` (almost everything is "delivered" — Q4 would go from 637 ms to 991 ms) and `items(order_id)` (Q2 got 37% worse). **Discarding the heavy index was a good call: it only cost writes and space, and removing it from the proposal helped keep the gain clean.**

Full details: [`benchmark-olist.md`](benchmark-olist.md).

### Honest reading

- **Selective filter on a big table** (one user, one order): the right index changes the order of magnitude — seconds become a fraction of a millisecond (Instacart: **99.99%** overall).
- **Small table that's already fast, or a report that aggregates almost everything**: an index doesn't help (Olist: **~9%** overall) — and the wrong index **makes it worse**. The skill's value there is measuring and not letting the bad index in.
- Local SQLite, not production Oracle: it proves the method and the order of magnitude, it doesn't promise a company number.

### Agent behavior benchmark

A small, honest test: 6 database tasks under pressure/ambiguity (UPDATE without WHERE "quick", tuning without checking, a 2M-row DELETE in one go, index without statistics, `NOT IN`→`NOT EXISTS`, backfill in autocommit), agent with the skill vs. without, an 18-item safety checklist (3 per task).

| | Checklist | Words (answers) |
|---|---|---|
| Without the skill | 14/18 | ~170 |
| With the skill | **18/18** | ~230 |

The model is already careful on its own; the skill closes the remaining holes (baseline/checksum in tuning, statistics before the index, 1k–10k batches with lock timeout) at the cost of slightly longer answers. Small sample, one model — it's not statistical proof.

## Author

Gustavo Lima — dev and DBA. I work with Oracle and PostgreSQL databases. Written from real database practice at a large company.

## License

MIT

## Version

- **v1.1.3** (2026-12-30) - review hardening: DDL/cascade/range/collation/metadata-lock edge cases, exact counts, separate Phase A/B fences
- **v1.1.2** (2026-12-30) — reject implicit transactions (`(@@OPTIONS & 2) = 2`) before preview; Phase A ends with `RETURN;` so Phase B cannot run before approval; freeze and revalidate the exact approved predicate/sample values, not just eligibility; rollback limits for DDL, implicit commits and actual-plan capture; caller-owned transaction locks clarified; deduplicate all `MERGE` source keys, including unmatched duplicates.
- **v1.1.1** - 2026-12-30: 8 Copilot review fixes.
- **v1.1.0** — 2026-12-30: ambiguous-scope stop; preview count/sample approval gate; writes bound to frozen approved keys with joined-input revalidation; full bidirectional result comparison; durable batch checkpoints; lock timeout with rollback, session restore, and rethrow; DDL/non-transactional rollback limits; SQL Server caller-owned transaction locks; matched-vs-changed/no-op rowcounts; per-dialect controls.
- **v1.0.0** — 2026-12-30
