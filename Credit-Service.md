<!--
AI Assistance Disclosure:
Tool: Antigravity (model: Claude Opus 4.6), date: 2026-10-22
Scope: Synced Credit Service reference to main @ 7c43af1 (PR #165 sample order escrow seeding when SEED_SAMPLE_ORDERS=true and offline deterministic user UUID fallback in src/database/seed.ts).
Author review: <to be completed by yanhwee>

Tool: Claude Code (model: Claude Fable 5.1 subagent, Claude Fable 5.1 session), date: 2026-10-21
Scope: Merged the author's 2026-10-21 sync with the parallel rewrite and refreshed to main @ 1bcd842: the reservation results now leave credit_outbox_events through the debezium-credit container (messaging/outbox.ts and its relay settings are gone), the quorum-queue consumer with infrastructure / transient / permanent classes and 5 s requeue delay, reservation, welcome-grant, refund, read and start-up diagrams, corrected refund-without-escrow behaviour, config defaults, event fields, migration names, seed and test facts, removed docs/ links. Facts as built; no design or rationale content.
Author review: <to be completed by Reallyeasy1>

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

Port **8004**, database **`credit_db`**, entry `services/credit-service/src/index.ts`. Owns wallets (available, escrow, total earned), the ledger, the welcome grant and the escrow of every order: reserves escrow when it consumes `order.reservation.requested` (answering with `credit.reservation.succeeded` or `credit.reservation.failed` through its own `credit_outbox_events` table, which the `debezium-credit` container publishes), settles to the courier on `order.completed`, and refunds on `order.cancelled` / `order.expired`. Over HTTP it only serves wallet and ledger reads. Built in PR #91; reservation saga from PR #123; HTTP escrow routes removed and per-service database roles in PR #124; `@campus-errand/messaging` consumer in PR #145; result outbox published by Debezium instead of a polling relay in PR #156.

See also: [[Architecture]], [[Order Service]], [[Data Model]].

## How it works

Diagrams drawn from the code on main @ 7c43af1.

### Components

```mermaid
flowchart LR
  APP["student app"] -->|"GET /wallet, GET /ledger<br/>(Bearer token)"| R["credits/routes.ts"]
  GW["api-gateway"] -. "/api/credits/escrow* answered 403<br/>before reaching the service" .-> APP
  R --> SVC["credits/service.ts<br/>reserve, settle, refund, initializeWallet, reservationResult"]
  MQ{{"campus.events"}} -->|"user.registered, order.reservation.requested,<br/>order.completed, order.cancelled, order.expired"| Q["credit-service.events<br/>(quorum queue)"]
  Q --> CONS["credits/consumer.ts<br/>via @campus-errand/messaging, prefetch 1"]
  CONS --> EV["credits/events.ts<br/>parse, validate, SHA-256 fingerprint"]
  EV --> SVC
  SVC --> STORE["credits/store.ts<br/>Serializable transaction,<br/>retried on P2034 / P2002"]
  STORE --> DB[("credit_db<br/>wallets, escrows, ledger,<br/>processed events, credit_outbox_events")]
  DBZ["debezium-credit container<br/>pgoutput logical decoding of credit_outbox_events"] -. "reads the WAL" .-> DB
  DBZ -. "credit.reservation.succeeded / failed<br/>routing key = event_type, body = payload" .-> MQ
  CONS -->|"permanent, or transient past the limit:<br/>basic.nack requeue = false"| DLQ["campus.events.dlx<br/>→ credit-service.events.dlq"]
  CONS -->|"infrastructure, or transient below the limit:<br/>sleep 5 s then basic.nack requeue = true"| Q
```

Two entry points reach the same service functions: the HTTP router (wallet and ledger reads with a token) and the RabbitMQ consumer (the five bound routing keys). Everything that changes a balance goes through `store.transaction`, a `Serializable` Prisma transaction. The service publishes exactly two event types, the reservation results, and only by writing them to `credit_outbox_events` in the same transaction as the money movement; Debezium Server 2.7 (`docker/debezium/credit.properties`, container `campuserrand-debezium-credit`) streams those rows to `campus.events`. The process itself never opens a publisher connection. The `/api/credits/escrow/*` routes no longer exist (404 on the service, and `gateway/nginx.conf` answers 403 for that prefix).

### Escrow states

```mermaid
stateDiagram-v2
  [*] --> RESERVED : order.reservation.requested consumed, funds available
  RESERVED --> SETTLED : order.completed
  RESERVED --> REFUNDED : order.cancelled or order.expired
  SETTLED --> [*]
  REFUNDED --> [*]
  note right of RESERVED
    requester available minus amount,
    escrow plus amount; ledger ESCROW_HOLD;
    credit.reservation.succeeded written to the outbox.
    Insufficient funds: nothing held, no escrow row,
    credit.reservation.failed written instead.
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
  participant MQ as credit-service.events
  participant C as consumer (credits/consumer.ts)
  participant E as credits/events.ts
  participant S as credits/service.ts
  participant DB as credit_db
  MQ->>C: order.completed (prefetch 1, x-delivery-count from the broker)
  C->>E: parseCreditEvent: JSON object, eventType = routing key, UUIDs, ISO-8601 UTC timestamp, integer amounts
  E->>E: fingerprint = SHA-256 of the validated event
  E->>S: applyEvent(identity, settle command)
  S->>DB: BEGIN (Serializable, maxWait 5 s, timeout 10 s)
  S->>DB: SELECT processed_credit_events WHERE event_id
  alt already processed with the same fingerprint
    S-->>C: return without writing (redelivery)
  else same eventId, different content
    S-->>C: CreditConflict (permanent)
  else first time
    S->>DB: INSERT processed_credit_events (event_id, event_type, fingerprint)
    S->>DB: UPDATE credit_escrows RESERVED to SETTLED, courier_id
    S->>DB: UPDATE credit_wallets (requester escrow, courier available and earned)
    S->>DB: INSERT credit_transactions ESCROW_RELEASE
    S->>DB: COMMIT
    note over S,DB: P2034 (serialization failure) or P2002 (unique violation): the whole transaction is rerun, up to 9 retries, 5 ms x attempt
  end
  C->>MQ: ACK
```

The dedupe row is written in the same transaction as the balance change, so "processed" and "applied" can never disagree. Two copies of the same event racing each other end in a `P2002` on `processed_credit_events`; the loser reruns, finds the row, and returns without writing.

### What happens when a handler fails

```mermaid
flowchart TD
  H["handler throws"] --> K{"classifyCreditFailure"}
  K -- "InvalidCreditEvent (invalid_event)<br/>or CreditConflict (business_conflict)" --> PERM["permanent"]
  K -- "Prisma / PostgreSQL connectivity:<br/>P1001, P1002, P1008, P1017, P2024, P2034, P2037,<br/>08xxx, 53300, 57P01..03, 40001, 40P01,<br/>ECONNREFUSED, ECONNRESET ... (also inside cause)" --> INFRA["infrastructure"]
  K -- "Prisma P2000, P2003, P2004, P2005,<br/>P2006, P2007, P2011, P2020" --> PERM2["permanent (database_constraint)"]
  K -- "anything else" --> TR["transient (processing_failure)"]
  TR --> LIM{"x-delivery-count below CREDIT_RETRY_LIMIT (5)?"}
  LIM -- yes --> WAIT["sleep CREDIT_RETRY_DELAY_MS (5 s)<br/>holding the single prefetch slot"]
  INFRA --> WAIT
  WAIT --> REQ["REQUEUE: basic.nack requeue = true<br/>(the quorum queue increments x-delivery-count)"]
  LIM -- no --> DROP
  PERM --> DROP["DROP: basic.nack requeue = false<br/>→ x-dead-letter-exchange campus.events.dlx<br/>→ queue credit-service.events.dlq"]
  PERM2 --> DROP
```

`credit-service.events` is a RabbitMQ **quorum queue** (`x-queue-type: quorum`) consumed through `startRabbitConsumer` in `packages/messaging/src/index.ts`. There is no retry queue and no republishing: the handler returns `ConsumerStatus.REQUEUE` or `ConsumerStatus.DROP` to `rabbitmq-client`, and RabbitMQ does the rest. The queue is declared with `x-dead-letter-exchange = campus.events.dlx` and `x-dead-letter-routing-key = credit-service.events.dlq` (the same arguments `docker/rabbitmq/definitions.json` imports at broker boot), so a dropped message lands in the DLQ with the broker's `x-death` headers. The retry counter is the broker's `x-delivery-count`: a transient failure is requeued while it is below `CREDIT_RETRY_LIMIT`, an infrastructure failure is requeued without limit (no delivery limit is configured on the queue), a permanent one is dropped at once. Every failure is logged as one JSON line (`rabbitmq_consumer_failure`). A broker connection error is fatal: the consumer closes, `index.ts` runs `shutdown(true)` and Compose restarts the container.

### Reserving escrow for a new order

```mermaid
sequenceDiagram
  participant MQ as credit-service.events
  participant C as consumer
  participant S as credits/service.ts
  participant DB as credit_db
  participant DBZ as debezium-credit
  participant X as campus.events
  participant OS as order-service
  MQ->>C: order.reservation.requested {eventId, correlationId, orderId, requesterId, rewardCredits}
  C->>S: applyEvent(identity, reserve-request command) after parse and fingerprint
  S->>DB: BEGIN (Serializable), dedupe check on processed_credit_events, INSERT the dedupe row
  S->>DB: SAVEPOINT reservation_attempt
  S->>DB: SELECT credit_escrows WHERE order_id
  alt a row exists and is SETTLED or REFUNDED
    S->>S: CreditConflict Reservation is already closed
  else
    S->>S: reserve(orderId, requesterId, amount)
    note over S,DB: existing RESERVED row with the same requester and amount: nothing written (replay). A different requester or amount is a CreditConflict
    S->>DB: initializeWallet (creates the wallet with 100 credits if it has none), INSERT credit_escrows RESERVED
    S->>DB: UPDATE credit_wallets SET available minus amount, escrow plus amount WHERE user_id AND available_credits at least amount
    alt 0 rows (not enough available credits)
      S->>S: CreditError Insufficient available credits for escrow hold
    else 1 row
      S->>DB: INSERT credit_transactions ESCROW_HOLD
    end
  end
  alt a CreditError was thrown
    S->>DB: ROLLBACK TO SAVEPOINT reservation_attempt (escrow row, wallet and ledger writes undone, the dedupe row kept)
    S->>S: result = credit.reservation.failed, reason = the error message
  else
    S->>S: result = credit.reservation.succeeded
  end
  S->>DB: RELEASE SAVEPOINT, INSERT credit_outbox_events (id = new eventId, aggregate credit / orderId, payload), COMMIT
  C->>MQ: ACK
  DB-)DBZ: WAL insert of the credit_outbox_events row (pgoutput)
  DBZ-)X: publish credit.reservation.succeeded or failed (routing key = event_type, body = payload, as credit_service)
  X-)OS: order-service.events: PENDING to OPEN, REJECTED or EXPIRED
```

`reservationResult` in `credits/service.ts` is the only command that both writes money and answers the sender. It runs inside the usual `applyEvent` transaction, so the dedupe marker, the hold and the result row commit together; a business refusal (`CreditError`, which includes `CreditConflict`) rolls the attempted writes back to a savepoint and commits the marker together with a `credit.reservation.failed` row whose `reason` is the error message ("Insufficient available credits for escrow hold", "Order reservation requester or amount conflicts", "Reservation is already closed", …). Any other error propagates, the whole transaction rolls back, and the message is requeued or dead-lettered according to its class. A redelivered request with the same `eventId` is answered from the dedupe row without a second result; a new `eventId` for an order that already holds an identical `RESERVED` escrow produces a second `credit.reservation.succeeded`, which the Order Service treats as a no-op.

The result leaves through the `debezium-credit` container (`docker/debezium/credit.properties`): a `PostgresConnector` on `credit_db` as `postgres` with `table.include.list = public.credit_outbox_events`, replication slot `debezium_credit`, publication `dbz_credit_publication`, topic prefix `campus_credit`, plugin `pgoutput`; the `EventRouter` SMT routes by `event_type` (`route.topic.regex = (.*)`, `replacement = $1`, `event.key = aggregate_id`, `event.id = id`, payload expanded as bare JSON); the RabbitMQ sink publishes as `credit_service` to `campus.events` with the topic name as routing key. The connector's initial snapshot is overridden to `SELECT * FROM public.credit_outbox_events WHERE status = 'PENDING'`; after that it streams inserts from the WAL. Nothing updates `status` or `retry_count` (every row stays `PENDING`), the offset lives in the `debezium_credit_data` volume, and Compose starts the container after `postgres`, `rabbitmq` and a healthy `credit-service` with `restart: unless-stopped`. While the container is down, committed results wait in the WAL and are published when it returns.

### Welcome grant from user.registered

```mermaid
sequenceDiagram
  participant Q as credit-service.events
  participant C as consumer
  participant E as credits/events.ts
  participant S as credits/service.ts
  participant DB as credit_db
  Q->>C: user.registered {eventId, timestamp, userId, email, initialGrant}
  C->>E: parseCreditEvent: JSON object, eventType equals the routing key, eventId and userId UUIDs, UTC ISO-8601 timestamp, email well-formed and at most 254 characters, initialGrant an integer 1 to 2147483647
  E->>S: applyEvent({eventId, eventType, fingerprint = SHA-256 of the validated event}, register command)
  S->>DB: BEGIN (Serializable)
  S->>DB: SELECT processed_credit_events WHERE event_id
  alt seen before with the same fingerprint and type
    S-->>C: return, nothing written (redelivery)
  else seen before with different content
    S-->>C: CreditConflict Event ID was reused with different content
  else first time
    S->>DB: INSERT processed_credit_events (event_id, event_type, fingerprint)
    S->>DB: initializeWallet: SELECT credit_wallets and credit_grants WHERE user_id
    alt no wallet and no grant
      S->>DB: INSERT credit_wallets (initialGrant available), INSERT credit_grants (initialGrant), INSERT credit_transactions WELCOME_GRANT Initial credit allocation, COMMIT
      S-->>C: done
    else a grant row with the same amount and a wallet (already created on demand by an earlier reserve or settle)
      S->>DB: COMMIT (only the dedupe row), the wallet is left as it is
      S-->>C: done
    else the grant amount differs, a grant without a wallet, or a wallet without a grant
      S-->>C: CreditConflict, the transaction rolls back
    end
  end
  alt the handler returned
    C->>Q: ACK
  else InvalidCreditEvent or CreditConflict (permanent)
    C->>Q: DROP: the broker dead-letters the message through campus.events.dlx to credit-service.events.dlq
  end
```

`createCreditEventHandler` turns a `user.registered` event into a `register` command and `applyEvent` runs it behind the same dedupe check as every other event (see "Consuming an event" above). `initializeWallet` is the function the reserve and settle paths also call, with one difference: here `initialGrant` comes from the event, there it is left undefined and defaults to 100. The `credit_grants` row is the marker that a wallet was initialised: a wallet that already exists with a matching grant (the User Service's event arriving after the user's first order reserved escrow) is a no-op, while a wallet whose grant amount differs from the event's `initialGrant` is a `CreditConflict`, which `classifyCreditFailure` treats as permanent, so the message goes to the dead-letter queue rather than being requeued. The event's `email` is validated but not stored. The `user.registered` row itself is published from `user_db.outbox_events` by the `debezium-user` container.

### Refund on cancel or expiry

```mermaid
sequenceDiagram
  participant Q as credit-service.events
  participant C as consumer
  participant S as credits/service.ts
  participant DB as credit_db
  participant DLQ as credit-service.events.dlq
  Q->>C: order.cancelled or order.expired {eventId, orderId, requesterId, rewardCredits}
  C->>S: applyEvent(identity, refund command) after parse and fingerprint
  S->>DB: BEGIN (Serializable), dedupe check on processed_credit_events, INSERT the dedupe row
  S->>DB: SELECT credit_escrows WHERE order_id
  alt no row, or the requester or amount differ from the event
    S-->>C: CreditConflict (No reservation exists for this order, or Order reservation requester or amount conflicts)
  else state SETTLED
    S-->>C: CreditConflict Order was already settled
  else state REFUNDED
    S->>DB: COMMIT (only the dedupe row), wallet unchanged
    S-->>C: done
  else state RESERVED
    S->>DB: UPDATE credit_escrows SET state = REFUNDED WHERE order_id AND state = RESERVED
    S->>DB: UPDATE credit_wallets SET available plus amount, escrow minus amount WHERE user_id AND escrow_credits at least amount
    alt either update matched 0 rows
      S-->>C: CreditConflict (Escrow transition conflicts, or Reserved balance does not match escrow)
    else both matched 1 row
      S->>DB: INSERT credit_transactions ESCROW_REFUND (to the requester, Escrow refund for cancelled/expired order), COMMIT
      S-->>C: done
    end
  end
  alt the handler returned
    C->>Q: ACK
  else CreditConflict
    C->>C: classifyCreditFailure: permanent, log eventId, eventType, category, reason, deliveryCount, action dlq
    C->>Q: DROP (basic.nack requeue = false)
    Q->>DLQ: dead-lettered by the broker with x-death headers, original body kept
  end
```

`order.cancelled` and `order.expired` are handled identically: `createCreditEventHandler` builds a `refund` command from `orderId`, `requesterId` and `rewardCredits`, and `refund` in `credits/service.ts` runs the mirror image of settle. `matchingEscrow` is the guard shared with settle: the escrow row must exist and carry the same requester and amount as the event, otherwise the event is a `CreditConflict` and is dead-lettered (the transaction, including the dedupe row, rolls back). An already `REFUNDED` row (the same order cancelled and then swept as expired, or a second copy of the event with a new `eventId`) returns the wallet without writing; an already `SETTLED` row is a conflict, because credits paid to a courier cannot be given back to the requester. An `order.expired` for a `PENDING` order whose reservation succeeded after the deadline arrives here like any other expiry and refunds the hold that was just placed. The ledger row for a refund has no `fromUserId`: it is written as credits arriving at the requester, with the `orderId` as the link to the hold it reverses. The Order Service never emits `order.cancelled` for a `PENDING` or `REJECTED` order (both refuse cancel with 409), so a refund without an escrow row only arises from a hand-published or replayed event.

### Reading a wallet and the ledger

```mermaid
sequenceDiagram
  actor U as Student app
  participant R as credits/routes.ts
  participant S as credits/service.ts
  participant DB as credit_db
  U->>R: GET /api/credits/wallet (Bearer access token)
  R->>R: authMiddleware verifies the token, userId = the sub claim (must be a UUID)
  alt no or invalid token
    R-->>U: 401 MISSING_TOKEN, INVALID_TOKEN or TOKEN_EXPIRED
  else token ok
    R->>S: getWallet(userId)
    S->>DB: SELECT credit_wallets WHERE user_id
    alt no row (no user.registered consumed yet and no reserve or settle for this user)
      S-->>R: CreditError 404
      R-->>U: 404 Wallet not found
    else row found
      R-->>U: 200 { success, data: CreditWalletDTO }
    end
  end
  U->>R: GET /api/credits/ledger (Bearer access token)
  R->>S: getLedger(userId)
  S->>DB: SELECT credit_transactions WHERE from_user_id = userId OR to_user_id = userId ORDER BY created_at DESC, id DESC
  R-->>U: 200 { success, data: CreditTransactionDTO[] } (an empty array when there is none, never 404)
```

Both reads take the user id from the verified token only; there is no way to ask for another user's wallet. `getWallet` is the one read that can 404: a freshly registered user whose `user.registered` event has not been consumed yet has no row. `getLedger` is a plain query (`findTransactions` in `credits/store.ts`): rows where the caller is the sender or the receiver, newest first with `id` as the tie-breaker, mapped to the DTO (`description` becomes `undefined` when null, and an unknown stored `transactionType` throws rather than being passed on). Neither read opens a transaction. Any other path under `/api/credits` is a 404 from Express; the gateway answers `/api/credits/escrow*` with 403 before the request reaches the service.

### Start-up, readiness and shutdown

```mermaid
sequenceDiagram
  participant P as process (index.ts)
  participant DB as credit_db
  participant MQ as RabbitMQ
  participant H as HTTP (app.ts)
  P->>P: authMiddleware(config.auth): fails at once without a JWT_PUBLIC_KEY
  P->>DB: prisma.$connect, then findFirst on all six tables (migrations deployed?)
  P->>MQ: startCreditConsumer: connect (5 s), declare credit-service.events.dlq, the quorum queue credit-service.events, campus.events (topic) and campus.events.dlx (direct), bind the five routing keys and the DLQ, consume with prefetch 1
  P->>H: createApp, listen on PORT 8004
  note over P,H: /ready answers 200 only while not stopping, the consumer connection is ready and SELECT 1 succeeds, else 503
  alt any start-up step throws
    P->>P: log Startup failed, shutdown(true), exit code 1
  end
  alt the consumer connection or the consumer emits error
    MQ-->>P: onFatal: log RabbitMQ consumer unavailable, shutdown(true)
  end
  alt SIGINT or SIGTERM
    P->>H: server.close (stop accepting, let open requests finish)
    P->>MQ: consumer.close: cancel the consumer, wait for the in-flight handler, close the connection (an unacked message returns to the queue)
    P->>DB: prisma.$disconnect after the HTTP server has closed
    P->>P: exit (code 1 only when shutdown was triggered by a failure)
  end
```

`main` in `index.ts` builds the token middleware first, so a missing or malformed public key stops the process before any connection is opened. The six `findFirst` calls (`credit_wallets`, `credit_transactions`, `credit_grants`, `credit_escrows`, `processed_credit_events`, `credit_outbox_events`) are the migration check: a missing table throws and the service never starts listening. The broker set-up lives in `startRabbitConsumer` (`packages/messaging`), which declares every exchange and queue it uses (idempotent against the definitions imported at broker boot) and reports `isReady()` while the connection is up and neither closing nor failed. No outbox worker is started: publication of the result rows is the Debezium container's job, so a broker outage after start-up leaves committed results in the WAL until the connector delivers them.

There is no reconnect logic for the consumer: a connection or consumer `error` calls `onFatal`, which logs and starts `shutdown(true)`. `shutdown` runs once: it stops the HTTP listener, closes the consumer, waits for the HTTP server, disconnects Prisma and lets the process exit with code 1 when a failure triggered it; Compose's `restart: unless-stopped` brings it back.

## Run

```bash
npm run db:generate --workspace=@campus-errand/credit-service
npm run db:deploy   --workspace=@campus-errand/credit-service   # scripts/prisma-migrate.mjs credit deploy
npm run db:seed     --workspace=@campus-errand/credit-service   # logs in via User Service when running, or falls back to the deterministic seed UUIDs offline
npm run dev -- credit                                           # scripts/dev.mjs; or `npm run dev` for everything
```

`db:migrate` / `db:deploy` go through `scripts/prisma-migrate.mjs`, which loads `.env` (service folder, then repo root) and falls back to `CREDIT_DATABASE_URL`, then `postgresql://credit_svc:credit-service-dev@localhost:5432/credit_db`. In Docker the container start command runs `prisma migrate deploy`, then the seed (a failure is logged and start-up continues), then `exec node dist/index.js`. Compose starts it after postgres, rabbitmq and a healthy user-service, with `restart: unless-stopped`. For host-based development the reservation results are only delivered while the connector runs: `docker compose up --no-deps -d debezium-user debezium-order debezium-credit` with PostgreSQL and RabbitMQ up and the databases migrated (README).

## Configuration (`src/config.ts`)

| Variable | Used for | Default |
|---|---|---|
| `PORT` (or `CREDIT_SERVICE_PORT`) | HTTP port | `8004` |
| `DATABASE_URL` (or `CREDIT_DATABASE_URL`) | Prisma connection | `postgresql://credit_svc:credit-service-dev@localhost:5432/credit_db` (Compose: `postgresql://credit_svc:credit-service-dev@postgres:5432/credit_db`) |
| `USER_SERVICE_URL` | seed only: log in as the seeded users to read their ids | `http://localhost:8001` (Compose: `http://user-service:8001`) |
| `SEED_SAMPLE_ORDERS` | seed only: `true` reserves escrow holds for the four sample orders (Compose: `${SEED_SAMPLE_ORDERS:-true}`) | unset |
| `JWT_PUBLIC_KEY` | access-token verification | required; start-up fails without it |
| `JWT_ISSUER`, `JWT_AUDIENCE` | required `iss` / `aud` | `friend-on-campus-user-service`, `friend-on-campus-services` |
| `RABBITMQ_URL` | consumer connection | `amqp://credit_service:credit-service-dev@localhost:5672/campus` (Compose: `…@rabbitmq:5672/campus`) |
| `CREDIT_EXCHANGE` | exchange the queue is bound to | `campus.events` |
| `CREDIT_QUEUE` | main queue | `credit-service.events` |
| `CREDIT_DLX`, `CREDIT_DLQ` | dead letter | `campus.events.dlx`, `credit-service.events.dlq` |
| `CREDIT_RETRY_DELAY_MS` | sleep before a requeue (≥ 1) | `5000` |
| `CREDIT_RETRY_LIMIT` | `x-delivery-count` ceiling for transient failures (≥ 0) | `5` |

`CREDIT_RETRY_EXCHANGE`, `CREDIT_RETRY_QUEUE`, `CREDIT_OUTBOX_RELAY_INTERVAL_MS` and `CREDIT_OUTBOX_BATCH_SIZE` do not exist (no retry queue, no relay). The publishing side is configured in `docker/debezium/credit.properties` (sink account `credit_service`, exchange `campus.events`), not through the service's environment. `config.ts` loads `.env` from the service folder and then the repository root.

## API (mounted at `/api/credits`)

| Method and path | Auth | Body | Success | Errors |
|---|---|---|---|---|
| `GET /wallet` | access token; the wallet of the token's `userId` | — | 200 `{ success, data: CreditWalletDTO }` | 401; 404 `Wallet not found` |
| `GET /ledger` | access token | — | 200 `{ data: CreditTransactionDTO[] }`, rows where the caller is sender or receiver, newest first | 401 |

There are no HTTP routes for reserve, settle or refund: `POST /api/credits/escrow/reserve` (and `/settle`, `/refund`) answer 404 on the service and 403 at the gateway (issue #42, PR #124). Escrow mutations happen only by consuming events.

Wallet (`CreditWalletDTO`):

```json
{ "success": true, "data": { "userId": "95a7…", "availableCredits": 90, "escrowCredits": 10, "totalEarnedCredits": 0, "updatedAt": "2026-10-21T10:00:00.000Z" } }
```

Ledger entry (`CreditTransactionDTO`):

```json
{ "id": "…", "transactionCode": "TX-9f2c…", "fromUserId": "95a7…", "toUserId": null, "orderId": "0b8e…",
  "amount": 10, "transactionType": "ESCROW_HOLD", "description": "Escrow hold for order 0b8e…", "createdAt": "2026-10-21T10:00:00.000Z" }
```

`GET /health` (process up) and `GET /ready` (consumer connected and database answers).

## Events

Queue `credit-service.events` (quorum), bound to `campus.events`. Topology, requeue and dead-letter mechanics: [[Architecture]].

### Consumed

| Routing key | Fields read | Action |
|---|---|---|
| `user.registered` | `userId`, `email`, `initialGrant` | Create the wallet with `initialGrant` available and a `WELCOME_GRANT` ledger row (100 from the User Service) |
| `order.reservation.requested` | `correlationId`, `orderId`, `requesterId`, `rewardCredits` | Reserve: escrow row `RESERVED`; requester available − amount, escrow + amount; `ESCROW_HOLD`; then write `credit.reservation.succeeded` (or `credit.reservation.failed` with the reason) to `credit_outbox_events` |
| `order.completed` | `orderId`, `requesterId`, `courierId`, `rewardCredits` | Settle: requester escrow − amount; courier available + amount and total earned + amount; `ESCROW_RELEASE` |
| `order.cancelled`, `order.expired` | `orderId`, `requesterId`, `rewardCredits` | Refund (if `RESERVED`): requester escrow − amount, available + amount; `ESCROW_REFUND` |

Validation before any write: valid JSON object; `eventType` equals the routing key; `eventId` and ids are UUIDs (lower-cased); `timestamp` is ISO-8601 UTC (`…Z`, optional milliseconds, a real calendar date); amounts integers 1–2147483647; `email` well-formed, ≤ 254.

### Published (from `credit_outbox_events`, by `debezium-credit`)

| Routing key | Fields | When |
|---|---|---|
| `credit.reservation.succeeded` | `eventId` (new), `correlationId`, `orderId`, `requesterId`, `rewardCredits`, `timestamp` | the hold was placed, or an identical hold already existed |
| `credit.reservation.failed` | the same plus `reason` | insufficient credits, requester / amount mismatch with an existing escrow, or the escrow is already `SETTLED` / `REFUNDED` |

The `credit_service` broker account may publish only these two keys on `campus.events` (`docker/rabbitmq/definitions.json`); the Debezium sink uses that account. The Order Service consumes them on `order-service.events` and moves the order to `OPEN` (or `EXPIRED`) or `REJECTED`.

## Behaviour

### Escrow rules

| Operation | Precondition | Effect | Repeat |
|---|---|---|---|
| reserve (`order.reservation.requested`) | no escrow row for `orderId`; available ≥ amount | escrow row `RESERVED`; available − amount, escrow + amount; `ESCROW_HOLD`; result `succeeded` | identical `RESERVED` escrow → no change, `succeeded` again; different requester or amount, or a `SETTLED` / `REFUNDED` escrow → `failed` with the reason |
| settle (`order.completed`) | escrow row exists with the same requester and amount; not `REFUNDED` | `RESERVED` → `SETTLED` with `courierId`; balances as above | already `SETTLED` with the same courier → no change; another courier → conflict |
| refund (`order.cancelled` / `order.expired`) | escrow row exists with the same requester and amount; not `SETTLED` | `RESERVED` → `REFUNDED`; balances as above | already `REFUNDED` → no change |

- A wallet that does not exist yet is created on first reserve or settle, with 100 credits, a `credit_grants` row and a `WELCOME_GRANT` ledger row. A wallet without a grant row, or a grant with a different amount, is a conflict.
- Missing escrow, requester / amount mismatch, settle after refund and refund after settle are conflicts (`CreditConflict`): on the reserve path they become a `credit.reservation.failed` result; on settle and refund they are permanent failures and the message is dead-lettered.
- Ledger codes are `TX-` + 24 hex characters. Types: `WELCOME_GRANT`, `ESCROW_HOLD`, `ESCROW_RELEASE`, `ESCROW_REFUND`.
- Balance changes are conditional updates (`available ≥ x`, `escrow ≥ x`); the database also enforces `available_credits ≥ 0`, `escrow_credits ≥ 0`, positive amounts, the three escrow states and `SETTLED` ⇔ `courier_id` present.

### Transactions and idempotency

- Every operation runs in one `Serializable` Prisma transaction (max wait 5 s, timeout 10 s). On `P2034` (serialization failure) or `P2002` (unique violation) the whole transaction is retried, up to 9 retries with 5 ms × attempt backoff.
- Each consumed event is recorded in `processed_credit_events` (`event_id`, `event_type`, `fingerprint` = SHA-256 of the validated event) in the same transaction as its effect. The same `eventId` with the same fingerprint is skipped; with different content it is a conflict and goes to the dead-letter queue.
- The reservation result is written to `credit_outbox_events` in that same transaction (a business refusal keeps the marker and the `failed` row, rolling the money writes back to a savepoint) and published afterwards by Debezium from the WAL: at-least-once, in commit order, with the row `id` (the result's `eventId`) as the outbox event id.
- Failure classes: invalid event and business conflict → permanent; Prisma `P2000, P2003, P2004, P2005, P2006, P2007, P2011, P2020` → permanent; database / network connectivity (`isInfrastructureFailure` in `packages/messaging`) → infrastructure, requeued after 5 s without limit; anything else → transient, requeued after 5 s while `x-delivery-count` < 5, then dead-lettered.
- A broker or channel failure closes the consumer and exits the process with code 1; Compose restarts it.

### Seed

`src/database/seed.ts` resolves the user IDs of `alice@u.nus.edu`, `bob@u.nus.edu` and `admin@nus.edu.sg` (`Password123!`) by logging in to the User Service and logging out (or, when run from the CLI while `user-service` is unreachable, falls back to their deterministic UUIDs `20000000-0000-4000-8000-000000000001`..`0003`), then initialises each wallet once (100 credits). When `SEED_SAMPLE_ORDERS=true`, it also idempotently reserves escrow for the four sample orders (`30000000-0000-4000-8000-000000000001`..`0004`, rewards 15, 20, 12, 18), leaving `alice` with 73 available / 27 escrow and `bob` with 62 available / 38 escrow (PR #165). Existing wallets, grants, escrows and ledgers are kept.

## Data

`prisma/schema.prisma` (client generated into `src/generated/prisma`, exported by `src/database/client.ts`); migrations `20260924050000_init`, `20261018150000_reservation_outbox` and `20261019120000_cdc_outbox_columns`.

| Table | Columns | Notes |
|---|---|---|
| `credit_wallets` | `user_id` uuid PK, `available_credits` int default 100, `escrow_credits` int default 0, `total_earned_credits` int default 0, `created_at`, `updated_at` | CHECK available ≥ 0, escrow ≥ 0 |
| `credit_transactions` | `id` uuid PK, `transaction_code` varchar(30) unique, `from_user_id`?, `to_user_id`?, `order_id`?, `amount` int, `transaction_type` varchar(30), `description` text?, `created_at` | CHECK amount > 0 |
| `credit_grants` | `user_id` uuid PK, `amount` int, `created_at` | one welcome grant per user; CHECK amount > 0 |
| `credit_escrows` | `order_id` uuid PK, `requester_id`, `courier_id`?, `amount` int, `state` varchar(16), `created_at`, `updated_at` | CHECK state in `RESERVED, SETTLED, REFUNDED`; CHECK `SETTLED` ⇔ courier set |
| `processed_credit_events` | `event_id` uuid PK, `event_type` varchar(64), `fingerprint` varchar(64), `processed_at` | event dedupe |
| `credit_outbox_events` | `id` uuid PK (= the result's `eventId`, no default), `aggregate_type` varchar(64) default `credit`, `aggregate_id` varchar(64) default `''` (the order id), `event_type` varchar(64), `payload` text, `status` varchar(20) default `PENDING`, `retry_count` int, `created_at`, `updated_at` | index `credit_outbox_status_created_at_idx` on (`status`, `created_at`); tailed by `debezium-credit`; `status` and `retry_count` are never updated |

The service connects as the `credit_svc` role, which owns `credit_db` (`docker/postgres-init/01-init-databases.sql`); Debezium connects as `postgres`. Diagram: [[Data Model]].

## Tests

All need PostgreSQL (`CREDIT_TEST_DATABASE_URL`, ending in `_test`); the messaging suite also RabbitMQ (`CREDIT_TEST_RABBITMQ_URL`, the `credit_test` broker account with `credit-test.*` resources). Each is a script under `tests/` that prints `PASS` lines; `npm test` (`scripts/ci/run-all-tests.mjs`) provisions the `_test` databases and the variables itself.

| Command | File | Covers |
|---|---|---|
| `test:integration` | `tests/credits.integration.test.ts` | 404 on a missing wallet without writes; JWT validation and wallet / ledger ownership, spoofed identity rejection, public health endpoints; the removed escrow HTTP routes answer 404; reserve / settle / refund through `CreditService` directly, validation, concurrent create / reserve / settle, rollback on database failure |
| `test:messaging` | `tests/messaging.integration.test.ts` | Real RabbitMQ: grants, event idempotency, concurrency, confirms and returns, DLQ, requeue retries, database rollback, readiness, retry survival across a restart, redelivery after a crash between commit and ack |
| `test:migration` | `tests/migration.integration.test.ts` | Applies `20260924050000_init` into a fresh schema and checks that exactly its five tables exist, empty, with the uniqueness and CHECK constraints enforced |
| `test:seed` | `tests/seed.integration.test.ts` | Three 100-credit wallets with one grant each; sample order escrow reservations when `SEED_SAMPLE_ORDERS=true` and offline deterministic UUID fallback; balances and ledger kept on concurrent reruns; identity failure before writes; session cleanup |

The Order Service's `test:messaging` (`services/order-service/test/reservation.messaging.test.ts`) runs this service's consumer and service together with the Order consumer to cover the reservation saga end to end; the results travel through a real Debezium connector (`debezium-credit-messaging` from `docker-compose.test.yml`, started and awaited by `npm test`). Commands run with `--workspace=@campus-errand/credit-service`. See [[Testing and Evidence]].
