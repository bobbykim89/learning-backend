---
title: "Object storage: S3 semantics, consistency, lifecycle, storage classes"
phase: 02-data
section: beyond-relational
status: learning
updated: 2026-12-18
---

## What it is

An object store keeps byte strings (objects) under keys in buckets, behind an HTTP API. Amazon S3's API
is the common interface; MinIO and others implement it. Its semantics differ from a file system's:

- **A flat key namespace.** `photos/2006/a.jpg` is one key of up to 1,024 bytes, not a file in folders.
  A listing with `Prefix` and `Delimiter="/"` rolls keys up into `CommonPrefixes`, which is all a
  "folder" is. A prefix is any leading string: on MinIO, `Prefix="photos"` matched `photosynthesis.txt`.
- **Whole-object writes.** `PutObject` replaces the object; a read can take a byte range, a write cannot.
  A general-purpose bucket has no append and no rename; both exist only in S3 Express One Zone directory
  buckets (docs). A rename is `CopyObject` then `DeleteObject`: a failure between leaves both keys.
- **Conditional writes.** `If-None-Match: *` writes only if no current object has the key; `If-Match:
  <ETag>` only if the object is unchanged since it was read. Otherwise 412, and under concurrency S3 may
  answer 409 (docs). This is [optimistic concurrency](../transactions-and-concurrency/optimistic-vs-pessimistic-locking.md)
  on one key; nothing spans two keys.
- **Versioning**, per bucket. Every write keeps the previous version; a plain `DELETE` adds a *delete
  marker* that hides the object; any version can be read by id, or deleted by id (docs). Every version is billed (docs).

**Consistency** (terms as in [Phase 6 — Consistency models](../../06-async-and-distributed/consistency-models.md)).
The S3 User Guide states strong read-after-write consistency for object `PUT` and `DELETE`, listings
included: "Any read (GET or LIST request) that is initiated following the receipt of a successful PUT
response will return the data written by the PUT request." A reader of one key gets the old or the new
data, never part of either. Concurrent `PUT`s to one key are last-writer-wins, with no locking and no
atomic update across keys. Bucket configuration is eventually consistent: after first enabling
versioning, wait 15 minutes before writing. All of this is docs-only: a single MinIO node read its own
writes in 200 rounds of put, read, overwrite, list and delete, which says nothing about S3's replicas.

**Multipart upload** stores one object as numbered parts. `CreateMultipartUpload` returns an upload id;
`UploadPart` stores parts 1 to 10,000, each 5 MiB to 5 GiB except the last; `CompleteMultipartUpload`
lists each part number with its ETag and joins them in part-number order. Objects reach 48.8 TiB this
way, and the docs suggest it from 100 MB; parts upload in parallel and a failed part is retried alone.
On MinIO, completion refused 4 MiB parts that were not last (`EntityTooSmall`) and an unsorted list
(`InvalidPartOrder`), and a three-part object's ETag was the MD5 of the parts' MD5s plus `-3`, not the
MD5 of its bytes. The client flow (presigned part URLs, resumable uploads) is [Phase 5 — File
handling](../../05-api-design/file-uploads-and-downloads.md).

**Storage classes and lifecycle.** A storage class trades storage price against retrieval fee, delay
and a minimum billed duration. From the S3 User Guide, read 2026-12-18:

| Class | Read | Minimum duration | Minimum billed size, or per-object overhead |
|---|---|---|---|
| Standard | milliseconds | none | none |
| Standard-IA; One Zone-IA (one zone) | milliseconds, per-GB retrieval fee | 30 days | 128 KB |
| Intelligent-Tiering | tier moves by access; fee per monitored object | none | under 128 KB stays frequent |
| Glacier Instant Retrieval | milliseconds, retrieval fee | 90 days | 128 KB |
| Glacier Flexible Retrieval | restore first: 1–5 min expedited, 3–5 h, 5–12 h bulk | 90 days | overhead: 40 KB per object (8 KB at Standard rates) |
| Glacier Deep Archive | restore first: within 12 h, 48 h bulk | 180 days | overhead: 40 KB per object (8 KB at Standard rates) |

An object deleted, overwritten or transitioned before its minimum duration is charged for the rest of
it. Lifecycle rules, per prefix or tag, transition objects after N days or expire current or noncurrent
versions; S3 applies them asynchronously and by default does not transition objects under 128 KB, which
a size filter can override (docs). Where the money goes is
[Phase 8 — Cost engineering](../../08-infrastructure-and-delivery/cost-engineering.md); no prices here.
MinIO accepted an `Expiration` rule but refused transitions to `GLACIER` or `STANDARD_IA`, and objects
written as `STANDARD_IA` (`InvalidStorageClass`).

## Why it exists (what came before)

Files on a server's disk die with it; a shared file system couples the machines. S3 (2006) put storage
behind HTTP, billed per gigabyte and request; until December 2020 overwrites and listings were eventually
consistent, hence older code that waits after writing. From memory.

## Smallest example

Results here are on MinIO unless a doc is cited: one node and one drive (Bitnami's archived image of
RELEASE.2025-07-23) in a local container, with Python 3.14.8 and boto3 1.45.3, and Node 24 with
@aws-sdk/client-s3 3.1193.0, both using the path-style addressing a local endpoint needs. Invoices are
written once, and a JSON manifest per customer lists them. In Python (boto3):

```python
import json
import os
from typing import Any, Callable

import boto3
from botocore.config import Config
from botocore.exceptions import ClientError

s3 = boto3.client("s3", endpoint_url=os.environ["S3_URL"], config=Config(s3={"addressing_style": "path"}))
BUCKET = "invoices"

def put_if_absent(key: str, body: bytes) -> bool:
    try:
        s3.put_object(Bucket=BUCKET, Key=key, Body=body, IfNoneMatch="*")
        return True
    except ClientError as e:
        if e.response["ResponseMetadata"]["HTTPStatusCode"] == 412:
            return False
        raise

def update_json(key: str, change: Callable[[dict[str, Any]], None], attempts: int = 5) -> dict[str, Any]:
    for _ in range(attempts):
        obj = s3.get_object(Bucket=BUCKET, Key=key)
        doc: dict[str, Any] = json.loads(obj["Body"].read())
        change(doc)
        try:
            s3.put_object(Bucket=BUCKET, Key=key, Body=json.dumps(doc).encode(), IfMatch=obj["ETag"],
                          ContentType="application/json")
            return doc
        except ClientError as e:
            if e.response["ResponseMetadata"]["HTTPStatusCode"] not in (409, 412):
                raise
    raise RuntimeError(f"{key}: still contended after {attempts} attempts")
```

In TypeScript (AWS SDK v3):

```typescript
import { GetObjectCommand, PutObjectCommand, S3Client, S3ServiceException } from "@aws-sdk/client-s3";

export const s3 = new S3Client({ endpoint: process.env.S3_URL, region: process.env.AWS_REGION, forcePathStyle: true });
export const BUCKET = "invoices";

const status = (e: unknown) => (e instanceof S3ServiceException ? e.$metadata.httpStatusCode : undefined);

export async function putIfAbsent(key: string, body: Uint8Array): Promise<boolean> {
  try {
    await s3.send(new PutObjectCommand({ Bucket: BUCKET, Key: key, Body: body, IfNoneMatch: "*" }));
    return true;
  } catch (e) {
    if (status(e) === 412) return false;
    throw e;
  }
}

export async function updateJson(
  key: string, change: (doc: Record<string, unknown>) => void, attempts = 5,
): Promise<Record<string, unknown>> {
  for (let i = 0; i < attempts; i++) {
    const obj = await s3.send(new GetObjectCommand({ Bucket: BUCKET, Key: key }));
    const doc = JSON.parse(await obj.Body!.transformToString()) as Record<string, unknown>;
    change(doc);
    try {
      await s3.send(new PutObjectCommand({ Bucket: BUCKET, Key: key, Body: JSON.stringify(doc),
                                           IfMatch: obj.ETag, ContentType: "application/json" }));
      return doc;
    } catch (e) {
      if (status(e) !== 409 && status(e) !== 412) throw e;
    }
  }
  throw new Error(`${key}: still contended after ${attempts} attempts`);
}
```

In both runtimes a second `put_if_absent` on an invoice returned false and kept the first body. In a
fixed order, A and B read the manifest, A wrote, then B wrote: a plain `PutObject` erased A's
entry, while `update_json` got 412, read again and wrote both entries on its second attempt. With eight
Python threads appending 25 entries each (two runs), a plain read-modify-write kept 33 and 50 of the
200; `update_json` (`attempts=100`) kept 200, after 257 and 279 attempts. Eight concurrent `If-None-Match`
writes to a new key, 20 times: one succeeded each time, seven got 412, and the winner's body stayed.

**Where this MinIO build (RELEASE.2025-07-23, Bitnami) and the S3 docs disagree**, each observed once:
a `PutObject` with `If-Match` on a missing key returned 200 and a later `GET` returned its body (S3:
404); `RenameObject` returned 200, `HEAD` then showed a 0-byte object at the new key and the 6-byte
source unchanged; and `ListMultipartUploads` with `Prefix="exports/"` listed nothing, while the exact
key listed the upload.

**Why the bytes stay out of the database**, measured on PostgreSQL 18.7 (scratch cluster, default
settings, tmpfs; twice, in fresh databases, with the same results; `pg_size_pretty`'s "MB" and "kB"
are written MiB and KiB below):

```sql
CREATE EXTENSION pgcrypto;
CREATE TABLE files (id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY, name text NOT NULL, data bytea NOT NULL);
SELECT pg_current_wal_lsn() AS before \gset
INSERT INTO files (name, data)  -- 100 different files of 1 MiB of random bytes
SELECT 'file-' || i,
       (SELECT string_agg(gen_random_bytes(1024), '') FROM generate_series(1, 1024) WHERE i > 0)
FROM generate_series(1, 100) i;
SELECT pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), :'before')) AS wal,
       pg_size_pretty(pg_table_size('files')) AS heap_and_toast;
SELECT pg_current_wal_lsn() AS before \gset
UPDATE files SET name = name || '.bin';
SELECT pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), :'before')) AS wal_rename_all;
SELECT octet_length(data) AS stored, octet_length(data::text) AS as_text FROM files WHERE id = 1;
DELETE FROM files WHERE id <= 50;
VACUUM files;
SELECT pg_size_pretty(pg_table_size('files')) AS after_delete_and_vacuum;
CREATE TABLE file_refs (id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY, name text NOT NULL, blob oid NOT NULL);
INSERT INTO file_refs (name, blob) SELECT name, lo_from_bytea(0, data) FROM files;
DELETE FROM file_refs WHERE id <= 25;
SELECT (SELECT count(*) FROM file_refs) AS rows_left,
       (SELECT count(*) FROM pg_largeobject_metadata) AS large_objects,
       pg_size_pretty(pg_table_size('pg_largeobject')) AS lo_storage;
```

- **Stored once, written twice.** 100 MiB of files took 104 MiB of heap and TOAST and 107 MiB of WAL;
  MinIO stored them in 101.6 MiB. The WAL copy is what every replica replays and every archive keeps
  for point-in-time recovery ([Phase 7 — Backups](../../07-reliability-and-operations/backups.md)).
- **Metadata edits stay cheap.** Renaming all 100 rows wrote 21 KiB of WAL: the TOAST pointer is kept.
- **Hex on the wire.** `data::text` is 2,097,154 bytes per 1 MiB file, and psycopg and node-postgres
  both fetched `data` as text by default (psycopg's binary cursor did not).
- **Deleting returns little.** After deleting the first 50 rows (`id <= 50`) and `VACUUM`, the table
  stayed 104 MiB; the same block deleting the last 50 (`id > 50`) left 53 MiB. Plain `VACUUM` gives back
  only empty pages at the end of the table and its TOAST table; other free space is reused by later
  rows, and only a rewrite (`VACUUM FULL`) returns it (docs).
- **Large objects outlive their rows.** Deleting 25 of 50 referencing rows left all 50 objects: 67 MiB
  for 50 MiB, in 2,048-byte chunks, 3.00 to an 8 KiB page. `pg_dump -Fc` wrote 112.3 MB (10⁶ bytes),
  orphans included; 59.8 MB (10⁶ bytes) with `--no-large-objects`.

### Find the bug

A nightly job builds export archives of 100 to 800 MiB in memory and stores each with `putLarge`, using
the client from the snippet above. Its tests upload 20 MiB and 300 MiB buffers, download them and compare
the bytes. They pass.

```typescript
import {
  CompleteMultipartUploadCommand, CreateMultipartUploadCommand, UploadPartCommand, type CompletedPart,
} from "@aws-sdk/client-s3";
import { s3, BUCKET } from "./osDoc.js";

const PART_SIZE = 8 * 1024 * 1024;

export async function putLarge(key: string, body: Uint8Array): Promise<void> {
  const { UploadId } = await s3.send(new CreateMultipartUploadCommand({ Bucket: BUCKET, Key: key }));
  const parts: CompletedPart[] = [];
  for (let offset = 0; offset < body.length; offset += PART_SIZE) {
    const PartNumber = parts.length + 1;
    const { ETag } = await s3.send(new UploadPartCommand({
      Bucket: BUCKET, Key: key, UploadId, PartNumber, Body: body.subarray(offset, offset + PART_SIZE) }));
    parts.push({ PartNumber, ETag });
  }
  await s3.send(new CompleteMultipartUploadCommand({
    Bucket: BUCKET, Key: key, UploadId, MultipartUpload: { Parts: parts } }));
}
```

<details><summary>Answer</summary>

A failed part or a failed completion throws, and the multipart upload is left open. Its uploaded parts
stay stored. The upload id lived only in this call, so nothing will complete or abort it, and a bucket
listing never shows it. S3 keeps the parts and bills their storage until the upload is completed or
aborted; an upload has no expiry of its own (docs).

Reproduced on MinIO by failing part 3 of a 40 MiB archive: `ListObjectsV2` showed nothing, while
`ListMultipartUploads` showed the upload, and `ListParts` showed its two 8 MiB parts. Fix: abort when
anything fails.

```typescript
export async function putLarge(key: string, body: Uint8Array): Promise<void> {
  const { UploadId } = await s3.send(new CreateMultipartUploadCommand({ Bucket: BUCKET, Key: key }));
  try {
    const parts: CompletedPart[] = [];
    for (let offset = 0; offset < body.length; offset += PART_SIZE) {
      const PartNumber = parts.length + 1;
      const { ETag } = await s3.send(new UploadPartCommand({
        Bucket: BUCKET, Key: key, UploadId, PartNumber, Body: body.subarray(offset, offset + PART_SIZE) }));
      parts.push({ PartNumber, ETag });
    }
    await s3.send(new CompleteMultipartUploadCommand({
      Bucket: BUCKET, Key: key, UploadId, MultipartUpload: { Parts: parts } }));
  } catch (err) {
    await s3.send(new AbortMultipartUploadCommand({ Bucket: BUCKET, Key: key, UploadId })).catch(() => {});
    throw err;
  }
}
```

(Add `AbortMultipartUploadCommand` to the import.) With the same failure, no upload was left; both
versions stored the 20 and 300 MiB archives intact. The fix has limits. The abort is best-effort: its
own error is dropped so the original surfaces. A killed process never reaches it: a `SIGKILL` at part 3
left the upload and its two parts even with the fix. The backstop is a lifecycle rule,
`AbortIncompleteMultipartUpload`, which aborts uploads older than N days on S3 (docs); MinIO refused it
as malformed XML. With parallel parts, abort only after those in flight finish, or some may be stored
after the abort (docs).

</details>

## Tradeoffs & when it's wrong

**The case for bytes in PostgreSQL.** One transaction covers the file and its row: never an orphaned
object or a row pointing at nothing, and one backup restores both to the same instant. Access control is
the application's own queries; there is no second service, credential or SDK. A small file costs about
its size in WAL, and metadata edits do not rewrite the bytes (21 KiB of WAL for 100 renames). Large
objects add seekable access: `lo_get` read 100 bytes from the middle of a 1 MiB object, and a 10-byte
`lo_put` there wrote 2,304 bytes of WAL, where the same change to a `bytea` value (`overlay`) wrote
1,126 KiB (on the `id > 50` variant's tables, straight after the block; twice each); and they reach 4 TB
against `bytea`'s 1 GB (docs).

**The case for object storage.** The bytes skip the database's WAL, replicas, backups, buffer cache and
connections (100 MiB in a table cost 107 MiB of WAL besides the table). Objects reach 48.8 TiB, against
1 GB for a `bytea` value (docs). Storage classes and lifecycle rules make cold data cheaper. Browsers
upload and download directly with presigned URLs, so bytes never cross the application servers, and a
CDN can sit in front ([Phase 4 — CDN caching](../../04-caching-and-performance/cdn-caching.md)). Each
key is strongly consistent (docs) and has conditional writes. Its costs: a second store, where object
and row are two writes with no shared transaction and restore to different instants ([Polyglot
persistence](polyglot-persistence.md) prices that), with its own access policies and a bill per request.

Recommendation, given those cases: keep file bytes in object storage, with the key, size, type and
owner in a PostgreSQL row, whenever files are numerous or large next to the rest of the data. Keep few,
small files in `bytea` when their row and their bytes must never disagree. Large objects fit only when
a file must be edited or streamed in place inside a transaction: they need their own cleanup (an
unlink, or `vacuumlo`) and still fill every dump.

### What would change the answer

- **Do file bytes outweigh the rest of the database?** Yes: object storage. In the database they
  multiply into the WAL, every replica and every backup (107 MiB of WAL per 100 MiB here). A few small
  files next to a large relational dataset: `bytea` costs little.
- **Must a file and its row change atomically, with no window for a dangling reference?** Yes, and the
  files are small: `bytea` in the same transaction. With object storage, write the object first under a
  new key per version, never overwriting a key a row points to, so a failure leaves an unreferenced
  object, not a broken row ([Polyglot persistence](polyglot-persistence.md)).
- **Do browsers or mobile apps send and fetch the files themselves?** Yes: object storage, presigned
  URLs ([Phase 5](../../05-api-design/file-uploads-and-downloads.md)) and a CDN. Server-side only: either.
- **Are old files read at unpredictable moments?** Yes: Standard or Intelligent-Tiering. A Glacier
  Flexible or Deep Archive object needs hours of restore before a read. Read rarely, on a schedule,
  and kept past 90 or 180 days: the archive classes pay off.
- **Do many writers change the same piece of data?** Yes: an object is the wrong shape. Each change
  rewrites the whole object, and conditional writes retry (279 attempts for 200 appends by 8 writers
  here). Keep it in rows, or write one object per change. Written once and read often: an object fits.

## Failure modes & operational cost

- **Abandoned multipart uploads** (Find the bug): invisible in listings, billed until aborted.
- **Lost updates.** A read-modify-write without `If-Match` dropped 150 and 167 of 200 entries, silently.
- **Moving a "folder"** copies and deletes every object: not atomic, billed per object, half done after
  a failure.
- **Trusting the emulator.** This MinIO build differs from the S3 docs (above); a local pass proves
  that build only.
- **Archive surprises.** A file moved to Deep Archive takes up to 12 hours to restore when a user opens
  it, and deleting early is charged for the rest of the minimum duration.
- **Versioning without expiry** keeps a billed version per overwrite and delete; a noncurrent-version
  expiration rule bounds it.
- **Request rate.** At least 3,500 writes or 11,000 reads a second per partitioned prefix, with 503
  Slow Down while S3 scales (docs).

Running cost. Object storage bills requests, storage per class, retrievals and transfer out (docs), and
needs bucket policies, lifecycle rules and a watch on storage growth. Bytes in PostgreSQL cost WAL
volume, replica and backup size, and longer restores.

## Open questions / to verify

Checked in this session with the setup above (PostgreSQL 18.7; `bitnamilegacy/minio:2025.7.23-debian-12-r5`;
the `minio/minio` image's pull was refused on 2026-12-18), psycopg 3.3.10 and pg 8.23.1, under `mypy
--strict` and `tsc --strict`: everything not marked (docs) in What it is, Smallest example and Find the
bug, including versioning and delete markers, the SQL block twice, its `id > 50` variant, the
large-object reads and writes, and the `SIGKILL` run.

Docs only (S3 User Guide and API Reference, read 2026-12-18): the consistency model, last-writer-wins
and the versioning wait; 409 responses and `If-Match` 404s; Express One Zone append and rename; the
multipart limits and billing; `AbortIncompleteMultipartUpload`; the storage-class table, retrieval
times, lifecycle timing and request rates; PostgreSQL's 1 GB `bytea` and 4 TB large-object limits,
`VACUUM FULL`, the `lo` module and `vacuumlo`.

Not checked: whether the SDKs' default checksums need an algorithm on `CreateMultipartUpload` against
real S3; MinIO's own clean-up of stale uploads; the history in "Why it exists", from memory.

## Sources

- [Amazon S3 User Guide — What is Amazon S3? (data consistency model)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [Amazon S3 — Conditional writes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html); [Organizing objects using prefixes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-prefixes.html)
- [Amazon S3 — Multipart upload](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html); [Multipart upload limits](https://docs.aws.amazon.com/AmazonS3/latest/userguide/qfacts.html)
- [Amazon S3 — Storage classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html); [Archive retrieval options](https://docs.aws.amazon.com/AmazonS3/latest/userguide/restoring-objects-retrieval-options.html)
- [Amazon S3 — Lifecycle transitions](https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-transition-general-considerations.html); [Deleting object versions](https://docs.aws.amazon.com/AmazonS3/latest/userguide/DeletingObjectVersions.html)
- [Amazon S3 — Appending to objects in directory buckets](https://docs.aws.amazon.com/AmazonS3/latest/userguide/directory-buckets-objects-append.html); [RenameObject](https://docs.aws.amazon.com/AmazonS3/latest/API/API_RenameObject.html)
- [Amazon S3 — Optimizing performance (request rates per prefix)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/optimizing-performance.html)
- [PostgreSQL 18 — Binary data types](https://www.postgresql.org/docs/18/datatype-binary.html); [Large objects](https://www.postgresql.org/docs/18/largeobjects.html); [TOAST](https://www.postgresql.org/docs/18/storage-toast.html)
- [PostgreSQL 18 — `lo` module](https://www.postgresql.org/docs/18/lo.html); [`vacuumlo`](https://www.postgresql.org/docs/18/vacuumlo.html); [Routine vacuuming](https://www.postgresql.org/docs/18/routine-vacuuming.html)
- Martin Kleppmann, *Designing Data-Intensive Applications*, chapter 10 (distributed file systems and object stores)
