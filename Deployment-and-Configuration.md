<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Wrote this wiki page from docker-compose.yml, gateway/nginx.conf, .env.example and CLAUDE.md on main @ 43ce6f0. Facts as built; no rationale or design content.
Author review: <to be completed by Reallyeasy1>
-->

# Deployment and configuration

Everything runs locally with Docker Compose. There is no cloud deployment and no CI pipeline other than the PR review workflow (CI is tracked in issue #68).

## Containers

| Service | Image or build | Port | Healthcheck | Starts after |
|---|---|---|---|---|
| `postgres` | `postgres:16-alpine` | 5432 | `pg_isready` | — |
| `rabbitmq` | `rabbitmq:3.13-management-alpine` | 5672, 15672 | rabbitmq diagnostics | — |
| `user-service` | `services/user-service/Dockerfile` | 8001 | `GET /ready` | postgres healthy |
| `supplier-service` | `services/supplier-service/Dockerfile` | 8002 | `GET /health` | postgres healthy |
| `order-service` | `services/order-service/Dockerfile` | 8003 | `GET /health` | postgres, rabbitmq healthy |
| `credit-service` | `services/credit-service/Dockerfile` | 8004 | `GET /health` | postgres, rabbitmq healthy |
| `notification-service` | `services/notification-service/Dockerfile` | 8005 | `GET /health` | rabbitmq healthy |
| `student-app` | `apps/student-app/Dockerfile` (Vite dev server) | 5173 | `GET /` | — |
| `admin-portal` | `apps/admin-portal/Dockerfile` (Vite dev server) | 5174 | `GET /` | — |
| `api-gateway` | `nginx:alpine` with `gateway/nginx.conf` mounted | 80 | — | every service and app healthy |

Healthchecks are `node -e "fetch(...)"` inside the Node images (5 s interval, 10 retries, 10 s start period). Since PR #93 the gateway waits for `service_healthy` on all seven, so a service that fails to start keeps the gateway down too.

Each service container's start command is `prisma migrate deploy` → seed → start, so a fresh volume is migrated and seeded without any manual step.

The service Dockerfiles copy the root `package.json`, `packages/` and the service's own folder, then `npm install`. A new npm dependency in a service needs no Dockerfile change; a new shared folder, native package or env var does. `.dockerignore` excludes `*.md`.

## Gateway routes (`gateway/nginx.conf`)

| Location | Upstream |
|---|---|
| `/api/auth/`, `/api/users/` | user-service:8001 |
| `/api/suppliers/`, `/api/suppliers` | supplier-service:8002 |
| `/api/orders/`, `/api/orders` | order-service:8003 |
| `/api/credits/` | credit-service:8004 |
| `/ws/` | notification-service:8005 (WebSocket upgrade, 24 h timeouts) |
| `/admin/` | admin-portal:5174 |
| `/` | student-app:5173 |

nginx routes only; it does not read tokens or cookies. Two known effects: `/api/users` without a trailing slash is a 301 (only `/api/users/` has a location), and `/admin/` serves the admin portal's `index.html` whose asset URLs are root-absolute, so the student app loads instead (`conflicts.md` row 19); use port 5174. nginx resolves container addresses at start, so after restarting one service on its own `/api/*` returns 502 until the gateway is restarted.

## Environment variables

`.env` at the repository root is git-ignored and read by `docker compose`. `.env.example` is the reference. Generate the key pair once:

```bash
npm run generate:jwt-keys -- --print > .env
```

| Variable | Read by | Meaning |
|---|---|---|
| `JWT_PRIVATE_KEY` | user-service | Ed25519 signing key (base64url, one line). Never commit it. |
| `JWT_PUBLIC_KEY` | user-service, supplier-service | verification key |
| `JWT_ISSUER`, `JWT_AUDIENCE` | both | claim values, defaults `friend-on-campus-user-service` / `friend-on-campus-services` |
| `JWT_ACCESS_TOKEN_TTL` | user-service | default `15m` |
| `JWT_REFRESH_TOKEN_TTL`, `JWT_PERSISTENT_REFRESH_TOKEN_TTL` | user-service | `1d`, `30d` |
| `CORS_ORIGIN` | user-service | browser origin allowed to call it directly, default `http://localhost:5173` |
| `DATABASE_URL` | each real service | set per container in compose to its own database |
| `SUPPLIER_SERVICE_URL`, `USER_SERVICE_URL`, `GATEWAY_URL`, `NOTIFICATION_SERVICE_URL` | the two apps' Vite proxies | set in compose to the container names; fall back to `localhost` for host-based dev |
| `LOG_LEVEL` | services | |

`docker compose up` refuses to start until `.env` holds the two keys.

## Running outside Docker

`docker compose up postgres rabbitmq -d` for the backing services, then `npm run dev:<name>` for any service or app. Each real service connects to `localhost:5432/<its db>` by default. The Vite dev servers proxy `/api/*` to `localhost:800x` unless the env vars above are set.

If a native PostgreSQL or RabbitMQ already owns 5432 or 5672 on your machine, add a compose override that maps the containers to other host ports (for example 5440 and 5673) and point `DATABASE_URL` at it for host-based runs.

## Resetting

- `docker compose restart` keeps the data; the seeds re-run and reset the seed accounts and the 21 seeded suppliers.
- `docker compose down -v` drops the volumes; the next `up` migrates and seeds from scratch. Needed if a migration fails on old rows.
