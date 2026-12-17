# Schema evolution

Files are created when the topic is studied — see [CLAUDE.md](../../../CLAUDE.md).

- [Migration tooling: Alembic, Prisma Migrate, Drizzle Kit](migration-tooling.md)
- [Zero-downtime schema changes: expand → migrate → contract](zero-downtime-migrations.md)
- [Dangerous migrations: locking DDL, adding NOT NULL, changing types, big backfills](dangerous-migrations.md)
- [Backfill strategies: batched, resumable, throttled](backfill-strategies.md)
- [Running migrations in CI/CD: ordering vs deploys, rollback strategy](migrations-in-cicd.md)

> `migrations-in-cicd.md` covers ordering migrations against deploys, and rollback; `cicd-pipelines.md`
> covers the pipeline that runs them. See [Phase 8 — CI/CD
> pipelines](../../08-infrastructure-and-delivery/cicd-pipelines.md).

> `zero-downtime-migrations.md` covers schema changes that old and new code both survive;
> `deployment-strategies.md` covers how the new code rolls out. See [Phase 8 — Deployment
> strategies](../../08-infrastructure-and-delivery/deployment-strategies.md).

> `migration-tooling.md` covers choosing the migration tool, which is often tied to the ORM choice; `orm-landscape.md` covers
> choosing the ORM or query builder. See [ORM landscape](../orms-and-access-layers/orm-landscape.md).

> `dangerous-migrations.md` covers which DDL takes which lock and the safer form of each change; `locking-and-deadlocks.md`
> covers lock modes, waits and lock ordering in general. See [Locking: row vs table, `SELECT FOR
> UPDATE`, lock ordering, deadlock detection](../transactions-and-concurrency/locking-and-deadlocks.md).

> `backfill-strategies.md` covers batching, resuming and throttling a large data change; `long-transactions.md` covers why one
> long transaction hurts the database. See [Long transactions and why they're a production
> hazard](../transactions-and-concurrency/long-transactions.md).

> `migration-tooling.md` covers choosing and using the migration tool; `database-testing.md` covers running migrations as part of a
> test suite. See [Phase 9 — Database test strategy](../../09-testing-and-quality/database-testing.md).
