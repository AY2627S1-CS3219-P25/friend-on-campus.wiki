<!--
AI Assistance Disclosure:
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

Port **8003**, database **`order_db`**, entry `services/order-service/src/index.ts`. Owns the errand lifecycle: create with a synchronous escrow reserve, list and search, single-winner accept, pickup, deliver, requester confirmation, cancellation, expiry, and admin cancel / complete / unassign. Publishes the seven `order.*` events through a transactional outbox. Built in PR #112; admin routes in PR #116; `courierUsername` on events in PR #121.

Repository specification: [`docs/errand-specification.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/errand-specification.md).

## How it works

Diagrams drawn from the code on main @ 6327aac (service code unchanged since 7f2d972). Solid arrows are HTTP or in-process calls; dotted arrows are triggers or broker messages.

### Components

```mermaid
flowchart LR
  C["Client<br/>student app, admin portal, curl"] -->|"Bearer access token"| GW["api-gateway<br/>/api/orders"]
  GW --> R["order.routes.ts<br/>authenticate on every route,<br/>ensureAdminRole on /admin/*"]
  R --> S["order.service.ts<br/>validation, event payloads"]
  S --> SC["clients/supplier.client.ts<br/>GET /api/suppliers/:id, 4 s timeout"]
  S --> CC["clients/credit.client.ts<br/>POST /api/credits/escrow/reserve,<br/>5 s timeout, up to 3 attempts"]
  S --> REPO["repositories/order.repository.ts<br/>one transaction per transition"]
  REPO --> DB[("order_db<br/>orders, outbox_events")]
  SW["orders/expiry.sweeper.ts<br/>at start, then every 30 s"] --> REPO
  RELAY["messaging/outbox.relay.ts<br/>every 2 s and on trigger"] --> DB
  RELAY --> PUB["messaging/event.publisher.ts<br/>persistent, mandatory, publisher confirms"]
  PUB --> MQ{{"campus.events<br/>routing key = eventType"}}
  SC -.-> SS["supplier-service :8002"]
  CC -.-> CS["credit-service :8004"]
  S -. "trigger()" .-> RELAY
  SW -. "trigger()" .-> RELAY
```

The HTTP layer (`order.routes.ts`) only authenticates and parses; every rule lives in `order.service.ts` (input validation, calls to the other services, building the event payload) and `order.repository.ts` (state checks and the conditional update inside one transaction). Two background workers share the repository: the outbox relay, which moves `outbox_events` rows to the broker, and the expiry sweeper. Both are also triggered directly after a write so an event normally leaves within milliseconds rather than at the next poll.

### Order state machine

```mermaid
stateDiagram-v2
  [*] --> OPEN : POST /api/orders (requester, escrow reserved first)
  OPEN --> ACCEPTED : /accept (any user except the requester)
  ACCEPTED --> IN_TRANSIT : /pickup (assigned courier)
  IN_TRANSIT --> DELIVERED : /deliver (assigned courier)
  DELIVERED --> COMPLETED : /complete (requester) or /admin/complete
  OPEN --> CANCELLED : /cancel (requester) or /admin/cancel
  ACCEPTED --> CANCELLED : /cancel (requester, courier cleared) or /admin/cancel
  IN_TRANSIT --> CANCELLED : /admin/cancel
  DELIVERED --> CANCELLED : /admin/cancel
  ACCEPTED --> OPEN : /admin/unassign (courier cleared, no event)
  OPEN --> EXPIRED : expiry sweeper, expiresAt at or before now
  COMPLETED --> [*]
  CANCELLED --> [*]
  EXPIRED --> [*]
```

Every arrow except admin unassign writes one `order.*` outbox row in the same transaction as the status change (`order.created`, `order.accepted`, `order.in_transit`, `order.delivered`, `order.completed`, `order.cancelled`, `order.expired`). The Credit Service reacts to `order.completed` (settle), `order.cancelled` and `order.expired` (refund); the Notification Service reacts to `order.accepted`, `order.in_transit` and `order.delivered`. `DISPUTED` exists in the shared `OrderStatus` type but no route sets it.

### Creating an order

```mermaid
sequenceDiagram
  actor Req as Requester
  participant OS as order-service
  participant SS as supplier-service
  participant CS as credit-service
  participant DB as order_db
  participant MQ as campus.events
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
  OS->>CS: POST /api/credits/escrow/reserve {orderId, requesterId, amount}
  note over OS,CS: 5 s timeout, a 5xx or network error is retried twice (200 ms, 400 ms), a 4xx is not
  alt reserve refused or still failing
    CS-->>OS: error text (for example insufficient credits)
    OS-->>Req: 400 with the Credit Service's message, nothing was written
  else reserved
    CS-->>OS: 200 wallet
    OS->>DB: BEGIN, INSERT orders (OPEN, version 1), INSERT outbox_events order.created, COMMIT
    alt the insert fails
      OS->>DB: INSERT outbox_events order.cancelled (compensating refund, up to 5 attempts)
      OS-->>Req: 500
    else committed
      OS-->>Req: 201 OrderDTO
    end
    OS-)DB: relay trigger: read PENDING rows
    OS-)MQ: publish order.created, wait for the confirm, mark the row DELIVERED
  end
```

The reserve happens before the order exists, so a requester can never hold an `OPEN` order without credits in escrow. The price of that ordering is the compensating path: if the local insert fails after the hold succeeded, the service writes an `order.cancelled` outbox row itself (with `orderId`, `requesterId` and `rewardCredits`, no `orderCode`) so that the Credit Service refunds the hold through the normal event path.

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

### Outbox relay

```mermaid
flowchart TD
  T["tick every OUTBOX_RELAY_INTERVAL_MS (2 s),<br/>or trigger() after a write"] --> P{"already processing?"}
  P -- yes --> M["remember the trigger;<br/>run again when the current pass ends"]
  P -- no --> Q["SELECT outbox_events WHERE status = PENDING<br/>ORDER BY created_at LIMIT 20"]
  Q --> E{"rows?"}
  E -- none --> END([pass ends])
  E -- some --> J{"payload parses as JSON?"}
  J -- no --> F["status = FAILED"] --> N
  J -- yes --> PUB["publish to campus.events, key = eventType,<br/>persistent, mandatory, messageId = eventId;<br/>wait for the publisher confirm (10 s)"]
  PUB --> OK{"confirmed?"}
  OK -- yes --> D["status = DELIVERED"] --> N{"more rows in this batch?"}
  OK -- no --> R["retry_count + 1, row stays PENDING;<br/>the batch stops here"] --> END
  N -- yes --> J
  N -- "no, the batch was full" --> Q
  N -- "no, the batch was short" --> END
```

Rows are published oldest first and the pass stops at the first broker failure, so events of one order never overtake each other. A row is never dropped for broker trouble: it stays `PENDING` with a growing `retry_count` (a warning every ten failures) until the broker is back. Only an unparseable payload becomes `FAILED`.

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
    OS->>DB: UPDATE orders SET status = IN_TRANSIT, picked_up_at = now, version + 1<br/>WHERE id AND status = ACCEPTED AND version = read AND courier_id = caller
    alt 0 rows
      OS-->>Cour: 409 errand was modified concurrently
    else 1 row
      OS->>DB: INSERT outbox_events order.in_transit (courierUsername when the token has it), COMMIT
      OS-->>Cour: 200 IN_TRANSIT
      OS-)MQ: order.in_transit via the relay
    end
  end
  Cour->>OS: POST /api/orders/:id/deliver
  OS->>DB: same shape, courier_id = caller, status IN_TRANSIT to DELIVERED, delivered_at = now
  OS->>DB: INSERT outbox_events order.delivered, COMMIT
  OS-->>Cour: 200 DELIVERED
  OS-)MQ: order.delivered via the relay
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
    OS-)MQ: order.completed via the relay
    MQ-)CS: settle the escrow to the courier
  end
```

`handlePickupOrder`, `handleDeliverOrder` and `handleCompleteOrder` in `order.service.ts` each look the order up once (404 if missing), build the event with a fresh `eventId`, then hand it to the repository function of the same name in `order.repository.ts`. Inside the transaction the actor check comes before the state check, so a stranger gets 403 even on an order in the wrong state. The `updateMany` clause names the actor column as well as the status and version, and a zero-row result is a 409 even though the read a moment earlier passed. After the commit the service calls `outboxRelay.trigger()` so the event normally leaves at once (see "Outbox relay" above).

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
  else IN_TRANSIT, DELIVERED or COMPLETED
    OS-->>Req: 409 already picked up or completed
  else CANCELLED or EXPIRED
    OS-->>Req: 409 already in terminal state
  else OPEN or ACCEPTED
    OS->>DB: UPDATE orders SET status = CANCELLED, courier_id = NULL, version + 1<br/>WHERE id AND status = read status AND version = read AND requester_id = caller
    alt 0 rows (accepted, expired or cancelled in between)
      OS-->>Req: 409 errand was modified concurrently
    else 1 row
      OS->>DB: INSERT outbox_events order.cancelled (orderCode, requesterId, rewardCredits), COMMIT
      OS-->>Req: 200 CANCELLED
      OS-)MQ: order.cancelled via the relay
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
  alt COMPLETED, CANCELLED or EXPIRED
    S-->>Adm: 409 already in terminal state
  else expectedVersion sent and differs from the row
    S-->>Adm: 409 modified concurrently (expected v, got w)
  else
    S->>DB: UPDATE orders SET status = CANCELLED, version + 1,<br/>special_notes = notes + " | [Admin Cancel by adminId: reason]"<br/>WHERE id AND status = read status AND version = read
    S->>DB: INSERT outbox_events order.cancelled (rewardCredits), COMMIT
    S-->>Adm: 200 CANCELLED
    S-)MQ: order.cancelled via the relay
  end
  note over Adm,MQ: /admin/complete: only from DELIVERED, tag [Admin Force-Complete by ...], completed_at = now, writes order.completed
  note over Adm,MQ: /admin/unassign: only from ACCEPTED, tag [Admin Courier Unassign by ...], clears courier_id, accepted_at and courier_contact_note, back to OPEN, writes no outbox row and does not trigger the relay
```

The three admin routes share one shape (`handleAdminCancelOrder`, `handleAdminCompleteOrder`, `handleAdminUnassignOrder` in `order.repository.ts`): the audit tag is appended to `special_notes` with a `" | "` separator (or becomes the whole field when it was empty), the row is updated with the same `status` and `version` clause as the user routes, and `expectedVersion` from the portal is compared against the row before that update. Admin cancel is allowed from any non-terminal state, `IN_TRANSIT` and `DELIVERED` included, and keeps `courier_id` on the row. The role check is the only place in the service that reads `role`: `ensureAdminRole` runs after `authenticate` and answers 401 when there is no principal and 403 when the role is not `ADMIN`.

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
  H --> SVC["order.service.ts handler"]
  SVC -- "body or reason fails validation,<br/>supplier missing or inactive,<br/>escrow refused, self-accept" --> E400["400"]
  SVC -- "supplier-service unreachable or 5xx" --> E503["503"]
  SVC -- "findOrderById returns null" --> E404["404"]
  SVC --> REPO["order.repository.ts<br/>one transaction: read, check, conditional update, outbox row"]
  REPO -- "caller is not the courier or requester" --> E403["403 OrderAuthorizationError"]
  REPO -- "wrong status, expired, 0 rows updated,<br/>expectedVersion mismatch" --> E409["409 OrderStateConflictError"]
  REPO -- committed --> OK["200 or 201 { success, data, message }<br/>then outboxRelay.trigger()"]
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
  participant W as relay and sweeper
  participant PUB as event.publisher.ts
  participant HTTP as Express server
  P->>IDX: node dist/index.js
  IDX->>IDX: buildAuthMiddleware (throws without JWT_PUBLIC_KEY unless ORDER_DEV_AUTH)
  IDX->>DB: prisma.$connect()
  IDX->>DB: findFirst on orders and outbox_events (errors ignored, a table probe)
  IDX->>PUB: createRabbitMQPublisher (no connection yet)
  IDX->>W: createOutboxRelay, createExpirySweeper
  IDX->>W: relay.start(): one pass now, then every 2 s
  IDX->>W: sweeper.start(): one sweep now, then every 30 s
  W->>PUB: first publish: amqp.connect (5 s timeout), createConfirmChannel
  IDX->>HTTP: createApp, app.listen(PORT)
  note over IDX,HTTP: /health answers UP at once, /ready answers 200 only while SELECT 1 succeeds and no shutdown has begun
  alt main() throws or the server emits error
    IDX->>IDX: shutdown(failed = true), exit code 1
  end
  P->>IDX: SIGTERM or SIGINT (once)
  IDX->>IDX: stopping = true (/ready now 503)
  IDX->>W: sweeper.stop(): clear the timer (an in-flight sweep finishes on its own)
  IDX->>W: relay.stop(): clear the timer, await the pass in progress
  IDX->>PUB: publisher.close(): refuse new publishes, close channel then connection
  IDX->>HTTP: server.close(): stop accepting, wait for open requests
  IDX->>DB: prisma.$disconnect()
  IDX-->>P: exit (code 1 if any step failed)
```

Start-up is `main()` in `index.ts`. Nothing talks to RabbitMQ until the relay's first pass finds a `PENDING` row: `createRabbitMQPublisher` connects lazily inside `getChannel()` on the first publish, with the `RABBITMQ_TIMEOUT_MS` connect timeout, and a publish while the broker is down simply returns `false` so the row stays `PENDING` (see "Outbox relay"). The two worker timers are `unref`'d, so they never keep the process alive on their own.

Shutdown runs once, whichever signal arrives first, in the order shown; there is no overall deadline, so a request still open when `server.close()` is called is waited for. The readiness probe flips to 503 at the first step, which is what Compose and the gateway healthcheck see. A write that lands between `relay.stop()` and `server.close()` still commits its outbox row, which the next start-up's first relay pass publishes.

### Listing and activity

```mermaid
flowchart TD
  subgraph LIST["GET /api/orders"]
    L0["page and limit: integers at least 1, limit at most 100,<br/>defaults 1 and 50"] --> L1{"status"}
    L1 -- "absent or OPEN" --> L2["status = OPEN AND expires_at after now"]
    L1 -- "ALL" --> L3["no status filter"]
    L1 -- "anything else" --> L4["status = value upper-cased<br/>(no check that it is a real status)"]
    L2 --> L5
    L3 --> L5
    L4 --> L5["campusZone: trimmed, case-insensitive equality<br/>search: case-insensitive contains over<br/>order_code, item_description, dropoff_location, supplier_name"]
    L5 --> L6["findMany ORDER BY created_at DESC<br/>skip (page - 1) x limit, take limit"]
    L5 --> L7["count with the same WHERE"]
    L6 --> L8["{ data: OrderDTO[], total }"]
    L7 --> L8
  end
  subgraph ACT["GET /api/orders/user/activity"]
    A0["every order where requester_id = me OR courier_id = me,<br/>newest first"] --> A1{"for each row"}
    A1 -- "I am the requester" --> A2{"COMPLETED, CANCELLED, EXPIRED,<br/>or OPEN with expires_at at or before now?"}
    A2 -- yes --> AH["history"]
    A2 -- no --> AR["requested"]
    A1 -- "I am the courier" --> A3{"status"}
    A3 -- "ACCEPTED, IN_TRANSIT, DELIVERED" --> AD["delivering"]
    A3 -- "COMPLETED" --> AH2["history (once, even if I was also the requester)"]
    A3 -- "anything else" --> AN["not listed"]
  end
```

`handleListOrders` in `order.repository.ts` builds one Prisma `where` object and runs `findMany` and `count` together, so `total` counts the filtered set, not the page. The default view is the open feed: `OPEN` and not yet due, which is why an overdue order disappears from the list before the sweeper marks it `EXPIRED`. `status=ALL` is what the admin portal sends.

`handleGetUserActivity` loads the caller's orders in one query and partitions them in memory: an order the caller requested goes to `requested` until it reaches a terminal state or passes its `expiresAt`, an order the caller is delivering stays in `delivering` until it is completed. A courier's order that was admin-cancelled keeps `courier_id` but is `CANCELLED`, so it appears in neither list for the courier; a requester-cancelled order has its courier cleared and is gone from the courier's query altogether.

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
| `DATABASE_URL` | Prisma connection | `postgresql://postgres:postgres@localhost:5432/order_db` | `…@postgres:5432/order_db` |
| `CREDIT_SERVICE_URL` | escrow reserve calls | `http://localhost:8004` | `http://credit-service:8004` |
| `SUPPLIER_SERVICE_URL` | supplier lookup | `http://localhost:8002` | `http://supplier-service:8002` |
| `JWT_PUBLIC_KEY` | access-token verification | empty (start-up fails unless `ORDER_DEV_AUTH=1`) | from `.env`, required |
| `JWT_ISSUER`, `JWT_AUDIENCE` | required `iss` / `aud` | `friend-on-campus-user-service`, `friend-on-campus-services` | same |
| `RABBITMQ_URL` | publisher connection | `amqp://order_service:order-service-dev@localhost:5672/campus` | `…@rabbitmq:5672/campus` |
| `EVENTS_EXCHANGE` | exchange published to | `campus.events` | not set |
| `RABBITMQ_TIMEOUT_MS` | broker connect timeout (≥ 1000) | `5000` | not set |
| `EXPIRY_SWEEPER_INTERVAL_MS` | expiry sweep period (≥ 5000) | `30000` | not set |
| `OUTBOX_RELAY_INTERVAL_MS` | outbox poll period (≥ 500) | `2000` | not set |
| `OUTBOX_BATCH_SIZE` | outbox rows per poll (≥ 1) | `20` | not set |
| `ORDER_DEV_AUTH` | `1` or `true`: with no `JWT_PUBLIC_KEY`, identity is taken from the `x-user-id` (and `x-user-role`) headers | unset | not set |

## API (mounted at `/api/orders`; every route needs an access token)

`:id` is the order uuid or its `orderCode` (`ORD-` + 8 hex characters).

| Method and path | Who | Body | Success |
|---|---|---|---|
| `GET /` | any token | — | 200 `{ success, data: OrderDTO[], total }` |
| `GET /user/activity` | any token | — | 200 `{ data: { requested, delivering, history } }` for the caller |
| `GET /:id` | any token | — | 200 `{ data: OrderDTO }` |
| `POST /` | any token (becomes the requester) | `CreateOrderRequest` | 201 `{ data: OrderDTO, message: "Order created and escrow reserved successfully" }` |
| `POST /:id/accept` | any token except the requester | optional `{ courierContactNote }` (≤ 255) | 200 `ACCEPTED` order |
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
| `status` | absent or `OPEN`: `OPEN` orders with `expiresAt` in the future; `ALL`: every order; any other value: that status (upper-cased) |
| `campusZone` | case-insensitive equality |
| `search` | case-insensitive "contains" over `orderCode`, `itemDescription`, `dropoffLocation`, `supplierName` |
| `page`, `limit` | integers ≥ 1; `limit` ≤ 100, default 50; newest first |

Activity: `requested` = the caller's own orders that are not `COMPLETED`, `CANCELLED`, `EXPIRED` or past `expiresAt`; `delivering` = orders the caller couriers in `ACCEPTED`, `IN_TRANSIT`, `DELIVERED`; `history` = the caller's own finished or expired orders plus `COMPLETED` orders the caller couriered.

Create request (`CreateOrderRequest`):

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
| `rewardCredits` | required positive integer; reserved from the requester's available credits |
| `durationMinutes` | optional integer 30–1440, default 30; sets `expiresAt` |
| `specialNotes`, `requesterContactNote` | optional, ≤ 1000 and ≤ 255 |

Response `data` (`OrderDTO`):

```json
{
  "id": "0b8e…", "orderCode": "ORD-3FA91C0D", "requesterId": "95a7…", "courierId": null,
  "supplierId": "4f6c…", "supplierName": "<supplier name>", "campusZone": "<supplier campus zone>",
  "itemDescription": "1x Iced Latte, less ice", "specialNotes": "Oat milk if available",
  "dropoffLocation": "COM1 Level 2 lounge", "requesterContactNote": "Grey backpack",
  "rewardCredits": 10, "status": "OPEN", "expiresAt": "2026-10-18T10:30:00.000Z",
  "acceptedAt": null, "pickedUpAt": null, "deliveredAt": null, "completedAt": null,
  "createdAt": "2026-10-18T10:00:00.000Z", "version": 1
}
```

`supplierName` and `campusZone` are copied from the Supplier Service at creation (`campusZone` falls back to `Campus`).

Errors: body `{ success: false, error }`.

| Status | When |
|---|---|
| 400 | validation failure; supplier missing or inactive; escrow reserve refused (text from the Credit Service, e.g. insufficient credits); accepting one's own errand; bad `page` / `limit`; invalid JSON |
| 401 | no or invalid token (`MISSING_TOKEN`, `INVALID_TOKEN`, `TOKEN_EXPIRED` from `@campus-errand/auth`) |
| 403 | not the assigned courier / not the requester; admin route without `ADMIN` |
| 404 | order not found |
| 409 | wrong state for the action; already claimed; expired; concurrent modification; `expectedVersion` mismatch |
| 503 | Supplier Service unreachable |

`GET /health` (process up) and `GET /ready` (database answers; 503 while stopping).

## Behaviour

### State machine

| Action | Who | From | To | Event |
|---|---|---|---|---|
| create | requester | — | `OPEN` | `order.created` |
| accept | any user but the requester | `OPEN`, `expiresAt` in the future | `ACCEPTED` (`courierId`, `acceptedAt`, `courierContactNote` set) | `order.accepted` |
| pickup | assigned courier | `ACCEPTED` | `IN_TRANSIT` (`pickedUpAt`) | `order.in_transit` |
| deliver | assigned courier | `IN_TRANSIT` | `DELIVERED` (`deliveredAt`) | `order.delivered` |
| complete | requester | `DELIVERED` | `COMPLETED` (`completedAt`) | `order.completed` |
| cancel | requester | `OPEN`, `ACCEPTED` | `CANCELLED` (`courierId` cleared) | `order.cancelled` |
| expire | sweeper | `OPEN` with `expiresAt` ≤ now | `EXPIRED` | `order.expired` |
| admin cancel | ADMIN | `OPEN`, `ACCEPTED`, `IN_TRANSIT`, `DELIVERED` | `CANCELLED` | `order.cancelled` |
| admin complete | ADMIN | `DELIVERED` | `COMPLETED` | `order.completed` |
| admin unassign | ADMIN | `ACCEPTED` | `OPEN` (`courierId`, `acceptedAt`, `courierContactNote` cleared) | none |

Admin actions need `reason` (1–500 characters) and append `[Admin Cancel by <adminId>: <reason>]` (or `Force-Complete`, `Courier Unassign`) to `specialNotes`. `OrderStatus` in `common-dtos` also lists `DISPUTED`; no route sets it.

Events from accept, pickup and deliver carry `courierUsername` when the caller's token has the `username` claim; `order.completed` carries `courierId` and `rewardCredits`; `order.cancelled` and `order.expired` carry `rewardCredits`.

### Concurrency

- Every transition runs in one transaction: read the row, check actor and state, then `updateMany` with `WHERE id, status = <expected>, version = <read version>` (plus `courierId` or `requesterId` where relevant) and `version + 1`. Zero rows updated → 409. The outbox row is inserted in the same transaction.
- Accept: of concurrent accepts on one `OPEN` order exactly one updates the row; the others get 409 ("already claimed" or "claimed by another courier concurrently").
- Admin routes additionally compare the optional `expectedVersion` with the stored `version` (409 on mismatch).
- Expiry sweeper: every `EXPIRY_SWEEPER_INTERVAL_MS`, up to 50 `OPEN` orders with `expiresAt` ≤ now, each in its own transaction with `WHERE status = 'OPEN'`, so an order accepted in between is not expired.

### Create and escrow

Supplier lookup, then a synchronous `POST /api/credits/escrow/reserve` (up to 3 attempts on 5xx or network errors), then the order insert and `order.created` outbox row in one transaction. If the insert fails after a successful reserve, a compensating `order.cancelled` outbox row is written (up to 5 attempts) and the request answers 500. Settlement and refund are done by the Credit Service from `order.completed`, `order.cancelled` and `order.expired`. See [[Architecture]].

### Outbox relay

Polls `outbox_events` with status `PENDING` oldest first, every `OUTBOX_RELAY_INTERVAL_MS`, and right after each write. Publishes to `campus.events` with routing key = `eventType`, `persistent`, `mandatory`, publisher confirms (10 s timeout), `contentType: application/json`, `messageId` = `eventId`. Confirmed → `DELIVERED`; failed → stays `PENDING`, `retry_count` + 1, and the batch stops; unparseable payload → `FAILED`.

## Data

`src/database/prisma/schema.prisma`, migration `20261007120000_init_order_service`.

| Table | Columns | Notes |
|---|---|---|
| `orders` | `id` uuid PK, `order_code` varchar(20) unique, `requester_id` uuid, `courier_id` uuid?, `supplier_id` uuid, `supplier_name` varchar(128)?, `campus_zone` varchar(64)?, `item_description` text, `special_notes` text?, `dropoff_location` varchar(255), `requester_contact_note` varchar(255)?, `courier_contact_note` varchar(255)?, `reward_credits` int (CHECK > 0), `status` varchar(30) default `OPEN`, `expires_at`, `accepted_at`?, `picked_up_at`?, `delivered_at`?, `completed_at`?, `created_at`, `updated_at`, `version` int default 1 | indexes on (`status`, `expires_at`), `requester_id`, `courier_id` |
| `outbox_events` | `id` uuid PK, `event_type` varchar(64), `payload` text (the event JSON), `status` varchar(20) default `PENDING`, `retry_count` int, `created_at`, `updated_at` | index on (`status`, `created_at`) |

Seed (`src/database/seed.ts`): when `orders` is empty, inserts two `OPEN` orders (`ORD-98214`, `ORD-54312`) with placeholder requester and supplier uuids and `expiresAt` 180 days ahead. It writes no outbox rows and no escrow in `credit_db`. Diagram: [[Data Model]].

## Tests

- Unit, 49 (`npm run test:unit --workspace=@campus-errand/order-service`, `node --test` via tsx): `test/order.service.test.ts` (create validation, insufficient funds, supplier missing / inactive / unavailable, compensating refund and its retries, accept with and without `courierUsername`, self-accept, single winner, expired accept, happy path to `COMPLETED`, actor checks, cancel rules, expiry sweeper, activity partition, admin cancel / complete / unassign and `expectedVersion`), `test/app.test.ts` (HTTP routes, 401 without a token, 409 on a second claim, 400 on bad paging, 403 for students on admin routes), `test/outbox.relay.test.ts` (delivered, retry kept `PENDING`, poisoned payload `FAILED`).
- No integration or acceptance script under `scripts/` calls the `/api/orders` routes. `scripts/uat/uat-notifications.mjs` and `uat-d2-ui.mjs` (UD3) publish order events straight to the broker as `order_service` instead.

See [[Testing and Evidence]].
