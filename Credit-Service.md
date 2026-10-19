<!--
AI Assistance Disclosure:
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

Port **8004**, database **`credit_db`**, entry `services/credit-service/src/index.ts`. Owns wallets (available, escrow, total earned), the ledger, the welcome grant and the escrow of every order: reserve over HTTP when an order is created, settle to the courier on `order.completed`, refund on `order.cancelled` / `order.expired`. Built in PR #91.

Repository specification: [`docs/errand-specification.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/errand-specification.md) (credit economy and escrow model).

## How it works

Diagrams drawn from the code on main @ 6327aac (service code unchanged since 7f2d972).

### Components

```mermaid
flowchart LR
  OS["order-service"] -->|"POST /api/credits/escrow/reserve<br/>(no token, issue #42)"| R["credits/routes.ts"]
  APP["student app"] -->|"GET /wallet, GET /ledger<br/>(Bearer token)"| R
  R --> SVC["credits/service.ts<br/>reserve, settle, refund, initializeWallet"]
  MQ{{"campus.events"}} -->|"user.registered, order.completed,<br/>order.cancelled, order.expired"| Q["credit-service.events"]
  Q --> CONS["messaging/rabbitmq.ts<br/>prefetch 1, manual ack"]
  CONS --> EV["credits/events.ts<br/>parse, validate, SHA-256 fingerprint"]
  EV --> SVC
  SVC --> STORE["credits/store.ts<br/>Serializable transaction,<br/>retried on P2034 / P2002"]
  STORE --> DB[("credit_db")]
  CONS -->|"transient failure"| RQ["credit-service.events.retry<br/>1 s delay, 5 retries"] --> Q
  CONS -->|"permanent failure or retry limit"| DLQ["credit-service.events.dlq<br/>via campus.events.dlx"]
```

Two entry points reach the same service functions: the HTTP router (wallet and ledger reads with a token, the escrow reserve without one) and the RabbitMQ consumer (the four bound events). Everything that changes a balance goes through `store.transaction`, a `Serializable` Prisma transaction; the service publishes nothing to the broker.

### Escrow states

```mermaid
stateDiagram-v2
  [*] --> RESERVED : HTTP reserve at order creation
  RESERVED --> SETTLED : order.completed
  RESERVED --> REFUNDED : order.cancelled or order.expired
  SETTLED --> [*]
  REFUNDED --> [*]
  note right of RESERVED
    requester available minus amount,
    escrow plus amount; ledger ESCROW_HOLD.
    An identical reserve replay returns the
    wallet unchanged, even after settle or refund.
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
  AV -->|"reserve: amount"| ES
  ES -->|"settle on order.completed: amount"| CAV
  ES -.->|"settle also adds amount"| CE
  ES -->|"refund on order.cancelled / order.expired: amount"| AV
```

Every move is a conditional `updateMany` with a floor (`available_credits >= amount` for a reserve, `escrow_credits >= amount` for settle and refund), so a wallet cannot go negative even under concurrent requests; the table also carries `CHECK (available_credits >= 0)` and `CHECK (escrow_credits >= 0)`. A wallet that does not exist yet (a user whose `user.registered` event has not arrived) is created on the spot with the 100-credit grant and a `credit_grants` marker, so a reserve or a settlement never fails for a missing wallet.

### Consuming an event

```mermaid
sequenceDiagram
  participant MQ as credit-service.events
  participant C as consumer (messaging/rabbitmq.ts)
  participant E as credits/events.ts
  participant S as credits/service.ts
  participant DB as credit_db
  MQ->>C: order.completed (prefetch 1)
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
  C->>MQ: ack
```

The dedupe row is written in the same transaction as the balance change, so "processed" and "applied" can never disagree. Two copies of the same event racing each other end in a `P2002` on `processed_credit_events`; the loser reruns, finds the row, and returns without writing.

### What happens when a handler fails

```mermaid
flowchart TD
  H["handler throws"] --> K{"classifyCreditFailure"}
  K -- "InvalidCreditEvent or CreditConflict,<br/>Prisma P2000, P2003, P2004, P2005,<br/>P2006, P2007, P2011, P2020" --> PERM["permanent"]
  K -- "anything else" --> TR["transient"]
  TR --> LIM{"retry count below 5?"}
  LIM -- yes --> RQ["publish to credit-service.events.retry<br/>headers: retry count + 1,<br/>not-before = now + 1 s"]
  LIM -- no --> DLX
  PERM --> DLX["publish to campus.events.dlx<br/>routed to credit-service.events.dlq"]
  RQ --> W["retry worker waits until not-before"]
  W --> MAIN["republish through the default exchange<br/>to credit-service.events only"]
  MAIN --> ACK2["ack the retry copy"]
  DLX --> ACK["ack the original<br/>(only after the forward is confirmed)"]
  RQ --> ACK
```

The retry queue is a plain durable queue with its own consumer that sleeps until the `not-before` header, then forwards the message with publisher confirms. The original is acknowledged only after the forward is confirmed, so a crash in between leaves the message in the main queue to be redelivered rather than lost. A broker or channel error anywhere makes the process exit with code 1 and Compose restarts it.

### Reserving escrow over HTTP

```mermaid
sequenceDiagram
  participant OS as order-service
  participant R as credits/routes.ts
  participant S as credits/service.ts reserve
  participant DB as credit_db
  OS->>R: POST /api/credits/escrow/reserve {orderId, requesterId, amount} (no token)
  R->>R: escrowRequest: JSON object, requesterId and orderId are UUIDs (lower-cased), amount an integer 1 to 2147483647
  alt the body fails validation
    R-->>OS: 400 { success false, error }
  else valid
    R->>S: credits.reserve(body)
    S->>DB: BEGIN (Serializable, maxWait 5 s, timeout 10 s)
    S->>DB: SELECT credit_escrows WHERE order_id
    alt a row already exists for this orderId
      alt same requester and amount
        S->>DB: SELECT credit_wallets WHERE user_id
        S-->>R: the wallet as it is now, nothing written, whatever the escrow state
        R-->>OS: 200 wallet, Escrow reserved successfully
      else different requester or amount
        S-->>R: CreditConflict
        R-->>OS: 409 Order reservation requester or amount conflicts
      end
    else first reserve for this order
      S->>DB: initializeWallet: SELECT credit_wallets and credit_grants WHERE user_id
      opt neither exists yet
        S->>DB: INSERT credit_wallets (100 available, skipDuplicates), INSERT credit_grants (100), INSERT credit_transactions WELCOME_GRANT
      end
      S->>DB: INSERT credit_escrows (state RESERVED)
      S->>DB: UPDATE credit_wallets SET available minus amount, escrow plus amount WHERE user_id AND available_credits at least amount
      alt 0 rows updated (not enough available credits)
        S-->>R: CreditError, the transaction rolls back (the escrow row and any new wallet are discarded)
        R-->>OS: 400 Insufficient available credits for escrow hold
      else 1 row updated
        S->>DB: INSERT credit_transactions ESCROW_HOLD, COMMIT
        S-->>R: wallet
        R-->>OS: 200 wallet, Escrow reserved successfully
      end
    end
  end
  note over S,DB: P2034 or P2002 at any point: the whole transaction is rerun, up to 9 retries, 5 ms x attempt
```

The route (`credits/routes.ts`, `escrowRequest`) only checks shapes: a JSON object, two UUIDs and an integer amount; everything else happens inside one `store.transaction` call in `credits/service.ts` (`reserve`). The order of operations inside it matters: the existing-escrow check comes first, so a replay of the same reserve (same `orderId`, `requesterId`, `amount`) is answered from the current wallet without touching balances even when the escrow has since been settled or refunded. Only a first reserve creates the wallet on demand through `initializeWallet` (a wallet without a `credit_grants` row, or a grant without a wallet, is a `CreditConflict` 409), inserts the `RESERVED` row and then moves the credits with the conditional `changeBalance` update. The escrow row is inserted before the balance check, so an insufficient-funds answer relies on the transaction rolling back, which it does because the `CreditError` propagates out of `prisma.$transaction`.

A `CreditError` becomes `{ success: false, error }` with its own status through `handleCreditError`; any other exception (for example the transaction retries exhausted) reaches the app-level handler in `app.ts` and is answered 500 `Credit operation failed`. The route has no authentication (issue #42); the body's `requesterId` is trusted as sent.

### Welcome grant from user.registered

```mermaid
sequenceDiagram
  participant Q as credit-service.events
  participant C as consumer (messaging/rabbitmq.ts)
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
    C->>Q: ack
  else InvalidCreditEvent or CreditConflict (permanent)
    C->>Q: publish the message to campus.events.dlx (routed to credit-service.events.dlq) with x-credit-failure headers, wait for the confirm, then ack
  end
```

`createCreditEventHandler` turns a `user.registered` event into a `register` command and `applyEvent` runs it behind the same dedupe check as every other event (see "Consuming an event" above). `initializeWallet` is the function the HTTP reserve and the settle path also call, with one difference: here `initialGrant` comes from the event, there it is left undefined and defaults to 100. The `credit_grants` row is the marker that a wallet was initialised: a wallet that already exists with a matching grant (the User Service's event arriving after the user's first order reserved escrow) is a no-op, while a wallet whose grant amount differs from the event's `initialGrant` is a `CreditConflict`, which `classifyCreditFailure` treats as permanent, so the message goes to the dead-letter queue rather than the retry queue. The event's `email` is validated but not stored.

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
    C->>Q: ack
  else CreditConflict
    C->>C: classifyCreditFailure: permanent, log eventId, eventType, failureCategory, reason
    C->>DLQ: publish the original message with x-credit-failure headers through campus.events.dlx, wait for the confirm
    C->>Q: ack the original
  end
```

`order.cancelled` and `order.expired` are handled identically: `createCreditEventHandler` builds a `refund` command from `orderId`, `requesterId` and `rewardCredits`, and `refund` in `credits/service.ts` runs the mirror image of settle. `matchingEscrow` is the guard shared with settle: the escrow row must exist and carry the same requester and amount as the event. An already `REFUNDED` row (the same order cancelled and then swept as expired, or a second copy of the event with a new `eventId`) returns the wallet without writing; an already `SETTLED` row is a conflict, because credits paid to a courier cannot be given back to the requester. The ledger row for a refund has no `fromUserId`: it is written as credits arriving at the requester, with the `orderId` as the link to the hold it reverses.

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

Both reads take the user id from the verified token only; there is no way to ask for another user's wallet. `getWallet` is the one read that can 404: a freshly registered user whose `user.registered` event has not been consumed yet has no row. `getLedger` is a plain query (`findTransactions` in `credits/store.ts`): rows where the caller is the sender or the receiver, newest first with `id` as the tie-breaker, mapped to the DTO (`description` becomes `undefined` when null, and an unknown stored `transactionType` throws rather than being passed on). Neither read opens a transaction.

### Start-up, readiness and shutdown

```mermaid
sequenceDiagram
  participant P as process (index.ts)
  participant DB as credit_db
  participant MQ as RabbitMQ
  participant H as HTTP (app.ts)
  P->>P: authMiddleware(config.auth): fails at once without a JWT_PUBLIC_KEY
  P->>DB: prisma.$connect, then findFirst on all five tables (migrations deployed?)
  P->>MQ: connect (5 s timeout), three channels: consume, retry, confirm publisher
  P->>MQ: assert campus.events (topic), credit-service.events.retry (direct), campus.events.dlx (direct), the three durable queues
  P->>MQ: bind the main queue to user.registered, order.completed, order.cancelled, order.expired, the retry and dead-letter queues to their exchanges, prefetch 1 on both consumer channels
  P->>MQ: consume credit-service.events and credit-service.events.retry (manual ack), ready = true
  P->>H: createApp, listen on PORT 8004
  note over P,H: /ready answers 200 only while not stopping, the consumer is ready (connected and not blocked) and SELECT 1 succeeds, else 503
  alt any start-up step throws
    P->>P: log Startup failed, shutdown(true), exit code 1
  end
  alt connection or channel error or close, or the broker cancels a consumer
    MQ-->>P: fatal: ready = false, log RabbitMQ consumer unavailable, shutdown(true)
  end
  alt SIGINT or SIGTERM
    P->>H: server.close (stop accepting, let open requests finish)
    P->>MQ: cancel both consumers, wait for in-flight handlers, close the channels and the connection (unacked messages return to the queue)
    P->>DB: prisma.$disconnect
    P->>P: exit (code 1 only when shutdown was triggered by a failure)
  end
```

`main` in `index.ts` builds the token middleware first, so a missing or malformed public key stops the process before any connection is opened. The five `findFirst` calls are the migration check: a missing table throws and the service never starts listening. The broker set-up lives in `startRabbitConsumer` (`messaging/rabbitmq.ts`), which declares every exchange and queue it uses with `assert*` calls (idempotent against the definitions imported at broker boot) and only reports `isReady()` once both consumers are registered. A broker `blocked` notification flips readiness to false without stopping anything; `unblocked` restores it.

There is no reconnect logic: a connection or channel `error` or `close`, or a consumer cancelled by the broker, calls `onFatal`, which logs and starts `shutdown(true)`. `shutdown` runs once: it stops the HTTP listener, closes the consumer (cancelling the consumer tags first so no new deliveries arrive, then awaiting the handlers still running, which ack or forward their message before the channels close), waits for the HTTP server, disconnects Prisma and lets the process exit with code 1 when a failure triggered it; Compose's `restart: unless-stopped` brings it back.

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
| `DATABASE_URL` | Prisma connection | `postgresql://postgres:postgres@localhost:5432/credit_db` (Compose: `…@postgres:5432/credit_db`) |
| `USER_SERVICE_URL` | seed only: log in as the seeded users to read their ids | `http://localhost:8001` (Compose: `http://user-service:8001`) |
| `JWT_PUBLIC_KEY` | access-token verification | required; start-up fails without it |
| `JWT_ISSUER`, `JWT_AUDIENCE` | required `iss` / `aud` | `friend-on-campus-user-service`, `friend-on-campus-services` |
| `RABBITMQ_URL` | consumer connection | `amqp://credit_service:credit-service-dev@localhost:5672/campus` (Compose: `…@rabbitmq:5672/campus`) |
| `CREDIT_EXCHANGE` | exchange bound to | `campus.events` |
| `CREDIT_QUEUE` | main queue | `credit-service.events` |
| `CREDIT_RETRY_EXCHANGE`, `CREDIT_RETRY_QUEUE` | delayed retry | `credit-service.events.retry` |
| `CREDIT_DLX`, `CREDIT_DLQ` | dead letter | `campus.events.dlx`, `credit-service.events.dlq` |
| `CREDIT_RETRY_DELAY_MS` | delay before a retry | `1000` |
| `CREDIT_RETRY_LIMIT` | retries before dead-lettering | `5` |

## API (mounted at `/api/credits`)

| Method and path | Auth | Body | Success | Errors |
|---|---|---|---|---|
| `GET /wallet` | access token; the wallet of the token's `userId` | — | 200 `{ success, data: CreditWalletDTO }` | 401; 404 `Wallet not found` |
| `GET /ledger` | access token | — | 200 `{ data: CreditTransactionDTO[] }`, rows where the caller is sender or receiver, newest first | 401 |
| `POST /escrow/reserve` | none (service-to-service; called by the Order Service; also routed by the gateway, issue #42) | `{ orderId, requesterId, amount }` | 200 `{ data: CreditWalletDTO, message: "Escrow reserved successfully" }` | 400 bad UUID / amount, insufficient available credits; 409 same `orderId` with a different requester or amount |

`orderId` and `requesterId` must be UUIDs; `amount` an integer 1–2147483647. There are no HTTP routes for settle or refund.

Wallet (`CreditWalletDTO`):

```json
{ "success": true, "data": { "userId": "95a7…", "availableCredits": 90, "escrowCredits": 10, "totalEarnedCredits": 0, "updatedAt": "2026-10-18T10:00:00.000Z" } }
```

Ledger entry (`CreditTransactionDTO`):

```json
{ "id": "…", "transactionCode": "TX-9f2c…", "fromUserId": "95a7…", "toUserId": null, "orderId": "0b8e…",
  "amount": 10, "transactionType": "ESCROW_HOLD", "description": "Escrow hold for order 0b8e…", "createdAt": "2026-10-18T10:00:00.000Z" }
```

`GET /health` (process up) and `GET /ready` (consumer connected and database answers).

## Events consumed

Queue `credit-service.events`, bound to `campus.events`. Topology, retry and dead-letter mechanics: [[Architecture]].

| Routing key | Fields read | Action |
|---|---|---|
| `user.registered` | `userId`, `email`, `initialGrant` | Create the wallet with `initialGrant` available and a `WELCOME_GRANT` ledger row (100 from the User Service) |
| `order.completed` | `orderId`, `requesterId`, `courierId`, `rewardCredits` | Settle: requester escrow − amount; courier available + amount and total earned + amount; `ESCROW_RELEASE` |
| `order.cancelled`, `order.expired` | `orderId`, `requesterId`, `rewardCredits` | Refund: requester escrow − amount, available + amount; `ESCROW_REFUND` |

Validation before any write: valid JSON object; `eventType` equals the routing key; `eventId` and ids are UUIDs; `timestamp` is ISO-8601 UTC (`…Z`, optional milliseconds); amounts integers 1–2147483647; `email` well-formed, ≤ 254. The service publishes nothing to `campus.events`.

## Behaviour

### Escrow rules

| Operation | Precondition | Effect | Repeat |
|---|---|---|---|
| reserve (HTTP) | no escrow row for `orderId`; available ≥ amount | escrow row `RESERVED`; available − amount, escrow + amount; `ESCROW_HOLD` | identical repeat returns the wallet unchanged, even after settle or refund; different requester or amount → 409 |
| settle (`order.completed`) | escrow row exists with the same requester and amount; not `REFUNDED` | `RESERVED` → `SETTLED` with `courierId`; balances as above | already `SETTLED` with the same courier → no change; another courier → conflict |
| refund (`order.cancelled` / `order.expired`) | escrow row exists with the same requester and amount; not `SETTLED` | `RESERVED` → `REFUNDED`; balances as above | already `REFUNDED` → no change |

- A wallet that does not exist yet is created on first reserve or settle, with 100 credits, a `credit_grants` row and a `WELCOME_GRANT` ledger row. A wallet without a grant row, or a grant with a different amount, is a conflict.
- Missing escrow, requester / amount mismatch, settle after refund and refund after settle are conflicts (`CreditConflict`, 409 over HTTP; permanent failure on the queue → dead-letter).
- Ledger codes are `TX-` + 24 hex characters. Types: `WELCOME_GRANT`, `ESCROW_HOLD`, `ESCROW_RELEASE`, `ESCROW_REFUND`.
- Balance changes are conditional updates (`available ≥ x`, `escrow ≥ x`); the database also enforces `available_credits ≥ 0`, `escrow_credits ≥ 0`, positive amounts, the three escrow states and `SETTLED` ⇔ `courier_id` present.

### Transactions and idempotency

- Every operation runs in one `Serializable` Prisma transaction (max wait 5 s, timeout 10 s). On `P2034` (serialization failure) or `P2002` (unique violation) the whole transaction is retried, up to 9 retries with 5 ms × attempt backoff.
- Each consumed event is recorded in `processed_credit_events` (`event_id`, `event_type`, `fingerprint` = SHA-256 of the validated event) in the same transaction as its effect. The same `eventId` with the same fingerprint is skipped; with different content it is a conflict and goes to the dead-letter queue.
- Failure classes: invalid event and business conflict → permanent; Prisma `P2000, P2003, P2004, P2005, P2006, P2007, P2011, P2020` → permanent; anything else → transient (retried 5 times, 1 s apart, then dead-lettered).
- A broker or channel failure closes the consumer and exits the process with code 1; Compose restarts it.

### Seed

`src/database/seed.ts` logs in to the User Service as `alice@u.nus.edu`, `bob@u.nus.edu` and `admin@nus.edu.sg` (`Password123!`), reads each user id, logs out, then initialises each wallet once (100 credits). Existing wallets, grants and ledgers are kept.

## Data

`src/database/prisma/schema.prisma`, migration `20260924050000_init` (one squashed migration; needs an empty `credit_db`).

| Table | Columns | Notes |
|---|---|---|
| `credit_wallets` | `user_id` uuid PK, `available_credits` int default 100, `escrow_credits` int default 0, `total_earned_credits` int default 0, `created_at`, `updated_at` | CHECK available ≥ 0, escrow ≥ 0 |
| `credit_transactions` | `id` uuid PK, `transaction_code` varchar(30) unique, `from_user_id`?, `to_user_id`?, `order_id`?, `amount` int, `transaction_type` varchar(30), `description` text?, `created_at` | CHECK amount > 0 |
| `credit_grants` | `user_id` uuid PK, `amount` int, `created_at` | one welcome grant per user; CHECK amount > 0 |
| `credit_escrows` | `order_id` uuid PK, `requester_id`, `courier_id`?, `amount` int, `state` varchar(16), `created_at`, `updated_at` | CHECK state in `RESERVED, SETTLED, REFUNDED`; CHECK `SETTLED` ⇔ courier set |
| `processed_credit_events` | `event_id` uuid PK, `event_type` varchar(64), `fingerprint` varchar(64), `processed_at` | event dedupe |

Diagram: [[Data Model]].

## Tests

All need PostgreSQL; the messaging suite also RabbitMQ (the `credit_test` broker account). Each is a script that prints `PASS` lines.

| Command | File | Covers |
|---|---|---|
| `test:integration` | `tests/credits.integration.test.ts` | 404 on a missing wallet without writes; JWT validation and wallet / ledger ownership; HTTP reserve, removed settle / refund routes, validation, concurrent create / reserve / settle, rollback on database failure |
| `test:messaging` | `tests/messaging.integration.test.ts` | Real RabbitMQ: grants, HTTP and event idempotency, concurrency, confirms and returns, DLQ, retries, readiness, durable retry across restart, redelivery after a crash between commit and ack |
| `test:migration` | `tests/migration.integration.test.ts` | The migration creates five empty tables and enforces the uniqueness and CHECK constraints |
| `test:seed` | `tests/seed.integration.test.ts` | Three 100-credit wallets with one grant each; balances and ledger kept on concurrent reruns; session cleanup |

Commands run with `--workspace=@campus-errand/credit-service`. See [[Testing and Evidence]].
