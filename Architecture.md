<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Opus 5.5 subagent, Claude Fable 5.1 session), date: 2026-10-18
Scope: Rewrote the page to the system as built on main @ 7f2d972: all five services real, gateway routes, broker topology, outbox, synchronous escrow reserve, service-to-service calls. Mock statements removed. Transcribed from the code; no rationale.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Wrote this wiki page from the repository docs on main @ 6dc22a6 (CLAUDE.md, docs/, README.md). Facts as built; the repo docs are the source of truth and this page links to them. No rationale or design content.
Author review: <to be completed by Reallyeasy1>
-->

# Architecture, as built

State on main @ 7f2d972 (2026-10-18). Database-per-service microservices in an npm-workspaces monorepo: five Node + Express + TypeScript services, each with Prisma on its own PostgreSQL 16 database; two React + Vite + Tailwind apps; nginx as the single ingress; RabbitMQ 3.13 for domain events. Every service is real; none is a mock.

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
  MQ{{"RabbitMQ vhost campus<br/>exchange campus.events"}}
  subgraph PG["PostgreSQL 16"]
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
  OS -->|"POST /api/credits/escrow/reserve"| CS
  US -.->|user.registered| MQ
  OS -.->|"order.*"| MQ
  MQ -.-> CS
  MQ -.-> NS
  US --> UDB
  SS --> SDB
  OS --> ODB
  CS --> CDB
  NS --> NDB
```

Solid arrows are HTTP; dotted arrows are RabbitMQ messages. Every service verifies access tokens itself with the public key through `@campus-errand/auth`; only the User Service holds the private key.

## Components

| Component | Port | Database | Detail |
|---|---|---|---|
| user-service | 8001 | `user_db`: `users`, `sessions`, `outbox_events` | Registration, login, refresh sessions, profile, admin user management; publishes `user.registered` through an outbox. [[User Service]] |
| supplier-service | 8002 | `supplier_db`: `suppliers` | Supplier directory, admin CRUD, 21 seeded rows. [[Supplier Service]] |
| order-service | 8003 | `order_db`: `orders`, `outbox_events` | Errand lifecycle, single-winner accept, expiry sweeper, admin interventions; publishes seven `order.*` events through an outbox. [[Order Service]] |
| credit-service | 8004 | `credit_db`: `credit_wallets`, `credit_transactions`, `credit_grants`, `credit_escrows`, `processed_credit_events` | Wallets, ledger, escrow reserve over HTTP; welcome grant, settle and refund from events. [[Credit Service]] |
| notification-service | 8005 | `notification_db`: `notifications` | Stores notifications from order events, pushes them over an authenticated WebSocket, REST list and mark-read. [[Notification Service]] |
| student-app | 5173 | — | Built static assets served by nginx inside the container; calls the APIs through the gateway. [[Frontend Apps]] |
| admin-portal | 5174 | — | Same; served under `/admin/` through the gateway. |
| api-gateway | 80 | — | nginx routing only; it does not check tokens. Starts after every app and service healthcheck passes. |
| postgres | 5432 | — | `docker/postgres-init/01-init-databases.sql` creates the five databases only; each service creates its tables with `prisma migrate deploy` on container start. |
| rabbitmq | 5672 (AMQP), 15672 (management) | — | Users, vhost, permissions and the two shared exchanges imported from `docker/rabbitmq/definitions.json` at boot. |

## Gateway routes (`gateway/nginx.conf`)

| Path | Upstream |
|---|---|
| `/api/auth/` | user-service |
| `/api/users`, `/api/users/` | user-service |
| `/api/suppliers`, `/api/suppliers/` | supplier-service |
| `/api/orders`, `/api/orders/` | order-service |
| `/api/credits`, `/api/credits/` | credit-service |
| `/api/notifications`, `/api/notifications/` | notification-service |
| `/ws/` | notification-service root path; WebSocket upgrade; 86400 s read and send timeout |
| `/admin` | 301 to `/admin/` |
| `/admin/` | admin-portal |
| any other `/api` or `/api/...` | 404 from nginx |
| `/` | student-app |

## Synchronous calls between services

| Caller | Callee | Call | When | Failure handling |
|---|---|---|---|---|
| order-service | supplier-service | `GET /api/suppliers/:id`, 4 s timeout | Before creating an order | 404 or 400 → order 400 (supplier does not exist); inactive supplier → 400; other status or network error → order 503 |
| order-service | credit-service | `POST /api/credits/escrow/reserve` `{ orderId, requesterId, amount }`, 5 s timeout | Before inserting the order | Up to 3 attempts on 5xx or network error (200 ms × attempt backoff); 4xx not retried; any failure → order 400 with the Credit Service's error text |
| credit-service seed | user-service | `POST /api/auth/login`, then `POST /api/auth/logout` | Container start, to read the seeded users' ids | Seed failure is logged; the service still starts |

The escrow reserve route has no authentication and is reachable through the gateway at `/api/credits/escrow/reserve` (known gap, issue #42).

### Order creation sequence

1. Validate the body; the requester id comes from the access token.
2. Look up the supplier (table above).
3. Generate the order id and `orderCode` (`ORD-` + 8 hex characters); reserve escrow synchronously at the Credit Service. No order is written if the reserve fails.
4. In one database transaction: insert the order as `OPEN` and an `order.created` outbox row.
5. If that transaction fails after the reserve succeeded, write a compensating `order.cancelled` outbox row (up to 5 attempts, 50 ms × attempt backoff) so the Credit Service refunds the hold, then answer 500.

## Events

Broker: vhost `campus`; durable topic exchange `campus.events`; routing key = `eventType`. Every message is JSON with `eventId` (UUID), `eventType` and `timestamp` (ISO-8601 UTC), published persistent and mandatory with publisher confirms. Field definitions: `packages/common-dtos/src/index.ts` section 5.

| Routing key | Producer | Fields beyond the base | credit-service | notification-service |
|---|---|---|---|---|
| `user.registered` | user-service | `userId, email, initialGrant` (100) | Create the wallet with the grant | not bound |
| `order.created` | order-service | `orderId, orderCode, requesterId, rewardCredits, campusZone, expiresAt` | not bound | Acknowledged, no notification |
| `order.accepted` | order-service | `orderId, orderCode, requesterId, courierId, courierUsername?` | not bound | `ORDER_ACCEPTED` |
| `order.in_transit` | order-service | as accepted (`orderCode` optional in the DTO) | not bound | `ORDER_PICKED_UP` |
| `order.delivered` | order-service | as accepted | not bound | `ORDER_DELIVERED` |
| `order.completed` | order-service | `orderId, orderCode?, requesterId, courierId, rewardCredits` | Settle the escrow to the courier | Acknowledged, no notification |
| `order.cancelled` | order-service | `orderId, orderCode?, requesterId, rewardCredits` | Refund the escrow | Acknowledged, no notification |
| `order.expired` | order-service | as cancelled | Refund the escrow | Acknowledged, no notification |

Admin unassign (`POST /api/orders/:id/admin/unassign`) publishes no event.

### Broker topology

`definitions.json` declares the vhost, the users, their permissions, `campus.events` (topic) and `campus.events.dlx` (direct). Each consumer asserts its own queues, retry exchange and bindings at start-up.

| Queue | Bound to `campus.events` with | Retry | Dead letter |
|---|---|---|---|
| `credit-service.events` | `user.registered`, `order.completed`, `order.cancelled`, `order.expired` | `credit-service.events.retry` (direct exchange and queue), 1 s delay, 5 retries | exchange `campus.events.dlx` → queue `credit-service.events.dlq` |
| `notification-service.events` | the seven `order.*` keys | `notification-service.events.retry`, 2 s delay, 30 retries | exchange `notification-service.events.dlx` → queue `notification-service.events.dlq` |

Consumer behaviour (the same `src/messaging/rabbitmq.ts` in both services): prefetch 1; manual ack after the handler finishes. A handler error is classified: permanent (invalid event, business conflict, and for credit also Prisma constraint and value errors) goes straight to the dead-letter queue; transient goes to the retry queue with a retry-count header until the limit, then to the dead-letter queue. A worker on the retry queue waits out the delay and republishes to the service's main queue through the default exchange. Forwards use publisher confirms; the original is acknowledged only after the forward is confirmed. A broker or channel failure makes the service exit; Compose restarts it (`restart: unless-stopped`).

| Broker account | Writes | Reads |
|---|---|---|
| `user_service` | `campus.events`, routing key `user.registered` only | nothing |
| `order_service` | `campus.events`, the seven `order.*` keys only | nothing |
| `credit_service` | `campus.events.dlx`, its `credit-service.events*` resources, default exchange; not `campus.events` | `user.registered`, `order.completed`, `order.cancelled`, `order.expired` |
| `notification_service` | its `notification-service.events*` resources, default exchange; not `campus.events` | the seven `order.*` keys |
| `campus_admin` | administrator; management UI login `campus_admin` / `campus-admin-dev` | all |
| `credit_test` | `credit-test.*` resources, default exchange (test suites) | `credit-test.*` |

## Transactional outbox

| | user-service | order-service |
|---|---|---|
| Table | `outbox_events` in `user_db` | `outbox_events` in `order_db` |
| Written with | the new user row, same transaction | every order state change except admin unassign, same transaction |
| Relay | polls every 2 s, batch 20; also triggered right after registration | polls every `OUTBOX_RELAY_INTERVAL_MS` (2000), batch `OUTBOX_BATCH_SIZE` (20); also triggered right after each write |
| On publisher confirm | row `DELIVERED` | row `DELIVERED` |
| On broker failure | row stays `PENDING`, `retry_count` + 1, the batch stops | row stays `PENDING`, `retry_count` + 1, the batch stops; a warning is logged every 10 failures |
| Unparseable payload or unknown type | row `FAILED` | unparseable: row `FAILED` |

Order events carry the AMQP `messageId` = `eventId`. Consumers deduplicate on `eventId`: the Credit Service in `processed_credit_events`, the Notification Service by the unique `notifications.event_id`.

## Cross-service rules

- Each service owns its tables through its own Prisma migrations; there are no cross-database foreign keys. User, supplier and order ids held by another service are logical references.
- `packages/common-dtos` is the contract between services and apps (DTOs, request bodies, event payloads); `packages/auth` is the shared token-verification middleware.
- Backends run `exec node dist/index.js` as PID 1 with `init: true`, as the base image's non-root user, from multi-stage Dockerfiles.

Repository specification: [`docs/architecture.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/architecture.md), [`docs/errand-specification.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/errand-specification.md). All routes: [[Services]]. Schemas: [[Data Model]].
