---
title: Finding slow queries
phase: 02-data
section: performance
status: learning
updated: 2026-12-17
---

## What it is

How to find, from the database's side, which statements deserve attention:
choosing among PostgreSQL's query telemetry and reading it. Profiling the
application process is [Phase 4 — Measuring first:
profiling](../../04-caching-and-performance/profiling.md).

Three sources, which differ in what one record is:

- **The statement log.** `log_min_duration_statement = 250ms` writes one log line
  for each statement that ran longer, with its text and, for parameterized
  statements, its parameter values. `log_min_duration_sample` with
  `log_statement_sample_rate` logs only a share of the statements above a second,
  lower threshold. Unit: one execution.
- **`auto_explain`.** A module that writes the plan of each statement slower than
  `auto_explain.log_min_duration` to the log. With `log_analyze` the plan carries
  actual rows and times, as in [Reading `EXPLAIN ANALYZE`](explain-analyze.md),
  for the run that was actually slow, with its real parameters. Unit: one
  execution's plan.
- **`pg_stat_statements`.** An extension that keeps one row per normalized
  statement (constants replaced by `$1`): `calls`, `total_exec_time`,
  `mean_exec_time`, `min`/`max`/`stddev`, `rows`, buffer and WAL counts. The
  counters are cumulative since the entry was created (`stats_since`) or last
  reset. It keeps at most `pg_stat_statements.max` entries (5,000 by default) and
  evicts the least used; `pg_stat_statements_info.dealloc` counts evictions.
  Unit: a statement shape, summed.

`pg_stat_statements` needs `shared_preload_libraries`, which takes a restart,
and `CREATE EXTENSION` in a database to read it from. `auto_explain` can be
preloaded the same way; the docs also allow `session_preload_libraries` or a
superuser's `LOAD` for one session.

**Ranking.** The same view answers different questions depending on the sort:

- `total_exec_time`: where the database's time goes. A query taking 0.01 ms
  called a million times outranks one taking 100 ms called five times. This is
  the order for load and cost.
- `mean_exec_time` (and `max`): what one call costs, which is what a user waiting
  on one endpoint feels.
- `calls`, and `calls` per request: chattiness, the signature of [the N+1
  problem](../orms-and-access-layers/n-plus-one.md).

**The real bottleneck may be outside the plan.** Execution time includes time
spent waiting for locks; a primary-key update (or `SELECT … FOR UPDATE`) with a
high mean is often waiting, not planning badly, and `pg_stat_activity` shows on
what (`wait_event_type`, `pg_blocking_pids()`). Time the application spends
waiting for a pooled connection, or on round trips, is in none of these views;
see [Connection pooling](connection-pooling.md).

## Why it exists (what came before)

The statement log came first, and with it log analyzers that grouped lines by
normalized text. A log only holds what crossed its threshold, so a query that is
fast but called constantly stays invisible unless everything is logged, which
costs disk and I/O on a busy server. `pg_stat_statements` moved the grouping into
the server, counting every execution in shared memory, so the whole workload can
be ranked by a SQL query. `auto_explain` answers the next question, "with which
plan?", which a duration line cannot.

## Smallest example

Setup: PostgreSQL 18.7, default settings, UTC, 16 cores. Starting state: a fresh
database with the `articles` and `authors` tables and `articles_author_id_idx`
from [Reading `EXPLAIN ANALYZE`](explain-analyze.md#smallest-example) (setup
block), on a server started with
`shared_preload_libraries = 'pg_stat_statements,auto_explain'`.

**Turn the telemetry on:**

```sql
CREATE EXTENSION pg_stat_statements;
ALTER SYSTEM SET log_min_duration_statement = '50ms';
ALTER SYSTEM SET auto_explain.log_min_duration = '50ms';
ALTER SYSTEM SET auto_explain.log_analyze = on;
SELECT pg_reload_conf();
SELECT pg_stat_statements_reset();
```

**A workload.** An article list resolved one article at a time (3,000 requests of
50 lookups), plus a country report run five times, driven with `pgbench` from one
client over a Unix socket:

```
-- lookup.sql
\set id random(1, 1000000)
SELECT title FROM articles WHERE id = :id;
-- report.sql
SELECT au.country, count(*) FROM articles a JOIN authors au ON au.id = a.author_id
GROUP BY au.country;

$ pgbench -n -f lookup.sql -t 150000
$ pgbench -n -f report.sql -t 5
```

The log held five `duration:` lines, all for the report, each after its
`auto_explain` plan (`Hash Join` under a parallel aggregate, 85 to 89 ms). Not
one lookup was logged.

**The same workload in `pg_stat_statements`:**

```sql
SELECT calls, round(total_exec_time) AS total_ms,
       round(mean_exec_time::numeric, 3) AS mean_ms, left(query, 40) AS query
FROM pg_stat_statements
WHERE dbid = (SELECT oid FROM pg_database WHERE datname = current_database())
ORDER BY total_exec_time DESC
LIMIT 2;
--   calls  | total_ms | mean_ms |                  query
-- ---------+----------+---------+------------------------------------------
--   150000 |      922 |   0.006 | SELECT title FROM articles WHERE id = $1
--        5 |      431 |  86.208 | SELECT au.country, count(*) FROM article
```

Sorted by total, the lookup is first: twice the report's database time, from a
statement no practical log threshold would catch. Sorted by mean, the report is
first. And the database's 0.9 s is not what the requests paid: `pgbench` measured 0.048 ms
per lookup at the client, about 7.2 s for the 150,000, eight times the server's
figure, on a local socket. The rest was round trips and client work.

**Waiting, not working.** One session holds a row lock for four seconds while a
second updates the same row:

```sql
-- session 1:  BEGIN; UPDATE articles SET title = title WHERE id = 1; SELECT pg_sleep(4); COMMIT;
-- session 2:  UPDATE articles SET title = title WHERE id = 1;
SELECT pid, state, wait_event_type, wait_event, pg_blocking_pids(pid) AS blocked_by
FROM pg_stat_activity WHERE backend_type = 'client backend' AND pid <> pg_backend_pid();
--  1944612 | active | Timeout | PgSleep       | {}
--  1944657 | active | Lock    | transactionid | {1944612}
```

Afterwards `pg_stat_statements` showed the `UPDATE … WHERE id = $1` with 2 calls
and 3,500 ms in total: a primary-key update with an index plan, slow because it
waited.

### Find the bug

Starting state: the end of the examples above. Every Monday a job posts the ten
statements that cost the database most over the past week, and the team takes
the top one as the week's performance work:

```sql
SELECT queryid, calls, round(total_exec_time) AS total_ms,
       round(mean_exec_time::numeric, 2) AS mean_ms, left(query, 60) AS query
FROM pg_stat_statements
WHERE dbid = (SELECT oid FROM pg_database WHERE datname = current_database())
ORDER BY total_exec_time DESC
LIMIT 10;
```

<details><summary>Answer</summary>

The counters are not weekly. They have been accumulating since each entry was
created or the statistics were last reset, which may be months ago, and with
`pg_stat_statements.save` on (the default) they survive clean restarts. A
statement that was expensive last month and has since been fixed, or is no
longer called, keeps its place at the top; a regression from this week ranks low
until it has caught up with months of history.

To see it: after the examples above, a new statement ran 50 times at about 10 ms,
495 ms in all, and nothing else ran. The Monday query put it fourth, under the
lock example's `pg_sleep` (4,004 ms), the blocked `UPDATE` (3,500 ms) and the
lookup (922 ms), none of which had run since.

Fix: keep snapshots and rank the difference between the last two. Matching on
`stats_since` as well treats an entry that was evicted or reset as new.

```sql
CREATE TABLE stmt_snapshots AS
SELECT now() AS taken_at, userid, dbid, toplevel, queryid, stats_since,
       calls, total_exec_time, query
FROM pg_stat_statements WITH NO DATA;

-- every Monday: take a snapshot, then compare it with the previous one
INSERT INTO stmt_snapshots
SELECT now(), userid, dbid, toplevel, queryid, stats_since, calls, total_exec_time, query
FROM pg_stat_statements;

WITH s AS (SELECT *, dense_rank() OVER (ORDER BY taken_at DESC) AS n FROM stmt_snapshots)
SELECT cur.queryid, cur.calls - coalesce(prev.calls, 0) AS calls,
       round(cur.total_exec_time - coalesce(prev.total_exec_time, 0)) AS total_ms,
       left(cur.query, 60) AS query
FROM s cur
LEFT JOIN s prev ON prev.n = 2
  AND (prev.userid, prev.dbid, prev.toplevel, prev.queryid, prev.stats_since)
    = (cur.userid, cur.dbid, cur.toplevel, cur.queryid, cur.stats_since)
WHERE cur.n = 1
  AND cur.dbid = (SELECT oid FROM pg_database WHERE datname = current_database())
ORDER BY total_ms DESC
LIMIT 10;
```

On 18.7, with a snapshot taken before those 50 calls and one after, the new
statement came first with 50 calls and 495 ms, and everything else showed 0 calls
apart from the snapshot insert itself. The first run has no previous snapshot and
reports all-time totals.

</details>

## Tradeoffs & when it's wrong

The decision: which telemetry to keep on in production, at what thresholds.

**The statement log, for.** Each slow execution with its time, text and
parameters, so an outlier can be matched to an incident or a user. Nothing to
install. **Against:** it misses the fast, frequent statement that dominates
load, as above. A low threshold produces volume that has to be shipped, stored
and parsed. Logged parameters are user data, so the log becomes as sensitive as
the tables ([Phase 3 — PII handling and data
classification](../../03-security/data-protection-and-operations/pii-and-data-classification.md)).

**`auto_explain`, for.** The plan that was actually slow, with production data
and parameters; often the only way to see a plan that only goes wrong there.
**Against:** a full plan per slow statement in the log, and with `log_analyze`
every statement is timed node by node in case it turns out slow, which the docs
warn "can have an extremely negative impact on performance". The plans are as
sensitive as the statement log: they list the parameters, and a custom plan
prints the values inline in its conditions.

**`pg_stat_statements`, for.** The whole workload, ranked by SQL, cheaply. It
finds chatty statements and shows trends. **Against:** no single execution, no
parameters: a statement that is slow for one tenant hides in an average of fast
ones (`max_exec_time` and `stddev_exec_time` hint at it). The counters are
cumulative, as in the Find the bug. It sees server execution only, not pool
waits or round trips.

Measured overhead, one machine (16 cores, `tsc` clock), `pgbench` primary-key
lookups from 4 clients for 15 s, two runs each: 82,300 and 84,000 tps with
neither module loaded; 79,300 and 79,100 with `pg_stat_statements`; about 77,000
with `auto_explain` added (`log_analyze` on or off, threshold 1 s). That is about
5% for `pg_stat_statements` and 7% for both. A one-node plan on a fast clock is
the best case for `log_analyze`; [Reading `EXPLAIN ANALYZE`](explain-analyze.md)
measured roughly 5–10% for per-node timing on a 1,000,000-row count (47 ms
against 42–45 ms).

Recommendation, given those cases: run `pg_stat_statements` everywhere and rank
by total time for load, by mean and max for latency. Keep
`log_min_duration_statement` at a threshold that catches only real outliers,
such as your latency objective. Add `auto_explain` with a threshold at least as
high, so the outliers arrive with their plans.

### What would change the answer

- **Is the complaint one slow endpoint, or database load and cost?** One endpoint
  points to mean and max time, and to the log; load points to total time.
- **Can the logs hold user data, and who can read them?** If not, keep
  thresholds high and set both `log_parameter_max_length = 0` and
  `auto_explain.log_parameter_max_length = 0`. Even then an `auto_explain` plan
  showed `Filter: (title <> 'my-secret-param'::text)` on 18.7, so treat its
  output as sensitive, or leave it off where the logs are not protected.
- **Is the server already near its limit on tiny statements?** Then the few
  percent above matter; measure them on your workload, and lower
  `auto_explain.sample_rate` or leave `log_analyze` off.
- **Does the application generate many statement shapes** (dynamic `IN` lists,
  ad hoc reports)? Then check `dealloc`: if entries are being evicted, raise
  `pg_stat_statements.max` (a restart) or the ranking is incomplete.
- **Is the application slow while database totals stay flat?** Then the time is
  outside the database: pool waits, round trips or the process itself; go to
  [Phase 4 profiling](../../04-caching-and-performance/profiling.md).

## Failure modes & operational cost

- **Ranking the wrong window**, as in the Find the bug.
- **A threshold that hides the load.** A slow-query log alone shows the slow
  statements and misses the chatty ones.
- **Sensitive logs.** Parameters, query text and plans with literal values land
  in a log pipeline that may not be protected like the database.
- **Silent eviction.** More statement shapes than `pg_stat_statements.max`, so
  rarely called but expensive ones drop out.
- **Blaming the plan for a wait.** A high mean on a trivial write is often a lock
  wait; check `pg_stat_activity` before `EXPLAIN`. A plain read does not wait on
  row locks; on a trivial read, I/O, CPU saturation or bloat are often the cause.

Running cost: a few percent of throughput for the modules on very cheap
statements, shared memory for `pg_stat_statements.max` entries, and log storage
in proportion to how low the thresholds are set.

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (scratch cluster, default settings, UTC):

- The workload, the five logged statements and plans, both rankings, the client latency.
- The lock wait in `pg_stat_activity` and its 3,500 ms in `pg_stat_statements`.
- Under another session's row lock, a plain `SELECT` by id returned in 0.6 ms; `SELECT … FOR UPDATE` waited.
- Defaults from `pg_settings`: `log_min_duration_statement` −1, `pg_stat_statements.max` 5000, `save` on, `track` top, `auto_explain.sample_rate` 1, `log_timing` on.
- Columns present in extension version 1.12: `stats_since`, `dealloc`, the reset function's arguments.
- Parameters logged for the extended protocol, and removed by `log_parameter_max_length = 0`.
- `auto_explain` logging `Query Parameters:` with that setting at 0, until its own
  `auto_explain.log_parameter_max_length` (default −1) was 0; values inline in the plan either way.
- The overhead runs above; counters surviving a fast (clean) restart; the Find the bug and its fix.

Not checked:

- Which versions introduced `stats_since`, the sampling settings,
  `auto_explain.log_parameter_max_length` and the `*_exec_time` column names;
  older servers may lack them.
- Overhead under a write-heavy workload, or on a host with a slow clock.
- Loading `auto_explain` through `session_preload_libraries` (docs only).
- Managed services' defaults for these modules.
- The history in "Why it exists" is from memory.

Candidate for `practiced`: the section build, choosing its three slow queries
from a ranked `pg_stat_statements` and confirming each with `auto_explain`.

## Sources

- [PostgreSQL 18 — `pg_stat_statements`](https://www.postgresql.org/docs/18/pgstatstatements.html)
- [PostgreSQL 18 — `auto_explain`](https://www.postgresql.org/docs/18/auto-explain.html)
- [PostgreSQL 18 — Error reporting and logging (`log_min_duration_statement`)](https://www.postgresql.org/docs/18/runtime-config-logging.html)
- [PostgreSQL 18 — The cumulative statistics system (`pg_stat_activity`, wait events)](https://www.postgresql.org/docs/18/monitoring-stats.html)
- [PostgreSQL 18 — `pgbench`](https://www.postgresql.org/docs/18/pgbench.html)
