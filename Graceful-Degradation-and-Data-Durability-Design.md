<!--
AI Assistance Disclosure:
Tool: Codex (model: GPT-6), date: 2026-11-01
Scope: Issue #51 design and verification proposal grounded in repository code, issue criteria and existing wiki plans. No application changes or new outage-test results are claimed.
Author review: <to be completed by Reallyeasy1>
-->

# Graceful Degradation and Data Durability — N4 Design

> **Status: proposed implementation and verification plan.** Publishing this page does not mean N4 passes.
>
> **Requirement:** [issue #51][issue51] — N4.1, N4.1.1, N4.2 and N4.2.1.  
> **Inspected baseline:** [main at 8ef8dcb][baseline], 1 November 2026, Singapore time.  
> **Intended owners in the issue:** `Reallyeasy1` and `ngkhengyang`.  
> **Submission deadline recorded in the issue:** **11 November 2026, 10:00 SGT**, before the 13 November sprint end.

**Reading guide:** [Contract](#2-the-contract-we-must-prove) · [Dependencies](#3-which-failures-affect-which-features) · [Implementation](#5-proposed-d4-changes) · [Durability](#6-durability-and-recovery-rules) · [Tests](#8-acceptance-test-matrix) · [Delivery plan](#10-bounded-d4-delivery-plan) · [Open questions](#11-source-conflicts-and-review-points).

## 1. Design in plain language

Students must still be able to post, find and accept errands when alerts or chat are temporarily unavailable. An alert is a convenience; the Order database decides whether an errand exists and who accepted it.

If a critical component fails, the application must show an honest unavailable or pending state. It must not invent success, spend credits twice, or lose work that the database already committed. After recovery, stored orders and financial records must remain correct, and delayed events must be processed safely.

**D4 approach:** strengthen the existing PostgreSQL transactions, outboxes, RabbitMQ consumers, browser recovery and deployment configuration. Reuse [issue #64's concurrency/recovery harness][suite64]. Do not introduce a new orchestrator, database platform, cache or messaging system to satisfy this issue.

## 2. The contract we must prove

| Criterion | Required behavior | Evidence |
|---|---|---|
| **N4.1** | A partial outage affects the features that depend on it; unrelated features remain usable. | Failure matrix, visible degraded states and restoration tests. |
| **N4.1.1** | During a non-critical-service outage, all eligible create, view and accept operations in the declared workload succeed. | Gateway/API and browser results with Notification stopped, Chat stopped, and both stopped. |
| **N4.2** | Restarts preserve committed state and allow safe processing to resume. | Before/after database snapshots, restart identity and event recovery observations. |
| **N4.2.1** | No committed order transition or ledger transaction disappears or regresses after a service or database restart. | Exact run-scoped record/value comparisons, version checks and financial reconciliation. |

### 2.1 Define the measurement boundary

**“100% operational availability”** means zero failed eligible core operations during each declared optional-service fault test. Report the numerator, denominator, fault duration and operation mix. A finite test is acceptance evidence, not proof of perpetual production uptime.

For these tests, use valid authenticated students, an active supplier, sufficient credits, unexpired errands and a healthy critical path. Run authorization, insufficient-credit and competing-claim rejections separately; expected business rejections are not availability failures. Never silently remove timeouts or infrastructure errors from the denominator.

**Creating an errand has two checkpoints:**

1. `202 Accepted` means the Order transaction committed a `PENDING` order and reservation-request outbox record.
2. `OPEN` means the Credit reservation succeeded and Order processed its result. Only then is the errand claimable.

With only Notification/Chat unavailable and the critical path healthy, the test must reach **both checkpoints**. Counting a permanently stuck `PENDING` order as successful creation would under-test N4.1.1.

**“Zero data loss”** applies here to committed records across process/container restarts and PostgreSQL restart/crash recovery **with the original persistent storage intact**. Disk destruction, volume deletion and availability-zone loss need backup/replication objectives; they are not silently covered by this restart guarantee.

## 3. Which failures affect which features?

This is the existing logical flow, not a claim that every recovery path has passed testing.

```mermaid
flowchart TD
    U["Student app"] --> G["Gateway"]
    G --> O["Order Service"]
    O --> S["Supplier validation on create"]
    O --> D[("Order DB and outbox")]
    D -. "Order CDC" .-> Q["RabbitMQ"]
    Q --> C["Credit Service"]
    C --> E[("Credit DB and outbox")]
    Q -. "Independent consumers" .-> N["Notification"]
    Q -. "Independent consumer" .-> H["Chat"]
    classDef core fill:#e8f0fe,stroke:#3568b0,color:#142c4c
    classDef data fill:#e7f4ed,stroke:#39815b,color:#163e29
    classDef optional fill:#fff3dc,stroke:#ad7a22,color:#5c3b0c
    class U,G,O,S,Q,C core
    class D,E data
    class N,H optional
```

Solid edges show requests, database work or broker consumption. Dashed edges show CDC publication or optional consumers. The Credit result returning to Order is expanded in section 6.1. User authentication, the User registration/grant flow, optional-service databases and browser sockets are omitted to keep this diagram focused. Notification and Chat are not synchronous steps in Order create/view/accept.

| Failed component | Core behavior to preserve or report | Recovery expectation |
|---|---|---|
| Notification process or its endpoint | Create, view and accept continue. Alerts show unavailable/stale state without blocking navigation. | Reconcile durable inbox state; do not depend on replaying a missed socket frame. |
| Chat process or its endpoint | Core errands continue. Existing chat history may remain visible; Send is disabled when disconnected. | Reconnect and fetch missing history before claiming it is current. |
| Notification and Chat together | Same core guarantee; verify cold startup as well as already-running clients. | Restore each independently. |
| Supplier | Viewing/accepting existing eligible errands use Order state. Creation cannot validate a supplier and should fail clearly; current server timeout is 4 seconds. | Refresh suppliers and retry intentionally after restoration. |
| Credit or Credit CDC | New publication can remain `PENDING`; never make it `OPEN` without a confirmed hold. Existing accepted/open orders may still be readable/actionable while Order and its dependencies are healthy. | Resume saga processing and verify escrow/receipts; terminal Order state alone does not prove settlement. |
| RabbitMQ or Order result consumer | **Currently can take Order/Credit HTTP down:** both start after consumer readiness and exit on fatal consumer failure. No uninterrupted-core-availability claim for this fault. | Restore broker, restart exited services if necessary, resume CDC and reconcile durable effects. |
| Order process or Order database | Reads/writes may fail; cached rows are not authority to accept an errand. | Restore service/storage, re-read authoritative state and resolve ambiguous responses. |
| User | Fresh login, session restoration and token refresh can fail. Existing offline-verifiable access tokens do not guarantee a whole browser session remains usable. | Retain authentication/authorization rules; never bypass token checks. |
| Shared PostgreSQL process or data node | Multiple service databases can be unavailable together. This is a shared critical failure, not an isolated Notification outage. | Preserve mounts, recover the database, then consumers/CDC and business state. |

Optional means **optional to these three core operations**, not unimportant to the product. Queue growth from a long optional outage can eventually consume shared broker resources; monitor it and bound the drill.

## 4. What already exists, and what remains

| Area | Verified source behavior at the baseline | Remaining work for #51 |
|---|---|---|
| Order atomicity | Creation commits order + reservation outbox together. Acceptance conditionally changes status/version and writes its event in the same transaction. | Restart/crash evidence using real persistence, not only mocked repositories. |
| Credit atomicity | Serializable transactions, persistent event fingerprint checks, escrow uniqueness and financial changes/receipts committed together. | Cover reserve, settle and refund crash boundaries; compare exact records after DB restart. |
| Message handling | Shared consumer ACKs after awaited handler completion. Duplicate financial effects are guarded in the database. | Verify real Order **and** Credit CDC recovery; do not infer Debezium publishing guarantees from the application's separate publisher helper. |
| Browser independence | Notification/Chat hooks do not gate core actions. Feed polls Order every 15 seconds. Pending creation polls Order directly and survives reload via session storage. | Prove outage journeys; keep visible Tasks/details current independently of alert delivery. |
| Existing timeouts | Auth refresh: 8 seconds. Create POST: 15 seconds. Pending-status request: 10 seconds. Notification reads: 15 seconds. | Bound remaining Order, Supplier, Credit and chat-history requests; preserve ambiguous-write semantics. |
| Gateway | Dynamic DNS, 3-second connect timeout and Chat health routes are already present. The image entrypoint adapts DNS configuration to its environment. | Test the deployed image/configuration; do not reimplement closed #169/#173 work. |
| Startup/probes | Compose gateway waits for **all** services, including Notification/Chat. K3s uses `/ready` as liveness for several services and `/health` as Order/Credit readiness. | Remove optional startup gating and align probe meanings. |
| Storage | Compose has named PostgreSQL/RabbitMQ/CDC volumes. K3s data workloads share a retained, node-pinned hostPath PVC backed by the intended EBS mount. | Verify the actual mount, runtime durability settings and restart retention; configuration files alone are not runtime evidence. |
| Test coverage | Credit has a real commit-before-ACK child crash test; Order saga tests use real persistence but manually publish the Order outbox. Chat restart UAT is opt-in. | Add the cross-service outage and database-restart cases below; skipped tests do not satisfy N4. |

**Known evidence limitation:** main's browser UAT records failed steps without a failing exit status. [Open PR #222][pr222] fixes that and test fixtures; it is not part of the inspected main snapshot. Its normal-flow results do not establish N4 outage/restart coverage.

## 5. Proposed D4 changes

### 5.1 Keep optional failures local

- Remove Notification/Chat health dependencies from the Compose gateway startup path. Start the core slice without either optional service, then add them later.
- Keep existing per-feature hooks and error handling. Do not wrap core-page loading in a combined promise that requires alert/chat success.
- Extend direct Order reconciliation to visible Tasks/details, using a single bounded poll per view, focus refresh and cleanup on navigation. Reuse existing loaders; avoid a new polling framework.
- Retain last-known real data with a stale indicator and last-successful-refresh time. Do not replace unavailable server data with invented demo records.
- Let server validation decide whether an action is still valid; a cached `OPEN` card is not permission to accept.
- Add bounded request deadlines to currently unbounded calls. Proposed default: **10 seconds for ordinary reads/actions**, preserving the explicit existing create/auth policies. This is a proposed client control, not a new service-level latency requirement.
- Retry safe reads with bounded backoff and jitter. **Do not automatically replay a create POST or an ambiguous financial/lifecycle write.** First reconcile the known order; preserve the existing “unconfirmed—check Tasks” creation behavior.

| User-visible state | Suggested wording/behavior |
|---|---|
| Alerts unavailable | “Alerts are temporarily unavailable. You can still use errands.” |
| Cached errands after failed refresh | “Showing last updated errands. Refresh to check availability.” |
| Credit reservation unresolved | “Your errand is waiting for confirmation.” Show its known ID and current state. |
| Write response lost | “We couldn't confirm the result. Check this errand before trying again.” |
| Order completed; no Credit receipt yet | Confirm delivery separately from credit settlement. Do not promise money has arrived. |

### 5.2 Use probes for the right purpose

| Probe | Meaning | Proposed configuration |
|---|---|---|
| `/health` | The process can serve its liveness response. | Application liveness; do not require Notification, Chat or a healthy shared database to keep an unrelated process alive. |
| `/ready` | This service's declared request/consumer dependencies are available. | Application readiness; keep Order/Credit's current DB + consumer contract unless separately redesigned. |
| Startup probe, where needed | Allow initialization/migrations without premature liveness restarts. | Bound it using measured startup time; do not use it to hide permanent failure. |
| Gateway health | Gateway can route/serve its own endpoint. | Do not turn one optional upstream failure into whole-gateway failure. Probe upstreams separately. |

Align K3s application liveness with `/health` and readiness with `/ready`. Verify actual statuses during the drill; a route returning 200 does not prove consumers or CDC are progressing. Keep “available for requests” separate from “async work is caught up.” See [Kubernetes probe semantics][k8sprobes].

For D4, preserve the existing broker-dependent Order/Credit startup behavior and document its recovery sequence. Decoupling their HTTP and consumer lifecycles is an appendix enhancement, not a prerequisite for isolated Notification failure tolerance.

## 6. Durability and recovery rules

### 6.1 Keep the database commit as the truth boundary

```mermaid
sequenceDiagram
    participant B as Browser
    participant O as Order
    participant D as Order DB
    participant Q as CDC and RabbitMQ
    participant C as Credit and its DB
    B->>O: Create errand
    O->>D: Commit PENDING plus request outbox
    D-->>O: Commit confirmed
    O-->>B: 202 with order ID
    D-->>Q: Committed outbox through Order CDC
    Q->>C: Reservation request
    C->>C: Commit hold, ledger, dedupe and result outbox
    C-->>Q: Result through Credit CDC
    Q->>O: Reservation result
    O->>D: Commit OPEN plus order.created
    B->>O: Poll known order
    O-->>B: Authoritative OPEN
    Note over B,C: Notification availability is not part of confirmation
```

| Crash window | Correct outcome after restart |
|---|---|
| Before transaction commit | No partial order/hold/ledger/outbox effect from that attempt. |
| After commit, before HTTP reply | The committed state exists; caller's outcome is unknown until reconciled. Lost reply does not undo the commit. |
| After commit, before consumer ACK | Redelivery may occur. Persistent identity/fingerprint checks prevent another financial effect. |
| After source commit, before CDC publication | Source row and publication position must remain recoverable. Verify actual delivery after restart. |
| After Order completion, before Credit settlement | Completed errand remains completed; Credit is pending. Only Credit's committed result establishes settlement/refund. |

Publisher confirms and consumer acknowledgements cover different hand-offs; neither provides end-to-end exactly-once processing. [RabbitMQ's reliability guidance][rabbitreliability] explains why recovery can redeliver messages. Preserve event identities and transactional deduplication.

### 6.2 Preserve actual storage

Before accepting restart evidence, record:

- PostgreSQL runtime values for `fsync`, `synchronous_commit` and `full_page_writes`; require the durable settings for this test. Verify source tables are ordinary logged tables. `wal_level=logical` supports CDC but is not by itself a durability guarantee.
- The volume/PVC identity and actual filesystem backing PostgreSQL, RabbitMQ and each CDC offset directory, before and after restart.
- PostgreSQL migration version, connector version/config identity, replication slot/publication names and queue bindings.
- That recovery uses the original volumes and offsets. Never use `docker compose down -v`, reset a database, delete a PVC or rerun destructive initialization between the before/after snapshots.

PostgreSQL's WAL/durable-commit settings are described in the [PostgreSQL 16 documentation][pgwal]. The proposed guarantee assumes persistent storage continues to honor writes.

**AWS/K3s deployment gate:** the current PVC uses `hostPath: /var/foc-data` with `DirectoryOrCreate` and data-node affinity. Terraform intends to attach/mount an EBS volume there, but a directory existing does not prove that the correct EBS filesystem is mounted. Require a mount/device-identity check before starting stateful workloads; stop with a clear failure if it is absent. Bootstrap must never format an existing data volume merely because a filesystem probe fails or reports an unexpected type. Preserve connector subdirectories as well as database files.

A retained PVC or a quorum queue on one broker does not create multi-node high availability. The configured data node remains a shared failure point; restarting it may interrupt the service while retaining data.

### 6.3 Reconcile a stuck reservation safely

[Issue #207][issue207] describes a candidate broker-recovery failure. Reproduce it before claiming its cause or fix.

Current code has two important constraints:

1. The expiry sweeper selects **OPEN** orders, not `PENDING`. A pending order can remain unresolved if its result never arrives. A late successful result can subsequently produce `EXPIRED`.
2. Credit treats a previously processed request event as a no-op. Republishing that same request does **not** regenerate a missing result.

Proposed D4 recovery procedure:

```mermaid
flowchart TD
    P["PENDING exceeds test recovery bound"] --> I["Inspect request, Credit result and CDC progress"]
    I --> R{"Durable Credit result exists?"}
    R -- No --> F["Restore request delivery or investigate DLQ"]
    R -- Yes --> C["Trace result publication and consumer handling"]
    C --> A{"Automatic delivery recovers?"}
    A -- Yes --> V["Verify Order, escrow and ledger together"]
    A -- No --> M["Diagnose defect; explicit audited replay if needed"]
    M --> V
    F --> V
    classDef normal fill:#e8f0fe,stroke:#3568b0,color:#142c4c
    classDef check fill:#fff3dc,stroke:#ad7a22,color:#5c3b0c
    classDef result fill:#e7f4ed,stroke:#39815b,color:#163e29
    class P,I,C,F normal
    class R,A,M check
    class V result
```

If a recovery tool is needed, replay the **original committed Credit result** with its unchanged event ID, payload, routing key and correlation data through the authorized publisher path. Inspect current Order and escrow state first, record operator/run identity, and rely on the normal validation/idempotency guards. Do not edit wallet balances, force an order to `OPEN`, clear processed-event rows, or delete connector offsets to make a test pass.

Report operator-assisted replay separately. It is useful incident recovery, but it does **not** turn a failed automatic-recovery test into a pass. Fix and rerun the failing path. If time runs out, retain the failure and leave the affected criterion open.

## 7. Correctness oracle: what to compare

Take run-scoped snapshots from actual PostgreSQL using a separate observer connection. Use synthetic users and explicit fixture IDs; global table counts are not a reliable oracle.

| Invariant | Assertion |
|---|---|
| Committed orders retained | Every checkpointed order ID and immutable field remains present. For fixtures allowed to progress, observed version is at least the checkpoint version; preserve checkpointed event/outbox identities separately. |
| Valid state progression | No lower version or replay-driven rollback. Follow allowed transitions; `ACCEPTED → OPEN` during unassignment is legitimate when its version increases. |
| Quiescent equality | For a fixture with no legitimate ongoing work, normalized pre/post rows are identical. Use future expiry times and finish pending work before taking this snapshot. |
| Ledger retained | Every committed ledger row ID and its user/order/type/amount/reference fields survive unchanged. |
| No repeated effects | A redelivered logical operation creates no second hold, transfer, refund, welcome grant or receipt. |
| Financial conservation | Reconcile each run-scoped wallet, escrow and ledger with #64's accounting rules, including RESERVED, SETTLED and REFUNDED amounts and known grants. Do not compare available balances alone while holds exist. |
| Transaction rollback | The before-commit crash leaves the pre-attempt balances, escrow, ledger, dedupe and outbox state intact. |
| Event completion | Expected result/receipt exists and reaches its consumer; no unexplained fixture events remain dead-lettered. |
| Security preserved | Authentication, requester ownership, courier eligibility and payload validation remain enforced throughout outage/recovery. |

For crash tests with in-flight work, capture a deterministic commit/no-commit barrier rather than sleeping and guessing. Persist an external checkpoint manifest after observing the database commit, then crash the target. A second Prisma client reading the same running database is useful, but it is not a database-restart test.

## 8. Acceptance test matrix

The following cases are **proposed**, not executed results. Reuse #64's isolated Compose project, fixture manifest, assertion helpers and evidence format. Run faults sequentially; do not test against arbitrary production URLs.

| ID | Fault and setup | Pass condition |
|---|---|---|
| **N4-O1** | Stop Notification after the stack is healthy. Run new and already-open browser sessions. | Create reaches `OPEN`, another student views it and accepts it; core controls work while alerts show degradation. |
| **N4-O2** | Repeat with Chat stopped, then with both optional services stopped. | Same core success; no blocking chat startup and no false send success. |
| **N4-O3** | Cold-start the core/gateway/frontend slice while optional services are absent. | App can load, authenticate and complete the core journey without starting either optional service. |
| **N4-O4** | Delay/hang Notification/Chat requests rather than immediately refusing connections. | Feature errors are bounded; core pages/actions remain usable. Confirm no global loading gate or unbounded retry storm. |
| **N4-O5** | Restore optional services with events accumulated during the outage. | Inbox/history catch up, visible entries are not duplicated, and Tasks/details refresh from Order independently. |
| **N4-D1** | Gracefully restart Order and Credit individually after committed fixtures in representative lifecycle states. | Exact retained records and financial invariants; no new effects caused solely by restart. |
| **N4-D2** | Abruptly kill the relevant service process after a proven commit and before its reply/ACK. | Reconcile lost replies; actual redelivery produces one effect. Extend #64 R1/R2 across reservation, settlement and refund. |
| **N4-D3** | Graceful PostgreSQL restart, then a separate abrupt PostgreSQL process kill/restart with the same volume. | All externally checkpointed committed Order and Credit records survive; WAL recovery completes; no state/version/ledger loss. |
| **N4-D4** | Kill before a transaction commits using the controlled #64 R5 barrier. | No partial effect; replay in a new process produces one complete result. |
| **N4-R1** | Credit unavailable while an Order reservation request is durably queued; later restore Credit. | Pending status stays honest, one hold/result appears, and the order converges correctly. |
| **N4-R2** | Actual broker interruption with both production CDC connectors, following #64 R4 and the #207 reproduction sequence. | Restart exited services, retain volumes/offsets, observe delivery and one financial effect. No manual Order outbox relay substituted for CDC. |
| **N4-C1** | Repeat the core isolation and committed-data restart drill through the real AWS ingress on the chosen deployment. | Evidence identifies deployed image digests, storage and ingress. Local Compose success is not presented as cloud proof. |

D3 must include both a gracefully stopped PostgreSQL server and actual crash recovery. A pre-test PostgreSQL restart merely enabling logical WAL in CI, or injected database exceptions, does not satisfy it.

### 8.1 Proposed test bounds

Record these as configurable harness parameters, then validate them on the first run:

- For each optional-service fault configuration, keep the fault active for **at least 180 seconds** and execute **30 complete create → view → accept workflows**, with explicit per-operation totals. Use pre-funded isolated accounts and unexpired orders; avoid incidental business rejections.
- API calls have a **10-second harness deadline**. A request timeout fails availability; client retries cannot erase the original failed attempt.
- Allow **up to 300 seconds for a cold test stack**; the repository already records slow RabbitMQ cold boots. Record dependency readiness separately from scenario execution.
- After critical dependencies are restored and services are restarted, allow **90 seconds for business convergence**. Also report total outage-to-recovery time; excluding startup from the convergence metric must not hide it.
- Choose a suite watchdog consistent with all required cases, initially **25 minutes**. Use shorter focused runs during development.

These are proposed test settings, not approved production SLOs. Preserve any separately applicable N3 latency criteria instead of replacing them with a 10-second test timeout.

## 9. Implementation locations, CI and evidence

| Proposed change | Existing location to extend |
|---|---|
| Optional startup isolation | `docker-compose.yml` and deployment-specific startup checks |
| Probe correction and storage gate | `infra/k8s/04-stateless-services.yaml`; applicable Terraform/bootstrap storage checks |
| Bounded reads and stale state | Student `api/orders.ts`, `api/suppliers.ts`, `api/credits.ts`, `App.tsx` and relevant hooks |
| Outage orchestration | #64's proposed `scripts/uat/uat-reliability.mjs` and shared helpers; extend one harness rather than create a competing suite |
| Transaction/crash assertions | Existing Credit integration/messaging tests and Order reservation messaging tests |
| CI execution | `scripts/ci/run-all-tests.mjs`, `.github/workflows/ci.yml` and static test-matrix validation |
| Evidence | Proposed `test-results/reliability/<runId>/` with case IDs mapped to #51/#64 |

Do not assume proposed files or npm commands already exist. Use current test categories; register new scripts explicitly and run `npm run ci:validate-tests`. Keep deterministic transaction tests in routine CI. Run full-stack fault drills in an isolated job with known resource ownership and enough timeout; required evidence must execute on the final release candidate.

An interruption-capable harness must require the owning Compose project/resource manifest, confirm every target belongs to it, reject unsafe targets, restore stopped resources in cleanup, and preserve evidence before teardown. A Kubernetes version should require an equally explicit test namespace and workload list. No unguarded default production container names.

**Required artifacts**

- `manifest.json`: tested SHA, image/config identities, environment, fixture IDs, workload, deadlines and selected cases.
- `faults.jsonl`: target identity, synchronized boundary, fault/restoration times and actual process termination reason.
- `checkpoints.json`: expected/observed order, wallet, ledger, escrow, dedupe and outbox invariants.
- `results.json`: per-case `PASS / FAIL / BLOCKED / NOT_RUN`, operation counts, errors and convergence time.
- `summary.md` plus sanitized logs/screenshots: what passed, what failed, what required operator action, and links to implementation PRs.

Every required `FAIL`, `BLOCKED` or `NOT_RUN` must prevent an overall pass. Upload artifacts even on failure. Keep skipped counts separate. Redact credentials, tokens, cookies and personal data.

**Operational signals:** core-route error/latency, optional-feature degraded state, oldest `PENDING` order age, oldest unsettled terminal-order age, broker ready/unacknowledged counts, DLQ counts, consumer readiness, CDC publication progress and retained WAL/disk usage.

Do **not** treat `COUNT(outbox.status = 'PENDING')` as a production publication backlog: inspected CDC does not mark those rows `DELIVERED`. Correlate actual publication/consumption progress and business-state age. Empty queues alone do not prove that a missing result was ever published.

## 10. Bounded D4 delivery plan

There are fewer than ten days until the recorded submission deadline. This plan reuses existing work and leaves time for other deliverables; it does not assume either owner is available full-time.

Before implementation, map these work packages to existing GitHub issues, create only missing child tasks linked to #51, and record acceptance cases and evidence expectations. Reuse #64, #65 and #207 instead of duplicating their scope. This page creates no new assignments or issues.

| Window, SGT | Reviewable output | Suggested coordination |
|---|---|---|
| **2–3 Nov** | Confirm failure boundary and active deployment; establish manifest/oracles; fix optional startup/probe gates and necessary request deadlines. | Reallyeasy1 coordinates app/tests; ngkhengyang reviews Credit/storage/deployment. |
| **4–5 Nov** | N4-O1–O5 and D1–D4 implemented using existing harness patterns; minimal focused defect fixes. | Parallel frontend isolation and persistence verification; no infrastructure migration. |
| **6–7 Nov** | Real broker/dual-CDC recovery; reproduce #207; run the chosen AWS slice; preserve failed and successful evidence. | Joint recovery review; escalate unresolved financial inconsistencies immediately. |
| **8–9 Nov** | Final candidate rerun, documentation/evidence mapping, demonstration rehearsal. | Link evidence to #51, #64 and #65 only where their criteria match. |
| **10 Nov** | Submission buffer and evidence packaging; target ready by 18:00. | Avoid new features; reserve time for slides and other deliverables. |
| **11 Nov, 10:00** | Recorded submission deadline. | No dependence on the later 13 Nov sprint end. |

These dates are a proposed coordination aid, not evidence of team agreement. If capacity is insufficient, drop appendix enhancements first. Do not quietly reduce the four issue criteria or convert unexecuted drills into passes.

**Definition of done:** required cases pass on a named candidate, actual AWS evidence is clearly separated from local evidence, no committed-data/financial mismatch remains unexplained, source conflicts have recorded resolutions, and #51 links implementation PRs plus the evidence bundle. A wiki page or green normal-flow CI alone is insufficient.

## 11. Source conflicts and review points

| Conflict or assumption | Treatment |
|---|---|
| #51 body says **High**; label says **priority: low** | Preserve all acceptance criteria. Owners should reconcile metadata; this page does not change priority. |
| Existing AWS wiki proposes single-EC2 Compose; current repository also contains Terraform/K3s manifests | Record the actual deployment selected for D4 under #65. This plan supports verification of that choice and does not silently switch platforms. |
| Older wiki pages describe earlier code/test baselines | This page's implementation claims use `8ef8dcb`. Historical screenshots and counts remain historical. |
| #169/#173 are closed and their gateway/auth fixes exist | Regression-test current recovery; do not reopen their old diagnosis by copying stale prose. |
| #40 is closed | Its status is not evidence that all of #51's cross-service/database restart requirements passed. Reuse only matching linked evidence. |
| #207 is a candidate observation; its reported PENDING expiry differs from current sweeper selection | Reproduce on the candidate commit; retain both observations instead of asserting an unverified cause. |
| Open PR #222 improves browser exit handling but is not main | Adopt its fix through normal review or provide equivalent handling before relying on browser job status. |
| Proposed workload/deadlines and optional-service classification | Owners validate them before execution; record any changes in the run manifest. |

## Appendix A. Enhancements after the required D4 scope

These are future options, not prerequisites silently added to #51:

- Durable HTTP creation idempotency keys and client retry contracts.
- Automated pending-saga reconciliation with safe result republication.
- Separately available Order reads while its consumer/broker is unavailable.
- Multi-node PostgreSQL/RabbitMQ, managed RDS/Amazon MQ, multi-AZ failover, or migration between ECS and K3s.
- Backup restore/PITR drills for disk loss, with separately stated RPO/RTO.
- Wider chaos testing, long-duration outages, autoscaling/drain scenarios and cross-replica socket delivery.

A backup is not proof of zero loss after a normal restart; a restart test is not proof that a backup can restore a destroyed volume. Keep both claims separate.

## Appendix B. Source map

| Source | What it supports |
|---|---|
| [Issue #51][issue51], [#64][issue64], [#65][issue65], [#207][issue207] | Criteria, ownership/deadline, related scope and candidate recovery failure |
| [Order repository][orderrepo] and [Order service][orderservice] | Atomic writes, version checks, result handling and OPEN-only sweep |
| [Order startup][orderindex] and [Credit startup][creditindex] | Consumer-before-HTTP startup and fatal-consumer shutdown |
| [Credit service][creditservice] and [Credit store][creditstore] | Deduplication, financial effects, receipts and transaction retry boundary |
| [Messaging package][messaging] | Consumer ACK timing, durable queues, retries and publisher helper |
| [Order saga tests][ordertests] and [Credit messaging tests][credittests] | Existing evidence and real-versus-manual-publisher limits |
| [Student App][studentapp], [submission hook][submission], [notification hook][notifications], [chat hook][chat] | Independent feature loading, polling and recovery behavior |
| [Compose][compose], [gateway config][gateway], [gateway entrypoint][entrypoint] | Startup dependencies, persistence, proxy timeouts and environment DNS |
| [K3s storage][storage], [stateful workloads][stateful], [application probes][probes], [EBS][ebs], [bootstrap][bootstrap] | Intended persistence topology, current probe mismatch and mount verification need |
| [Realtime UAT][realtime], [CI][ci] and [PR #222][pr222] | Opt-in restart coverage and evidence limitations |
| [Concurrency/recovery wiki][suite64] and [AWS delivery wiki][awswiki] | Existing proposed harness, overlap and deployment-plan conflict |

**Evidence status:** source and issue/wiki inspection only for this page. No new outage, crash, database restart or AWS drill was executed while writing it. External documentation below supports component semantics, not this application's measured reliability.

[issue51]: https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/51
[issue64]: https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/64
[issue65]: https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/65
[issue207]: https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/207
[pr222]: https://github.com/AY2627S1-CS3219-P25/friend-on-campus/pull/222
[baseline]: https://github.com/AY2627S1-CS3219-P25/friend-on-campus/commit/8ef8dcb279e03abe398ece39736687d298054215
[suite64]: https://github.com/AY2627S1-CS3219-P25/friend-on-campus/wiki/Automated-Concurrency-and-Recovery-Suite-Design
[awswiki]: https://github.com/AY2627S1-CS3219-P25/friend-on-campus/wiki/AWS-Deployment-and-D4-Delivery-Plan
[orderrepo]: https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/8ef8dcb279e03abe398ece39736687d298054215/services/order-service/src/repositories/order.repository.ts
[orderservice]: https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/8ef8dcb279e03abe398ece39736687d298054215/services/order-service/src/orders/order.service.ts
[orderindex]: https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/8ef8dcb279e03abe398ece39736687d298054215/services/order-service/src/index.ts
[creditindex]: https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/8ef8dcb279e03abe398ece39736687d298054215/services/credit-service/src/index.ts
[creditservice]: https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/8ef8dcb279e03abe398ece39736687d298054215/services/credit-service/src/credits/service.ts
[creditstore]: https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/8ef8dcb279e03abe398ece39736687d298054215/services/credit-service/src/credits/store.ts
[messaging]: https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/8ef8dcb279e03abe398ece39736687d298054215/packages/messaging/src/index.ts
[ordertests]: https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/8ef8dcb279e03abe398ece39736687d298054215/services/order-service/test/reservation.messaging.test.ts
[credittests]: https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/8ef8dcb279e03abe398ece39736687d298054215/services/credit-service/tests/messaging.integration.test.ts
[studentapp]: https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/8ef8dcb279e03abe398ece39736687d298054215/apps/student-app/src/App.tsx
[submission]: https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/8ef8dcb279e03abe398ece39736687d298054215/apps/student-app/src/orders/useOrderSubmission.ts
[notifications]: https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/8ef8dcb279e03abe398ece39736687d298054215/apps/student-app/src/notifications/useNotifications.ts
[chat]: https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/8ef8dcb279e03abe398ece39736687d298054215/apps/student-app/src/chat/useChat.ts
[compose]: https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/8ef8dcb279e03abe398ece39736687d298054215/docker-compose.yml
[gateway]: https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/8ef8dcb279e03abe398ece39736687d298054215/gateway/nginx.conf
[entrypoint]: https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/8ef8dcb279e03abe398ece39736687d298054215/gateway/entrypoint.sh
[storage]: https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/8ef8dcb279e03abe398ece39736687d298054215/infra/k8s/02-storage.yaml
[stateful]: https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/8ef8dcb279e03abe398ece39736687d298054215/infra/k8s/03-stateful-data.yaml
[probes]: https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/8ef8dcb279e03abe398ece39736687d298054215/infra/k8s/04-stateless-services.yaml
[ebs]: https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/8ef8dcb279e03abe398ece39736687d298054215/infra/terraform/ebs.tf
[bootstrap]: https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/8ef8dcb279e03abe398ece39736687d298054215/infra/terraform/ec2.tf
[realtime]: https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/8ef8dcb279e03abe398ece39736687d298054215/scripts/uat/uat-realtime.mjs
[ci]: https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/8ef8dcb279e03abe398ece39736687d298054215/.github/workflows/ci.yml
[pgwal]: https://www.postgresql.org/docs/16/runtime-config-wal.html
[rabbitreliability]: https://www.rabbitmq.com/docs/reliability
[k8sprobes]: https://kubernetes.io/docs/concepts/workloads/pods/probes/
