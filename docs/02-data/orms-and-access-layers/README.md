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

> `n-plus-one.md` is the problem and its ORM-level fixes. Why GraphQL resolvers cause it, and DataLoader, is
> [Phase 5 — GraphQL](../../05-api-design/graphql-basics.md); N+1 as one item on a performance checklist is
> [Phase 4 — Common wins](../../04-caching-and-performance/common-performance-wins.md).

> `repository-pattern.md` covers whether the repository layer earns its cost over the ORM; the layers and the direction their dependencies point are
> [Phase 1 — Layered architecture](../../01-architecture/layered-architecture.md).

> `result-mapping-and-overfetching.md` covers mapping query results efficiently; why the three shapes stay separate is
> [Phase 1 — DTOs vs domain models vs DB rows](../../01-architecture/dtos-vs-domain-models.md).

> `raw-sql-safely.md` covers building SQL safely in code (parameters, typed builders); `injection.md` covers
> the injection attack class across languages. See [Phase 3 —
> Injection](../../03-security/application-vulnerabilities/injection.md).

> `repository-pattern.md` covers whether a repository earns its cost, with testability as one argument; `test-doubles.md` covers
> fakes, stubs and mocks and how to write them. See [Phase 9 — Test doubles](../../09-testing-and-quality/test-doubles.md).

> `orm-landscape.md` covers choosing the ORM or query builder; `migration-tooling.md` covers choosing the migration tool, which is
> often tied to that choice. See [Migration tooling](../schema-evolution/migration-tooling.md).

## Section build

**Build:** Serve a paginated content listing, articles with their author, tags and latest revision, through an ORM in one runtime, with the code kept outside this repository. Reuse the schema from the Relational fundamentals build if it exists. Seed enough rows that page size matters, and put a way to count the statements each request sends into the build before you change anything: a test, or a logging hook on the database connection.

**Exercises:** [What an ORM actually does: identity map, unit of work, change tracking, lazy loading](what-an-orm-does.md), [The N+1 problem — detecting it, and eager loading strategies](n-plus-one.md), [SQLAlchemy 2.0 (Core vs ORM), Prisma vs Drizzle vs Kysely vs TypeORM — tradeoffs](orm-landscape.md), [The repository pattern: value, cost, and when it becomes an anti-pattern](repository-pattern.md), [Dropping to raw SQL safely: parameterization, typed query builders](raw-sql-safely.md), [Query result mapping and avoiding over-fetching](result-mapping-and-overfetching.md).

**Done when:** Queries per request are counted automatically and recorded at page sizes 10 and 100, before and after the fix; after the fix, the count does not grow with page size. One endpoint is rewritten with a typed query builder or raw SQL, and a test sends hostile input into every parameter, including the sort column; the statements the database actually received are recorded. Rows and columns fetched per request, or bytes, are recorded before and after narrowing the select. A short note says whether a repository layer earned its place in this build, with the evidence, and names the tool chosen and the property from [ORM landscape](orm-landscape.md) that decided it.

**Result:** _Not built yet._
