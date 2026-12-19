---
title: When a relational DB is the wrong tool (and how rarely that's true)
phase: 02-data
section: beyond-relational
status: learning
updated: 2026-12-18
---

## What it is

The decision whether a dataset, under its load, gains more from a relational DBMS's guarantees than they
cost. What the guarantees are (planning, atomic transactions, durability, concurrency control,
constraints) is [What a relational database does for
you](../relational-fundamentals/what-a-database-does.md). This topic is about their price, which in a
stock PostgreSQL deployment is:

- **One primary takes every write.** Replicas serve reads; write capacity is one machine's.
- **Work on every write:** a WAL record flushed at commit, index maintenance, constraint checks, and row
  versions for vacuum to clean up.
- **Connections are server processes,** limited in number (100 on the scratch cluster here) and pooled
  by the client ([Connection pooling](../performance/connection-pooling.md)).
- **The schema is declared up front,** and changing it is a migration ([Zero-downtime
  migrations](../schema-evolution/zero-downtime-migrations.md)).

The guarantees cost more than they give in four cases. Each comes with the test that makes it real:

1. **Write volume or shape beyond one primary.** Sustained writes that one machine cannot absorb after
   batching, indexing review and a larger instance; or writes that must be accepted in several regions
   at once. The relational answers are sharding ([Phase 10 — Sharding](../../10-scaling/sharding.md))
   and distributed SQL ([Phase 10 — Distributed SQL](../../10-scaling/distributed-sql.md)); the other
   answer is a store partitioned by key from the start. (Here "partition" means placement across
   machines; PostgreSQL's table partitioning is a different thing, as defined in [Datastore
   families](datastore-families.md).)
2. **Every access is by one key, at very high scale.** Each read and write names a single key (a
   session, a cart, a device's last state), nothing queries across keys, and no transaction spans two.
   The planner, joins and multi-row transactions go unused but are still paid for. A key-value or
   document store partitioned by that key spreads the load over machines.
3. **No stable schema and no queries across records.** Payloads whose shape varies by source and which
   are only stored and fetched whole by id: raw webhook bodies, scraped pages, archived events. No rule
   spans records, so constraints and the planner have nothing to do. A `jsonb` column ([JSONB vs
   normalized columns](../modeling-patterns/jsonb-vs-normalized-columns.md)) or [object
   storage](object-storage.md) already holds these, so this case alone rarely justifies a new database.
4. **An operational constraint.** Short-lived functions that cannot hold a pool; a team with nobody to
   run a database; traffic that falls to zero for days. A managed store with an HTTP API and per-request
   billing has no connections to exhaust and nothing to patch ([Phase 8 —
   Serverless](../../08-infrastructure-and-delivery/serverless.md)).

How rarely: the measured ceiling of one ordinary machine is below, and the test is the system's own
measured peak against it, not a projection.

## Why it exists (what came before)

In the mid-2000s, companies with web-scale traffic published systems that dropped parts of the
relational bargain on purpose: Google's Bigtable (2006), a wide-column store over a distributed file
system, and Amazon's Dynamo (2007), a key-value store that stayed writable through failures by giving up
strong consistency. Stonebraker and Çetintemel's "One Size Fits All" (2005) argued that specialised
engines beat a general-purpose DBMS by an order of magnitude in their own niche. "NoSQL" became the
label in 2009. The pendulum then swung back part of the way: PostgreSQL added `jsonb`, distributed SQL
databases put SQL and transactions over partitioned storage, and DynamoDB and MongoDB added multi-record
transactions. The question stopped being SQL against NoSQL and became which guarantees a given dataset
needs. This history is from memory.

## Smallest example

The ceiling of one primary, measured with `pgbench` on PostgreSQL 18.7. The setup: an AMD Ryzen 7 5800X
(8 cores, 16 threads), default settings (`shared_buffers` 128 MB, `synchronous_commit` on), the data
directory on tmpfs, clients on the same machine over the Unix socket, `-M prepared`, two runs each (15
s, 10 s for the counters). Setup, once, after `pgbench -i -s 10` (1,000,000 rows in `pgbench_accounts`):

```sql
CREATE TABLE events (id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY, user_id bigint NOT NULL,
                     kind text NOT NULL, at timestamptz NOT NULL DEFAULT now());
CREATE INDEX ON events (user_id, at);
CREATE TABLE counters (article_id bigint PRIMARY KEY, views bigint NOT NULL);
INSERT INTO counters SELECT g, 0 FROM generate_series(1, 1000) g;
```

The per-transaction scripts, one file each (`TRUNCATE events` before each insert run):

```sql
-- lookups: pgbench -S, the built-in script
\set aid random(1, 100000 * :scale)
SELECT abalance FROM pgbench_accounts WHERE aid = :aid;
-- insert.sql
\set uid random(1, 1000000)
INSERT INTO events (user_id, kind) VALUES (:uid, 'view');
-- batch.sql: 100 rows per commit
INSERT INTO events (user_id, kind) SELECT 1 + (random() * 999999)::bigint, 'view' FROM generate_series(1, 100);
-- hot.sql: one counter row; spread.sql: \set a random(1, 1000) and article_id = :a
UPDATE counters SET views = views + 1 WHERE article_id = 1;
```

| Clients | Key lookups per second | Single-row inserts per second | Rows per second, 100 per commit |
|---|---|---|---|
| 1 | 45,156–46,032 | 34,852–35,372 | 280,200–280,800 |
| 8 | 248,688–251,461 | 176,037–178,764 | 709,300–712,700 |
| 16 | 447,705–447,938 | 200,666–200,995 | 652,000–656,800 |

What these numbers do and do not say:

- **The commit rate is an upper bound.** On tmpfs a WAL flush costs nothing. On a disk, each commit
  waits for its flush, and how many commits share one flush decides the rate; that was not measured.
- **There is no network.** By arithmetic, not measured: a client 1 ms away waits at least 1 ms per
  statement, so one connection does at most about a thousand a second, and the server's rate needs that
  many more connections.
- **The writes were spread over many rows.** Updates to one hot row queue on its lock: `hot.sql` ran at
  33,908–33,933 a second with 1 client and 39,423–39,938 with 16, against 203,002–203,035 for
  `spread.sql` with 16.
- **The data fits in memory.** 1,000,000 accounts and the `events` table stayed in the buffer cache. A
  working set larger than RAM turns lookups into disk reads.
- **`pgbench` shared the CPU** with the server; what that cost the server was not measured.

So one machine of this size served hundreds of thousands of key lookups a second and, without disk
flushes, around two hundred thousand single-row commits, or several hundred thousand rows a second in
batches of 100. A system whose measured peak is a few thousand key lookups a second is two orders of
magnitude below that, and case 2 is not its case.

Classifying the data of one content platform against the four cases:

| Dataset | Case | Where it goes |
|---|---|---|
| Articles, authors, comments, tags | none: related, constrained, queried in new ways | PostgreSQL |
| Article view counts, 2,000 increments a second at peak | none, if batched (below) | PostgreSQL, or [a counter in Redis](../../04-caching-and-performance/redis-fundamentals.md) if it must be in memory |
| Login sessions | 2, but at a scale one primary serves | PostgreSQL or Redis; the scale does not force a move |
| Raw webhook payloads kept 30 days | 3 | a `jsonb` column, or object storage |
| Device telemetry, 50,000 points a second, queried by time | none at this rate: a quarter of the single-row rate here, and batches go higher | a table partitioned by time; a time-series store if it grows past a ceiling measured on its own disks ([families](datastore-families.md)) |

The view counter is the trap in that table. 2,000 increments a second is far below the hot-row rate
measured here, but that was on tmpfs. An update holds the row's lock until its commit is flushed, so on
a disk one hot row's rate is bounded by flush latency (not measured). Counting views as inserted rows,
or adding them up in the application and writing once a second, removes the hot row.

## Tradeoffs & when it's wrong

**The case for staying relational.** One store keeps transactions and constraints across every table,
and a question nobody planned for is a new query, not a new data layout. The measured headroom of one
machine is large, and a bigger machine, read replicas, caching and partitioning come before any second
store. Every added store brings its own backups, upgrades, monitoring, failure modes and on-call
knowledge, and a pipeline to keep it in step ([Polyglot persistence](polyglot-persistence.md)).

**The case for leaving.** A store partitioned by key from the start scales writes by adding partitions,
without a resharding project, and its per-request cost depends on the key read, not the size of the data
(DynamoDB's docs; not measured here). A managed store with an HTTP API removes connection limits, vacuum
and version upgrades from the team's work. Multi-region writes are built into some (DynamoDB global
tables, Cassandra) rather than bolted on. And the discipline of listing access patterns first ([Document
stores](document-stores.md)) rules out the slow unplanned query by refusing it.

Recommendation, given those cases: start every dataset in PostgreSQL. Move a dataset, not the whole
application, when one of the four cases is measured, after the relational fixes (indexes, batching,
pooling, a larger instance, replicas) have been tried.

### What would change the answer

- **Is the sustained write rate, measured after batching, near what one primary absorbs on your disks?**
  Yes: partition the writes, by sharding or a store partitioned by key for that dataset. If the figure
  is a growth projection, stay, and measure again when it is not.
- **Does every access name one key, with no query, uniqueness rule or transaction across keys?** Yes, at
  a rate one primary cannot serve: a key-value or document store fits and scales by partition. Any
  cross-key query, report or rule: stay relational, or plan to build those in the application.
- **Must writes be accepted in more than one region at once?** Yes: a store with multi-region writes and
  a conflict policy ([Phase 10 — Multi-region](../../10-scaling/multi-region.md)). No: a single primary
  with replicas in other regions.
- **Are the variable-shape records only ever stored and fetched whole, by id?** Yes: they use no planner
  and no constraints; a `jsonb` column holds them, and object storage or a key-value store holds them
  more cheaply once they are large or many. If anything filters or reports across them, stay relational:
  that is the planner's and the indexes' work.
- **Can the compute hold a connection pool?** Long-running servers: yes, and connections are no reason
  to move. Short-lived functions without a pooling proxy: an HTTP-API store removes the problem, or add
  a proxy and stay ([Phase 8 — Serverless](../../08-infrastructure-and-delivery/serverless.md)).
- **Is the reason "it's slow"?** If the slow query has not been through `EXPLAIN` and indexing ([Reading
  `EXPLAIN ANALYZE`](../performance/explain-analyze.md)), a new store moves the problem. If the primary
  is measured as saturated after that, one of the cases above applies.

## Failure modes & operational cost

- **Leaving too early.** Constraints and transactions get reimplemented in application code, joins
  become loops of key lookups across services, and every new question becomes a scan or an export to a
  warehouse.
- **Leaving for case 3 when it was not case 3.** The "schemaless" data turns out to be queried, so the
  new store needs indexes anyway, and old records keep old shapes.
- **Leaving too late.** A single primary at its ceiling is resharded under load, the hardest time to do
  it ([Phase 10 — Sharding](../../10-scaling/sharding.md)).
- **Two stores out of step.** A write that reaches one store and not the other leaves them disagreeing
  until something repairs it ([Phase 6 — The transactional
  outbox](../../06-async-and-distributed/transactional-outbox.md)).

Running cost of leaving: the new store's backups and restore drills, upgrades, monitoring, capacity
planning, client libraries in every runtime, and the knowledge to debug it at 3 a.m. Of staying: the
single primary's ceiling, connection management, vacuum, and migrations.

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (scratch cluster, default settings, data directory on tmpfs,
pgbench 18.7 on the same host):

- The setup and scripts exactly as shown, run in a fresh cluster: lookups, single-row and batched
  inserts at 1, 8 and 16 clients, and both counters at 1 and 16, two runs each; `max_connections` 100.

Not checked:

- The commit rate on a real disk, and over a network; both are lower, by amounts not measured.
- That DynamoDB's per-request cost does not grow with data size, and multi-region writes in DynamoDB
  global tables and Cassandra: from their docs (Cassandra's replication page), not run.
- The history in "Why it exists", including the dates.
- The classification table's rates are an example, not measurements of a real platform.

Candidate for `practiced`: measure your own system's peak write and read rates, and run the same
`pgbench` scripts on the hardware it runs on.

## Sources

- [PostgreSQL 18 — `pgbench`](https://www.postgresql.org/docs/18/pgbench.html)
- [PostgreSQL 18 — WAL configuration (commit and flush)](https://www.postgresql.org/docs/18/wal-configuration.html)
- [PostgreSQL 18 — High availability and replication](https://www.postgresql.org/docs/18/high-availability.html)
- [Stonebraker and Çetintemel — "One Size Fits All": An Idea Whose Time Has Come and Gone, ICDE 2005](https://cs.brown.edu/~ugur/fits_all.pdf)
- [DeCandia et al. — Dynamo: Amazon's highly available key-value store, SOSP 2007](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
- [Chang et al. — Bigtable: A distributed storage system for structured data, OSDI 2006](https://research.google/pubs/bigtable-a-distributed-storage-system-for-structured-data/)
- [Amazon DynamoDB — Read consistency, including global tables](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html)
- [Apache Cassandra — Dynamo (replication across datacenters)](https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html)
- [Amazon DynamoDB — NoSQL design for DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-general-nosql-design.html)
- Martin Kleppmann, *Designing Data-Intensive Applications*, chapters 2 and 6
