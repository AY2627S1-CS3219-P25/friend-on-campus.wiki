<!--
AI Assistance Disclosure:
Tool: Antigravity (model: Claude Opus 4.6), date: 2026-10-22
Scope: Synced Testing and Evidence to main @ 7c43af1 (unit test counts updated to 246 across workspaces; uat-d2-ui.mjs updated to 43 checks including UA12-UA13 live health probes from PR #159 and UO1A courier contact note + unassign check from PR #165).
Author review: <to be completed by yanhwee>

Tool: Claude Code (model: Claude Fable 5.1 subagent, Claude Fable 5.1 session), date: 2026-10-21
Scope: Merged the two 2026-10-21 rewrites and refreshed for main @ 1bcd842: unit counts re-run (user-service 113 after #156 removed outbox and publisher tests), the order-service messaging suite's real file name, two databases and Credit CDC prerequisites, uat-cdc.mjs (C1–C7) in test:acceptance, UO1–UO6 and their screenshots in uat-d2-ui.mjs, the CI messaging job's Credit CDC steps and the acceptance job's credential review, driver output paths, generate-jwt-keys without --print; removed the order seed suite that does not exist in the code; placeholder section for the 2026-10-21 acceptance run on 1bcd842.
Author review: <to be completed by Reallyeasy1>

Tool: Antigravity (model: Claude Opus 4.6), date: 2026-10-21
Scope: Synced with main @ 3fd1921 (PR #153): added order-service messaging and seed suites, updated test-results/ output paths, replaced removed npm run test:d2 alias with npm run test:e2e:api, and replaced removed docs/ci.md link with README.md.
Author review: <to be completed by yanhwee>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-10-21
Scope: Refreshed for main @ 3fd1921: unit counts re-run (user-service 123), order-service messaging suite (reservation saga, two databases) added to the matrices and CI, `test:e2e:api` in place of the removed `test:d2`, driver outputs under test-results/, Postman reservation collection, placeholder section for the 2026-10-21 acceptance run.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Opus 5.5 subagent, Claude Fable 5.1 session), date: 2026-10-18
Scope: Rewrote for main @ 7f2d972 from the root and workspace package.json scripts, docs/ci.md, .github/workflows/ci.yml and claude-pr-review.yml, scripts/ci/, scripts/uat/ and scripts/test-d2-e2e.ts: unit runner and counts (re-run 2026-10-18), per-category suites and their infrastructure, the three acceptance drivers and their check IDs, npm test orchestration, CI jobs, the Claude PR review, where evidence is kept. Removed the "no unit-test runner and no lint script" statement and the link to the deleted docs/d2-question-guide.md.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Wrote this wiki page from scripts/test-d2-e2e.ts, scripts/uat/*.mjs, tests/postman/ and CLAUDE.md on main @ 43ce6f0. Facts as built.
Author review: <to be completed by Reallyeasy1>
-->

# Testing and evidence

Tests are organised by category; each category is a `test:<category>` script in the workspaces that have such suites, plus root scripts that run them all. The naming convention, prerequisites and CI mapping are in [`README.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/README.md) ("Testing & Verification") and on this page. Linting is ESLint over the whole repository (`npm run lint`, `npm run lint:fix`).

Repo rule before saying a change works (CLAUDE.md §5): `npm run typecheck` plus the directly relevant test categories, and the full `npm test` when Docker and Chromium are available.

## Root commands

| Command | Runs | Needs |
|---|---|---|
| `npm run lint` | `eslint .` | Node |
| `npm run typecheck` | `typecheck` in every workspace (services use `tsconfig.test.json`, so `src/**` and `test/**`) | generated Prisma clients (`npm install` does it) |
| `npm run build` | `build` in every workspace (no `--if-present`: a workspace without `build` fails) | Node |
| `npm run test:unit` | every workspace's `test:unit` | Node only |
| `npm run test:integration` | every workspace's `test:integration` | PostgreSQL 16 and the test database variables |
| `npm run test:messaging` | every workspace's `test:messaging` | PostgreSQL 16, RabbitMQ 3.13, migrations deployed; order-service also needs a second, credit-migrated database (`CREDIT_TEST_DATABASE_URL`), a Credit Debezium connector streaming that database and `SAGA_TEST_EXCHANGE` naming the exchange it publishes to |
| `npm run test:migration` | credit migration validation | PostgreSQL, `CREDIT_TEST_DATABASE_URL` ending in `_test` |
| `npm run test:seed` | credit seed validation | migrated PostgreSQL test database (`CREDIT_TEST_DATABASE_URL`) |
| `npm run test:acceptance` | `uat-d2-api.mjs`, then `uat-notifications.mjs`, then `uat-cdc.mjs` | full Compose stack, healthy (the three Debezium connectors included) |
| `npm run test:e2e:api` | `tsx scripts/test-d2-e2e.ts` (the `test:d2` alias was removed by #151) | seeded PostgreSQL; ports 8001/8002 free |
| `npm run test:e2e:ui` | `uat-d2-ui.mjs` (Playwright 1.64.0, headless Chromium) | full Compose stack and installed Chromium |
| `npm run test:e2e` | `run-all-tests.mjs --system-only`: API E2E, then browser UAT | Docker |
| `npm test` | `scripts/ci/run-all-tests.mjs`: every category | Docker; installs Chromium if needed |
| `npm run ci:validate-tests` | `scripts/ci/validate-test-matrix.mjs`: package scripts vs the CI matrices | Node |

## Unit tests

Node's built-in runner: `node --import tsx --test <files>`. No test framework is installed (Node 22.3+). user-service, order-service and notification-service list their unit files explicitly so their integration and messaging files are not picked up; supplier-service uses `--experimental-test-module-mocks` over `test/**/*.test.ts` (it replaces the Prisma client and repository with `mock.module`); user-service tests use in-memory repositories.

| Workspace | Files | Tests (on main @ 7c43af1) |
|---|---|---|
| user-service | `app`, `auth-module`, `password`, `tokens`, `user-module`, `validation` (`outbox` and `publisher` were deleted by #156 with the polling publisher) | 113 pass, 0 fail |
| supplier-service | `supplierRepository`, `supplierRoutes` | 49 pass, 0 fail |
| order-service | `app`, `order.service` | 52 pass, 0 fail |
| notification-service | `events`, `hub` | 32 pass, 0 fail |

246 in total. credit-service has no `test:unit` script (its suites all need PostgreSQL). PR #140 (open) adds hub-liveness, retry-path and ledger-paging tests to notification-service; PR #147 (open) loosens two host-sensitive timeouts.

## Integration, messaging, migration and seed suites

| Category | Workspace | File | Infrastructure |
|---|---|---|---|
| integration | user-service | `test/admin-guard.integration.test.ts` (concurrent admin removal, last-enabled-admin disable guard, self-deletion session cleanup, refresh refused for a disabled account) | PostgreSQL |
| integration | notification-service | `test/store-routes.integration.test.ts` | PostgreSQL |
| integration | credit-service | `tests/credits.integration.test.ts` | PostgreSQL |
| messaging | credit-service | `tests/messaging.integration.test.ts` | PostgreSQL + RabbitMQ |
| messaging | notification-service | `test/messaging.integration.test.ts` | PostgreSQL + RabbitMQ |
| messaging | order-service | `test/reservation.messaging.test.ts` (reservation saga: pending orders, offline consumers, restart recovery, duplicates, insufficient funds, expiry and late-success refunds, outbox-write rollback; since #156 the Credit results are delivered by the Debezium connector reading `credit_outbox_events`, and the test waits for that delivery instead of pumping an in-process publisher) | PostgreSQL ×2 (`ORDER_TEST_DATABASE_URL` with the Order schema, `CREDIT_TEST_DATABASE_URL` with the Credit schema) + RabbitMQ (`CREDIT_TEST_RABBITMQ_URL`, `credit_test` account) + a Credit Debezium connector on the credit database publishing to `SAGA_TEST_EXCHANGE` (default `credit-test.saga-cdc.events`) |
| migration | credit-service | `tests/migration.integration.test.ts` | fresh `_test` database |
| seed | credit-service | `tests/seed.integration.test.ts` | migrated `_test` database |

## System suites

### `npm run test:e2e:api`, `scripts/test-d2-e2e.ts`

It **spawns user-service and supplier-service itself** on 8001 / 8002 against `localhost:5432`, with throwaway Ed25519 keys. Postgres must be up and both databases seeded, and both ports free (`docker compose stop user-service supplier-service`, and no `npm run dev user` / `npm run dev supplier`), or it tests whatever is listening.

| Scenario | Covers |
|---|---|
| 1 Account registration and validation | invalid email, short password, duplicates, 201 with no password in the body |
| 2 Authentication and JWT login | wrong password, login, token claims, refresh rotation and replay, logout |
| 3 User profile and immutable fields | `/me`, username change, rejection of `email` / `role` / `status` in the body |
| 4 User listing, status and role administration | student 403, admin list, `toggle-status` and `toggle-role` both ways, own-id refusal, unknown id 404 |
| 5 Supplier querying and pagination | list, by id and code, search, filters, sort, pagination |
| 6 Cross-service RBAC | anonymous 401, student 403, admin create (with building and floor) → read → update → toggle → soft delete → permanent delete; missing building → 400 |

### Acceptance drivers, `scripts/uat/`

Run against a running stack. Each prints one line per check; `uat-d2-api.mjs`, `uat-cdc.mjs` and `uat-d2-ui.mjs` also write a JSON results file under the git-ignored root `test-results/` (`uat-d2-api-results.json`, `uat-cdc-results.json`, `uat-d2-ui-results.json`; override with `UAT_OUT`), `uat-notifications.mjs` writes none. Set `GW` (or `BASE_URL` for the CDC driver), `USER_DIRECT`, `SUP_DIRECT`, `AMQP_URL`, `WS_URL` or `ADMIN_URL` when the stack is not on the default ports.

| Driver | Checks | IDs | Targets |
|---|---|---|---|
| `uat-d2-api.mjs` | 62 | H1–H3 health, R1–R5 register, L1–L10 login and sessions, P1–P9 profile, A0–A11 admin user management, S1–S11 supplier reads, W1–W12 supplier writes and RBAC | gateway `GW` (default `http://localhost`), `USER_DIRECT` (:8001), `SUP_DIRECT` (:8002) |
| `uat-notifications.mjs` | 17 | N0–N16: login, REST 401 through the gateway, push of order events (courier name, redelivery dedupe), REST scoping and read state, `read-all`, unread count after reconnect, 4401 for no AUTH and for a tampered token | gateway, WebSocket `/ws/`, RabbitMQ (`AMQP_URL`, `order_service` account) |
| `uat-cdc.mjs` (#156) | 7 | C1 `POST /api/auth/register` 201 for a fresh `cdc_<uuid>` student; C2 login 200 with an access token; C3 User CDC: the wallet appears with `availableCredits` 100, `escrowCredits` 0 and exactly one `WELCOME_GRANT` ledger row; C4 `POST /api/orders` (first active supplier, reward 15, `durationMinutes` 30) returns 202 `PENDING`; C5 Order and Credit CDC: the order polls to `OPEN`, the wallet reads 85 / 15 and the ledger holds one `ESCROW_HOLD` for the order; C6 `POST /api/orders/:id/cancel` returns 200 `CANCELLED`; C7 Order CDC: the wallet is back to 100 / 0 with one `ESCROW_REFUND` and three ledger rows in total. HTTP only, through the gateway; every wait polls every 250 ms up to `CDC_TIMEOUT_MS` (default 60 000); the first failure is recorded under the check that was running and stops the run; the fixture order is cancelled in cleanup if the run did not get that far | gateway `BASE_URL` or `GW` (default `http://localhost`), the User, Order and Credit Debezium connectors of the stack |
| `uat-d2-ui.mjs` | 43 | UA1–UA16 admin portal desktop (incl. UA12–UA13 live health & readiness checks, #159), UM1–UM3 admin portal at 390 px, US1–US9 and US1A student app mobile, UD1–UD5 student app desktop (Spots, socket AUTH, bell badge, toast, Alerts board, Unread filter), UO1–UO6 and UO1A student order lifecycle at 1440 px in two browser contexts (#157, #165): UO1 alice posts with the default duration field reading `30` and finds `task-card-posted-<code>` with `cancel-order-btn`; UO1A bob accepts with a courier contact note and drops the errand via `unassign-order-btn`, returning it to the open feed; UO2 bob re-accepts on the Feed and finds `task-card-accepted-<code>` with `pickup-order-btn`; UO3 Mark Picked Up → `IN TRANSIT` with `deliver-order-btn`; UO4 Mark Delivered → `DELIVERED`, "Delivered · Waiting for requester confirmation"; UO5 alice refreshes, Confirm Delivery → "Completed · Credits released to courier", bob refreshes and sees "Completed · +5 credits earned"; UO6 alice posts a second errand, bob accepts it, and alice clicks Cancel Errand → "Cancelled · Escrow credits refunded" while bob sees "Cancelled · Order was cancelled before completion" in his activity history | student app at `/`, admin portal at `ADMIN_URL` (default `<gateway>/admin/`), RabbitMQ (`AMQP_URL`) for the UD checks |

The browser driver saves screenshots to `test-results/screenshots/<check>-<desktop|mobile>.png` (override with `SHOTS`); the UO checks save `student-order-posted-desktop.png`, `student-order-accepted-desktop.png`, `student-order-in-transit-desktop.png`, `student-order-delivered-desktop.png`, `student-order-completed-requester-desktop.png`, `student-order-completed-courier-desktop.png` and `student-order-cancelled-desktop.png`. The check IDs are what [[D2 Evidence]], [[D2 Diagrams]] and [[Milestone D3]] cite. `uat-notifications.mjs` still publishes the order events itself with the `order_service` broker account (its header predates the Order Service publishing).

### `npm test`, `scripts/ci/run-all-tests.mjs`

Creates a uniquely named Compose project (`docker-compose.yml` + `docker-compose.test.yml`) with its own containers and volumes and picks free loopback ports for the gateway, PostgreSQL, RabbitMQ, user and supplier service. Order of work: `test:unit`; PostgreSQL and RabbitMQ up; dedicated `_test` databases created and migrated; `test:integration`; for `test:messaging` it also starts the `debezium-credit-messaging` container (Compose profile `messaging`, `docker/debezium/credit.properties`, slot `debezium_credit_messaging`, exchange `credit-test.saga-cdc.events` as the `credit_test` account), waits with `scripts/ci/wait-for-cdc.mjs` until that slot is active and its replication state is `streaming` (polls `pg_replication_slots` and `pg_stat_replication` every 250 ms, 90 s limit) and stops the container afterwards; `test:migration`; `test:seed`; then the full stack is built and started, `test:acceptance`, user and supplier containers stopped for `test:e2e:api`, restarted together with a recreated gateway, Chromium installed, `test:e2e:ui`. On success, failure, SIGINT or SIGTERM it removes only that project; a normal `docker compose` stack on 80 / 5432 / 5672 / 8001–8002 keeps running.

### Postman collection, `tests/postman/`

`postman_collection.json` (57 requests in five folders) and `postman_environment.json`, hitting 8001 / 8002 directly against a freshly seeded stack, plus `reservation_collection.json` (#123, #127: the order reservation saga through the gateway). Not run by CI. `scripts/watch-reservation-messages.mjs` tails `order.reservation.*` and `credit.reservation.*` on the broker as `campus_admin` while the collection runs.

| Folder | Requests |
|---|---|
| 1 Setup and auth lifecycle | 5 |
| 2 User Service: registration and login | 8 |
| 3 User Service: profile and admin management | 26 |
| 4 Supplier Service: public reads | 3 |
| 5 Supplier Service: admin CRUD | 15 |

## CI

`.github/workflows/ci.yml` runs on every pull request and every push to `main` (a newer run on the same ref cancels the older one). Every job does its own checkout, Node 22 setup and `npm ci`. The three Compose jobs generate throwaway keys with `node scripts/generate-jwt-keys.mjs >> "$GITHUB_ENV"` (the script prints the pair to stdout since #158) and start `docker-compose.yml` + `docker-compose.test.yml` with `--build --wait`.

| Job | Runs |
|---|---|
| Lint | `npm run lint` |
| Build | `npm run build` |
| Type checks | `npm run typecheck` |
| Test matrix consistency | `npm run ci:validate-tests` |
| Unit \| \<workspace\> | `test:unit` for notification, order, supplier, user |
| Integration \| \<workspace\> | `test:integration` for credit, notification, user, with a PostgreSQL 16 service |
| Messaging \| \<workspace\> | `test:messaging` for credit, notification, order, with PostgreSQL 16 and RabbitMQ 3.13. The order job additionally creates and migrates `saga_credit_test`, sets `wal_level = logical` and restarts the PostgreSQL service, starts a `credit-messaging-cdc` container (`quay.io/debezium/server:2.7`, host network, `docker/debezium/credit.properties`, publishing to `credit-test.saga-cdc.events` on the `ci` vhost), waits for it with `scripts/ci/wait-for-cdc.mjs`, exports `SAGA_TEST_EXCHANGE`, collects its log on failure and removes it in `always()` |
| Migration \| credit-service | `test:migration` |
| Seed \| credit-service | `test:seed` |
| Acceptance \| API and notifications | Compose stack up, `npm run test:acceptance` (the three drivers), then a credential-exposure review (every `users.password_hash` starts with `$scrypt$`; the Compose logs contain no `Password123!`, JWT, `refresh_token=` or `Bearer` value); uploads `test-results/**` and `ci-logs/**` as `acceptance-results` |
| E2E \| D2 API | Compose stack up, user and supplier containers stopped, then `npm run test:e2e:api` |
| Browser UAT \| Chromium | Compose stack up, then `npm run test:e2e:ui`; uploads `test-results/**` (screenshots and JSON) and `ci-logs/**` as `browser-uat-results` |
| Test gate | fails unless every job above succeeded |

The matrices are static: whenever a test suite or its script is added, renamed, moved or removed, the matching entry in `ci.yml` is updated in the same change and `npm run ci:validate-tests` is run (CLAUDE.md §5). Failing infrastructure jobs upload PostgreSQL, RabbitMQ or Compose logs.

### Claude PR review

`.github/workflows/claude-pr-review.yml` (`Claude PR review`) runs on a pull request when it is opened, pushed to, reopened or marked ready; drafts and fork PRs are skipped, and a new push cancels the running review. It posts review comments and a summary with a **Linked issues** section (the PR's `Closes #n` issues against the diff, related open issues, `Closes` lines to paste). It does not block merging or edit the PR body. See [[Team Conventions]].

## Where evidence is recorded

| What | Where |
|---|---|
| CI results per PR and per push to `main` | the PR's Checks tab / GitHub Actions; the acceptance and browser jobs upload `test-results/**` (JSON results, screenshots) as artifacts |
| Local driver results and screenshots | root `test-results/` (git-ignored); `UAT_OUT` / `SHOTS` to redirect. The former `docs/evidence/` folder is gone with `docs/` (#154) |
| D2 runs and results (historical, 2026-09-30) | [[D2 Evidence]], [[D2 Screenshots]] |
| D3 evidence list | [[Milestone D3]] §4 |

## Acceptance run on main @ 1bcd842 (2026-10-21)

Stack built with `docker compose up --build` from `main` @ 1bcd842 on 2026-10-21 (first build failed on a transient npm registry fetch in the user-service image; the retry built), with a host-port override because other projects held the defaults on that machine: gateway `:8080`, PostgreSQL `:5440`, RabbitMQ `:5673` / `:15673`. All thirteen containers reported healthy, and the three Debezium connectors logged "Snapshot ended" and "Streaming". Drivers were run from the repository root with `GW=http://localhost:8080` and `AMQP_URL=amqp://order_service:order-service-dev@localhost:5673/campus`.

| Driver | Checks | Result | Notes |
|---|---|---|---|
| `scripts/uat/uat-d2-api.mjs` | 62 | 62 pass | registration, login, users, admin RBAC, supplier directory through the gateway |
| `scripts/uat/uat-notifications.mjs` | 17 | 17 pass | N0–N14; publishes the order events itself with the `order_service` account. It publishes an `order.completed` without `rewardCredits`, which the Credit Service dead-letters as `invalid_event`; that is a driver artefact, not a defect |
| `scripts/uat/uat-cdc.mjs` | 7 | 7 pass | C1–C7: welcome grant over the user CDC, `202 PENDING` → `OPEN` over the order and credit CDC, cancel refund |
| `scripts/uat/uat-d2-ui.mjs` | 40 | 40 pass | Chromium: admin portal desktop and mobile, student app desktop and mobile, UD2–UD5 notifications, UO1–UO6 student order lifecycle (post, accept, pick up, deliver, confirm, cancel) |
| order-lifecycle driver (scratch, not in the repository) | 24 | 24 pass | `POST /api/orders` → `202 PENDING` → `OPEN`; accept, duplicate accept 409, self-accept 400, pickup, deliver, complete with settlement, cancel with refund, expiry, the matching notifications |

Unit suites on the same commit: user-service 113, supplier-service 48, order-service 49, notification-service 32 (242 pass, 0 fail); `npm run typecheck` passes.

The previous run of this check, on `main` @ 3fd1921 earlier the same evening, found the release-blocking defect fixed by PR #155: Debezium Server crash-looped on start because Quarkus expanded the unescaped `${routedByValue}` placeholder to null, so no order outbox event was published and the lifecycle driver stopped at `PENDING` (8/24). On 1bcd842 the same driver is 24/24.

Screenshots from this run are on [[D3 Screenshots]]. The JSON results and logs are local to the machine that ran the check (the drivers write to the git-ignored `test-results/`), as on every run; CI keeps its own copies as workflow artifacts.
