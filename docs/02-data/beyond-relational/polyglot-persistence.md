---
title: Polyglot persistence and the cost of every additional datastore you adopt
phase: 02-data
section: beyond-relational
status: learning
updated: 2026-12-18
---

## What it is

Polyglot persistence means keeping each dataset in the store that suits it: rows in PostgreSQL, files in
object storage, search in a search engine, sessions in Redis. Which store suits which data is the rest of
this section ([When a relational DB is the wrong tool](when-not-relational.md), [Document
stores](document-stores.md), [Datastore families](datastore-families.md), [Full-text
search](full-text-search.md), [Vector search](vector-search.md), [Object storage](object-storage.md)).
This topic is the price of each store added, which comes in two parts.

**Operating cost**, paid every day whether or not anything breaks: backups and practised restores
([Phase 7 — Backups](../../07-reliability-and-operations/backups.md)); metrics and alerts ([Phase 7 —
Metrics](../../07-reliability-and-operations/metrics.md)); upgrades and security patches ([Phase 3 —
Patch cadence](../../03-security/data-protection-and-operations/disclosure-and-patch-cadence.md));
capacity, access policies and credentials; a client library in every runtime and a container in every
development environment and CI run; someone on call who can debug it ([Phase 7 —
On-call](../../07-reliability-and-operations/on-call-and-incidents.md)); and one more place a deletion
request or retention rule must reach ([Phase 3 — PII
handling](../../03-security/data-protection-and-operations/pii-and-data-classification.md)).

**Consistency cost**, meaning here that two stores agree with each other; what a reader of one store
sees is the other sense, [Phase 6 — Consistency
models](../../06-async-and-distributed/consistency-models.md). No transaction spans two stores. A
change that must reach both is a *dual write*, and a failure between the two writes leaves the stores
disagreeing. What repairs that depends on the role the new store plays:

- **A derived store** holds a copy computed from the source of truth: a search engine's copy of the
  text (an OpenSearch index), embeddings in a vector store, a cache, a read model. Drift is repaired by
  rebuilding from the source, and readers see the copy lag behind. Feeding it reliably is the [Phase 6 — transactional
  outbox](../../06-async-and-distributed/transactional-outbox.md) or [Phase 6 — Change Data
  Capture](../../06-async-and-distributed/change-data-capture.md); this topic does not re-teach them.
- **A co-owning store** holds data that nothing else has, such as file bytes, while PostgreSQL holds the
  reference. It cannot be rebuilt. A failure leaves an orphan (an object no row points to) or a dangling
  reference (a row pointing at nothing). Write ordering decides which, and reconciliation finds them.

A request that needs both stores is up only when both are: two stores each up 99.9% of the time give about
99.8% (0.999 × 0.999) if their failures are independent, and between 99.8% and 99.9% if they are
correlated (arithmetic, not measured).

## Why it exists (what came before)

For decades one relational database held everything an application stored. Stonebraker and Çetintemel
argued in 2005 that one engine cannot be best at every workload. The NoSQL wave followed, and Martin
Fowler's 2011 note named the result "polyglot persistence". Microservices, each with its own database,
multiplied the stores. The counter-movement, "just use Postgres", rests on extensions and features that
cover search, vectors, queues and documents inside one database. This history is from memory.

## Smallest example

**The operating cost you can see on a laptop.** Each store ran in its own container on one machine. The
times are from `docker run` until the store reported ready, the first start included, over two runs.
Memory is `docker stats` after 60 s idle:

| Store (image) | Image size (10⁶ bytes) | Start to ready | Idle memory |
|---|---|---|---|
| PostgreSQL 18.7 (`pgvector/pgvector:pg18`), `initdb` included | 690 | 1.29–1.33 s | 30.7–31.2 MiB |
| MinIO 2025-07-23 (`bitnamilegacy/minio`) | 399 | 0.54–0.64 s | 85.2–90.9 MiB |
| OpenSearch 3.10.1 (single node, 512 MiB heap) | 2,885 | 13.4 s both runs | 1.04–1.08 GiB |

Every developer machine and CI job that runs the system pays this. Production sizing is a separate
question, and was not measured.

**A dual write, PostgreSQL and object storage.** Documents are stored as an object for the bytes and a
row for the metadata. PostgreSQL 18.7 ran on a scratch cluster; MinIO ran as in [Object
storage](object-storage.md).

```sql
CREATE TABLE users (
  id           bigint PRIMARY KEY,
  name         text   NOT NULL,
  avatar_key   text,
  avatar_type  text,
  avatar_bytes bigint
);
CREATE TABLE documents (
  id           uuid        PRIMARY KEY,
  owner_id     bigint      NOT NULL REFERENCES users,
  object_key   text        NOT NULL UNIQUE,
  bytes        bigint      NOT NULL,
  content_type text        NOT NULL,
  created_at   timestamptz NOT NULL DEFAULT now()
);
INSERT INTO users (id, name) VALUES (1, 'Ana'), (2, 'Ben');
```

In Python (boto3, psycopg):

```python
import os
from uuid import UUID, uuid4

import boto3
import psycopg
from botocore.config import Config

s3 = boto3.client("s3", endpoint_url=os.environ["S3_URL"], config=Config(s3={"addressing_style": "path"}))
db = psycopg.connect(os.environ["DATABASE_URL"], autocommit=True)
BUCKET = "documents"

def store_document(owner_id: int, body: bytes, content_type: str) -> UUID:
    doc_id = uuid4()
    key = f"documents/{doc_id}"
    s3.put_object(Bucket=BUCKET, Key=key, Body=body, ContentType=content_type,
                  Metadata={"owner-id": str(owner_id)})
    try:
        db.execute("INSERT INTO documents (id, owner_id, object_key, bytes, content_type)"
                   " VALUES (%s, %s, %s, %s, %s)", (doc_id, owner_id, key, len(body), content_type))
    except psycopg.errors.IntegrityError:
        s3.delete_object(Bucket=BUCKET, Key=key)
        raise
    return doc_id
```

In TypeScript (AWS SDK v3, node-postgres):

```typescript
import { randomUUID } from "node:crypto";
import { DeleteObjectCommand, PutObjectCommand, S3Client } from "@aws-sdk/client-s3";
import pg from "pg";

export const s3 = new S3Client({ endpoint: process.env.S3_URL, region: process.env.AWS_REGION, forcePathStyle: true });
export const db = new pg.Pool({ connectionString: process.env.DATABASE_URL });
const BUCKET = "documents";

export async function storeDocument(ownerId: number, body: Uint8Array, contentType: string): Promise<string> {
  const docId = randomUUID();
  const key = `documents/${docId}`;
  await s3.send(new PutObjectCommand({ Bucket: BUCKET, Key: key, Body: body, ContentType: contentType,
                                       Metadata: { "owner-id": String(ownerId) } }));
  try {
    await db.query(
      `INSERT INTO documents (id, owner_id, object_key, bytes, content_type) VALUES ($1, $2, $3, $4, $5)`,
      [docId, ownerId, key, body.length, contentType]);
  } catch (err) {
    if (err instanceof pg.DatabaseError && err.code?.startsWith("23")) {
      await s3.send(new DeleteObjectCommand({ Bucket: BUCKET, Key: key }));
    }
    throw err;
  }
  return docId;
}
```

In both runtimes a document was stored with matching size, type and `owner-id` metadata. For a missing
owner the insert failed (`23503`) and the delete removed the object. That delete is a compensating
action ([Phase 6 — Sagas](../../06-async-and-distributed/sagas-and-compensation.md)), and it can fail
too. It runs only on a constraint violation (SQLSTATE class 23), an answer from PostgreSQL that the row
was refused. Any other error, a lost connection above all, may come after the commit: the object stays,
and reconciliation decides.

**Reproduced failures.** Each case ran in a fixed order. MinIO was made unreachable with `docker pause`,
and the harness's S3 client had a 2 s timeout and one attempt:

| Order and failure | Result |
|---|---|
| Row first, then object; MinIO unreachable | the insert committed and the `PUT` timed out: a dangling row, and a reader's `GET` got `NoSuchKey` |
| Object first; MinIO unreachable | the `PUT` timed out; nothing written anywhere |
| Object first; the insert failed (no such owner) | the compensating delete removed the object; nothing left |
| Object first; the insert failed while MinIO was unreachable | an orphaned object, and `ReadTimeoutError` raised with the `ForeignKeyViolation` as its context |
| Object first; the insert committed, and its reply was lost | a connection error (`OperationalError`; in node-postgres, "Connection terminated unexpectedly"), and both stores agree; deleting on any error left a dangling row |

To force the fourth case: S1 held user 2 `FOR UPDATE`, and `store_document` stored its object and waited
on the foreign-key check. MinIO was then paused, and S1 deleted user 2 and committed. For the last, a
proxy between client and server closed the connection once PostgreSQL had committed (its `ReadyForQuery`
sent), without passing the reply on.

Writing the object first, and deleting it only when the row was refused, turns each failure into an
orphan, which no reader sees. Writing the row first can expose a broken row to readers.

**Detecting drift.** A reconciliation compared the keys listed under `documents/` with the rows, and
found one dangling row and one orphan. On MinIO, listing 10,000 keys took 11 list requests and 0.86–0.92
s (three runs). Two cautions:

- A key counts as an orphan only once it is older than any upload still in flight.
- A dangling row can be found but not repaired: the bytes exist nowhere else.

A derived store is the opposite case: [Full-text search](full-text-search.md) loaded its OpenSearch
index in 1.7 s, the cost of a rebuild from the source of truth at that size, and reproduced a dual write
that left the two stores with different titles. Here, the object's `owner-id` metadata, returned by
`HeadObject`, is enough to rebuild part of a row lost after an orphaning failure.

### Find the bug

Users can replace their avatar. Downloads read `avatar_key` and `avatar_type` from the user's row, and
fetch the object. The connection passed in is opened with `autocommit=True`; `s3` and `BUCKET` are the
module's above. Its tests pass.

```python
import psycopg
from psycopg.rows import TupleRow

from pp_doc import s3, BUCKET

def replace_avatar(db: psycopg.Connection[TupleRow], user_id: int, body: bytes, content_type: str) -> None:
    key = f"avatars/{user_id}"
    s3.put_object(Bucket=BUCKET, Key=key, Body=body, ContentType=content_type)
    cur = db.execute("UPDATE users SET avatar_key = %s, avatar_type = %s, avatar_bytes = %s WHERE id = %s",
                     (key, content_type, len(body), user_id))
    if cur.rowcount != 1:
        raise LookupError(user_id)
```

<details><summary>Answer</summary>

Every version of a user's avatar is written to the same key, so the `PUT` destroys the old bytes before
PostgreSQL has decided anything. Each store is then last-writer-wins on its own, in its own order.

Reproduced twice, starting each time from a 12,000-byte PNG:

- **The `UPDATE` fails after the `PUT`.** Another session held the row `FOR UPDATE`, and the writer had
  `lock_timeout` 1 s. The function raised `LockNotAvailable`, yet the object was already the new
  30,000-byte JPEG. The row still said `image/png`, 12,000, and the old PNG was gone.
- **Two replacements race.** W1 stored a PNG and paused after the `PUT`. W2 stored a JPEG and updated
  the row. W1 then updated the row. Result: the row described W1's PNG, and the object held W2's JPEG.

Fix: give each version its own key, and make the row the only switch between versions. Delete the old
object after commit:

```python
from uuid import uuid4

def replace_avatar(db: psycopg.Connection[TupleRow], user_id: int, body: bytes, content_type: str) -> None:
    key = f"avatars/{user_id}/{uuid4()}"
    s3.put_object(Bucket=BUCKET, Key=key, Body=body, ContentType=content_type)
    with db.transaction():
        old = db.execute("SELECT avatar_key FROM users WHERE id = %s FOR UPDATE", (user_id,)).fetchone()
        if old is None:
            raise LookupError(user_id)
        db.execute("UPDATE users SET avatar_key = %s, avatar_type = %s, avatar_bytes = %s WHERE id = %s",
                   (key, content_type, len(body), user_id))
    if old[0] is not None:
        s3.delete_object(Bucket=BUCKET, Key=old[0])
```

In both runs the fixed version left the row and its object agreeing:

- After the lock timeout, the row and the PNG were untouched, and the new JPEG was an orphan.
- After the race, the row and its object were W1's PNG, and W1 had deleted W2's object.

The fix has costs:

- Failed replacements leave orphans, so a sweeper with an age guard is needed.
- A reader that fetched the old key just before the delete can get a 404, as can a CDN or a cached URL.
  Delaying the delete, through a lifecycle rule or the sweeper, closes that window.
- Each replacement is one more request.
- If the final delete fails, the function raises although the replacement committed, and the old
  object is orphaned: catch and log that error, and leave the object to the sweeper.

</details>

## Tradeoffs & when it's wrong

**The case for PostgreSQL for everything.** One transaction covers every dataset, so there are no dual
writes, no lag and no drift. One backup and one point-in-time restore cover all of it, with one set of
skills, metrics and access rules. This section measured how far one machine goes:

- full-text search with a median of 0.71–0.77 ms at the client;
- HNSW vector search at recall 0.98–1.00 in 0.5–0.7 ms over 100,000 vectors;
- documents as `jsonb`;
- hundreds of thousands of key lookups a second on one machine (with the data in memory).

Queues with `SKIP LOCKED` ([Phase 6 — Task queues](../../06-async-and-distributed/task-queue-libraries.md))
and `LISTEN/NOTIFY` stretch it further. Each store not added saves all of the operating cost above.

**The case for a dedicated store.** An engine built for one workload beats the general one there:

- OpenSearch answered a common word in 3.1 ms where PostgreSQL took 55.8 ms, at 21,300 matches, with
  BM25 ranking and typo tolerance;
- under a tenant filter it kept recall at 1.000 where pgvector's default plan gave 0.623–0.636;
- object storage kept 107 MiB of WAL per 100 MiB of files out of the database.

A separate store also takes its load off the primary and scales on its own. A managed service (S3,
DynamoDB) removes servers, patches and capacity planning from the team's work. What remains is the
consistency cost and its bill.

Recommendation, given those cases: start with PostgreSQL alone. Add a store for one dataset when a
measured requirement fails there after tuning. Prefer a store that is derived and rebuildable, or
managed. Object storage for file bytes is usually the first and cheapest addition. Feed derived stores
from an outbox or CDC. Write a co-owning store's object before the row that points to it, under a new
key per version; delete it only when the row was refused, and never overwrite a key a row points to.

### What would change the answer

- **Has a requirement been measured failing in PostgreSQL after tuning?** That means ranking users
  judge, latency at your match counts, filtered recall, write rate or file volume. Yes: a dedicated
  store for that dataset. A projection, a feature list or "the right tool" is not a measurement: stay.
- **Can the new store be rebuilt from PostgreSQL?** Yes (search, vectors, caches): a lower bar to add;
  the cost is a pipeline, lag and rebuild time. No (file bytes, an event log kept only there): a higher
  bar, since it also needs its own backups, a restore that lines up with the database's, and
  reconciliation.
- **Is it a managed service with no servers to run?** Yes: the operating cost becomes limits and bills,
  and the consistency cost stays. Self-hosted: add upgrades, capacity and on-call knowledge, or do not
  add it.
- **Must a user see their write in both stores at once?** Yes: keep that data in one store and one
  transaction, or have the UI wait for the copy. Behind an outbox the request never waits for the
  copy. A lag of the sync's delay is acceptable: a second store is open.
- **Is there someone who has restored it and can debug it at night?** No: do not add it, or buy it
  managed. Yes: its operating cost is already partly paid.

## Failure modes & operational cost

- **Half-done dual writes.** A row pointing at nothing, or an object nothing points to (reproduced
  above). A search engine's copy with the old title ([Full-text search](full-text-search.md)).
- **Silent drift.** Nothing compares the stores, so the disagreement surfaces as a user's bug report.
  Run the reconciliation on a schedule, and alert on its counts.
- **Restores that do not line up.** PostgreSQL restored to 10:00 next to a bucket as of now refers to
  objects deleted since then, unless bucket versioning keeps them (docs), and objects created after
  10:00 become orphans. Rebuild derived stores after any restore.
- **Outages compound.** A request that touches three stores fails when any of the three does.
- **Deletion misses a store.** A user's data is erased from PostgreSQL but not from the search engine's
  copy, the bucket or the backups.
- **Skills decay.** The store nobody has touched for a year is the one whose restore fails when needed.

Running cost: everything in "What it is", for each store; the sync pipelines and their monitoring; the
reconciliation jobs; and the development environment (1.04–1.08 GiB idle for OpenSearch alone here).

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (scratch cluster; the `pgvector/pgvector:pg18` container for
the start-up table), MinIO (`bitnamilegacy/minio:2025.7.23-debian-12-r5`) and
`opensearchproject/opensearch:3.10.1`, with Python 3.14.8, boto3 1.45.3, psycopg 3.3.10
(`mypy --strict`), Node 24, @aws-sdk/client-s3 3.1193.0 and pg 8.23.1 (`tsc --strict`): the start-up
table, twice; both snippets; the four failure orders as interleaved (re-run with the fixed Python),
the lost reply in both runtimes, and the reconciliation counts; the listing time; the Find the bug and
its fix, in the lock-timeout run and the race. The sibling topics' figures are quoted from them, not
re-run.

Not checked: production sizing of any store; `SKIP LOCKED` queues and `LISTEN/NOTIFY` (not run here);
restoring PostgreSQL and a versioned bucket to one instant, and S3 Inventory for reconciling large
buckets (S3 docs only); the history in "Why it exists", from memory.

## Sources

- [Martin Fowler — PolyglotPersistence (2011)](https://martinfowler.com/bliki/PolyglotPersistence.html)
- [Stonebraker and Çetintemel — "One Size Fits All": An Idea Whose Time Has Come and Gone, ICDE 2005](https://cs.brown.edu/~ugur/fits_all.pdf)
- [Amazon S3 User Guide — Data consistency model](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html#ConsistencyModel); [Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html); [S3 Inventory](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-inventory.html)
- [PostgreSQL 18 — Explicit locking (row-level locks)](https://www.postgresql.org/docs/18/explicit-locking.html); [Client connection defaults (`lock_timeout`)](https://www.postgresql.org/docs/18/runtime-config-client.html)
- [Docker — `docker stats`](https://docs.docker.com/reference/cli/docker/container/stats/)
- Martin Kleppmann, *Designing Data-Intensive Applications*, chapters 11 and 12 (derived data, keeping systems in sync)
