<!--
AI Assistance Disclosure:
Tool: Antigravity (model: Gemini 3.1 Pro), date: 2026-10-21
Scope: Synced with main @ 3fd1921 (PR #153) after consolidating docs/errand-specification.md into the Wiki: updated for the Approach B2 asynchronous reservation saga (order.reservation.requested consumed from quorum queue credit-service.events, credit.reservation.succeeded / credit.reservation.failed emitted via credit_outbox_events polling relay, synchronous POST /api/credits/escrow/reserve removed), @campus-errand/messaging quorum queue consumer with x-delivery-count, and removed broken links to deleted docs/ files.
Author review: <to be completed by yanhwee>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-10-19
Scope: Added five more "How it works" subsections: reserving escrow over HTTP, welcome grant from user.registered, refund on cancel or expiry, reading a wallet and the ledger, start-up / readiness / shutdown (Mermaid sequence diagrams with descriptions), drawn from services/credit-service on main @ 6327aac. No design or rationale content.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-10-19
Scope: Added a "How it works" section: component, escrow state, credit-movement, event-consumption and failure-handling diagrams (Mermaid) with descriptions, drawn from services/credit-service on main @ 6327aac. No design or rationale content.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Opus 5.5 subagent, Claude Fable 5.1 session), date: 2026-10-18
Scope: Wrote this wiki page from services/credit-service (config.ts, credits/routes.ts, service.ts, store.ts, events.ts, consumer.ts, messaging/rabbitmq.ts, schema.prisma, migration, seed, tests), packages/common-dtos, docker-compose.yml and docker/rabbitmq/definitions.json on main @ 7f2d972. Facts as built; no rationale or design content.
Author review: <to be completed by huangjiaxi1111>
-->

# Credit Service

Port **8004**, database **`credit_db`**, entry `services/credit-service/src/index.ts`. Owns wallets (available, escrow, total earned), the ledger, the welcome grant and the escrow of every order: reserves escrow asynchronously on `order.reservation.requested` (emitting `credit.reservation.succeeded` or `credit.reservation.failed` via `credit_outbox_events`), settles to the courier on `order.completed`, and refunds on `order.cancelled` / `order.expired`. Built in PR #91; asynchronous reservation saga and `credit_outbox_events` added in PR #147–#153.

See also: [[Architecture]], [[Order Service]], [[Data Model]].

## How it works

Diagrams drawn from the code on main @ 3fd1921.

### Components

```mermaid
flowchart LR
  APP["student app"] -->|"GET /wallet, GET /ledger<br/>(Bearer token)"| R["credits/routes.ts"]
  R --> SVC["credits/service.ts<br/>reserve, settle, refund, initializeWallet"]
  MQ{{"campus.events"}} -->|"user.registered, order.reservation.requested,<br/>order.completed, order.cancelled, order.expired"| Q["credit-service.events<br/>(quorum queue)"]
  Q --> CONS["messaging/rabbitmq.ts<br/>@campus-errand/messaging"]
  CONS --> EV["credits/events.ts<br/>parse, validate, SHA-256 fingerprint"]
  EV --> SVC
  SVC --> STORE["credits/store.ts<br/>Serializable transaction,<br/>retried on P2034 / P2002"]
  STORE --> DB[("credit_db<br/>wallets, escrows, outbox")]
  RELAY["messaging/outbox.ts<br/>poll every 1 s, batch 20"] --> DB
  RELAY -->|"credit.reservation.*"| MQ
  CONS -->|"transient: sleep 1 s, REQUEUE<br/>permanent or > 5 deliveries: DROP"| DLQ["credit-service.events.dlq<br/>via campus.events.dlx"]
```

HTTP routes expose only authenticated reads (`GET /api/credits/wallet`, `GET /api/credits/ledger`); the legacy synchronous `POST /api/credits/escrow/reserve` endpoint was removed (`403` at the gateway, `404` on the service). Everything that changes a balance arrives via the `credit-service.events` quorum queue and runs inside `store.transaction` (`Serializable` Prisma transaction). Reservation outcomes (`credit.reservation.succeeded` and `credit.reservation.failed`) are written to `credit_outbox_events` in the same transaction and published to `campus.events` by `messaging/outbox.ts`.

### Escrow states

```mermaid
stateDiagram-v2
  [*] --> RESERVED : order.reservation.requested (writes credit.reservation.succeeded to outbox)
  RESERVED --> SETTLED : order.completed
  RESERVED --> REFUNDED : order.cancelled or order.expired
  SETTLED --> [*]
  REFUNDED --> [*]
  note right of RESERVED
    requester available minus amount,
    escrow plus amount; ledger ESCROW_HOLD.
    Insufficient funds writes credit.reservation.failed
    to credit_outbox_events without creating an escrow row.
  end note
  note right of SETTLED
    requester escrow minus amount; courier
    available plus amount, total earned plus
    amount; ledger ESCROW_RELEASE.
    Same event again: no change.
    Refund after settle: conflict, dead-letter.
  end note
  note left of REFUNDED
    requester escrow minus amount,
    available plus amount; ledger ESCROW_REFUND.
    Same event again: no change.
    Settle after refund: conflict, dead-letter.
  end note
```

One `credit_escrows` row per `orderId` holds the state. The transition is itself a conditional update (`WHERE order_id = :id AND state = 'RESERVED'`), and the database CHECK constraint `(state = 'SETTLED') = (courier_id IS NOT NULL)` makes a settlement without a courier impossible.

### Where the credits move

```mermaid
flowchart LR
  G(["user.registered<br/>welcome grant, 100 credits"]) --> AV
  subgraph RW["Requester wallet"]
    AV["available_credits"]
    ES["escrow_credits"]
  end
  subgraph CW["Courier wallet"]
    CAV["available_credits"]
    CE["total_earned_credits"]
  end
  AV -->|"reserve on order.reservation.requested: amount"| ES
  ES -->|"settle on order.completed: amount"| CAV
  ES -.->|"settle also adds amount"| CE
  ES -->|"refund on order.cancelled / order.expired: amount"| AV
```

Every move is a conditional `updateMany` with a floor (`available_credits >= amount` for a reserve, `escrow_credits >= amount` for settle and refund), so a wallet cannot go negative even under concurrent requests; the table also carries `CHECK (available_credits >= 0)` and `CHECK (escrow_credits >= 0)`. A wallet that does not exist yet (a user whose `user.registered` event has not arrived) is created on the spot with the 100-credit grant and a `credit_grants` marker, so a reserve or a settlement never fails for a missing wallet.

### Consuming an event

```mermaid
sequenceDiagram
  participant MQ as credit-service.events (quorum queue)
  participant C as consumer (@campus-errand/messaging)
  participant E as credits/events.ts
  participant S as credits/service.ts
  participant DB as credit_db
  MQ->>C: order.completed (or order.reservation.requested, etc.)
  C->>E: parseCreditEvent: JSON object, eventType = routing key, UUIDs, ISO-8601 UTC timestamp, integer amounts
  E->>E: fingerprint = SHA-256 of the validated event
  E->>S: applyEvent(identity, command)
  S->>DB: BEGIN (Serializable, maxWait 5 s, timeout 10 s)
  S->>DB: SELECT processed_credit_events WHERE event_id
  alt already processed with the same fingerprint
    S-->>C: return without writing (redelivery)
  else same eventId, different content
    S-->>C: CreditConflict (permanent)
  else first time
    S->>DB: INSERT processed_credit_events (event_id, event_type, fingerprint)
    S->>DB: apply balance / escrow / outbox changes
    S->>DB: COMMIT
    note over S,DB: P2034 (serialization failure) or P2002 (unique violation): the whole transaction is rerun, up to 9 retries, 5 ms x attempt
  end
  C->>MQ: ack
```

The dedupe row is written in the same transaction as the balance change, so "processed" and "applied" can never disagree. Two copies of the same event racing each other end in a `P2002` on `processed_credit_events`; the loser reruns, finds the row, and returns without writing.

### What happens when a handler fails

`credit-service.events` is a RabbitMQ **Quorum Queue** (`x-queue-type: quorum`) consumed via `@campus-errand/messaging`:
- `classifyCreditFailure` classifies `InvalidCreditEvent`, `CreditConflict`, and Prisma constraint/value errors (`P2000, P2003, P2004, P2005, P2006, P2007, P2011, P2020`) as **permanent**, and anything else as **transient**.
- On a **transient** error while `x-delivery-count <= CREDIT_RETRY_LIMIT` (5), the consumer sleeps `CREDIT_RETRY_DELAY_MS` (1 s) and returns `ConsumerStatus.REQUEUE`.
- On a **permanent** error or when `x-delivery-count > 5`, the consumer returns `ConsumerStatus.DROP`, which routes the message through `campus.events.dlx` into `credit-service.events.dlq`.

### Asynchronous escrow reservation from `order.reservation.requested`

```mermaid
sequenceDiagram
  participant Q as credit-service.events
  participant S as credits/service.ts
  participant DB as credit_db
  participant R as messaging/outbox.ts
  participant MQ as campus.events
  Q->>S: order.reservation.requested {eventId, orderId, requesterId, rewardCredits}
  S->>DB: BEGIN (Serializable), dedupe check on processed_credit_events, INSERT dedupe row
  S->>DB: initializeWallet if missing (100 credits)
  alt sufficient available_credits
    S->>DB: INSERT credit_escrows (RESERVED), UPDATE credit_wallets (available - amount, escrow + amount), INSERT credit_transactions (ESCROW_HOLD)
    S->>DB: INSERT credit_outbox_events (credit.reservation.succeeded, PENDING), COMMIT
  else insufficient credits or reservation conflict
    S->>DB: INSERT credit_outbox_events (credit.reservation.failed { reason }, PENDING), COMMIT
  end
  S-)R: outboxRelay.trigger()
  R->>MQ: publish credit.reservation.succeeded or credit.reservation.failed
  R->>DB: UPDATE credit_outbox_events SET status = DELIVERED
```

### Refund on cancel or expiry

When `order.cancelled` or `order.expired` arrives, `refund` checks `credit_escrows` for `orderId`:
- If no escrow row exists (for example, an order cancelled before reservation or after a rejected reservation), or if the row is already `REFUNDED`, the consumer records the dedupe row and commits without changing balances.
- If the row is `RESERVED`, it updates `state = 'REFUNDED'`, moves `rewardCredits` from `escrow_credits` back to `available_credits`, and writes an `ESCROW_REFUND` transaction.
- If the row is already `SETTLED`, it throws `CreditConflict` (dead-lettered).

## Run

```bash
npm run db:generate --workspace=@campus-errand/credit-service
npm run db:deploy   --workspace=@campus-errand/credit-service
npm run db:seed     --workspace=@campus-errand/credit-service   # needs the User Service running and seeded
npm run dev:credit
```

In Docker the container start command runs `prisma migrate deploy`, then the seed (a failure is logged and start-up continues), then `exec node dist/index.js`. Compose starts it after postgres, rabbitmq and a healthy user-service, with `restart: unless-stopped`.

## Configuration (`src/config.ts`)

| Variable | Used for | Default |
|---|---|---|
| `PORT` | HTTP port | `8004` |
| `DATABASE_URL` | Prisma connection | `postgresql://postgres:postgres@localhost:5432/credit_db` (Compose: `postgresql://credit_svc:credit-svc-dev@postgres:5432/credit_db`) |
| `USER_SERVICE_URL` | seed only: log in as the seeded users to read their ids | `http://localhost:8001` (Compose: `http://user-service:8001`) |
| `JWT_PUBLIC_KEY` | access-token verification | required; start-up fails without it |
| `JWT_ISSUER`, `JWT_AUDIENCE` | required `iss` / `aud` | `friend-on-campus-user-service`, `friend-on-campus-services` |
| `RABBITMQ_URL` | consumer and outbox publisher connection | `amqp://credit_service:credit-service-dev@localhost:5672/campus` (Compose: `…@rabbitmq:5672/campus`) |
| `CREDIT_EXCHANGE` | exchange bound to / published to | `campus.events` |
| `CREDIT_QUEUE` | quorum queue | `credit-service.events` |
| `CREDIT_DLX`, `CREDIT_DLQ` | dead letter | `campus.events.dlx`, `credit-service.events.dlq` |
| `CREDIT_RETRY_DELAY_MS` | delay before requeue | `1000` |
| `CREDIT_RETRY_LIMIT` | max delivery attempts before dead-lettering | `5` |
| `CREDIT_OUTBOX_RELAY_INTERVAL_MS`, `CREDIT_OUTBOX_BATCH_SIZE` | outbox relay poll interval and batch size | `1000`, `20` |

## API (mounted at `/api/credits`)

| Method and path | Auth | Body | Success | Errors |
|---|---|---|---|---|
| `GET /wallet` | access token; the wallet of the token's `userId` | — | 200 `{ success, data: CreditWalletDTO }` | 401; 404 `Wallet not found` |
| `GET /ledger` | access token | — | 200 `{ data: CreditTransactionDTO[] }`, rows where the caller is sender or receiver, newest first | 401 |

There are no HTTP routes for escrow reserve, settle, or refund (`POST /api/credits/escrow/reserve` returns `403` at the gateway and `404` on the service).

`GET /health` (process up) and `GET /ready` (consumer connected and database answers).

## Events consumed and published

Quorum queue `credit-service.events`, bound to `campus.events`. Topology, retry and dead-letter mechanics: [[Architecture]].

| Direction | Routing key | Fields | Action |
|---|---|---|---|
| Consumed | `user.registered` | `userId`, `email`, `initialGrant` | Create the wallet with `initialGrant` available and a `WELCOME_GRANT` ledger row (100 from the User Service) |
| Consumed | `order.reservation.requested` | `orderId`, `orderCode`, `requesterId`, `rewardCredits`, `campusZone`, `expiresAt` | Reserve `rewardCredits` in escrow (`RESERVED` + `ESCROW_HOLD`) and write `credit.reservation.succeeded` to `credit_outbox_events`, or write `credit.reservation.failed` (`reason`) if insufficient credits |
| Consumed | `order.completed` | `orderId`, `requesterId`, `courierId`, `rewardCredits` | Settle: requester escrow − amount; courier available + amount and total earned + amount; `ESCROW_RELEASE` |
| Consumed | `order.cancelled`, `order.expired` | `orderId`, `requesterId`, `rewardCredits` | Refund (if `RESERVED`): requester escrow − amount, available + amount; `ESCROW_REFUND` |
| Published (via `credit_outbox_events`) | `credit.reservation.succeeded` | `orderId`, `requesterId`, `rewardCredits` | Consumed by Order Service to transition `PENDING → OPEN` (or `EXPIRED`) |
| Published (via `credit_outbox_events`) | `credit.reservation.failed` | `orderId`, `requesterId`, `rewardCredits`, `reason` | Consumed by Order Service to transition `PENDING → REJECTED` |

## Data

`src/database/prisma/schema.prisma`, migrations `20260924050000_init`, `20261019120000_add_credit_outbox_events`.

| Table | Columns | Notes |
|---|---|---|
| `credit_wallets` | `user_id` uuid PK, `available_credits` int default 100, `escrow_credits` int default 0, `total_earned_credits` int default 0, `created_at`, `updated_at` | CHECK available ≥ 0, escrow ≥ 0 |
| `credit_transactions` | `id` uuid PK, `transaction_code` varchar(30) unique, `from_user_id`?, `to_user_id`?, `order_id`?, `amount` int, `transaction_type` varchar(30), `description` text?, `created_at` | CHECK amount > 0 |
| `credit_grants` | `user_id` uuid PK, `amount` int, `created_at` | one welcome grant per user; CHECK amount > 0 |
| `credit_escrows` | `order_id` uuid PK, `requester_id`, `courier_id`?, `amount` int, `state` varchar(16), `created_at`, `updated_at` | CHECK state in `RESERVED, SETTLED, REFUNDED`; CHECK `SETTLED` ⇔ courier set |
| `processed_credit_events` | `event_id` uuid PK, `event_type` varchar(64), `fingerprint` varchar(64), `processed_at` | event dedupe |
| `credit_outbox_events` | `id` uuid PK, `event_type` varchar(64), `payload` text, `status` varchar(20) default `PENDING`, `retry_count` int, `created_at`, `updated_at` | index on (`status`, `created_at`); polled every 1 s |

Diagram: [[Data Model]].

## Tests

All need PostgreSQL; the messaging suite also RabbitMQ (the `credit_test` broker account). Each is a script that prints `PASS` lines.

| Command | File | Covers |
|---|---|---|
| `test:integration` | `tests/credits.integration.test.ts` | 404 on a missing wallet without writes; JWT validation and wallet / ledger ownership; reservation, settlement and refund domain rules, removed HTTP mutation routes (404), concurrent create / reserve / settle, rollback on database failure |
| `test:messaging` | `tests/messaging.integration.test.ts` | Real RabbitMQ quorum queue: grants, `order.reservation.requested` → `credit.reservation.succeeded` / `failed` outbox relay, event idempotency, concurrency, DLQ, retries via `x-delivery-count`, readiness |
| `test:migration` | `tests/migration.integration.test.ts` | The migrations create all six tables (`credit_wallets`, `credit_transactions`, `credit_grants`, `credit_escrows`, `processed_credit_events`, `credit_outbox_events`) and enforce uniqueness and CHECK constraints |
| `test:seed` | `tests/seed.integration.test.ts` | Three 100-credit wallets with one grant each; balances and ledger kept on concurrent reruns; session cleanup |

Commands run with `--workspace=@campus-errand/credit-service`. See [[Testing and Evidence]].
