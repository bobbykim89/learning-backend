---
title: MVCC in Postgres; bloat and VACUUM
phase: 02-data
section: transactions-and-concurrency
status: learning
updated: 2026-12-17
---

## What it is

Multiversion concurrency control (MVCC) keeps several versions of a row at once,
so that each transaction can read the version that was current for it. In
PostgreSQL the versions live in the table itself.

**Row versions.** Every row version (a *tuple*) carries two transaction ids:
`xmin`, the transaction that created it, and `xmax`, the transaction that deleted
or replaced it, or that locked it (0 if none has). An `UPDATE` never changes a row
in place. It writes a new version and sets `xmax` on the old one. A `DELETE` only
sets `xmax`. A locker's or a rolled-back deleter's `xmax` stays set, and the row
stays visible. `ctid` is a version's physical address: page number and slot.

**Snapshots.** A snapshot records which transactions had committed when it was
taken. A version is visible to it if its `xmin` committed before the snapshot and
its `xmax`, if it deleted or replaced the row, had not. Read committed takes a snapshot per statement; repeatable read
and serializable keep one for the whole transaction
([Isolation levels](isolation-levels.md)). The consequence, in the docs' words:
"reading never blocks writing and writing never blocks reading." A reader that
meets a row being updated reads the old version without waiting. Statements that
lock the whole table are the exception: `VACUUM FULL`, below, blocks readers.

**Dead tuples and `VACUUM`.** A version whose deleting transaction committed is
dead. Once no snapshot can still see it, it is removable, but it stays where it
is, taking space, until vacuum removes it. Plain `VACUUM`:

- removes dead tuples from the table and their entries from its indexes, and
  records the space as free for new versions;
- does not give the space back to the operating system, except for empty pages at
  the end of the table;
- updates the visibility map and freezes old transaction ids (both below);
- runs alongside reads and writes. It waited for an open transaction that had run
  `CREATE INDEX` or `ALTER TABLE` on the table, and a second `VACUUM` of the same
  table waited for the first;
- tries for an exclusive lock to cut empty pages off the end of the table. With a
  reader holding the table open, it gave up after 5 s and left them in place.

`VACUUM FULL` rewrites the table into a new file without dead space, and holds an
`ACCESS EXCLUSIVE` lock while it does, so nothing can read or write the table.

**The xmin horizon.** Vacuum may remove a dead version only if every snapshot that
could still need it is gone. The oldest transaction any open snapshot still
considers running is the *xmin horizon*. Versions that died after it are dead but
not removable, which `VACUUM VERBOSE` reports as "dead but not yet removable". The
horizon is not per table: a session holding it back stops cleanup in every table
of the database. Which sessions hold it is [Long transactions](long-transactions.md).

**Autovacuum.** A background launcher vacuums and analyzes each table when enough
has changed. A table is vacuumed once its dead tuples exceed the smaller of
`autovacuum_vacuum_max_threshold` and `autovacuum_vacuum_threshold +
autovacuum_vacuum_scale_factor × reltuples`. PostgreSQL 18's defaults are 100,000,000,
50 and 0.2: on a 10,000,000-row table, about 2,000,000 dead tuples. A separate
trigger counts inserted tuples: 1,000 plus 20% of `reltuples`, scaled by the
fraction of pages not all-frozen. So a table that is only inserted into still gets
vacuumed. The docs say a conflicting
lock request interrupts autovacuum, unless it is running to prevent wraparound.

**Bloat** is the free space dead tuples leave behind. After vacuum, new versions
reuse it, so a table under steady churn settles at a size larger than its live
data. A burst (one `UPDATE` of every row, a mass delete) leaves the table that
large until a rewrite. Indexes bloat the same way.

**The visibility map** has two bits per table page: *all-visible* (every tuple on
the page is visible to every transaction) and *all-frozen*. Vacuum sets them; any
change to the page clears them. An index-only scan skips the table only for
all-visible pages ([Composite and partial indexes](../performance/composite-and-partial-indexes.md)
shows `Heap Fetches` before and after `VACUUM`), and vacuum itself skips them: in
the example below, a vacuum after a 1,000-row update scanned 17 of 743 pages.

**HOT updates.** If an update changes no indexed column and the new version fits
on the same page, PostgreSQL writes a *heap-only tuple*: no index gets a new entry,
and, per the docs, intermediate versions can be removed "during normal operation,
including `SELECT`s, instead of requiring periodic vacuum operations". A
`fillfactor` below 100 leaves room on each page for this. The measured cost of
losing HOT to an index on an updated column is in
[B-tree indexes](../performance/btree-indexes.md).

**Transaction ID wraparound.** Transaction ids are 32 bits, and PostgreSQL compares
them in a circle: about two billion are "in the past" of any given id, and two
billion "in the future". A row whose `xmin` is never revisited would one day appear
to have been created in the future, and vanish. Vacuum prevents this by
*freezing* old versions, marking them visible to everyone. If any table holds an
unfrozen id older than `autovacuum_freeze_max_age` (200,000,000 by default),
autovacuum vacuums it even when autovacuum is disabled. If that fails for long,
the docs describe warnings once the oldest id is forty million transactions from
wraparound, and then a refusal to assign new ids below three million: "database
is not accepting commands that assign new transaction IDs to avoid wraparound data
loss". Writes stop until a vacuum finishes.

How pages, the WAL and the buffer pool store all this is
[Phase 11 — Database internals](../../11-advanced/database-internals.md).

## Why it exists (what came before)

Lock-based concurrency control makes a reader take a shared lock on what it reads
and a writer an exclusive one, so a long report blocks every writer it touches,
and every writer blocks the reports. Multiversion schemes, described in database
research from the late 1970s, let a reader see an older committed version instead
of waiting.

Implementations differ in where the old versions go. Some databases update the
row in place and keep the previous version in a separate undo area, from which
readers reconstruct what they need. PostgreSQL keeps every version in the table
and indexes and cleans up later. Its updates and rollbacks are cheap, and old
versions need no reconstruction. The cost is the subject of this topic: dead
tuples, vacuum, bloat, and transaction ids that must be frozen before they wrap.

## Smallest example

Autovacuum is switched off on this table only so that the numbers stay still
between statements. Transaction ids and `ctid` values will differ on another run.
PostgreSQL 18.7, default settings otherwise.

```sql
CREATE TABLE articles (
  id    bigint PRIMARY KEY,
  title text   NOT NULL,
  views bigint NOT NULL DEFAULT 0
) WITH (autovacuum_enabled = false);
INSERT INTO articles (id, title) SELECT g, 'article ' || g FROM generate_series(1, 100000) g;

SELECT ctid, xmin, xmax, views FROM articles WHERE id = 1;
--  (0,1)    | 938 | 0 | 0
UPDATE articles SET views = views + 1 WHERE id = 1;
SELECT ctid, xmin, xmax, views FROM articles WHERE id = 1;
--  (735,41) | 939 | 0 | 1       a new version, on the last page
```

The new version landed on the last page; the old one, at `(0,1)`, is dead: its
`xmax` committed. With no older snapshot open, it is also removable.

A reader does not wait for a writer. Sessions A and B, in this order:

```sql
BEGIN;                                                           -- A
UPDATE articles SET title = 'renamed' WHERE id = 2
RETURNING pg_current_xact_id();                                  -- A: 940
SELECT ctid, xmin, xmax, title FROM articles WHERE id = 2;       -- B: (0,2) | 938 | 940 | article 2
COMMIT;                                                          -- A
SELECT ctid, xmin, xmax, title FROM articles WHERE id = 2;       -- B: (0,137) | 940 | 0 | renamed
```

B's first read returned at once with the old version, whose `xmax` names A's open
transaction. (This new version fit on page 0: where one lands depends on the free
space at that moment.) A writer did not wait for an open reader either: an `UPDATE` of a row
that a repeatable-read transaction had just read completed immediately.

Bloat, and what each vacuum does about it:

```sql
SELECT pg_size_pretty(pg_table_size('articles'));          -- 5920 kB
UPDATE articles SET views = views + 1;                     -- every row
SELECT pg_stat_force_next_flush();                         -- publish the counters now
SELECT pg_size_pretty(pg_table_size('articles')), n_dead_tup
FROM pg_stat_user_tables WHERE relname = 'articles';       -- 12 MB | 100001
VACUUM articles;
SELECT pg_size_pretty(pg_table_size('articles')), n_dead_tup
FROM pg_stat_user_tables WHERE relname = 'articles';       -- 12 MB | 0
UPDATE articles SET views = views + 1;
VACUUM articles;
SELECT pg_size_pretty(pg_table_size('articles'));          -- 12 MB: space reused
VACUUM FULL articles;
SELECT pg_size_pretty(pg_table_size('articles'));          -- 5896 kB
```

The xmin horizon. A repeatable-read snapshot left open in session A stops vacuum
in session B from removing what B's update killed (`VACUUM VERBOSE` output
trimmed to the table's `tuples:` line):

```sql
BEGIN ISOLATION LEVEL REPEATABLE READ;                     -- A
SELECT count(*) FROM articles;                             -- A: takes the snapshot
UPDATE articles SET views = views + 1 WHERE id <= 1000;    -- B
VACUUM (VERBOSE) articles;                                 -- B
--  tuples: 0 removed, …, 1000 are dead but not yet removable
COMMIT;                                                    -- A
VACUUM (VERBOSE) articles;                                 -- B
--  tuples: 1000 removed, …, 0 are dead but not yet removable
```

How close each database is to wraparound, the number to alert on:

```sql
SELECT datname, age(datfrozenxid) FROM pg_database ORDER BY 2 DESC;
SELECT relname, age(relfrozenxid) FROM pg_class
WHERE relkind = 'r' ORDER BY 2 DESC LIMIT 5;
```

On the fresh scratch cluster every age was in the hundreds. Autovacuum starts
forcing freezes at 200,000,000.

## Tradeoffs & when it's wrong

The MVCC design comes with PostgreSQL; the decisions are about living with it:
how hard autovacuum works on a table, how update-heavy data is laid out, and what
to do about bloat that is already there.

**The case for aggressive vacuuming.** Dead tuples removed early mean smaller
tables and indexes, more of them in memory, fresher visibility maps (so
index-only scans stay index-only), and freezing done in small steps instead of one
forced pass. The default 20% scale factor means a 100-million-row table waits for
20 million dead tuples; per-table settings
(`ALTER TABLE … SET (autovacuum_vacuum_scale_factor = 0.01)`) fix that for the
tables that matter.

**The case for leaving vacuum alone.** Vacuum reads and writes pages, and generates
WAL, on the same disks the queries use, which is why autovacuum is throttled by
default (`autovacuum_vacuum_cost_delay` of 2 ms per batch of work, per the docs);
loosening the throttle moves that cost into peak hours. A table that fits in memory and
churns slowly gains nothing from tuning. Most bloat problems are not vacuum
settings at all, but a horizon held back by a forgotten transaction, which no
setting fixes.

**Living with bloat or rewriting.** Bloat that vacuum has already turned into free
space costs disk and cache, but new rows fill it. Reclaiming it takes a rewrite.
`VACUUM FULL` blocks all access to the table for the whole rewrite, which on a
large table is an outage.

Recommendation, given those cases: leave autovacuum on everywhere and keep the
defaults for small tables. Lower the scale factor on large or update-heavy tables,
and watch dead tuples and wraparound age. Find what holds the horizon back before
touching settings. Treat `VACUUM FULL` as a maintenance-window operation.

### What would change the answer

- **Is the table updated far more than inserted** (counters, status columns, job
  queues)? Then lower its autovacuum thresholds, keep frequently updated columns
  out of indexes, and consider a `fillfactor` below 100 so updates stay HOT.
- **Is the table large** (tens of millions of rows or more)? Then the default
  20% scale factor lets millions of dead tuples pile up between runs; set a
  per-table scale factor or threshold.
- **Do dead tuples show up as "not yet removable"?** Then vacuum settings are not
  the problem; something holds the xmin horizon back
  ([Long transactions](long-transactions.md)).
- **Must disk space go back to the operating system?** Then a rewrite is needed.
  `VACUUM FULL` locks out all reads and writes for its duration, so do it in a
  window, or use a tool that rewrites online.
- **Does a hot value change on every request** (a view counter on the article
  row)? Then every request creates a dead tuple. Consider moving it to its own
  narrow table, or batching the increments.

## Failure modes & operational cost

- **A held-back horizon.** Dead tuples stay in every table while it lasts; see
  [Long transactions](long-transactions.md).
- **Autovacuum that cannot keep up.** On a large, write-heavy table, the default
  thresholds and throttling let dead tuples accumulate faster than they are
  removed. Watch `n_dead_tup` and `last_autovacuum` in `pg_stat_user_tables`.
- **`VACUUM FULL` at the wrong time.** In this session it waited behind an open
  transaction on the table, and a plain `SELECT` from a third session queued
  behind it. Nothing could read the table until both finished.
- **Wraparound shutdown.** Ignored warnings end with the database refusing writes
  until a vacuum of the oldest tables completes, however long that takes.
- **Turning autovacuum off.** It saves I/O for a while and costs bloat, stale
  statistics and a forced anti-wraparound vacuum later.

Running cost: vacuum's I/O and WAL, continuously; the disk and memory taken by
bloat; and someone watching dead tuples, the horizon and wraparound age.

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (scratch cluster, default settings):

- Every SQL block above, in order, with the outputs shown; the two-session blocks run with two psycopg 3.3.10 connections stepped in a fixed order.
- `xmax` set by `SELECT … FOR UPDATE` and still set after the locker committed, and set after a `DELETE` was rolled back; the row stayed visible in both cases.
- A reader did not wait for an uncommitted writer; a writer did not wait for an open repeatable-read reader.
- The horizon held back for an unrelated table by a repeatable-read snapshot and by an idle read committed transaction that had updated a row; not by one that had only run a `SELECT`.
- Plain `VACUUM` completed while another transaction held an uncommitted update on the table; `VACUUM FULL` waited for it, holding a queued `AccessExclusiveLock`, and a `SELECT` waited behind that.
- `VACUUM` waited (`ShareUpdateExclusiveLock` not granted) behind an open `CREATE INDEX` and an open `ALTER TABLE`, and behind a running throttled `VACUUM`; with a reader open, it skipped truncation after 5.0 s ("0 removed"), and removed 111 trailing pages once the reader committed.
- Defaults: `autovacuum_vacuum_threshold` 50, `autovacuum_vacuum_scale_factor` 0.2, `autovacuum_vacuum_max_threshold` 100,000,000, insert threshold 1,000 and scale factor 0.2, `autovacuum_freeze_max_age` 200,000,000.
- The PostgreSQL 18 docs passages quoted or paraphrased (MVCC introduction; routine vacuuming: the threshold formula, the 40 million and 3 million limits, the error text; HOT; autovacuum parameters and the 2 ms cost delay).

Not checked:

- Which version added `autovacuum_vacuum_max_threshold`; earlier versions use the formula without the cap.
- The insert threshold's scaling by the unfrozen fraction (`relallfrozen`) is from the PostgreSQL 18 docs and looks version-specific; earlier versions were not checked.
- How long a wraparound vacuum or a `VACUUM FULL` takes on a large table.
- That autovacuum is interrupted by conflicting lock requests (except anti-wraparound runs) is from the docs; not reproduced.
- Online rewrite tools (such as `pg_repack`) and their locking.
- The history of multiversion schemes and how undo-based engines store old versions are from memory.

Candidate for `practiced`: run an update-heavy workload with a transaction left
open in another session, watch dead tuples and table size grow, then close it and
watch vacuum catch up.

## Sources

- [PostgreSQL 18 — Concurrency control: introduction](https://www.postgresql.org/docs/18/mvcc-intro.html)
- [PostgreSQL 18 — Routine vacuuming](https://www.postgresql.org/docs/18/routine-vacuuming.html)
- [PostgreSQL 18 — VACUUM](https://www.postgresql.org/docs/18/sql-vacuum.html)
- [PostgreSQL 18 — Visibility map](https://www.postgresql.org/docs/18/storage-vm.html)
- [PostgreSQL 18 — Heap-only tuples (HOT)](https://www.postgresql.org/docs/18/storage-hot.html)
- [PostgreSQL 18 — System columns (`xmin`, `xmax`, `ctid`)](https://www.postgresql.org/docs/18/ddl-system-columns.html)
- [PostgreSQL 18 — Automatic vacuuming parameters](https://www.postgresql.org/docs/18/runtime-config-autovacuum.html)
