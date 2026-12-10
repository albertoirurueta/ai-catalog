# Implementation plan — query and index review for database-related tasks (issue 43)

## Task summary

Make every database-touching coding task in the catalog review its queries and indices: explain each new or changed query
with the engine's own tool, decide whether an index is needed, add it through the project's schema-evolution tool
(Liquibase, Flyway, Mongock/Flamingock, Alembic, Django, EF Core, Prisma, TypeORM, Laravel, Doctrine) as production-safe,
idempotent and reversible change units, verify it locally (Docker/Testcontainers/Dev Services) and on any further
environment the user names (read-only), and warn at release or deploy time that database changes must be applied first,
offering a reminder ticket. The full specification is issue 43 (requirements R1–R11, acceptance criteria AC1–AC12 and
AC-DOC); this plan implements it as written.

Choices made (no ambiguity needed the user):
- All tasks are untagged: they edit Markdown skills, JSON registries and AsciiDoc; no `iru-<key>-code-one-task` skill
  covers them, so `iru-code-one-task-group` implements them directly.
- The review logic lives in one new skill, `iru-database-query-review`, dispatched from the stack task groups through
  `iru-gate-runner` like the other gates. No new agent is added: issue step 6 allows one only if `iru-gate-runner`'s `haiku`
  tier proves too weak to read plans, and that cannot be known before the skill exists; revisit then.
- The shared guidance is one byte-identical file, `reference/query-and-index-review.md`, canonical copy under
  `iru-database-query-review/reference/`, copied (`cp`) into every skill that reads it and registered under
  `shared_identical_files` in `tools/catalog-budgets.json` (the audit enforces identity).
- Stack scope for per-stack work: java-springboot, kotlin-springboot, quarkus, fastapi, django, nestjs, php, dotnet. Go, Rust and
  TypeScript libraries are decided per `iru-explore`'s findings at run time (issue step 4 last bullet) and not edited here.
- The new skill uses model `sonnet` (coding/workflow tier) and joins `iru-core` next to the `iru-database-*` skills.
- Nothing existing is renamed, merged or moved.

Source: GitHub issue #43
Base branch: main
Open clarifications: none

## Acceptance criteria coverage

| # | Criterion | Verification method | Covered by tasks |
|---|---|---|---|
| 1 | "AC1 (R1, R11). Spring Boot + PostgreSQL sample with Liquibase: plan task `findByEmail` leaves query, EXPLAIN before/after and verdict in the report" | manual: dry-run the documented scenario in Task 13 against a scratch sample | Task 1, Task 2, Task 5, Task 6, Task 13 |
| 2 | "AC2 (R2, R3). New Liquibase changeset with `createIndex`, `indexExists` + `MARK_RAN`, rollback, `CONCURRENTLY` on large tables; `liquibase update` twice succeeds" | manual: Task 13 scenario; content of `persistence.md` | Task 1, Task 5 |
| 3 | "AC3 (R2). Same for Flamingock, Alembic, Django and Prisma samples; no `ddl-auto`/`update`/`synchronize` used" | manual: Task 13 scenarios; stack reference content review | Task 5 |
| 4 | "AC4 (R2). No migration tool: `CREATE INDEX` written to `database-report.md` as manual, not executed" | manual: Task 13 scenario | Task 2, Task 4 |
| 5 | "AC5 (R4). Named pre-production environment via read-only MCP lists present/missing indexes; nothing else named runs local only" | manual: Task 13 scenario | Task 1, Task 2, Task 4 |
| 6 | "AC6 (R4). No local database startable gives 'not verifiable locally' and the run continues" | manual: Task 13 scenario | Task 1, Task 2, Task 6 |
| 7 | "AC7 (R5, R6). Non-sargable predicate, ESR violation and redundant prefix index reported" | manual: Task 13 scenario; checklist content in the shared reference | Task 1, Task 2 |
| 8 | "AC8 (R7). `/iru-plan` adds a plan-review sub-task, a migration sub-task and a Database changes note" | manual: run `/iru-plan` on a sample ticket (Task 13) | Task 7 |
| 9 | "AC9 (R8). `/iru-pr-review` flags ORM-only index and edited applied change unit" | manual: Task 13 scenario | Task 8 |
| 10 | "AC10 (R9). `/iru-pr-description` adds a Database changes section for a Flyway migration" | manual: Task 13 scenario | Task 8 |
| 11 | "AC11 (R10). `/iru-release` warns, asks about a reminder ticket, files it only on yes; no warning without schema changes" | manual: Task 13 scenario | Task 9 |
| 12 | "AC12 (R11). `catalog-audit.py --check`, `generate-marketplace.py --check`, `claude plugin validate .`, unittest pass; shared copies byte-identical" | `python3 tools/catalog-audit.py --check` and the other commands | Task 10, Task 13 |
| 13 | "AC-DOC. Functional documentation updated: skill pages regenerated, catalog-architecture.adoc Query and index review section, common-workflows.adoc flow, nav.adoc, Antora build + test:nav:site + validate:mermaid" | `/iru-update-docs` plus the docs build commands | Task 11, Task 12 |

## Current code state

- `.claude/skills/iru-database-code-one-task/SKILL.md` (97 lines) and `iru-database-code-one-task-group/SKILL.md` (59):
  Steps 1–7 generate queries, run read-only ones through a database MCP, write `database-report.md`. No EXPLAIN, no
  index check, no migration awareness; write queries are generated-only (rule to keep).
- Persistence references already telling "ship a migration": `iru-kotlin-springboot-code-one-task/reference/jpa-and-persistence.md`
  (line ~81), `iru-quarkus-code-one-task/reference/persistence-panache.md`, `iru-fastapi-code-one-task/reference/persistence.md`,
  `iru-django-code-one-task/reference/models-and-orm.md` (Migrations section, line ~141), `iru-nestjs-code-one-task/reference/persistence.md`,
  `iru-php-code-one-task/reference/laravel.md` (Migrations, lines ~19, 86) and `prestashop.md`.
  No persistence reference exists for `iru-java-springboot-code-one-task` (reference: README, code-style, ddd-tactical-patterns,
  distributed-patterns, hexagonal-architecture, mandatory-rules, solid) nor `iru-dotnet-code-one-task` (README, cli*, ui*).
- Migration tool is chosen by `iru-setup-java-springboot` (`springboot-stack.yml` key `migrations: flamingock | liquibase-mongodb |
  liquibase-couchbase | liquibase-neo4j | liquibase | flyway | none`); Testcontainers by `iru-setup-java-springboot-testcontainers`.
- Group skills: `iru-java-springboot-code-one-task-group`, `iru-kotlin-springboot-code-one-task-group`,
  `iru-quarkus-code-one-task-group`, `iru-fastapi-code-one-task-group`, `iru-django-code-one-task-group`,
  `iru-nestjs-code-one-task-group`, `iru-php-code-one-task-group`, `iru-dotnet-code-one-task-group`.
- `iru-explore/SKILL.md` Step 5/7 report format (Tech stack block); `iru-plan/SKILL.md` Steps 5–6;
  `iru-pr-review/SKILL.md` (stack checks around lines 228–230); `iru-pr-description`, `iru-release`,
  `iru-springboot-rolling-deployments`, `iru-setup-java-springboot-github-workflows`.
- Registries: `tools/plugins.json` (`iru-database-*` already under `iru-core`), `tools/catalog-budgets.json`
  (`shared_identical_files`), generated `.claude-plugin/marketplace.json`.
- Docs: `docs/modules/ROOT/pages/guides/catalog-architecture.adoc`, `common-workflows.adoc`; generated pages by `/iru-generate-skill-docs`.
- Precedent: `.archive/implementation_plan_41.md` (shared reference registered in budgets, new skill in plugins.json).
- Knowledge to condense into the reference (from `albertoirurueta/docs`, not linked at runtime): `database/schema-evolution/*`,
  `database/diagnosing-slow-queries.adoc`, `database/{postgresql,mysql,mongodb}/{indexing,query-planning,indexes}.adoc`,
  `backend/quarkus/database-migrations.adoc`, `backend/flask/database-migrations.adoc`.

## Implementation steps

### Group 1 — Canonical reference and the review skill — Parallelizable: no — Task 2 follows the reference Task 1 writes

- [x] Task 1. Write the canonical shared reference `.claude/skills/iru-database-query-review/reference/query-and-index-review.md`
  - [x] Task 1.1. Workflow section: identify new/changed queries in the diff → capture the SQL the ORM really emits (Hibernate
    statistics/`show_sql`, SQLAlchemy `echo`, Django `.explain()`, EF Core `ToQueryString()`, Prisma/TypeORM query logging) →
    explain → read scan vs seek, join strategy, sort, examined-vs-returned → match a root cause → decide index → re-explain.
  - [x] Task 1.2. Per-engine explain commands (PostgreSQL `EXPLAIN (ANALYZE, BUFFERS)`, MySQL/MariaDB `EXPLAIN FORMAT=TREE`/`EXPLAIN ANALYZE`,
    SQL Server `SET STATISTICS PROFILE`, Oracle `EXPLAIN PLAN`+`DBMS_XPLAN`, MongoDB `explain("executionStats")`, Couchbase `EXPLAIN`,
    Elasticsearch `profile: true`, Neo4j `PROFILE`); rule: `EXPLAIN ANALYZE` executes the statement, so read queries only and only locally unless the user allows.
  - [x] Task 1.3. Index-existence catalogue queries per engine (`pg_indexes`, `information_schema.statistics`, `sys.indexes`,
    `getIndexes()`, Couchbase `system:indexes`) and unused/duplicate checks (`pg_stat_user_indexes.idx_scan = 0`, index that is a prefix of another).
  - [x] Task 1.4. Index design rules (selectivity, leftmost prefix, MongoDB ESR, covering/`INCLUDE`, partial and expression indexes, when not to index)
    and query anti-patterns (non-sargable predicates, deep `OFFSET`→keyset, N+1, `SELECT *`).
  - [x] Task 1.5. Safe-build rules per engine (PostgreSQL `CONCURRENTLY` outside a transaction, MySQL online DDL, SQL Server `ONLINE = ON`, MongoDB rolling builds),
    idempotency (`indexExists`+`MARK_RAN`, `IF NOT EXISTS`), rollback/down step, never edit an applied change unit, expand/contract for destructive changes.
  - [x] Task 1.6. Environment policy (local first; other environments only when the user names them, read-only via MCP or a user-provided connection, never DDL or
    `EXPLAIN ANALYZE` of a write, never type credentials) and the per-query report block format (text, plan before/after, verdict `appropriate index | needs index | full scan accepted | not verifiable`,
    change unit, environments checked).
- [x] Task 2. Create the skill `.claude/skills/iru-database-query-review/SKILL.md`
  - [x] Task 2.1. Frontmatter: `name: iru-database-query-review`, `model: sonnet`, quoted `description` ≤ 1,024 chars with the invocation form
    `/iru-database-query-review [<path-or-query>] [env: <name>,…]` inside the first 200 characters.
  - [x] Task 2.2. Steps: resolve scope (diff or argument) using the `iru-explore` Tech stack (database engine, migration tool, local database availability, connected database MCPs);
    start the local database (existing Compose/Testcontainers/Dev Services) and apply migrations; explain each query; check indices locally and on named environments; generate index change units
    in the detected tool (generated only, write rule of `iru-database-code-one-task` kept); report `not verifiable` instead of failing when no local database can start; write verdicts to `database-report.md`.
  - [x] Task 2.3. Keep `SKILL.md` within the audit line budget; engine-specific detail stays in the reference. Dispatch note: callers run it through `iru-gate-runner` and receive only a compact summary.

### Group 2 — Edit the consumers — Parallelizable: yes — each task edits a disjoint set of files

- [x] Task 3. `iru-explore`: add `Database:` (engines found) and `Schema migrations:` (tool + change-unit location: `db/changelog/`, `db/migration/`, `alembic/versions/`, `*/migrations/`,
  `prisma/migrations/`, `Migrations/`), local database availability (Compose service, Testcontainers, Dev Services) and connected database MCPs to the Step 5 detection and the Step 7 Tech stack block in
  `.claude/skills/iru-explore/SKILL.md`; keep the block's existing vocabulary untouched.
- [x] Task 4. `iru-database-code-one-task` and `iru-database-code-one-task-group` (`.claude/skills/iru-database-code-one-task*/SKILL.md`)
  - [x] Task 4.1. After Step 2 add: explain every read query, check required indices per requested environment, generate index changes in the detected migration tool (generated only, never executed),
    extend the `database-report.md` entry format; when no migration tool is detected write the `CREATE INDEX` as "to be applied manually".
  - [x] Task 4.2. Group skill: summarise index verdicts per bucket in Steps 2–3.
- [x] Task 5. Stack persistence references: add a rule "a task that adds/changes a query reads `query-and-index-review.md`" and the migration-tool index mechanics
  - [x] Task 5.1. New `.claude/skills/iru-java-springboot-code-one-task/reference/persistence.md` (Spring Data JPA/Mongo/Couchbase/Neo4j; Liquibase `createIndex` with `indexExists` precondition,
    Flyway SQL with `executeInTransaction=false` for concurrent builds, Flamingock `@Change` with `createIndex`/`@Rollback`; `@Table(indexes)`/`@Indexed` only as documentation; `ddl-auto=validate`);
    add it to that skill's `reference/README.md` index and `SKILL.md` reading list.
  - [x] Task 5.2. Edit `iru-kotlin-springboot-code-one-task/reference/jpa-and-persistence.md` and `iru-quarkus-code-one-task/reference/persistence-panache.md` (`database.generation=validate`).
  - [x] Task 5.3. Edit `iru-fastapi-code-one-task/reference/persistence.md` (Alembic `op.create_index`, `postgresql_concurrently=True` inside `autocommit_block()`) and
    `iru-django-code-one-task/reference/models-and-orm.md` (`Meta.indexes`, `AddIndexConcurrently` with `atomic = False`, `QuerySet.explain()`).
  - [x] Task 5.4. Edit `iru-nestjs-code-one-task/reference/persistence.md` (Prisma `@@index` + `prisma migrate dev`, TypeORM `@Index` + migration, `synchronize: false`) and
    `iru-php-code-one-task/reference/laravel.md` / `prestashop.md` (`$table->index()`, Doctrine migrations).
  - [x] Task 5.5. New `.claude/skills/iru-dotnet-code-one-task/reference/persistence.md` (EF Core `HasIndex`, `dotnet ef migrations add`, `ToQueryString()`; non-blocking index
    options where the provider supports them) and register it in that skill's `reference/README.md`/`SKILL.md`.
- [x] Task 6. Stack task-group skills (`iru-java-springboot`, `iru-kotlin-springboot`, `iru-quarkus`, `iru-fastapi`, `iru-django`, `iru-nestjs`, `iru-php`, `iru-dotnet` `-code-one-task-group/SKILL.md`):
  add a bucket validation step "query and index review", run only when the bucket diff touches queries or change units, dispatched through `iru-gate-runner` with `Skill({skill: "iru-database-query-review"})`
  and returning only the compact summary. A missing index for a query on a non-trivial table, or an index without a change unit, fails the bucket like other gates; "not verifiable locally" is a warning.
- [x] Task 7. `iru-plan` (`.claude/skills/iru-plan/SKILL.md`): in Steps 5–6, a task that adds/changes queries gets a "review query plan and indices" sub-task, index changes get their own migration sub-task,
  and the plan carries a "Database changes" note (change units, indices, expand/contract phase, deploy order) when any exists.
- [x] Task 8. `iru-pr-review` and `iru-pr-description`
  - [x] Task 8.1. `.claude/skills/iru-pr-review/SKILL.md`: add checks for new/changed queries without plan evidence, an index declared only in the ORM mapping without a migration, a blocking index build
    on a likely-large table, an edited applied change unit, destructive changes not isolated in a contract phase (next to the existing Alembic/Django migration checks around lines 228–230).
  - [x] Task 8.2. `.claude/skills/iru-pr-description/SKILL.md`: add a "Database changes" section (change units, indices created/dropped, run-before-deploy) when the diff contains schema-evolution changes.
- [x] Task 9. `iru-release`, rolling deployments and workflows
  - [x] Task 9.1. `.claude/skills/iru-release/SKILL.md`: detect schema-evolution changes between the last tag and `develop` (locations from `iru-explore`), list them in the release PR body and final report with the warning
    "update the database model before (contract changes: after) deploying", and ask whether to file a reminder ticket via `iru-create-github-issue`/`iru-create-jira-ticket` (never automatic; no question when there are no changes).
  - [x] Task 9.2. `iru-springboot-rolling-deployments/SKILL.md` and `iru-setup-java-springboot-github-workflows`: surface pending migrations and keep "migrations run as a separate step before the rollout".

### Group 3 — Distribute and register the shared reference — Parallelizable: no — depends on Groups 1–2 deciding which skills read it

- [x] Task 10. Byte-identical copies and registries
  - [x] Task 10.1. `cp` the canonical reference into `reference/query-and-index-review.md` of every skill that reads it (the new skill, `iru-database-code-one-task`, and the eight stack `*-code-one-task` skills of Task 5).
  - [x] Task 10.2. Register `reference/query-and-index-review.md` under `shared_identical_files` in `tools/catalog-budgets.json`; add `iru-database-query-review` to `tools/plugins.json` (next to `iru-database-*`
    in `iru-core`); run `python3 tools/generate-marketplace.py` to regenerate `.claude-plugin/marketplace.json`.

### Group 4 — Documentation — Parallelizable: yes — disjoint pages

- [x] Task 11. Hand-maintained guides: add a "Query and index review" section to `docs/modules/ROOT/pages/guides/catalog-architecture.adoc` (workflow, environments, migration-tool mapping, release warning, with a Mermaid flow) and
  show the flow in a database task in `docs/modules/ROOT/pages/guides/common-workflows.adoc`; add a `nav.adoc` entry only if a new page is created (no fragment links).
- [x] Task 12. Run `/iru-generate-skill-docs` to regenerate `index.adoc` and `skills/*.adoc` (and `agents/*.adoc` if an agent was added) so the new skill and every changed skill show the query/index step.
  Documentation target: Antora (`docs/`); pages: `guides/catalog-architecture.adoc`, `guides/common-workflows.adoc`, generated `skills/*.adoc`; content kinds: workflow, architecture. Then run `/iru-update-docs target: antora`.

### Group 5 — Verification — Parallelizable: no — validates everything above

- [x] Task 13. Run every check and the scenarios
  - [x] Task 13.1. `python3 tools/catalog-audit.py --check`, `python3 tools/generate-marketplace.py --check`, `claude plugin validate .`, `claude plugin validate .claude/skills`, `python3 -m unittest discover -s tools/tests` (delegate to `iru-gate-runner`); confirm that editing one shared copy makes the audit fail, then restore it.
    - Passed: audit 0 errors (36 pre-existing line warnings), marketplace up to date, both `claude plugin validate`, 107 unit tests OK; appending to a shared `reference/query-and-index-review.md` copy made the audit fail with `shared-file-drift`, restored (audit green again).
  - [x] Task 13.2. `cd docs && npm ci && npx antora antora-playbook.yml && npx pagefind --site build/site && npm run test:nav && npm run test:nav:site && npm i --no-save mermaid@11 jsdom@31 puppeteer@25 && npm run validate:mermaid`.
  - [x] Task 13.3. Walk the AC1–AC11 scenarios against a scratch sample (Spring Boot + PostgreSQL + Liquibase; Flamingock; Alembic; Django; Prisma; no migration tool; a named read-only environment; no Docker; seeded non-sargable, ESR and redundant-index queries;
    `/iru-plan`, `/iru-pr-review`, `/iru-pr-description`, `/iru-release` with and without schema changes) and record what could and could not be verified in the final report; never commit the scratch sample.
    - Run against real samples in Docker (postgres:18, mongo:8.0; Spring Boot 3.5 + Liquibase and Flamingock 1.4.5; FastAPI + Alembic; Django 5.2; Prisma 6.19; a no-tool project; Docker unreachable) and local git repositories for the workflow skills; nothing pushed or filed.
    - Passed: AC2, AC3 (Flamingock, Alembic, Django, Prisma), AC6, AC7 (non-sargable, ESR, redundant prefix), AC8, AC10; AC1, AC4, AC5 negative case and AC11 passed after fixing the gaps found (verdict `needs a new index → added`, manual index is a warning, `no further environments requested`, reminder-ticket title and warning before the push).
    - Fixes applied from the runs: shared reference (verdict names, large-table rule, Prisma down step, no-tool schema file, stack-syntax pointer, redundant change unit fails), `iru-database-query-review` (args stack, redundant unit not applied, `not verifiable` gives no change unit), `iru-database-code-one-task` (local apply for plan-after), Spring Boot/NestJS/Django persistence guides, `iru-release`, `iru-plan`, `iru-pr-description`, `iru-pr-review`; checks re-run green.
    - Not verified dynamically: AC9 (`iru-pr-review` needs a hosted PR; its checklist was applied to local diffs, static), a database MCP for named environments (a user-provided connection was used), Flamingock rollback.
