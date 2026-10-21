<!--
AI Assistance Disclosure:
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
npm install                                  # also generates every service's Prisma client
npm run generate:jwt-keys -- --print > .env  # once; .env is git-ignored, never commit it
docker compose up --build                    # postgres, rabbitmq, debezium, 5 services, 2 apps, nginx gateway
```

On every boot each backend container runs `prisma migrate deploy`, then its seed (user, supplier, credit, order; notification has no seed), then `exec node dist/index.js`. `docker/postgres-init/` creates the five empty databases and their least-privilege PostgreSQL roles (`user_svc`, `supplier_svc`, `order_svc`, `credit_svc`, `notification_svc`, `debezium_cdc`). The gateway starts last: it waits until all five services and both apps report healthy.

## Where things are

| Thing | Address |
|---|---|
| Student app | http://localhost/ (gateway) or http://localhost:5173/ |
| Admin portal | http://localhost/admin/ (gateway; works since #100, #103, #105) or http://localhost:5174/admin/ |
| API through the gateway | http://localhost/api/auth, /api/users, /api/suppliers, /api/orders, /api/credits, /api/notifications |
| WebSocket (notifications) | ws://localhost/ws/ |
| Services directly | user :8001, supplier :8002, order :8003, credit :8004, notification :8005 (each has `GET /health`) |
| PostgreSQL | :5432, user `postgres`, password `postgres`; `docker exec -it campuserrand-postgres psql -U postgres` |
| RabbitMQ | AMQP :5672, vhost `campus`; management UI http://localhost:15672 (`campus_admin` / `campus-admin-dev`) |

## Seed accounts

All with password `Password123!`. Log in with the email.

| Username | Email | Role | Credits |
|---|---|---|---|
| alice | alice@u.nus.edu | STUDENT | 100 |
| bob | bob@u.nus.edu | STUDENT | 100 |
| admin | admin@nus.edu.sg | ADMIN | 100 |

The user seed runs on every container boot and resets these three accounts' username, role and password (not `status`). The supplier seed resets the 21 seeded suppliers from `data/csv/supplier-seed-data.csv`. The credit seed logs in as each of the three accounts through the User Service and initialises their wallets with 100 credits once. The order seed inserts sample errands only when `order_db` has no orders. Rows created through the API or UI are left alone. A newly registered account gets its 100 credits from the `user.registered` event (welcome grant in the Credit Service).

## Host-based development

Run the backing services in Docker and one service or app (or all via `npm run dev`) on the host:

```bash
docker compose up postgres rabbitmq -d
npm run dev                                                # all 5 services + 2 apps concurrently
npm run dev:user | dev:supplier | dev:order | dev:credit | dev:notif | dev:student | dev:admin
npm run db:migrate --workspace=@campus-errand/<service>   # prisma migrate dev; only after a schema change
npm run db:seed    --workspace=@campus-errand/<service>
npm run typecheck                                          # all workspaces; run after every code change
```

- Each service defaults to `localhost:5432/<its db>` and `amqp://<service account>@localhost:5672/campus` (see [[Deployment and Configuration]]).
- The Vite dev servers proxy `/api/*` and `/ws` to the services' localhost ports; set `GATEWAY_URL` to send everything through the gateway instead. In Compose the apps are built static assets served by per-app nginx, not Vite.
- To run a host service in place of its container, stop the container first (`docker compose stop <service>`), or the port is taken.

## Running the tests

Short version; details on [[Testing and Evidence]].

| Command | Needs |
|---|---|
| `npm run test:unit` | Node only |
| `npm run test:integration`, `test:messaging`, `test:migration`, `test:seed` | PostgreSQL (and RabbitMQ for messaging) plus the test database variables in [`README.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/README.md) (`CREDIT_TEST_DATABASE_URL`, `ORDER_TEST_DATABASE_URL`) |
| `npm run test:acceptance`, `test:e2e:ui` | the full stack up and healthy |
| `npm run test:e2e:api` | Postgres up and seeded; ports 8001/8002 free (it starts user and supplier itself) |
| `npm test` | Docker only; runs every category in its own Compose project and removes it afterwards |

## Pitfalls

| Symptom | Cause and fix |
|---|---|
| `docker compose up` refuses to start | `.env` has no `JWT_PRIVATE_KEY` / `JWT_PUBLIC_KEY`. Run `npm run generate:jwt-keys -- --print > .env`. |
| Postgres or RabbitMQ container cannot bind 5432 / 5672 | A native PostgreSQL or RabbitMQ already owns the port. Stop it, or add a Compose override that maps the containers to other host ports (for example 5440 and 5673) and point host-run services' `DATABASE_URL` / `RABBITMQ_URL` at those. |
| 502 from `/api/*` after restarting one service | nginx resolved the container addresses when it started. Restart the gateway too (`docker compose restart api-gateway`), or the whole stack. |
| `docker stop` takes 10 s and kills a service | `init: true` was removed from a backend in `docker-compose.yml`. Keep it. |
| RabbitMQ exits with `eacces` on `.erlang.cookie` | A root-owned cookie in the `rabbitmq_data` volume. The health check runs as `su-exec rabbitmq` to prevent it; the container's entrypoint repairs ownership on start. If it persists, remove the volume. |
| Order Service exits with `FATAL: JWT_PUBLIC_KEY is not set` | Host run without the public key. Put the keys in `.env`, or set `ORDER_DEV_AUTH=1` to accept an `x-user-id` header instead of a token (development only). |
| Changing `VITE_SHOW_WS_STATUS` has no effect | It is a build argument of the student-app image. Rebuild: `docker compose up --build student-app`. |
| `npm run test:e2e:api` tests the wrong thing | It starts user-service and supplier-service on 8001/8002 itself. Stop the Compose containers and any `npm run dev:user` / `dev:supplier` first. |
| Migration fails on an old volume | A supplier saved without `building` / `floor` before #93. `docker compose down -v` recreates the volumes (and loses API-created data). |

Full detail: [`README.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/README.md), [[Deployment and Configuration]], [[Testing and Evidence]].
