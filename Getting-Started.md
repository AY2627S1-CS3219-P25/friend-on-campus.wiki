<!--
AI Assistance Disclosure:
Tool: Antigravity (model: Claude Opus 4.6), date: 2026-10-22
Scope: Synced Getting Started guide to main @ 7c43af1 (PR #162 deterministic seed UUIDs for users and suppliers and root db:deploy script; PR #165 sample order escrow holds in credit-service seed).
Author review: <to be completed by yanhwee>

Tool: Claude Code (model: Claude Fable 5.1 subagent, Claude Fable 5.1 session), date: 2026-10-21
Scope: Merged the author's 2026-10-21 sync with the parallel rewrite and refreshed to main @ 1bcd842: generate-jwt-keys prints to stdout (no --print), the three Debezium containers in the stack and in host-based dev, no debezium_cdc role, the seeded sample orders table, scripts/dev.mjs targets, test:acceptance now ends with uat-cdc.mjs, test-results/ outputs, the pitfalls table; docs/ links replaced by README links.
Author review: <to be completed by Reallyeasy1>

Tool: Antigravity (model: Claude Opus 4.6), date: 2026-10-21
Scope: Synced with main @ 3fd1921 (PR #153): updated test commands (npm run test:e2e:api), per-service PostgreSQL roles, Debezium container note, and replaced removed docs/ links with README.md and Wiki links.
Author review: <to be completed by yanhwee>

Tool: Claude Code (model: Claude Opus 5.5 subagent, Claude Fable 5.1 session), date: 2026-10-18
Scope: Refreshed for main @ 7f2d972: all five services real, ports 8003-8005 and 15672, admin portal through the gateway, host-based dev and the migrate/seed commands, test entry points, pitfalls from CLAUDE.md sections 4 and 5 (gateway restart, native port clashes, ORDER_DEV_AUTH, VITE_SHOW_WS_STATUS build arg); removed links to deleted docs/ paths.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Wrote this wiki page from the repository docs on main @ 6dc22a6 (CLAUDE.md, docs/, README.md). Facts as built; the repo docs are the source of truth and this page links to them. No rationale or design content.
Author review: <to be completed by Reallyeasy1>
-->

# Getting started

## Prerequisites

| Tool | Needed for |
|---|---|
| Node 22.3+ (root `package.json` `engines`), npm | `npm install`, host-based dev, every test command (`node --test`) |
| Docker Desktop (Compose v2) | the stack, `npm test`, `npm run test:e2e` |
| Chromium for Playwright (`npx playwright install chromium`) | `npm run test:e2e:ui` only; `npm test` installs it if missing |

The containers run on `node:20-alpine`; they do not run the tests. New machine or new teammate: `.claude/README.md` in the repo.

## Run the whole stack

```bash
git clone https://github.com/AY2627S1-CS3219-P25/friend-on-campus.git
cd friend-on-campus
npm install                          # also generates every service's Prisma client
npm run generate:jwt-keys > .env     # prints JWT_PRIVATE_KEY and JWT_PUBLIC_KEY; .env is git-ignored, never commit it
docker compose up --build            # postgres, rabbitmq, 5 services, 3 debezium connectors, 2 apps, nginx gateway
```

`npm run generate:jwt-keys` only prints the two lines (PR #158; there is no `--print` flag or clipboard copy any more). For host-based work copy `.env.example` to `.env` first and paste the two lines into it, as the README does; for a Compose-only run the redirect above is enough because every other variable has a default in `docker-compose.yml`.

Thirteen containers. On every boot each backend container runs `prisma migrate deploy`, then its seed (user, supplier, credit, order; notification has no seed), then `exec node dist/index.js`. `docker/postgres-init/01-init-databases.sql` creates the five empty databases, each owned by its own role (`user_svc`, `supplier_svc`, `order_svc`, `credit_svc`, `notification_svc`), and revokes `CONNECT` from `PUBLIC`; the services connect with those roles. Three Debezium Server 2.7 containers, `campuserrand-debezium-user`, `campuserrand-debezium-order` and `campuserrand-debezium-credit`, tail the `user_db`, `order_db` and `credit_db` outbox tables and publish every event to RabbitMQ; each starts after postgres, rabbitmq and its own service are healthy. No service publishes to the broker itself. The gateway waits until all five services and both apps report healthy.

**Existing volumes from before 2026-10-20:** the init SQL only runs on an empty `postgres_data` volume (#124), and the consumers now declare quorum queues where the old volume holds classic ones (#145). Run `docker compose down -v` once before `up --build`; API-created data is lost.

## Where things are

| Thing | Address |
|---|---|
| Student app | http://localhost/ (gateway) or http://localhost:5173/ |
| Admin portal | http://localhost/admin/ (gateway; works since #100, #103, #105) or http://localhost:5174/admin/ |
| API through the gateway | http://localhost/api/auth, /api/users, /api/suppliers, /api/orders, /api/credits, /api/notifications |
| WebSocket (notifications) | ws://localhost/ws/ |
| Services directly | user :8001, supplier :8002, order :8003, credit :8004, notification :8005 (each has `GET /health`) |
| Supplier images | http://localhost/images/ (static files served by the gateway, since #124) |
| PostgreSQL | :5432, superuser `postgres` / `postgres`; `docker exec -it campuserrand-postgres psql -U postgres`. Per-service roles `<service>_svc` / `<service>-service-dev` (for example `order_svc` / `order-service-dev` on `order_db`) |
| RabbitMQ | AMQP :5672, vhost `campus`; management UI http://localhost:15672 (`campus_admin` / `campus-admin-dev`) |
| Debezium | no host ports; `docker compose logs debezium-user debezium-order debezium-credit` |

## Seed accounts

All with password `Password123!`. Log in with the email.

| Username | Email | Role | Initial Grant | Available / Escrow (with `SEED_SAMPLE_ORDERS=true`) |
|---|---|---|---|---|
| alice | alice@u.nus.edu | STUDENT | 100 | 73 available / 27 in escrow (`ORD-98214` 15 C + `ORD-76128` 12 C) |
| bob | bob@u.nus.edu | STUDENT | 100 | 62 available / 38 in escrow (`ORD-54312` 20 C + `ORD-86429` 18 C) |
| admin | admin@nus.edu.sg | ADMIN | 100 | 100 available / 0 in escrow |

The user seed runs on every container boot and resets these three accounts' username, role and password (not `status`), assigning deterministic UUIDs (`20000000-0000-4000-8000-000000000001`..`0003`, PR #162). The supplier seed resets the 21 seeded suppliers from `data/csv/supplier-seed-data.csv` with deterministic UUIDs (`10000000-0000-4000-8000-000000000001`..`0021`). The credit seed logs in as each of the three accounts through the User Service (falling back to their deterministic UUIDs if `user-service` is unreachable on the host), initialises their wallets with 100 credits once, and—when `SEED_SAMPLE_ORDERS=true`—places the `RESERVED` escrow holds for the four sample orders (PR #165). Rows created through the API or UI are left alone. A newly registered account gets its 100 credits from the `user.registered` event (welcome grant in the Credit Service), which reaches the Credit Service through `debezium-user`.

The order seed (`services/order-service/src/database/seed.ts`, #126, #162) runs only when `SEED_SAMPLE_ORDERS=true` (the Compose default) and inserts four `OPEN` errands with `createMany({ skipDuplicates: true })`, so rows with the same `orderCode` are never re-inserted:

| Code | Requester | Items | Supplier name | Reward | Expires |
|---|---|---|---|---|---|
| ORD-98214 | alice (`20000000-…-0001`) | 1x Chicken Rice + 1x Iced Lemon Tea | Fine Food (UTown) (`SUP-001`) | 15 | 180 days after seeding |
| ORD-54312 | bob (`20000000-…-0002`) | 2x Yong Tau Foo dry with bee hoon | The Deck (Arts Canteen) (`SUP-002`) | 20 | 180 days |
| ORD-76128 | alice (`20000000-…-0001`) | 1x Iced kopi and 2x kaya toast | Fine Food (UTown) (`SUP-001`) | 12 | 180 days |
| ORD-86429 | bob (`20000000-…-0002`) | 1x Vegetarian rice with tofu | The Deck (Arts Canteen) (`SUP-002`) | 18 | 180 days |

Because `alice` owns `ORD-98214` and `ORD-76128` and `bob` owns `ORD-54312` and `ORD-86429`, each student sees the other's two open errands on the Feed as accept-able and their own two under Tasks posted, backed by matching `RESERVED` escrows in `credit_db` (PRs #162, #165).

Root shortcut for host-based seeding: `npm run db:seed` runs the user, supplier, order and credit seeds in that order.

## Host-based development

Run the backing services in Docker and one service or app on the host:

```bash
docker compose up postgres rabbitmq -d
npm run dev                      # scripts/dev.mjs: all 5 services + 2 apps in parallel, prefixed logs
npm run dev:services             # user supplier order credit notif
npm run dev:apps                 # student admin
npm run dev -- user supplier     # any subset of: student admin user supplier order credit notif
npm run dev -w services/order-service                      # one workspace, plain npm
npm run db:migrate --workspace=@campus-errand/<service>   # scripts/prisma-migrate.mjs <service> dev; only after a schema change
npm run db:deploy                                          # deploys migrations across all five service databases
npm run db:seed    --workspace=@campus-errand/<service>   # or npm run db:seed at the root for all four seeds
npm run typecheck                                          # all 10 workspaces; run after every code change
docker compose up --no-deps -d debezium-user debezium-order debezium-credit   # after the user, order and credit migrations: publishes the outboxes of host-run services
```

- Each service defaults to `localhost:5432/<its db>` as its `<service>_svc` role; order, credit and notification default to `amqp://<service account>@localhost:5672/campus` (the User Service has no broker setting). Every service and app reads the single root `.env` (`src/config.ts` and `src/database/client.ts` load it; the per-service `.env.example` files are gone since #125). Variables on [[Deployment and Configuration]].
- The Vite dev servers proxy `/api/*` and `/ws` to the services' localhost ports; set `GATEWAY_URL` to send everything through the gateway instead. In Compose the apps are built static assets served by per-app nginx, not Vite.
- To run a host service in place of its container, stop the container first (`docker compose stop <service>`), or the port is taken.
- `npm install` runs `postinstall`, which is `db:generate` in every workspace that has it (the Prisma clients under `src/generated/`, git-ignored).

## Running the tests

Short version; details on [[Testing and Evidence]].

| Command | Needs |
|---|---|
| `npm run test:unit` | Node only |
| `npm run test:integration`, `test:messaging`, `test:migration`, `test:seed` | PostgreSQL (and RabbitMQ for messaging) plus migrated `_test` databases and the `*_TEST_*` variables listed under "CI & Test-Suite Conventions" in [`README.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/README.md); the order-service messaging suite also needs a Credit CDC connector on the credit test database (`scripts/ci/wait-for-cdc.mjs`, `SAGA_TEST_EXCHANGE`) |
| `npm run test:acceptance`, `test:e2e:ui` | the full stack up and healthy (`test:acceptance` runs `uat-d2-api.mjs`, `uat-notifications.mjs`, then `uat-cdc.mjs`, which registers a user and posts and cancels an order through the gateway to check all three Debezium connectors) |
| `npm run test:e2e:api` (the `test:d2` alias was removed by #151) | Postgres up and seeded; ports 8001/8002 free (it starts user and supplier itself) |
| `npm test` | Docker only; runs every category in its own Compose project (including the test Credit CDC connector) and removes it afterwards |

The drivers write their JSON results and the browser screenshots under the git-ignored root `test-results/` (`test-results/screenshots/`, `test-results/uat-d2-ui-results.json`, `test-results/uat-cdc-results.json`, …) since #150; `UAT_OUT` and `SHOTS` override the paths.

## Pitfalls

| Symptom | Cause and fix |
|---|---|
| `docker compose up` refuses to start | `.env` has no `JWT_PRIVATE_KEY` / `JWT_PUBLIC_KEY`. Run `npm run generate:jwt-keys` and put the two printed lines in `.env`. |
| Postgres or RabbitMQ container cannot bind 5432 / 5672 | A native PostgreSQL or RabbitMQ already owns the port. Stop it, or add a Compose override that maps the containers to other host ports (for example 5440 and 5673) and point host-run services' `DATABASE_URL` / `RABBITMQ_URL` at those. |
| 502 from `/api/*` after restarting one service | nginx resolved the container addresses when it started. Restart the gateway too (`docker compose restart api-gateway`), or the whole stack. |
| `docker stop` takes 10 s and kills a service | `init: true` was removed from a backend in `docker-compose.yml`. Keep it (CLAUDE.md §4). |
| RabbitMQ exits with `eacces` on `.erlang.cookie` | A root-owned cookie in the `rabbitmq_data` volume. The health check runs as `su-exec rabbitmq` to prevent it; the container's entrypoint repairs ownership on start. If it persists, remove the volume. |
| Order Service exits with `FATAL: JWT_PUBLIC_KEY is not set` | Host run without the public key. Put the keys in `.env`, or set `ORDER_DEV_AUTH=1` to accept an `x-user-id` header instead of a token (development only). |
| Changing `VITE_SHOW_WS_STATUS` has no effect | It is a build argument of the student-app image. Rebuild: `docker compose up --build student-app`. |
| `npm run test:e2e:api` tests the wrong thing | It starts user-service and supplier-service on 8001/8002 itself. Stop the Compose containers and any `npm run dev -- user supplier` first. |
| Migration fails on an old volume | A supplier saved without `building` / `floor` before #93. `docker compose down -v` recreates the volumes (and loses API-created data). |
| Services fail to connect as `*_svc` after pulling #124, or a consumer fails declaring its queue after #145 | The roles are created only when the `postgres_data` volume is initialised, and quorum queues cannot replace the old classic queues in `rabbitmq_data`. `docker compose down -v` once, then `up --build`. |
| `npm run test:d2` is "missing script" | Removed by #151; use `npm run test:e2e:api`. |
| A new order stays `PENDING`, a new account has no wallet, or notifications never arrive in host-based dev | No service publishes its outbox any more (#144, #156); the `debezium-user`, `debezium-order` and `debezium-credit` containers do. Run the migrations, then `docker compose up --no-deps -d debezium-user debezium-order debezium-credit`. |
| A Debezium container restarts in a loop with a `NullPointerException` on the order connector | `docker/debezium/application.properties` must keep `route.topic.replacement=\\${routedByValue}` with two backslashes (#155). |

Full detail (main @ 7c43af1): [`README.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/README.md) (Quick Start, Local Development Workflow, Testing & Verification), [`CLAUDE.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/CLAUDE.md) sections 4 and 5, [[Deployment and Configuration]], [[Testing and Evidence]].
