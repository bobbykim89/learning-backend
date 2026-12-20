---
title: "Compliance orientation: GDPR/CCPA basics, SOC 2 concepts, data residency, right to erasure"
phase: 03-security
section: data-protection-and-operations
status: learning
updated: 2026-12-20
---

## What it is

**This is orientation for engineers, not legal advice.** Whether a law applies to a company, and what
it requires of it, is a question for counsel. What follows is what the texts say, cited by article or
section as read on 2026-12-20, and the engineering work that follows from them. The fields and
classification are [PII handling](pii-and-data-classification.md)'s; the audit record and its
retention are [Audit logging](audit-logging.md)'s.

**GDPR** (Regulation (EU) 2016/679, applying "from 25 May 2018", Art. 99(2)) covers **personal data**,
"any information relating to an identified or identifiable natural person" (Art. 4(1)). It applies to
processing "in the context of the activities of an establishment" in the Union, and to processing by
others of people "who are in the Union" when offering them goods or services or monitoring their
behaviour (Art. 3(1), 3(2)).

- **Controller and processor.** The controller "determines the purposes and means of the processing";
  a processor "processes personal data on behalf of the controller" (Art. 4(7), 4(8)). A processor acts
  "only on documented instructions from the controller" and at the end "deletes or returns all the
  personal data" (Art. 28(3)(a), (g)). A multi-tenant service is often a processor for its tenants'
  users and a controller for its own customer accounts.
- **Lawful basis.** Processing is lawful only under one of six bases in Art. 6(1): consent, contract,
  legal obligation, vital interests, public task, legitimate interests. The basis decides which rights
  apply: portability only for consent or contract (Art. 20(1)(a)); objection, on grounds of the
  person's situation, to processing based on public task or legitimate interests (Art. 21(1)), and to
  direct marketing whatever the basis, with no grounds needed (Art. 21(2)).
- **Principles that become code:** "data minimisation" and "storage limitation" (Art. 5(1)(c), (e)),
  and "accountability": the controller must "be able to demonstrate compliance" (Art. 5(2)).
- **Records of processing** (Art. 30(1)): purposes, categories of people and data, recipients,
  transfers, "where possible, the envisaged time limits for erasure", security measures. A field
  inventory with levels and retention is most of the engineering half. Organisations under 250 people
  are exempt unless the processing is risky, "not occasional" or touches special categories (Art. 30(5)).
- **Breaches.** The controller notifies the supervisory authority "without undue delay and, where
  feasible, not later than 72 hours after having become aware of it" (Art. 33(1)); a processor tells
  the controller "without undue delay" (Art. 33(2)). People are told when the risk is high (Art.
  34(1)), unless the data was unintelligible to the attacker, "such as encryption" (Art. 34(3)(a)).

**The CCPA, as amended by the CPRA** (Civil Code §1798.100 et seq., read in the California Privacy
Protection Agency's January 2025 text) protects a **consumer**, "a natural person who is a California
resident" (§1798.140(i)), against a **business** that meets a threshold such as $25,000,000 in revenue
(adjusted) or buying, selling or sharing the data of 100,000 consumers (§1798.140(d)(1)). A **service
provider** processes for a business under a written contract (§1798.140(ag)). A business must say how
long it keeps each category, and keep nothing "longer than is reasonably necessary" (§1798.100(a)(3)).
Its §1798.150 lets consumers sue over a breach of "nonencrypted and nonredacted personal information".

**The rights that become engineering work:**

| Right | GDPR | CCPA | The work |
|---|---|---|---|
| Access | Art. 15; a copy, 15(3) | to know, §1798.110 | an export across every store keyed to the person |
| Erasure | Art. 17, with exceptions in 17(3) | to delete, §1798.105, exceptions in (d) | the erasure job below |
| Portability | Art. 20: "structured, commonly used and machine-readable" | delivered "in a readily useable format", §1798.130(a)(2)(A) | the export, in a documented format |
| Objection / opt-out | Art. 21 | of sale or sharing, §1798.120 | a flag every processing path checks |
| Deadline | "within one month", extendable "by two further months", Art. 12(3) | 45 days, extendable once by 45, §1798.130(a)(2)(A) | a queue with due dates |

Both laws let the business check who is asking: Art. 12(6) ("reasonable doubts concerning the
identity"), and the CCPA's "verifiable consumer request". An erasure request from a hijacked account
is an attack that destroys the victim's data.

**Erasure**, in this book, means that personal data about a person is no longer available to anyone,
in any store the controller or its processors hold, either deleted or made permanently unreadable,
within the deadline. GDPR says "erasure" and the CCPA "delete"; neither defines the mechanism. A soft
delete is not erasure: the row is still readable ([Phase 2 — Soft deletes](../../02-data/modeling-patterns/soft-deletes.md)).
Retention the law requires can override it: Art. 17(3)(b) ("compliance with a legal obligation") and
(e) ("legal claims"); §1798.105(d)(2) ("security and integrity") and (d)(8) ("Comply with a legal
obligation").

**SOC 2** (docs-only: the criteria document needs an AICPA account) is an attestation report by a CPA
firm on a service organisation's controls against the AICPA's Trust Services Criteria, 2017 edition
with revised points of focus (2022), which cover "security, availability, processing integrity,
confidentiality, or privacy" (AICPA's description). A Type I report covers the design of controls at a
date; a Type II covers their operation over a period (from secondary descriptions, not checked). The
engineering half is controls that leave evidence: access reviews, changes that went through review and
a deploy log, the audit log, alerts that someone answered. The AICPA has exposure drafts for 2027
criteria.

**Data residency.** GDPR does not require data to stay in the Union; Chapter V conditions transfers to
third countries (Art. 44 onward). Contracts, sector rules and other countries' laws may require it.
The architecture is [Phase 10 — Multi-region](../../10-scaling/multi-region.md).

## Why it exists (what came before)

GDPR repealed Directive 95/46/EC (Art. 94(1)), which each member state had implemented in its own
law; as a regulation it applies directly ("binding in its entirety and directly applicable", the
closing formula after Art. 99). The CCPA (2018) was the first broad US state privacy law; the CPRA, a
2020 ballot measure, amended it and created the agency whose text is read here (this history is from
memory, not the texts). SOC 2 grew from auditors' reports on service organisations, which customers
asked for instead of auditing each vendor themselves.

## Smallest example

Where the content service holds data about user 2, and what erasure does there:

| Store | Holds | Erasure |
|---|---|---|
| `users` | email ciphertext, `email_lookup`, `display_name` | row deleted |
| `user_data_keys` | wrapped data keys | rows deleted: the ciphertext in the live database and its replicas becomes unreadable; backups keep the keys (below) |
| `articles` | articles they wrote | `author_id` set to NULL by the foreign key; the text stays as the tenant's |
| `coauthors` | articles they co-author | rows deleted by the foreign key |
| `audit_actors` | their `actor_ref` | row deleted |
| `audit_events` | records under `actor_ref`, `source_addr` | kept for the 13-month retention; still linkable through backups and operational logs until they expire (below) |
| Operational logs | user ID, request IDs | expire with the log retention |
| Caches, search index, analytics exports | display name, hashes | purged by jobs that read `erasures` (not built here) |
| Processors (the email provider) | address, delivery history | told to delete (§1798.105(c)(1)); the processor must help (Art. 28(3)(e)) |
| Backups | everything, keys included, as of the backup | below |

`articles` and `coauthors` are Part B's ([Enforcement points](../authorization/enforcement-points.md)),
with one change. Part B keys people by a text ID with no foreign key, because it has no `users`
table. Here there is one ([Encryption and key management](encryption-and-key-management.md)), so the
user columns become foreign keys, and the keys are what reach these rows and make a late write fail.
Part B's `own_or_shared` policy then compares with `current_setting('app.user_id', true)::bigint`.
Without the keys, the job would have to clear `author_id` itself, which `NOT NULL` forbids, delete
the `coauthors` rows, and lock out their writers as the key writer is locked out below:

```sql
CREATE TABLE articles (
  id        bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  tenant_id bigint NOT NULL,
  author_id bigint REFERENCES users ON DELETE SET NULL,  -- Part B: text NOT NULL, no key
  status    text   NOT NULL CHECK (status IN ('draft', 'published')),
  title     text   NOT NULL);
CREATE TABLE coauthors (article_id bigint NOT NULL REFERENCES articles ON DELETE CASCADE,
                        user_id    bigint NOT NULL REFERENCES users ON DELETE CASCADE,  -- Part B: text, no key
                        PRIMARY KEY (article_id, user_id));
```

The job, Python:

```python
import psycopg

from audit import AuditEvent, append

def erase_user(conn: psycopg.Connection, key: bytes, user_id: int, requested_by: str, request_id: str) -> None:
    """requested_by: actor_ref of the user, or of the operator, who asked."""
    with conn.transaction():
        row = conn.execute("SELECT u.tenant_id, a.actor_ref::text FROM users u LEFT JOIN audit_actors a"
                           " ON a.user_id = u.id WHERE u.id = %s FOR UPDATE OF u", (user_id,)).fetchone()  # writers that lock this row now wait
        if row is None:
            raise LookupError(f"no user {user_id}")
        append(conn, key, AuditEvent(row[0], requested_by, None, "user.erase", "user", row[1] or "unknown", "allowed",
                                     None, request_id, None))  # no mapping row: no record names them
        conn.execute("DELETE FROM user_data_keys WHERE user_id = %s", (user_id,))  # live ciphertext unreadable
        conn.execute("DELETE FROM users WHERE id = %s", (user_id,))  # author_id NULL, coauthors rows deleted
        conn.execute("DELETE FROM audit_actors WHERE user_id = %s", (user_id,))  # records keep a bare actor_ref
        conn.execute("INSERT INTO erasures (user_id) VALUES (%s)", (user_id,))  # to re-apply after a restore
```

TypeScript:

```typescript
import type pg from "pg";
import { append } from "./audit.js";

/** requestedBy: actor_ref of the user, or of the operator, who asked. */
export async function eraseUser(db: pg.ClientBase, key: Buffer, userId: bigint, requestedBy: string, requestId: string): Promise<void> {
  const id = userId.toString();
  await db.query("BEGIN");
  try {
    const { rows } = await db.query<{ tenant_id: string; actor_ref: string | null }>(
      `SELECT u.tenant_id, a.actor_ref::text AS actor_ref FROM users u LEFT JOIN audit_actors a ON a.user_id = u.id
       WHERE u.id = $1 FOR UPDATE OF u`, [id]); // writers that lock this row now wait
    if (rows.length === 0) throw new RangeError(`no user ${userId}`);
    await append(db, key, { tenantId: BigInt(rows[0].tenant_id), actorRef: requestedBy, onBehalfOf: null, action: "user.erase",
      targetType: "user", targetId: rows[0].actor_ref ?? "unknown", outcome: "allowed", reason: null, requestId, sourceAddr: null });
    await db.query("DELETE FROM user_data_keys WHERE user_id = $1", [id]); // live ciphertext unreadable
    await db.query("DELETE FROM users WHERE id = $1", [id]); // author_id NULL, coauthors rows deleted
    await db.query("DELETE FROM audit_actors WHERE user_id = $1", [id]); // records keep a bare actor_ref
    await db.query("INSERT INTO erasures (user_id) VALUES ($1)", [id]); // to re-apply after a restore
    await db.query("COMMIT");
  } catch (err) {
    await db.query("ROLLBACK");
    throw err;
  }
}
```

`erasures (user_id bigint PRIMARY KEY, erased_at timestamptz NOT NULL DEFAULT now())` is the
"confidential record of deletion requests" §1798.105(c)(2) allows; it holds an internal ID, no
contact detail.

**Erasure while the user keeps writing (`RACE`).** PostgreSQL 18.7 and Vault 2.2.2, user 2 with an
encrypted address. Three writers ran for a second before and after the job: one publishing articles
as user 2 with an audit record, one changing their address (`load_cipher`, seal, `UPDATE users`, fail
if no row), one adding data key versions with Task 1's `new_data_key` in transactions of its own. The
job, in either runtime, ended with no `users` row, no `audit_actors` row, no article with
`author_id = 2`, no `coauthors` row for user 2 (the two co-authored articles kept), one `erasures`
row, and the audit chain verifying; the user's records (236 in the Python run) were still there
under their `actor_ref`, its mapping row gone. After the commit, publishes failed with `23503`
(foreign key) and address changes found no data key or no row. The key writer touches no row the job
locks: with the foreign key on `user_data_keys` dropped, it left 69 new rows for user 2 in each run.
With the foreign key, checked at commit, 0 were left: 78 of its commits in the Python run and 79 in
the Node run failed with `23503`, none of its inserts. With the foreign key dropped and that writer
taking `SELECT 1 FROM users WHERE id = $1 FOR KEY SHARE` first, stopping when it got nothing: 0 left.
User 4, who never signed in and has no `audit_actors` row, was erased the same way, its record's
target `unknown`; an ID with no user raised. Every writer to a store keyed by user needs a foreign key
to `users` or that lock, or the erasure's lock protects nothing there.

**Backups and restores.** A dump taken before the erasure, restored into another database: its
`erasures` table was empty, as it was at dump time, and user 2's address decrypted. Re-applying the
erasure for every ID in the **live** `erasures` table made `load_cipher` raise `no data key for user
2`. Crypto-shredding does not reach `email_lookup`: in that backup, the live index key and a
candidate list containing the address found it. The same backup held user 2's `audit_actors` row,
whose `actor_ref` matched the live audit records; and the operational logs carry `request_id` beside
`user_id`, which joins any of those records back to user 2. The pseudonym is unlinked only when the
last backup and the last log line that carry it expire. Until then, the erasure holds only as long as
every restore is followed by that re-application.

## Tradeoffs & when it's wrong

**For deleting:** nothing is left to leak, to subpoena or to forget at the next restore. **Against:**
it breaks references (articles, invoices, threads), loses history the business needs, and every copy
has to be found. **For anonymizing** (keep the rows, remove what identifies): aggregates and other
users' context survive. **Against:** anonymous is a high bar (Recital 26's "means reasonably likely to
be used"); a pseudonymous remainder, such as the audit log's `actor_ref` with `source_addr`, is still
personal data and still has to justify its retention.

**For crypto-shredding:** one delete makes the ciphertext unreadable wherever the deleted key was the
only copy, with no backup rewritten. That includes backups only when the keys live in a store whose
backups expire before the deadline. Here they sit in the same database, so every backup keeps them,
and a backup is reached only by re-applying the erasure list. **Against:** it reaches only what was
encrypted under the person's key: the blind index, `display_name`, logs and exports need their own
erasure, and a restore brings the keys back.

Recommendation, given those cases: inventory every store first; delete or crypto-shred what is only
the person's; null out authorship and keep the tenant's content; keep audit records under a
pseudonym for their retention; and make the restore runbook re-apply the live erasure list before the
database serves traffic.

### What would change the answer

- **Are your users in the Union, or California residents of a business above the thresholds?** If yes,
  plan for one-month (GDPR) or 45-day (CCPA) deadlines and the rights table above. If neither, check
  which other laws apply before assuming none do.
- **Are you the controller or a processor for this data?** If a processor, erase on the controller's
  instruction and route people's requests to it. If the controller, you answer the person and instruct
  your processors.
- **Does a law require you to keep some of the data** (invoices, security records)? If yes, keep that
  part, restrict access, and erase the rest. If no, erase all of it.
- **Do backups outlive the erasure deadline?** If yes, keep data keys in a store whose backups expire
  first, or re-apply the erasure list after every restore, and say so in the records of processing.
  If no, deleting from the primary and waiting for backups to expire may be enough.
- **Do other users' records depend on the person's rows** (articles, comments, shared documents)? If
  yes, remove the reference and keep the content. If no, delete the rows.

## Failure modes & operational cost

- **A store missing from the inventory:** a new cache, an analytics export, a processor added without
  a deletion path.
- **A restore that brings people back:** the live erasure list not re-applied.
- **A writer outside the lock** recreating rows after the erasure, as a key writer without the
  foreign key did.
- **Erasure by an attacker:** a hijacked account or a forged request deletes a real person's data.
- **Cost:** an inventory kept current, a job per store, a restore runbook step, request handling within
  deadlines, and evidence for each.

## Open questions / to verify

Checked in this session: the erasure job in both runtimes (mypy 2.5.0 `--strict`, TypeScript 7.1.2
`--strict`) on PostgreSQL 18.7 and Vault 2.2.2, the `RACE`, the restore and re-application. Read
2026-12-20: GDPR Art. 3, 4, 5, 6, 12, 15, 17, 20, 21, 28, 30, 33, 34, 44, 94, 99, Recital 26 (EUR-Lex);
CCPA §§1798.100, .105, .110, .120, .130, .140, .150 (CPPA, January 2025). Not checked:

- Amendments to either law after those texts, including proposals to amend GDPR and California bills
  passed in 2025 or 2026.
- California's breach-notification statute (Civil Code §1798.82): the legislature's site refused
  automated reads.
- SOC 2 Type I and II definitions and the TSC text (AICPA account required); the 2027 exposure drafts.
- Guidance from supervisory authorities on backups and erasure; the CPRA's history above.

## Sources

- [Regulation (EU) 2016/679 (GDPR) — EUR-Lex](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32016R0679)
- [California Consumer Privacy Act, statute text — CPPA](https://cppa.ca.gov/regulations/pdf/ccpa_statute.pdf)
- [AICPA — 2017 Trust Services Criteria (revised points of focus, 2022)](https://www.aicpa-cima.com/resources/download/2017-trust-services-criteria-with-revised-points-of-focus-2022)
- [AICPA — SOC 2](https://www.aicpa-cima.com/topic/audit-assurance/audit-and-assurance-greater-than-soc-2)
- [PostgreSQL 18 — Explicit locking (row-level lock modes)](https://www.postgresql.org/docs/18/explicit-locking.html)
- [PostgreSQL 18 — `pg_dump`](https://www.postgresql.org/docs/18/app-pgdump.html)
