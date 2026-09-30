<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Wrote this wiki page from the repository docs on main @ 6dc22a6 (CLAUDE.md, docs/, README.md). Facts as built; the repo docs are the source of truth and this page links to them. No rationale or design content.
Author review: <to be completed by Reallyeasy1>
-->

# Getting started

## Prerequisites

Node 20+, npm, Docker Desktop. Java is only needed to render the PlantUML diagrams.

## Run the whole stack

```bash
git clone https://github.com/AY2627S1-CS3219-P25/friend-on-campus.git
cd friend-on-campus
npm install                                  # also generates the Prisma clients
npm run generate:jwt-keys -- --print > .env  # once; .env is git-ignored, never commit it
docker compose up --build                    # postgres, rabbitmq, 5 services, 2 apps, nginx
```

On the first boot each service runs its Prisma migrations and its seed, so the databases are ready when the containers are up.

## Run one service against the containers

```bash
docker compose up postgres rabbitmq -d
npm run dev:user | dev:supplier | dev:order | dev:credit | dev:notif | dev:student | dev:admin
npm run typecheck                            # all workspaces; run after every code change
npm run test:d2                              # D2 end-to-end suite, see note below
```

`npm run test:d2` starts user-service and supplier-service itself on 8001/8002, so stop the compose containers for those two services first (`docker compose stop user-service supplier-service`), or it tests whatever is already listening.

## Where things are

| Thing | Address |
|---|---|
| Student app | http://localhost/ (through the gateway) or http://localhost:5173/ |
| Admin portal | http://localhost:5174/ — not `http://localhost/admin/`, which renders the student app |
| API through the gateway | http://localhost/api/... |
| User Service, Supplier Service directly | :8001, :8002 |
| Order, Credit, Notification mocks | :8003, :8004, :8005 |
| PostgreSQL, RabbitMQ | :5432; :5672 (management UI :15672) |

## Seed accounts

All with password `Password123!`. Log in with the email.

| Username | Email | Role |
|---|---|---|
| alice | alice@u.nus.edu | STUDENT |
| bob | bob@u.nus.edu | STUDENT |
| admin | admin@nus.edu.sg | ADMIN |

The seed runs on every container boot and resets these three accounts' username, role and password, and the 21 seeded suppliers' fields. Rows created through the API or UI are left alone.

## Pitfalls seen so far

More on containers, ports, env vars and the gateway: [[Deployment and Configuration]]. Running the test suites: [[Testing and Evidence]].

- **`.env` missing keys:** `docker compose up` refuses to start until `.env` holds `JWT_PRIVATE_KEY` and `JWT_PUBLIC_KEY`.
- **Ports taken:** a native PostgreSQL or RabbitMQ on 5432 / 5672 blocks the containers; use a compose override that maps them elsewhere.
- **502 from `/api/*` after restarting one service:** nginx caches container addresses. Restart the gateway too, or the whole stack.
- **Migration failure on an old volume:** since PR #93 `building` and `floor` are NOT NULL on suppliers. A volume holding a supplier without them fails to migrate; `docker compose down -v` recreates it (and loses API-created data).
- **`GET /api/users` without a trailing slash** is a 301 from nginx; use `/api/users/`.

Full detail: [`CLAUDE.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/CLAUDE.md) sections 4 and 5, [`docs/services/`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/services).
