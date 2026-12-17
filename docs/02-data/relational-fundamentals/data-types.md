---
title: Data types that matter
phase: 02-data
section: relational-fundamentals
status: learning
updated: 2026-12-17
---

## What it is

A column's type is its first constraint. It decides which values can exist, how
they compare and sort, how arithmetic rounds, how many bytes a row takes, and what
the driver hands to the application. Six choices come up in almost every
application schema.

**Exact amounts (money).** Three candidates:

- **`numeric(p, s)`**: exact decimal. Addition and multiplication are exact;
  division rounds to a scale the database picks unless you `round()`. A declared
  scale is applied silently on input: `12.345::numeric(12,2)` stored `12.35`.
- **`bigint` in minor units** (cents): exact, 8 bytes, integer arithmetic. The
  unit lives in the column name and the code, not the type, and currencies
  differ in how many minor units they have. Integer division truncates:
  `1000 / 3` is `333`.
- **`double precision` / `real`**: binary floating point. It cannot hold `0.1`
  exactly, so sums drift and equality fails. Right for measurements, wrong for
  money.

PostgreSQL's `money` type follows the `lc_monetary` setting, and the docs warn
that a dump may not load into a database with a different one.

**Instants: `timestamptz`.** `timestamp with time zone` stores an instant in 8
bytes. Input with an offset is converted to UTC; input without one is read in the
session's `TimeZone` setting; "the originally stated or assumed time zone is not
retained". Output is rendered in the session's `TimeZone`. Plain `timestamp`
(without time zone) "will silently ignore any time zone indication" in its input.
Anything that needs a calendar (`date_trunc`, a cast to `date`, `extract`, adding
`interval '1 day'`) works in the session's `TimeZone` unless told otherwise. What a
stored timestamp must capture, and UTC discipline, are
[Phase 0 — Time and timezones](../../00-mental-models/time-and-timezones.md).

**Strings: `text` or `varchar(n)`.** Stored the same way; the docs say there is
"no performance difference" apart from "a few extra CPU cycles to check the
length". `varchar(n)` is a length check with two quirks: an explicit cast to it
truncates without an error, and an over-long value whose excess is all spaces is
trimmed instead of rejected. `char(n)` pads with spaces; avoid it.

**A fixed set of values: enum, check constraint or lookup table.**

- **Enum type** (`CREATE TYPE article_status AS ENUM (…)`): 4 bytes per value,
  rejects anything not declared, and sorts in declaration order, so
  `status > 'draft'` means something. Adding a value is one `ALTER TYPE`;
  removing one is not supported.
- **`text` with a `CHECK (status IN (…))`**: readable values that sort
  alphabetically. Changing the set means replacing the constraint, which rechecks
  the table.
- **Lookup table and a foreign key**: the values are rows. Adding one is an
  `INSERT`, and each value can carry attributes (a label, a display order, a
  flag). It costs a foreign-key check per write, and a join to read an attribute.

How the check and the foreign key are enforced is
[Keys and constraints](keys-and-constraints.md); this topic is the choice of
representation.

**Arrays** (`text[]`, `bigint[]`): an ordered list in one column, 1-based, queried
with containment (`labels @> '{postgres}'`) or `= ANY(labels)`. Elements cannot
carry a foreign key: PostgreSQL 18 refused `bigint[] REFERENCES tags`. A list of
references to other rows belongs in a join table
([Relational modeling](relational-modeling.md), 1NF). An array fits plain values
that are read and written whole with their row.

**JSONB as a column type.** `jsonb` parses its input into a binary form: key order
and whitespace are not kept, and of duplicate keys the last one wins (`json`
keeps the text as written). The operators: `->` returns `jsonb`, `->>` returns
`text`, `#>>` follows a path, `@>` tests containment, `?` tests for a key, and `@@`
evaluates a JSON path predicate. A GIN index serves `@>` and `?`; see
[Other index types](../performance/index-types.md). Whether to store a document at
all, instead of columns, is
[Documents in a relational database](../modeling-patterns/jsonb-vs-normalized-columns.md).

## Why it exists (what came before)

SQL's exact `DECIMAL` and `NUMERIC` come from business data processing, where
COBOL did decimal arithmetic on money. Floating point came from scientific
computing (IEEE 754, 1985), trading exactness for range and speed, a trade money
cannot make. Fixed reservation by declared length was `CHAR(n)`; `VARCHAR(n)`
capped a variable-length value. PostgreSQL stores every string as a
variable-length value, so for it the limit is only a check. Its extensible type
system added arrays, enums, and `json` followed by the binary `jsonb`.

## Smallest example

Run on PostgreSQL 18.7 with default settings; the session `TimeZone` is set
where it matters. Money first:

```sql
SELECT 0.1::float8 + 0.2::float8 = 0.3 AS float_eq,
       0.1::numeric + 0.2 = 0.3        AS numeric_eq;
--  f | t
SELECT sum(0.1::float8) AS float_sum, sum(0.1::numeric) AS numeric_sum
FROM generate_series(1, 10);
--  0.9999999999999999 | 1.0
SELECT 19.99::float8 * 100 AS float_cents, 19.99::numeric * 100 AS numeric_cents;
--  1998.9999999999998 | 1999.00
```

A price of 19.99 held as a float is 1998.99… cents; code that truncates it to an
integer charges 1998.

An instant written with an offset, into both timestamp types:

```sql
CREATE TABLE events (at_tz timestamptz, at_plain timestamp);
SET TimeZone = 'UTC';
INSERT INTO events VALUES ('2026-12-16T09:00:00-08:00', '2026-12-16T09:00:00-08:00');
SELECT * FROM events;
--  2026-12-16 17:00:00+00 | 2026-12-16 09:00:00
SET TimeZone = 'America/New_York';
SELECT * FROM events;
--  2026-12-16 12:00:00-05 | 2026-12-16 09:00:00
```

`at_tz` holds one instant and renders it per session. `at_plain` dropped the
`-08:00`, and nothing can recover it.

Values from JSONB are typed by the operator, not by the document:

```sql
CREATE TABLE posts (id int PRIMARY KEY, meta jsonb NOT NULL);
INSERT INTO posts VALUES
  (1, '{"source": "import", "word_count": 1200}'),
  (2, '{"source": "editor", "word_count": 900}');
SELECT id FROM posts WHERE meta->>'word_count' > '1000';
--  1, 2       (text comparison: '900' > '1000')
SELECT id FROM posts WHERE (meta->>'word_count')::int > 1000;
--  1
```

The drivers add a layer. psycopg 3 returned `numeric` as `Decimal`, `bigint` as
`int`, and `timestamptz` as an aware `datetime`. node-postgres returned `numeric`
and `bigint` as strings, so `Number()` on a `numeric` brings float rounding back,
and `timestamptz` as a `Date`.

### Find the bug

A shop in New York reports its takings per calendar day, New York time. The
dashboard passes `$1` and `$2` as the first instant of the month and of the next
month, both computed in New York.

```sql
CREATE TABLE payments (
  id           bigint      GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  amount_cents bigint      NOT NULL CHECK (amount_cents > 0),
  paid_at      timestamptz NOT NULL DEFAULT now()
);

SELECT date_trunc('day', paid_at)::date AS day, sum(amount_cents) AS takings_cents
FROM payments
WHERE paid_at >= $1 AND paid_at < $2
GROUP BY 1
ORDER BY 1;
```

<details><summary>Answer</summary>

`date_trunc('day', paid_at)` and the cast to `date` find the day in the session's
`TimeZone`, not New York's. `paid_at` is an instant, and an instant has no
calendar day until a zone is chosen. The report is right only on connections
whose `TimeZone` happens to be New York, and the server's default comes from its
configuration, not from the shop.

With payments at 10:00 and 21:30 on 15 December and 09:00 on 16 December (New
York), PostgreSQL 18.7 reported 3500 and 4000 in a `America/New_York` session. In
a `UTC` session it reported 1000 and 6500: the 21:30 payment is 02:30 UTC on the
16th.

Fix: name the zone where the calendar day is decided.

```sql
SELECT (paid_at AT TIME ZONE 'America/New_York')::date AS day,
       sum(amount_cents) AS takings_cents
FROM payments
WHERE paid_at >= $1 AND paid_at < $2
GROUP BY 1
ORDER BY 1;
```

`AT TIME ZONE` turns the instant into New York wall-clock time, and the cast takes
its date. Run in `UTC` and `Pacific/Honolulu` sessions, it gave 3500 and 4000
both times. The three-argument `date_trunc('day', paid_at, 'America/New_York')` is
not enough alone: it returns an instant, and casting that to `date` uses the
session zone again. In a Honolulu session it labelled the days 14 and 15
December.

</details>

## Tradeoffs & when it's wrong

**Money: the case for `numeric`.** The scale is in the schema, rounding is
explicit with `round()`, and fractions of a cent (a unit price of 0.4 cents, an
exchange rate, a tax rate of 8.875%) need no change of unit. Reports that divide
and multiply stay exact until a rounding step that someone chose.

**Money: the case for integer minor units.** Integer arithmetic is fast, fixed
size, and exact in every language. node-postgres returns both `bigint` and
`numeric` as strings, but integer cents parse to a `number` exactly up to 2^53,
about 90 trillion dollars, while a `numeric` string needs a decimal library on
every path that does arithmetic. The costs: the unit is a convention, division truncates
without warning, and fractions of the minor unit do not fit.

Float has only convenience on its side, and the example shows what that costs.
Recommendation, given those cases: integer minor units when amounts are only
added, subtracted and compared in one currency's minor unit; `numeric` with an
explicit scale when fractions of that unit or rates appear. Never float.

**A set of values: the case for an enum.** Compact, rejects typos, and orders by
meaning. Adding a value, at the end or in the middle of the order, did not
rewrite the table on PostgreSQL 18.

**The case for a check constraint.** Plain `text` that every tool reads, and a
change that is visible in one migration. It suits a small set that changes
rarely and needs no order.

**The case for a lookup table.** The set becomes data: an admin screen can add a
value, and each value can carry a label, an order or a flag that would otherwise
live in application code. Values can be retired with an `is_active` flag, which
neither alternative offers. A `text` primary key such as `'draft'` keeps the codes
readable in the referencing table, so most queries need no join.

Recommendation, given those cases: a check constraint for small, stable sets; a
lookup table once values carry attributes or change without a deploy; an enum
when the order of values matters and none will ever be removed. `timestamptz` for
instants.

**A length limit: the case for `varchar(n)`.** The limit sits in the type, where
schema tools and ORMs read it, and widening it kept the table's file on
PostgreSQL 18 (no rewrite, though it took an `ACCESS EXCLUSIVE` lock). **The
case for `text` with a named `CHECK (char_length(…) <= n)`:** the error names
the rule (`violates check constraint "articles_title_length"` against `value too
long for type character varying(10)`), and no cast truncates silently. Its cost
is change: dropping and re-adding the check held `ACCESS EXCLUSIVE` while it
rechecked every row. Adding the new one `NOT VALID`, then running `VALIDATE
CONSTRAINT`, splits that: the add skipped existing rows, and inserts and reads
ran during the validation.
Recommendation, given those cases: `varchar(n)` where the limit may grow and a
generic error will do; `text` with a named check where code matches errors by
constraint name, or the rule has a minimum too, which `varchar(n)` cannot express.

### What would change the answer

- **Do amounts need fractions of the smallest currency unit** (sub-cent unit
  prices, exchange rates, interest)? Then `numeric` with an explicit scale:
  integer cents cannot hold them.
- **Is most of the money arithmetic done in TypeScript rather than in SQL?** Then
  integer minor units: they parse to exact numbers below 2^53, while `numeric`
  arrives as a string that needs a decimal library on every path.
- **Will values in the set be removed, or managed by people who do not deploy
  code?** Then a lookup table: a row change, not a migration. A Postgres enum
  cannot drop a value.
- **Do the values carry attributes** (a label, a display order, a "public" flag)?
  Then a lookup table; an enum or a check holds only the code.
- **Does the order of values matter in queries** (`draft` before `in_review`
  before `published`) **and the set only grows?** Then an enum, which compares in
  declaration order; text under a check sorts alphabetically.
- **Is the value a calendar date or a wall-clock time rather than an instant** (a
  birthday, opening hours, a future local event)? Then not `timestamptz`: `date`,
  `time`, or a local timestamp with a zone name, as Phase 0 says.

## Failure modes & operational cost

- **Calendar logic in the session's zone.** The Find the bug. Reports, day
  boundaries and `interval '1 day'` change with a connection setting.
- **Day shift in JavaScript.** node-postgres turned a `date` of `2026-12-16` into
  a `Date` at local midnight. In a process with `TZ=Asia/Tokyo`,
  `toISOString()` printed `2026-12-15`.
- **Silent rounding and truncation.** `numeric(12,2)` rounds extra digits;
  `'abcdef'::varchar(5)` returned `abcde`. A value too large for `numeric(12,2)`
  fails with "numeric field overflow".
- **Enum values you cannot drop.** PostgreSQL 18 answered `ALTER TYPE … DROP
  VALUE` with "dropping an enum value is not implemented". Removing one means a
  new type and an `ALTER COLUMN … TYPE`, which rewrote the table. A value added
  inside a transaction could not be used until it committed.

Running cost: changing a type later is a migration, and many type changes
rewrite the table. Widening `varchar(10)` to `varchar(20)` or to `text` did not;
narrowing it and the enum swap did. Which lock each change takes, and doing it on
a live table, is [Dangerous migrations](../schema-evolution/dangerous-migrations.md).

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (scratch cluster, default settings):

- Every statement and output above; the Find the bug in `UTC` and `America/New_York`
  sessions; the fix, and three-argument `date_trunc`, in `UTC` and `Pacific/Honolulu`.
- `interval '1 day'` across the March DST change: 01:00 next day in a New York session, 02:00 New York time in a UTC one.
- `numeric(12,2)` rounding and overflow; `1000 / 3`; `'12.34'::money` rendering as `$12.34` under `en_US.UTF-8`.
- `varchar(5)`: over-long insert rejected, explicit cast truncated, trailing spaces trimmed.
- Widening `varchar` and to `text` kept the relation's file node; narrowing and the enum swap changed it.
- Enum: declaration-order sorting, 4 bytes, `ADD VALUE` without a rewrite, the uncommitted-value error, `RENAME VALUE`, `DROP VALUE` not implemented.
- Array foreign key refused; `@>`, `= ANY`, 1-based subscripts.
- JSONB duplicate keys and key order; each operator listed; `extract(day …)` following the session zone.
- psycopg 3.3.10 and node-postgres 8.23.1 (Node 24) return types; node-postgres `date` under `TZ=Asia/Tokyo`.
- The PostgreSQL 18 docs passages quoted (character, money and date/time types).
- Length limits (fresh cluster): widening `varchar` under `AccessExclusiveLock` with no rewrite; drop and re-add of a check under `AccessExclusiveLock`; `NOT VALID` accepted over violating rows but rejected a violating insert; `VALIDATE CONSTRAINT` under `ShareUpdateExclusiveLock`, with another session's insert and select completing during it.

Not checked:

- Which versions introduced `ALTER TYPE … ADD VALUE` inside a transaction block,
  `RENAME VALUE`, three-argument `date_trunc`, and `jsonb`.
- Which `ALTER COLUMN … TYPE` changes take which lock, beyond the rewrites observed.
- Minor-unit counts per currency (ISO 4217); the history in "Why it exists" is from memory.

Candidate for `practiced`: the section build's schema, with each money,
timestamp and status column's type written down with the reason for it.

## Sources

- [PostgreSQL 18 — Numeric types](https://www.postgresql.org/docs/18/datatype-numeric.html)
- [PostgreSQL 18 — Monetary types](https://www.postgresql.org/docs/18/datatype-money.html)
- [PostgreSQL 18 — Character types](https://www.postgresql.org/docs/18/datatype-character.html)
- [PostgreSQL 18 — Date/time types](https://www.postgresql.org/docs/18/datatype-datetime.html)
- [PostgreSQL 18 — `AT TIME ZONE`](https://www.postgresql.org/docs/18/functions-datetime.html#FUNCTIONS-DATETIME-ZONECONVERT)
- [PostgreSQL 18 — Enumerated types](https://www.postgresql.org/docs/18/datatype-enum.html)
- [PostgreSQL 18 — Arrays](https://www.postgresql.org/docs/18/arrays.html)
- [PostgreSQL 18 — JSON types](https://www.postgresql.org/docs/18/datatype-json.html)
- [psycopg 3 — Adapting basic Python types](https://www.psycopg.org/psycopg3/docs/basic/adapt.html)
- [node-postgres — Data types](https://node-postgres.com/features/types)
