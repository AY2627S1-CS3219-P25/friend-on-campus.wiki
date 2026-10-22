<!--
AI Assistance Disclosure:
Tool: Antigravity (model: Claude Opus 4.6), date: 2026-10-22
Scope: Synced Deployment and Configuration reference to main @ 7c43af1 (PR #159 supplier-service /ready healthcheck and nginx /api/health/<service>/(health|ready) routes; PR #162 root db:deploy script; PR #165 SEED_SAMPLE_ORDERS passed to credit-service).
Author review: <to be completed by yanhwee>

Tool: Claude Code (model: Claude Fable 5.1 subagent, Claude Fable 5.1 session), date: 2026-10-21
Scope: Merged the author's 2026-10-21 sync with the parallel rewrite and refreshed to main @ 1bcd842: the three Debezium containers and their property files, volumes and start order; user-service without RabbitMQ; the 5 s x 5 retry defaults and the order-service dead-letter exchange; no debezium broker account; generate-jwt-keys printing to stdout; the Databases section, the isolated test stack (docker-compose.test.yml, the Credit CDC messaging container); docs/ links replaced. No rationale.
Author review: <to be completed by Reallyeasy1>

Tool: Antigravity (model: Gemini 3.1 Pro), date: 2026-10-21
Scope: Synced with main @ c232de6: added debezium container, per-service PostgreSQL roles, updated order-service and credit-service environment variables and quorum queue topology, removed stale ORDER_OUTBOX_RELAY_ENABLED / OUTBOX_RELAY_* entries, and removed broken links to deleted docs/ files.
Author review: <to be completed by yanhwee>

Tool: Claude Code (model: Claude Opus 5.5 subagent, Claude Fable 5.1 session), date: 2026-10-18
Scope: Refreshed for main @ 7f2d972 from docker-compose.yml, the Dockerfiles, gateway/nginx.conf, the apps' nginx.conf and vite.config.ts, every services/*/src/config.ts, docker/rabbitmq/definitions.json and CLAUDE.md section 4: multi-stage non-root images, init: true, su-exec rabbitmq probe, healthchecks, new gateway routes, every environment variable per service, broker accounts and queues. No rationale.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Wrote this wiki page from docker-compose.yml, gateway/nginx.conf, .env.example and CLAUDE.md on main @ 43ce6f0. Facts as built; no rationale or design content.
Author review: <to be completed by Reallyeasy1>
-->

# Deployment and configuration

Everything runs locally with Docker Compose (`docker-compose.yml`); there is no cloud deployment. CI runs on GitHub Actions on every pull request and every push to `main` (see [[Testing and Evidence]]). Getting it running: [[Getting Started]]. State on main @ 7c43af1.

## Containers

| Compose service | Image or build | Host port | Healthcheck | Starts after | Restart |
|---|---|---|---|---|---|
| `postgres` | `postgres:16.15-alpine3.24` (digest-pinned), started with `-c wal_level=logical` | 5432 | `pg_isready -U postgres` | — | — |
| `rabbitmq` | `rabbitmq:3.13.7-management-alpine` (digest-pinned) | 5672, 15672 | `su-exec rabbitmq rabbitmq-diagnostics check_port_connectivity`, 60 s start period | — | — |
| `user-service` | `services/user-service/Dockerfile` | 8001 | `GET /ready` | postgres healthy | — |
| `supplier-service` | `services/supplier-service/Dockerfile` | 8002 | `GET /ready` | postgres healthy | — |
| `order-service` | `services/order-service/Dockerfile` | 8003 | `GET /health` | postgres, rabbitmq healthy | `unless-stopped` |
| `credit-service` | `services/credit-service/Dockerfile` | 8004 | `GET /health` | postgres, rabbitmq, user-service healthy | `unless-stopped` |
| `notification-service` | `services/notification-service/Dockerfile` | 8005 | `GET /ready` (database answers and consumer bound) | postgres, rabbitmq healthy | `unless-stopped` |
| `debezium-user` | `quay.io/debezium/server:2.7` with `docker/debezium/user.properties` mounted as `/debezium/conf/application.properties` and the `debezium_user_data` volume | none | none | postgres, rabbitmq, user-service healthy | `unless-stopped` |
| `debezium-order` | same image with `docker/debezium/application.properties` and the `debezium_data` volume | none | none | postgres, rabbitmq, order-service healthy | `unless-stopped` |
| `debezium-credit` | same image with `docker/debezium/credit.properties` and the `debezium_credit_data` volume | none | none | postgres, rabbitmq, credit-service healthy | `unless-stopped` |
| `student-app` | `apps/student-app/Dockerfile` (build arg `VITE_SHOW_WS_STATUS`) | 5173 | `wget http://127.0.0.1:5173/` | — | — |
| `admin-portal` | `apps/admin-portal/Dockerfile` | 5174 | `wget http://127.0.0.1:5174/admin/` | — | — |
| `api-gateway` | `nginx:1.31.7-alpine3.24` (digest-pinned) with `gateway/nginx.conf` and `data/images/` mounted read-only | 80 | — | all five services and both apps healthy (not the Debezium containers) | — |

Container names are `campuserrand-<name>` (`campuserrand-gateway` for the gateway, `campuserrand-debezium-user`, `campuserrand-debezium-order` and `campuserrand-debezium-credit` for the connectors). Backend and app healthchecks run every 5 s, 10 retries, 10 s start period; backends probe with `node -e "fetch(...)"`. Volumes: `postgres_data`, `rabbitmq_data`, `debezium_data`, `debezium_user_data`, `debezium_credit_data`. The User Service has no `RABBITMQ_URL` and no dependency on `rabbitmq`.

### Images

| Fact | Detail |
|---|---|
| Multi-stage builds | Backends: `build` → `production-deps` → `runtime`, all on `node:20.20.2-alpine3.23`. Apps: Vite `build` on the same Node image → `runtime` on `nginx:1.31.7-alpine3.24` with only the static assets. |
| Installs | Stages copy the root `package-lock.json` and run workspace-scoped `npm ci --include-workspace-root=false`. A new dependency needs the workspace `package.json` and the root lockfile; runtime tools go in `dependencies`. The user-service image copies `packages/auth` and `packages/common-dtos` only; the other backends also copy `packages/messaging`. |
| Non-root | Every application runtime stage ends with `USER node` (backends) or `USER nginx` (apps). |
| Backend start command | `/app/node_modules/.bin/prisma migrate deploy --schema prisma/schema.prisma` → seed → `exec node dist/index.js`. The user and supplier seeds must succeed; the credit and order seeds log a message and continue if they fail; notification has no seed. The order seed inserts four sample `OPEN` orders only when `SEED_SAMPLE_ORDERS=true`. |
| Prisma layout | Schema and migrations in `services/<name>/prisma/`; the client is generated into `src/generated/prisma` and re-exported by `src/database/client.ts`. `npm install` at the root runs `db:generate` for every workspace (`postinstall`). |
| PID 1 | Each backend has `init: true` in Compose so SIGTERM reaches `node`. user, supplier, order and credit register a SIGTERM handler in `src/index.ts`; notification does not. |
| RabbitMQ probe | Runs as the `rabbitmq` user via `su-exec`; the container itself stays root so its entrypoint can chown `/var/lib/rabbitmq` on start. |
| `.dockerignore` | `node_modules`, `dist`, `build`, `**/generated`, `.git`, `.env*` except `.env.example`, `*.md`, `coverage`, `test-results`, `*.log` |

### Frontend containers

Each app's runtime is nginx serving the built assets with its own `nginx.conf`:

| App | Port | Locations |
|---|---|---|
| student-app | 5173 | `/api` and `/ws/` → `http://api-gateway:80`; `/admin` → 301 `/admin/`; `/admin/` → admin-portal; `/` → `index.html` (SPA fallback) |
| admin-portal | 5174 | `/` → 301 `/admin/`; `/api` → `http://api-gateway:80`; `/admin/` → `/admin/index.html` (Vite `base: '/admin/'`) |

Both use `resolver 127.0.0.11 valid=30s` with the upstream in a variable, so a restarted gateway container is re-resolved. In Compose the apps reach the APIs through the gateway, whether opened on :80 or on their own port.

## Gateway routes (`gateway/nginx.conf`)

| Location | Upstream |
|---|---|
| `/api/auth/` | user-service:8001 |
| `/api/users/`, `= /api/users` | user-service:8001 |
| `/api/suppliers/`, `/api/suppliers` | supplier-service:8002 |
| `/api/orders/`, `/api/orders` | order-service:8003 |
| `/api/credits/escrow` | `return 403` (the escrow HTTP routes were removed; issue #42) |
| `/api/credits/`, `= /api/credits` | credit-service:8004 |
| `/api/notifications/`, `= /api/notifications` | notification-service:8005 |
| `/api/health/<service>/health`, `/api/health/<service>/ready` | `<service>-service`: `/health` and `/ready` (`user`, `supplier`, `order`, `credit`, `notification`, PR #159) |
| `/ws/` | notification-service:8005 `/` (WebSocket upgrade, 86400 s read and send timeouts) |
| `= /admin` | 301 to `/admin/` |
| `/admin/` | admin-portal:5174 |
| `/images/` | `alias /usr/share/nginx/html/images/` (the mounted `data/images/`), `expires 7d`, `access_log off` |
| `= /api`, any other `/api/` | 404 (unknown API paths do not fall through to an app) |
| `/` | student-app:5173 |

nginx only routes; it does not read tokens or cookies. Its `upstream` blocks resolve the container addresses when it starts, so after restarting one service on its own, restart the gateway as well. `/api/users` without a trailing slash is routed (the `= /api/users` location); it is no longer a 301.

## Environment variables

One `.env` at the repository root, git-ignored, is read by `docker compose` and by every service's `config.ts` (which loads the workspace `.env` first, then `../../.env`); `.env.example` is the reference. `scripts/generate-jwt-keys.mjs` prints the two key lines to stdout (no `--print` flag or clipboard any more, PR #158):

```bash
cp .env.example .env
npm run generate:jwt-keys        # prints JWT_PRIVATE_KEY=… and JWT_PUBLIC_KEY=…; paste them into .env
```

For a Compose-only run, `npm run generate:jwt-keys > .env` is enough: every other variable has a default in `docker-compose.yml`.

### Shared (`.env`)

| Variable | Passed by Compose to | Default | Meaning |
|---|---|---|---|
| `JWT_PRIVATE_KEY` | user-service only | none; `up` fails without it (`:?`) | Ed25519 signing key, base64url, one line. Never commit it. |
| `JWT_PUBLIC_KEY` | user, supplier, order, credit, notification | none; `up` fails without it | verification key |
| `JWT_ISSUER`, `JWT_AUDIENCE` | the same five | `friend-on-campus-user-service`, `friend-on-campus-services` | `iss` / `aud` claim values |
| `JWT_ACCESS_TOKEN_TTL` | user-service | `15m` | access-token lifetime (`<n>` followed by `s`, `m`, `h` or `d`) |
| `JWT_REFRESH_TOKEN_TTL`, `JWT_PERSISTENT_REFRESH_TOKEN_TTL` | user-service | `1d`, `30d` | refresh-session idle lifetime without / with `keepLoggedIn` |
| `CORS_ORIGIN` | user-service | `http://localhost:5173` | browser origin allowed to call user-service |
| `SEED_SAMPLE_ORDERS` | order-service, credit-service | `true` | `false` skips the four sample orders and their initial escrow holds |
| `VITE_SHOW_WS_STATUS` | student-app build arg | `true` | `false` hides the "WS Hub" status line; needs an image rebuild |
| `RABBITMQ_URL` | not passed (Compose sets each consumer's own) | — | optional global override for host-based runs; otherwise order, credit and notification use their own accounts |
| `<SERVICE>_DATABASE_URL` (`USER_`, `SUPPLIER_`, `ORDER_`, `CREDIT_`, `NOTIFICATION_`) | not passed (Compose sets `DATABASE_URL`) | the `localhost:5432` URL with that service's role | host-based runs: `config.ts` and `scripts/prisma-migrate.mjs` copy it into `DATABASE_URL` when that is unset |
| `<SERVICE>_SERVICE_PORT` | not passed (Compose sets `PORT`) | 8001–8005 | host-based runs: fallback for `PORT` |
| `NODE_ENV`, `LOG_LEVEL` | not passed | — | `NODE_ENV=production` adds `Secure` to the refresh cookie (user-service); no service reads `LOG_LEVEL` on `main` |
| `SUPPLIER_SERVICE_URL` | order-service (`http://supplier-service:8002`) | `http://localhost:8002` | supplier lookup on order creation |
| `CREDIT_SERVICE_URL` | not passed | — | listed in `.env.example` and read by the student app's Vite proxy only; no service reads it on `main` |

### Per service (set in `docker-compose.yml`, defaults in each `src/config.ts`)

Every backend reads `PORT` and `DATABASE_URL`. In Compose `DATABASE_URL` is `postgresql://<role>:<role password>@postgres:5432/<db>` with the service's own role (`user_svc` / `user-service-dev`, `supplier_svc` / `supplier-service-dev`, `order_svc` / `order-service-dev`, `credit_svc` / `credit-service-dev`, `notification_svc` / `notification-service-dev`); the defaults in `config.ts` are the same URLs on `localhost`.

| Service | Variable | Compose value | Default when unset |
|---|---|---|---|
| user | `NODE_ENV` | — | `development`; `production` adds `Secure` to the refresh cookie |
| user | (no broker variables) | — | `RABBITMQ_URL` and `EVENTS_EXCHANGE` were removed from `user-service/src/config.ts` by PR #156 |
| supplier | `SEED_CSV_PATH` | — | `data/csv/supplier-seed-data.csv` (seed only) |
| order | `RABBITMQ_URL` | `amqp://order_service:order-service-dev@rabbitmq:5672/campus` | same, host `localhost` |
| order | `SUPPLIER_SERVICE_URL` | `http://supplier-service:8002` | `http://localhost:8002` |
| order | `SEED_SAMPLE_ORDERS` | `${SEED_SAMPLE_ORDERS:-true}` | unset = no sample orders |
| order | `EVENTS_EXCHANGE`, `RABBITMQ_TIMEOUT_MS` | — | `campus.events`, 5000 (min 1000) |
| order | `ORDER_RETRY_DELAY_MS`, `ORDER_RETRY_LIMIT` | — | 5000, 5 (queue `order-service.events`, dead-letter exchange and queue `order-service.events.dlq`, not configurable) |
| order | `EXPIRY_SWEEPER_INTERVAL_MS` | — | 30000 (min 5000) |
| order | `ORDER_DEV_AUTH` | — | unset; `1` or `true` lets the service start without `JWT_PUBLIC_KEY` and trust an `x-user-id` header (development only) |
| credit | `RABBITMQ_URL` | `amqp://credit_service:credit-service-dev@rabbitmq:5672/campus` | same, host `localhost` |
| credit | `USER_SERVICE_URL` | `http://user-service:8001` | `http://localhost:8001` (used only by the wallet seed) |
| credit | `SEED_SAMPLE_ORDERS` | `${SEED_SAMPLE_ORDERS:-true}` | unset = no sample order escrow holds |
| credit | `CREDIT_EXCHANGE`, `CREDIT_QUEUE` | — | `campus.events`, `credit-service.events` |
| credit | `CREDIT_DLX`, `CREDIT_DLQ` | — | `campus.events.dlx`, `credit-service.events.dlq` |
| credit | `CREDIT_RETRY_DELAY_MS`, `CREDIT_RETRY_LIMIT` | — | 5000, 5 |
| notification | `RABBITMQ_URL` | `amqp://notification_service:notification-service-dev@rabbitmq:5672/campus` | same, host `localhost` |
| notification | `NOTIFICATION_EXCHANGE`, `NOTIFICATION_QUEUE` | — | `campus.events`, `notification-service.events` |
| notification | `NOTIFICATION_DLX`, `NOTIFICATION_DLQ` | — | `notification-service.events.dlx`, `notification-service.events.dlq` |
| notification | `NOTIFICATION_RETRY_DELAY_MS`, `NOTIFICATION_RETRY_LIMIT` | — | 2000, 30 |

There are no retry-exchange, retry-queue or outbox-relay variables any more (`*_RETRY_EXCHANGE`, `*_RETRY_QUEUE`, `OUTBOX_RELAY_INTERVAL_MS`, `OUTBOX_BATCH_SIZE`, `CREDIT_OUTBOX_RELAY_INTERVAL_MS`, `CREDIT_OUTBOX_BATCH_SIZE`, `CREDIT_SERVICE_URL` on order-service, `RABBITMQ_URL` on user-service were removed by PRs #144, #145 and #156).

### Debezium (`docker/debezium/*.properties`)

All three files share the sink and format settings: RabbitMQ sink to host `rabbitmq:5672`, vhost `campus`, exchange `campus.events`, `routingKeyFromTopicName = true`; JSON keys and values without schemas (bare event JSON on the wire); PostgreSQL source connector with the `pgoutput` plugin on host `postgres` as `postgres` / `postgres`; offsets in `/debezium/data/offsets.dat` (one volume per container), flushed on every record (`offset.flush.interval.ms = 0`); the Outbox Event Router SMT with id field `id`, type and route field `event_type`, payload field `payload` (`table.expand.json.payload = true`).

| Setting | `user.properties` (`debezium-user`) | `application.properties` (`debezium-order`) | `credit.properties` (`debezium-credit`) |
|---|---|---|---|
| Database / table | `user_db`, `public.outbox_events` | `order_db`, `public.outbox_events` | `credit_db`, `public.credit_outbox_events` |
| Broker account | `user_service` / `user-service-dev` | `order_service` / `order-service-dev` | `credit_service` / `credit-service-dev` |
| Topic prefix | `campus_user` | `campus` | `campus_credit` |
| Slot / publication | `debezium_user` / `dbz_user_publication` | not set (Debezium defaults) | `debezium_credit` / `dbz_credit_publication` |
| Event key field | `id` | `aggregate_id` | `aggregate_id` |
| Route topic | `route.topic.regex = (.*)`, replacement `$1` | replacement `\\${routedByValue}` (two backslashes: `Properties.load` consumes one and SmallRye Config needs the remaining `\${` to pass the literal placeholder to the SMT; PR #155) | `(.*)` → `$1` |
| Initial snapshot | `SELECT * FROM public.outbox_events WHERE status = 'PENDING'` | default (whole table) | `SELECT * FROM public.credit_outbox_events WHERE status = 'PENDING'` |

Debezium is the only publisher of every event; the services write outbox rows and never update them (`status` stays `PENDING`). The CI messaging job and `npm test` start a fourth connector from `credit.properties` with environment overrides (`DEBEZIUM_SOURCE_DATABASE_DBNAME`, `DEBEZIUM_SOURCE_SLOT_NAME = debezium_credit_messaging`, `DEBEZIUM_SOURCE_PUBLICATION_NAME`, `DEBEZIUM_SOURCE_TOPIC_PREFIX`, `DEBEZIUM_SINK_RABBITMQ_EXCHANGE = credit-test.saga-cdc.events`, the `credit_test` account) for the order-service reservation messaging tests; `scripts/ci/wait-for-cdc.mjs` polls `pg_replication_slots` until that slot is streaming.

### Vite dev proxies (host-based dev only)

| App | Variable | Default target |
|---|---|---|
| both | `GATEWAY_URL` | unset; when set, every proxied path goes to it |
| both | `USER_SERVICE_URL`, `SUPPLIER_SERVICE_URL`, `ORDER_SERVICE_URL` | `http://localhost:8001`, `http://localhost:8002`, `http://localhost:8003` |
| student-app | `CREDIT_SERVICE_URL`, `NOTIFICATION_SERVICE_URL` | `http://localhost:8004`, `ws://localhost:8005` (HTTP for `/api/notifications`) |
| student-app | `ADMIN_PORTAL_URL` | `http://localhost:5174` (`/admin` proxy) |

Without `GATEWAY_URL`, any other `/api` path goes to the supplier service. The Compose images do not use Vite at run time.

## Databases (`docker/postgres-init/01-init-databases.sql`)

Run once by the `postgres` image when the data directory is empty. It creates the roles `user_svc`, `supplier_svc`, `order_svc`, `credit_svc` and `notification_svc` (passwords `<name>-service-dev`), the databases `user_db`, `supplier_db`, `order_db`, `credit_db` and `notification_db` each owned by its role, and runs `REVOKE CONNECT ON DATABASE … FROM PUBLIC` on all five. Tables come from each service's `prisma migrate deploy` at container start. `postgres` / `postgres` remains the superuser (used by the three Debezium containers, which create their replication slots and publications, and by `docker exec -it campuserrand-postgres psql -U postgres`). A `postgres_data` volume created before PR #124 has no roles: run `docker compose down -v` once.

## Broker (`docker/rabbitmq/definitions.json`)

Imported at boot (`docker/rabbitmq/rabbitmq.conf`, `definitions.skip_if_unchanged = true`). Vhost `campus`. Exchanges in the file: `campus.events` (topic; routing key = event type) and `campus.events.dlx` (direct). The file also declares the `credit-service.events` and `order-service.events` quorum queues with their dead-letter arguments and their bindings; `notification-service.events` is declared by the Notification Service at start-up (every consumer re-declares its own queue and bindings anyway). There is no separate `debezium` account: each connector logs in with the account of the service whose outbox it publishes.

| Account | Password | Permissions |
|---|---|---|
| `campus_admin` | `campus-admin-dev` | administrator tag, everything; management UI on :15672 |
| `user_service` | `user-service-dev` | write `campus.events` with routing key `user.registered` only. Used by `debezium-user` (the User Service itself does not connect) |
| `order_service` | `order-service-dev` | configure / read / write `campus.events` and `order-service.events*`; topic write `order.reservation.requested` and the seven `order.*` keys, topic read `credit.reservation.*`. Used by order-service and `debezium-order` |
| `credit_service` | `credit-service-dev` | configure / read / write `campus.events`, `campus.events.dlx`, `credit-service.events*`; topic write `credit.reservation.succeeded` / `failed`, topic read `user.registered`, `order.reservation.requested`, `order.completed`, `order.cancelled`, `order.expired`. Used by credit-service and `debezium-credit` |
| `notification_service` | `notification-service-dev` | configure / read `campus.events` and `notification-service.events*`; write only its own resources; topic read the seven `order.*` keys |
| `credit_test` | in the definitions file | `credit-test.*` resources only (credit and order messaging tests, the test Credit CDC connector) |

| Queue (`x-queue-type: quorum`) | Declared in | Requeue | Dead letters |
|---|---|---|---|
| `credit-service.events` | definitions.json and the service | in place, 5 s, up to `x-delivery-count` 5 | `credit-service.events.dlq` via `campus.events.dlx` |
| `order-service.events` | definitions.json and the service | in place, 5 s, up to 5 | `order-service.events.dlq` via the direct exchange `order-service.events.dlq` |
| `notification-service.events` | the service | in place, 2 s, up to 30 | `notification-service.events.dlq` via `notification-service.events.dlx` |

A `rabbitmq_data` volume that still holds the classic queues from before PR #145 fails the quorum declaration: run `docker compose down -v` once. Producers: `debezium-user` (`user.registered`), `debezium-order` (`order.reservation.requested`, `order.*`), `debezium-credit` (`credit.reservation.*`). Event fields: [`packages/common-dtos/src/index.ts`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/packages/common-dtos/src/index.ts); event table: [[Architecture]].

## Isolated test stack (`docker-compose.test.yml`)

`npm test` (`scripts/ci/run-all-tests.mjs`) and the CI system jobs start `docker compose -f docker-compose.yml -f docker-compose.test.yml` under a unique project name. The override resets every `container_name`, binds the gateway, user, supplier, postgres and rabbitmq ports to `127.0.0.1` on `TEST_*_PORT` (defaults 80, 8001, 8002, 5432, 5672) and removes the other host ports. It also defines `debezium-credit-messaging` (profile `messaging`, volume `debezium_credit_messaging_data`): `credit.properties` pointed at the `credit_messaging_test` database, slot `debezium_credit_messaging`, the `credit_test` account and exchange `credit-test.saga-cdc.events`; `run-all-tests.mjs` starts it before `test:messaging` (`SAGA_TEST_EXCHANGE`) and stops it afterwards.

## Running outside Docker

`docker compose up postgres rabbitmq -d`, then `npm run dev` (all seven workspaces through `scripts/dev.mjs`, prefixed logs), `npm run dev:services`, `npm run dev:apps`, or `npm run dev -- <user|supplier|order|credit|notif|student|admin>`. Migrations and seeds per service: `npm run db:migrate --workspace=@campus-errand/<service>` (`prisma migrate dev` through `scripts/prisma-migrate.mjs`, which reads the root `.env` and `<SERVICE>_DATABASE_URL`), `db:deploy`, `db:seed`; `npm run db:deploy` at the root deploys all five databases and `npm run db:seed` seeds user, supplier, order and credit. Each service's defaults point at `localhost:5432/<its db>` with its own role and (order, credit, notification) `localhost:5672/campus` with its own broker account. Without the Debezium containers no event leaves any outbox table: run the migrations for `user_db`, `order_db` and `credit_db` first, then `docker compose up --no-deps -d debezium-user debezium-order debezium-credit` (they read `postgres:5432` inside the Compose network, so the host-run services and the containers share the same databases). If a native PostgreSQL or RabbitMQ owns 5432 or 5672, map the containers elsewhere with a Compose override and set the `*_DATABASE_URL` / `RABBITMQ_URL` variables for the host-run services.

## Resetting

- `docker compose restart` keeps the data; the seeds re-run and reset the seed accounts, the seeded suppliers and (when `SEED_SAMPLE_ORDERS=true`) the four sample orders.
- `docker compose down -v` drops the `postgres_data`, `rabbitmq_data`, `debezium_data`, `debezium_user_data` and `debezium_credit_data` volumes; the next `up` creates the roles, migrates and seeds from scratch and each Debezium container creates its replication slot and publication afresh. Needed once after PR #124 (roles) and PR #145 (quorum queues) on an older volume.
- Test outputs (UAT JSON results, Playwright screenshots) go to the git-ignored `test-results/` folder at the root.

Source of truth: [`docker-compose.yml`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docker-compose.yml), [`docker-compose.test.yml`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docker-compose.test.yml), [`docker/debezium/`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/tree/main/docker/debezium), [`README.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/README.md), and [[Architecture]].
