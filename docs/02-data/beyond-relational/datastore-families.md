---
title: Key-value, wide-column, time-series, graph databases — the fit for each
phase: 02-data
section: beyond-relational
status: learning
updated: 2026-12-18
---

## What it is

Four families of datastore, each built around one shape of data and one shape of query, and each giving
up something a relational database keeps. For each: what it fits, what it gives up, the PostgreSQL
feature that covers the common case, and where that stops being enough.

**Key-value** (Redis, Memcached, etcd, DynamoDB used by key alone). Fits: get, put and delete by one
key, with a value the store does not look inside: sessions, carts, feature flags, caches. Gives up: any
query on the value, and most operations across keys. PostgreSQL stand-in: a table with a primary key on
the key, plus an `expires_at` column and a cleanup job for expiry. It stops being enough when the lookup
rate passes what one primary serves (hundreds of thousands a second on the machine measured in [When a
relational DB is the wrong tool](when-not-relational.md)), when memory-speed latency or eviction under
memory pressure is the point ([Phase 4 — Redis
fundamentals](../../04-caching-and-performance/redis-fundamentals.md)), or when the keys must be spread
over machines.

**Wide-column** (Cassandra, ScyllaDB, HBase, Bigtable). Rows are grouped by a partition key, sorted
within the partition by clustering columns, and each query reads one partition, as in DynamoDB.
"Partition" here is the store's unit of placement (the rows sharing a partition key), not PostgreSQL's
declarative partitioning. Cassandra's docs: "In Cassandra, data modeling is query-driven", "joins are
not supported", and data "is duplicated across multiple tables", one per query. Writes go to a
log-structured merge tree ([Phase 11 — Database internals](../../11-advanced/database-internals.md)),
every replica can accept a write, consistency is chosen per operation (`ONE`, `QUORUM`, `ALL`,
`LOCAL_QUORUM`), and concurrent updates resolve by "last write wins" on timestamps. Gives up: joins,
ad-hoc queries, uniqueness, and safe read-modify-write, except through Cassandra's slower lightweight
transactions. PostgreSQL stand-in: a table whose primary key is (partition key, clustering key), split
into declarative partitions when large ([Phase 10 — Partitioning within a
database](../../10-scaling/table-partitioning.md)). The B-tree keeps a partition's keys together, but
the rows sit in the heap in arrival order: PostgreSQL has no index-organised tables, and `CLUSTER`
orders the heap once, not for later inserts (measured below). Stops when partitions' scattered heap pages
no longer fit in memory, so each partition read becomes many disk reads, when write volume passes one
primary, or when several datacenters must all take writes with no primary.

**Time-series** (InfluxDB, Prometheus, TimescaleDB). Fits: append-mostly points with a timestamp,
queried as time ranges aggregated into buckets, with old data downsampled and then dropped. InfluxDB 2
with its TSM storage indexes tags and not fields, and its docs define a series key as "a unique
combination of measurement and tag set"; the count of distinct series (cardinality) is what such a store
has to keep small. Gives up: updates to single points, joins, and constraints. PostgreSQL stand-in: a
BRIN index on the time column (how BRIN works and decays is [Other index
types](../performance/index-types.md)), partitions by time so that retention drops whole partitions, and
rollup tables ([Phase 4 — Precomputation](../../04-caching-and-performance/precomputation.md)).
TimescaleDB packages those ideas as a PostgreSQL extension. Stops when the ingest rate passes one
primary, or when storage needs the compression a columnar time-series engine gives.

**Graph** (Neo4j, Amazon Neptune). Fits: entities joined many-to-many, queried by following edges to a
depth not known in advance: recommendations, fraud rings, dependency and permission graphs. Neo4j's docs
say relationships "are stored natively alongside the data elements (nodes)", and queries are patterns in
Cypher rather than joins. Gives up: fast scans and aggregates over everything, and easy horizontal
scaling. PostgreSQL stand-in: an edge table and `WITH RECURSIVE` ([Hierarchies and recursive
queries](../modeling-patterns/hierarchies-and-recursive-queries.md)). Stops when path queries (shortest
path, variable-length patterns, cycles) are the main workload and writing each one as a recursive CTE is
the bottleneck, or when traversals are deep on a graph larger than memory.

Measured below: two of the stand-ins, and the point where a graph traversal grows. How much a second
store costs to run is [Polyglot persistence](polyglot-persistence.md).

## Why it exists (what came before)

In the 2000s, web-scale companies built stores for single access patterns: Google's Bigtable (2006)
inspired HBase and, with Amazon's Dynamo, Cassandra (2008). Time-series stores grew out of monitoring
(Graphite, then InfluxDB and Prometheus), and graph databases from the property-graph model (Neo4j).
PostgreSQL meanwhile gained BRIN (9.5), declarative partitioning (10) and extensions such as
TimescaleDB, which moved the point where a dedicated store pays off. This history is from memory.

## Smallest example

PostgreSQL 18.7, default settings, `TimeZone` UTC, data directory on tmpfs. **Time-series:** 20 sensors,
one reading each a minute for 100,000 minutes, inserted in time order:

```sql
CREATE TABLE readings (
  sensor_id   int              NOT NULL,
  recorded_at timestamptz      NOT NULL,
  value       double precision NOT NULL
);
INSERT INTO readings
SELECT s, timestamptz '2026-01-01' + m * interval '1 minute',
       20 + 8 * sin(2 * pi() * (m % 1440) / 1440.0) + (hashint4(m * 20 + s) % 100) / 100.0
FROM generate_series(0, 99999) m, generate_series(1, 20) s
ORDER BY m, s;
VACUUM ANALYZE readings;                                     -- 2,000,000 rows, 100 MiB

EXPLAIN (ANALYZE, BUFFERS, COSTS OFF)
SELECT date_trunc('hour', recorded_at) AS hour, avg(value)
FROM readings WHERE recorded_at >= '2026-02-10' AND recorded_at < '2026-02-11'
GROUP BY 1 ORDER BY 1;
--  Parallel Seq Scan on readings … Rows Removed by Filter: 657067 (per worker, 3 processes)
--  Buffers: shared hit=12815             Execution Time: 33.584 ms

CREATE INDEX readings_recorded_at_brin ON readings USING brin (recorded_at);   -- 24 KiB
-- the same query:
--  Bitmap Index Scan on readings_recorded_at_brin
--  Bitmap Heap Scan … Rows Removed by Index Recheck: 11392  Heap Blocks: lossy=256
--  Buffers: shared hit=258               Execution Time: 8.849 ms
```

Sizes in this section come from `pg_size_pretty`, so they are MiB and KiB.

One day's 28,800 readings, as 24 hourly averages: 33.6–35.4 ms and 12,815 buffers without an index (two
runs), 8.8–8.9 ms and 258–261 buffers with a 24 KiB BRIN index. Everything was already in shared buffers,
so the gap is CPU and pages touched, not disk.

**Retention.** The same rows in a table partitioned by month, against a plain copy, each after a
`CHECKPOINT`:

```sql
CREATE TABLE readings_p (LIKE readings) PARTITION BY RANGE (recorded_at);
CREATE TABLE readings_2026_01 PARTITION OF readings_p FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
-- … 2026_02 and 2026_03 the same way; both tables loaded from readings
DELETE FROM readings_copy WHERE recorded_at < '2026-02-01';   -- 892,800 rows: 269 ms, 92 MiB of WAL
DROP TABLE readings_2026_01;                                  -- 6.6 ms, 42 KiB of WAL
```

After the `DELETE` the copy was still 100 MiB on disk: the space is reusable after `VACUUM`, not
returned. That holds here because the deleted rows were at the front of the table ([Object
storage](object-storage.md) measured both ends). Dropping the partition removed its file.

**Partition reads.** The wide-column stand-in, 1,000 devices reporting once a minute for 200 minutes,
stored in arrival order:

```sql
CREATE TABLE readings_by_device (
  device_id int NOT NULL, recorded_at timestamptz NOT NULL, payload text NOT NULL,
  PRIMARY KEY (device_id, recorded_at)
);
INSERT INTO readings_by_device
SELECT d, timestamptz '2026-01-01' + m * interval '1 minute', repeat('x', 100)
FROM generate_series(1, 200) m, generate_series(1, 1000) d ORDER BY m, d;
VACUUM ANALYZE readings_by_device;
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM readings_by_device WHERE device_id = 42;
--  Bitmap Heap Scan … Heap Blocks: exact=200        (200 rows)
CLUSTER readings_by_device USING readings_by_device_pkey;
ANALYZE readings_by_device;
--  the same query: Index Scan, 8 buffers in all, index pages included
```

One device's 200 rows sat on 200 heap pages (204 buffers with the index); after `CLUSTER`, 8 buffers in
all, in two runs. After 200 more minutes arrived the same way, its 400 rows were on 204 heap pages:
`CLUSTER` does not hold.

**Graph:** 100,000 users, each following 20 others chosen by hash (1,999,802 distinct edges, 165 MiB with
the primary key). Everyone within `k` hops of user 1:

```sql
CREATE TABLE follows (src bigint NOT NULL, dst bigint NOT NULL, PRIMARY KEY (src, dst));
INSERT INTO follows
SELECT DISTINCT u, 1 + abs(hashint8(u * 64 + k)) % 100000
FROM generate_series(1, 100000) u, generate_series(1, 20) k;
VACUUM ANALYZE follows;

WITH RECURSIVE reach(id, depth) AS (
  SELECT 1::bigint, 0
  UNION
  SELECT f.dst, r.depth + 1 FROM reach r JOIN follows f ON f.src = r.id WHERE r.depth < 4
) SELECT count(*), count(DISTINCT id) FROM reach;
```

| Hops | Rows produced | Distinct users | Time (two runs, no parallel workers) |
|---|---|---|---|
| 2 | 421 | 421 | 1.2–1.4 ms |
| 3 | 8,103 | 8,067 | 7.4 ms |
| 4 | 86,348 | 79,897 | 80.5–80.8 ms |
| 5 | 186,348 | 100,000 | 531–541 ms |

Four hops reached 80% of the graph. The frontier grows about twentyfold a hop until it covers every
node, whatever engine walks it: that is a property of a random graph with 20 edges per node, and a real
social graph differs. With `depth` in the row, a user reached at two depths is expanded twice (186,348
rows for 100,000 users; why `UNION` allows it is in [Hierarchies and recursive
queries](../modeling-patterns/hierarchies-and-recursive-queries.md)); with `id` alone and no bound, the
query returned 100,000 in 454–458 ms. Each step was a nested loop with one index-only scan of
`follows_pkey` per frontier row. What a graph database offers is a cheaper step, not a smaller frontier;
that was not measured here.

### Find the bug

Raw request timings are kept for seven days, as a time-series store's retention policy would keep them.
An hourly rollup keeps the history, and the daily latency chart reads the rollup. On one day of test
traffic (21,000 requests) the chart showed 79.4 ms.

```sql
CREATE TABLE requests (at timestamptz NOT NULL, duration_ms int NOT NULL);
CREATE TABLE requests_hourly (
  hour   timestamptz PRIMARY KEY,
  avg_ms double precision NOT NULL
);
INSERT INTO requests_hourly
SELECT date_trunc('hour', at), avg(duration_ms) FROM requests GROUP BY 1;

SELECT date_trunc('day', hour) AS day, round(avg(avg_ms)::numeric, 1) AS avg_ms
FROM requests_hourly GROUP BY 1 ORDER BY 1;
```

<details><summary>Answer</summary>

The daily figure is an average of hourly averages, which weights a quiet hour the same as a busy one.
The test day had 2,000 requests an hour from 09:00 to 17:59 at about 130 ms, and 200 an hour otherwise
at about 50 ms. The true average over all 21,000 requests was 118.1 ms; the chart said 79.4.

An average cannot be combined without its count. Keep the count and the sum, and divide at the end:

```sql
CREATE TABLE requests_hourly (
  hour     timestamptz PRIMARY KEY,
  n        bigint      NOT NULL,
  total_ms bigint      NOT NULL
);
INSERT INTO requests_hourly
SELECT date_trunc('hour', at), count(*), sum(duration_ms) FROM requests GROUP BY 1;

SELECT date_trunc('day', hour) AS day, round(sum(total_ms)::numeric / sum(n), 1) AS avg_ms
FROM requests_hourly GROUP BY 1 ORDER BY 1;
```

It returned 118.1. The same holds for any downsampling: a minimum, maximum, count or sum rolls up, an
average needs its count, and a percentile does not roll up at all; it needs a histogram or a sketch kept
per bucket ([Phase 4 — Latency statistics](../../04-caching-and-performance/latency-statistics.md)).

</details>

## Tradeoffs & when it's wrong

**The case for a dedicated store.** Each family's engine is built for its one shape, and does it with
less work: an LSM-tree write path, a columnar compressed time-series file, relationships stored next to
their nodes. Partitioning, retention, downsampling and multi-datacenter writes are configuration, not
code the team writes and maintains. Its query language fits the shape (a Cypher path pattern, a
time-bucketed query) where SQL needs a recursive CTE or a rollup job. At the volumes these engines were
built for, the stand-in is not an option: one primary is a ceiling, not a tuning problem.

**The case for the PostgreSQL stand-in.** With everything in memory, the measured stand-ins answered in
milliseconds at millions of rows: a day of readings in 9 ms with a 24 KiB index, a month of retention in
7 ms, three hops in 7 ms. The data stays next to the rest of the system's data, so it can be joined to
users or articles, kept in step in one transaction, and backed up with everything else. No second
store means no sync pipeline, no second on-call skill, and no drift between two copies.

Recommendation, given those cases: start with the stand-in, and record the figure (rows a second, hops,
series) at which it would stop being enough. Move when the measured load approaches that figure, not
when the data merely has the family's shape.

### What would change the answer

- **Is every access one key, at a rate above what one primary serves?** Yes: a key-value store, Redis
  when memory speed and expiry are the point, DynamoDB when it must be durable and partitioned. Below
  that rate: a table with a primary key.
- **Does time-stamped data arrive faster than one primary ingests it, or in millions of distinct
  series?** Yes: a time-series database. If ingest fits one primary: BRIN, partitions by time and
  rollups, or TimescaleDB inside PostgreSQL.
- **Are path queries the main workload, and deep enough that the per-step cost dominates?** Yes: a graph
  database and its query language, for cheaper steps (the frontier is the same). Occasional traversals
  of a few hops (three took 7 ms on this graph): an edge table with `WITH RECURSIVE`.
- **Must several datacenters accept writes, and is last-write-wins acceptable?** Both yes: a wide-column
  store such as Cassandra. If a write must see the current value first (balances, stock, uniqueness),
  last-write-wins loses updates unless every such write uses the lightweight transactions: keep a single
  primary, or use distributed SQL.
- **Must this data be joined or kept in step with the rest of the system's data?** Yes: the stand-in
  avoids a sync pipeline and its drift. If it is isolated (metrics nobody joins), a second store costs
  less coupling.

## Failure modes & operational cost

- **Averages of averages** in hand-made rollups (Find the bug).
- **BRIN losing its order** when old time ranges are backfilled or updated ([Other index
  types](../performance/index-types.md)).
- **`DELETE` for retention:** a write of every expired row to the WAL (92 MiB for 892,800 rows here), and
  a table that does not shrink.
- **Frontier explosion:** a traversal one hop deeper is roughly twenty times the work on this graph.
- **Cardinality in a time-series store:** a tag with unbounded values (a user id, a request id) creates
  a series per value; InfluxDB's docs tie query performance to keeping series cardinality down.
- **Last-write-wins** in a wide-column store silently keeps one of two concurrent updates.

Running cost of the stand-ins: rollup jobs, partition creation ahead of time, and vacuum. Of a dedicated
store: a cluster to run (or a service to buy), a client library in every runtime, and a pipeline to keep
it in step with the source of truth.

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (scratch cluster on tmpfs, default settings, `TimeZone` UTC):

- The time-series setup and query, twice without and twice with BRIN; the BRIN size. A re-run of the
  block in a fresh database took 43.9 ms without the index, its first query after loading.
- `DELETE` against `DROP TABLE` on a partition, each after `CHECKPOINT`, with WAL from
  `pg_current_wal_lsn`.
- The partition-read block in two fresh databases (once as shown, once with `COSTS OFF, TIMING OFF`),
  and 200 more minutes inserted after `CLUSTER` in the first (400 rows on 204 heap pages).
- The graph setup; 2 to 5 hops and the unbounded variant, twice each with
  `max_parallel_workers_per_gather = 0`.
- The Find the bug and its fix, substituted, on one generated day: per hour 2,000 requests at 120–139 ms
  from 09:00 to 17:59, otherwise 200 at 40–59 ms.

Not checked:

- Cassandra (consistency levels, last write wins, query-driven modeling), InfluxDB 2 with TSM (tags,
  fields, series keys) and Neo4j (relationships stored with nodes): from their docs, read 2026-12-18;
  none was run.
- That a graph database's step is cheaper than an index probe, and that time-series engines compress
  better than PostgreSQL: claims, not measured.
- TimescaleDB; Cassandra's lightweight transactions; graph databases scaling out less easily; the
  versions and dates in "Why it exists": from memory.
- The readings fit in shared buffers; a larger-than-memory table would add disk reads to both plans.

## Sources

- [PostgreSQL 18 — BRIN indexes](https://www.postgresql.org/docs/18/brin.html)
- [PostgreSQL 18 — Table partitioning](https://www.postgresql.org/docs/18/ddl-partitioning.html)
- [PostgreSQL 18 — `WITH` queries (recursive)](https://www.postgresql.org/docs/18/queries-with.html)
- [Apache Cassandra — Dynamo (replication, consistency levels)](https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html)
- [Apache Cassandra — Data modeling introduction](https://cassandra.apache.org/doc/latest/cassandra/developing/data-modeling/intro.html)
- [InfluxDB v2 — Data elements](https://docs.influxdata.com/influxdb/v2/reference/key-concepts/data-elements/)
- [Neo4j — What is a graph database](https://neo4j.com/docs/getting-started/graph-database/)
- [Chang et al. — Bigtable, OSDI 2006](https://research.google/pubs/bigtable-a-distributed-storage-system-for-structured-data/)
- [Stonebraker and Çetintemel — "One Size Fits All", ICDE 2005](https://cs.brown.edu/~ugur/fits_all.pdf)
- Martin Kleppmann, *Designing Data-Intensive Applications*, chapters 2 (graph models) and 3 (LSM trees)
