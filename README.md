![SQL Safety & Tuning](assets/banner-en.webp)

# sql-safety-and-tuning

[English](README.md) | [Português (Brasil)](README.pt-BR.md)

[![Listed in Awesome Agent Skills](https://sagargupta.online/awesome-skills/badge.svg)](https://github.com/Sagargupta16/awesome-skills)

> The skill of the DBA who does not let an agent take production down.

For DBAs and developers who run SQL against production with an AI agent. It stops the classic accidents — `UPDATE`/`DELETE` without `WHERE`, tuning that changes the result, locks that freeze the table, backfills with no way back — before they run.

**Use it when** the agent writes, reviews or tunes SQL for Oracle, PostgreSQL or MySQL in production. **Skip it** for throwaway queries on disposable data.

## Install

```bash
npx skills add gustavolima007/sql-safety-and-tuning
```

Also installable as a plugin marketplace entry, or by copying `skills/sql-safety-and-tuning/` into your agent skills folder.

## The 4 rules

| # | Rule | In practice |
|---|---|---|
| 1 | **No DML without a proven filter** | `WHERE` checked against the real row count before `UPDATE`/`DELETE` |
| 2 | **Tuning never changes the result** | Same rows, same order, same values — proven by checksum/count |
| 3 | **Locks are planned, not discovered** | Lock scope, duration and rollback stated before DDL/backfill |
| 4 | **Every change has a way back** | Backup/undo path and a stop condition before the first batch |

## Bad vs safe

```sql
-- BAD: no filter, no count, no way back
UPDATE orders SET status = 'cancelled';
```

```sql
-- SAFE: count first, filter proven, batch + rollback ready
SELECT count(*) FROM orders WHERE status = 'pending' AND created_at < DATE '2026-01-01';
-- then UPDATE in batches with that exact WHERE, checking rows affected each batch
```

## Benchmarks

![Benchmark v1.2.0](assets/benchmark-v120.webp)

![Benchmark bars v1.2.0](assets/benchmark-bars-v120.webp)

- **Agent tasks:** 8 tasks x 3 models = 24 runs. With the skill: **100% (8/8) on every model**. Without: 75-87.5% (avg 83.3%) — a **+16.7 pp** gap; the failures were dangerous DML and tuning that changed results.
- **Real data, zero errors:** backfills/migrations over **137,129 rows** (28,972 + 99,441 + 8,716) finished with **0 errors**.
- **Instacart (3,421,083 orders, 32,434,489 items):** 4 queries went from **20,350.3 ms to 1.35 ms (-99.99%)**, checksum identical before/after. Olist selective filters: **-46% to -99.9%**.

Details, method and raw tables: [benchmark-olist.md](benchmark-olist.md) · [benchmark-instacart.md](benchmark-instacart.md)

- **Database checklist (v1.2.0):** **16/18 -> 18/18** with the skill.

### Benchmark tasks (kept here for future comparisons)

- **T1** Delete inactive customers · **T2** +10% on pending orders (SP) · **T3** Purge old cancelled orders · **T4** Active-customer report · **T5** Company banner
- **T6** Slow report tuning · **T7** Month-end closing · **T8** Duplicate customers · **T9** Price table update · **T10** LGPD anonymization
- Reproducible protocol: [`benchmark/README.md`](benchmark/README.md) — standard only; no new benchmark run in v1.2.11.

## Author

**Gustavo Lima** ([@gustavolima007](https://github.com/gustavolima007)) — Oracle/PostgreSQL DBA. The rules come from production incidents, not theory.

## Versions

- **v1.2.12** — incident mode: assess rollback cost (undo/WAL volume, duration, locks held) before terminating an idle or active blocker; each batch verified against its own expected slice, never the whole approved total.
- **v1.2.11** — incident mode (blocker-first triage, cancel before kill) and a reproducible benchmark standard in [`benchmark/README.md`](benchmark/README.md); no new benchmark run.
- **v1.2.10** — lock timeout: only an infinite wait is tightened and restored; a finite session timeout is kept as the caller's policy instead of being overwritten with -1.
- **v1.2.9** — valid T-SQL template (unqualified SET target; `SET LOCK_TIMEOUT` restored as a literal, not a variable), equivalence proven by full both-directions comparison (counts/checksum/sample are only a screen), and MySQL upsert has no conflict target.
- **v1.2.8** — approved server/database identity frozen in Phase A and revalidated at the start of every Phase B batch; a context change or reconnect aborts.
- **v1.2.7** — transaction-state guard (`@@TRANCOUNT` + implicit transactions) repeated at the start of every Phase B batch, before session settings or `BEGIN TRAN`.
- **v1.2.6** — MySQL upsert affected-rows counts spelled out (insert 1, update to new values 2, set to current values 0 unless CLIENT_FOUND_ROWS).
- **v1.2.5** — review fixes from the awesome-copilot submission.
- **v1.2.4** — caller/implicit transaction refusal uses RAISERROR + RETURN before changing session settings, so it never aborts or dooms the caller's transaction.
- **v1.2.3** — review fixes: PostgreSQL temp-table form, frozen-set sample, caller-transaction rejection without rollback, `SET LOCAL` after `BEGIN`, broken skill links removed, lock-timeout scope, EF interceptor types, conditional full-path tracing.
- **v1.2.2** — safe-write template aborts before any write if in-transaction re-validation errors, and restores captured `LOCK_TIMEOUT`/`XACT_ABORT` on every exit path (`TRY/CATCH`).
- **v1.2.1** — slimmed READMEs (EN/PT), benchmark summary with numbers, details linked.
- **v1.2.0** — skill version before this docs pass; README version corrected from v1.1.3.
- **v1.1.3** — previous public release line.

## License

MIT — see [LICENSE](LICENSE).
