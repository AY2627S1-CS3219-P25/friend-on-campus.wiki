<!--
AI Assistance Disclosure:
Tool: Antigravity (model: Claude Opus 4.6), date: 2026-10-22
Scope: Synced with main @ 7c43af1 (PRs #159, #162, #164, #165, #167): supplier-service /ready healthcheck, gateway /api/health/<service>/(health|ready) proxy routes, courier unassign (POST /api/orders/:id/unassign), and preserving courier_id on requester cancel so cancelled errands remain in the courier's activity history.
Author review: <to be completed by yanhwee>

Tool: Claude Code (model: Claude Fable 5.1 subagent, Claude Fable 5.1 session), date: 2026-10-21
Scope: Merged the author's 2026-10-21 sync with the parallel rewrite and refreshed to main @ 1bcd842: all three outboxes are tailed by Debezium (debezium-user, debezium-order, debezium-credit; no polling relays), the User Service has no broker connection, the order-service dead-letter exchange and the 5 s x 5 retry values, the reservation event payloads, the /images/ route, Compose start order and failure cases redrawn from docker-compose.yml, docker/debezium/*.properties and the service sources; docs/ links replaced by README and code links. No design or rationale content.
Author review: <to be completed by Reallyeasy1>

Tool: Antigravity (model: Gemini 3.1 Pro), date: 2026-10-21
Scope: Synced with main @ c232de6 after consolidating repository docs/ into the Wiki: updated for the Approach B2 asynchronous reservation saga (202 PENDING -> OPEN/REJECTED), Debezium CDC outbox for order_db, credit_outbox_events polling relay, @campus-errand/messaging quorum queues with x-delivery-count, per-service PostgreSQL roles, IN_TRANSIT status, and removed broken links to deleted docs/ files.
Author review: <to be completed by yanhwee>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-10-19
Scope: Added Mermaid diagrams with descriptions: Compose start order, a request through the gateway (REST and WebSocket upgrade), cancel-and-refund and expiry end to end, and a new "Failure cases" section (broker down, Credit Service down at creation, compensating refund), drawn from docker-compose.yml, gateway/nginx.conf and the service sources on main @ 6327aac. No design or rationale content.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-10-19
Scope: Added an end-to-end errand sequence, a broker topology diagram and a transactional-outbox sequence (Mermaid) with short descriptions, drawn from the services, docker/rabbitmq/definitions.json and the outbox relays on main @ 6327aac. No design or rationale content.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Opus 5.5 subagent, Claude Fable 5.1 session), date: 2026-10-18
Scope: Rewrote the page to the system as built on main @ 7f2d972: all five services real, gateway routes, broker topology, outbox, synchronous escrow reserve, service-to-service calls. Mock statements removed. Transcribed from the code; no rationale.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Wrote this wiki page from the repository docs on main @ 6dc22a6 (CLAUDE.md, docs/, README.md). Facts as built; the repo docs are the source of truth and this page links to them. No rationale or design content.
Author review: <to be completed by Reallyeasy1>
-->

# Architecture, as built

State on main @ 7c43af1 (2026-10-22). Database-per-service microservices in an npm-workspaces monorepo: five Node + Express + TypeScript services, each with Prisma on its own PostgreSQL 16 database and its own least-privilege database role; two React + Vite + Tailwind apps; nginx as the single ingress; RabbitMQ 3.13 (quorum queues) for domain events; three Debezium Server 2.7 containers that tail the User, Order and Credit outbox tables through PostgreSQL logical replication and publish them to the broker. Three shared packages: `@campus-errand/auth` (token verification), `@campus-errand/common-dtos` (contracts), `@campus-errand/messaging` (quorum-queue consumer and confirm-mode publisher on `rabbitmq-client`). Every service is real; none is a mock.

```mermaid
flowchart LR
  subgraph Clients
    SA["student-app :5173"]
    AP["admin-portal :5174"]
  end
  GW["api-gateway nginx :80<br/>routes only, no auth"]
  US["user-service :8001<br/>signs tokens (Ed25519)"]
  SS["supplier-service :8002"]
  OS["order-service :8003"]
  CS["credit-service :8004"]
  NS["notification-service :8005<br/>REST + WebSocket"]
  DZU["debezium-user"]
  DZO["debezium-order"]
  DZC["debezium-credit"]
  MQ{{"RabbitMQ vhost campus<br/>exchange campus.events"}}
  subgraph PG["PostgreSQL 16 (wal_level=logical)"]
    UDB[("user_db")]
    SDB[("supplier_db")]
    ODB[("order_db")]
    CDB[("credit_db")]
    NDB[("notification_db")]
  end
  SA --> GW
  AP --> GW
  GW --> US & SS & OS & CS
  GW -->|"/api/notifications, /ws/"| NS
  OS -->|"GET /api/suppliers/:id"| SS
  UDB -.->|"pgoutput WAL"| DZU
  ODB -.->|"pgoutput WAL"| DZO
  CDB -.->|"pgoutput WAL"| DZC
  DZU -.->|"user.registered"| MQ
  DZO -.->|"order.reservation.requested, order.*"| MQ
  DZC -.->|"credit.reservation.succeeded / failed"| MQ
  MQ -.->|"credit.reservation.*"| OS
  MQ -.->|"user.registered, order.reservation.requested,<br/>order.completed / cancelled / expired"| CS
  MQ -.->|"order.* (seven keys)"| NS
  US --> UDB
  SS --> SDB
  OS --> ODB
  CS --> CDB
  NS --> NDB
```

Solid arrows are HTTP; dotted arrows are the PostgreSQL replication streams and RabbitMQ messages. No service publishes to the broker at run time: the User Service has no broker connection at all, and the Order and Credit Services only consume. Every service verifies access tokens itself with the public key through `@campus-errand/auth`; only the User Service holds the private key. The only synchronous call between services at request time is the supplier lookup on order creation.

## Components

| Component | Port | Database | Detail |
|---|---|---|---|
| user-service | 8001 | `user_db` (role `user_svc`): `users`, `sessions`, `outbox_events` | Registration, login, refresh sessions, profile, admin user management; registration writes the user row and a `user.registered` outbox row in one transaction. No RabbitMQ connection. [[User Service]] |
| supplier-service | 8002 | `supplier_db` (`supplier_svc`): `suppliers` | Supplier directory, admin CRUD, 21 rows seeded from `data/csv/supplier-seed-data.csv`. [[Supplier Service]] |
| order-service | 8003 | `order_db` (`order_svc`): `orders`, `outbox_events` | Errand lifecycle (`PENDING` → `OPEN` / `REJECTED` → …), single-winner accept, expiry sweeper, admin interventions; writes `order.reservation.requested` and the seven `order.*` events to its outbox, consumes `credit.reservation.*`. [[Order Service]] |
| credit-service | 8004 | `credit_db` (`credit_svc`): `credit_wallets`, `credit_transactions`, `credit_grants`, `credit_escrows`, `processed_credit_events`, `credit_outbox_events` | Wallets and ledger over HTTP; welcome grant, reserve, settle and refund from events; answers each reservation with `credit.reservation.succeeded` / `failed` written to `credit_outbox_events`. [[Credit Service]] |
| notification-service | 8005 | `notification_db` (`notification_svc`): `notifications` | Stores notifications from order events, pushes them over an authenticated WebSocket, REST list and mark-read. [[Notification Service]] |
| debezium-user | — (no host port) | reads `user_db` as `postgres` | Debezium Server 2.7 (`docker/debezium/user.properties`): tails `public.outbox_events` of `user_db` (slot `debezium_user`, publication `dbz_user_publication`) and publishes each row to `campus.events` as the `user_service` broker account. |
| debezium-order | — | reads `order_db` as `postgres` | Debezium Server 2.7 (`docker/debezium/application.properties`): tails `public.outbox_events` of `order_db` and publishes as the `order_service` broker account. |
| debezium-credit | — | reads `credit_db` as `postgres` | Debezium Server 2.7 (`docker/debezium/credit.properties`): tails `public.credit_outbox_events` of `credit_db` (slot `debezium_credit`, publication `dbz_credit_publication`) and publishes as the `credit_service` broker account. |
| student-app | 5173 | — | Built static assets served by nginx inside the container; calls the APIs through the gateway. [[Frontend Apps]] |
| admin-portal | 5174 | — | Same; served under `/admin/` through the gateway. |
| api-gateway | 80 | — | nginx routing only; it does not check tokens. Returns `403` under `/api/credits/escrow`, serves `data/images/` at `/images/`. Starts after every app and service healthcheck passes. |
| postgres | 5432 | — | Started with `-c wal_level=logical`. `docker/postgres-init/01-init-databases.sql` creates five roles (`user_svc`, `supplier_svc`, `order_svc`, `credit_svc`, `notification_svc`), one database owned by each, and revokes `CONNECT` from `PUBLIC`; each service creates its tables with `prisma migrate deploy` on container start. |
| rabbitmq | 5672 (AMQP), 15672 (management) | — | Users, vhost, permissions, topic permissions, the two shared exchanges, the `credit-service.events` and `order-service.events` quorum queues and their bindings imported from `docker/rabbitmq/definitions.json` at boot. |

### Compose start order

```mermaid
flowchart TD
  PG["postgres 16, wal_level=logical<br/>healthcheck pg_isready every 5 s, 5 retries<br/>init: 01-init-databases.sql creates five roles and five databases"]
  MQ["rabbitmq 3.13<br/>healthcheck check_port_connectivity as the rabbitmq user,<br/>every 10 s, 5 retries, 60 s start period<br/>definitions.json: vhost, users, two exchanges, two quorum queues"]
  US["user-service :8001<br/>migrate deploy, seed, exec node<br/>healthcheck GET /ready"]
  SS["supplier-service :8002<br/>migrate deploy, seed (CSV), exec node<br/>healthcheck GET /ready"]
  OS["order-service :8003<br/>migrate deploy, seed (failure logged), exec node<br/>healthcheck GET /health, restart unless-stopped"]
  CS["credit-service :8004<br/>migrate deploy, seed via user-service login (failure logged), exec node<br/>healthcheck GET /health, restart unless-stopped"]
  NS["notification-service :8005<br/>migrate deploy, exec node (no seed)<br/>healthcheck GET /ready, restart unless-stopped"]
  DZU["debezium-user<br/>no healthcheck, restart unless-stopped"]
  DZO["debezium-order<br/>no healthcheck, restart unless-stopped"]
  DZC["debezium-credit<br/>no healthcheck, restart unless-stopped"]
  SA["student-app :5173<br/>nginx serving built assets<br/>healthcheck wget 127.0.0.1:5173/"]
  AP["admin-portal :5174<br/>nginx serving built assets<br/>healthcheck wget 127.0.0.1:5174/admin/"]
  GW["api-gateway nginx :80<br/>starts only when all seven are healthy"]
  PG -->|healthy| US
  PG -->|healthy| SS
  PG -->|healthy| OS
  MQ -->|healthy| OS
  PG -->|healthy| CS
  MQ -->|healthy| CS
  US -->|healthy| CS
  PG -->|healthy| NS
  MQ -->|healthy| NS
  PG -->|healthy| DZU
  MQ -->|healthy| DZU
  US -->|healthy| DZU
  PG -->|healthy| DZO
  MQ -->|healthy| DZO
  OS -->|healthy| DZO
  PG -->|healthy| DZC
  MQ -->|healthy| DZC
  CS -->|healthy| DZC
  US -->|healthy| GW
  SS -->|healthy| GW
  OS -->|healthy| GW
  CS -->|healthy| GW
  NS -->|healthy| GW
  SA -->|healthy| GW
  AP -->|healthy| GW
```

Every `depends_on` in `docker-compose.yml` uses `condition: service_healthy`, so a container starts only after its dependencies answer their probe, and the gateway last of all. The two apps depend on nothing. `user-service` and `supplier-service` wait only for `postgres`; `order-service`, `credit-service` and `notification-service` also wait for `rabbitmq`. The Credit Service waits for a healthy User Service because its seed logs in as the seeded accounts to read their ids (`USER_SERVICE_URL`). Each Debezium container waits for `postgres`, `rabbitmq` and the healthy service that owns its outbox table (whose `migrate deploy` has created the table by then); the gateway does not wait for any Debezium container.

All backend `CMD`s have the shape `/app/node_modules/.bin/prisma migrate deploy --schema prisma/schema.prisma && [seed] && exec node dist/index.js`, run as the image's `node` user with `init: true` so SIGTERM reaches the process; order and credit wrap the seed in `( ... || echo ... )` so a seed failure does not stop the container, user and supplier do not (their seeds must succeed), notification has no seed. The order seed inserts four sample `OPEN` orders only when `SEED_SAMPLE_ORDERS=true` (the Compose default). order, credit and notification, the three that exit on a broker failure, carry `restart: unless-stopped`, as do the three Debezium containers. All service healthchecks run every 5 s with 10 retries after a 10 s start period; user, supplier and notification probe `/ready` (database and, for notification, the bound consumer), while order and credit probe `/health` (process up). order and credit also expose `/ready` (database answers and consumer bound) but Compose probes their `/health`.

## Gateway routes (`gateway/nginx.conf`)

| Path | Upstream |
|---|---|
| `/api/auth/` | user-service |
| `/api/users`, `/api/users/` | user-service |
| `/api/suppliers`, `/api/suppliers/` | supplier-service |
| `/api/orders`, `/api/orders/` | order-service |
| `/api/credits/escrow` (and anything under it) | 403 from nginx; the escrow operations have no HTTP route any more |
| `/api/credits`, `/api/credits/` | credit-service |
| `/api/notifications`, `/api/notifications/` | notification-service |
| `/api/health/<service>/health`, `/api/health/<service>/ready` | proxies to `/health` and `/ready` of `user`, `supplier`, `order`, `credit` or `notification` (PR #159) |
| `/ws/` | notification-service root path; WebSocket upgrade; 86400 s read and send timeout |
| `/admin` | 301 to `/admin/` |
| `/admin/` | admin-portal |
| `/images/` | static files from `data/images/` mounted into the gateway container (`expires 7d`, no access log) |
| any other `/api` or `/api/...` | 404 from nginx |
| `/` | student-app |

### A request through the gateway

```mermaid
sequenceDiagram
  actor B as Browser
  participant GW as api-gateway nginx :80
  participant S as service (for example order-service :8003)
  participant A as authMiddleware (@campus-errand/auth)
  participant H as route handler
  B->>GW: POST /api/orders/:id/accept, Authorization: Bearer token
  GW->>GW: longest-prefix location match: /api/orders/ to order_service_upstream
  GW->>S: proxy_pass, headers Host, X-Real-IP, X-Forwarded-For (the Authorization header passes through untouched)
  S->>A: every /api route
  A->>A: verify Ed25519 signature with JWT_PUBLIC_KEY, iss, aud, exp, claims
  alt no token, expired, or invalid
    A-->>B: 401 MISSING_TOKEN, TOKEN_EXPIRED or INVALID_TOKEN (passed back through nginx)
  else valid
    A->>H: res.locals.auth = {userId, sessionId, role, username}
    H-->>B: the handler's response
  end
  B->>GW: GET /api/anything-else
  GW-->>B: 404 from nginx (location /api/ and = /api return 404)
  B->>GW: POST /api/credits/escrow/reserve
  GW-->>B: 403 from nginx (location /api/credits/escrow)
```

```mermaid
sequenceDiagram
  actor B as Browser
  participant GW as api-gateway nginx :80
  participant NS as notification-service :8005
  B->>GW: GET /ws/ with Upgrade: websocket
  GW->>NS: proxy_pass to the service root path (/), proxy_http_version 1.1,<br/>Upgrade and Connection upgrade headers, Host, X-Real-IP
  note over GW,NS: proxy_read_timeout and proxy_send_timeout 86400 s, so an idle socket is not cut by nginx for a day
  NS-->>B: 101 Switching Protocols
  B->>NS: AUTH frame, then the session in the Notification Service page
```

`gateway/nginx.conf` only routes. Each API location (`/api/auth/`, `/api/users/` and `= /api/users`, `/api/suppliers/` and `/api/suppliers`, `/api/orders/` and `/api/orders`, `/api/credits/` and `= /api/credits`, `/api/notifications/` and `= /api/notifications`, and `/api/health/<service>/health` and `/api/health/<service>/ready`) proxies to one upstream of one container and sets `Host`, `X-Real-IP` and `X-Forwarded-For`; there is no token check, rate limit or TLS in the file. `location /api/credits/escrow` returns 403 before the credit proxy is reached. Any other `/api` path hits `location = /api` or `location /api/` and gets a 404 from nginx itself, so an unknown API path never reaches a frontend container. `/admin` redirects (301) to `/admin/`, which proxies to the admin portal; `/images/` is an `alias` to the mounted `data/images/` folder; everything else (`location /`) goes to the student app; both frontend locations also pass `Upgrade` headers for Vite's dev client. Authentication happens inside each service through `authMiddleware` from `packages/auth` (see [[Authentication and Roles]]).

## Synchronous calls between services

| Caller | Callee | Call | When | Failure handling |
|---|---|---|---|---|
| order-service | supplier-service | `GET /api/suppliers/:id`, 4 s timeout | Before creating an order | 404 or 400 → order 400 (supplier does not exist); inactive supplier → 400; other status or network error → order 503 |
| credit-service seed | user-service | `POST /api/auth/login`, then `POST /api/auth/logout` | Container start, to read the seeded users' ids | Seed failure is logged; the service still starts |

The escrow reserve is no longer an HTTP call: `POST /api/credits/escrow/reserve` was removed from the Credit Service when reservation moved to the asynchronous saga (Approach B2, issue #42); `/api/credits/escrow` answers 403 at the gateway and the Credit Service has no such route (404). Credits are reserved by the Credit Service when it consumes `order.reservation.requested` (next section).

### Order creation: the reservation saga (Approach B2)

1. Validate the body; the requester id comes from the access token.
2. Look up the supplier (table above).
3. Generate the order id, `orderCode` (`ORD-` + 8 hex characters) and `expiresAt` (`durationMinutes`, default 30, 30–1440).
4. In one database transaction in `order_db`: insert the order as `PENDING` and an `order.reservation.requested` outbox row (`eventId` = `correlationId` = the order id; payload `orderId`, `requesterId`, `rewardCredits`).
5. Answer `202 Accepted` with the `PENDING` `OrderDTO` and `Location: /api/orders/{id}`. The client polls `GET /api/orders/{id}`.
6. `debezium-order` publishes the outbox row to `campus.events` → `credit-service.events`. The Credit Service consumes it in one `Serializable` transaction: it records the event in `processed_credit_events`, then either holds `rewardCredits` (`available_credits -= amount`, `escrow_credits += amount`, `credit_escrows` `RESERVED`, `credit_transactions` `ESCROW_HOLD`) and writes `credit.reservation.succeeded` to `credit_outbox_events`, or, on insufficient credits or a closed reservation, rolls the attempt back to a savepoint and writes `credit.reservation.failed` with `reason`.
7. `debezium-credit` publishes that row to `campus.events` → `order-service.events`. The Order Service consumer (`messaging/reservation.consumer.ts`) applies the result in one transaction, after `SELECT … FOR UPDATE` on the order row: `failed` → `REJECTED` with `rejectionReason`; `succeeded` before `expiresAt` → `OPEN` plus an `order.created` outbox row; `succeeded` after `expiresAt` → `EXPIRED` plus an `order.expired` outbox row (the Credit Service refunds the hold from it). A result for an order that is no longer `PENDING` is an idempotent no-op; a result whose `requesterId` or `rewardCredits` do not match the row is a permanent failure (dead-lettered).

`PENDING` and `REJECTED` orders are visible only to their requester and to admins (`GET /api/orders/:id` → 403 otherwise; `GET /api/orders` hides other users' rows in those states), and neither the requester nor an admin can cancel a `PENDING` order (409).

### An errand end to end

```mermaid
sequenceDiagram
  actor Req as Requester (alice)
  actor Cour as Courier (bob)
  participant OS as order-service
  participant SS as supplier-service
  participant DZ as debezium-order / debezium-credit
  participant MQ as RabbitMQ campus.events
  participant CS as credit-service
  participant NS as notification-service
  Req->>OS: POST /api/orders (reward 10)
  OS->>SS: GET /api/suppliers/:id
  SS-->>OS: active supplier
  OS->>OS: one transaction: INSERT orders PENDING, INSERT outbox order.reservation.requested
  OS-->>Req: 202 PENDING, Location /api/orders/:id
  DZ-)MQ: order.reservation.requested (debezium-order, from the WAL)
  MQ-)CS: credit-service.events
  CS->>CS: one Serializable transaction: escrow row RESERVED, alice available 90, escrow 10,<br/>processed event marker, outbox credit.reservation.succeeded
  DZ-)MQ: credit.reservation.succeeded (debezium-credit, from the WAL)
  MQ-)OS: order-service.events
  OS->>OS: FOR UPDATE, PENDING to OPEN, INSERT outbox order.created
  Req->>OS: GET /api/orders/:id (polling)
  OS-->>Req: 200 OPEN
  DZ-)MQ: order.created
  MQ-)NS: acknowledged, no notification
  Cour->>OS: POST /api/orders/:id/accept
  OS-->>Cour: 200 ACCEPTED
  DZ-)MQ: order.accepted (courierUsername bob)
  MQ-)NS: ORDER_ACCEPTED stored
  NS-)Req: WebSocket NOTIFICATION: bob accepted your errand and will pick the items up next.
  Cour->>OS: POST /api/orders/:id/pickup
  OS-->>Cour: 200 IN_TRANSIT
  DZ-)MQ: order.in_transit
  MQ-)NS: ORDER_PICKED_UP stored
  NS-)Req: NOTIFICATION: Your courier has the items and is on the way.
  Cour->>OS: POST /api/orders/:id/deliver
  OS-->>Cour: 200 DELIVERED
  DZ-)MQ: order.delivered
  MQ-)NS: ORDER_DELIVERED stored
  NS-)Req: NOTIFICATION: Review the delivery and confirm it.
  Req->>OS: POST /api/orders/:id/complete
  OS-->>Req: 200 COMPLETED
  DZ-)MQ: order.completed
  MQ-)CS: settle: alice escrow 0, bob available +10, total earned +10
```

Only one call in the whole lifecycle is synchronous across services (the supplier lookup at creation). The credit hold, the courier's payout and every notification travel as events through an outbox table, a Debezium container and the broker, so a service that is down catches up when it returns instead of failing the user's request; a freshly posted errand stays `PENDING` until the Credit Service has answered. Cancel (requester, from `OPEN` or `ACCEPTED`) and expiry follow the same shape with `order.cancelled` / `order.expired` and a refund in the Credit Service.

### Cancel and refund end to end

```mermaid
sequenceDiagram
  actor Req as Requester (alice)
  actor Cour as Courier (bob)
  participant OS as order-service
  participant DZ as debezium-order
  participant MQ as campus.events
  participant CS as credit-service
  participant NS as notification-service
  Req->>OS: POST /api/orders/:id/cancel (order ACCEPTED by bob)
  OS->>OS: one transaction: requester matches, status OPEN or ACCEPTED,<br/>UPDATE status = CANCELLED, version + 1 (courier_id kept)<br/>WHERE id, status, version, requester_id, then INSERT outbox order.cancelled
  OS-->>Req: 200 CANCELLED (courierId kept)
  DZ-)MQ: order.cancelled {orderId, orderCode, requesterId, rewardCredits 10}
  MQ-)CS: credit-service.events
  CS->>CS: escrow row RESERVED to REFUNDED, alice escrow 10 to 0, available 90 to 100, ledger ESCROW_REFUND
  MQ-)NS: notification-service.events
  NS->>NS: toNotification returns null for order.cancelled, ack, no row, no push
  note over Cour: nothing is pushed to bob, the cancelled errand moves to his activity history
```

`handleCancelOrder` in `order.service.ts` builds the event before the write, and `cancelOrder` in `order.repository.ts` refuses `PENDING` (409, reservation still pending), `IN_TRANSIT`, `DELIVERED` and `COMPLETED` (409 "already been picked up or completed") and the terminal `CANCELLED` / `EXPIRED` / `REJECTED` states (409), and checks `requesterId` (403). The conditional update preserves `courier_id` (along with `accepted_at` and `courier_contact_note`), so an `ACCEPTED` errand cancelled by its requester becomes `CANCELLED` (not `OPEN`) and remains visible in that courier's activity `history` (PR #165). The same `order.cancelled` payload is produced by `POST /:id/admin/cancel`, which may also cancel `IN_TRANSIT` and `DELIVERED` orders but, like the requester, not a `PENDING` one. Any order cancelled by its requester or an admin while a courier held it stays in that courier's activity `history` (`getUserActivity`, #157, #165).

The courier learns nothing from the system: the Notification Service maps `order.cancelled` to no notification (`notifications/events.ts`), and the Credit Service never touches the courier's wallet on a refund (`credits/service.ts`, `refund`).

### Expiry end to end

```mermaid
sequenceDiagram
  actor Cour as Courier
  participant OS as order-service
  participant SW as expiry sweeper
  participant DZ as debezium-order
  participant MQ as campus.events
  participant CS as credit-service
  participant NS as notification-service
  note over OS: expiresAt of an OPEN order passes
  Cour->>OS: GET /api/orders
  OS-->>Cour: list WHERE status = OPEN AND expires_at greater than now, the order is absent
  Cour->>OS: POST /api/orders/:id/accept
  OS-->>Cour: 409 Order has expired and can no longer be accepted
  SW->>OS: tick (every 30 s): SELECT up to 50 OPEN orders WHERE expires_at at or before now
  SW->>OS: per order, one transaction: UPDATE status = EXPIRED, version + 1 WHERE id AND status = OPEN,<br/>INSERT outbox order.expired {orderId, orderCode, requesterId, rewardCredits}
  DZ-)MQ: order.expired
  MQ-)CS: refund: escrow RESERVED to REFUNDED, requester escrow minus amount, available plus amount
  MQ-)NS: ack, no notification (toNotification returns null)
```

Before the sweeper runs, the order is already invisible and unacceptable: `listOrders` adds `expiresAt > now` to the default and `OPEN` filters, and `acceptOrder` checks `expiresAt <= now` before the conditional update (`order.repository.ts`). `handleExpireDueOrders` then matches on `status = 'OPEN'` only, so an order accepted or cancelled in the gap is skipped. A `PENDING` order whose reservation succeeds after `expiresAt` is expired by the reservation consumer instead (previous section). The refund in the Credit Service is the same `refund` path as for `order.cancelled`; the requester is not notified.

## Events

Broker: vhost `campus`; durable topic exchange `campus.events`; routing key = `eventType`. Every message is JSON with `eventId` (UUID), `eventType` and `timestamp` (ISO-8601 UTC). All three producers are Debezium containers publishing the outbox row's `payload` column as the message body (bare JSON, no Kafka Connect schema envelope). Field definitions: [`packages/common-dtos/src/index.ts`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/packages/common-dtos/src/index.ts) section 5.

| Routing key | Written by | Fields beyond the base | order-service | credit-service | notification-service |
|---|---|---|---|---|---|
| `user.registered` | user-service (`POST /api/auth/register`) | `userId, email, initialGrant` (100) | not bound | Create the wallet with the grant | not bound |
| `order.reservation.requested` | order-service (`POST /api/orders`) | `correlationId, orderId, requesterId, rewardCredits` | not bound | Reserve the escrow, then write `credit.reservation.succeeded` or `failed` | not bound |
| `credit.reservation.succeeded` | credit-service | `correlationId, orderId, requesterId, rewardCredits` | `PENDING` → `OPEN` (+ `order.created`), or `PENDING` → `EXPIRED` (+ `order.expired`) if past the deadline | not bound | not bound |
| `credit.reservation.failed` | credit-service | as succeeded plus `reason` | `PENDING` → `REJECTED` (saves `rejection_reason`) | not bound | not bound |
| `order.created` | order-service (reservation confirmed) | `orderId, orderCode, requesterId, rewardCredits, campusZone, expiresAt` | not bound | not bound | Acknowledged, no notification |
| `order.accepted` | order-service | `orderId, orderCode, requesterId, courierId, courierUsername?` | not bound | not bound | `ORDER_ACCEPTED` |
| `order.in_transit` | order-service (`/pickup`) | as accepted (`orderCode` optional in the DTO) | not bound | not bound | `ORDER_PICKED_UP` |
| `order.delivered` | order-service | as accepted | not bound | not bound | `ORDER_DELIVERED` |
| `order.completed` | order-service | `orderId, orderCode?, requesterId, courierId, rewardCredits` | not bound | Settle the escrow to the courier | Acknowledged, no notification |
| `order.cancelled` | order-service | `orderId, orderCode?, requesterId, rewardCredits` | not bound | Refund the escrow | Acknowledged, no notification |
| `order.expired` | order-service (sweeper, late reservation) | as cancelled | not bound | Refund the escrow | Acknowledged, no notification |

Courier unassign (`POST /api/orders/:id/unassign`) and admin unassign (`POST /api/orders/:id/admin/unassign`) publish no event.

### Broker topology

`definitions.json` declares the vhost, the users, their permissions and topic permissions, `campus.events` (topic), `campus.events.dlx` (direct), the `credit-service.events` and `order-service.events` quorum queues with their dead-letter arguments, and their bindings. The Notification Service declares its own queue at start-up; every consumer also (re)declares its queue, dead-letter exchange, dead-letter queue and bindings through `startRabbitConsumer` in `packages/messaging/src/index.ts`.

```mermaid
flowchart LR
  DZU["debezium-user (user_db outbox)<br/>account user_service"] -->|"user.registered"| X{{"campus.events<br/>topic exchange, durable"}}
  DZO["debezium-order (order_db outbox)<br/>account order_service"] -->|"order.reservation.requested<br/>and the seven order.* keys"| X
  DZC["debezium-credit (credit_db outbox)<br/>account credit_service"] -->|"credit.reservation.succeeded / failed"| X
  X -->|"user.registered, order.reservation.requested,<br/>order.completed, order.cancelled, order.expired"| CQ["credit-service.events<br/>quorum"]
  X -->|"credit.reservation.succeeded / failed"| OQ["order-service.events<br/>quorum"]
  X -->|"order.* (all seven)"| NQ["notification-service.events<br/>quorum"]
  CQ --> CC["credit-service consumer"]
  OQ --> OC["order-service consumer"]
  NQ --> NC["notification-service consumer"]
  CC -->|"transient or infrastructure failure: sleep 5 s, requeue"| CQ
  OC -->|"transient or infrastructure failure: sleep 5 s, requeue"| OQ
  NC -->|"transient failure: sleep 2 s, requeue"| NQ
  CC -->|"permanent, or x-delivery-count at 5"| CDLX{{"campus.events.dlx<br/>direct"}} --> CDQ["credit-service.events.dlq"]
  OC -->|"permanent, or x-delivery-count at 5"| ODLX{{"order-service.events.dlq<br/>direct exchange"}} --> ODQ["order-service.events.dlq"]
  NC -->|"permanent, or x-delivery-count at 30"| NDLX{{"notification-service.events.dlx<br/>direct"}} --> NDQ["notification-service.events.dlq"]
```

Producers only ever publish to `campus.events`; each account's topic permission allows exactly the keys its outbox carries (`user_service`: `user.registered`; `order_service`: `order.reservation.requested` and the seven `order.*` keys; `credit_service`: the two `credit.reservation.*` keys). There are no retry queues: a failed delivery is requeued in place and RabbitMQ's quorum queue counts the redeliveries in the `x-delivery-count` header.

| Queue (`x-queue-type: quorum`) | Bound to `campus.events` with | Requeue delay × limit | Dead letter |
|---|---|---|---|
| `credit-service.events` | `user.registered`, `order.reservation.requested`, `order.completed`, `order.cancelled`, `order.expired` | 5 s × 5 (`CREDIT_RETRY_DELAY_MS`, `CREDIT_RETRY_LIMIT`) | exchange `campus.events.dlx` → queue `credit-service.events.dlq` |
| `order-service.events` | `credit.reservation.succeeded`, `credit.reservation.failed` | 5 s × 5 (`ORDER_RETRY_DELAY_MS`, `ORDER_RETRY_LIMIT`) | exchange `order-service.events.dlq` (direct) → queue `order-service.events.dlq` |
| `notification-service.events` | the seven `order.*` keys | 2 s × 30 (`NOTIFICATION_RETRY_DELAY_MS`, `NOTIFICATION_RETRY_LIMIT`) | exchange `notification-service.events.dlx` → queue `notification-service.events.dlq` |

Consumer behaviour (`startRabbitConsumer`, shared by the three services): one `rabbitmq-client` connection, prefetch 1, concurrency 1, the queue declared as `x-queue-type: quorum` with `x-dead-letter-exchange` and `x-dead-letter-routing-key`. A handler error is classified by the service's `classify` callback: **permanent** (invalid event, business conflict, and for credit also Prisma constraint and value errors) returns `DROP` (`basic.nack` without requeue) and RabbitMQ dead-letters the message at once; **infrastructure** (`isInfrastructureFailure`: Prisma `P1001`… and PostgreSQL connection or serialization codes, `ECONNREFUSED` and the like; order and credit only) sleeps `retryDelayMs` and returns `REQUEUE` regardless of the count; **transient** (anything else) does the same while `x-delivery-count < retryLimit`, then `DROP`. The sleep happens inside the handler while the single prefetch slot is held, so the queue does not drain during a retry. A broker or channel `error` makes `onFatal` run: all three services exit with code 1 and Compose restarts them (`restart: unless-stopped`).

| Broker account | Writes | Reads |
|---|---|---|
| `user_service` (used by debezium-user) | `campus.events`, routing key `user.registered` only | nothing |
| `order_service` (used by order-service and debezium-order) | `campus.events` with `order.reservation.requested` and the seven `order.*` keys; its own `order-service.events*` resources; the default exchange | `credit.reservation.succeeded`, `credit.reservation.failed` |
| `credit_service` (used by credit-service and debezium-credit) | `campus.events` with `credit.reservation.succeeded` / `failed`; `campus.events.dlx`; its `credit-service.events*` resources; the default exchange | `user.registered`, `order.reservation.requested`, `order.completed`, `order.cancelled`, `order.expired` |
| `notification_service` | its `notification-service.events*` resources, the default exchange; nothing on `campus.events` | the seven `order.*` keys |
| `campus_admin` | administrator; management UI login `campus_admin` / `campus-admin-dev` | all |
| `credit_test` | `credit-test.*` resources, default exchange (messaging test suites and the CI Credit CDC container) | `credit-test.*` |

## Transactional outbox

Three services write their events in the same database transaction as the business row; none of them publishes. Three Debezium Server containers, one per database, tail the outbox tables through PostgreSQL logical replication (`pgoutput`) and publish each inserted row to `campus.events` with the Outbox Event Router (`io.debezium.transforms.outbox.EventRouter`, routing key = the row's `event_type`, body = the `payload` column expanded as JSON).

```mermaid
sequenceDiagram
  participant H as service request handler or consumer
  participant DB as the service's database
  participant WAL as PostgreSQL WAL (wal_level=logical)
  participant DZ as debezium-<service> (pgoutput slot + publication on the outbox table)
  participant MQ as campus.events
  H->>DB: BEGIN, write the business rows, INSERT outbox row {id, event_type, payload, status PENDING}, COMMIT
  DB->>WAL: the committed insert
  WAL-)DZ: change event for the outbox table
  DZ->>DZ: EventRouter: routing key = event_type, body = payload (expanded JSON)
  DZ-)MQ: publish to campus.events (routingKeyFromTopicName)
  DZ->>DZ: offsets flushed to /debezium/data/offsets.dat (flush interval 0)
  note over DB: the row's status column stays PENDING: nothing updates it any more
```

| | user-service (`debezium-user`) | order-service (`debezium-order`) | credit-service (`debezium-credit`) |
|---|---|---|---|
| Table | `outbox_events` in `user_db` | `outbox_events` in `order_db` | `credit_outbox_events` in `credit_db` |
| Written with | the new user row, same transaction (`auth-repository.ts`, `createUser`) | every order state change except courier/admin unassign, same transaction | the reservation result, in the same `Serializable` transaction as the hold and the processed-event marker |
| Properties file | `docker/debezium/user.properties` | `docker/debezium/application.properties` | `docker/debezium/credit.properties` |
| Replication slot / publication | `debezium_user` / `dbz_user_publication`, topic prefix `campus_user` | Debezium defaults (`debezium` / `dbz_publication`), topic prefix `campus` | `debezium_credit` / `dbz_credit_publication`, topic prefix `campus_credit` |
| EventRouter key field | `id` (the table has no aggregate column) | `aggregate_id` | `aggregate_id` (= `orderId`) |
| Route topic | `(.*)` → `$1` | `\\${routedByValue}` (escaped twice so the literal placeholder reaches the SMT; PR #155) | `(.*)` → `$1` |
| Initial snapshot | only rows with `status = 'PENDING'` (`snapshot.select.statement.overrides`) | the whole table (no override) | only rows with `status = 'PENDING'` |
| Broker account | `user_service` | `order_service` | `credit_service` |
| Offsets volume | `debezium_user_data` | `debezium_data` | `debezium_credit_data` |
| On broker failure | the container keeps its offset in the volume and resends from the WAL when the broker is back; the PostgreSQL slot retains the WAL until then | same | same |

Rows are never updated after the insert: the `status` column stays `PENDING` in all three tables, and the former `DELIVERED` / `FAILED` / `retry_count` bookkeeping has no writer on `main` (the polling relays were removed by PR #156). Consumers deduplicate on `eventId`: the Credit Service in `processed_credit_events` (an `eventId` seen again with a different payload fingerprint is a permanent conflict), the Notification Service by the unique `notifications.event_id`, the Order Service by the conditional `status = 'PENDING'` transition.

## Failure cases

What the system does when a dependency is unavailable, drawn from the code on main @ 7c43af1.

### When the broker is down

```mermaid
sequenceDiagram
  actor Req as Requester
  participant US as user-service
  participant OS as order-service
  participant DB as order_db
  participant DZ as debezium-user / order / credit
  participant MQ as RabbitMQ
  participant CS as credit-service
  participant NS as notification-service
  note over MQ: broker unreachable
  MQ--xOS: connection error
  OS->>OS: onFatal: shutdown, exit code 1
  MQ--xCS: connection error
  CS->>CS: onFatal: exit code 1
  MQ--xNS: connection error
  NS->>NS: process.exit(1)
  note over OS,NS: Compose restart: unless-stopped, the three containers restart until the broker answers
  note over Req: while order-service is restarting, every /api/orders call fails at the gateway (502)
  note over US: unaffected: no broker connection, registrations keep committing outbox rows
  note over DZ: cannot publish, keep their offsets, restart under unless-stopped
  note over MQ: broker back
  OS->>MQ: consumer re-bound, /ready true
  Req->>OS: POST /api/orders
  OS->>DB: INSERT orders PENDING, INSERT outbox order.reservation.requested
  OS-->>Req: 202 PENDING
  DZ-)MQ: outbox rows from the WAL, oldest first
  MQ-)CS: order.reservation.requested
  DZ-)MQ: credit.reservation.succeeded (debezium-credit)
  MQ-)OS: PENDING to OPEN
```

The Order Service is not independent of the broker: `startReservationConsumer` runs before the HTTP server starts, and a connection or channel `error` after start calls `shutdown(true)`, so the container exits and Compose restarts it (`restart: unless-stopped`). While it is down, orders cannot be created or advanced. The Credit Service's HTTP routes go down with its consumer in the same way. The User Service keeps serving: it has no broker connection, and its `user.registered` rows wait in `user_db.outbox_events` until `debezium-user` can publish again. Each Debezium container stores its replication offset in its own volume and resends unpublished outbox rows once the broker is back; the PostgreSQL replication slot retains the WAL until then.

### When the Credit Service is down at creation

```mermaid
sequenceDiagram
  actor Req as Requester
  participant OS as order-service
  participant SS as supplier-service
  participant DB as order_db
  participant MQ as campus.events
  participant CS as credit-service
  Req->>OS: POST /api/orders
  OS->>SS: GET /api/suppliers/:id
  SS-->>OS: active supplier
  OS->>DB: INSERT orders PENDING, INSERT outbox order.reservation.requested
  OS-->>Req: 202 PENDING (the Credit Service is not on the request path)
  MQ->>MQ: order.reservation.requested waits in the durable credit-service.events queue
  Req->>OS: GET /api/orders/:id
  OS-->>Req: 200 PENDING (the student app keeps polling)
  note over CS: Credit Service back
  MQ-)CS: order.reservation.requested
  alt enough credits
    CS-)MQ: credit.reservation.succeeded (via credit_outbox_events and debezium-credit)
    MQ-)OS: PENDING to OPEN if expiresAt is still ahead, else EXPIRED plus order.expired (refund)
  else insufficient credits
    CS-)MQ: credit.reservation.failed {reason}
    MQ-)OS: PENDING to REJECTED, rejectionReason stored
  end
  Req->>OS: GET /api/orders/:id
  OS-->>Req: 200 OPEN, REJECTED or EXPIRED
```

Nothing fails synchronously: the request succeeds with `202` and the order waits as `PENDING`. If the Credit Service is away for longer than the errand's `durationMinutes`, a late `credit.reservation.succeeded` turns the order `EXPIRED` and the hold is refunded through `order.expired` (`applyReservationResult` in `order.repository.ts`). There is no compensating-refund path written by the Order Service any more, because no hold is taken before the order row exists.

### When a Debezium container is down

The owning service is unaffected (none of them checks for Debezium): rows accumulate in the outbox table and in the retained WAL of the replication slot, and the container publishes them, oldest first, when it is back (`restart: unless-stopped`). Until then the dependent step does not happen: a new order stays `PENDING` without `debezium-order` or `debezium-credit`, and a new account gets no wallet without `debezium-user`.

### When the Supplier Service is down at creation

`handleGetSupplier` in `clients/supplier.client.ts` makes one attempt with `AbortSignal.timeout(4000)`; a network error or a non-404/400 failure status is reported as `unavailable`, and `handleCreateOrder` answers 503 "Supplier service is temporarily unavailable". Nothing is written.

### A poison message

A message that fails parsing or validation in any consumer (`InvalidNotificationEvent`, `InvalidCreditEvent`, `OrderValidationError`) is classified permanent and dead-lettered at once with RabbitMQ's `x-death` / `x-first-death-*` headers; the next message is consumed. Messages in a `.dlq` queue stay there; nothing replays them automatically.

## Cross-service rules

- Each service owns its tables through its own Prisma migrations and connects with its own PostgreSQL role (`<name>_svc`); `CONNECT` is revoked from `PUBLIC` on every database, so one service's role cannot open another's database. There are no cross-database foreign keys; user, supplier and order ids held by another service are logical references. The Debezium containers connect as the `postgres` superuser.
- `packages/common-dtos` is the contract between services and apps (DTOs, request bodies, event payloads); `packages/auth` is the shared token-verification middleware; `packages/messaging` is the shared quorum-queue consumer (`startRabbitConsumer`), failure classification helper and confirm-mode publisher (`createRabbitPublisher`, used by the messaging test suites) on `rabbitmq-client`. The User Service does not depend on `packages/messaging`.
- Each service generates its Prisma client into `src/generated/prisma` from `prisma/schema.prisma` and exposes it through `src/database/client.ts`; `config.ts` loads the workspace `.env` and then the repository root `.env`, and maps `<SERVICE>_DATABASE_URL` to `DATABASE_URL` when the latter is unset.
- Backends run `exec node dist/index.js` as PID 1 with `init: true`, as the base image's non-root user, from multi-stage Dockerfiles.

Repository documentation: [`README.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/README.md); the code is the source of truth (`docker-compose.yml`, `gateway/nginx.conf`, `docker/debezium/`, `docker/rabbitmq/definitions.json`, `packages/common-dtos/src/index.ts`). All routes: [[Services]]. Schemas: [[Data Model]].
