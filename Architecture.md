<!--
AI Assistance Disclosure:
Tool: Antigravity (model: Gemini 3.1 Pro), date: 2026-10-21
Scope: Synced with main @ 3fd1921 (PR #153) after consolidating repository docs/ into the Wiki: updated for the Approach B2 asynchronous reservation saga (202 PENDING -> OPEN/REJECTED), Debezium CDC outbox for order_db, credit_outbox_events polling relay, @campus-errand/messaging quorum queues with x-delivery-count, per-service PostgreSQL roles, PICKED_UP status, and removed broken links to deleted docs/ files.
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

State on main @ 3fd1921 (2026-10-21). Database-per-service microservices in an npm-workspaces monorepo: five Node + Express + TypeScript services, each with Prisma on its own PostgreSQL 16 database and dedicated least-privilege DB role; two React + Vite + Tailwind apps; nginx as the single ingress; RabbitMQ 3.13 (quorum queues) and Debezium Server 2.7 (PostgreSQL WAL CDC) for domain events. Every service is real; none is a mock.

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
  DBZ["debezium<br/>CDC outbox router"]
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
  US -.->|user.registered| MQ
  ODB -.->|"pgoutput WAL"| DBZ
  DBZ -.->|"order.*"| MQ
  CS -.->|"credit.reservation.*"| MQ
  MQ -.-> OS
  MQ -.-> CS
  MQ -.-> NS
  US --> UDB
  SS --> SDB
  OS --> ODB
  CS --> CDB
  NS --> NDB
```

Solid arrows are HTTP; dotted arrows are asynchronous event streams (PostgreSQL WAL CDC and RabbitMQ messages). Every service verifies access tokens itself with the public key through `@campus-errand/auth`; only the User Service holds the private key.

## Components

| Component | Port | Database | Detail |
|---|---|---|---|
| user-service | 8001 | `user_db`: `users`, `sessions`, `outbox_events` | Registration, login, refresh sessions, profile, admin user management; publishes `user.registered` through an outbox polling relay. [[User Service]] |
| supplier-service | 8002 | `supplier_db`: `suppliers` | Supplier directory, admin CRUD, 21 seeded rows. [[Supplier Service]] |
| order-service | 8003 | `order_db`: `orders`, `outbox_events` | Errand lifecycle, asynchronous reservation saga (`PENDING` → `OPEN` / `REJECTED`), single-winner accept, expiry sweeper, admin interventions; writes eight `order.*` events to `outbox_events` (tailed by Debezium CDC) and consumes `credit.reservation.*`. [[Order Service]] |
| credit-service | 8004 | `credit_db`: `credit_wallets`, `credit_transactions`, `credit_grants`, `credit_escrows`, `processed_credit_events`, `credit_outbox_events` | Wallets and ledger; consumes `user.registered`, `order.reservation.requested`, `order.completed`, `order.cancelled`, `order.expired` and publishes `credit.reservation.succeeded` / `credit.reservation.failed` through `credit_outbox_events`. [[Credit Service]] |
| notification-service | 8005 | `notification_db`: `notifications` | Stores notifications from order events, pushes them over an authenticated WebSocket, REST list and mark-read. [[Notification Service]] |
| debezium | — | — | `quay.io/debezium/server:2.7`; tails `order_db.public.outbox_events` via PostgreSQL `pgoutput` logical replication and publishes `order.*` events to `campus.events`. |
| student-app | 5173 | — | Built static assets served by nginx inside the container; calls the APIs through the gateway. [[Frontend Apps]] |
| admin-portal | 5174 | — | Same; served under `/admin/` through the gateway. |
| api-gateway | 80 | — | nginx routing only; it does not check tokens. Blocks legacy `/api/credits/escrow/reserve` with `403`. Starts after every app and service healthcheck passes. |
| postgres | 5432 | — | Runs with `-c wal_level=logical`; `docker/postgres-init/01-init-databases.sql` creates the five databases and dedicated per-service roles (`user_svc`, `supplier_svc`, `order_svc`, `credit_svc`, `notification_svc`) with `PUBLIC` connect privileges revoked. |
| rabbitmq | 5672 (AMQP), 15672 (management) | — | Users, vhost, permissions and the two shared exchanges imported from `docker/rabbitmq/definitions.json` at boot. |

### Compose start order

```mermaid
flowchart TD
  PG["postgres 16 (wal_level=logical)<br/>healthcheck pg_isready every 5 s, 5 retries<br/>init: 01-init-databases.sql creates the five databases and per-service roles"]
  MQ["rabbitmq 3.13<br/>healthcheck check_port_connectivity as the rabbitmq user,<br/>every 10 s, 5 retries, 60 s start period<br/>definitions.json: vhost, users, two exchanges"]
  US["user-service :8001<br/>migrate deploy, seed, exec node<br/>healthcheck GET /ready"]
  SS["supplier-service :8002<br/>migrate deploy, seed (21 CSV rows), exec node<br/>healthcheck GET /health"]
  OS["order-service :8003<br/>migrate deploy, seed (failure logged), exec node<br/>healthcheck GET /ready, restart unless-stopped"]
  DBZ["debezium (Debezium Server 2.7)<br/>tails order_db.public.outbox_events via pgoutput<br/>restart unless-stopped"]
  CS["credit-service :8004<br/>migrate deploy, seed via user-service login (failure logged), exec node<br/>healthcheck GET /health, restart unless-stopped"]
  NS["notification-service :8005<br/>migrate deploy, exec node (no seed)<br/>healthcheck GET /ready, restart unless-stopped"]
  SA["student-app :5173<br/>nginx serving built assets<br/>healthcheck wget 127.0.0.1:5173/"]
  AP["admin-portal :5174<br/>nginx serving built assets<br/>healthcheck wget 127.0.0.1:5174/admin/"]
  GW["api-gateway nginx :80<br/>starts only when all seven are healthy"]
  PG -->|healthy| US
  MQ -->|healthy| US
  PG -->|healthy| SS
  PG -->|healthy| OS
  MQ -->|healthy| OS
  PG -->|healthy| DBZ
  MQ -->|healthy| DBZ
  OS -->|healthy| DBZ
  PG -->|healthy| CS
  MQ -->|healthy| CS
  US -->|healthy| CS
  PG -->|healthy| NS
  MQ -->|healthy| NS
  US -->|healthy| GW
  SS -->|healthy| GW
  OS -->|healthy| GW
  CS -->|healthy| GW
  NS -->|healthy| GW
  SA -->|healthy| GW
  AP -->|healthy| GW
```

Every `depends_on` in `docker-compose.yml` uses `condition: service_healthy`, so a container starts only after its dependencies answer their probe, and the gateway last of all. `debezium` waits for `postgres`, `rabbitmq`, and `order-service` (so `order_db.public.outbox_events` is migrated before the logical replication slot attaches). The Credit Service waits for a healthy User Service because its seed logs in as the seeded accounts to read their ids (`USER_SERVICE_URL`).

All backend `CMD`s have the shape `prisma migrate deploy && [seed] && exec node dist/index.js`, run as the image's `node` user with `init: true` so SIGTERM reaches the process; order and credit wrap the seed in `( ... || echo ... )` so a seed failure does not stop the container, user and supplier do not (their seeds must succeed), notification has no seed. `order-service`, `credit-service`, `notification-service` and `debezium` carry `restart: unless-stopped`. All service healthchecks run every 5 s with 10 retries after a 10 s start period; user, order and notification probe `/ready` (database and bound consumer), while supplier and credit probe `/health`.

## Gateway routes (`gateway/nginx.conf`)

| Path | Upstream |
|---|---|
| `/api/auth/` | user-service |
| `/api/users`, `/api/users/` | user-service |
| `/api/suppliers`, `/api/suppliers/` | supplier-service |
| `/api/orders`, `/api/orders/` | order-service |
| `/api/credits/escrow/reserve` | `403` from nginx (legacy synchronous endpoint removed in Approach B2) |
| `/api/credits`, `/api/credits/` | credit-service |
| `/api/notifications`, `/api/notifications/` | notification-service |
| `/ws/` | notification-service root path; WebSocket upgrade; 86400 s read and send timeout |
| `/admin` | 301 to `/admin/` |
| `/admin/` | admin-portal |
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

`gateway/nginx.conf` only routes. Each API location (`/api/auth/`, `/api/users/` and `= /api/users`, `/api/suppliers/` and `/api/suppliers`, `/api/orders/` and `/api/orders`, `/api/credits/` and `= /api/credits`, `/api/notifications/` and `= /api/notifications`) proxies to one upstream of one container and sets `Host`, `X-Real-IP` and `X-Forwarded-For`; there is no token check, rate limit or TLS in the file. Any other `/api` path hits `location = /api` or `location /api/` and gets a 404 from nginx itself, so an unknown API path never reaches a frontend container. `/admin` redirects (301) to `/admin/`, which proxies to the admin portal; everything else (`location /`) goes to the student app; both frontend locations also pass `Upgrade` headers for Vite's dev client. Authentication happens inside each service through `authMiddleware` from `packages/auth` (see [[Authentication and Roles]]).

## Synchronous calls between services

| Caller | Callee | Call | When | Failure handling |
|---|---|---|---|---|
| order-service | supplier-service | `GET /api/suppliers/:id`, 4 s timeout | Before creating an order | 404 or 400 → order 400 (supplier does not exist); inactive supplier → 400; other status or network error → order 503 |
| credit-service seed | user-service | `POST /api/auth/login`, then `POST /api/auth/logout` | Container start, to read the seeded users' ids | Seed failure is logged; the service still starts |

The legacy synchronous `POST /api/credits/escrow/reserve` endpoint was removed when escrow reservation moved to the asynchronous choreography saga (Approach B2, resolving issue #42): `gateway/nginx.conf` returns `403` on `/api/credits/escrow/reserve`, and Credit Service returns `404`.

### Order creation sequence (Approach B2 Asynchronous Reservation Saga)

1. Validate the body; the requester id comes from the access token.
2. Look up the supplier synchronously (`GET /api/suppliers/:id`).
3. Generate the order id and `orderCode` (`ORD-` + 8 hex characters).
4. In one database transaction in `order_db`: insert the order with `status = 'PENDING'` and an `order.reservation.requested` outbox row, then immediately return `202 Accepted` with the `PENDING` order.
5. Debezium CDC tails `order_db.public.outbox_events` and publishes `order.reservation.requested` to `campus.events` → `credit-service.events`.
6. Credit Service consumes `order.reservation.requested` in a `Serializable` transaction:
   - If the requester has sufficient credits, holds `rewardCredits` (`available_credits -= amount`, `escrow_credits += amount`, `credit_escrows` `RESERVED`, `credit_transactions` `ESCROW_HOLD`) and inserts `credit.reservation.succeeded` into `credit_outbox_events`.
   - If the requester has insufficient credits (or a reservation conflict occurs), inserts `credit.reservation.failed` (with `reason`) into `credit_outbox_events`.
7. Credit Service's outbox relay (polling every 1 s) publishes `credit.reservation.succeeded` or `credit.reservation.failed` to `campus.events` → `order-service.events`.
8. Order Service consumes the outcome:
   - On `credit.reservation.succeeded`: if the order is still `PENDING` and `expiresAt > now`, transitions `PENDING → OPEN` and inserts `order.created` into `outbox_events`. If `expiresAt <= now`, transitions `PENDING → EXPIRED` and inserts `order.expired` so Credit Service refunds the hold.
   - On `credit.reservation.failed`: transitions `PENDING → REJECTED` and stores `rejection_reason`.

### An errand end to end

```mermaid
sequenceDiagram
  actor Req as Requester (alice)
  actor Cour as Courier (bob)
  participant OS as order-service
  participant SS as supplier-service
  participant MQ as RabbitMQ campus.events
  participant CS as credit-service
  participant NS as notification-service
  Req->>OS: POST /api/orders (reward 10)
  OS->>SS: GET /api/suppliers/:id
  SS-->>OS: active supplier
  OS-->>Req: 202 PENDING
  OS-)MQ: order.reservation.requested (via Debezium CDC)
  MQ-)CS: reserve escrow in Serializable tx (alice: available 90, escrow 10)
  CS-)MQ: credit.reservation.succeeded (via credit_outbox_events)
  MQ-)OS: transition PENDING to OPEN
  OS-)MQ: order.created
  MQ-)NS: acknowledged, no notification
  Cour->>OS: POST /api/orders/:id/accept
  OS-->>Cour: 200 ACCEPTED
  OS-)MQ: order.accepted (courierUsername bob)
  MQ-)NS: ORDER_ACCEPTED stored
  NS-)Req: WebSocket NOTIFICATION: bob accepted your errand and will pick the items up next.
  Cour->>OS: POST /api/orders/:id/pickup
  OS-->>Cour: 200 IN_TRANSIT
  OS-)MQ: order.in_transit
  MQ-)NS: ORDER_PICKED_UP stored
  NS-)Req: NOTIFICATION: Your courier has the items and is on the way.
  Cour->>OS: POST /api/orders/:id/deliver
  OS-->>Cour: 200 DELIVERED
  OS-)MQ: order.delivered
  MQ-)NS: ORDER_DELIVERED stored
  NS-)Req: NOTIFICATION: Review the delivery and confirm it.
  Req->>OS: POST /api/orders/:id/complete
  OS-->>Req: 200 COMPLETED
  OS-)MQ: order.completed
  MQ-)CS: settle: alice escrow 0, bob available +10, total earned +10
```

Only one call in the whole lifecycle is synchronous across services: the read-only supplier lookup at creation. Escrow reservation, settlement, refunds, and notifications all travel asynchronously as events through transactional outboxes and RabbitMQ quorum queues. Cancel (requester, from `OPEN` or `ACCEPTED`) and expiry follow the same shape with `order.cancelled` / `order.expired` and a refund in the Credit Service.

### Cancel and refund end to end

```mermaid
sequenceDiagram
  actor Req as Requester (alice)
  actor Cour as Courier (bob)
  participant OS as order-service
  participant MQ as campus.events
  participant CS as credit-service
  participant NS as notification-service
  Req->>OS: POST /api/orders/:id/cancel (order ACCEPTED by bob)
  OS->>OS: one transaction: requester matches, status OPEN or ACCEPTED,<br/>UPDATE status = CANCELLED, courier_id = null, version + 1<br/>WHERE id, status, version, requester_id, then INSERT outbox order.cancelled
  OS-->>Req: 200 CANCELLED (courierId null)
  OS-)MQ: order.cancelled {orderId, orderCode, requesterId, rewardCredits 10}
  MQ-)CS: credit-service.events
  CS->>CS: escrow row RESERVED to REFUNDED, alice escrow 10 to 0, available 90 to 100, ledger ESCROW_REFUND
  MQ-)NS: notification-service.events
  NS->>NS: toNotification returns null for order.cancelled, ack, no row, no push
  note over Cour: nothing is pushed to bob, the errand is gone from his next activity fetch
```

`handleCancelOrder` in `order.service.ts` builds the event before the write, and `cancelOrder` in `order.repository.ts` refuses `PICKED_UP` (`IN_TRANSIT`), `DELIVERED` and `COMPLETED` (409 "already been picked up or completed") and the terminal `CANCELLED` / `EXPIRED` / `REJECTED` states (409), and checks `requesterId` (403). The conditional update also clears `courier_id`, so an `ACCEPTED` errand cancelled by its requester does not go back to the pool: it becomes `CANCELLED`, not `OPEN`. The same `order.cancelled` payload is produced by `POST /:id/admin/cancel`, which may also cancel `PICKED_UP` (`IN_TRANSIT`) and `DELIVERED` orders.

The courier learns nothing from the system: the Notification Service maps `order.cancelled` to no notification (`notifications/events.ts`), and the Credit Service never touches the courier's wallet on a refund (`credits/service.ts`, `refund`).


### Expiry end to end

```mermaid
sequenceDiagram
  actor Cour as Courier
  participant OS as order-service
  participant SW as expiry sweeper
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
  OS-)MQ: order.expired (via Debezium CDC)
  MQ-)CS: refund: escrow RESERVED to REFUNDED, requester escrow minus amount, available plus amount
  MQ-)NS: ack, no notification (toNotification returns null)
```

Before the sweeper runs, the order is already invisible and unacceptable: `listOrders` adds `expiresAt > now` to the default and `OPEN` filters, and `acceptOrder` checks `expiresAt <= now` before the conditional update (`order.repository.ts`). `handleExpireDueOrders` then matches on `status = 'OPEN'` only, so an order accepted or cancelled in the gap is skipped. The refund in the Credit Service is the same `refund` path as for `order.cancelled`; the requester is not notified.

## Events

Broker: vhost `campus`; durable topic exchange `campus.events`; routing key = `eventType`. Every message is JSON with `eventId` (UUID), `eventType` and `timestamp` (ISO-8601 UTC), published persistent and mandatory with publisher confirms. Field definitions: `packages/common-dtos/src/index.ts` section 5.

| Routing key | Producer | Fields beyond the base | order-service | credit-service | notification-service |
|---|---|---|---|---|---|
| `user.registered` | user-service | `userId, email, initialGrant` (100) | not bound | Create the wallet with the grant | not bound |
| `order.reservation.requested` | order-service | `orderId, orderCode, requesterId, rewardCredits, campusZone, expiresAt` | not bound | Reserve escrow (`RESERVED` + `ESCROW_HOLD`), write `credit.reservation.*` to `credit_outbox_events` | Acknowledged, no notification |
| `credit.reservation.succeeded` | credit-service | `orderId, requesterId, rewardCredits` | `PENDING → OPEN` (+ `order.created`), or `PENDING → EXPIRED` (+ `order.expired`) if overdue | not bound | not bound |
| `credit.reservation.failed` | credit-service | `orderId, requesterId, rewardCredits, reason` | `PENDING → REJECTED` (saves `rejection_reason`) | not bound | not bound |
| `order.created` | order-service | `orderId, orderCode, requesterId, rewardCredits, campusZone, expiresAt` | not bound | not bound | Acknowledged, no notification |
| `order.accepted` | order-service | `orderId, orderCode, requesterId, courierId, courierUsername?` | not bound | not bound | `ORDER_ACCEPTED` |
| `order.in_transit` | order-service | as accepted (`orderCode` optional in the DTO; emitted on `/pickup` → `PICKED_UP`) | not bound | not bound | `ORDER_PICKED_UP` |
| `order.delivered` | order-service | as accepted | not bound | not bound | `ORDER_DELIVERED` |
| `order.completed` | order-service | `orderId, orderCode?, requesterId, courierId, rewardCredits` | not bound | Settle the escrow to the courier | Acknowledged, no notification |
| `order.cancelled` | order-service | `orderId, orderCode?, requesterId, rewardCredits` | not bound | Refund the escrow | Acknowledged, no notification |
| `order.expired` | order-service | as cancelled | not bound | Refund the escrow | Acknowledged, no notification |

Admin unassign (`POST /api/orders/:id/admin/unassign`) publishes no event.

### Broker topology

`definitions.json` declares the vhost, the users, their permissions, `campus.events` (topic) and `campus.events.dlx` (direct). Each consumer asserts its own **Quorum Queue** (`x-queue-type: quorum`), dead-letter exchange and dead-letter queue at start-up via the shared `@campus-errand/messaging` package (`rabbitmq-client`).

```mermaid
flowchart LR
  US["user-service<br/>account user_service"] -->|"user.registered"| X
  DBZ["debezium / order-service<br/>accounts debezium, order_service"] -->|"order.*"| X{{"campus.events<br/>topic exchange, durable"}}
  CS_PUB["credit-service outbox<br/>account credit_service"] -->|"credit.reservation.*"| X
  X -->|"credit.reservation.*"| OQ["order-service.events<br/>(quorum queue)"]
  X -->|"user.registered, order.reservation.requested,<br/>order.completed, order.cancelled, order.expired"| CQ["credit-service.events<br/>(quorum queue)"]
  X -->|"order.*"| NQ["notification-service.events<br/>(quorum queue)"]
  OQ --> OC["order-service consumer"]
  CQ --> CC["credit-service consumer"]
  NQ --> NC["notification-service consumer"]
  OC -->|"transient: sleep 1 s, REQUEUE<br/>permanent or > 5 deliveries: DROP"| CDLX{{"campus.events.dlx<br/>direct"}}
  CC -->|"transient: sleep 1 s, REQUEUE<br/>permanent or > 5 deliveries: DROP"| CDLX
  CDLX --> ODQ["order-service.events.dlq"]
  CDLX --> CDQ["credit-service.events.dlq"]
  NC -->|"transient: sleep 2 s, REQUEUE<br/>permanent or > 30 deliveries: DROP"| NDLX{{"notification-service.events.dlx<br/>direct"}} --> NDQ["notification-service.events.dlq"]
```

All three consumers (`order-service`, `credit-service`, `notification-service`) use `@campus-errand/messaging` (`createTopologyConsumer`):
- Main queues are declared with `x-queue-type: quorum`, `x-dead-letter-exchange`, and `x-dead-letter-routing-key`.
- Quorum queues track delivery attempts natively via the `x-delivery-count` header (no separate `.retry` exchanges or `.retry` queues).
- On a transient error with `deliveryCount <= retryLimit`, the consumer sleeps `retryDelayMs` and returns `ConsumerStatus.REQUEUE`.
- On a permanent error or when `deliveryCount > retryLimit`, the consumer returns `ConsumerStatus.DROP`, causing RabbitMQ to dead-letter the message to the service's `.dlq`.

| Quorum Queue | Bound to `campus.events` with | Retry (`x-delivery-count`) | Dead letter |
|---|---|---|---|
| `order-service.events` | `credit.reservation.succeeded`, `credit.reservation.failed` | 1 s delay, 5 retries | exchange `campus.events.dlx` → queue `order-service.events.dlq` |
| `credit-service.events` | `user.registered`, `order.reservation.requested`, `order.completed`, `order.cancelled`, `order.expired` | 1 s delay, 5 retries | exchange `campus.events.dlx` → queue `credit-service.events.dlq` |
| `notification-service.events` | `order.*` | 2 s delay, 30 retries | exchange `notification-service.events.dlx` → queue `notification-service.events.dlq` |

| Broker account | Writes | Reads |
|---|---|---|
| `user_service` | `campus.events`, routing key `user.registered` only | nothing |
| `debezium` | `campus.events`, `order.*` keys | nothing |
| `order_service` | `campus.events` (`order.*`), `campus.events.dlx`, `order-service.events*` | `campus.events` (`credit.reservation.*`), `order-service.events*` |
| `credit_service` | `campus.events` (`credit.reservation.*`), `campus.events.dlx`, `credit-service.events*` | `user.registered`, `order.reservation.requested`, `order.completed`, `order.cancelled`, `order.expired` |
| `notification_service` | `notification-service.events*` resources; not `campus.events` | `order.*` |
| `campus_admin` | administrator; management UI login `campus_admin` / `campus-admin-dev` | all |
| `credit_test` | `credit-test.*` resources, default exchange (test suites) | `credit-test.*` |

## Transactional outbox

| | user-service | order-service | credit-service |
|---|---|---|---|
| Table | `outbox_events` in `user_db` | `outbox_events` in `order_db` | `credit_outbox_events` in `credit_db` |
| Written with | the new user row, same transaction | every order state change except admin unassign, same transaction | `order.reservation.requested` handling (`credit.reservation.succeeded` / `credit.reservation.failed`), same `Serializable` transaction |
| Relay mechanism | Polling relay every 2 s, batch 20; also triggered right after registration | **Debezium Server 2.7 CDC** tailing PostgreSQL WAL (`pgoutput`, `docker/debezium/application.properties`), or in-process polling relay when `ORDER_OUTBOX_RELAY_ENABLED=1` | Polling relay every 1 s (`CREDIT_OUTBOX_RELAY_INTERVAL_MS`), batch 20 (`CREDIT_OUTBOX_BATCH_SIZE`); also triggered right after reservation |
| On publisher confirm | row `DELIVERED` | CDC streams directly from WAL (or polling relay marks `DELIVERED`) | row `DELIVERED` |
| On broker failure | row stays `PENDING`, `retry_count` + 1, batch stops | Debezium persists WAL offsets in `/debezium/data/offsets.dat` and retries until broker confirms | row stays `PENDING`, `retry_count` + 1, batch stops |

Order and credit events carry the AMQP `messageId` = `eventId`. Consumers deduplicate on `eventId`: the Credit Service in `processed_credit_events`, the Notification Service by the unique `notifications.event_id`, and the Order Service by the conditional `WHERE status = 'PENDING'` state transition.

## Failure cases

What the system does when a dependency is unavailable, drawn from the code on main @ 3fd1921.

### When the broker or Credit Service is down at order creation

```mermaid
sequenceDiagram
  actor Req as Requester
  participant OS as order-service
  participant DB as order_db
  participant DBZ as debezium / outbox
  participant MQ as RabbitMQ
  participant CS as credit-service
  Req->>OS: POST /api/orders
  OS->>DB: BEGIN, INSERT orders (PENDING), INSERT outbox_events order.reservation.requested, COMMIT
  OS-->>Req: 202 Accepted (PENDING — neither RabbitMQ nor Credit Service is on the HTTP path)
  note over DBZ,CS: if RabbitMQ or Credit Service is down, the event waits in WAL / outbox / quorum queue
  note over MQ,CS: once RabbitMQ and Credit Service are healthy
  DBZ->>MQ: publish order.reservation.requested
  MQ-)CS: consume order.reservation.requested, reserve escrow, write credit.reservation.succeeded
  CS-)MQ: publish credit.reservation.succeeded
  MQ-)OS: consume credit.reservation.succeeded
  alt expiresAt still in the future
    OS->>DB: UPDATE status = OPEN, INSERT outbox order.created
  else expiresAt already passed while waiting
    OS->>DB: UPDATE status = EXPIRED, INSERT outbox order.expired
    OS-)MQ: order.expired (Credit Service refunds the hold)
  end
```

Because order creation uses the asynchronous reservation saga (`202 Accepted` with `status = 'PENDING'`), neither RabbitMQ nor Credit Service is in the synchronous request path of `POST /api/orders`.
- If the **broker is down**, `POST /api/orders` still commits the `PENDING` order and `outbox_events` row in `order_db`. Debezium (or the polling relays in `user-service` and `credit-service`) retains its offset / `PENDING` rows and publishes once the broker recovers.
- If the **Credit Service is down**, `order.reservation.requested` waits safely in the durable `credit-service.events` quorum queue. When Credit Service comes back up, it processes the reservation. If the errand's `expiresAt` deadline has already elapsed by the time `credit.reservation.succeeded` arrives back at Order Service, Order Service transitions the order straight from `PENDING` to `EXPIRED` and emits `order.expired` so the escrow hold is automatically refunded.

## Cross-service rules

- Each service owns its tables through its own Prisma migrations and connects with its own least-privilege PostgreSQL role (`user_svc`, `supplier_svc`, `order_svc`, `credit_svc`, `notification_svc`); there are no cross-database foreign keys. User, supplier and order ids held by another service are logical references.
- `packages/common-dtos` is the contract between services and apps (DTOs, request bodies, event payloads); `packages/auth` is the shared token-verification middleware; `packages/messaging` is the shared RabbitMQ publisher and quorum-queue consumer library.
- Backends run `exec node dist/index.js` as PID 1 with `init: true`, as the base image's non-root user, from multi-stage Dockerfiles.

All routes: [[Services]]. Schemas: [[Data Model]].
