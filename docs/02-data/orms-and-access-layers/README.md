# ORMs and access layers

Files are created when the topic is studied — see [CLAUDE.md](../../../CLAUDE.md).

- [What an ORM actually does: identity map, unit of work, change tracking, lazy loading](what-an-orm-does.md)
- [The N+1 problem — detecting it, and eager loading strategies](n-plus-one.md)
- [SQLAlchemy 2.0 (Core vs ORM), Prisma vs Drizzle vs Kysely vs TypeORM — tradeoffs](orm-landscape.md)
- [The repository pattern: value, cost, and when it becomes an anti-pattern](repository-pattern.md)
- [Dropping to raw SQL safely: parameterization, typed query builders](raw-sql-safely.md)
- [Query result mapping and avoiding over-fetching](result-mapping-and-overfetching.md)

> `n-plus-one.md` covers detecting N+1 and fixing it with eager loading; the modeling alternative, nesting the
> data so there is nothing to join, lives in `jsonb-vs-normalized-columns.md`. See
> [Documents in a relational database](../modeling-patterns/jsonb-vs-normalized-columns.md).
