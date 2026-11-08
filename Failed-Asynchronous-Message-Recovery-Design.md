<!--
AI Assistance Disclosure:
Tool: Codex (model: GPT-6), date: 2026-11-08
Scope: Inspect the current messaging, CDC, saga and test implementation; propose bounded failed-message detection, recovery and verification for the existing K3s deployment.
Author review: <to be completed by Reallyeasy1>
-->

# Failed Asynchronous Message Recovery Design

**Status:** Proposed implementation and acceptance criteria; source inspection completed, new behaviour and operational evidence pending.

**Source baseline:** [`main` at `7f10ecc`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/tree/7f10eccb57145e3df42f09aff6801b453d8742ce), inspected 8 November 2026.

**Delivery constraint:** Recorded D4 submission is **11 November, 10:00 Singapore time**. Prioritise a small demonstrated recovery path and preserve time for the remaining deliverables.

**Related work:** [Issue #134: dead-letter detection, alerts and replay](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/134), [#46](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/46), [#22](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/22), [Graceful Degradation and Data Durability](Graceful-Degradation-and-Data-Durability-Design), [Automated Concurrency and Recovery Suite](Automated-Concurrency-and-Recovery-Suite-Design), [System Testing and Evidence](Automated-System-Testing-and-Evidence-Design), [Logging, Monitoring and Alerts](Centralised-Logging-Health-Monitoring-and-Alerts-Design).

**Quick navigation:** [Current implementation](#2-what-actually-exists-today) · [Retry contract](#3-processing-and-retry-contract) · [Safe replay](#4-inspection-and-targeted-replay) · [SAGA recovery](#5-saga-recovery-repair-delivery-without-inventing-business-outcomes) · [Evidence](#7-verification-and-evidence) · [Implementation tasks](#8-implementation-sequence-and-d4-cut-line)

## 1. Decision and intended outcome

Keep PostgreSQL transactional outboxes, Debezium, RabbitMQ and the current service consumers. Add visibility into failed delivery and a **bounded, operator-triggered recovery tool**. Retain the existing SAGA: Order owns order transitions; Credit owns money, escrow and financial receipts.

A failed message should have an identifiable reason, a safe retained location, an accountable recovery decision and a verifiable business outcome. Moving a message out of a dead-letter queue is only a transport step. It does not prove that an order opened, a wallet changed correctly, or a notification reached its durable inbox.

The D4 scope is:

1. Demonstrate the existing distinction between invalid messages, bounded processing retries and dependency outages.
2. Detect new dead letters and sustained processing failure through the central monitoring design.
3. Inspect failures without dumping personal data, then replay a small approved batch into **one consumer** with the original business identity.
4. Verify duplicate delivery and crashes cannot create a second financial effect.
5. Document the current single-data-node availability limit. Additional application replicas do not remove it.

This page is a design, not evidence that those additions have been deployed. Existing test source is identified below; none of its tests was executed while preparing this page.

## 2. What actually exists today

### 2.1 Delivery path

User registration, order changes and Credit results/receipts use database outboxes and Debezium Server 2.7. The normal event exchange is `campus.events`. Runtime service publishers and Debezium are different publication paths; verifying one does not establish the other's behaviour. [S1–S6]

```mermaid
flowchart TB
    DB["Business transaction + outbox"] --> CDC["Debezium CDC"]
    CDC --> EX["campus.events"]
    EX --> SQ["Shared quorum main queues"]
    EX --> CQ["Chat classic main queue"]
    SQ --> SH["Shared consumer"]
    SH -->|"success after commit"| OK["ACK"]
    SH -->|"retryable: wait, requeue"| SQ
    SH -->|"permanent or exhausted: DROP"| SD["Service DLX → DLQ"]
    CQ --> CH["Chat consumer"]
    CH -->|"success after handler"| OK
    CH -->|"confirmed transfer"| CR["Chat retry queue + worker"]
    CR -->|"wait, confirmed return"| CQ
    CH -->|"permanent or exhausted"| CD["Confirmed transfer to Chat DLQ"]
    classDef store fill:#eaf2ff,stroke:#3266a8,color:#152a43;
    classDef process fill:#eef8f2,stroke:#38835a,color:#193b29;
    classDef failure fill:#fff2e4,stroke:#b77624,color:#51330d;
    class DB,EX,SQ,CQ store;
    class CDC,SH,CH,OK process;
    class SD,CR,CD failure;
```

**Read the two branches separately.** There is no shared retry queue for Order, Credit or Notification. Chat's retry worker is application code; it is not a TTL/dead-letter delay queue. The diagram shows application topology, not independent failure domains: the broker currently has one replica on the data node. [S1, S2, S7]

### 2.2 Consumer inventory

These are source defaults. An implementation task must record the effective deployed configuration before changing it.

| Consumer | Main queue | Retry behaviour and default | DLX → DLQ |
|---|---|---|---|
| Order | `order-service.events`, quorum | Shared delayed requeue; 5-second delay; transient `retryLimit=5` | `order-service.events.dlq` → `order-service.events.dlq` |
| Credit | `credit-service.events`, quorum | Shared delayed requeue; 5-second delay; transient `retryLimit=5` | `campus.events.dlx` → `credit-service.events.dlq` |
| Notification | `notification-service.events`, quorum | Shared delayed requeue; 2-second delay; transient `retryLimit=5` | `notification-service.events.dlx` → `notification-service.events.dlq` |
| Chat | `chat-service.events`, classic declaration | Confirmed transfer through `chat-service.events.retry`; 2-second delay; `retryLimit=30` | `chat-service.events.dlx` → `chat-service.events.dlq` |

All four DLQs are declared durable, without an explicit quorum type. Their durability should not be described as replicated availability. Both implementations use prefetch one for their consuming channels; the shared adapter also sets concurrency one. That is **per replica**, not a cluster-wide lock. [S1–S3, S8]

### 2.3 Existing failure classification

| Failure | Shared Order / Credit / Notification behaviour | Chat behaviour |
|---|---|---|
| Invalid JSON, unsupported/mismatched event type, invalid required fields | Permanent; immediate dead-letter decision | Permanent; confirmed transfer to DLQ |
| Credit business conflict or selected permanent DB constraint errors | Permanent; do not repeat an incompatible financial command | Not a Credit consumer |
| Notification event identity reused with different content | Permanent contract mismatch | No equivalent general event receipt/fingerprint mechanism |
| Recognised DB connection/pool/unavailability/serialization or wrapped network error | Infrastructure; delayed requeue regardless of application retry limit | Currently classified as transient; can exhaust the retry budget |
| Other handler exception | Transient; delayed requeue while `x-delivery-count < retryLimit`, then dead-letter | Transient; retry while `x-chat-retry-count < retryLimit`, then DLQ |

The shared classifier recognises specific Prisma, PostgreSQL and network codes, including causes of wrapped errors. It does **not** classify every database error as infrastructure. The service adapters decide which validation/domain exceptions are permanent. [S1, S9–S11]

For a newly delivered shared message with only transient failures, `retryLimit=5` means one initial attempt plus five redeliveries before dead-lettering. However, `x-delivery-count` also increases during infrastructure requeues. Infrastructure failures bypass the limit while they are classified as infrastructure; they do **not** maintain a separate durable budget for a later unknown transient failure. Do not describe the current implementation as independent per-category retry counters. [S1, S12]

### 2.4 Existing safeguards and remaining gaps

| Verified safeguard | Practical limit or gap |
|---|---|
| Shared consumers ACK after the handler succeeds; Chat ACKs after the handler or confirmed retry/DLQ transfer succeeds | A crash after commit but before ACK can redeliver. Consumer transactions must tolerate it. |
| Shared publisher and Chat forwarding publisher use confirms and mandatory returns | A confirm timeout is ambiguous; it is not proof that the broker rejected the message. Retrying may duplicate delivery. These wrappers are not the CDC sink. |
| Credit stores processed identity, fingerprint, economic effect and required outbox in one serializable transaction | Duplicate protection depends on preserving identity/content. Clearing dedup rows or changing event IDs bypasses it. |
| Order locks its row and applies a reservation result only while the order is `PENDING` | This is state-based protection, not a general event receipt table. Conflicting results require investigation. |
| Notification stores receipt/fingerprint, inbox rows and projection changes transactionally | A missed live WebSocket hint is recovered by REST history; replay of a duplicate does not resend the hint. |
| Chat protects accepted events with `courierSince` and uses set-once lifecycle marks | It has timestamp guards, not general event-ID deduplication/version ordering. Terminal events for a missing conversation can be acknowledged without creating one. |
| Main shared queues declare a DLX | Repository broker definitions contain no at-least-once dead-letter policy. A durable DLQ alone does not establish a safe transfer into it. |
| Outboxes, broker data and connector offsets have persistent mounts | PostgreSQL, RabbitMQ and the connectors are each pinned to the one data node; application autoscaling does not recover a lost data volume. |
| Existing suites cover several duplicates, malformed events and recovery paths | No general operator replay CLI or automatic DLQ alert worker was found. New evidence is still needed. |

Sources: [S1–S7, S12–S17]. Issue descriptions referring to a polling outbox worker or `retry_count` as its active retry mechanism are historical. **The inspected runtime uses CDC.** It does not mark outbox rows `DELIVERED`; counting `status=PENDING` is not a valid current publication-backlog metric.

## 3. Processing and retry contract

### 3.1 Keep bounded poison handling

Preserve current permanent/transient/infrastructure classification for the shared adapter. A malformed payload cannot become valid by waiting, so it goes to quarantine promptly. A recognised dependency outage should retain the message for recovery rather than turn every queued business event into a poison message.

For D4, retain existing delay values and topology unless a focused failing test demonstrates a needed change. Add explicit structured records for successful retry recovery and durable processing outcomes. Keep the current failure reason vocabulary small and stable.

Chat should gain the shared infrastructure classification in a separate, focused task, with tests showing recovery beyond its normal retry limit. Keep its existing confirmed forwarding topology during that change. Do not switch an existing classic queue to quorum by changing its declaration: incompatible declarations fail, and a queue migration needs its own plan.

**Finite storage still limits outage tolerance.** Delayed retry avoids a tight requeue loop, but a backlog can grow, replicas can all be waiting on the same unavailable DB, and PostgreSQL WAL can accumulate while CDC is stalled. Alert on those conditions. Use a documented admission/capacity decision before storage is exhausted; do not silently drop old financial messages or “recover” by purging queues. Backoff/jitter and separate per-category counters are optional follow-up work, not a prerequisite for the first demonstrable recovery path.

### 3.2 Protect the shared dead-letter hand-off

For RabbitMQ **3.13**, quorum queues default to at-most-once dead-lettering. The proposed policy enables `dead-letter-strategy=at-least-once` with `overflow=reject-publish`, retains each existing DLX/routing key, and verifies the required `stream_queue` feature flag. Apply only to the three named shared main queues, after an isolated test. Their dead-letter targets remain durable and messages must remain persistent. [R1]

This policy retains messages pending target confirmation, so blocked transfers consume capacity. Record queue/disk limits and alert before saturation. Do not roll back to at-most-once while unconfirmed dead letters remain: that change can discard them. This proposal adds transfer protection; it does not add broker replicas or survive destruction of the sole broker volume. [R1]

Implementation gates:

1. Export **redacted** effective queue types, DLX bindings and policies from the target environment; compare with source. Do not import the development definitions file over a running production broker.
2. Test the policy with a disposable source queue and an unavailable/unbound target, then restore the target and verify eventual arrival plus duplicate tolerance.
3. Verify behaviour on the deployed image/version and check queue resource usage. Do not apply a broad `.*` policy or an arbitrary low delivery limit that contradicts infrastructure-retry behaviour.
4. Roll out to the named queues without deleting/recreating them. Record the policy and verification evidence in the deployment change.

If this gate cannot be completed before D4, retain and disclose the current transfer risk. Do not claim a proven no-loss DLQ path. Chat already confirms its explicit transfer; preserve and test that ordering instead of applying a quorum policy to its classic queue.

### 3.3 ACK and publication ordering

| Operation | Required ordering | Failure treatment |
|---|---|---|
| Business consumption | Validate → transaction commits effect and dedup/state guard → ACK | Before commit: rollback. After commit/before ACK: redelivery, then guarded no-op. |
| Chat retry or DLQ forwarding | Publish persistent message → confirm and no mandatory return → ACK source | On return, nack, timeout or connection loss, do not ACK source. Close/recover the channel; duplicate arrival remains possible. |
| Operator DLQ replay | Validate approved item → publish to that consumer's recovery exchange → confirm/no return → ACK original DLQ delivery | Uncertain publication retains/requeues the original. Record an ambiguous outcome and stop the batch. |
| CDC publication | Existing connector transaction/offset and broker-confirm behaviour must be verified together | Retain offsets and WAL; do not erase connector state to force a resend. |

Publisher confirmation means the broker accepted a publication; consumer ACK means that consumer finished its work. Neither establishes end-to-end exactly-once business execution. Debezium 2.7 documents a RabbitMQ confirm timeout and persistent delivery default, but the team's tests must also verify bindings, restart behaviour and destination effects. A successful confirm alone does not prove that every intended consumer queue was bound. [R2, R3]

## 4. Inspection and targeted replay

### 4.1 Proposed interface and authorization

Add an operator CLI, run as a manually launched Kubernetes Job or from an approved maintenance connection. There is no public replay endpoint, browser button or automatic replay schedule in this scope.

The CLI has distinct **inspect**, **preview** and **execute** modes. Proposed command semantics—not existing commands—are:

| Mode | Behaviour |
|---|---|
| Inspect | Read queue metrics and redacted failure logs. No message body retrieval by default. |
| Preview | Examine at most 20 deliveries using manual acknowledgements; report identity, allowed route, payload hash and eligibility. Requeue every inspected delivery when the preview ends. |
| Execute | Require an explicit consumer, environment, reviewed preview manifest, incident/change reference and item hashes; transfer at most 20 selected items. Default to one item for the first run. |

RabbitMQ inspection by receiving/requeuing is not a transactionally invisible “peek”: redelivery metadata and queue order can change. Bound the scan, hold non-selected deliveries only until that small batch completes, then requeue them. Never repeatedly requeue one head item while searching indefinitely. Do not use auto-ACK or a queue purge to inspect messages.

Use a dedicated operator identity with read access to the selected DLQ and write access to the selected recovery exchange. Provision topology with deployment credentials, not with the replay identity. Keep broker management/API access private; obtain secrets through the existing secret mechanism and never pass them in logged command arguments. The Job's Kubernetes permissions should be limited to its coordination Lease and required configuration/secrets.

### 4.2 Recovery topology

Provision a durable **direct** exchange named `<main-queue>.recovery` for each enabled consumer. Bind only that consumer's existing main queue, once for each routing key already accepted by its parser. There is no wildcard binding and no binding to another service.

For example, `credit-service.events.recovery` binds `credit-service.events` for the five current Credit keys: `user.registered`, `order.reservation.requested`, `order.completed`, `order.cancelled`, `order.expired`. Order's recovery exchange accepts only `credit.reservation.succeeded` and `credit.reservation.failed`. Notification and Chat derive their allowlists from their existing consumer code. [S9–S11, S18]

Do **not** replay to `campus.events`: that repeats fan-out to services that may already have processed the event. Do not publish to a shared consumer's main queue through the default exchange without an adapter change: its delivered routing key becomes the queue name, while the parser expects the original event type. A dedicated recovery exchange preserves that key without weakening the parser.

```mermaid
sequenceDiagram
    participant O as Operator job
    participant D as Service DLQ
    participant R as Recovery exchange
    participant C as Normal consumer
    participant B as Service database
    O->>D: Receive item with auto-ACK disabled
    Note over O,D: Validate manifest, identity and original route
    O->>R: Same event ID and body, persistent, mandatory
    R-->>O: Broker confirm with no return
    O->>D: ACK original delivery
    R->>C: Route only to this consumer's main queue
    C->>B: Validate and commit guarded effect
    B-->>C: Commit or duplicate no-op
    Note over C,B: Consumer ACK follows successful handling
    Note over O,B: Business verification is separate from transfer confirmation
```

The exchange routes at publish time; the sequence separates the operator's confirmation/ACK boundary from the consumer's processing boundary. Consumer execution can overlap those operator steps.

### 4.3 Identity, routing and metadata rules

| Field | Replay rule |
|---|---|
| Body, `eventId`, timestamp, version, participants, amount, `correlationId` and causation fields | Preserve unchanged. Do not generate a fresh business event ID for a transport retry. |
| Original routing key | Match the consumer's current allowlist and validated body `eventType`. For shared DLQs, cross-check the relevant main-queue `x-death` routing history; for Chat, cross-check `x-chat-original-routing-key`. Reject ambiguous or inconsistent metadata. |
| Message ID/content type | Preserve existing values. If the transport message ID is absent, use validated `eventId` in diagnostics without rewriting the business body. |
| `x-death`, delivery counters, Chat retry headers | Archive original values in restricted audit evidence. Start the approved replay as a fresh transport attempt: omit broker-generated death/delivery headers and reset Chat retry count/not-before. Preserve the business identity and any required original-route header. |
| Recovery audit headers | Add a new `recoveryRunId`, operator/job reference and recovery timestamp. These identify the attempt, not a new business event. |
| Expiration | Never blindly forward an old per-message TTL. Keep its value in audit evidence; apply the reviewed replay policy explicitly. Business expiry remains enforced by the normal domain handler. |

A malformed item may have no usable event ID. Inspect it using a payload digest and delivery metadata; do not replay it by inventing fields. A corrected business event must originate through the owning service's authorised workflow and have an explicit relationship to the incident. Changing content while retaining an existing event ID violates Credit/Notification fingerprint contracts.

Counter reset is an **explicit, audited operator action after a fix**, not an unlimited automatic retry mechanism. A replay that fails again stops further batches and returns to investigation. The tool must refuse an already-seen failed recovery run without a fresh reviewed plan.

### 4.4 Crash safety, concurrency and eligibility

Use one active recovery Job per environment/consumer, coordinated by a Kubernetes Lease. Stop acquiring/forwarding items if the Lease cannot be renewed; close its consuming channel so unacknowledged deliveries return. This is an operational throttle, not an exactly-once lock: a crash or delayed shutdown after publication can still duplicate the item.

The main consumers stay running. Their database guards, not the Lease, protect against duplicate economic effects and concurrent replicas. Batch publication should be serial with a bounded confirm timeout; stop on ambiguous publication rather than continuing a large batch.

| Target | Required eligibility check and post-replay oracle |
|---|---|
| Credit | Compare event identity/fingerprint and current escrow/ledger. Preserve the transaction that commits marker, effect and outbox together. Verify one intended hold, settlement or refund; never both terminal outcomes. |
| Order reservation result | Confirm the authoritative Credit result and matching requester/amount. Use the ordinary row-locked `PENDING` transition. Verify resulting order version/status and exactly the intended Order outbox event. A conflicting result is investigated, not selected by replay order. |
| Notification | Verify producer/event identity and fingerprint, inbox row and projection outcome. Expect a duplicate no-op or valid stale suppression. Live WebSocket delivery is a separate concern. |
| Chat | Check current Order/conversation state and event order before replay. Timestamp guards do not establish general replay safety. Do not bulk replay lifecycle history for a missing or terminal conversation; a previously ignored terminal event followed by a replayed acceptance may leave an incorrect projection. Use an explicitly tested reconciliation path or leave the item quarantined. |

For the first D4 demonstration, enable execution for one proven Credit or Order scenario; add Notification only after its oracle passes. Chat can remain inspect-only until its recovery preconditions are tested. Report the supported subset accurately.

## 5. SAGA recovery: repair delivery without inventing business outcomes

The primary flow is already asynchronous:

| Observed state | First diagnosis | Safe recovery avenue |
|---|---|---|
| Order remains `PENDING` | Locate its reservation-request outbox, Order CDC progress, Credit queue, processed marker and result outbox; then Credit CDC and Order consumer | Restore the stalled dependency. If operator replay is needed, replay the original committed request or result at the failed consumer boundary, after reconciling whether Credit already committed. |
| Reservation succeeds after the order's expiry | Verify the actual committed Credit result and current Order state | Let the existing Order handler produce `EXPIRED` and `order.expired`; Credit's normal refund path performs compensation. Do not force `OPEN`. |
| Completed/cancelled/expired order has unresolved financial outcome | Compare the terminal Order event with Credit escrow, ledger, processed marker and receipt outbox | Restore delivery to Credit if unprocessed. If money already moved, repair receipt/read visibility; do not pay or refund twice. |
| Notification or Chat projection is unavailable | Core Order/Credit state may already be correct | Recover the projection separately; never reverse a successful financial SAGA because an optional projection failed. |
| Conflicting terminal financial commands or mismatched identity | Determine the authoritative business history | Keep the conflict quarantined. Require domain review; automatic replay cannot choose the correct economic outcome. |

The expiry sweeper selects `OPEN` orders, not every `PENDING` order. A timer or alert alone cannot prove that Credit failed to reserve money. There is no general pending-SAGA reconciler in this scope. [S13, S19]

Operators must not directly edit wallet balances/order status, delete processed-event markers, delete CDC offsets/replication slots, or fabricate compensation events. A timeout means the outcome may be unknown. Read durable state first. Missing reservation prerequisites must be recovered before a terminal event that relies on them.

Automatic recovery and operator-assisted recovery are separate acceptance results. Replaying a message manually does not turn a failed automatic-recovery test into a pass. These boundaries extend the existing [Graceful Degradation and Data Durability](Graceful-Degradation-and-Data-Durability-Design) runbook.

## 6. Detection, logging and alerts

Integrate with the companion [central logging/monitoring design](Centralised-Logging-Health-Monitoring-and-Alerts-Design). Use CloudWatch namespace **`FriendOnCampus`** and only bounded dimensions such as `Environment`, `Service` and `Queue`. `eventId`, `orderId`, `recoveryRunId`, payload hashes and operator references belong in restricted structured logs, never metric dimensions.

Normalised proposed log events are `message_failure`, `message_recovered`, `recovery_preview`, `recovery_transfer` and `recovery_verified`. Retain compatibility with existing `rabbitmq_consumer_failure` and Chat log shapes in the collector until producers converge. Include category, bounded reason code, action, service, queue, event type and attempt metadata. Store raw message bodies, emails, chat text, JWTs and credentials in neither public evidence nor routine logs.

| Signal | Initial proposed trigger | Response |
|---|---|---|
| DLQ `QueueReady + QueueUnacked` | Non-empty for 2 of 3 one-minute samples | Warning and incident/runbook link; inspect category and affected workflow. No automatic replay. |
| Consumer failure logs | Sustained infrastructure failures over five minutes; correlate with queue/readiness alarms | Check DB/broker availability, readiness and recent deployment. Escalate Order/Credit impact. |
| Queue ready/unacknowledged counts and consumers | Backlog grows while consumer count is zero, or a consumer remains stuck | Restore consumer/dependency; distinguish delayed retry from success ACK. |
| `OldestPendingOrderAgeSeconds` | Over 120 seconds for 3 of 3 one-minute samples | Reconcile initial reservation state; threshold is an alert, not automatic refund/cancellation authority. Terminal financial-progress monitoring is a separate extension. |
| CDC progress, retained WAL and broker/data disk | Stalled progress with business work outstanding, or documented free-space threshold crossed | Restore the connector or dependency before storage is exhausted; do not purge evidence. |
| Recovery transfer failures / ambiguous confirms | Any event | Stop the current batch and investigate before resuming. |

Thresholds are starting values for a demonstration environment, not established SLOs. The implementation must record metric sampling, alarm delay and actual delivery of a test alert. Queue metrics alone do not provide precise per-message age; do not label producer timestamp or oldest business-state age as an exact RabbitMQ queue-age metric.

The monitoring system can detect an outage only if its own collection path works. A single data-node failure can remove broker/DB-derived signals together; external node/ALB checks and missing-telemetry alerts belong in the companion monitoring design.

## 7. Verification and evidence

### 7.1 Reuse existing tests

| Existing source | What the source already exercises | What it does not establish by inspection alone |
|---|---|---|
| Credit messaging integration [S12] | Duplicate/conflicting events, competing consumers, delayed infrastructure recovery, bounded transient retries, malformed messages, crash after commit before ACK | That the suite passes on this SHA or the deployed AWS environment; new replay tool behaviour |
| Order reservation messaging [S20] | Reservation/rejection, late success/expiry compensation, duplicate results and recovery; real Credit-result CDC | Full production path for the request leg: this harness manually relays Order outbox rows |
| Notification messaging [S16] | Duplicate suppression, malformed event, shared quorum retry and native dead-letter headers | Alert delivery, operator replay, or recovery across every replica/live socket |
| Chat messaging [S17] | Lifecycle projection, duplicate acceptance, malformed message and unknown terminal event | General historical replay safety, outage classification beyond its retry budget |
| CDC UAT [S21] | End-to-end registration/reservation/refund path through CDC | All failure windows, missing topology, or newly proposed recovery controls |

### 7.2 Acceptance matrix

All entries below are **planned; not run for this document**. Use isolated test databases, queues and fixtures. Fault injection must not target the live student deployment or unrelated records.

| ID | Controlled failure | Required result and evidence |
|---|---|---|
| AR-01 | Invalid JSON followed by a valid event | Poison item reaches the intended DLQ; valid item completes. Record classification, original queue/route and durable destination effect. |
| AR-02 | Repeated unknown handler failure beyond the configured budget | Expected bounded attempts and delay; one logical dead-letter outcome, no business mutation. Do not infer success from an empty main queue alone. |
| AR-03 | Recognised infrastructure failure longer than the transient budget, then restoration | No premature shared-consumer DLQ; eventual one effect. Label injected exception versus an actual stopped DB accurately. Cover Chat separately if classification is changed. |
| AR-04 | Kill Credit after transaction commit but before ACK | Real broker redelivery; unchanged event identity; exactly one ledger effect, one processed marker and required outbox rows. |
| AR-05 | Replay one corrected-dependency case from a DLQ | Only the chosen consumer queue receives it; original body/identity/type preserved; confirmed transfer then source ACK; final domain oracle passes. |
| AR-06 | Remove the recovery binding or interrupt confirmation | Mandatory return/timeout stops the batch; original DLQ item remains or is redelivered. No “recovered” result is recorded. |
| AR-07 | Kill replay worker after publish confirm but before DLQ ACK | A duplicate can be forwarded after restart; consumer still produces one effect. Audit distinguishes transfer uncertainty from verified business completion. |
| AR-08 | Two recovery jobs and multiple normal consumer replicas | Only one job holds the per-consumer Lease; lost Lease stops new work. Deliberate duplicate delivery still satisfies DB invariants. |
| AR-09 | Quorum source cannot deliver to DLQ under proposed policy | Source retains the pending dead letter; restoring target eventually delivers it. Record effective policy/version, counts and possible duplicate handling. |
| AR-10 | Prolonged reservation/result interruption through real Order and Credit CDC | Restore retained offsets/WAL and dependencies; observe correct `OPEN` or late `EXPIRED` plus refund. Manual replay is reported separately. |
| AR-11 | Seed a synthetic DLQ item and then resolve it | Dashboard reflects the item; alarm reaches configured receiver; recovery/clear behaviour is captured with timestamps. |
| AR-12 | Chat acceptance/terminal history is incomplete or reordered | Preview refuses unsafe bulk replay, or an explicitly tested domain reconciliation produces the correct participants and terminal state. Never silently claim generic safety. |

D4 minimum: rerun AR-01–04 using existing fixtures, demonstrate AR-05–07 for one financial path, and capture AR-11 with the monitoring work. AR-09 is required before claiming the new safe DLX policy; AR-08 is required before enabling concurrent recovery jobs. Keep execution disabled for unsupported cases rather than rushing untested recovery controls into production.

Evidence for each run should include:

- Commit SHA, image/version/config identities, environment, synthetic fixture manifest and effective retry/policy settings.
- Injection and restoration timestamps, last observed state on timeout, bounded test deadlines, logs and exit status.
- Before/after order status/version, escrow state, ledger totals, dedup markers and relevant outbox/notification records, with personal data redacted.
- Queue/consumer/policy snapshots and recovery manifest with item hashes, run/operator reference and confirm/ACK outcomes.
- Dashboard and alert-delivery evidence, plus a short statement of what remained unverified.

Reuse the existing recovery suite's bounded polling and isolated fixtures. Use its agreed recovery deadlines in the manifest; do not silently extend them after a failure. A screenshot of an empty DLQ is not sufficient evidence of correct recovery.

## 8. Implementation sequence and D4 cut line

Before implementation, the coding agent must **create or update GitHub tasks/issues first**, link them to #134 and the related testing/monitoring work, and record acceptance criteria. Reuse existing matching issues rather than duplicating them. Then implement small reviewed changes; this design publication itself does not claim those tasks have been created or completed.

| Priority / window | Task and likely location | Completion gate |
|---|---|---|
| P0 · 8 Nov | Reconcile #134 with actual CDC and two consumer implementations; record effective broker topology and supported first replay scenario | Source/deployment inventory, scoped GitHub tasks, reproducible baseline test output |
| P0 · 8–9 Nov | Add normalised failure/recovery metadata and DLQ monitoring integration; preserve current consumer behaviour | AR-01–04 and synthetic alarm AR-11; no payload leakage |
| P0 · 9 Nov | Implement bounded preview and one-consumer replay Job/CLI; recovery exchanges/bindings and least-privilege credentials | AR-05–07; exact original identity, route and correct business effect |
| P0 · 9–10 Nov | Validate transfer safety and concurrency controls; deploy only proven subset | AR-09 before policy rollout; AR-08 before concurrent job use; document all withheld features |
| P1 · only if capacity remains | Chat infrastructure classification and its recovery eligibility tests | Dedicated outage/reorder tests; do not combine a queue migration with this work |
| 10 Nov · freeze | Capture concise demo/evidence, runbooks and limitations; fix only defects blocking the chosen acceptance path | Reviewer can reproduce the evidence from saved manifest/commands |
| 11 Nov · before 10:00 SGT | Submit the tested subset with truthful status | No dependence on later sprint dates or unrun future tests |

Suggested implementation locations are `packages/messaging/src/index.ts`, the existing consumer adapters, `docker/rabbitmq/definitions.json` **topology/policy sections only**, matching K3s configuration, a new operator script under `scripts/`, and the existing messaging integration tests. Keep documentation and evidence links beside #134. Do not introduce a replacement broker, new public admin API or general event platform for this deliverable.

If time is insufficient, the honest fallback is existing retry tests plus working detection, a reviewed manual runbook and an explicitly limited replay demonstration. Do not enable blanket replay, remove retry limits or claim financial recovery solely from transport metrics.

## Appendix A. Improvements after the demonstrated D4 scope

- Durable per-category attempt accounting and bounded exponential backoff/jitter, if measured retry behaviour warrants them.
- Chat event receipts/version-aware projection and a domain-supported reconciliation workflow; this requires contract/data review.
- A richer recovery ledger/UI, approvals for larger batches and retention policy for quarantined payloads.
- Automated SAGA reconciliation that uses authoritative state and idempotent commands; no timeout-only refunds.
- Measured queue/storage admission limits and outbox cleanup tied to safe CDC progress, not unused status columns.
- Broker/PostgreSQL high availability, independent recovery storage and restore drills. These are deployment projects, not consequences of adding more service replicas.
- End-to-end tracing across HTTP, outbox, CDC and AMQP after basic structured correlation and dashboards are working.

## Appendix B. Source map

All repository links below are pinned to the inspected baseline. They establish source behaviour, not the live AWS state or test execution results.

| Ref | Source |
|---|---|
| S1 | [Shared messaging adapter](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/packages/messaging/src/index.ts) |
| S2 | [Chat messaging adapter](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/services/chat-service/src/messaging/rabbitmq.ts) |
| S3 | [Broker topology definitions](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/docker/rabbitmq/definitions.json) |
| S4 | [Order CDC configuration](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/docker/debezium/application.properties) |
| S5 | [Credit CDC configuration](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/docker/debezium/credit.properties) |
| S6 | [User CDC configuration](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/docker/debezium/user.properties) |
| S7 | [Current stateful K3s workloads](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/infra/k8s/03-stateful-data.yaml) |
| S8 | [Order config](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/services/order-service/src/config.ts), [Credit config](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/services/credit-service/src/config.ts), [Notification config](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/services/notification-service/src/config.ts), [Chat config](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/services/chat-service/src/config.ts) |
| S9 | [Order result consumer](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/services/order-service/src/messaging/reservation.consumer.ts) |
| S10 | [Credit consumer](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/services/credit-service/src/credits/consumer.ts), [event validation](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/services/credit-service/src/credits/events.ts) |
| S11 | [Notification events](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/services/notification-service/src/notifications/events.ts) |
| S12 | [Credit messaging integration tests](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/services/credit-service/tests/messaging.integration.test.ts) |
| S13 | [Order repository / reservation transitions](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/services/order-service/src/repositories/order.repository.ts) |
| S14 | [Credit transactional store](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/services/credit-service/src/credits/store.ts), [business processing](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/services/credit-service/src/credits/service.ts) |
| S15 | [Notification transactional store](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/services/notification-service/src/notifications/store.ts) |
| S16 | [Notification messaging tests](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/services/notification-service/test/messaging.integration.test.ts) |
| S17 | [Chat messaging tests](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/services/chat-service/test/messaging.integration.test.ts) |
| S18 | [Chat event projection](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/services/chat-service/src/conversations/events.ts), [conversation store](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/services/chat-service/src/conversations/store.ts) |
| S19 | [Order expiry scheduling](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/services/order-service/src/orders/expiry.sweeper.ts) |
| S20 | [Order SAGA messaging tests](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/services/order-service/test/reservation.messaging.test.ts) |
| S21 | [CDC UAT driver](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/scripts/uat/uat-cdc.mjs) |

External behaviour references, consulted 8 November 2026:

- **R1:** [RabbitMQ 3.13 quorum queues: dead-lettering guarantees and activation](https://www.rabbitmq.com/docs/3.13/quorum-queues#dead-lettering).
- **R2:** [RabbitMQ consumer acknowledgements and publisher confirms](https://www.rabbitmq.com/docs/confirms).
- **R3:** [Debezium Server 2.7 RabbitMQ sink properties](https://debezium.io/documentation/reference/2.7/operations/debezium-server.html).
- **R4:** [RabbitMQ 3.13 dead-letter routing and metadata](https://www.rabbitmq.com/docs/3.13/dlx).

**Verification limitation:** No live AWS/K3s inspection, broker policy change, failure injection, test execution, alert delivery or message replay was performed to prepare this document. Those actions require their own implementation evidence; the presence of this page does not satisfy their acceptance criteria.
