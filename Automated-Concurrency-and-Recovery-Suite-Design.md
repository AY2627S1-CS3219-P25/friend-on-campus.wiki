<!--
AI Assistance Disclosure:
Tool: Codex (model: GPT-6), date: 2026-10-26
Scope: Issue #64 design document requested by Reallyeasy1, grounded in current Order/Credit implementations and existing tests. Workload, verification harness and delivery increments are proposals; no implementation or execution results are claimed.
Author review: <to be completed by Reallyeasy1>
-->

> **Status: proposed implementation specification.** This page explains how to satisfy [issue #64](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/64). It is not a completed test report or a claim that the issue passes.
>
> **Source snapshot:** `main` at [`f046d97`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/commit/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96), inspected 26 October 2026 (SGT). **Issue owner:** `Reallyeasy1`. **Milestone:** Sprint 4. Source facts below are verified against code; the proposed suite still needs implementation, execution and author review.

**Reading guide:** [20-courier race](#4-c20-exactly-one-successful-claim) · [100-attempt workload](#5-w100-an-exact-reproducible-credit-workload) · [Recovery scenarios](#7-recovery-scenarios-and-controlled-failure-points) · [Evidence](#9-evidence-format-and-passfail-rules) · [Implementation sequence](#10-bounded-implementation-sequence-for-d4).

## 1. What this suite must prove

The suite must show that simultaneous requests and interrupted delivery do not assign an errand twice, spend credits twice, or lose a committed operation. It produces a reproducible evidence bundle tied to a commit.

| Issue #64 requirement | Proposed check | Evidence needed |
|---|---|---|
| 20 eligible couriers claim one open errand; exactly one succeeds | C20: release 20 authenticated requests together against real Order persistence | All 20 responses, persisted winner, version delta and accepted-event count |
| 100 synthetic credit-operation attempts across grants, reservations, settlements, releases, duplicates and concurrency | W100: explicit 100-entry manifest through the real Credit handler and PostgreSQL | Attempt log, exact operation counts, checkpoints and final reconciled state |
| No negative balances, duplicated effects or unexplained creation/loss | I1–I6: wallet, escrow, grant, ledger and receipt invariants | Run-scoped snapshots and expected-versus-observed assertions |
| Lost responses after commit | R1: suppress an Order claim response after the upstream commits | Proof of commit, missing client response, safe reconciliation and unchanged effect count |
| Service interruptions and idempotent recovery | R2–R5: commit-before-ACK crash, stopped consumer, broker outage and interrupted transaction | Fault trigger, recovery timeline, redelivery/restart evidence and invariants |
| Record workload, failures and pass/fail | E1: machine-readable report and short human summary | Manifest, seed, commit, environment, per-case results and nonzero failure exit |

**Scope boundary:** 100 attempts is a workload count, not 100 simultaneous requests or a latency claim. Performance obligations in issues #43–45 remain separate. This suite verifies correctness and bounded recovery; it does not establish production availability, exactly-once transport, or multi-node failover.

**Terminology:** a *logical operation* is a grant/reservation/settlement/refund that may be attempted more than once. An *attempt* is one submission by the test driver. A *delivery* is a broker delivery, possibly a redelivery. A *financial effect* is a committed balance/ledger change. Keep these four counts separate.

## 2. Existing implementation and reusable tests

| Area | Verified current behavior | Reuse and remaining gap |
|---|---|---|
| Claim concurrency | Order conditionally updates `OPEN` plus `version`, increments the version and writes `order.accepted` in one transaction. Healthy losers receive `409`. | Current Order unit/app tests use sequential claims and fake persistence; they do not prove a 20-way database race. |
| Credit transactions | Serializable transactions, nonnegative balance constraints, conditional debits, one grant per user and one escrow per order. Serialization/uniqueness conflicts retry the whole transaction, up to 10 total attempts. | Reuse real PostgreSQL integration tests; add the explicit 100-attempt manifest and reconciliation report. |
| Event idempotency | Processed-event identity, financial effect and associated Credit outbox writes commit together. Same event ID and fingerprint is a no-op; changed content under that ID conflicts. | Existing messaging tests cover duplicates and competing terminal commands. Preserve event IDs and payloads when testing a retry. |
| Crash recovery | Credit messaging tests already kill a child after a grant commits but before ACK, then verify redelivery applies the grant once. | Reuse that synchronization pattern; extend it to reservation and settlement/refund effects and receipts. |
| Reservation saga | Existing Order messaging tests use real databases/broker, but manually publish the Order outbox. Only the Credit-result leg uses real Debezium in that suite. | Keep those tests; full-path recovery evidence must run the actual Order and Credit CDC connectors. |
| Isolation/evidence | Aggregate runner supplies a unique Compose project, dynamic loopback ports, temporary JWT keys, test databases and cleanup. CDC UAT has bounded polling, JSON results and failure exit status. | Reuse these conventions rather than add another test framework or load-testing service. |

Credit exposes wallet/ledger **reads** over HTTP. There are no public reserve/settle/refund mutation endpoints to load-test. Production mutations are `user.registered`, `order.reservation.requested`, `order.completed`, `order.cancelled` and `order.expired` events. [S2–S8]

The issue's “release” is interpreted here as **refund of held credits to the requester** after cancellation/expiry. In the existing ledger, `ESCROW_RELEASE` instead means **payout to the courier**; `ESCROW_REFUND` means return to the requester. Assertions must follow those actual types. This interpretation is explicit for author review.

## 3. Test structure and isolation

Use the existing Node/TypeScript test stack, PostgreSQL, RabbitMQ, Debezium and Compose. Add test drivers and observers; retain service boundaries and production contracts.

```mermaid
flowchart TD
    M["Run manifest and isolated fixtures"] --> C["C20: authenticated HTTP claim race"]
    M --> W["W100: concurrent Credit handler calls"]
    M --> R["R1–R5: controlled recovery cases"]
    C --> O["Real Order API and database"]
    W --> P["Real Credit transactions and database"]
    R --> F["Isolated services, broker and CDC"]
    O --> V["Persisted-state assertions"]
    P --> V
    F --> V
    V --> E["JSON results and evidence summary"]
    classDef input fill:#EAF2FF,stroke:#2563EB,color:#172554
    classDef fault fill:#FFF4E5,stroke:#D97706,color:#78350F
    classDef evidence fill:#ECFDF5,stroke:#059669,color:#064E3B
    class M,C,W,O,P input
    class R,F fault
    class V,E evidence
```

The three lanes answer different questions:

1. **C20 uses real HTTP/authentication and Order PostgreSQL.** Create an errand through the existing API and wait for the actual reservation saga to make it `OPEN`.
2. **W100 invokes `createCreditEventHandler` concurrently against the real Credit service/store and a dedicated PostgreSQL test database.** This exercises validation, deduplication and simultaneous transactions without inventing Credit HTTP endpoints. It is explicitly database/handler integration evidence, not broker-delivery evidence. Publishing many messages to a single serial consumer would not by itself prove concurrent database operations.
3. **Recovery cases use real processes and broker delivery.** Full saga cases use the actual CDC connectors. Test-only wrappers may pause the existing handler after commit and before ACK; they must not replace its database transaction or add a production fault endpoint.

Each run must have a unique `runId`, Compose project, fixture IDs and database/resource manifest. Use dedicated `_test` databases for service-level tests. Full-stack service databases may retain their existing names inside the run's **new isolated volumes**. W100 identities are synthetic and separate from C20's registered students; do not let welcome-grant events from one lane contaminate another lane's balance totals.

The controller may stop only resources recorded as belonging to that run. Collect evidence before teardown; clean up in `finally` and signal handlers. Do not target the shared AWS demo host, a developer's normal Compose project, or existing volumes. Routine AWS smoke checks can reuse API assertions later; destructive drills belong in the isolated test environment.

## 4. C20: exactly one successful claim

### Preparation

- Register/login one requester and 20 distinct eligible `STUDENT` couriers using the existing User API. No courier is the requester. Use normal bearer JWTs, not the mock `x-user-id` headers from unit tests.
- Create a valid errand with a funded requester and a valid supplier. Wait for `OPEN`; a `202 PENDING` creation response is insufficient. Verify its escrow is reserved and expiry remains comfortably beyond the test deadline.
- Capture order ID, version `v0`, current courier and existing accepted-event count. Require no assigned courier and zero accepted events for this fresh fixture.
- Prepare 20 requests, then release a shared start barrier. Record actual dispatch/completion timestamps; do not serialize the requests with `await` in a loop. Use `Promise.allSettled` so every outcome is recorded.

```mermaid
sequenceDiagram
    participant H as Test controller
    participant C as 20 couriers
    participant O as Order Service
    participant D as Order database
    H->>C: Release start barrier
    C->>O: 20 overlapping accept requests
    O->>D: Competing OPEN/version updates
    D-->>O: One transition commits with outbox event
    O-->>C: One 200, nineteen 409
    H->>D: Read winner, version and outbox
    D-->>H: One courier, v0 + 1, one accepted event
```

### Pass conditions

| Observation | Required result in the healthy race |
|---|---|
| Driver | Exactly 20 attempts from 20 distinct eligible courier identities |
| HTTP outcomes | Exactly one `200` and nineteen `409`; no timeout, `401`, `403`, `5xx` or unexplained result |
| Persisted Order | `ACCEPTED`; courier ID equals the successful caller; `version = v0 + 1` |
| Order outbox | Exactly one `order.accepted` row for that fixture; its courier matches the row |
| Credit state | Original reservation unchanged by claiming; no extra hold or payout |

A timeout is **not** silently counted as a losing claim. Reconcile its persisted state and fail/report the healthy C20 case; ambiguity is exercised deliberately in R1. Repeat C20 on fresh errands if needed to investigate a failure, preserving every run. One passing race proves the recorded workload, not every possible schedule.

## 5. W100: an exact, reproducible credit workload

### Manifest and execution

Create 10 synthetic users with no existing wallets/grants: five requesters and five couriers. Grant each **100 fixture credits**. Each requester reserves four different orders at 10 credits each. Settle two of each requester's orders and refund the other two. Assign two payouts to each courier.

For every logical operation, submit the same validated event **twice**, preserving its event ID, timestamp and economic payload. These are two driver attempts, one expected effect. Use `createCreditEventHandler` so fingerprints come from production parsing rather than a test reimplementation.

| Phase | Logical operations | Attempts per operation | Driver attempts | Expected new effect |
|---|---:|---:|---:|---|
| G: welcome grants | 10 users | 2 | 20 | 10 grants and 10 grant ledger rows |
| H: reserve escrow | 20 orders | 2 | 40 | 20 holds, 20 hold ledger rows and 20 reservation results |
| S: settle to courier | 10 orders | 2 | 20 | 10 payouts and 10 settlement receipts |
| F: refund requester | 10 other orders | 2 | 20 | 10 refunds and 10 refund receipts |
| **Total** | **50** | **2** | **100** | **50 financial effects, not 100** |

Await each phase before dependent work begins. Within a phase, launch deterministic batches of **10 simultaneous attempts**, including duplicate pairs and operations sharing a wallet, and await all results before the next batch. The seed determines fixture IDs and batch ordering; save the expanded manifest so the exact schedule can be rerun. Database scheduling remains nondeterministic, so record actual starts/finishes too. Ten is a proposed test batch size, not a throughput requirement.

Do not pad the 100 with polling, authentication, SQL retries, or automatic broker redeliveries. Record those separately. All 100 baseline attempts should complete without an unexpected error; successful duplicate attempts are no-ops, not additional ledger entries. Recovery cases and adversarial cases below are **additional named workloads**, with their own counts.

### Expected checkpoint totals

These totals cover only the ten W100 users and their twenty orders.

| Checkpoint | Sum available | Sum wallet escrow | Sum available + escrow | New ledger rows, cumulative |
|---|---:|---:|---:|---:|
| Before G | 0 | 0 | 0 | 0 |
| After G | 1,000 | 0 | 1,000 | 10 |
| After H | 800 | 200 | 1,000 | 30 |
| After S | 900 | 100 | 1,000 | 40 |
| After F | 1,000 | 0 | 1,000 | 50 |

Final per-user result: each requester has 80 available and zero escrow; each courier has 120 available, zero escrow and 20 cumulative earned credits. Final escrow states: ten `SETTLED`, ten `REFUNDED`, none `RESERVED`. There should be 50 processed event IDs and 40 Credit outbox rows for this manifest: 20 reservation results plus 20 financial receipts. Replaying each identical event creates none of those rows again. [S3–S5]

## 6. Assertions: how correctness is measured

Assertions must inspect persisted state, not just promises resolving or a queue becoming empty. Take each financial snapshot in a **consistent read transaction**, or after a completed phase with no in-flight fixture writes; unrelated sequential reads during writes can manufacture a false conservation failure.

| ID | Invariant | Assertion |
|---|---|---|
| I1 | Nonnegative balances | Every fixture wallet has available and escrow balances ≥ 0. Keep the database CHECK constraints enabled. |
| I2 | Supply conservation | `sum(available + escrow) = baseline total + new legitimate grants` for the closed fixture. W100's new grants total 1,000. |
| I3 | Escrow reconciliation | Per requester, wallet escrow equals the sum of that requester's `RESERVED` escrow rows. |
| I4 | One economic effect | At most one grant per fixture user, one hold per order and one terminal settlement **or** refund per order, never both. Require exactly the effects expected by the manifest at each checkpoint; rejected/pending operations need not have a terminal effect. Matching retries produce no extra financial ledger row. |
| I5 | Ledger explains balances | Reconstruct each user's available/escrow deltas using `WELCOME_GRANT`, `ESCROW_HOLD`, `ESCROW_RELEASE` and `ESCROW_REFUND`, and compare with actual wallets. |
| I6 | Atomic processing evidence | After success, the event marker and required effect/outbox rows exist together. An infrastructure failure before commit leaves no additions or changes from that attempted transaction relative to its baseline. A reservation business refusal may correctly commit its marker and failed-result outbox while leaving money/escrow unchanged. |

**Avoid double-counting:** `totalEarnedCredits` is cumulative earnings, not additional supply. Reserved amounts in `credit_escrows` describe funds already counted in wallet escrow. A settlement ledger row can appear in both participants' API ledgers; deduplicate by transaction ID before aggregating.

**Grant accounting:** reserve/settle can lazily initialize a missing wallet with a grant. W100 pregrants all participants and asserts no unexpected users appear. Other scenarios must include any legitimate new grant in their expected supply; a balance increase alone is not proof of credit creation.

**Outbox accounting:** production Debezium does not mark an outbox row `DELIVERED`. Assert event identity, destination effect and, where relevant, consumer dedup markers. Do not wait for the unused status column to change. Different event IDs for the same reservation may legitimately produce additional reservation-result events without a second hold; the W100 exact counts depend on replaying identical IDs. [S3–S7]

### Additional rejection/concurrency checks

Run these outside W100, reusing existing cases where possible:

- Six distinct concurrent 30-credit reservations against one pregranted 100-credit wallet: exactly three holds; remaining reservations rejected without negative balance. Through reservation events, rejection is expressed by `credit.reservation.failed`, not necessarily a thrown driver error.
- Competing settlement and refund for one reserved order: exactly one terminal state/effect; the incompatible command is reported as a conflict. Either winner is valid; the oracle derives balances from the winning state.
- Same event ID with changed amount/requester/courier: conflict, no new money movement. A normal retry must not regenerate its timestamp.
- Different event IDs for the same economic operation: no duplicate financial effect; assert current result-event semantics separately.
- Reserve replay after closure: do not reopen escrow. Distinguish the direct domain-method behavior from the event reservation path, which can return a failed reservation result for a new event on a closed reservation.

## 7. Recovery scenarios and controlled failure points

Run one fault case at a time with fresh fixture IDs. Each case records precondition → fault trigger → observed failure → restoration → final invariants. A sleep followed by a kill is not proof that the intended transaction boundary was reached.

| Case | Injection and synchronization | Required recovery evidence |
|---|---|---|
| **R1: lost HTTP response after commit** | A test-only proxy forwards an accept request, waits for the upstream success and verifies the committed winner, then closes the client connection without forwarding that response. | Caller sees an ambiguous transport failure. `GET /api/orders/:id` identifies the winner. Retrying the same known-order claim returns `409` under today's contract; winner/version/outbox count remain unchanged. |
| **R2: crash after Credit commit, before ACK** | Reuse the child-process messaging harness: real handler completes, child sends a `committed` IPC signal and pauses before returning to the consumer; controller sends SIGKILL and starts a replacement consumer on the same durable queue. Cover grant, reservation, settlement and refund fixtures. | Observe actual redelivery of the same event, followed by successful handling. One effect, one processed marker and no extra result/receipt for the replay. Final state survives a new process/client. |
| **R3: Credit unavailable during reservation** | Stop the run's Credit process before creating the order. Keep Order, RabbitMQ and Order CDC active. Prove the request was committed and published to the durable Credit queue. | Order remains `PENDING` and no partial hold exists. Start Credit; real Credit CDC delivers its result; Order becomes `OPEN` exactly once with one hold, or the separately tested expiry path refunds correctly. |
| **R4: broker interruption** | Pause the run's Order CDC connector while the broker and Order API are healthy. Create an order, verify its committed `PENDING` row and reservation-request outbox, then stop the isolated broker before that connector publishes the row. | Restart broker, explicitly restart any service that exited, and resume Order CDC with its existing offsets. Retained WAL/outbox/offsets permit delivery; the reservation completes once. Recheck all effects and recovery readiness. Do not assume Order can accept HTTP writes after a fatal broker disconnect. |
| **R5: failure before transaction commit** | Use a test-only transactional wrapper to signal after an uncommitted debit and pause before commit; kill that child promptly, keeping PostgreSQL running. Reuse the existing rollback tests as supporting checks. | A separate reader sees the exact pre-fault baseline: no partial debit or new/changed escrow, ledger, marker or receipt from this attempt. Replay the same command through a new process and obtain one complete effect. |

R5 is a **process-interruption/rollback test**, not a claim that PostgreSQL itself was stopped. Kill promptly after its pause signal, before the store's 10-second interactive-transaction timeout; record whether SIGKILL or a timeout actually ended the transaction. A timeout rollback cannot be reported as the intended crash injection. A real PostgreSQL outage drill is a useful extension in Appendix A; injected P1001 errors alone do not establish that result. R3/R4 must label real CDC versus manual relay correctly.

```mermaid
sequenceDiagram
    participant T as Test controller
    participant Q as RabbitMQ
    participant C as Credit worker
    participant D as Credit database
    Q->>C: Deliver event E
    C->>D: Commit marker, effect and required outbox
    D-->>C: Commit succeeds
    C-->>T: IPC committed, pause before ACK
    T->>C: Kill worker
    Note over Q,D: Committed effect survives, delivery remains unacknowledged
    T->>C: Start replacement worker
    Q->>C: Redeliver the same E
    C->>D: Check event identity and fingerprint
    D-->>C: Already processed, no second effect
    C-->>Q: ACK
    T->>D: Assert one effect and unchanged balances
```

### Recovery contract and deadlines

- **Lost reply is not failed mutation.** For known Order IDs, reconcile state before deciding whether another action is needed. The suite must not demand a replayed `200` where the existing API returns `409`.
- **Order creation is not retry-idempotent today.** `POST /api/orders` has no implemented request idempotency key. Blind retry can create another order. Record this limitation; adding that contract is a separate product change, not an assumption hidden in the test.
- **At-least-once transport is expected.** Verify idempotent effects rather than asserting exactly one broker delivery.
- **Do not confuse liveness with readiness.** `/health` is insufficient. Check service `/ready`, database access, expected consumers, active CDC replication slots and the target business result. Slot activity alone does not prove delivery.
- **Restoration is explicit.** A manually stopped container stays stopped. A broker disconnect may terminate a consumer process; do not assume invisible in-process reconnection.
- **Proposed harness bounds:** 120 seconds for initial environment readiness; 90 seconds from restoration to the expected business state; a 15-minute suite watchdog. Make them named configuration values, record them in the report, and review them after the first run. These are test deadlines, not approved production SLOs. Use bounded polling and include last observed state on timeout.
- Unexpected DLQ entries or unprocessed fixture events fail the recovery case. Expected poison/conflict events belong in separately labelled negative cases. An explicitly manual DLQ replay is a different result from automatic recovery and must be reported as such.

## 8. Proposed implementation locations and CI wiring

All new paths/commands in this section are **proposed and do not exist at the inspected commit**.

| Location | Responsibility |
|---|---|
| `scripts/uat/uat-reliability.mjs` | C20 and full-stack R1/R3/R4 orchestration; reads the run manifest; writes E1 results |
| `scripts/uat/reliability/manifest.mjs` | Expanded workload IDs, seed, counts and dependency ordering; no credentials |
| `scripts/uat/reliability/assertions.mjs` | Read-only Order/Credit observations and normalized evidence checks |
| `services/credit-service/tests/reliability.integration.test.ts` | W100 on real PostgreSQL with production event handler; invariant/rejection checks |
| Existing Credit messaging test, or a separately registered messaging file | R2 and process-boundary R5 helpers; reuse child IPC and durable delivery setup |
| `scripts/ci/run-all-tests.mjs` | Execute the full-stack driver in the existing isolated stack before teardown |
| `.github/workflows/ci.yml` | Register invocation and always-upload evidence in the existing appropriate jobs |

Prefer the existing categories: add W100 to Credit `test:integration`, broker/process cases to `test:messaging`, and the full-stack driver to root `test:acceptance`. Update the static CI matrix whenever its script selection changes and run `npm run ci:validate-tests`. Do not add an unrecognized `test:reliability` script or `--reliability` runner flag and assume CI will discover it.

Existing commands to reuse, after the relevant changes and required isolated infrastructure are available:

```bash
npm run test:integration --workspace=@campus-errand/credit-service
npm run test:messaging --workspace=@campus-errand/credit-service
npm run test:messaging --workspace=@campus-errand/order-service
npm run ci:validate-tests
npm run typecheck
npm run lint
```

`npm test` already provisions the aggregate isolated stack. Extend its existing acceptance stage rather than run destructive fault drills against an arbitrary `GW` URL. The proposed standalone driver's contract must require the owning Compose-project/resource manifest, not just a base URL. Database/broker credentials are supplied at runtime and excluded from artifacts.

## 9. Evidence format and pass/fail rules

Proposed output directory: `test-results/reliability/<runId>/`.

| Artifact | Content |
|---|---|
| `manifest.json` | Commit, seed, fixture IDs, expanded W100 attempts, scenario selection, concurrency/batch sizes and configured deadlines |
| `attempts.jsonl` | Attempt ID, logical operation/event ID, scenario, start/end, expected outcome, observed status/error category, related order ID |
| `checkpoints.json` | Run-scoped wallet/grant/escrow/ledger/processed-event/outbox observations and invariant assertions |
| `faults.jsonl` | Exact target, trigger confirmation, stop/kill/restart timestamps and recovery observation |
| `results.json` | Per-case PASS/FAIL/BLOCKED, expected/actual counts, invariant failures, recovery duration and artifact references |
| `summary.md` | Short reviewer-readable result with commit/environment and limitations; links to raw evidence |

Keep tokens, cookies, keys, connection strings, real student data and unrestricted request bodies out of reports. Store synthetic identities and normalized errors. Upload the bundle and relevant sanitized container logs with `if: always()` **before** the run's cleanup removes its resources.

**Overall PASS requires** all C20 assertions, all 100 baseline attempts accounted for, I1–I6 satisfied, and every required R1–R5 case passing. A failed prerequisite is `BLOCKED`, not a skipped pass; overall exit must be nonzero for FAIL or BLOCKED. Do not replace an earlier failure with a later green retry: retain both runs and explain the fix/environment change.

Example record shape, intentionally containing no fabricated result:

```json
{
  "schemaVersion": 1,
  "runId": "<generated>",
  "commit": "<tested full SHA>",
  "seed": "<recorded seed>",
  "caseId": "W100",
  "expectedDriverAttempts": 100,
  "observedDriverAttempts": null,
  "outcome": "NOT_RUN",
  "invariantFailures": [],
  "artifacts": []
}
```

Elapsed time starts at the recorded fault restoration for recovery metrics. Queue emptiness, a green job, or HTTP success alone is not the correctness oracle. A report for only W100 must not claim the entire issue passed.

## 10. Bounded implementation sequence for D4

These are proposed work increments, not new assignments or a committed schedule. Reuse existing tests and keep the work inside the project's existing D4 integration/evidence window; the issue's 13 November sprint end is not permission to miss the earlier submission date recorded in [[AWS Deployment and D4 Delivery Plan]].

| Increment | Reviewable output | Done when |
|---|---|---|
| 1. Manifest and observers | Fixture isolation, result schema, invariant helpers | Counts and accounting oracle have reviewed tests; no secrets in sample output |
| 2. C20 and W100 | Real 20-courier race and exact credit workload | Persisted assertions and full evidence pass on an isolated run |
| 3. Recovery cases | Reused/extended crash harness plus real stack interruptions | Each fault trigger is demonstrated and recovery passes without duplicate effects |
| 4. CI and evidence | Registered scripts, artifact upload, runbook | CI fails on assertion/BLOCKED results; one candidate-commit evidence bundle is complete |

Keep a failing case small and reproducible; fix defects in separate implementation changes reviewed by the relevant service owner. Do not weaken an assertion to meet the deadline. If time is constrained, defer Appendix A and extra repetitions before reducing the issue's required coverage. This page alone does not close issue #64.

### Author-review points

1. Confirm the issue's “release” wording means requester refund in addition to courier settlement, as represented by W100.
2. Confirm the proposed 10-attempt batch size and harness deadlines; neither is a new performance acceptance target.
3. Confirm that the report presents W100 as database/handler integration and R2–R4 as transport/full-stack evidence, rather than claiming all 100 attempts travelled through HTTP or RabbitMQ.
4. Record the known lack of creation-request idempotency, or separately authorize that product change; it cannot be claimed by this test suite.

Issue metadata also conflicts: the body says **High** priority while its label says **priority: medium**. This document preserves the acceptance requirements without changing backlog priority.

## 11. Source index and evidence status

All repository links below pin the inspected source commit; mutable Wiki pages are context, not passing evidence.

- **S1 — Requirement:** [issue #64](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/64), including owner and milestone text. The linked D1 reference is inherited from the issue; this review did not independently re-audit the original D1 document.
- **S2 — Order contract and concurrency:** [routes](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/order-service/src/orders/order.routes.ts), [repository](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/order-service/src/repositories/order.repository.ts), [service](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/order-service/src/orders/order.service.ts).
- **S3 — Credit effects and transaction boundary:** [service](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/credit-service/src/credits/service.ts), [store](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/credit-service/src/credits/store.ts).
- **S4 — Events, HTTP and persistence:** [Credit event parser](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/credit-service/src/credits/events.ts), [Credit routes](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/credit-service/src/credits/routes.ts), [Prisma schema](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/credit-service/prisma/schema.prisma), [initial database constraints](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/credit-service/prisma/migrations/20260924050000_init/migration.sql).
- **S5 — Existing Credit tests:** [integration](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/credit-service/tests/credits.integration.test.ts), [messaging and commit-before-ACK child](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/credit-service/tests/messaging.integration.test.ts).
- **S6 — Existing Order tests:** [fake-repository unit cases](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/order-service/test/order.service.test.ts), [reservation saga and manual Order relay](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/order-service/test/reservation.messaging.test.ts).
- **S7 — Full CDC and readiness:** [CDC UAT](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/scripts/uat/uat-cdc.mjs), [CDC readiness helper](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/scripts/ci/wait-for-cdc.mjs), [shared messaging](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/packages/messaging/src/index.ts).
- **S8 — Runner and CI:** [aggregate runner](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/scripts/ci/run-all-tests.mjs), [Compose overrides](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/docker-compose.test.yml), [matrix validator](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/scripts/ci/validate-test-matrix.mjs), [workflow](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/.github/workflows/ci.yml).
- **Context:** [[Order Service]], [[Credit Service]], [[Testing and Evidence]], [[AWS Deployment and D4 Delivery Plan]]. Some older Wiki facts are stale: current Credit has `test:unit`, and historical test counts/PR states are not current execution evidence.

**Verification status for this document:** issue, code and existing test sources inspected; no C20/W100/R1–R5 execution performed while writing this page. All result fields remain unclaimed until an actual run is attached.

## Appendix A. Extensions after the required suite

- Actual PostgreSQL container interruption and restart, proving rollback/durable recovery with unchanged volumes and reconnecting clients.
- Longer seeded/randomized workloads, additional schedules, multi-process Credit writers and prolonged contention.
- Cloud host reboot, disk-full, backup restoration and broader deployment recovery drills.
- Separate throughput/latency campaigns for issues #43–45; report achieved concurrency and arrival rate rather than infer either from W100's attempt count.
- Product changes such as idempotent Order creation or richer command receipts, only under an independently reviewed design.

These extensions are not substitutes for C20, W100 or the required recovery evidence above.
