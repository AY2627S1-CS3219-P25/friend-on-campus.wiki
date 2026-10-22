<!--
AI Assistance Disclosure:
Tool: Antigravity (model: Claude Opus 4.6), date: 2026-10-22
Scope: Synced Order Service reference to main @ 7c43af1 (PR #162 deterministic sample order seed UUIDs; PR #165 courier POST /:id/unassign, preserved courierId on requester cancel, sample order escrow alignment in credit-service, and 52 unit tests).
Author review: <to be completed by yanhwee>

Tool: Claude Code (model: Claude Fable 5.1 subagent, Claude Fable 5.1 session), date: 2026-10-21
Scope: Merged the author's 2026-10-21 sync with the parallel rewrite and refreshed to main @ 1bcd842: Debezium CDC for the order outbox (debezium-order, escaped routedByValue) and for the Credit results (no polling relay anywhere), the reservation-result consumer, request pipeline, start-up / shutdown and listing diagrams, create request and OrderDTO examples, courier CANCELLED orders in the activity history (PR #157), corrected config defaults, migration and seed facts, test files and the CDC-backed messaging suite, removed docs/ links. Facts as built; no design or rationale content.
Author review: <to be completed by Reallyeasy1>

Tool: Antigravity (model: Gemini 3.1 Pro), date: 2026-10-21
Scope: Synced with main @ c232de6 after consolidating docs/errand-specification.md into the Wiki: updated for the Approach B2 asynchronous reservation saga (202 PENDING -> OPEN/REJECTED via order.reservation.requested and credit.reservation.*), Debezium CDC outbox, order-service.events quorum queue consumer, requesterId/courierId query filters, removed stale outbox.relay.ts / ORDER_OUTBOX_RELAY_ENABLED and status=PICKED_UP query alias references, and removed broken links to deleted docs/ files.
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

Port **8003**, database **`order_db`**, entry `services/order-service/src/index.ts`. Owns the errand lifecycle: create with an asynchronous credit reservation saga (`PENDING → OPEN` or `REJECTED`), list and search, single-winner accept, pickup (`IN_TRANSIT`), deliver, requester confirmation, cancellation, courier unassign, expiry, and admin cancel / complete / unassign. Every transition writes its event to `outbox_events` in the same transaction as the status change; the `debezium-order` container tails that table through PostgreSQL logical replication and publishes each row to `campus.events`. The process holds one broker connection, the consumer of `credit.reservation.succeeded` / `credit.reservation.failed` on the `order-service.events` quorum queue. Built in PR #112; admin routes in PR #116; `courierUsername` on events in PR #121; reservation saga from PR #123; `@campus-errand/messaging` consumer in PR #145; Approach B2 with Debezium CDC and the `requesterId` / `courierId` filters by PR #153; Debezium for every outbox in PR #156; courier `CANCELLED` orders in the activity history in PR #157; deterministic sample order seeding in PR #162; courier unassign (`POST /:id/unassign`), preserving `courierId` on requester cancel, and sample order escrow alignment in PR #165.

See also: [[Architecture]], [[Credit Service]], [[Data Model]].

## How it works

Diagrams drawn from the code on main @ 7c43af1. Solid arrows are HTTP or in-process calls; dotted arrows are triggers, WAL CDC streams, or broker messages.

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
  DBZ["debezium-order container<br/>pgoutput logical decoding of outbox_events"] -. "reads the WAL" .-> DB
  DBZ -. "routing key = event_type,<br/>body = the payload JSON" .-> MQ{{"campus.events"}}
  MQ -. "credit.reservation.succeeded / failed" .-> Q["order-service.events<br/>(quorum queue)"]
  Q --> CONS["messaging/reservation.consumer.ts<br/>via @campus-errand/messaging, prefetch 1"]
  CONS --> S
  SC -.-> SS["supplier-service :8002"]
```

The HTTP layer (`order.routes.ts`) only authenticates and parses; every rule lives in `order.service.ts` (input validation, the supplier lookup, building the event payload) and `order.repository.ts` (state checks, the conditional update and the outbox insert inside one transaction, and the reservation-result transition). The service process never publishes to RabbitMQ: it writes `outbox_events` rows and Debezium Server 2.7 (`docker/debezium/application.properties`, container `campuserrand-debezium-order`) streams them from `order_db.public.outbox_events` to `campus.events`. The one broker connection the process holds is the consumer for the Credit Service's reservation results. The expiry sweeper is the only background timer.

### Order state machine

```mermaid
stateDiagram-v2
  [*] --> PENDING : POST /api/orders (202 Accepted, writes order.reservation.requested)
  PENDING --> OPEN : credit.reservation.succeeded (expiresAt > now, writes order.created)
  PENDING --> EXPIRED : credit.reservation.succeeded (expiresAt <= now, writes order.expired)
  PENDING --> REJECTED : credit.reservation.failed (saves rejection_reason)
  OPEN --> ACCEPTED : /accept (any user except the requester)
  ACCEPTED --> IN_TRANSIT : /pickup (assigned courier, writes order.in_transit)
  IN_TRANSIT --> DELIVERED : /deliver (assigned courier)
  DELIVERED --> COMPLETED : /complete (requester) or /admin/complete
  OPEN --> CANCELLED : /cancel (requester) or /admin/cancel
  ACCEPTED --> CANCELLED : /cancel (requester, courier kept) or /admin/cancel
  IN_TRANSIT --> CANCELLED : /admin/cancel
  DELIVERED --> CANCELLED : /admin/cancel
  ACCEPTED --> OPEN : /unassign (assigned courier) or /admin/unassign (courier cleared, no event)
  OPEN --> EXPIRED : expiry sweeper, expiresAt at or before now
  REJECTED --> [*]
  COMPLETED --> [*]
  CANCELLED --> [*]
  EXPIRED --> [*]
```

Every transition except `PENDING → REJECTED` and courier/admin unassign writes one outbox row in the same transaction as the status change (`order.reservation.requested`, `order.created`, `order.accepted`, `order.in_transit`, `order.delivered`, `order.completed`, `order.cancelled`, `order.expired`). The Credit Service reacts to `order.reservation.requested` (reserve escrow and answer with `credit.reservation.*`), `order.completed` (settle), and `order.cancelled` / `order.expired` (refund); the Notification Service reacts to `order.accepted`, `order.in_transit` and `order.delivered` and acknowledges the other `order.*` keys without a row. A `PENDING` order cannot be cancelled by anyone (409) and is hidden from the open feed; `REJECTED` is terminal. `DISPUTED` exists in the shared `OrderStatus` type but no route sets it.

### Creating an order: the reservation saga (Approach B2)

```mermaid
sequenceDiagram
  actor Req as Requester
  participant OS as order-service
  participant SS as supplier-service
  participant DB as order_db
  participant DBZ as debezium-order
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
  OS-->>Req: 202 Accepted, Location /api/orders/:id, OrderDTO with status PENDING
  DB-)DBZ: WAL logical decoding (pgoutput)
  DBZ-)MQ: order.reservation.requested (eventId = correlationId = orderId)
  MQ-)CS: credit-service.events quorum queue
  CS->>CS: reserve the escrow in one Serializable transaction, write the result to credit_outbox_events
  CS-)MQ: credit.reservation.succeeded or credit.reservation.failed (debezium-credit tails credit_outbox_events)
  MQ-)OS: order-service.events, prefetch 1
  OS->>DB: BEGIN, SELECT orders WHERE id FOR UPDATE
  alt no such order, or requesterId / rewardCredits differ from the event
    OS->>OS: OrderValidationError (permanent): the message is dead-lettered
  else status is no longer PENDING
    OS->>DB: COMMIT, nothing written (duplicate result)
  else failed
    OS->>DB: UPDATE status = REJECTED, rejection_reason = reason, version + 1, COMMIT
  else succeeded and expiresAt at or before now
    OS->>DB: UPDATE status = EXPIRED, version + 1, INSERT outbox_events order.expired, COMMIT
  else succeeded in time
    OS->>DB: UPDATE status = OPEN, version + 1, INSERT outbox_events order.created, COMMIT
  end
  Req->>OS: GET /api/orders/:id (poll until the status is not PENDING)
  OS-->>Req: 200 OrderDTO
```

`handleCreateOrder` in `order.service.ts` validates, looks the supplier up and then calls `repository.createOrderWithOutbox` with a `CreditReservationRequestEvent` whose `eventId` and `correlationId` are both the new order id. `POST /api/orders` never calls the Credit Service over HTTP and no credit check happens on the request path: the row is committed as `PENDING` and the route answers 202 with `Location: /api/orders/<id>` and the message "Order received. Awaiting credit reservation." The outcome arrives on the consumer side (`messaging/reservation.consumer.ts` → `handleReservationResult` → `repository.applyReservationResult`), which locks the row with `SELECT … FOR UPDATE`, re-checks the requester and amount against the event, treats a row that is no longer `PENDING` as an already-applied result, and otherwise moves it to `OPEN` (writing `order.created`), `REJECTED` (storing the event's `reason`, which the parser requires on a failed result) or `EXPIRED` (writing `order.expired`, which makes the Credit Service refund the hold it just placed). `rejectionReason` is part of the `OrderDTO`. While an order is `PENDING` or `REJECTED`, it is hidden from the public feed and visible only to its requester or an `ADMIN`.

### Accepting: exactly one winner

```mermaid
sequenceDiagram
  actor A as Courier A
  actor B as Courier B
  participant OS as order-service
  participant DB as order_db
  par A's request
    A->>OS: POST /api/orders/:id/accept
    OS->>DB: BEGIN, SELECT the order (OPEN, version 2)
    OS->>OS: not the requester, status OPEN, expiresAt in the future
    OS->>DB: UPDATE orders SET status = ACCEPTED, courier_id = A, accepted_at = now, version = 3<br/>WHERE id = :id AND status = OPEN AND version = 2
    DB-->>OS: 1 row
    OS->>DB: INSERT outbox_events order.accepted, COMMIT
    OS-->>A: 200 ACCEPTED
  and B's request
    B->>OS: POST /api/orders/:id/accept
    OS->>DB: BEGIN, SELECT the order
    OS->>DB: UPDATE ... WHERE status = OPEN AND version = 2
    DB-->>OS: 0 rows
    OS-->>B: 409 claimed by another courier concurrently
  end
```

The `WHERE status = 'OPEN' AND version = <version read>` clause is the whole locking strategy: PostgreSQL lets only one of two concurrent updates match the row, the other sees zero rows and the transaction is rolled back with a 409. If B's read already sees `ACCEPTED` it fails earlier with 409 "already been claimed or is no longer open". (An order that went through the saga is at version 2 when it becomes `OPEN`: 1 from the insert, 2 from the `PENDING → OPEN` transition; the seeded sample orders are inserted directly as `OPEN` at version 1.) Pickup, deliver, complete and cancel use the same clause with the expected status and, where relevant, `courier_id` or `requester_id`; the admin routes add the optional `expectedVersion` from the portal.

### Outbox to broker: Debezium CDC

```mermaid
flowchart TD
  W["any transition commits an outbox_events row<br/>(id = eventId, aggregate_type = order, aggregate_id = orderId,<br/>event_type, payload = the event JSON, status = PENDING)"] --> WAL["PostgreSQL WAL<br/>(postgres runs with wal_level = logical)"]
  WAL --> DBZ["Debezium Server 2.7 (campuserrand-debezium-order)<br/>PostgresConnector, plugin pgoutput, topic prefix campus,<br/>table.include.list = public.outbox_events,<br/>offsets in the debezium_data volume"]
  DBZ --> SMT["EventRouter SMT<br/>route.by.field = event_type,<br/>topic = the event_type value,<br/>payload expanded as bare JSON (no schema envelope)"]
  SMT --> SINK["RabbitMQ sink as order_service<br/>exchange campus.events,<br/>routing key = topic name = event_type"]
  SINK --> MQ{{"campus.events"}}
```

The service writes the row and forgets about it: there is no relay loop, no `trigger()` and nothing in the process that marks a row `DELIVERED` (the `status` and `retry_count` columns are left at their defaults). Debezium connects to `order_db` as `postgres`, reads inserts to `public.outbox_events` from the logical replication stream, keeps its position in `/debezium/data/offsets.dat` (the `debezium_data` volume) and publishes each insert to `campus.events` with the `event_type` column as the routing key and the `payload` column as the message body (`table.field.event.id = id`, `event.key = aggregate_id`). The topic replacement is written as `debezium.transforms.outbox.route.topic.replacement=\\${routedByValue}`: `Properties.load` consumes one backslash and SmallRye Config needs the remaining `\${` to pass the literal `${routedByValue}` placeholder to the SMT (PR #155). Compose starts the container after `postgres`, `rabbitmq` and a healthy `order-service`, with `restart: unless-stopped`. While the container is down, rows accumulate in the WAL and are delivered when it comes back; the service itself keeps answering requests.

### Consuming reservation results

```mermaid
flowchart TD
  D["delivery from order-service.events<br/>(x-delivery-count from the broker, 0 on the first delivery)"] --> P["parseReservationResult:<br/>JSON, eventType = routing key, four UUIDs,<br/>rewardCredits 1 to 2147483647, timestamp parseable,<br/>failed needs reason 1 to 500 characters"]
  P --> H["handleReservationResult → applyReservationResult"]
  H -- "returned" --> ACK["ACK"]
  H -- "threw" --> K{"classifyReservationFailure"}
  K -- "OrderError (bad message, unknown order,<br/>requester or amount mismatch)" --> PERM["permanent: invalid_reservation_result"]
  K -- "Prisma / PostgreSQL connectivity codes<br/>(P1001, P1002, P1008, P1017, P2024, P2034, P2037,<br/>08xxx, 53300, 57P01..03, 40001, 40P01, ECONNREFUSED ...)" --> INFRA["infrastructure: dependency_unavailable"]
  K -- "anything else" --> TR["transient: processing_failure"]
  PERM --> DROP["DROP: basic.nack requeue = false<br/>→ x-dead-letter-exchange order-service.events.dlq<br/>→ queue order-service.events.dlq"]
  TR --> LIM{"x-delivery-count below ORDER_RETRY_LIMIT (5)?"}
  LIM -- no --> DROP
  LIM -- yes --> WAIT["sleep ORDER_RETRY_DELAY_MS (5 s)<br/>holding the single prefetch slot"]
  INFRA --> WAIT
  WAIT --> REQ["REQUEUE: basic.nack requeue = true<br/>(the quorum queue increments x-delivery-count)"]
```

`startReservationConsumer` is a thin wrapper over `startRabbitConsumer` from `packages/messaging` (`rabbitmq-client`). On start it declares the dead-letter queue, then the main queue `order-service.events` as a **quorum queue** with `x-dead-letter-exchange` and `x-dead-letter-routing-key` set to `order-service.events.dlq`, asserts the `campus.events` topic exchange and the `order-service.events.dlq` direct exchange, binds the DLQ to its exchange and the main queue to `credit.reservation.succeeded` and `credit.reservation.failed`, and consumes with `prefetch 1`, one handler at a time. There is no retry queue: a retry is a `REQUEUE` after an in-process sleep, and the broker's own `x-delivery-count` header is the retry counter (no delivery limit is configured on the queue, so an infrastructure failure is requeued without bound). Every failure is logged as one JSON line (`rabbitmq_consumer_failure` with queue, routing key, message id, category, reason, delivery count and `retry` / `dlq`). A connection error is fatal: the consumer closes and `index.ts` runs `shutdown(true)`, and Compose restarts the container.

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
```

The sweeper is the only transition that does not use the `version` column: `status = 'OPEN'` alone is enough, because the only competing writers (accept, cancel, admin cancel) all change the status. A failing candidate is logged and the loop continues; a failing sweep is retried at the next tick. Before the sweeper runs, an overdue `OPEN` order is already hidden from `GET /api/orders` and refused by accept with 409. `PENDING` orders are not swept: a reservation that succeeds after the deadline is expired by the reservation consumer instead (see the saga above).

### Courier path: pickup, deliver, confirm

```mermaid
sequenceDiagram
  actor Cour as Courier
  actor Req as Requester
  participant OS as order-service
  participant DB as order_db
  participant MQ as campus.events (via debezium-order)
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
    OS->>DB: UPDATE orders SET status = IN_TRANSIT, picked_up_at = now, version + 1<br/>WHERE id AND status = ACCEPTED AND version = read AND courier_id = caller
    alt 0 rows
      OS-->>Cour: 409 errand was modified concurrently
    else 1 row
      OS->>DB: INSERT outbox_events order.in_transit (courierUsername when the token has it), COMMIT
      OS-->>Cour: 200 IN_TRANSIT
      DB-)MQ: order.in_transit
    end
  end
  Cour->>OS: POST /api/orders/:id/deliver
  OS->>DB: same shape, courier_id = caller, status IN_TRANSIT to DELIVERED, delivered_at = now
  OS->>DB: INSERT outbox_events order.delivered, COMMIT
  OS-->>Cour: 200 DELIVERED
  DB-)MQ: order.delivered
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
    DB-)MQ: order.completed
    MQ-)CS: settle the escrow to the courier
  end
```

`handlePickupOrder`, `handleDeliverOrder` and `handleCompleteOrder` in `order.service.ts` each look the order up once (404 if missing), build the event with a fresh `eventId`, then hand it to the repository function of the same name in `order.repository.ts`. Inside the transaction the actor check comes before the state check, so a stranger gets 403 even on an order in the wrong state. The `updateMany` clause names the actor column as well as the status and version, and a zero-row result is a 409 even though the read a moment earlier passed. The event leaves through Debezium once the transaction commits.

The `courierUsername` on `order.accepted`, `order.in_transit` and `order.delivered` is the `username` claim of the caller's token, passed from `order.routes.ts` through `resolvePrincipal`; a token without the claim produces an event without the field. `order.completed` carries `courierId` (empty string if the row had none) and `rewardCredits`, which is what the Credit Service needs to settle.

### Requester cancel

```mermaid
sequenceDiagram
  actor Req as Requester
  participant OS as order-service
  participant DB as order_db
  participant MQ as campus.events (via debezium-order)
  participant CS as credit-service
  Req->>OS: POST /api/orders/:id/cancel
  OS->>DB: findOrderById
  alt no row
    OS-->>Req: 404
  end
  OS->>DB: BEGIN, SELECT the order
  alt requester_id is not the caller
    OS-->>Req: 403 only the requester can cancel this errand
  else PENDING
    OS-->>Req: 409 cannot cancel while credit reservation is still pending
  else IN_TRANSIT, DELIVERED or COMPLETED
    OS-->>Req: 409 already picked up or completed
  else CANCELLED, EXPIRED or REJECTED
    OS-->>Req: 409 already in terminal state
  else OPEN or ACCEPTED
    OS->>DB: UPDATE orders SET status = CANCELLED, version + 1 (courier_id kept)<br/>WHERE id AND status = read status AND version = read AND requester_id = caller
    alt 0 rows (accepted, expired or cancelled in between)
      OS-->>Req: 409 errand was modified concurrently
    else 1 row
      OS->>DB: INSERT outbox_events order.cancelled (orderCode, requesterId, rewardCredits), COMMIT
      OS-->>Req: 200 CANCELLED
      DB-)MQ: order.cancelled
      MQ-)CS: refund the escrow to the requester
      MQ-)MQ: notification-service acknowledges, no notification
    end
  end
```

A requester may cancel while the order is `OPEN` or `ACCEPTED` (`handleCancelOrder` in `order.repository.ts`); from `ACCEPTED` the row's `courier_id`, `accepted_at` and `courier_contact_note` are preserved so the cancelled errand stays in the courier's activity `history` (PR #165). A `PENDING` order is refused with its own 409 message. The conditional update matches on the status that was read, so a cancel racing an accept (or the expiry sweeper) ends with a 409 for whichever write came second. The courier is not told: `order.cancelled` is acknowledged by the Notification Service without a row, and the only downstream effect is the refund in the Credit Service.

### Admin intervention

```mermaid
sequenceDiagram
  actor Adm as Admin portal
  participant R as order.routes.ts
  participant S as order.service.ts
  participant DB as order_db
  participant MQ as campus.events (via debezium-order)
  Adm->>R: POST /api/orders/:id/admin/cancel { reason, expectedVersion? }
  R->>R: authenticate, then ensureAdminRole
  alt role is not ADMIN
    R-->>Adm: 403 administrator access is required
  end
  R->>S: adminCancelOrder(id, adminId, body)
  S->>S: reason required, trimmed, 1 to 500 characters (else 400)
  S->>DB: findOrderById (404 if missing)
  S->>DB: BEGIN, SELECT the order
  alt PENDING
    S-->>Adm: 409 cannot cancel while credit reservation is still pending
  else COMPLETED, CANCELLED, EXPIRED or REJECTED
    S-->>Adm: 409 already in terminal state
  else expectedVersion sent and differs from the row
    S-->>Adm: 409 modified concurrently (expected v, got w)
  else
    S->>DB: UPDATE orders SET status = CANCELLED, version + 1,<br/>special_notes = notes + " | [Admin Cancel by adminId: reason]"<br/>WHERE id AND status = read status AND version = read
    S->>DB: INSERT outbox_events order.cancelled (rewardCredits), COMMIT
    S-->>Adm: 200 CANCELLED
    DB-)MQ: order.cancelled
  end
  note over Adm,MQ: /admin/complete: only from DELIVERED, tag [Admin Force-Complete by ...], completed_at = now, writes order.completed
  note over Adm,MQ: /admin/unassign: only from ACCEPTED, tag [Admin Courier Unassign by ...], clears courier_id, accepted_at and courier_contact_note, back to OPEN, writes no outbox row
```

The three admin routes share one shape (`handleAdminCancelOrder`, `handleAdminCompleteOrder`, `handleAdminUnassignOrder` in `order.repository.ts`): the audit tag is appended to `special_notes` with a `" | "` separator (or becomes the whole field when it was empty), the row is updated with the same `status` and `version` clause as the user routes, and `expectedVersion` from the portal is compared against the row before that update. Admin cancel is allowed from `OPEN`, `ACCEPTED`, `IN_TRANSIT` and `DELIVERED` (the admin portal offers it as "Dispute Cancel" next to "Force Complete" on a `DELIVERED` order) and keeps `courier_id` on the row; `PENDING` and `REJECTED` are refused like the terminal states. The role check is the only place in the service that reads `role`: `ensureAdminRole` runs after `authenticate` and answers 401 when there is no principal and 403 when the role is not `ADMIN`.

### A request through the service

```mermaid
flowchart TD
  IN["HTTP request on /api/orders/..."] --> JSON{"express.json parses the body?"}
  JSON -- no --> E400J["400 Invalid JSON request body<br/>(app-level jsonParseErrorHandler)"]
  JSON -- yes --> AUTH{"authenticate"}
  AUTH -- "JWT_PUBLIC_KEY set:<br/>@campus-errand/auth authMiddleware" --> TOK{"Bearer token valid?"}
  AUTH -- "no key and ORDER_DEV_AUTH=1:<br/>x-user-id and x-user-role headers" --> DEV{"x-user-id present?"}
  TOK -- "missing" --> E401["401 MISSING_TOKEN"]
  TOK -- "expired" --> E401b["401 TOKEN_EXPIRED"]
  TOK -- "bad signature, issuer, audience or shape" --> E401c["401 INVALID_TOKEN"]
  DEV -- no --> E401d["401 missing authentication token or x-user-id header"]
  TOK -- ok --> P["res.locals.auth = { userId, sessionId, role, username? }"]
  DEV -- yes --> P
  P --> ADM{"/admin/* route?"}
  ADM -- "yes, ensureAdminRole" --> ROLE{"role is ADMIN?"}
  ROLE -- no --> E403a["403 Administrator access is required"]
  ROLE -- yes --> H
  ADM -- no --> H["route handler: parse page and limit,<br/>resolvePrincipal"]
  H -- "page or limit not an integer at least 1, limit above 100" --> E400p["400 OrderValidationError"]
  H -- "requesterId or courierId filter for another user without ADMIN" --> E403f["403 OrderAuthorizationError"]
  H -- "GET /:id on a PENDING or REJECTED order of someone else without ADMIN" --> E403f
  H --> SVC["order.service.ts handler"]
  SVC -- "body or reason fails validation,<br/>supplier missing or inactive, self-accept" --> E400["400"]
  SVC -- "supplier-service unreachable or 5xx" --> E503["503"]
  SVC -- "findOrderById returns null" --> E404["404"]
  SVC --> REPO["order.repository.ts<br/>one transaction: read, check, conditional update, outbox row"]
  REPO -- "caller is not the courier or requester" --> E403["403 OrderAuthorizationError"]
  REPO -- "wrong status, PENDING, expired, 0 rows updated,<br/>expectedVersion mismatch" --> E409["409 OrderStateConflictError"]
  REPO -- committed --> OK["200 (or 202 for create) { success, data, message }"]
  SVC -- "anything that is not an OrderError" --> E500["500 Internal server error<br/>(domainErrorHandler)"]
```

Every route is wrapped by `asyncRoute`, which forwards a rejected promise to the router's `domainErrorHandler`: an `OrderError` subclass answers with its own status (`OrderValidationError` and `SelfAcceptForbiddenError` 400, `OrderAuthorizationError` 403, `OrderNotFoundError` 404, `OrderStateConflictError` 409, the plain `OrderError('...', 503)` for an unreachable Supplier Service), anything else is logged and answered 500. The body is always `{ success: false, error }`; only the auth middleware adds a `code`.

`buildAuthMiddleware` in `index.ts` chooses the authentication once at start-up. With `JWT_PUBLIC_KEY` set it is the shared `authMiddleware`; without it the process refuses to start unless `ORDER_DEV_AUTH` is `1` or `true`, in which case the identity is taken from the `x-user-id` header (role from `x-user-role`, default `STUDENT`, session id `dev-session`) and a warning is logged.

### Start-up and shutdown

```mermaid
sequenceDiagram
  participant P as process
  participant IDX as index.ts main()
  participant DB as order_db (Prisma)
  participant MQ as RabbitMQ
  participant SW as expiry sweeper
  participant HTTP as Express server
  P->>IDX: node dist/index.js (after prisma migrate deploy and the seed)
  IDX->>IDX: buildAuthMiddleware (throws without JWT_PUBLIC_KEY unless ORDER_DEV_AUTH)
  IDX->>DB: prisma.$connect()
  IDX->>DB: findFirst on orders and outbox_events (errors ignored, a table probe)
  IDX->>MQ: startReservationConsumer: connect (RABBITMQ_TIMEOUT_MS), declare the DLQ, the quorum queue, both exchanges and the bindings, consume with prefetch 1
  alt the broker cannot be reached within the timeout
    IDX->>IDX: Startup failed, shutdown(true), exit code 1
  end
  IDX->>SW: createExpirySweeper, start(): one sweep now, then every 30 s
  IDX->>HTTP: createApp, app.listen(PORT)
  note over IDX,HTTP: /health answers UP at once, /ready answers 200 only while not stopping, the consumer is ready and SELECT 1 succeeds
  alt the consumer's connection errors later
    MQ-->>IDX: onFatal: shutdown(true)
  end
  P->>IDX: SIGTERM or SIGINT (once)
  IDX->>IDX: stopping = true (/ready now 503)
  IDX->>MQ: consumer.close(): cancel the consumer, close the connection (an unacked message returns to the queue)
  IDX->>SW: sweeper.stop(): clear the timer (an in-flight sweep finishes on its own)
  IDX->>HTTP: server.close(): stop accepting, wait for open requests
  IDX->>DB: prisma.$disconnect()
  IDX-->>P: exit (code 1 if any step failed)
```

Start-up is `main()` in `index.ts`. The broker is contacted at start-up: `startReservationConsumer` must connect and declare its queue before the HTTP server listens, so a broker that is unreachable keeps the service from starting (Compose waits for a healthy `rabbitmq` first). The sweeper timer is `unref`'d, so it never keeps the process alive on its own.

Shutdown runs once, whichever signal arrives first, in the order shown; there is no overall deadline, so a request still open when `server.close()` is called is waited for. The readiness probe flips to 503 at the first step, which is what Compose and the gateway healthcheck see. A write that lands between `consumer.close()` and `server.close()` still commits its outbox row; Debezium delivers it independently of the service process.

### Listing and activity

```mermaid
flowchart TD
  subgraph LIST["GET /api/orders"]
    L0["page and limit: integers at least 1, limit at most 100,<br/>defaults 1 and 50"] --> LF{"requesterId or courierId given?"}
    LF -- "yes, for another user, caller not ADMIN" --> L403["403"]
    LF -- "yes, not a UUID" --> LE["{ data: [], total: 0 }"]
    LF -- "yes" --> L1D["default status = ALL"]
    LF -- "no" --> L1O["default status = OPEN"]
    L1D --> L1{"status"}
    L1O --> L1
    L1 -- "OPEN" --> L2["status = OPEN AND expires_at after now"]
    L1 -- "ALL" --> L3["no status filter; without ADMIN:<br/>status not in (PENDING, REJECTED) OR requester_id = me"]
    L1 -- "PENDING or REJECTED" --> L4a["status = value; without ADMIN also requester_id = me"]
    L1 -- "anything else" --> L4["status = value upper-cased<br/>(no check that it is a real status)"]
    L2 --> L5
    L3 --> L5
    L4a --> L5
    L4 --> L5["requester_id = filter, courier_id = filter<br/>campusZone: trimmed, case-insensitive equality<br/>search: case-insensitive contains over<br/>order_code, item_description, dropoff_location, supplier_name,<br/>plus requester_id = term OR courier_id = term when the term is a UUID"]
    L5 --> L6["findMany ORDER BY created_at DESC<br/>skip (page - 1) x limit, take limit"]
    L5 --> L7["count with the same WHERE"]
    L6 --> L8["{ data: OrderDTO[], total }"]
    L7 --> L8
  end
  subgraph ACT["GET /api/orders/user/activity"]
    A0["every order where requester_id = me OR courier_id = me,<br/>newest first"] --> A1{"for each row"}
    A1 -- "I am the requester" --> A2{"COMPLETED, CANCELLED, EXPIRED, REJECTED,<br/>or OPEN with expires_at at or before now?"}
    A2 -- yes --> AH["history"]
    A2 -- no --> AR["requested (PENDING included)"]
    A1 -- "I am the courier" --> A3{"status"}
    A3 -- "ACCEPTED, IN_TRANSIT, DELIVERED" --> AD["delivering"]
    A3 -- "COMPLETED or CANCELLED" --> AH2["history (once, even if I was also the requester)"]
    A3 -- "anything else" --> AN["not listed"]
  end
```

`handleListOrders` in `order.repository.ts` builds one Prisma `where` object and runs `findMany` and `count` together, so `total` counts the filtered set, not the page. The default view is the open feed: `OPEN` and not yet due, which is why an overdue order disappears from the list before the sweeper marks it `EXPIRED`. `status=ALL` is what the admin portal sends. A caller who is not an admin never sees another user's `PENDING` or `REJECTED` rows, whichever status filter is used. The `requesterId` and `courierId` query parameters (PR #153) are checked in the route: without `ADMIN` they must equal the caller's own id (403 otherwise), and when either is present the default status becomes `ALL`.

`handleGetUserActivity` loads the caller's orders in one query and partitions them in memory: an order the caller requested goes to `requested` until it reaches a terminal state (`REJECTED` included) or passes its `expiresAt`, so a `PENDING` order appears in `requested` while its reservation is in flight; an order the caller is delivering stays in `delivering` until it is completed or cancelled. Since PRs #157 and #165 a courier's order that was cancelled by either an admin or the requester keeps `courier_id` and appears in the courier's `history`; an order the courier dropped via `POST /:id/unassign` (or an admin unassigned) returns to `OPEN` with `courier_id = null`.

## Run

```bash
npm run db:generate --workspace=@campus-errand/order-service
npm run db:deploy   --workspace=@campus-errand/order-service   # scripts/prisma-migrate.mjs order deploy
npm run db:seed     --workspace=@campus-errand/order-service   # needs SEED_SAMPLE_ORDERS=true
npm run dev -- order                                            # scripts/dev.mjs; or `npm run dev` for everything
```

`db:migrate` / `db:deploy` go through `scripts/prisma-migrate.mjs`, which loads `.env` (service folder, then repo root) and falls back to `ORDER_DATABASE_URL`, then `postgresql://order_svc:order-service-dev@localhost:5432/order_db`. In Docker the container start command runs `prisma migrate deploy`, then the seed (a failure is logged and start-up continues), then `exec node dist/index.js`. The reservation consumer needs the broker at start-up (see above); on the host that is the `order_service` account on `localhost:5672`. For host-based development the outbox is only delivered while the Debezium connectors run: `docker compose up --no-deps -d debezium-user debezium-order debezium-credit` with PostgreSQL and RabbitMQ up and all three databases migrated (README).

## Configuration (`src/config.ts`)

| Variable | Used for | Default | Compose value |
|---|---|---|---|
| `PORT` (or `ORDER_SERVICE_PORT`) | HTTP port | `8003` | `8003` |
| `DATABASE_URL` (or `ORDER_DATABASE_URL`) | Prisma connection | `postgresql://order_svc:order-service-dev@localhost:5432/order_db` | `postgresql://order_svc:order-service-dev@postgres:5432/order_db` |
| `SUPPLIER_SERVICE_URL` | supplier lookup | `http://localhost:8002` | `http://supplier-service:8002` |
| `JWT_PUBLIC_KEY` | access-token verification | empty (start-up fails unless `ORDER_DEV_AUTH=1`) | from `.env`, required |
| `JWT_ISSUER`, `JWT_AUDIENCE` | required `iss` / `aud` | `friend-on-campus-user-service`, `friend-on-campus-services` | same |
| `RABBITMQ_URL` | reservation-result consumer | `amqp://order_service:order-service-dev@localhost:5672/campus` | `…@rabbitmq:5672/campus` |
| `EVENTS_EXCHANGE` | exchange the queue is bound to | `campus.events` | not set |
| `RABBITMQ_TIMEOUT_MS` | broker connect / acquire timeout (≥ 1000) | `5000` | not set |
| `ORDER_RETRY_DELAY_MS` | sleep before a requeue (≥ 1) | `5000` | not set |
| `ORDER_RETRY_LIMIT` | `x-delivery-count` ceiling for transient failures (≥ 0) | `5` | not set |
| `EXPIRY_SWEEPER_INTERVAL_MS` | expiry sweep period (≥ 5000) | `30000` | not set |
| `SEED_SAMPLE_ORDERS` | `true` lets the seed insert the four sample orders | unset (seed does nothing) | `${SEED_SAMPLE_ORDERS:-true}` |
| `ORDER_DEV_AUTH` | `1` or `true`: with no `JWT_PUBLIC_KEY`, identity is taken from the `x-user-id` (and `x-user-role`) headers | unset | not set |

Fixed in code: queue `order-service.events`, dead-letter exchange and queue `order-service.events.dlq`. `CREDIT_SERVICE_URL`, `OUTBOX_RELAY_INTERVAL_MS` and `OUTBOX_BATCH_SIZE` no longer exist. `config.ts` loads `.env` from the service folder and then the repository root. The Debezium side is configured in `docker/debezium/application.properties`, not through the service's environment.

## API (mounted at `/api/orders`; every route needs an access token)

`:id` is the order uuid or its `orderCode` (`ORD-` + 8 hex characters).

| Method and path | Who | Body | Success |
|---|---|---|---|
| `GET /` | any token (`requesterId` / `courierId` filters: ADMIN or the matching user) | — | 200 `{ success, data: OrderDTO[], total }` |
| `GET /user/activity` | any token | — | 200 `{ data: { requested, delivering, history } }` for the caller |
| `GET /:id` | any token; a `PENDING` or `REJECTED` order only its requester or ADMIN | — | 200 `{ data: OrderDTO }` |
| `POST /` | any token (becomes the requester) | `CreateOrderRequest` | **202** `{ data: OrderDTO (status PENDING), message: "Order received. Awaiting credit reservation." }`, header `Location: /api/orders/<id>` |
| `POST /:id/accept` | any token except the requester | optional `{ courierContactNote }` (≤ 255) | 200 `ACCEPTED` order |
| `POST /:id/unassign` | assigned courier | — | 200 `OPEN` order, courier, `acceptedAt` and `courierContactNote` cleared |
| `POST /:id/pickup` | assigned courier | — | 200 `IN_TRANSIT` order |
| `POST /:id/deliver` | assigned courier | — | 200 `DELIVERED` order |
| `POST /:id/complete` | requester | — | 200 `COMPLETED` order |
| `POST /:id/cancel` | requester | — | 200 `CANCELLED` order |
| `POST /:id/admin/cancel` | ADMIN | `{ reason, expectedVersion? }` | 200 `CANCELLED` order |
| `POST /:id/admin/complete` | ADMIN | `{ reason, expectedVersion? }` | 200 `COMPLETED` order |
| `POST /:id/admin/unassign` | ADMIN | `{ reason, expectedVersion? }` | 200 `OPEN` order, courier cleared |

List query parameters:

| Parameter | Effect |
|---|---|
| `status` | absent: `OPEN` orders with `expiresAt` in the future (or `ALL` when `requesterId` / `courierId` is given); `ALL`: every order; any other value: that status (upper-cased). Without `ADMIN`, `PENDING` and `REJECTED` rows of other users are excluded whatever the filter |
| `requesterId`, `courierId` | equality on the column; ADMIN or the caller's own id only (403 otherwise); a value that is not a UUID returns an empty list |
| `campusZone` | case-insensitive equality |
| `search` | case-insensitive "contains" over `orderCode`, `itemDescription`, `dropoffLocation`, `supplierName`; a UUID also matches `requesterId` or `courierId` exactly |
| `page`, `limit` | integers ≥ 1; `limit` ≤ 100, default 50; newest first |

Activity: `requested` = the caller's own orders that are not `COMPLETED`, `CANCELLED`, `EXPIRED`, `REJECTED` or past `expiresAt` (so `PENDING` ones are included); `delivering` = orders the caller couriers in `ACCEPTED`, `IN_TRANSIT`, `DELIVERED`; `history` = the caller's own finished, rejected or expired orders plus `COMPLETED` or `CANCELLED` orders where the caller is still the courier.

Create request (`CreateOrderRequest`; the student app's form sends `durationMinutes` from its 30–1440 input, default 30):

```json
{
  "supplierId": "4f6c2c1e-…",
  "itemDescription": "1x Iced Latte, less ice",
  "dropoffLocation": "COM1 Level 2 lounge",
  "rewardCredits": 10,
  "durationMinutes": 30,
  "specialNotes": "Oat milk if available",
  "requesterContactNote": "Grey backpack"
}
```

| Field | Rule |
|---|---|
| `supplierId` | required UUID; the supplier must exist and be active |
| `itemDescription` | required, trimmed, ≤ 1000 |
| `dropoffLocation` | required, trimmed, ≤ 255 |
| `rewardCredits` | required integer 1–2147483647; whether the requester can afford it is decided by the Credit Service after the 202 |
| `durationMinutes` | optional integer 30–1440, default 30; sets `expiresAt` |
| `specialNotes`, `requesterContactNote` | optional, ≤ 1000 and ≤ 255 |

Response `data` (`OrderDTO`), here after the reservation succeeded:

```json
{
  "id": "0b8e…", "orderCode": "ORD-3FA91C0D", "requesterId": "95a7…", "courierId": null,
  "supplierId": "4f6c…", "supplierName": "<supplier name>", "campusZone": "<supplier campus zone>",
  "itemDescription": "1x Iced Latte, less ice", "specialNotes": "Oat milk if available",
  "dropoffLocation": "COM1 Level 2 lounge", "requesterContactNote": "Grey backpack",
  "rewardCredits": 10, "status": "OPEN", "rejectionReason": null, "expiresAt": "2026-10-21T10:30:00.000Z",
  "acceptedAt": null, "pickedUpAt": null, "deliveredAt": null, "completedAt": null,
  "createdAt": "2026-10-21T10:00:00.000Z", "version": 2
}
```

The 202 from `POST /` returns the same shape with `"status": "PENDING"` and `"version": 1`; a refused reservation ends as `"status": "REJECTED"` with `rejectionReason` (for example "Insufficient available credits for escrow hold"). `supplierName` and `campusZone` are copied from the Supplier Service at creation (`campusZone` falls back to `Campus`).

Errors: body `{ success: false, error }`.

| Status | When |
|---|---|
| 400 | validation failure; supplier missing or inactive; accepting one's own errand; bad `page` / `limit`; invalid JSON |
| 401 | no or invalid token (`MISSING_TOKEN`, `INVALID_TOKEN`, `TOKEN_EXPIRED` from `@campus-errand/auth`) |
| 403 | not the assigned courier / not the requester; admin route without `ADMIN`; `requesterId` / `courierId` filter for another user; reading someone else's `PENDING` / `REJECTED` order |
| 404 | order not found |
| 409 | wrong state for the action; `PENDING` (cancel, admin cancel); already claimed; expired; concurrent modification; `expectedVersion` mismatch |
| 503 | Supplier Service unreachable |

`GET /health` (process up) and `GET /ready` (consumer connected and database answers; 503 while stopping).

## Behaviour

### State machine

| Action | Who | From | To | Event |
|---|---|---|---|---|
| create | requester | — | `PENDING` | `order.reservation.requested` |
| reservation succeeded | reservation consumer | `PENDING`, `expiresAt` in the future | `OPEN` | `order.created` |
| reservation failed | reservation consumer | `PENDING` | `REJECTED` (`rejectionReason`) | none |
| reservation succeeded late | reservation consumer | `PENDING`, `expiresAt` ≤ now | `EXPIRED` | `order.expired` |
| accept | any user but the requester | `OPEN`, `expiresAt` in the future | `ACCEPTED` (`courierId`, `acceptedAt`, `courierContactNote` set) | `order.accepted` |
| pickup | assigned courier | `ACCEPTED` | `IN_TRANSIT` (`pickedUpAt`) | `order.in_transit` |
| deliver | assigned courier | `IN_TRANSIT` | `DELIVERED` (`deliveredAt`) | `order.delivered` |
| complete | requester | `DELIVERED` | `COMPLETED` (`completedAt`) | `order.completed` |
| cancel | requester | `OPEN`, `ACCEPTED` | `CANCELLED` (`courierId` kept) | `order.cancelled` |
| unassign | assigned courier | `ACCEPTED` | `OPEN` (`courierId`, `acceptedAt`, `courierContactNote` cleared) | none |
| expire | sweeper | `OPEN` with `expiresAt` ≤ now | `EXPIRED` | `order.expired` |
| admin cancel | ADMIN | `OPEN`, `ACCEPTED`, `IN_TRANSIT`, `DELIVERED` | `CANCELLED` (`courierId` kept) | `order.cancelled` |
| admin complete | ADMIN | `DELIVERED` | `COMPLETED` | `order.completed` |
| admin unassign | ADMIN | `ACCEPTED` | `OPEN` (`courierId`, `acceptedAt`, `courierContactNote` cleared) | none |

Admin actions need `reason` (1–500 characters) and append `[Admin Cancel by <adminId>: <reason>]` (or `Force-Complete`, `Courier Unassign`) to `specialNotes`. `OrderStatus` in `common-dtos` also lists `DISPUTED`; no route sets it.

Events from accept, pickup and deliver carry `courierUsername` when the caller's token has the `username` claim; `order.completed` carries `courierId` and `rewardCredits`; `order.cancelled` and `order.expired` carry `rewardCredits`; `order.reservation.requested` carries `correlationId`, `orderId`, `requesterId` and `rewardCredits` (its `eventId` and `correlationId` equal the order id).

### Concurrency

- Every transition runs in one transaction: read the row, check actor and state, then `updateMany` with `WHERE id, status = <expected>, version = <read version>` (plus `courierId` or `requesterId` where relevant) and `version + 1`. Zero rows updated → 409. The outbox row is inserted in the same transaction.
- Accept: of concurrent accepts on one `OPEN` order exactly one updates the row; the others get 409 ("already been claimed or is no longer open" or "claimed by another courier concurrently").
- Reservation results: the consumer takes a `SELECT … FOR UPDATE` lock on the order row, so two copies of the same result (or a success racing a failure) are serialised; the second finds the row no longer `PENDING` and changes nothing. A result whose requester or amount do not match the row is a permanent failure (dead-lettered).
- Admin routes additionally compare the optional `expectedVersion` with the stored `version` (409 on mismatch).
- Expiry sweeper: every `EXPIRY_SWEEPER_INTERVAL_MS`, up to 50 `OPEN` orders with `expiresAt` ≤ now, each in its own transaction with `WHERE status = 'OPEN'`, so an order accepted in between is not expired.

### Create and escrow

Supplier lookup, then the order insert as `PENDING` and the `order.reservation.requested` outbox row in one transaction, answered with 202. The Credit Service reserves the escrow when it consumes that event and answers with `credit.reservation.succeeded` or `credit.reservation.failed` (written to its `credit_outbox_events` and published by `debezium-credit`); the reservation consumer moves the order to `OPEN` (writing `order.created`), `REJECTED` or, when the deadline has already passed, `EXPIRED` (writing `order.expired`, which refunds the hold). There is no HTTP call to the Credit Service and no compensating path on the request side. Settlement and refund are done by the Credit Service from `order.completed`, `order.cancelled` and `order.expired`. See [[Architecture]] and [[Credit Service]].

### Outbox delivery

Rows in `outbox_events` are published by the `debezium-order` container, not by the service: routing key = `event_type`, body = `payload` (the event JSON), exchange `campus.events`, as the `order_service` broker account (`docker/rabbitmq/definitions.json` lets that account write the seven `order.*` lifecycle keys and `order.reservation.requested`). The row's `status` stays `PENDING` and `retry_count` stays 0; they are not maintained. Debezium keeps its replication offset in the `debezium_data` volume, so a restart resumes where it stopped; a `docker compose down -v` discards both the offset and the database.

### Consuming reservation results

Queue `order-service.events` (quorum) bound to `credit.reservation.succeeded` and `credit.reservation.failed`; dead-letter exchange `order-service.events.dlq` (direct) → queue `order-service.events.dlq`; prefetch 1. Failure classes: `OrderError` (unparseable or inconsistent message, unknown order, requester / amount mismatch) → permanent, dead-lettered at once; database or network connectivity errors → infrastructure, requeued after `ORDER_RETRY_DELAY_MS` without limit; anything else → transient, requeued after the delay while `x-delivery-count` < `ORDER_RETRY_LIMIT`, then dead-lettered. Mechanics: [[Architecture]].

## Data

`prisma/schema.prisma` (client generated into `src/generated/prisma`, exported by `src/database/client.ts`), migrations `20261007120000_init_order_service` and `20261019120000_order_saga_b2_and_cdc_outbox`.

| Table | Columns | Notes |
|---|---|---|
| `orders` | `id` uuid PK, `order_code` varchar(20) unique, `requester_id` uuid, `courier_id` uuid?, `supplier_id` uuid, `supplier_name` varchar(128)?, `campus_zone` varchar(64)?, `item_description` text, `special_notes` text?, `dropoff_location` varchar(255), `requester_contact_note` varchar(255)?, `courier_contact_note` varchar(255)?, `reward_credits` int (CHECK > 0), `status` varchar(30) default `PENDING`, `rejection_reason` text?, `expires_at`, `accepted_at`?, `picked_up_at`?, `delivered_at`?, `completed_at`?, `created_at`, `updated_at`, `version` int default 1 | indexes on (`status`, `expires_at`), `requester_id`, `courier_id` |
| `outbox_events` | `id` uuid PK (= `eventId`), `aggregate_type` varchar(64) default `order`, `aggregate_id` varchar(64) default `''` (the order id), `event_type` varchar(64), `payload` text (the event JSON), `status` varchar(20) default `PENDING`, `retry_count` int, `created_at`, `updated_at` | index on (`status`, `created_at`); tailed by `debezium-order` (`table.field.event.id = id`, `event.key = aggregate_id`, `event.type = event_type`, `event.payload = payload`); `status` and `retry_count` are never updated |

The second migration changed the `status` default from `OPEN` to `PENDING`, added `rejection_reason`, and added the two `aggregate_*` columns the Debezium `EventRouter` reads. The service connects as the `order_svc` role, which owns `order_db` (`docker/postgres-init/01-init-databases.sql`); Debezium connects as `postgres`.

Seed (`src/database/seed.ts`): does nothing unless `SEED_SAMPLE_ORDERS=true` (Compose defaults it to `true`); then `createMany` with `skipDuplicates` inserts four `OPEN` orders (`ORD-98214`, `ORD-54312`, `ORD-76128`, `ORD-86429`, deterministic UUIDs `30000000-0000-4000-8000-000000000001`..`0004`) using the deterministic UUIDs of `alice` (`20000000-...-0001`, `ORD-98214` reward 15 and `ORD-76128` reward 12) and `bob` (`20000000-...-0002`, `ORD-54312` reward 20 and `ORD-86429` reward 18) and of `SUP-001` / `SUP-002` (`10000000-...-000{1,2}`, PR #162) with `expiresAt` 180 days ahead, leaving existing rows unchanged. It writes no outbox rows; `credit-service`'s seed places the matching `RESERVED` escrows in `credit_db` when `SEED_SAMPLE_ORDERS=true` (PR #165). Diagram: [[Data Model]].

## Tests

- Unit, 52 (`npm run test:unit --workspace=@campus-errand/order-service`, `node --test` via tsx): `test/order.service.test.ts` (38: seed gating, create validation, oversized reward, supplier missing / inactive / unavailable, `PENDING` → `OPEN` / `REJECTED` / `EXPIRED` on the reservation result, durable write failure, accept with and without `courierUsername`, self-accept, single winner, expired accept, courier unassign, happy path to `COMPLETED`, actor checks, cancel rules, expiry sweeper, activity partition, admin cancel / complete / unassign and `expectedVersion`, search) and `test/app.test.ts` (14: health and readiness, 401 without a token, the lifecycle over HTTP, courier unassign, 409 on a second claim, 400 on bad paging and bad bodies, 403 for students on admin routes, admin cancel / complete / unassign, `requesterId` / `courierId` filters). `test/helpers.ts` holds the fake repository (mirrors the activity partition, including courier `CANCELLED` orders in `history`).
- Messaging (`npm run test:messaging --workspace=@campus-errand/order-service`, `test/reservation.messaging.test.ts`): runs the Order and Credit consumers together against a real broker and two migrated `_test` databases (`ORDER_TEST_DATABASE_URL`, `CREDIT_TEST_DATABASE_URL`, `CREDIT_TEST_RABBITMQ_URL` with the `credit_test` account and `credit-test.*` resources, `SAGA_TEST_EXCHANGE`, default `credit-test.saga-cdc.events`). The Credit results travel through a real Debezium connector: `npm test` (`scripts/ci/run-all-tests.mjs`) deploys `order_messaging_test` and `credit_messaging_test`, starts `debezium-credit-messaging` from `docker-compose.test.yml` (profile `messaging`, `credit.properties` with slot `debezium_credit_messaging` and the `credit_test` sink account), waits for the slot to stream with `scripts/ci/wait-for-cdc.mjs`, runs the suite and stops the connector. The test publishes the order outbox rows itself (`flushOrderOutbox`, which marks them `DELIVERED` in the test database). Covers failure classification, the `PENDING` saga to `OPEN` / `REJECTED` / `EXPIRED`, offline consumers, persisted results, duplicate results, insufficient funds, late-success expiry refund, atomic rollback and restart recovery.
- Acceptance: `scripts/uat/uat-cdc.mjs` (part of `npm run test:acceptance`) drives `POST /api/orders` (202), `GET /api/orders/:id` and `POST /api/orders/:id/cancel` through the gateway against the running stack to check User, Order and Credit Debezium delivery end to end; `scripts/uat/uat-notifications.mjs` and `uat-d2-ui.mjs` publish order events straight to the broker as `order_service` instead.

See [[Testing and Evidence]].
