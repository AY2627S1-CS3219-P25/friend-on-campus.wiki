<!--
AI Assistance Disclosure:
Tool: Antigravity (model: Gemini 3.1 Pro), date: 2026-10-21
Scope: Synced with main @ 3fd1921 (PR #153): added debezium container, per-service PostgreSQL roles, updated order-service and credit-service environment variables and quorum queue topology, and removed broken links to deleted docs/ files.
Author review: <to be completed by yanhwee>

Tool: Claude Code (model: Claude Opus 5.5 subagent, Claude Fable 5.1 session), date: 2026-10-18
Scope: Refreshed for main @ 7f2d972 from docker-compose.yml, the Dockerfiles, gateway/nginx.conf, the apps' nginx.conf and vite.config.ts, every services/*/src/config.ts, docker/rabbitmq/definitions.json and CLAUDE.md section 4: multi-stage non-root images, init: true, su-exec rabbitmq probe, healthchecks, new gateway routes, every environment variable per service, broker accounts and queues. No rationale.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Wrote this wiki page from docker-compose.yml, gateway/nginx.conf, .env.example and CLAUDE.md on main @ 43ce6f0. Facts as built; no rationale or design content.
Author review: <to be completed by Reallyeasy1>
-->

# Deployment and configuration

Everything runs locally with Docker Compose (`docker-compose.yml`); there is no cloud deployment. CI runs on GitHub Actions on every pull request and every push to `main` (see [[Testing and Evidence]]). Getting it running: [[Getting Started]].

## Containers

| Compose service | Image or build | Host port | Healthcheck | Starts after | Restart |
|---|---|---|---|---|---|
| `postgres` | `postgres:16.15-alpine3.24` (digest-pinned, `-c wal_level=logical`) | 5432 | `pg_isready -U postgres` | — | — |
| `rabbitmq` | `rabbitmq:3.13.7-management-alpine` (digest-pinned) | 5672, 15672 | `su-exec rabbitmq rabbitmq-diagnostics check_port_connectivity`, 60 s start period | — | — |
| `user-service` | `services/user-service/Dockerfile` | 8001 | `GET /ready` | postgres, rabbitmq healthy | — |
| `supplier-service` | `services/supplier-service/Dockerfile` | 8002 | `GET /health` | postgres healthy | — |
| `order-service` | `services/order-service/Dockerfile` | 8003 | `GET /ready` | postgres, rabbitmq healthy | `unless-stopped` |
| `debezium` | `quay.io/debezium/server:2.7` (`docker/debezium/application.properties`) | — | — | postgres, rabbitmq, order-service healthy | `unless-stopped` |
| `credit-service` | `services/credit-service/Dockerfile` | 8004 | `GET /health` | postgres, rabbitmq, user-service healthy | `unless-stopped` |
| `notification-service` | `services/notification-service/Dockerfile` | 8005 | `GET /ready` (database answers and consumer bound) | postgres, rabbitmq healthy | `unless-stopped` |
| `student-app` | `apps/student-app/Dockerfile` (build arg `VITE_SHOW_WS_STATUS`) | 5173 | `wget http://127.0.0.1:5173/` | — | — |
| `admin-portal` | `apps/admin-portal/Dockerfile` | 5174 | `wget http://127.0.0.1:5174/admin/` | — | — |
| `api-gateway` | `nginx:1.31.7-alpine3.24` (digest-pinned) with `gateway/nginx.conf` mounted | 80 | — | all five services and both apps healthy | — |

Container names are `campuserrand-<name>` (`campuserrand-gateway` for the gateway). Backend and app healthchecks run every 5 s, 10 retries, 10 s start period; backends probe with `node -e "fetch(...)"`.

### Images

| Fact | Detail |
|---|---|
| Multi-stage builds | Backends: `build` → `production-deps` → `runtime`, all on `node:20.20.2-alpine3.23`. Apps: Vite `build` on the same Node image → `runtime` on `nginx:1.31.7-alpine3.24` with only the static assets. |
| Installs | Stages copy the root `package-lock.json` and run workspace-scoped `npm ci`. A new dependency needs the workspace `package.json` and the root lockfile; runtime tools go in `dependencies`. |
| Non-root | Every application runtime stage ends with `USER node` (backends) or `USER nginx` (apps). |
| Backend start command | `prisma migrate deploy` → seed → `exec node dist/index.js`. The user and supplier seeds must succeed; the credit and order seeds log a message and continue if they fail; notification has no seed. |
| PID 1 | Each backend has `init: true` in Compose so SIGTERM reaches `node`. |
| RabbitMQ probe | Runs as the `rabbitmq` user via `su-exec`; the container itself stays root so its entrypoint can chown `/var/lib/rabbitmq` on start. |
| `.dockerignore` | excludes `*.md` |

### Frontend containers

Each app's runtime is nginx serving the built assets with its own `nginx.conf`:

| App | Port | Locations |
|---|---|---|
| student-app | 5173 | `/api` and `/ws/` → `http://api-gateway:80`; `/admin/` → admin-portal; `/` → `index.html` (SPA fallback) |
| admin-portal | 5174 | `/` → 301 `/admin/`; `/api` → `http://api-gateway:80`; `/admin/` → `/admin/index.html` (Vite `base: '/admin/'`) |

So in Compose the apps reach the APIs through the gateway, whether opened on :80 or on their own port.

## Gateway routes (`gateway/nginx.conf`)

| Location | Upstream |
|---|---|
| `/api/auth/` | user-service:8001 |
| `/api/users/`, `= /api/users` | user-service:8001 |
| `/api/suppliers/`, `/api/suppliers` | supplier-service:8002 |
| `/api/orders/`, `/api/orders` | order-service:8003 |
| `/api/credits/escrow/reserve` | `403` from nginx (legacy synchronous endpoint removed) |
| `/api/credits/`, `= /api/credits` | credit-service:8004 |
| `/api/notifications/`, `= /api/notifications` | notification-service:8005 |
| `/ws/` | notification-service:8005 `/` (WebSocket upgrade, 86400 s read and send timeouts) |
| `= /admin` | 301 to `/admin/` |
| `/admin/` | admin-portal:5174 |
| `= /api`, any other `/api/` | 404 (unknown API paths do not fall through to an app) |
| `/` | student-app:5173 |

nginx only routes; it does not read tokens or cookies. It resolves the upstream container addresses when it starts, so after restarting one service on its own, restart the gateway as well. `/api/users` without a trailing slash is routed (the `= /api/users` location); it is no longer a 301.

## Environment variables

`.env` at the repository root is git-ignored and read by `docker compose`; `.env.example` is the reference. Generate the key pair once:

```bash
npm run generate:jwt-keys -- --print > .env
```

### Shared (`.env`)

| Variable | Passed by Compose to | Default | Meaning |
|---|---|---|---|
| `JWT_PRIVATE_KEY` | user-service only | none; `up` fails without it (`:?`) | Ed25519 signing key, base64url, one line. Never commit it. |
| `JWT_PUBLIC_KEY` | user, supplier, order, credit, notification | none; `up` fails without it | verification key |
| `JWT_ISSUER`, `JWT_AUDIENCE` | the same five | `friend-on-campus-user-service`, `friend-on-campus-services` | `iss` / `aud` claim values |
| `JWT_ACCESS_TOKEN_TTL` | user-service | `15m` | access-token lifetime (`<n>` followed by `s`, `m`, `h` or `d`) |
| `JWT_REFRESH_TOKEN_TTL`, `JWT_PERSISTENT_REFRESH_TOKEN_TTL` | user-service | `1d`, `30d` | refresh-session idle lifetime without / with `keepLoggedIn` |
| `CORS_ORIGIN` | user-service | `http://localhost:5173` | browser origin allowed to call user-service directly |
| `VITE_SHOW_WS_STATUS` | student-app build arg | `true` | `false` hides the "WS Hub" status line; needs an image rebuild |
| `LOG_LEVEL` | not passed | — | listed in `.env.example`; no service reads it on `main` |

### Per service (set in `docker-compose.yml`, defaults in each `src/config.ts`)

Every backend also reads `PORT` (its own port) and `DATABASE_URL` (its own database; in Compose each service connects with its dedicated least-privilege role `postgresql://<svc>_svc:<svc>-svc-dev@postgres:5432/<db>`). Every Prisma schema reads `DATABASE_URL` from the environment.

| Service | Variable | Compose value | Default when unset |
|---|---|---|---|
| user | `RABBITMQ_URL` | `amqp://user_service:user-service-dev@rabbitmq:5672/campus` | same, host `localhost` |
| user | `EVENTS_EXCHANGE` | — | `campus.events` |
| user | `NODE_ENV` | — | `development`; `production` adds `Secure` to the refresh cookie |
| supplier | `SEED_CSV_PATH` | — | `data/csv/supplier-seed-data.csv` (seed only) |
| order | `RABBITMQ_URL` | `amqp://order_service:order-service-dev@rabbitmq:5672/campus` | same, host `localhost` |
| order | `SUPPLIER_SERVICE_URL` | `http://supplier-service:8002` | `http://localhost:8002` |
| order | `ORDER_OUTBOX_RELAY_ENABLED` | `0` (Debezium CDC publishes outbox events) | `true` |
| order | `ORDER_RESERVATION_QUEUE`, `ORDER_DLX`, `ORDER_DLQ` | — | `order-service.events`, `campus.events.dlx`, `order-service.events.dlq` |
| order | `ORDER_RETRY_DELAY_MS`, `ORDER_RETRY_LIMIT` | — | 1000, 5 |
| order | `EVENTS_EXCHANGE`, `RABBITMQ_TIMEOUT_MS` | — | `campus.events`, 5000 (min 1000) |
| order | `EXPIRY_SWEEPER_INTERVAL_MS` | — | 30000 (min 5000) |
| order | `OUTBOX_RELAY_INTERVAL_MS`, `OUTBOX_BATCH_SIZE` | — | 2000 (min 500), 20 |
| order | `ORDER_DEV_AUTH` | — | unset; `1` or `true` lets the service start without `JWT_PUBLIC_KEY` and trust an `x-user-id` header (development only) |
| credit | `RABBITMQ_URL` | `amqp://credit_service:credit-service-dev@rabbitmq:5672/campus` | same, host `localhost` |
| credit | `USER_SERVICE_URL` | `http://user-service:8001` | `http://localhost:8001` (used only by the wallet seed) |
| credit | `CREDIT_EXCHANGE`, `CREDIT_QUEUE` | — | `campus.events`, `credit-service.events` |
| credit | `CREDIT_DLX`, `CREDIT_DLQ` | — | `campus.events.dlx`, `credit-service.events.dlq` |
| credit | `CREDIT_RETRY_DELAY_MS`, `CREDIT_RETRY_LIMIT` | — | 1000, 5 |
| credit | `CREDIT_OUTBOX_RELAY_INTERVAL_MS`, `CREDIT_OUTBOX_BATCH_SIZE` | — | 1000, 20 |
| notification | `RABBITMQ_URL` | `amqp://notification_service:notification-service-dev@rabbitmq:5672/campus` | same, host `localhost` |
| notification | `NOTIFICATION_EXCHANGE`, `NOTIFICATION_QUEUE` | — | `campus.events`, `notification-service.events` |
| notification | `NOTIFICATION_DLX`, `NOTIFICATION_DLQ` | — | `notification-service.events.dlx`, `notification-service.events.dlq` |
| notification | `NOTIFICATION_RETRY_DELAY_MS`, `NOTIFICATION_RETRY_LIMIT` | — | 2000, 30 |

### Vite dev proxies (host-based dev only)

| App | Variable | Default target |
|---|---|---|
| both | `GATEWAY_URL` | unset; when set, every proxied path goes to it |
| both | `USER_SERVICE_URL`, `SUPPLIER_SERVICE_URL`, `ORDER_SERVICE_URL` | `http://localhost:8001`, `http://localhost:8002`, `http://localhost:8003` |
| student-app | `CREDIT_SERVICE_URL`, `NOTIFICATION_SERVICE_URL` | `http://localhost:8004`, `ws://localhost:8005` (HTTP for `/api/notifications`) |
| student-app | `ADMIN_PORTAL_URL` | `http://localhost:5174` (`/admin` proxy) |

Without `GATEWAY_URL`, any other `/api` path goes to the supplier service. The Compose images do not use Vite at run time.

## Broker (`docker/rabbitmq/definitions.json`)

Imported at boot (`docker/rabbitmq/rabbitmq.conf`, `definitions.skip_if_unchanged = true`). Vhost `campus`. Exchanges in the file: `campus.events` (topic; routing key = event type) and `campus.events.dlx` (direct). Quorum queues are declared by the consuming services at start-up via `@campus-errand/messaging`.

| Account | Password | Permissions |
|---|---|---|
| `campus_admin` | `campus-admin-dev` | administrator tag, everything; management UI on :15672 |
| `user_service` | `user-service-dev` | write `campus.events` (`user.registered`) only |
| `debezium` | `debezium-dev` | write `campus.events` (`order.*`) only |
| `order_service` | `order-service-dev` | configure / read / write `campus.events`, `campus.events.dlx`, `order-service.events*` |
| `credit_service` | `credit-service-dev` | configure / read / write `campus.events`, `campus.events.dlx`, `credit-service.events*` |
| `notification_service` | `notification-service-dev` | configure / read `campus.events` and `notification-service.events*`; write its own resources |
| `credit_test` | in the definitions file | `credit-test.*` resources only (credit messaging tests) |

| Quorum Queue (declared by) | Retry (`x-delivery-count`) | Dead letters |
|---|---|---|
| `order-service.events` (order) | 1 s delay, 5 attempts | `order-service.events.dlq` via `campus.events.dlx` |
| `credit-service.events` (credit) | 1 s delay, 5 attempts | `credit-service.events.dlq` via `campus.events.dlx` |
| `notification-service.events` (notification) | 2 s delay, 30 attempts | `notification-service.events.dlq` via `notification-service.events.dlx` |

Producers: user-service (`user.registered`), debezium / order-service (`order.*`), and credit-service (`credit.reservation.*`). Event fields: [`packages/common-dtos/src/index.ts`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/packages/common-dtos/src/index.ts); event table: [[Architecture]].

## Running outside Docker

`docker compose up postgres rabbitmq -d`, then `npm run dev` (or `npm run dev:<name>`, see [[Getting Started]]). Each service's defaults point at `localhost:5432/<its db>` and `localhost:5672/campus` with its own broker account. If a native PostgreSQL or RabbitMQ owns 5432 or 5672, map the containers elsewhere with a Compose override and set `DATABASE_URL` / `RABBITMQ_URL` for the host-run services.

## Resetting

- `docker compose restart` keeps the data; the seeds re-run and reset the seed accounts and the 21 seeded suppliers.
- `docker compose down -v` drops the `postgres_data`, `rabbitmq_data` and `debezium_data` volumes; the next `up` migrates and seeds from scratch.

Source of truth: [`docker-compose.yml`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docker-compose.yml), [`README.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/README.md), and [[Architecture]].
