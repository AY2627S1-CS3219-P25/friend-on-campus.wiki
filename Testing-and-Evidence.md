<!--
AI Assistance Disclosure:
Tool: Antigravity (model: Claude Opus 4.6), date: 2026-10-21
Scope: Synced with main @ 3fd1921 (PR #153): added order-service messaging and seed suites, updated test-results/ output paths, replaced removed npm run test:d2 alias with npm run test:e2e:api, and replaced removed docs/ci.md link with README.md.
Author review: <to be completed by yanhwee>

Tool: Claude Code (model: Claude Opus 5.5 subagent, Claude Fable 5.1 session), date: 2026-10-18
Scope: Rewrote for main @ 7f2d972 from the root and workspace package.json scripts, docs/ci.md, .github/workflows/ci.yml and claude-pr-review.yml, scripts/ci/, scripts/uat/ and scripts/test-d2-e2e.ts: unit runner and counts (re-run 2026-10-18), per-category suites and their infrastructure, the three acceptance drivers and their check IDs, npm test orchestration, CI jobs, the Claude PR review, where evidence is kept. Removed the "no unit-test runner and no lint script" statement and the link to the deleted docs/d2-question-guide.md.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Wrote this wiki page from scripts/test-d2-e2e.ts, scripts/uat/*.mjs, tests/postman/ and CLAUDE.md on main @ 43ce6f0. Facts as built.
Author review: <to be completed by Reallyeasy1>
-->

# Testing and evidence

Tests are organised by category; each category is a `test:<category>` script in the workspaces that have such suites, plus root scripts that run them all. The naming convention, prerequisites and CI mapping are in [`README.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/README.md) and on this page. Linting is ESLint over the whole repository (`npm run lint`, `npm run lint:fix`).

Repo rule before saying a change works (CLAUDE.md §5): `npm run typecheck` plus the directly relevant test categories, and the full `npm test` when Docker and Chromium are available.

## Root commands

| Command | Runs | Needs |
|---|---|---|
| `npm run lint` | `eslint .` | Node |
| `npm run typecheck` | `typecheck` in every workspace (services use `tsconfig.test.json`, so `src/**` and `test/**`) | generated Prisma clients (`npm install` does it) |
| `npm run build` | `build` in every workspace (no `--if-present`: a workspace without `build` fails) | Node |
| `npm run test:unit` | every workspace's `test:unit` | Node only |
| `npm run test:integration` | every workspace's `test:integration` | PostgreSQL 16 and the test database variables |
| `npm run test:messaging` | every workspace's `test:messaging` | PostgreSQL 16, RabbitMQ 3.13, migrations deployed |
| `npm run test:migration` | credit migration validation | PostgreSQL, `CREDIT_TEST_DATABASE_URL` ending in `_test` |
| `npm run test:seed` | credit and order seed validation | migrated PostgreSQL test databases (`CREDIT_TEST_DATABASE_URL`, `ORDER_TEST_DATABASE_URL`) |
| `npm run test:acceptance` | `uat-d2-api.mjs`, then `uat-notifications.mjs` | full Compose stack, healthy |
| `npm run test:e2e:api` | `scripts/test-d2-e2e.ts` | seeded PostgreSQL; ports 8001/8002 free |
| `npm run test:e2e:ui` | `uat-d2-ui.mjs` (Playwright 1.64.0, headless Chromium) | full Compose stack and installed Chromium |
| `npm run test:e2e` | `run-all-tests.mjs --system-only`: API E2E, then browser UAT | Docker |
| `npm test` | `scripts/ci/run-all-tests.mjs`: every category | Docker; installs Chromium if needed |
| `npm run ci:validate-tests` | `scripts/ci/validate-test-matrix.mjs`: package scripts vs the CI matrices | Node |

## Unit tests

Node's built-in runner: `node --import tsx --test <files>`. No test framework is installed (Node 22.3+). user-service and notification-service list their unit files explicitly so their `*.integration.test.ts` files are not picked up; supplier-service uses `--experimental-test-module-mocks` (it replaces the Prisma client and repository with `mock.module`); user-service tests use in-memory repositories.

| Workspace | Files | Tests (run 2026-10-18 on main @ 7f2d972) |
|---|---|---|
| user-service | `app`, `auth-module`, `outbox`, `password`, `publisher`, `tokens`, `user-module`, `validation` | 124 pass |
| supplier-service | `test/**/*.test.ts` (`supplierRepository`, `supplierRoutes`) | 48 pass |
| order-service | `test/**/*.test.ts` (excluding `*.integration.test.ts`) | 49+ pass |
| notification-service | `events`, `hub` | 32 pass |

credit-service has no `test:unit` script.

## Integration, messaging, migration and seed suites

| Category | Workspace | File | Infrastructure |
|---|---|---|---|
| integration | user-service | `test/admin-guard.integration.test.ts` (concurrent admin removal, last-enabled-admin disable guard, self-deletion session cleanup, refresh refused for a disabled account) | PostgreSQL |
| integration | notification-service | `test/store-routes.integration.test.ts` | PostgreSQL |
| integration | credit-service | `tests/credits.integration.test.ts` | PostgreSQL |
| messaging | credit-service | `tests/messaging.integration.test.ts` | PostgreSQL + RabbitMQ |
| messaging | notification-service | `test/messaging.integration.test.ts` | PostgreSQL + RabbitMQ |
| messaging | order-service | `test/messaging.integration.test.ts` (reservation reply consumer, quorum queue handling, outbox rows) | PostgreSQL + RabbitMQ |
| migration | credit-service | `tests/migration.integration.test.ts` | fresh `_test` database |
| seed | credit-service | `tests/seed.integration.test.ts` | migrated `_test` database |
| seed | order-service | `test/seed.integration.test.ts` | migrated `_test` database |

## System suites

### `npm run test:e2e:api`, `scripts/test-d2-e2e.ts`

It **spawns user-service and supplier-service itself** on 8001 / 8002 against `localhost:5432`, with throwaway Ed25519 keys. Postgres must be up and both databases seeded, and both ports free (`docker compose stop user-service supplier-service`, and no `npm run dev:user|dev:supplier`), or it tests whatever is listening.

| Scenario | Covers |
|---|---|
| 1 Account registration and validation | invalid email, short password, duplicates, 201 with no password in the body |
| 2 Authentication and JWT login | wrong password, login, token claims, refresh rotation and replay, logout |
| 3 User profile and immutable fields | `/me`, username change, rejection of `email` / `role` / `status` in the body |
| 4 User listing, status and role administration | student 403, admin list, `toggle-status` and `toggle-role` both ways, own-id refusal, unknown id 404 |
| 5 Supplier querying and pagination | list, by id and code, search, filters, sort, pagination |
| 6 Cross-service RBAC | anonymous 401, student 403, admin create (with building and floor) → read → update → toggle → soft delete → permanent delete; missing building → 400 |

### Acceptance drivers, `scripts/uat/`

Run against a running stack. Each prints one line per check and writes a JSON results file to `test-results/uat/` (or `UAT_OUT`).

| Driver | Checks | IDs | Targets |
|---|---|---|---|
| `uat-d2-api.mjs` | 62 | H1–H3 health, R1–R5 register, L1–L10 login and sessions, P1–P9 profile, A0–A11 admin user management, S1–S11 supplier reads, W1–W12 supplier writes and RBAC | gateway `GW` (default `http://localhost`), `USER_DIRECT` (:8001), `SUP_DIRECT` (:8002) |
| `uat-notifications.mjs` | 17 | N0–N16: login, REST 401 through the gateway, push of order events (courier name, redelivery dedupe), REST scoping and read state, `read-all`, unread count after reconnect, 4401 for no AUTH and for a tampered token | gateway, WebSocket `/ws/`, RabbitMQ |
| `uat-d2-ui.mjs` | 34 | UA1–UA16 admin portal desktop, UM1–UM3 admin portal at 390 px, US1–US9 and US1A student app mobile, UD1–UD5 student app desktop (Spots, socket AUTH, bell badge, toast, Alerts board, Unread filter) | student app at `/`, admin portal at `ADMIN_URL` (default `<gateway>/admin/`) |

The browser driver saves screenshots to `test-results/d2/screenshots/<check>-<desktop|mobile>.png` (override with `SHOTS`). The check IDs are what [[D2 Evidence]], [[D2 Diagrams]] and [[Milestone D3]] cite.

### `npm test`, `scripts/ci/run-all-tests.mjs`

Creates a uniquely named Compose project (`docker-compose.yml` + `docker-compose.test.yml`) with its own containers and volumes, picks free loopback ports for the gateway, PostgreSQL, RabbitMQ, user and supplier service, creates dedicated `_test` databases, deploys migrations, runs the five package categories, builds the full stack, runs acceptance and API E2E, restores the stack, and runs Chromium UAT. On success, failure, SIGINT or SIGTERM it removes only that project; a normal `docker compose` stack on 80 / 5432 / 5672 / 8001–8002 keeps running.

### Postman collection, `tests/postman/`

`postman_collection.json` (57 requests in five folders) and `postman_environment.json`, hitting 8001 / 8002 directly against a freshly seeded stack. Not run by CI.

| Folder | Requests |
|---|---|
| 1 Setup and auth lifecycle | 5 |
| 2 User Service: registration and login | 8 |
| 3 User Service: profile and admin management | 26 |
| 4 Supplier Service: public reads | 3 |
| 5 Supplier Service: admin CRUD | 15 |

## CI

`.github/workflows/ci.yml` runs on every pull request and every push to `main` (a newer run on the same ref cancels the older one). Every job does its own checkout, Node 22 setup and `npm ci`.

| Job | Runs |
|---|---|
| Lint | `npm run lint` |
| Build | `npm run build` |
| Type checks | `npm run typecheck` |
| Test matrix consistency | `npm run ci:validate-tests` |
| Unit \| \<workspace\> | `test:unit` for notification, order, supplier, user |
| Integration \| \<workspace\> | `test:integration` for credit, notification, user, with a PostgreSQL 16 service |
| Messaging \| \<workspace\> | `test:messaging` for credit, notification, order, with PostgreSQL 16 and RabbitMQ 3.13 |
| Migration \| credit-service | `test:migration` |
| Seed \| \<workspace\> | `test:seed` for credit, order |
| Acceptance \| API and notifications | Compose stack up with `--wait`, then `npm run test:acceptance` |
| E2E \| D2 API | Compose stack up, user and supplier containers stopped, then `npm run test:e2e:api` |
| Browser UAT \| Chromium | Compose stack up, then `npm run test:e2e:ui`; uploads screenshots |
| Test gate | fails unless every job above succeeded |

The matrices are static: whenever a test suite or its script is added, renamed, moved or removed, the matching entry in `ci.yml` is updated in the same change and `npm run ci:validate-tests` is run (CLAUDE.md §5). Failing infrastructure jobs upload PostgreSQL, RabbitMQ or Compose logs.

### Claude PR review

`.github/workflows/claude-pr-review.yml` (`Claude PR review`) runs on a pull request when it is opened, pushed to, reopened or marked ready; drafts and fork PRs are skipped, and a new push cancels the running review. It posts review comments and a summary with a **Linked issues** section (the PR's `Closes #n` issues against the diff, related open issues, `Closes` lines to paste). It does not block merging or edit the PR body. See [[Team Conventions]].

## Where evidence is recorded

| What | Where |
|---|---|
| CI results per PR and per push to `main` | the PR's Checks tab / GitHub Actions; acceptance and browser jobs upload their JSON results and screenshots as artifacts |
| Local driver results | `test-results/uat/` (git-ignored) or `UAT_OUT` |
| Local screenshots and run notes | `test-results/d2/screenshots/` — git-ignored (`.gitignore`), nothing under `test-results/` is tracked on `main` |
| D2 runs and results (historical, 2026-09-30) | [[D2 Evidence]], [[D2 Screenshots]] |
| D3 evidence list | [[Milestone D3]] §4 |
