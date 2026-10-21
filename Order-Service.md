<!--
AI Assistance Disclosure:
Tool: Antigravity (model: Gemini 3.1 Pro), date: 2026-10-21
Scope: Synced with main @ 3fd1921 (PR #153) after consolidating docs/errand-specification.md into the Wiki: updated for the Approach B2 asynchronous reservation saga (202 PENDING -> OPEN/REJECTED via order.reservation.requested and credit.reservation.*), Debezium CDC outbox (with optional ORDER_OUTBOX_RELAY_ENABLED fallback), order-service.events quorum queue consumer, PICKED_UP status, requesterId/courierId query filters, and removed broken links to deleted docs/ files.
Author review: <to be completed by yanhwee>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-10-19
Scope: Added six more "How it works" subsections: courier path (pickup, deliver, confirm), requester cancel, admin intervention, a request through the service, start-up and shutdown, listing and activity (Mermaid sequence diagrams and flowcharts with descriptions), drawn from services/order-service on main @ 6327aac. No design or rationale content.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-10-19
Scope: Added a "How it works" section: component, state-machine, order-creation, single-winner accept, outbox relay and expiry sweeper diagrams (Mermaid) with descriptions, drawn from services/order-service on main @ 6327aac. No design or rationale content.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Opus 5.5 subagent, Claude Fable 5.1 session), date: 2026-10-18
Scope: Wrote this wiki page from services/order-service (config.ts, order.routes.ts, order.service.ts, order.repository.ts, outbox.relay.ts, event.publisher.ts, expiry.sweeper.ts, clients/, schema.prisma, migration, seed, tests), packages/common-dtos and docker-compose.yml on main @ 7f2d972. Facts as built; no rationale or design content.
Author review: <to be completed by Reallyeasy1>
-->

# Order Service

Port **8003**, database **`order_db`**, entry `services/order-service/src/index.ts`. Owns the errand lifecycle: create with an asynchronous credit reservation saga (`PENDING → OPEN` or `REJECTED`), list and search, single-winner accept, pickup (`PICKED_UP`), deliver, requester confirmation, cancellation, expiry, and admin cancel / complete / unassign. Writes eight `order.*` events to `outbox_events` (tailed by Debezium CDC via PostgreSQL logical replication) and consumes `credit.reservation.succeeded` / `credit.reservation.failed` from the `order-service.events` quorum queue. Built in PR #112; admin routes in PR #116; `courierUsername` on events in PR #121; asynchronous reservation saga, Debezium CDC, and `PICKED_UP` / query filters in PR #147–#153.

See also: [[Architecture]], [[Credit Service]], [[Data Model]].

## How it works

Diagrams drawn from the code on main @ 3fd1921. Solid arrows are HTTP or in-process calls; dotted arrows are triggers, WAL CDC streams, or broker messages.

### Components

```mermaid
flowchart LR
  C["Client<br/>student app, admin portal, curl"] -->|"Bearer access token"| GW["api-gateway<br/>/api/orders"]
  GW --> R["order.routes.ts<br/>authenticate on every route,<br/>ensureAdminRole on /admin/*"]
  R --> S["order.service.ts<br/>validation, event payloads"]
  S --> SC["clients/supplier.client.ts<br/>GET /api/suppliers/:id, 4 s timeout"]
  S --> REPO["repositories/order.repository.ts<br/>one transaction per transition"]
  REPO --> DB[("order_db<br/>orders, outbox_events")]
  SW["orders/expiry.sweeper.ts<br/>at start, then every 30 s"] --> REPO
  DB -.->|"WAL pgoutput"| DBZ["debezium<br/>CDC outbox router"]
  DBZ -.-> MQ{{"campus.events<br/>routing key = eventType"}}
  MQ -.->|"credit.reservation.*"| OQ["order-service.events<br/>(quorum queue)"]
  OQ --> CONS["messaging/reservation.consumer.ts<br/>@campus-errand/messaging"]
  CONS --> S
  SC -.-> SS["supplier-service :8002"]
```

The HTTP layer (`order.routes.ts`) only authenticates and parses; every rule lives in `order.service.ts` (input validation, supplier lookup, building the event payload, reservation outcome handling) and `order.repository.ts` (state checks and the conditional update inside one transaction). In Docker Compose, Debezium Server 2.7 tails `order_db.public.outbox_events` via PostgreSQL `pgoutput` logical replication and publishes `order.*` events to `campus.events` (an optional in-process polling relay `messaging/outbox.relay.ts` can be enabled with `ORDER_OUTBOX_RELAY_ENABLED=1` for standalone local runs without Debezium).

### Order state machine

```mermaid
stateDiagram-v2
  [*] --> PENDING : POST /api/orders (202 Accepted, writes order.reservation.requested)
  PENDING --> OPEN : credit.reservation.succeeded (expiresAt > now, writes order.created)
  PENDING --> EXPIRED : credit.reservation.succeeded (expiresAt <= now, writes order.expired)
  PENDING --> REJECTED : credit.reservation.failed (saves rejection_reason)
  OPEN --> ACCEPTED : /accept (any user except the requester)
  ACCEPTED --> PICKED_UP : /pickup (assigned courier, writes order.in_transit)
  PICKED_UP --> DELIVERED : /deliver (assigned courier)
  DELIVERED --> COMPLETED : /complete (requester) or /admin/complete
  OPEN --> CANCELLED : /cancel (requester) or /admin/cancel
  ACCEPTED --> CANCELLED : /cancel (requester, courier cleared) or /admin/cancel
  PICKED_UP --> CANCELLED : /admin/cancel
  DELIVERED --> CANCELLED : /admin/cancel
  ACCEPTED --> OPEN : /admin/unassign (courier cleared, no event)
  OPEN --> EXPIRED : expiry sweeper, expiresAt at or before now
  REJECTED --> [*]
  COMPLETED --> [*]
  CANCELLED --> [*]
  EXPIRED --> [*]
```

Every transition except `PENDING → REJECTED` and admin unassign writes one `order.*` outbox row in the same transaction as the status change (`order.reservation.requested`, `order.created`, `order.accepted`, `order.in_transit`, `order.delivered`, `order.completed`, `order.cancelled`, `order.expired`). The Credit Service reacts to `order.reservation.requested` (reserve escrow and emit `credit.reservation.*`), `order.completed` (settle), and `order.cancelled` / `order.expired` (refund); the Notification Service reacts to `order.accepted`, `order.in_transit` and `order.delivered`. `IN_TRANSIT` is accepted as a backwards-compatible status alias for `PICKED_UP`.

### Creating an order (Approach B2 Asynchronous Reservation Saga)

```mermaid
sequenceDiagram
  actor Req as Requester
  participant OS as order-service
  participant SS as supplier-service
  participant DB as order_db
  participant DBZ as debezium CDC
  participant MQ as campus.events
  participant CS as credit-service
  Req->>OS: POST /api/orders (Bearer token)
  OS->>OS: validate the body, requesterId from the token
  OS->>SS: GET /api/suppliers/:id (4 s timeout)
  alt 404 or 400, or the supplier is inactive
    OS-->>Req: 400
  else unreachable or 5xx
    OS-->>Req: 503
  else found and active
    SS-->>OS: name, campusZone
  end
  OS->>OS: new orderId, orderCode ORD-xxxxxxxx, expiresAt = now + durationMinutes
  OS->>DB: BEGIN, INSERT orders (PENDING, version 1), INSERT outbox_events order.reservation.requested, COMMIT
  OS-->>Req: 202 Accepted OrderDTO (status: PENDING)
  DB-)DBZ: WAL logical decoding (pgoutput)
  DBZ-)MQ: publish order.reservation.requested
  MQ-)CS: credit-service.events quorum queue
  alt sufficient credits
    CS-)MQ: credit.reservation.succeeded (via credit_outbox_events)
    MQ-)OS: order-service.events quorum queue
    OS->>DB: BEGIN, UPDATE status = OPEN (or EXPIRED if overdue), INSERT outbox order.created (or order.expired), COMMIT
  else insufficient credits
    CS-)MQ: credit.reservation.failed { reason }
    MQ-)OS: order-service.events quorum queue
    OS->>DB: UPDATE status = REJECTED, rejection_reason = reason
  end
```

`POST /api/orders` never calls the Credit Service over HTTP: it validates the supplier, writes the `PENDING` order and `order.reservation.requested` outbox row in a single local transaction, and returns `202 Accepted`. Once the Credit Service processes the reservation and emits `credit.reservation.succeeded` or `credit.reservation.failed`, the Order Service consumer transitions the order out of `PENDING`. While an order is `PENDING` or `REJECTED`, it is hidden from the public feed and visible only to its requester or an `ADMIN`.

### Accepting: exactly one winner

```mermaid
sequenceDiagram
  actor A as Courier A
  actor B as Courier B
  participant OS as order-service
  participant DB as order_db
  par A's request
    A->>OS: POST /api/orders/:id/accept
    OS->>DB: BEGIN, SELECT the order (OPEN, version 1)
    OS->>OS: not the requester, status OPEN, expiresAt in the future
    OS->>DB: UPDATE orders SET status = ACCEPTED, courier_id = A, accepted_at = now, version = 2<br/>WHERE id = :id AND status = OPEN AND version = 1
    DB-->>OS: 1 row
    OS->>DB: INSERT outbox_events order.accepted, COMMIT
    OS-->>A: 200 ACCEPTED
  and B's request
    B->>OS: POST /api/orders/:id/accept
    OS->>DB: BEGIN, SELECT the order
    OS->>DB: UPDATE ... WHERE status = OPEN AND version = 1
    DB-->>OS: 0 rows
    OS-->>B: 409 claimed by another courier concurrently
  end
```

The `WHERE status = 'OPEN' AND version = <version read>` clause is the whole locking strategy: PostgreSQL lets only one of two concurrent updates match the row, the other sees zero rows and the transaction is rolled back with a 409. If B's read already sees `ACCEPTED` it fails earlier with 409 "already been claimed". Pickup, deliver, complete and cancel use the same clause with the expected status and, where relevant, `courier_id` or `requester_id`; the admin routes add the optional `expectedVersion` from the portal.

### Outbox delivery (Debezium CDC and optional polling relay)

In Docker Compose (`ORDER_OUTBOX_RELAY_ENABLED=0`), Debezium Server 2.7 (`docker/debezium/application.properties`) streams `INSERT` rows from `order_db.public.outbox_events` via PostgreSQL `pgoutput` logical decoding and routes them directly to `campus.events` using `event_type` as the routing key and `id` as the AMQP `messageId`.

When `ORDER_OUTBOX_RELAY_ENABLED=1` (default when running standalone on the host without Debezium), the in-process `messaging/outbox.relay.ts` polls `outbox_events` with `status = 'PENDING'` oldest first every `OUTBOX_RELAY_INTERVAL_MS` (2 s) and on `trigger()`, publishes to `campus.events` with publisher confirms, and marks rows `DELIVERED`.

### Expiry sweeper

```mermaid
flowchart TD
  S["at start, then every EXPIRY_SWEEPER_INTERVAL_MS (30 s, minimum 5 s)"] --> B{"a sweep is still running?"}
  B -- yes --> X([skip this tick])
  B -- no --> F["SELECT up to 50 orders WHERE status = OPEN AND expires_at at or before now"]
  F --> L["for each candidate, in its own transaction"]
  L --> U["UPDATE orders SET status = EXPIRED, version + 1<br/>WHERE id = :id AND status = OPEN"]
  U --> C{"1 row?"}
  C -- "yes" --> O["INSERT outbox_events order.expired<br/>(orderId, orderCode, requesterId, rewardCredits)"]
  C -- "no: accepted or cancelled in between" --> L
  O --> L
  L --> T{"expired at least one?"}
  T -- yes --> R["outboxRelay.trigger()"]
  T -- no --> X
```

The sweeper is the only transition that does not use the `version` column: `status = 'OPEN'` alone is enough, because the only competing writers (accept, cancel, admin cancel) all change the status. A failing sweep is logged and retried at the next tick. Before the sweeper runs, an overdue `OPEN` order is already hidden from `GET /api/orders` and refused by accept with 409.

### Courier path: pickup, deliver, confirm

```mermaid
sequenceDiagram
  actor Cour as Courier
  actor Req as Requester
  participant OS as order-service
  participant DB as order_db
  participant MQ as campus.events
  participant CS as credit-service
  Cour->>OS: POST /api/orders/:id/pickup
  OS->>DB: findOrderById (uuid or orderCode)
  alt no row
    OS-->>Cour: 404
  end
  OS->>DB: BEGIN, SELECT the order
  alt courier_id is not the caller
    OS-->>Cour: 403 only the assigned courier can mark this errand as picked up
  else status is not ACCEPTED
    OS-->>Cour: 409 cannot mark errand as picked up from status X
  else checks pass
    OS->>DB: UPDATE orders SET status = PICKED_UP, picked_up_at = now, version + 1<br/>WHERE id AND status = ACCEPTED AND version = read AND courier_id = caller
    alt 0 rows
      OS-->>Cour: 409 errand was modified concurrently
    else 1 row
      OS->>DB: INSERT outbox_events order.in_transit (courierUsername when the token has it), COMMIT
      OS-->>Cour: 200 PICKED_UP
      OS-)MQ: order.in_transit via Debezium CDC / outbox
    end
  end
  Cour->>OS: POST /api/orders/:id/deliver
  OS->>DB: same shape, courier_id = caller, status PICKED_UP (or IN_TRANSIT) to DELIVERED, delivered_at = now
  OS->>DB: INSERT outbox_events order.delivered, COMMIT
  OS-->>Cour: 200 DELIVERED
  OS-)MQ: order.delivered via Debezium CDC / outbox
  Req->>OS: POST /api/orders/:id/complete
  OS->>DB: BEGIN, SELECT the order
  alt requester_id is not the caller
    OS-->>Req: 403 only the requester can confirm delivery
  else status is not DELIVERED
    OS-->>Req: 409 errand must be DELIVERED first
  else checks pass
    OS->>DB: UPDATE orders SET status = COMPLETED, completed_at = now, version + 1<br/>WHERE id AND status = DELIVERED AND version = read AND requester_id = caller
    OS->>DB: INSERT outbox_events order.completed (courierId, rewardCredits), COMMIT
    OS-->>Req: 200 COMPLETED
    OS-)MQ: order.completed via Debezium CDC / outbox
    MQ-)CS: settle the escrow to the courier
  end
```

`handlePickupOrder`, `handleDeliverOrder` and `handleCompleteOrder` in `order.service.ts` each look the order up once (404 if missing), build the event with a fresh `eventId`, then hand it to the repository function of the same name in `order.repository.ts`. Inside the transaction the actor check comes before the state check, so a stranger gets 403 even on an order in the wrong state. The `updateMany` clause names the actor column as well as the status and version, and a zero-row result is a 409 even though the read a moment earlier passed.

The `courierUsername` on `order.in_transit` and `order.delivered` is the `username` claim of the caller's token, passed from `order.routes.ts` through `resolvePrincipal`; a token without the claim produces an event without the field. `order.completed` carries `courierId` (empty string if the row had none) and `rewardCredits`, which is what the Credit Service needs to settle.

### Requester cancel

```mermaid
sequenceDiagram
  actor Req as Requester
  participant OS as order-service
  participant DB as order_db
  participant MQ as campus.events
  participant CS as credit-service
  Req->>OS: POST /api/orders/:id/cancel
  OS->>DB: findOrderById
  alt no row
    OS-->>Req: 404
  end
  OS->>DB: BEGIN, SELECT the order
  alt requester_id is not the caller
    OS-->>Req: 403 only the requester can cancel this errand
  else PICKED_UP, IN_TRANSIT, DELIVERED or COMPLETED
    OS-->>Req: 409 already picked up or completed
  else CANCELLED, EXPIRED or REJECTED
    OS-->>Req: 409 already in terminal state
  else OPEN or ACCEPTED
    OS->>DB: UPDATE orders SET status = CANCELLED, courier_id = NULL, version + 1<br/>WHERE id AND status = read status AND version = read AND requester_id = caller
    alt 0 rows (accepted, expired or cancelled in between)
      OS-->>Req: 409 errand was modified concurrently
    else 1 row
      OS->>DB: INSERT outbox_events order.cancelled (orderCode, requesterId, rewardCredits), COMMIT
      OS-->>Req: 200 CANCELLED
      OS-)MQ: order.cancelled via Debezium CDC / outbox
      MQ-)CS: refund the escrow to the requester
      MQ-)MQ: notification-service acknowledges, no notification
    end
  end
```

A requester may cancel while the order is `OPEN` or `ACCEPTED` (`handleCancelOrder` in `order.repository.ts`); from `ACCEPTED` the row's `courier_id` is set to `NULL` while `accepted_at` and `courier_contact_note` are left as they were. The conditional update matches on the status that was read, so a cancel racing an accept (or the expiry sweeper) ends with a 409 for whichever write came second. The courier is not told: `order.cancelled` is acknowledged by the Notification Service without a row, and the only downstream effect is the refund in the Credit Service.

### Admin intervention

```mermaid
sequenceDiagram
  actor Adm as Admin portal
  participant R as order.routes.ts
  participant S as order.service.ts
  participant DB as order_db
  participant MQ as campus.events
  Adm->>R: POST /api/orders/:id/admin/cancel { reason, expectedVersion? }
  R->>R: authenticate, then ensureAdminRole
  alt role is not ADMIN
    R-->>Adm: 403 administrator access is required
  end
  R->>S: adminCancelOrder(id, adminId, body)
  S->>S: reason required, trimmed, 1 to 500 characters (else 400)
  S->>DB: findOrderById (404 if missing)
  S->>DB: BEGIN, SELECT the order
  alt COMPLETED, CANCELLED, EXPIRED or REJECTED
    S-->>Adm: 409 already in terminal state
  else expectedVersion sent and differs from the row
    S-->>Adm: 409 modified concurrently (expected v, got w)
  else
    S->>DB: UPDATE orders SET status = CANCELLED, version + 1,<br/>special_notes = notes + " | [Admin Cancel by adminId: reason]"<br/>WHERE id AND status = read status AND version = read
    S->>DB: INSERT outbox_events order.cancelled (rewardCredits), COMMIT
    S-->>Adm: 200 CANCELLED
    S-)MQ: order.cancelled via Debezium CDC / outbox
  end
  note over Adm,MQ: /admin/complete: only from DELIVERED, tag [Admin Force-Complete by ...], completed_at = now, writes order.completed
  note over Adm,MQ: /admin/unassign: only from ACCEPTED, tag [Admin Courier Unassign by ...], clears courier_id, accepted_at and courier_contact_note, back to OPEN, writes no outbox row
```

The three admin routes share one shape (`handleAdminCancelOrder`, `handleAdminCompleteOrder`, `handleAdminUnassignOrder` in `order.repository.ts`): the audit tag is appended to `special_notes` with a `" | "` separator (or becomes the whole field when it was empty), the row is updated with the same `status` and `version` clause as the user routes, and `expectedVersion` from the portal is compared against the row before that update. Admin cancel is allowed from `OPEN`, `ACCEPTED`, `PICKED_UP` (`IN_TRANSIT`), and `DELIVERED`, and keeps `courier_id` on the row.

## Run

```bash
npm run db:generate --workspace=@campus-errand/order-service
npm run db:deploy   --workspace=@campus-errand/order-service
npm run db:seed     --workspace=@campus-errand/order-service
npm run dev:order
```

In Docker the container start command runs `prisma migrate deploy`, then the seed (a failure is logged and start-up continues), then `exec node dist/index.js`.

## Configuration (`src/config.ts`)

| Variable | Used for | Default | Compose value |
|---|---|---|---|
| `PORT` | HTTP port | `8003` | `8003` |
| `DATABASE_URL` | Prisma connection | `postgresql://postgres:postgres@localhost:5432/order_db` | `postgresql://order_svc:order-svc-dev@postgres:5432/order_db` |
| `SUPPLIER_SERVICE_URL` | supplier lookup | `http://localhost:8002` | `http://supplier-service:8002` |
| `JWT_PUBLIC_KEY` | access-token verification | empty (start-up fails unless `ORDER_DEV_AUTH=1`) | from `.env`, required |
| `JWT_ISSUER`, `JWT_AUDIENCE` | required `iss` / `aud` | `friend-on-campus-user-service`, `friend-on-campus-services` | same |
| `RABBITMQ_URL` | consumer / publisher connection | `amqp://order_service:order-service-dev@localhost:5672/campus` | `…@rabbitmq:5672/campus` |
| `EVENTS_EXCHANGE` | exchange published to / bound to | `campus.events` | not set |
| `ORDER_RESERVATION_QUEUE`, `ORDER_DLX`, `ORDER_DLQ` | quorum queue and dead-letter topology for `credit.reservation.*` | `order-service.events`, `campus.events.dlx`, `order-service.events.dlq` | not set |
| `ORDER_RETRY_DELAY_MS`, `ORDER_RETRY_LIMIT` | retry delay and max delivery attempts on `order-service.events` | `1000`, `5` | not set |
| `ORDER_OUTBOX_RELAY_ENABLED` | `0` when Debezium CDC publishes `outbox_events`; `1` for local polling relay | `true` | `0` |
| `EXPIRY_SWEEPER_INTERVAL_MS` | expiry sweep period (≥ 5000) | `30000` | not set |
| `OUTBOX_RELAY_INTERVAL_MS`, `OUTBOX_BATCH_SIZE` | local outbox poll period (≥ 500) and batch size | `2000`, `20` | not set |
| `ORDER_DEV_AUTH` | `1` or `true`: with no `JWT_PUBLIC_KEY`, identity is taken from the `x-user-id` (and `x-user-role`) headers | unset | not set |

## API (mounted at `/api/orders`; every route needs an access token)

`:id` is the order uuid or its `orderCode` (`ORD-` + 8 hex characters).

| Method and path | Who | Body | Success |
|---|---|---|---|
| `GET /` | any token | — | 200 `{ success, data: OrderDTO[], total }` |
| `GET /user/activity` | any token | — | 200 `{ data: { requested, delivering, history } }` for the caller |
| `GET /:id` | any token (`PENDING` / `REJECTED` visible only to requester or `ADMIN`) | — | 200 `{ data: OrderDTO }` |
| `POST /` | any token (becomes the requester) | `CreateOrderRequest` | 202 `{ data: OrderDTO, message: "Order accepted and pending credit reservation" }` (`status: "PENDING"`) |
| `POST /:id/accept` | any token except the requester | optional `{ courierContactNote }` (≤ 255) | 200 `ACCEPTED` order |
| `POST /:id/pickup` | assigned courier | — | 200 `PICKED_UP` order |
| `POST /:id/deliver` | assigned courier | — | 200 `DELIVERED` order |
| `POST /:id/complete` | requester | — | 200 `COMPLETED` order |
| `POST /:id/cancel` | requester | — | 200 `CANCELLED` order |
| `POST /:id/admin/cancel` | ADMIN | `{ reason, expectedVersion? }` | 200 `CANCELLED` order |
| `POST /:id/admin/complete` | ADMIN | `{ reason, expectedVersion? }` | 200 `COMPLETED` order |
| `POST /:id/admin/unassign` | ADMIN | `{ reason, expectedVersion? }` | 200 `OPEN` order, courier cleared |

List query parameters:

| Parameter | Effect |
|---|---|
| `status` | absent or `OPEN`: `OPEN` orders with `expiresAt` in the future; `ALL`: every visible order; `IN_TRANSIT` or `PICKED_UP`: matches both `PICKED_UP` and `IN_TRANSIT`; `PENDING` or `REJECTED`: restricted to caller's own orders unless `ADMIN` |
| `requesterId`, `courierId` | filter by requester or courier UUID; non-`ADMIN` callers may only pass their own `userId` (403 otherwise) |
| `campusZone` | case-insensitive equality |
| `search` | case-insensitive "contains" over `orderCode`, `itemDescription`, `dropoffLocation`, `supplierName` |
| `page`, `limit` | integers ≥ 1; `limit` ≤ 100, default 50; newest first |

Activity: `requested` = the caller's own orders that are not `COMPLETED`, `CANCELLED`, `EXPIRED`, `REJECTED` or past `expiresAt` (includes `PENDING`); `delivering` = orders the caller couriers in `ACCEPTED`, `PICKED_UP` (`IN_TRANSIT`), `DELIVERED`; `history` = the caller's own finished, expired, or rejected orders plus `COMPLETED` orders the caller couriered.

Errors: body `{ success: false, error }`.

| Status | When |
|---|---|
| 400 | validation failure; supplier missing or inactive; accepting one's own errand; bad `page` / `limit`; invalid JSON |
| 401 | no or invalid token (`MISSING_TOKEN`, `INVALID_TOKEN`, `TOKEN_EXPIRED` from `@campus-errand/auth`) |
| 403 | not the assigned courier / not the requester; non-owner reading a `PENDING`/`REJECTED` order; non-admin filtering by another user's `requesterId`/`courierId`; admin route without `ADMIN` |
| 404 | order not found |
| 409 | wrong state for the action; already claimed; expired; concurrent modification; `expectedVersion` mismatch |
| 503 | Supplier Service unreachable |

`GET /health` (process up) and `GET /ready` (database answers and reservation consumer connected; 503 while stopping).

## Behaviour

### State machine

| Action | Who | From | To | Event |
|---|---|---|---|---|
| create | requester | — | `PENDING` | `order.reservation.requested` |
| reservation succeeded | `credit.reservation.succeeded` consumer | `PENDING` (`expiresAt > now`) | `OPEN` | `order.created` |
| reservation succeeded (overdue) | `credit.reservation.succeeded` consumer | `PENDING` (`expiresAt ≤ now`) | `EXPIRED` | `order.expired` |
| reservation failed | `credit.reservation.failed` consumer | `PENDING` | `REJECTED` (`rejectionReason` set) | none |
| accept | any user but the requester | `OPEN`, `expiresAt` in the future | `ACCEPTED` (`courierId`, `acceptedAt`, `courierContactNote` set) | `order.accepted` |
| pickup | assigned courier | `ACCEPTED` | `PICKED_UP` (`pickedUpAt`) | `order.in_transit` |
| deliver | assigned courier | `PICKED_UP` (`IN_TRANSIT`) | `DELIVERED` (`deliveredAt`) | `order.delivered` |
| complete | requester | `DELIVERED` | `COMPLETED` (`completedAt`) | `order.completed` |
| cancel | requester | `OPEN`, `ACCEPTED` | `CANCELLED` (`courierId` cleared) | `order.cancelled` |
| expire | sweeper | `OPEN` with `expiresAt` ≤ now | `EXPIRED` | `order.expired` |
| admin cancel | ADMIN | `OPEN`, `ACCEPTED`, `PICKED_UP` (`IN_TRANSIT`), `DELIVERED` | `CANCELLED` | `order.cancelled` |
| admin complete | ADMIN | `DELIVERED` | `COMPLETED` | `order.completed` |
| admin unassign | ADMIN | `ACCEPTED` | `OPEN` (`courierId`, `acceptedAt`, `courierContactNote` cleared) | none |

Admin actions need `reason` (1–500 characters) and append `[Admin Cancel by <adminId>: <reason>]` (or `Force-Complete`, `Courier Unassign`) to `specialNotes`.

## Data

`src/database/prisma/schema.prisma`, migrations `20261007120000_init_order_service`, `20261019120000_add_order_rejection_reason`.

| Table | Columns | Notes |
|---|---|---|
| `orders` | `id` uuid PK, `order_code` varchar(20) unique, `requester_id` uuid, `courier_id` uuid?, `supplier_id` uuid, `supplier_name` varchar(128)?, `campus_zone` varchar(64)?, `item_description` text, `special_notes` text?, `dropoff_location` varchar(255), `requester_contact_note` varchar(255)?, `courier_contact_note` varchar(255)?, `reward_credits` int (CHECK > 0), `status` varchar(30) default `PENDING`, `rejection_reason` text?, `expires_at`, `accepted_at`?, `picked_up_at`?, `delivered_at`?, `completed_at`?, `created_at`, `updated_at`, `version` int default 1 | indexes on (`status`, `expires_at`), `requester_id`, `courier_id` |
| `outbox_events` | `id` uuid PK, `event_type` varchar(64), `payload` text (the event JSON), `status` varchar(20) default `PENDING`, `retry_count` int, `created_at`, `updated_at` | index on (`status`, `created_at`); tailed by Debezium CDC |

Seed (`src/database/seed.ts`): when `orders` is empty, inserts two `OPEN` orders (`ORD-98214`, `ORD-54312`) with placeholder requester and supplier uuids and `expiresAt` 180 days ahead. It writes no outbox rows and no escrow in `credit_db`. Diagram: [[Data Model]].

## Tests

- Unit (`npm run test:unit --workspace=@campus-errand/order-service`, `node --test` via tsx): `test/order.service.test.ts` (create validation, `PENDING` order + `order.reservation.requested`, reservation succeeded → `OPEN` or `EXPIRED`, reservation failed → `REJECTED`, supplier missing / inactive / unavailable, accept with and without `courierUsername`, self-accept, single winner, expired accept, happy path to `COMPLETED`, actor checks, cancel rules, expiry sweeper, activity partition, query filters and `PENDING`/`REJECTED` visibility, admin cancel / complete / unassign and `expectedVersion`), `test/app.test.ts` (HTTP routes, 401 without a token, 409 on a second claim, 400 on bad paging, 403 for students on admin routes), `test/outbox.relay.test.ts` (delivered, retry kept `PENDING`, poisoned payload `FAILED`).
- Messaging (`npm run test:messaging --workspace=@campus-errand/order-service`): `test/messaging.integration.test.ts` (real RabbitMQ quorum queue `order-service.events` and `credit.reservation.*` consumption).

See [[Testing and Evidence]].
