---
title: "Document stores (MongoDB/DynamoDB): access-pattern-first modeling, single-table design"
phase: 02-data
section: beyond-relational
status: learning
updated: 2026-12-18
---

## What it is

A document store keeps each record as one nested value, found by its key, and leaves most work across
records to the application. Two current products sit at different points:

- **MongoDB** stores BSON documents in collections. Any field, nested or in an array, can get a
  secondary index, and an unplanned query still runs, by reading the whole collection. One document is
  updated atomically; a transaction across documents needs a replica set.
- **DynamoDB** stores items under a partition key, which places the item, and an optional sort key,
  which orders the items sharing a partition key (an item collection). A `Query` names one partition key
  and optionally a sort-key range; anything else is a `Scan` of the table or a global secondary index
  (GSI), a copy of the items under another key, designed in advance.

| Property | MongoDB 9.0.8 | DynamoDB (observed on DynamoDB Local 3.3.0) | PostgreSQL 18.7 |
|---|---|---|---|
| A query nobody planned | runs as a collection scan; index it later | `Query` refuses it; `Scan` reads the table | runs; the planner uses any index |
| Largest record | 16 MiB document | 400 KB item | a `jsonb` string up to 256 MiB; out of line past ~2 kB |
| Atomic unit | a document; transactions on a replica set | an item; transactions of at most 100 items | any set of statements |
| Related records | copy into the document, or `$lookup` | copy, or share a partition key | joins and foreign keys |
| Read and write settings | read concern, write concern | `ConsistentRead`, never on a GSI | `synchronous_commit` with synchronous standbys; reads from replicas ([Phase 10 — Read replicas](../../10-scaling/read-replicas.md)) |

**Access-pattern-first modeling.** A relational schema is normalized first, and queries find their way
through it later with joins and indexes. In a document store the stored shape is the query plan: what is
stored together is read together, and an unplanned question is a scan. So design starts from every read
and write, with its key, filter, order and size. DynamoDB's guide: "you shouldn't start designing your
schema for DynamoDB until you know the questions it will need to answer."

**Single-table design.** In DynamoDB, entity types share one table and related items share a partition
key, so one `Query` returns a parent and its children in sort-key order. Keys are overloaded: generic
names (`PK`, `SK`, `GSI1PK`, `GSI1SK`) hold type-prefixed values (`ARTICLE#a1`, `USER#u1`), so one GSI
serves several access patterns. MongoDB's version is embed or reference: nest what is read with its
parent and stays small; reference what grows without bound or is shared.

## Why it exists (what came before)

Amazon's Dynamo paper (2007) described a store that kept shopping carts writable through failures, at
the price of eventual consistency; DynamoDB (2012) is a different system that kept the name. MongoDB
(2009) offered JSON-like documents to developers tired of mapping objects onto tables (from memory).

## Smallest example

MongoDB 9.0.8 (a single-node replica set) and DynamoDB Local 3.3.0, in local containers, seeded with 3
users, 40 articles of 5 blocks and 142 comments, 25 of them on article `a1`. Access patterns first:

| # | Access pattern | MongoDB | DynamoDB |
|---|---|---|---|
| 1 | An article with its first 20 comments | `articles` by `_id`; `comments` on index `{articleId: 1, createdAt: 1}` | `Query` on `PK = ARTICLE#a1` until it has 21 items |
| 2 | A user's articles, newest first | index `{"author._id": 1, publishedAt: -1}` | `GSI1PK = USER#u1`, `begins_with(GSI1SK, "ARTICLE#")`, descending |
| 3 | A user's comments | index `{authorId: 1, createdAt: -1}` | `GSI1PK = USER#u1`, `begins_with(GSI1SK, "COMMENT#")` |
| 4 | Add a comment and count it on the article | a transaction over two collections | `TransactWriteItems` over two items |

The MongoDB article holds `title`, `author` (`_id` and a copied name), `blocks`, `tags`, `commentCount`
and `publishedAt`; comments, which grow without bound, get their own collection. DynamoDB: one on-demand
table, string keys `PK` and `SK`, and `GSI1` on `GSI1PK` and `GSI1SK` projecting all attributes. Items:

```json
{ "PK": "ARTICLE#a1", "SK": "A", "title": "Article 1", "authorId": "u2", "authorName": "Ben",
  "blocks": [ "…" ], "tags": ["mongodb"], "commentCount": 25,
  "GSI1PK": "USER#u2", "GSI1SK": "ARTICLE#2026-12-01T10:00:00.000Z" }
{ "PK": "ARTICLE#a1", "SK": "C#2026-12-01T10:10:00.000Z#c1-0", "authorId": "u2", "body": "comment 0",
  "GSI1PK": "USER#u2", "GSI1SK": "COMMENT#2026-12-01T10:10:00.000Z" }
{ "PK": "USER#u2", "SK": "A", "name": "Ben" }
```

`"A"` sorts before `"C#…"`, so the article leads its collection, and the prefix of `GSI1SK` tells
patterns 2 and 3 apart. MongoDB's pattern 1 is a `find_one` by `_id` and a `find` on comments sorted by
`createdAt`, limit 20: two round trips against usually one `Query`. Pattern 1 for DynamoDB and pattern 4
for both, in Python (pymongo, boto3):

```python
import os
from datetime import datetime, timezone
from typing import Any
from uuid import uuid4

import boto3
from boto3.dynamodb.conditions import Key
from pymongo import MongoClient
from pymongo.client_session import ClientSession

mongo: MongoClient[dict[str, Any]] = MongoClient(os.environ["MONGO_URL"], tz_aware=True)
db = mongo.content
dynamodb = boto3.resource("dynamodb", endpoint_url=os.environ["DDB_URL"], region_name=os.environ["AWS_REGION"])
table = dynamodb.Table("content")

def mongo_add_comment(article_id: str, user_id: str, body: str) -> None:
    def work(session: ClientSession) -> None:
        db.comments.insert_one({"articleId": article_id, "authorId": user_id, "body": body,
                                "createdAt": datetime.now(timezone.utc)}, session=session)
        bumped = db.articles.update_one({"_id": article_id}, {"$inc": {"commentCount": 1}}, session=session)
        if bumped.matched_count != 1:
            raise LookupError(article_id)
    with mongo.start_session() as session:
        session.with_transaction(work)

def dynamo_article_page(article_id: str) -> dict[str, Any] | None:
    items: list[dict[str, Any]] = []
    start: dict[str, Any] | None = {}
    while start is not None and len(items) < 21:
        out = table.query(KeyConditionExpression=Key("PK").eq(f"ARTICLE#{article_id}"),
                          Limit=21 - len(items), **start)
        items += out["Items"]
        start = {"ExclusiveStartKey": out["LastEvaluatedKey"]} if "LastEvaluatedKey" in out else None
    if not items or items[0]["SK"] != "A":
        return None
    article: dict[str, Any] = dict(items[0], comments=items[1:])
    article["commentCount"] = int(article["commentCount"])  # boto3 returns numbers as Decimal
    return article

def dynamo_add_comment(article_id: str, user_id: str, body: str) -> None:
    now = datetime.now(timezone.utc).isoformat(timespec="milliseconds").replace("+00:00", "Z")
    dynamodb.meta.client.transact_write_items(TransactItems=[
        {"Put": {"TableName": "content", "Item": {
            "PK": f"ARTICLE#{article_id}", "SK": f"C#{now}#{uuid4()}", "authorId": user_id, "body": body,
            "GSI1PK": f"USER#{user_id}", "GSI1SK": f"COMMENT#{now}"}}},
        {"Update": {"TableName": "content", "Key": {"PK": f"ARTICLE#{article_id}", "SK": "A"},
                    "UpdateExpression": "ADD commentCount :one", "ConditionExpression": "attribute_exists(PK)",
                    "ExpressionAttributeValues": {":one": 1}}},
    ])
```

In TypeScript (the MongoDB Node driver, the AWS SDK v3 document client):

```typescript
import { randomUUID } from "node:crypto";
import { DynamoDBClient } from "@aws-sdk/client-dynamodb";
import { DynamoDBDocumentClient, QueryCommand, TransactWriteCommand } from "@aws-sdk/lib-dynamodb";
import { MongoClient } from "mongodb";

export const mongo = new MongoClient(process.env.MONGO_URL!);
const articles = mongo.db("content").collection<{ _id: string }>("articles");
const comments = mongo.db("content").collection("comments");
export const ddb = DynamoDBDocumentClient.from(
  new DynamoDBClient({ endpoint: process.env.DDB_URL, region: process.env.AWS_REGION }));

export async function mongoAddComment(articleId: string, userId: string, body: string): Promise<void> {
  await mongo.withSession((session) => session.withTransaction(async () => {
    await comments.insertOne({ articleId, authorId: userId, body, createdAt: new Date() }, { session });
    const bumped = await articles.updateOne({ _id: articleId }, { $inc: { commentCount: 1 } }, { session });
    if (bumped.matchedCount !== 1) throw new Error(`no article ${articleId}`);
  }));
}

export async function dynamoArticlePage(articleId: string): Promise<Record<string, any> | null> {
  const items: Record<string, any>[] = [];
  let startKey: Record<string, any> | undefined;
  do {
    const out = await ddb.send(new QueryCommand({
      TableName: "content", Limit: 21 - items.length, ExclusiveStartKey: startKey,
      KeyConditionExpression: "PK = :pk", ExpressionAttributeValues: { ":pk": `ARTICLE#${articleId}` },
    }));
    items.push(...(out.Items ?? []));
    startKey = out.LastEvaluatedKey;
  } while (startKey !== undefined && items.length < 21);
  const [article, ...rest] = items;
  return article?.SK === "A" ? { ...article, comments: rest } : null;
}

export async function dynamoAddComment(articleId: string, userId: string, body: string): Promise<void> {
  const now = new Date().toISOString();
  await ddb.send(new TransactWriteCommand({ TransactItems: [
    { Put: { TableName: "content", Item: {
      PK: `ARTICLE#${articleId}`, SK: `C#${now}#${randomUUID()}`, authorId: userId, body,
      GSI1PK: `USER#${userId}`, GSI1SK: `COMMENT#${now}` } } },
    { Update: { TableName: "content", Key: { PK: `ARTICLE#${articleId}`, SK: "A" },
                UpdateExpression: "ADD commentCount :one", ConditionExpression: "attribute_exists(PK)",
                ExpressionAttributeValues: { ":one": 1 } } },
  ] }));
}
```

In both runtimes the page returned `a1` with 20 of its 25 comments in one `Query` (as did MongoDB's two
queries); an article of 380 KB with 40 KB comments took two, the first returning 18 items. A comment in
each store raised both counts to 26. For a missing article nothing was written: MongoDB's transaction
aborted, and DynamoDB's was cancelled (`ConditionalCheckFailed` on the update).

**A question nobody planned for**: articles tagged `mongodb`, 10 of 40. MongoDB's `explain` showed
`COLLSCAN` over 40 documents; after `createIndex({tags: 1})`, `IXSCAN` with 10 examined. DynamoDB Local
refused it as a `Query` (`contains` is not a key condition); a filtered `Scan` returned `Count` 10 and
`ScannedCount` 185, the whole table. A GSI key must be a top-level string, number or binary (a list was
refused), so the usual design writes one more item per tag and article: `PK = TAG#mongodb`,
`SK = ARTICLE#<date>#<id>` (with the date alone, two articles of one date overwrote each other here).

**Size.** DynamoDB Local rejected a 400 KB item and accepted 399 KB; MongoDB rejected a 16 MiB document
and accepted one 100 bytes smaller. An article whose blocks pass 400 KB must be split over several
items, or its body moved to [object storage](object-storage.md).

**Editing one block of a large article.** On the replica set, `$set` on `blocks.3.body` of a 201,637-byte
document wrote a 359-byte oplog entry, a diff naming only that field; a replacement wrote 201,931 bytes.
Secondaries replay the oplog; whether storage rewrites the document on disk was not checked. On DynamoDB
Local, `ReturnConsumedCapacity` gave 295 write units for one block of an item of about 300 KB, as for
writing it whole (1 for a small item); the docs charge an `UpdateItem` on the larger of the before and
after item sizes, "even if you update a subset of the item's attributes". PostgreSQL rewrites the whole
`jsonb` value ([JSONB vs normalized columns](../modeling-patterns/jsonb-vs-normalized-columns.md)).

**Transactions.** On DynamoDB Local, 100 `Put`s in one transaction succeeded; 101 were refused, as were
two actions on one item. MongoDB refused a transaction on a standalone server. On the replica set, S1
ran `$inc` on article `a5` in a transaction; S2 did the same in another and failed after 1 ms with
`WriteConflict`, labelled `TransientTransactionError`, which `with_transaction` retries. A plain
`update_one` on `a5` waited for S1 to commit. PostgreSQL makes S2 wait
([Locking](../transactions-and-concurrency/locking-and-deadlocks.md)).

**Read and write settings.** DynamoDB reads are eventually consistent unless `ConsistentRead` is true,
and GSI reads always are: DynamoDB Local refused `ConsistentRead` on `GSI1`. An emulator shows no
replication lag, so staleness rests on the docs. The MongoDB replica set reported read concern `local`
and write concern `{w: "majority"}`, both implicit defaults; `{w: 1}` is acknowledged by the primary
alone. A write not yet on a majority can be rolled back if its primary fails and another member is
elected (`rs.stepDown()` first waits for a secondary to catch up). `local` reads can return such a write
whatever its write concern; `majority` reads cannot (docs).

### Find the bug

A nightly job checks `commentCount`: for each article it counts the comment items and reports the
article if the stored count differs. This is how it counts. Its tests pass.

```typescript
import { QueryCommand } from "@aws-sdk/lib-dynamodb";
import { ddb } from "./content.js";

export async function countComments(articleId: string): Promise<number> {
  const out = await ddb.send(new QueryCommand({
    TableName: "content", Select: "COUNT", ConsistentRead: true,
    KeyConditionExpression: "PK = :pk AND begins_with(SK, :c)",
    ExpressionAttributeValues: { ":pk": `ARTICLE#${articleId}`, ":c": "C#" },
  }));
  return out.Count ?? 0;
}
```

<details><summary>Answer</summary>

A `Query` reads at most 1 MB per call, and `Count` counts only what that call read; the
`LastEvaluatedKey` saying more remains is ignored. `Select: "COUNT"` returns no items, but the limit is
on data read. Nothing fails: the job counts too few and reports correct counts as wrong.

On DynamoDB Local 3.3.0, 300 comments of 1,000 bytes counted 300; 1,500 counted 935; 3,000 of 2,000
bytes counted 495. The docs: "If the size of the `Query` result set is larger than 1 MB, `ScannedCount`
and `Count` represent only a partial count of the total items." Fix: follow `LastEvaluatedKey`.

```typescript
export async function countComments(articleId: string): Promise<number> {
  let count = 0;
  let startKey: Record<string, any> | undefined;
  do {
    const out = await ddb.send(new QueryCommand({
      TableName: "content", Select: "COUNT", ConsistentRead: true, ExclusiveStartKey: startKey,
      KeyConditionExpression: "PK = :pk AND begins_with(SK, :c)",
      ExpressionAttributeValues: { ":pk": `ARTICLE#${articleId}`, ":c": "C#" },
    }));
    count += out.Count ?? 0;
    startKey = out.LastEvaluatedKey;
  } while (startKey !== undefined);
  return count;
}
```

It counted 1,500 and 3,000. A comment added mid-count can show as a mismatch that the next run clears.
Reads are charged by size (docs): the transactional counter is the value to show; this job only reports.

</details>

## Tradeoffs & when it's wrong

**The case for MongoDB.** The document has the shape of the GraphQL type, an article with its blocks is
one read, and shapes vary per document without migrations. An unplanned query still runs, and an index
can be added later on any field, arrays included. Sharding is built in (docs; not run).

**The case for DynamoDB.** Every read is a key lookup or a range in one partition, so the work per
request depends on the partition, not the table's size (docs; not measured). No servers and no
connection pool: an HTTP API suits short-lived functions ([Phase 8 —
Serverless](../../08-infrastructure-and-delivery/serverless.md)). Partitions are added as traffic grows;
global tables take writes in several regions (docs). An undesigned query fails at once, not slowly.

**The case for keeping JSONB in PostgreSQL.** One store, already operated. An article document read by
key is one round trip, as in either document store, while authors, tags and comments keep joins, foreign
keys, unique slugs, transactions of any size, and SQL for editorial search and reports. Its measured
costs: whole-value rewrites, out-of-line storage, parse cost per runtime.

**What each costs.** MongoDB: copies (the author's name in every article) drift unless all are
rewritten; transactions add conflicts to retry; a replica set is three servers to run, or a service to
buy. DynamoDB: each new access pattern is a key or GSI change plus a backfill; items stop at 400 KB and
pages at 1 MB; a partition serves at most 3,000 read and 1,000 write units a second (docs), so one
popular article can be throttled.

Recommendation, given those cases: for a content API weighing N+1 queries against large JSONB documents,
stay on PostgreSQL and settle documents against normalized tables there ([JSONB vs normalized
columns](../modeling-patterns/jsonb-vs-normalized-columns.md)). A document store buys one read per
article, which a JSONB document already gives, at the cost of joins and constraints. The exception is
the fourth bullet below: measure MongoDB's per-field writes on its own disks before ruling it out.

### What would change the answer

- **Will editors, search or reporting ask questions nobody can list today?** Yes: keep PostgreSQL, or
  choose MongoDB if leaving; both run an unplanned query and take an index later. A short, fixed list:
  DynamoDB's key design costs nothing extra.
- **Is the problem round trips per nesting level, or write volume, connections or regions?** Round
  trips: a JSONB document read by key already makes one. Writes beyond one primary, functions with no
  pool, or writes in several regions are [the cases for leaving](when-not-relational.md), and DynamoDB
  answers them.
- **Do shared parts change after publish (author names), and which rules span records?** Changing parts:
  reference them (a second read, `$lookup`, or user items by `BatchGetItem`) or keep them relational;
  copies must all be rewritten. Frozen at publish: embed. A rule over a few items fits either store: a
  MongoDB unique index on `slug` refused a duplicate (`E11000`; on a sharded collection, only if the
  index starts with the shard key, docs), and on DynamoDB Local a `SLUG#<slug>` item put with
  `attribute_not_exists(PK)` in the same transaction cancelled a second article. Many
  rows, or rules across tables (foreign keys): PostgreSQL.
- **Are large documents edited a part at a time, often?** Yes: PostgreSQL rewrites the whole value per
  edit (Part C), so the edited part belongs in rows; DynamoDB charges the whole item (docs; 295 units on
  DynamoDB Local); MongoDB replicates only the changed field (its oplog; storage not checked), the one
  point here in its favour. Rarely: whole-value writes cost little in all three.
- **Can one article with its blocks pass 400 KB?** Yes: DynamoDB needs the blocks split into separate
  items or objects, which pattern 1 then reads before the comments; MongoDB and PostgreSQL hold it
  whole. No: all three hold it as one record, and DynamoDB stays an option.

## Failure modes & operational cost

- **Ignored pagination** (Find the bug): a `Query` or `Scan` stops at 1 MB of data read, silently.
- **Unbounded nesting.** Embedded comments grow until the write fails, at 16 MiB or at 400 KB.
- **Hot partitions.** One busy partition key hits the per-partition limit while the table idles (docs);
  write sharding spreads it over several keys.
- **Stale and vanished reads.** A GSI query may miss a fresh write ("within a fraction of a second,
  under normal conditions", longer in failures; docs); a MongoDB write not yet on a majority can vanish
  on failover after `local` reads returned it (docs; [Phase 6 — Consistency
  models](../../06-async-and-distributed/consistency-models.md)).
- **Driver conversions.** boto3 returns numbers as `Decimal` (the document client, JS `number`); pymongo
  returns naive `datetime`s unless `tz_aware=True`; BSON dates keep milliseconds (`.123456` s came back
  `.123000`). The code above writes ISO strings with milliseconds, so either runtime's sort keys agree.

Running cost. MongoDB: a three-member replica set's backups, upgrades and monitoring, or a hosted
service ([Phase 8 — Managed databases](../../08-infrastructure-and-delivery/managed-databases.md)).
DynamoDB, billed per use: requests, storage, and each GSI's writes and storage; a transactional write
costs twice the units of a standard one, and an `UpdateItem` is charged on the whole item (docs).

## Open questions / to verify

Checked in this session, on `mongo:9.0.8` (single-node replica set; a standalone for one check),
`amazon/dynamodb-local:3.3.0` (in memory), Python 3.14.8, pymongo 4.20.3, boto3 1.45.3, `mypy --strict`
2.5.0, Node 24, mongodb 7.10.1, @aws-sdk 3.1193.0 and TypeScript 7.1.2 `--strict`: both snippets,
type-checked and run, both reading `AWS_REGION` (boto3 ignored it, hence `region_name`); patterns 1 to
3; the page loop at 380 KB; the conversions; the Find the bug and its fix at 300, 1,500 and 3,000
comments; the `jsonb` limit on PostgreSQL 18.7; the tag query and tag items; the size and transaction
limits; GSI `ConsistentRead`; MongoDB's defaults and the standalone error;
`transactionLifetimeLimitSeconds` (60); the two sessions; the unique index and the sentinel item; the
oplog entries; DynamoDB Local's consumed capacity.

Docs only (Developer Guide and MongoDB manual, read 2026-12-18): DynamoDB's eventual consistency by
default and on GSIs, GSI propagation delay, the 1 MB page, transactions (100 items, 4 MB), per-partition
limits, and what the real service charges per write; MongoDB's rollback on failover, `rs.stepDown()`
catch-up, `local` against `majority` reads, `majority` as implicit default since 5.0 (`{w: 1}` with some
arbiter layouts), unique indexes on sharded collections, and `with_transaction` retries.

Not run: MongoDB sharding; `$lookup` to make pattern 1 one round trip; whether a MongoDB field update
rewrites the whole document on disk; keeping tag items current on every write; the wait for `majority`
writes. Three members as the usual minimum replica set is from memory.

## Sources

- [Amazon DynamoDB — NoSQL design for DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-general-nosql-design.html); [Read consistency](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html); [Global secondary indexes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html)
- [Amazon DynamoDB — Constraints (item size, transactions, `Query` 1 MB)](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Constraints.html); [Counting items in `Query` results](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.Other.html); [Read and write operations (capacity per `UpdateItem` and transaction)](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/read-write-operations.html); [Partition key design](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-design.html)
- [MongoDB manual — Default read and write concerns](https://www.mongodb.com/docs/manual/reference/mongodb-defaults/); [Read concern "local"](https://www.mongodb.com/docs/manual/reference/read-concern-local/); ["majority"](https://www.mongodb.com/docs/manual/reference/read-concern-majority/); [Rollbacks during replica set failover](https://www.mongodb.com/docs/manual/core/replica-set-rollbacks/); [`rs.stepDown()`](https://www.mongodb.com/docs/manual/reference/method/rs.stepDown/); [Unique indexes](https://www.mongodb.com/docs/manual/core/index-unique/); [Data modeling](https://www.mongodb.com/docs/manual/data-modeling/); [Transactions](https://www.mongodb.com/docs/manual/core/transactions/)
- [DeCandia et al. — Dynamo: Amazon's highly available key-value store, SOSP 2007](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
- Martin Kleppmann, *Designing Data-Intensive Applications*, chapter 2
