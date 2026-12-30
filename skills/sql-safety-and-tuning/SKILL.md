---
name: sql-safety-and-tuning
description: Use when writing, reviewing, or running SQL or EF Core LINQ (including ExecuteUpdate/ExecuteDelete) that changes data (UPDATE, DELETE, MERGE, backfill) or when tuning a slow query. Not for schema migrations — use database-migrations.
---

# SQL Safety and Tuning

> Author: Gustavo Lima ([@gustavolima007](https://github.com/gustavolima007)). Canonical source: https://github.com/gustavolima007/sql-safety-and-tuning · MIT license, keep this attribution.

Most production database incidents are not exotic. They are an `UPDATE` without a
`WHERE`, a `DELETE` that matched more rows than expected, or a "tuning" change
that made the query faster by quietly returning different rows. This skill is the
discipline that prevents all three.

**Name the engine and dialect first.** Lock timeouts, rowcount semantics, DDL
transactional behavior, and locking hints differ per engine; mixing them produces
controls that look mandatory but do nothing (or the wrong thing) on the target.
State the engine/version, write every control in that dialect, and translate —
never copy — when porting:

| Control | SQL Server (T-SQL) | PostgreSQL | MySQL (InnoDB) |
| --- | --- | --- | --- |
| Lock wait timeout | `SET LOCK_TIMEOUT 2000` (milliseconds, session) | `SET lock_timeout = '2s'` (prefer `SET LOCAL`) | `SET innodb_lock_wait_timeout = 2` (seconds, session) |
| Rows reported | `@@ROWCOUNT` / `OUTPUT`: matched, including no-op writes | command tag / `RETURNING`: matched, including no-ops | `ROW_COUNT()`: *changed* by default; matched only with `CLIENT_FOUND_ROWS` |
| DDL in a transaction | Mostly transactional | Mostly transactional (exceptions exist) | DDL causes an implicit commit |

## When to use

- Writing or reviewing `UPDATE`, `DELETE`, `MERGE`, or a data backfill.
- Running a one-off fix script against production data.
- Tuning a slow query: adding an index, rewriting a join, changing statistics.
- Reviewing a PR that contains hand-written SQL.
- Writing or reviewing EF Core LINQ that writes, especially `ExecuteUpdate`/`ExecuteDelete`.

## When NOT to use

- Schema changes and online DDL — [`database-migrations`](../database-migrations).
- Application performance work outside the database — [`performance-optimization`](../performance-optimization).

## Rule 1: No write without a proven, approved row count

Before any `UPDATE`/`DELETE`/`MERGE` runs, prove how many rows it touches:

```sql
-- Phase A: preview with the exact predicate. Freeze the keys to be approved
-- (temp table same session, or durable staging with a run id).
SELECT id INTO approved_keys FROM orders
WHERE status = 'pending' AND created_at < DATE '2026-01-01';
SELECT COUNT(*) FROM approved_keys;
SELECT o.id, o.status, o.created_at FROM orders o
JOIN approved_keys k ON k.id = o.id ORDER BY o.id LIMIT 20;
-- STOP: approval gate (below). Only then Phase B: the write, joining
-- approved_keys, revalidating under lock, asserting the rowcount.
```

- **Ambiguous scope stops the write.** If the request could mean more than one
  table, environment, tenant, status, time window (which timestamp? which
  timezone? inclusive bounds?), or set of rows — "clean up the old ones", "fix
  the broken orders" — do not guess. Enumerate the plausible interpretations,
  count what each would touch, and get the intended scope confirmed. Restate it
  as an explicit predicate, environment, cutoff, and exclusions; that
  restatement is what the count and the write must match.
- **Approval gate between preview and write.** Show the count, a sample of
  actual rows (keys and columns that will change), the predicate, and the
  environment, and get explicit approval *before* opening the write
  transaction — never hold locks while waiting for a human. Approval binds to
  that exact preview: if the count, sample, predicate, or key set changes after
  approval, the approval is void; re-preview and re-approve. If you cannot
  obtain the preview (no read access, unresolved dynamic SQL, unknown inputs),
  stop and escalate instead of writing blind.
- **Bind the write to the approved keys.** Freeze the approved primary keys at
  preview time, record the approved count, and drive the write by joining to
  that frozen set — never by re-running the predicate alone, which can match
  rows inserted or changed after approval. Inside the transaction, lock and
  revalidate every approved key against the predicate; if any is missing or no
  longer qualifies, roll back and re-preview instead of writing a different
  set. Rows arriving after the freeze are a new, separately approved run.
- **Protect joined predicate inputs too.** Freezing target keys is not enough
  when eligibility depends on joined tables: a lookup row changing between
  preview and write changes what the approved keys mean. Capture the joined
  input keys and values (or row versions) the predicate relied on, lock or
  revalidate those inputs inside the write transaction in a consistent lock
  order (same order every time, to avoid deadlocks), and abort if any changed.
- **No `WHERE`, no run.** A write with no predicate is a full-table change; it
  needs explicit confirmation that the whole table is intended, in writing.
  `TRUNCATE`/`DROP TABLE` take no predicate — same gate, naming the object.
- **Predicate must be selective and literal.** `WHERE 1=1`, `WHERE id > 0`, or a
  variable that can be NULL are not predicates — they are accidents waiting for
  a parameter.
- **Expected vs. actual, with defined rowcount semantics.** Capture the
  expected count inside the transaction, under locks holding the approved set
  (a pre-`BEGIN` count can already be stale), capture the actual immediately
  after the statement (`@@ROWCOUNT` is reset by the next statement; or use
  `OUTPUT`/`RETURNING`), and roll back on mismatch. **Exclude no-ops**: engines
  differ on matched vs. actually-changed rows (see dialect table), and writing
  the value a row already has is a no-op some engines count and others don't —
  a source of false mismatch rollbacks, or of claiming rows "changed" that
  didn't. Exclude already-at-target rows with a NULL-safe inequality (`status IS NULL OR status <> 'archived'` when NULL rows should change, or `IS DISTINCT FROM` where supported; plain `<>` silently drops NULL rows, so decide NULL explicitly), or assert on
  changed keys/old values from `OUTPUT`/`RETURNING`.
- **Wrap in a transaction** when the engine allows it, verify, then commit.
  Autocommit is how a typo becomes permanent. **But rollback does not undo
  everything**: DDL in MySQL implicitly commits; `TRUNCATE`, sequences/identity
  counters, triggers with external side effects, and non-transactional engines
  or statements may survive a rollback. Verify per engine and statement before
  relying on rollback; for DDL first take a verified backup/snapshot (or rename the object to a dated holding/backup name and keep it until the change is proven), verify the restore path before running,
  name the exact object in the approval, and keep DDL out of the DML transaction.
- **Batch large writes.** 1k–10k rows per batch with a throttle; one giant
  statement holds locks, bloats undo/WAL, and cannot be stopped halfway.
- **Idempotent or resumable.** Running the script twice must not double-apply
  the change. Guard with the state you are changing (`AND status = 'pending'`).

### SQL Server write template (Phase B, after approval)

```sql
-- This template owns its transaction: refuse a caller-owned one, whose locks
-- would be held until the caller's outermost transaction ends.
IF @@TRANCOUNT <> 0
    THROW 50002, 'Refusing to run inside an existing transaction.', 1;
DECLARE @PreviousXactAbort bit =
    CASE WHEN (@@OPTIONS & 16384) <> 0 THEN 1 ELSE 0 END;
DECLARE @PreviousLockTimeout int = @@LOCK_TIMEOUT;
DECLARE @ApprovedCount int = 0; -- set from the approved preview
DECLARE @LockedCount int, @ActualCount int;
SET XACT_ABORT ON;
SET LOCK_TIMEOUT 5000;
BEGIN TRY
    BEGIN TRAN;
    SELECT @LockedCount = COUNT(*)
    FROM dbo.Orders AS o WITH (UPDLOCK, HOLDLOCK)
    JOIN #ApprovedKeys AS k ON k.Id = o.Id
    WHERE o.CreatedAt < '2026-01-01'
      AND (o.Status IS NULL OR o.Status <> N'archived');
    IF @LockedCount <> @ApprovedCount
        THROW 50001, 'Approved set changed; re-preview.', 1;
    UPDATE o
    SET Status = N'archived'
    FROM dbo.Orders AS o
    JOIN #ApprovedKeys AS k ON k.Id = o.Id
    WHERE o.CreatedAt < '2026-01-01'
      AND (o.Status IS NULL OR o.Status <> N'archived');
    SET @ActualCount = @@ROWCOUNT;
    IF @ActualCount <> @ApprovedCount
        THROW 50003, 'Rowcount mismatch; rolling back.', 1;
    COMMIT TRAN;
    SET LOCK_TIMEOUT @PreviousLockTimeout;
    IF @PreviousXactAbort = 1 SET XACT_ABORT ON; ELSE SET XACT_ABORT OFF;
END TRY
BEGIN CATCH
    IF XACT_STATE() <> 0 ROLLBACK TRAN;
    SET LOCK_TIMEOUT @PreviousLockTimeout;
    IF @PreviousXactAbort = 1 SET XACT_ABORT ON; ELSE SET XACT_ABORT OFF;
    THROW;
END CATCH;
```

**NULL is a scope decision.** `Status <> 'archived'` silently drops `NULL` rows; the template includes them explicitly because only already-archived rows are excluded. If `NULL` must be excluded, write `o.Status IS NOT NULL AND ...`, and use identical NULL handling in preview, revalidation, and write (`IS DISTINCT FROM` where supported). Do not alias the `SET` target (`SET o.Status = ...` is invalid in several dialects): qualify predicates, not the assignment target. Restore session settings (`LOCK_TIMEOUT`, `XACT_ABORT`) on both commit and rollback paths, especially on pooled connections.

- **EF Core bulk writes**: `ExecuteUpdate`/`ExecuteDelete` run as one SQL statement and bypass change tracking and the `SaveChanges` pipeline, so tracked-entity invariants do not protect you. Preview with the identical predicate (`CountAsync`, `ToQueryString`, or command logging), put soft-delete, tenant, and concurrency-token conditions explicitly in the predicate/setters, use an owned transaction when several statements must be atomic, and assert the returned affected-row count against the approved count. Do not assume a global query filter, interceptor, or cascade behavior covers a bulk statement — verify the generated SQL.
- **MERGE**: preview each branch (`WHEN MATCHED`/`NOT MATCHED BY TARGET`/`NOT MATCHED BY SOURCE`) with a `SELECT` using the same join, and check duplicate join keys: a `MERGE` matching one target row from duplicate source rows fails — on SQL Server it raises error 8672, it does not silently pick a winner. Dedupe/aggregate the source to one row per target key first, and preview that uniqueness check.

## Rule 2: Locks and blocking are part of the change

- Before running, check who holds locks on the target and who is waiting
  (`pg_stat_activity` / `pg_locks`, `SHOW ENGINE INNODB STATUS`,
  `sys.dm_exec_requests` / `sys.dm_tran_locks`). A write that queues behind a
  long transaction — and then blocks everything behind it — is an outage with
  extra steps.
- **Set an explicit lock timeout in the correct dialect and unit** (see table:
  SQL Server milliseconds, PostgreSQL `lock_timeout`, MySQL seconds) so the
  statement fails fast instead of piling up a queue.
- **Capture the session settings you change, and restore them on every exit
  path** — success, error, timeout, rollback. Record current values first
  (`SHOW lock_timeout`, `@@LOCK_TIMEOUT`, the `@@OPTIONS` XACT_ABORT bit 16384, or equivalent), prefer
  transaction-scoped settings (`SET LOCAL ...`), otherwise restore and verify
  the original values before handing the session back; a pooled connection
  returned with a 2s timeout (or timeouts disabled) silently changes the next
  borrower's behavior.
- **Lock timeouts fail the whole unit, cleanly.** On a lock timeout (SQL Server
  1222, PostgreSQL `55P03`; deadlock 1205/`40P01` is a different error), roll
  back if a transaction is still active, restore session settings, and
  **rethrow the original error** — never swallow it, never commit partial work,
  never retry in a tight loop. A retry is a new attempt of the whole unit:
  bounded, with backoff, only if idempotent, and with fresh preview/approval if
  the approved set may have changed.
- **Caller-owned transactions (SQL Server especially).** `UPDLOCK`/`HOLDLOCK`
  are held until the *outermost* transaction ends — not the batch, procedure,
  or savepoint. Batching inside a caller-owned transaction does not release
  locks between batches: they accumulate, blocking grows, escalation risk
  rises. A procedure that does not own the transaction must not `COMMIT` or
  `ROLLBACK` the caller's; use a savepoint for its own work, signal errors,
  document the contract and lock lifetime, and refuse when called with
  `@@TRANCOUNT > 0` if it was designed to batch. Real batching needs each batch
  in its own transaction boundary owned by the batching code.
- Keep transactions short. Never hold a transaction open across a network call,
  a user prompt, an approval wait, or a sleep.
- Adding an index to a hot table: use the concurrent/online variant
  (`CREATE INDEX CONCURRENTLY`, `WITH (ONLINE = ON)`) and accept its
  transaction restrictions.

## Rule 3: Backfills are migrations of data — treat them that way

- **Freeze the target keys before the first batch.** Materialize the primary
  keys the confirmed predicate selects into a staging/temp table (with the run
  id and the predicate that produced them), record the frozen count, and drive
  every batch by joining to that frozen set. Do not re-evaluate the original
  predicate per batch: the write mutates the columns the predicate reads,
  concurrent inserts keep arriving, and timestamps move — so a re-evaluated
  predicate silently changes scope mid-run, re-processes rows, or never
  terminates. If a frozen row no longer qualifies when its batch runs, skip and
  count it; do not substitute another row. Joined inputs that determined
  eligibility get the same freeze/revalidate treatment as in Rule 1.
- Write the backfill so it can be **stopped and resumed**: process in key
  ranges over the frozen keys, track the last processed key, and make each
  batch idempotent.
- **Progress must be durable, not remembered.** Persist the checkpoint — run
  id, last processed key, rows done/skipped/failed, batch count — in a table
  (or other durable store), updated **in the same transaction as the batch it
  describes**, so it can never claim work that rolled back or lose work that
  committed. A log line, in-memory counter, or shell variable is not progress:
  a crash, deploy, or connection drop must leave enough durable state to resume
  exactly where the last committed batch ended. On resume, read the checkpoint
  and reconcile it against the frozen key set before continuing.
- Verify with counts before and after: rows needing the backfill, rows done,
  rows remaining. The three numbers must reconcile.
- Watch replication lag during large backfills; throttle or pause if replicas
  fall behind the agreed budget.

## Rule 4: Prove the plan, don't guess it

- `EXPLAIN (ANALYZE, BUFFERS)` (or the engine's equivalent) on the real query
  with realistic parameters — a plan for `id = 1` says nothing about the plan
  for the tenant with 40% of the rows.
- Look for: sequential scans on large tables, row estimates off by orders of
  magnitude (stale statistics — `ANALYZE` before adding indexes), nested loops
  over big inputs, sorts spilling to disk.
- An index is not free: it slows every write and costs storage. Justify each
  one with the query it serves; drop indexes nothing uses.
- Beware parameter-sensitive plans: the same prepared statement can be fast
  for one parameter and catastrophic for another.

## Rule 5: Tuning must not change the result

A rewrite that changes semantics is not tuning, it is a bug with better latency.
This tuning scope is deliberately narrow — proving a faster query returns the
*same* result — complementing, not duplicating, general performance skills.

- **Compare the full result, not a summary of it.** Run the old and new query
  over the same snapshot and diff the complete row sets in both directions
  (`EXCEPT`/`MINUS` each way, or an equivalent full outer comparison), over
  **every** output column. Matching row counts, matching `SUM`s, or matching
  a `LIMIT 20` sample prove nothing: compensating errors keep totals equal
  while individual rows differ. Account for what set operations hide —
  duplicate multiplicity (grouped counts per row, or `EXCEPT ALL` where
  supported), `NULL`s in every column, data types and collation, and row order
  when the query has (or consumers assume) an `ORDER BY`. Any non-empty diff in
  either direction blocks the change until explained as intended.
- Classic semantic traps: `LEFT JOIN` + `WHERE` on the right table (silently
  becomes `INNER`), `NOT IN` with NULLs (returns nothing), `COUNT(col)` vs
  `COUNT(*)`, integer division, timezone-naive date truncation, `DISTINCT`
  added to hide a join fan-out.
- If the result *should* change, say so explicitly and get it reviewed as a
  behavior change, not smuggled in as tuning.

## Anti-patterns

- Running the write to "see how many rows it affects".
- Guessing which rows an ambiguous request meant instead of confirming scope.
- Opening the transaction (and taking locks) before preview approval.
- Re-running the predicate at write time instead of binding to approved keys.
- Freezing target keys but letting joined predicate inputs change unchecked.
- Swallowing a lock timeout, committing partial work, or retrying in a tight loop.
- Assuming rollback undoes DDL or non-transactional side effects on every engine.
- Batching inside a caller-owned transaction and expecting locks to release.
- Asserting rowcounts without defining matched vs. changed and excluding no-ops.
- Copying lock-timeout/rowcount controls across dialects without translating semantics.
- Re-evaluating a mutating predicate per batch instead of freezing the keys.
- Keeping batch progress in memory or logs, so a crash restarts or skips work.
- Leaving session timeout settings changed on a pooled connection.
- Declaring two queries equivalent because counts or totals match.
- `SELECT *` in production code paths; `ORDER BY RAND()`; functions on indexed
  columns in `WHERE` (`WHERE DATE(created_at) = ...`) that defeat the index.
- Offset pagination deep into a large table — use keyset pagination.
- Fixing slowness with a bigger instance before looking at the plan.

## Checklist

- [ ] Engine/dialect named; every control in that dialect, correct units/semantics
- [ ] Scope unambiguous and confirmed: table, environment, predicate, cutoff,
      exclusions restated explicitly
- [ ] Count and sample previewed; explicit approval before opening the transaction
- [ ] Approval bound to the preview; any change to count/sample/keys voids it
- [ ] Approved keys frozen; write joins the frozen set, revalidates under lock
- [ ] Joined predicate inputs captured, locked/revalidated, consistent lock order
- [ ] Expected rowcount defined (matched vs. changed), no-ops excluded,
      actual captured immediately; mismatch rolls back
- [ ] Rollback verified to cover every statement; DDL/non-transactional effects
      have their own backup/rename plan
- [ ] Caller-owned transaction contract and batch lock lifetime understood
- [ ] Target keys frozen before batching; batches join the frozen set
- [ ] Batches bounded, throttled, idempotent, and resumable
- [ ] Progress checkpointed durably in the same transaction as each batch
- [ ] Lock holders/waiters checked; explicit lock timeout set
- [ ] On lock timeout: rollback, restore session, rethrow; bounded idempotent
      retry only, with re-preview/re-approval if the set may have changed
- [ ] Original session settings captured, restored, verified on every exit path
- [ ] `EXPLAIN ANALYZE` with realistic parameters before/after
- [ ] Full result comparison (both directions, all columns, duplicates,
      NULLs, order) shows no unintended difference
- [ ] Replication lag and write amplification considered
