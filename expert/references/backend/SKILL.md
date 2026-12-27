---
name: backend
description: Design backend APIs and interfaces, and build or debug Fastify, Prisma, and Postgres applications. Use when defining REST/GraphQL endpoints, module boundaries, contracts, error semantics, idempotency, or validation; when building Fastify servers/plugins/routes/schemas/hooks; when writing Prisma Client queries, relations, transactions, or raw SQL; when designing Postgres schemas, indexes, RLS, locks, queues, or diagnosing slow queries. Triggers on "API design", "REST endpoint", "Fastify", "Prisma", "Postgres", "SQL", "RLS", "idempotency".
---

# Backend

Design contracts first, validate at boundaries, and use the stack references for implementation details.

## API and interface design

### Principles

- **Hyrum's Law.** With enough users, every observable behavior (quirks, error text, timing, ordering) becomes a contract. Be intentional about what you expose, avoid leaking implementation details, and plan deprecation at design time.
- **One-Version Rule.** Avoid forcing consumers to choose between multiple versions of the same dependency/API; extend rather than fork.
- **Contract first.** Define the interface before implementation; the contract is the spec. Give every endpoint typed input and output.
- **Consistent error semantics.** Pick one shape and use it everywhere. For REST: HTTP status + structured body `{ error: { code, message, details? } }`. Map 400 invalid, 401 unauthenticated, 403 unauthorized, 404 not found, 409 conflict, 422 validation, 500 server (never expose internals). Do not mix throwing, `null`, and `{ error }` across endpoints.
- **Validate at boundaries only.** API routes, form handlers, external service responses, and env loading. Trust internal code and data from your own DB. Third-party responses are untrusted: validate shape/content before logic, rendering, or decisions.
- **Prefer addition over modification.** Add optional fields; changing types or removing fields breaks existing consumers. Naming: REST resources are plural nouns without verbs (`GET /api/tasks`, `POST /api/tasks`, `PATCH /api/tasks/:id`); camelCase query/body/response fields; boolean prefix `is`/`has`/`can`; enums `UPPER_SNAKE`.
- **Pagination and partial updates.** Every list endpoint supports pagination (`page`, `pageSize`, `sortBy`, `sortOrder` + pagination metadata). `PATCH` accepts partial objects; only provided fields change.
- **TypeScript shapes.** Use discriminated unions for variants (e.g. task status with per-variant fields); separate input/output types (server-generated fields omitted from input); branded types for IDs (`TaskId`, `UserId`) so IDs cannot be swapped.

### Idempotency key contract

Accepting an `Idempotency-Key` is the contract; honouring it is where money is lost.

- **Derive the key from the intent, not the attempt.** The client or initiating event generates it once and reuses it on retries. A UUID per attempt, a timestamp, or a key derived from retrying state is wrong. Different intents must produce different keys.
- **Claim atomically.** A check-then-act (`exists` then `insert`) is a TOCTOU race. Let a unique constraint pick the winner: insert `{ key, state: 'in_progress', requestHash }`; on unique violation, replay or reject. The unique constraint is the mechanism; a store that cannot enforce uniqueness in one operation cannot back this.
- **Guard the payload.** The same key with a different body must fail loudly (e.g. 422 `IDEMPOTENCY_KEY_REUSED`), never return the first response.
- **Decide the in-flight duplicate response deliberately:** reject with `409 Conflict` (simplest/safest), bounded wait for the result, or `202` + status URL for long-running work. Never let a duplicate through because the first "seems stuck".
- **Three outcomes:** success, failure, and unknown. A timeout does not tell you whether the effect applied. Record the intent before calling out so a crash leaves a record to reconcile later.
- **Retention** comes from the longest retry chain (including dead-letter replay and provider dispute windows), not disk cost. A 24-hour TTL behind a 7-day DLQ is a duplicate waiting to happen.

### API design checklist

- [ ] Every endpoint has typed input/output schemas
- [ ] Error responses follow one consistent format
- [ ] Validation happens at system boundaries only
- [ ] List endpoints support pagination
- [ ] New fields are additive and optional
- [ ] Naming is consistent across endpoints
- [ ] Docs/types are committed alongside implementation
- [ ] State-changing endpoints honour an idempotency key or are documented as unsafe to retry
- [ ] The key is claimed atomically with payload guard, deliberate in-flight behavior, and retention outliving the longest retry path

## Fastify

Core principles: encapsulation via plugins; schema-first validation/serialization; async handlers/hooks; minimal dependencies. Quick start: `Fastify({ logger: true })`, `app.get('/health', async () => ({ status: 'ok' }))`, `await app.listen({ port: 3000, host: '0.0.0.0' })`.

| Need | Rule files in `references/fastify/` |
|---|---|
| New to Fastify | `plugins.md` → `routes.md` → `schemas.md` |
| Authentication/authorization | `plugins.md` → `hooks.md` → `authentication.md` |
| Performance | `schemas.md` → `serialization.md` → `performance.md` |
| Testing | `routes.md` → `testing.md` (use `app.inject()`) |
| Production | `logging.md` → `configuration.md` → `deployment.md` |
| Errors, content types, decorators | `error-handling.md`, `content-type.md`, `decorators.md` |
| CORS/security, DB, WebSockets | `cors-security.md`, `database.md`, `websockets.md` |
| TypeScript, HTTP proxy | `typescript.md`, `http-proxy.md` |

## Prisma Client

Reference files in `references/prisma/`: `constructor.md`, `model-queries.md`, `query-options.md`, `filters.md`, `relations.md`, `transactions.md`, `raw-queries.md`, `client-methods.md`.

- Client setup uses a driver adapter: `const adapter = new PrismaPg({ connectionString: process.env.DATABASE_URL }); const prisma = new PrismaClient({ adapter })`.
- Methods: `findUnique`, `findUniqueOrThrow`, `findFirst`, `findFirstOrThrow`, `findMany`, `create`, `createMany`, `createManyAndReturn`, `update`, `updateMany`, `updateManyAndReturn`, `upsert`, `delete`, `deleteMany`, `count`, `aggregate`, `groupBy`.
- Query options: `where`, `select`, `include`, `omit`, `orderBy`, `take`, `skip`, `cursor`, `distinct`.
- Client methods: `$connect`, `$disconnect`, `$transaction`, `$queryRaw`, `$executeRaw`, `$on`, `$extends`.
- Filter operators: `equals`, `not`, `in`, `notIn`, `lt/lte/gt/gte`, `contains`, `startsWith`, `endsWith`, `mode`. Relation filters: `some`, `every`, `none`, `is`, `isNot`.
- Use transactions for multi-step writes; use parameterized `$queryRaw`/`$executeRaw`, never string-concatenate SQL.

## Postgres (Supabase best practices)

Reference rules in `references/postgres/` are grouped by prefix and priority; index: `_sections.md`.

| Priority | Category | Prefix | Examples |
|---|---|---|---|
| 1 | Query performance (CRITICAL) | `query-` | `query-missing-indexes.md`, `query-partial-indexes.md`, `query-composite-indexes.md`, `query-covering-indexes.md` |
| 2 | Connections (CRITICAL) | `conn-` | `conn-pooling.md`, `conn-limits.md`, `conn-idle-timeout.md`, `conn-prepared-statements.md` |
| 3 | Security/RLS (CRITICAL) | `security-` | `security-rls-basics.md`, `security-rls-performance.md`, `security-privileges.md` |
| 4 | Schema design (HIGH) | `schema-` | `schema-primary-keys.md`, `schema-foreign-key-indexes.md`, `schema-constraints.md`, `schema-data-types.md`, `schema-lowercase-identifiers.md`, `schema-partitioning.md` |
| 5 | Locking (MEDIUM-HIGH) | `lock-` | `lock-short-transactions.md`, `lock-deadlock-prevention.md`, `lock-skip-locked.md`, `lock-advisory.md` |
| 6 | Data access (MEDIUM) | `data-` | `data-n-plus-one.md`, `data-pagination.md`, `data-upsert.md`, `data-batch-inserts.md` |
| 7 | Monitoring (LOW-MEDIUM) | `monitor-` | `monitor-explain-analyze.md`, `monitor-pg-stat-statements.md`, `monitor-vacuum-analyze.md` |
| 8 | Advanced (LOW) | `advanced-` | `advanced-full-text-search.md`, `advanced-jsonb-indexing.md` |

Load the matching rule before writing or changing SQL/schema/RLS. When diagnosing slow queries, CPU, timeouts, connection exhaustion, locks, bloat, or wrong-tenant visibility, start from the relevant category and verify with `EXPLAIN`/diagnostics rather than guessing.
