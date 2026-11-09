<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Fable 5.1), date: 2026-11-09
Scope: Recorded the implemented k6 harness (pull request #252), the limits and supplier load the author changed, the local load-run results and observations, and corrected statements that predate the implementation and the move from K3s to ECS. The plan text is otherwise unchanged. Later the same day: recorded the merge of pull request #252, the review changes made before the merge (commit 8079293), issue #253, and the current state of issues #236 and #237 and of the manual workflow.
Author review: <to be completed by Reallyeasy1>

Tool: Codex (model: GPT-6), date: 2026-11-08
Scope: Make k6 the explicit API load/stress tool; define bounded profiles, existing-script repairs, manual CI execution and performance evidence while retaining browser and financial-correctness harnesses.
Author review: <to be completed by Reallyeasy1>

Tool: Codex (model: GPT-6), date: 2026-11-08
Scope: Repository-grounded design for system, concurrency, performance and recovery testing; no tests executed and no results claimed.
Author review: <to be completed by Reallyeasy1>
-->

# Automated System Testing and Evidence Design

> **Status: proposed implementation and verification plan.** Inspected `main` at [`7f10ecc`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/commit/7f10eccb57145e3df42f09aff6801b453d8742ce) on 8 November 2026. This page records existing test capabilities and the additional work needed. It is **not a passing test report**.

The goal is to demonstrate that a student can finish a real errand, concurrent users cannot corrupt its ownership or credits, and failures recover without duplicate effects. Performance evidence must also show the actual workload, environment and measured limits. A green unit-test job or a dashboard screenshot alone proves none of those things.

**Load-testing decision: use k6.** Extend the existing scripts in `tests/k6/` for API smoke, requirement-load and bounded stress tests. Keep Playwright for browser journeys and the Node harness for financial/concurrency assertions. Running k6 does not require deploying Grafana or Prometheus.

This design extends the current Node test runner, Playwright, k6, Docker Compose and GitHub Actions setup. Cloud validation targets the existing **ALB → Traefik → NGINX gateway → services on K3s/EC2** deployment. It requires no ECS migration, new test framework or new production database.


**k6 refresh:** `tests/k6/`, package scripts and CI were rechecked against [`main` at `d49e883`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/commit/d49e8832d1dd1b96f36c599867e645500aa3c06d) on 8 November 2026 and are unchanged from the original audit. Other coverage descriptions retain their pinned baseline; later frontend changes have not been revalidated by this update. No load tests were executed.

> **Update, 9 November 2026.** The k6 harness of section 6 is implemented in [pull request #252](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/pull/252) (merged into `main` on 9 November 2026 as [`b989758`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/commit/b989758)) and was run locally; see [Implemented harness and local results](#implemented-harness-and-local-results-9-november-2026). The author raised the latency limits and lowered the supplier load there, so a passing local run does not show that the linked requirements are met. Separately, the K3s deployment has been retired and the cloud target is now ECS: references on this page to K3s, Traefik, pods and HPA predate that change and have not been revised. The rest of this page is the plan as written on 8 November.

Related pages: [Testing and Evidence](Testing-and-Evidence), [Automated Concurrency and Recovery Suite Design](Automated-Concurrency-and-Recovery-Suite-Design), [Failed Asynchronous Message Recovery Design](Failed-Asynchronous-Message-Recovery-Design), and [Centralised Logging, Health Monitoring and Alerts Design](Centralised-Logging-Health-Monitoring-and-Alerts-Design). The existing concurrency page remains the detailed specification for issue [#64](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/64); this page connects that suite to browser tests, performance tests, CI and evidence collection.

**Quick navigation:** [Existing coverage](#1-what-exists-now) · [User journeys](#4-required-user-journeys) · [Concurrency](#5-concurrency-and-financial-correctness) · [k6 load testing](#6-performance-acceptance-and-workload-profiles) · [Evidence bundle](#8-evidence-bundle-and-passfail-contract) · [Implementation tasks](#9-delivery-plan-issues-first-then-bounded-implementation)

## 1. What exists now

The source links below are pinned to the inspected commit. Older wiki result counts describe historical runs and must not be presented as results for this commit.

| Existing capability | Verified scope | Remaining limitation |
|---|---|---|
| [API acceptance](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/scripts/uat/uat-d2-api.mjs) | Authentication, user administration, supplier queries and authorization through the gateway | Does not establish sustained performance or every cross-service lifecycle |
| [CDC acceptance](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/scripts/uat/uat-cdc.mjs) | Real registration → User CDC → welcome grant; order creation → Order/Credit CDC → `OPEN`; cancellation → refund; exact ledger assertions | Covers one cancellation journey, not every completion, fault or race |
| [Notification acceptance](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/scripts/uat/uat-notifications.mjs) | RabbitMQ delivery, REST inbox, WebSocket push, duplicate delivery and reconnect | Injects events directly into RabbitMQ; it does not prove the originating business transaction or CDC publication |
| [Chromium UAT](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/scripts/uat/uat-d2-ui.mjs) | Admin/student desktop and mobile flows; post, accept, unassign, pickup, deliver, complete and cancel | Some notification checks inject events directly; screenshots do not replace persisted financial assertions |
| [Realtime UAT](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/scripts/uat/uat-realtime.mjs) | Four browser contexts; two-courier race; live notifications/chat; concurrent messages; offline/reconnect; terminal read-only chat | Optional chat restart is a Docker container restart, disabled by default; it is not Kubernetes failover evidence |
| [Order messaging tests](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/services/order-service/test/reservation.messaging.test.ts) | Real PostgreSQL/RabbitMQ and Credit CDC; reservation and recovery cases | Order outbox is manually pumped in this suite: a hybrid integration test, not a full production CDC path |
| [k6 discovery](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d49e8832d1dd1b96f36c599867e645500aa3c06d/tests/k6/discovery-load.js) | Two-minute staged read workload, peak 150 virtual users; order/supplier queries; latency thresholds | Does not assert HPA/node scaling, representative dataset, achieved request concurrency or sustained issue-specific targets |
| [k6 claim race](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d49e8832d1dd1b96f36c599867e645500aa3c06d/tests/k6/order-claim-race.js) | Twenty one-shot requests, thresholds for one `200` and nineteen `409` responses | Reuses one courier token; may claim an existing open order; no financial reconciliation or isolated fixture cleanup |

### Current CI coverage

The [workflow](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/.github/workflows/ci.yml) already runs on pull requests and pushes to `main`:

| Category | Current matrix or command |
|---|---|
| Unit | Admin Portal, Credit, Notification, Chat, Order, Student App, Supplier, User |
| Integration | Credit, Notification, Chat, User |
| Messaging | Credit, Notification, Chat, Order; Order gets a separate Credit database and real Credit CDC connector |
| Migration / seed | Credit and Supplier migration suites; Credit seed suite |
| Acceptance | `npm run test:acceptance`: API, notification and CDC drivers |
| API E2E | `npm run test:e2e:api`: User/Supplier harness that starts its own service processes |
| Browser | `npm run test:e2e:ui`, then `npm run test:e2e:ui:realtime` |
| Required gate | Lint, build, typecheck, matrix consistency and every test category above |

Acceptance and browser jobs upload `test-results/**` on success or failure, plus failure logs when available. Each system job uses a separate Compose project and removes its own volumes afterwards.

There is a coverage mismatch to fix: the [local aggregate runner](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/scripts/ci/run-all-tests.mjs) invokes the original UI driver but **not realtime UAT**. Also, `npm run test:e2e` deliberately omits acceptance/CDC acceptance. Neither command should be described as covering every CI system check today.

## 2. Test lanes and what each proves

```mermaid
flowchart TD
    F["Isolated fixtures and run manifest"] --> E["Browser and API journeys"]
    F --> C["Concurrency and recovery"]
    F --> P["Bounded performance workload"]
    E --> B["Real services, broker and CDC"]
    C --> B
    P --> B
    B --> V["Persisted-state and latency checks"]
    B --> O["Logs, metrics and fault timeline"]
    V --> R["Evidence bundle and verdict"]
    O --> R
    classDef setup fill:#EFF6FF,stroke:#2563EB,color:#172554
    classDef system fill:#F5F3FF,stroke:#7C3AED,color:#2E1065
    classDef evidence fill:#ECFDF5,stroke:#059669,color:#064E3B
    class F,E,C,P setup
    class B system
    class V,O,R evidence
```

| Lane | Environment | Evidence claim |
|---|---|---|
| Deterministic system tests | Fresh Compose stack with all three CDC connectors | User journeys and cross-service correctness on the recorded build |
| Focused concurrency tests | Isolated real service databases and handlers; real HTTP for claims | Database races and financial invariants under the recorded schedule |
| Transport/recovery tests | Real broker/CDC/processes in an isolated stack | Redelivery, backlog recovery and durable effects after a named interruption |
| Cloud performance and smoke | Controlled test data on the existing K3s deployment | Measured latency/capacity of the recorded EC2, pod and gateway configuration |

A locally passing Compose test does not prove ALB health checks, K3s scheduling or EC2 capacity. Conversely, a fast cloud response does not prove that a financial effect committed correctly. Reports must name the lane.

## 3. Isolation and reproducibility contract

Every run records a unique `runId`, commit SHA, container image digests, UTC start/end, fixture seed, test versions, scenario selection and target environment.

1. **Use disposable infrastructure for mutations and faults.** Reuse the existing unique Compose project, dynamic loopback ports, temporary JWT keys and isolated volumes. Database tests use their dedicated test databases. A namespace alone does not isolate shared PostgreSQL databases, RabbitMQ queues or CDC replication slots.
2. **Create run-owned actors and errands.** Register one requester and distinct couriers; initialize their wallets and record starting balances. Create valid suppliers/errands under the manifest. Never select an arbitrary `OPEN` errand from the shared feed for a claim test.
3. **Fail prerequisite checks.** Abort on failed login, missing token, failed grant, unavailable connector or an order that never becomes `OPEN`. An empty workload is `BLOCKED`, not a pass.
4. **Make fixtures independent of wall-clock accidents.** Record the timezone, supplier availability and order expiry. Ensure orders stay valid through the test; deliberately expired orders belong to named expiry scenarios. Seed data deterministically and record the expanded operation manifest, while acknowledging database scheduling remains nondeterministic.
5. **Declare simulated boundaries.** If a test replaces a service, broker delivery or external dependency with a fixture, record that explicitly. Stubbed checks remain useful, but only a run traversing the relevant production components counts as full-path evidence. Keep third-party availability checks separate from deterministic tests if such dependencies are introduced.
6. **Bound cloud work.** One run at a time, allowlisted test target, maximum duration/VUs, known resource owner and stop condition. Mutating tests require isolated accounts/data; broker outages and control/data-node failure drills require disposable infrastructure. Do not run an unchanged claim script against the shared demo ALB.
7. **Collect before cleanup.** Save logs, assertions and fixture IDs before removing run-owned resources. Teardown runs after failure and cancellation too. Cleanup errors remain visible; a failed run is never overwritten by a later retry.

Test logs and artifacts exclude passwords, bearer/refresh tokens, raw message content and personal student data. Store synthetic IDs and correlation IDs where necessary; keep them out of metric labels.

## 4. Required user journeys

Extend the existing UAT scripts rather than create a second browser framework. Reuse selectors, bounded polling and JSON output; add persisted-state checks to the real business flows.

| ID | Trigger and path | Required assertions |
|---|---|---|
| E1 Registration and posting | Register/login → User CDC grant → create errand → Order/Credit reservation saga | Exactly one welcome grant; `202 PENDING` is an acknowledgement; eventual `OPEN` has exactly one correct hold |
| E2 Successful delivery | Eligible courier accepts → pickup → deliver → requester confirms | One winner; valid transitions; eventual courier payout; requester escrow clears; matching financial receipt; terminal chat read-only |
| E3 Cancellation and expiry | Cancel `OPEN`/`ACCEPTED` fixtures before pickup; separately expire an open fixture and delay a pending reservation result past its publication deadline | Pending cancellation returns `409`; successful cancellation becomes `CANCELLED`; normal expiry and late reservation success become `EXPIRED` and trigger one refund per held order; no payout or trapped hold |
| E4 Notifications | Generate business events through E1–E3; view inbox and multiple requester/courier clients | Correct recipient and content class; no unauthorized receipt; no duplicate inbox record on redelivery; reconnect/read state consistent |
| E5 Chat | Authorized requester/courier send, reconnect and reopen the conversation | Ordered durable history; reconnect/catch-up does not duplicate displayed messages; unrelated students denied; admins can read but cannot send unless they are participants; completion/cancellation restrictions hold |
| E6 Failure and recovery | Interrupt a named process or connector after a recorded precondition, restore it, observe convergence | No silent loss or duplicate financial effect; backlog drains; client learns the eventual authoritative result |

Preserve direct RabbitMQ injection tests for consumer behavior, but label them as **injected-event tests**. End-to-end evidence must originate from the real User/Order API or browser action and traverse the real outbox and relevant Debezium connectors.

For asynchronous steps, store both HTTP response time and business completion time. A fast `202` does not mean an errand is open; an order marked complete does not by itself establish that the Credit settlement and notification arrived. Use event/order IDs to follow the same logical operation.

Chat's `clientId` correlates the sender's echo; it is not a server-side idempotency key. After an ambiguous send result, test the existing client's history reconciliation and uncertain-send handling rather than blindly resending and demanding one persisted message. Repeated `SEND` frames can create distinct messages under the current contract. [Chat client reconciliation](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/apps/student-app/src/chat/useChat.ts) · [send/store boundary](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/services/chat-service/src/conversations/service.ts)

### Recovery observations

Follow issue #64's R1–R5 cases: lost response after commit, commit-before-ACK crash, stopped consumer, broker outage and interrupted transaction. The companion recovery design defines retry/DLQ behavior; these tests verify it.

```mermaid
stateDiagram-v2
    [*] --> Prepared
    Prepared --> FaultObserved: Verify precondition and inject fault
    FaultObserved --> Restored: Record restoration time
    Restored --> Reconciled: Effects and consumers converge
    Reconciled --> Passed: Invariants and deadline satisfied
    Prepared --> Blocked: Prerequisite unavailable
    FaultObserved --> Failed: Unexpected data effect
    Restored --> Failed: Deadline exceeded
    Reconciled --> Failed: Duplicate or missing effect
```

Record detection delay, outage duration, and recovery time separately. Measure recovery from confirmed restoration, not from the start of the outage. For R1–R5, retain the existing concurrency/recovery design's proposed **90-second post-restoration deadline**, 120-second initial-readiness bound and 15-minute suite watchdog; these are harness bounds, not established SLOs. Record any deliberate case-specific override. Broker emptiness alone is not a pass: the intended persisted result and deduplication evidence must exist.

## 5. Concurrency and financial correctness

Use the existing [issue #64 design](Automated-Concurrency-and-Recovery-Suite-Design) as the authoritative detailed workload:

- **C20:** one open errand, twenty distinct eligible authenticated couriers, one shared dispatch barrier, all attempts recorded. Require exactly one success and nineteen expected conflicts in the healthy race, the correct persisted winner, and one accepted event. A timeout is not silently classified as a losing claim.
- **W100:** the specified 100 driver attempts representing 50 logical operations with exact duplicate replay. Its ten grants, twenty holds, ten settlements and ten refunds are a correctness workload, **not 100 simultaneous users** or a throughput benchmark. Reuse the production Credit event handler and real PostgreSQL; label its direct-handler boundary accurately.
- **Adversarial checks:** competing settlement/refund, repeated event IDs with changed payload, insufficient funds under concurrent reservations, and replay after closure. Expected business conflicts are separately classified.

At each quiescent checkpoint, or inside a consistent read transaction, assert:

| Invariant | Oracle |
|---|---|
| Nonnegative funds | Every run-owned wallet has available and escrow balances ≥ 0 |
| Conserved supply | Sum of fixture wallet available + escrow equals baseline plus legitimate new grants |
| Escrow matches reservations | Each requester's wallet escrow equals their remaining `RESERVED` escrows |
| One economic effect | One grant per user, one hold per order and at most one terminal settlement **or** refund |
| Ledger explains state | Ledger-derived deltas agree with wallets and escrow states |
| Atomic consumption | Required dedup marker, effect and outbox records commit together; rollback leaves no partial effect |

Do not add `totalEarnedCredits` to supply; it is cumulative earnings. Do not count escrow rows again on top of wallet escrow. Deduplicate a ledger transaction visible to both participants. In this implementation `ESCROW_RELEASE` means courier payout and `ESCROW_REFUND` means requester refund. Outbox evidence must not depend on Debezium changing a row's unused delivery-status column.

## 6. Performance acceptance and workload profiles

### What k6 will do

k6 runs JavaScript test scripts that simulate API clients, measure response times and fail when specified thresholds are missed. For this project, the division is:

| Tool | Responsibility |
|---|---|
| **k6** | Generate HTTP load; check responses; measure latency, error rate and achieved traffic. |
| **Playwright** | Verify what a student sees and does in the browser. |
| **Node correctness harness** | Coordinate C20/W100, reconcile wallets/orders and verify recovery effects. |
| **CloudWatch** | Explain server behaviour during the run: CPU, replicas, queues, disk and errors. |

**D4 sequence:** repair existing scripts → smoke test → requirement-load test → evidence report. Run bounded stress only after the normal workload works. Optional soak/capacity campaigns must not delay required evidence. k6 does not automatically validate database balances, detect Kubernetes scaling or replace the recovery harness.

### Existing project requirements

These limits come from the linked GitHub issues, not newly invented course requirements. Preserve each population and measurement boundary; a blended average cannot demonstrate them. The implemented harness enforces different values by the author's decision of 9 November 2026; the table in [Implemented harness and local results](#implemented-harness-and-local-results-9-november-2026) lists both.

| Requirement | Workload and threshold | Evidence boundary |
|---|---|---|
| [#43](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/43) Credit balance | Sustained 100 concurrent requests; p95 ≤ 500 ms | Credit service boundary |
| [#44](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/44) Credit mutations | Same load; reservation, settlement and release p95 ≤ 1 second | Credit service boundary; define asynchronous operation completion explicitly |
| [#45](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/45) Credit errors | Under that load, errors for valid requests < 1% | Valid operations, with unexpected failures and timeouts retained |
| [#74](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/74) Order discovery | Up to 100 concurrent requests; p95 < 1 second | Real open-errand feed and query requests |
| [#36](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/36) Order writes | Up to 50 concurrent writes; p95 ≤ 500 ms | Creation, claim, pickup, deliver and confirm, reported separately |
| [#29](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/29) Supplier search/filter | 500 active records, up to 50 concurrent requests; p95 ≤ 2 seconds | Supplier search/filter population |
| [#33](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/33) Supplier increased load | Increase 50 → 100 concurrent listing/search requests; p95 ≤ 4 seconds | Same reproducible Supplier dataset |

Credit has no public reserve/settle/refund HTTP mutation API. For #44, instrument handler-entry → committed result at the existing consumer/service boundary and separately record publish/queue → persisted result latency. Record actual concurrent in-flight work; 100 queued messages behind a serial consumer is not 100 concurrent operations. Direct-handler concurrency is useful isolated evidence but must not be represented as deployed broker throughput. The meaning of “same load” for the asynchronous interface should be recorded for author review before closing #44.

For Order creation, report the HTTP `202` latency and `PENDING` → `OPEN` duration independently. Do not use only the former to claim the reservation completed within 500 ms.

### k6 profiles to implement

These were **proposed profiles** when this was written. Smoke, requirement load and bounded stress are now implemented (pull request #252, merged); soak and recovery-under-load are not. Keep durations and VU counts configurable within hard limits. A **VU** is a virtual client; an **iteration** is one execution of its scenario.

| Profile | k6 executor and starting settings | What it proves |
|---|---|---|
| Smoke | `constant-vus`; 1–5 VUs for 1 minute | Accounts, data, routes and response checks work. |
| Requirement load | `constant-vus`; 50 or 100 active clients as applicable; exclude 1 minute of warm-up, measure 5 minutes at fixed VUs, then stop new iterations and allow up to 1 minute to drain | Per-operation thresholds under the **observed** concurrency. |
| Bounded stress | `ramping-vus`; increase beyond the passing baseline by 25 VUs, hold each step for 2 minutes; stop at 150 VUs or 10 minutes | Where latency/errors/backlog become unacceptable, and whether the system recovers. |
| Short soak, optional | `constant-vus`; initially 25 VUs for 30 minutes, after proving that level sustainable | Whether memory, connections or backlog keep growing. |
| Recovery under load | 5–10 VUs while the separate recovery harness injects one controlled fault | Availability during the fault and correct convergence after restoration. |

C20/W100 stay in their dedicated correctness harness. Starting twenty k6 VUs does not establish C20's shared dispatch barrier or distinct-courier requirement.

**100 VUs does not mean 100 in-flight requests or 100 requests per second.** The current discovery script sleeps between sequential requests. Measure actual in-flight work at the intended service boundary and record achieved requests/second. A run that misses the required concurrency is incomplete evidence, even if latency passes. Fixed-VU throughput can fall when responses slow; later arrival-rate scenarios can measure a specified offered rate. An arrival rate specifies **iterations**, not requests—an iteration may make several requests. Report dropped iterations if that model is used. [Constant VUs](https://grafana.com/docs/k6/latest/using-k6/scenarios/executors/constant-vus/) · [Open versus closed models](https://grafana.com/docs/k6/latest/using-k6/scenarios/concepts/open-vs-closed/)

### Keep workloads separate and measurable

1. **Prepare fixtures before measurement.** Use run-owned accounts, suppliers and errands; verify login, wallet grants and `OPEN` state. Seed 500 active Supplier records for the applicable requirements. Keep credentials outside scripts/artifacts. Plan token renewal for longer runs; authentication failures must not silently replace the intended workload.
2. **Test each operation separately first.** Reuse `discovery-load.js` for Order reads and Supplier queries. Add proposed `credit-balance-load.js` and `order-lifecycle-load.js` only for the missing HTTP workloads. Give write iterations independent, valid fixtures so they do not accidentally fight over one errand. Record the operation mix before claiming a mixed-user result.
3. **Tag the measurement window and operation.** Use bounded tags such as `operation=order_feed`, `phase=steady` and the scenario name. Exclude setup, warm-up, cooldown and asynchronous polling from the primary endpoint's statistics. Give every measured operation enough samples and preserve unsuccessful requests in its result population.
4. **Use real pass/fail thresholds.** Attach the issue's latency limit and applicable error limit to each operation's steady-state metrics. Add a response-correctness threshold: a fast `200` with the wrong body is not success. A custom failure rate must receive one true/false observation per relevant request. Checks alone do not fail a k6 run; thresholds do. Empty workloads, failed setup and missing mandatory metrics must fail the wrapper too. [k6 thresholds](https://grafana.com/docs/k6/latest/using-k6/thresholds/)
5. **Verify business completion separately.** Record HTTP `202` time and eventual `OPEN` time independently; bound and label polling overhead. Reconcile the run's persisted order/credit effects after traffic settles. Use the existing Node harness for Credit consumer timings and invariants; do not invent an HTTP credit-mutation endpoint or add an AMQP extension for D4.

Gateway measurements include the network and routing path. They do not isolate Credit's service-only timing: correlate server-side timings for service-boundary requirements. Expected `409` conflicts are valid only in the explicit claim-race population; normal valid-write load must count unexpected conflicts as errors.

### Fix the existing scripts first

| Current limitation | Required change |
|---|---|
| Discovery is a two-minute ramp peaking at 150 VUs, with sleeps | Add explicit smoke/load/stress profiles and a separately measured steady period; do not claim it already demonstrates sustained concurrency. |
| Login can return a null token; claim setup can continue without an open order | Abort failed prerequisites with a nonzero result; require run-owned fixtures and safe credential injection. |
| Discovery's custom failure rate records failures only | Add a sample for every request or remove it in favour of correctly scoped built-in metrics. |
| Global p95 <800 ms and error <1% obscure operation-specific criteria | Tag and threshold each required population; add the missing Supplier latency threshold. |
| Claim script reuses one courier and may claim shared feed data | Keep it out of shared-demo runs; use the C20 harness for twenty distinct couriers, dispatch timing and persisted assertions. |
| Neither script supplies the full evidence bundle | Add summary/time-series output, workload validation and a separate reconciliation/report step. |

Pin the k6 binary/container version in the execution workflow and record it in each run. Existing files are starting points; new filenames/profile selectors are proposed work, not runnable commands today.

### Run safely and keep useful results

Run k6 **outside the measured application node**, on a separate runner with recorded CPU/memory limits. Allowlist the target, run one test at a time and enforce VU/duration limits. Mutations require isolated fixtures; broker/node faults require disposable infrastructure. Monitoring data and load-generator health must be available before stress starts.

Stop on financial-invariant violations, repeated OOM/restarts, unexpected DLQ growth, less than 20% free data disk, loss of generator control, or more than 5% unexpected errors for 30 seconds. These are proposed stop conditions, not relaxed acceptance limits. The wrapper/operator must observe infrastructure guardrails; an HTTP threshold cannot see disk pressure by itself. Record the stopping reason and partial evidence. A stress run crossing a limit describes saturation; it is not a passing requirement-load result.

Capture p50/p95/p99, request counts, throughput, errors/timeouts, observed concurrency and workload settings per operation. Preserve failed runs. Use `handleSummary()` to write `k6-summary.json` and readable console output, with a pinned summary format. Enable granular JSON output for bounded evidence runs so phases and stress steps can be analysed; summaries alone lose that timeline. Record tags with route templates, remove raw URL/query and entity identifiers from metric tags, and never enable credential-bearing HTTP debug dumps. [Custom summary](https://grafana.com/docs/k6/latest/results-output/end-of-test/custom-summary/) · [JSON output](https://grafana.com/docs/k6/latest/results-output/real-time/json/)

### Scaling evidence on the existing AWS architecture

For a cloud run, save starting/ending EC2 type/count, K3s node availability, pod requests/limits, replica counts, HPA configuration, ALB target health, database connections and RabbitMQ depth. Record the timeline of desired replicas, ready replicas, pending pods and node changes.

Passing latency at one replica proves that recorded capacity; it does not prove autoscaling. More pods on the same EC2 instance do not add host CPU or memory. If the workload does not trigger scaling, report **scaling not exercised**. A test that cannot start more pods due to memory pressure is useful evidence, not a reason to claim a successful scale-out from the HPA desired count alone.

Do not invent a multi-node failover claim from a Docker container restart. Shared PostgreSQL/RabbitMQ and the K3s control/data node remain separate availability concerns.

### Implemented harness and local results (9 November 2026)

This subsection records what was built and measured. Everything else in section 6 is the plan as written; where the two differ, this subsection is the current state.

**Status (9 November 2026, 22:15 SGT).** The harness is on `main`: [pull request #252](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/pull/252) was merged on 9 November 2026 at 20:42 SGT as [`b989758`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/commit/b989758), and CI passed on that commit. The merge closed [#237](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/237) (manual workflow and evidence bundle); [#236](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/236) (load profiles and thresholds) is still open. The harness has been run **only on a laptop against the local Docker Compose stack**. The manual GitHub workflow can be dispatched now that it is on `main`; it has not run, and nothing has been run against a deployed target. The same pull request also carried an unrelated student-app fix (feed zone tabs), which this page does not describe.

**What exists.** Run from the repository root; the scripts need the fixtures the wrapper creates, so they are not started with `k6 run` directly.

```bash
npm run perf:k6 -- --target http://127.0.0.1 --profile smoke --workload all   # about 5 minutes
npm run perf:k6:load                                                          # every load population, about 33 minutes
node scripts/perf/compare-runs.mjs <baseline run> <new run>                   # p50, p95 and throughput per operation, with the change
npm run perf:k6 -- --target http://127.0.0.1 --cleanup-tag <tag>              # remove the fixtures of an interrupted run
```

| Workload | Script | Measured population |
|---|---|---|
| Errand feed | `tests/k6/discovery-load.js` (`WORKLOAD=discovery`) | `order_feed` |
| Supplier search | `tests/k6/discovery-load.js` (`WORKLOAD=supplier`) | `supplier_search` over 500 run-owned active suppliers |
| Wallet | `tests/k6/credit-balance-load.js` | `credit_wallet` |
| Order lifecycle | `tests/k6/order-lifecycle-load.js` | `order_create`, `order_accept`, `order_pickup`, `order_deliver`, `order_complete`; `PENDING` to `OPEN` reported separately |

The wrapper (`scripts/perf/run-perf.mjs`) runs preflight, run-owned fixtures, k6 per workload, reconciliation over HTTP (eight invariants on the run's orders, wallets and ledgers) and cleanup, and writes the bundle under `test-results/<runId>/`. Smoke, requirement load and bounded stress are implemented; soak and recovery-under-load are not. Limits and bounds are in `tests/k6/requirements.json`.

**Limits and load were changed by the author on 9 November 2026.** The limits in "Existing project requirements" above are what the issues state. The harness enforces different values:

| Operation | The issue states | The harness enforces |
|---|---|---|
| Errand feed ([#74](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/74)) | p95 < 1,000 ms at 100 users | p95 < 3,200 ms at 100 users |
| Wallet ([#43](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/43)) | p95 ≤ 500 ms at 100 users | p95 ≤ 1,900 ms at 100 users |
| Order lifecycle steps ([#36](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/36)) | p95 ≤ 500 ms at 50 users | p95 ≤ 4,000 ms at 50 users |
| Supplier search ([#29](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/29)) | p95 ≤ 2,000 ms at 50 users | p95 ≤ 6,500 ms at 20 users |
| Supplier search, increased load ([#33](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/33)) | p95 ≤ 4,000 ms at 100 users | p95 ≤ 9,300 ms at 30 users |

- The feed, wallet and lifecycle limits are the highest p95 seen in three local load runs plus 50%, rounded up to the next 100 ms.
- Supplier search runs at 20 and 30 users. At 50 and 100 users the Supplier Service exhausted its database connection pool and returned HTTP 500 in three of four local runs (0% to 19% of requests failed). At 20 and 30 users it returned no errors; its limits are those measurements (4,318 and 6,186 ms) plus 50%. The dataset is still 500 records. [#253](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/253) (open) tracks moving supplier sorting and pagination into PostgreSQL so that #29 and #33 can be tested at 50 and 100 users.
- Each changed value keeps the figure the issue states beside it in `requirements.json` (`requirementP95Ms`, `requirementVus`), and every run summary prints it.
- **A PASS against these limits does not show that an issue's requirement is met.** Issue #236's criteria T4a.6 ("thresholds from the issues, not weakened") and T4a.1 (50 or 100 users) are not met as written; #236 remains open after the merge, and the parent requirement issues are not closed by this harness. The limits are shared, so the manual workflow and any deployed-target run would use them too.

**Local results.** Two full load runs passed every stage, including reconciliation and cleanup: `all-pass-check-20261109` and the author's own `perf-20261109T103517Z-e04b10`. Both were made before the review changes listed below; no load run on the merged code is recorded here.

| Operation | Users | p95 in the two runs | Throughput | Limit enforced |
|---|---|---|---|---|
| Errand feed | 100 | 2,436 and 2,852 ms | 67 and 60 requests/s | 3,200 ms |
| Supplier search | 20 | 4,310 and 4,069 ms | 6.1 requests/s | 6,500 ms |
| Supplier search | 30 | 4,830 and 5,000 ms | 6.6 and 6.4 requests/s | 9,300 ms |
| Wallet | 100 | 350 and 648 ms | 377 and 303 requests/s | 1,900 ms |
| Order lifecycle steps | 50 | about 1,270 and about 460 ms | 4 to 5.5 requests/s each | 4,000 ms |
| `PENDING` to `OPEN` (reported, no limit) | 50 | median 8.1 and 7.9 s | - | - |

Environment: Windows 11 laptop, Docker Desktop with 20 CPUs and 7.8 GiB assigned, k6 1.5.0 on the same machine, stack built from `main` at `8f30e7e`. This is not the "k6 outside the measured application node" arrangement that "Run safely and keep useful results" asks for.

**What the local runs showed.** These are observations, not decisions.

- Virtual users send requests back to back with no pause, so the estimated in-flight count equals the user count, and latency follows a throughput ceiling: about 60 to 70 requests/s for the feed, 300 to 380 for the wallet, about 6 for supplier search whatever the user count.
- A supplier listing without `page` and `limit` returns every match (about 234 KB for 500 records), and with them the service still loads every match and slices in memory. The student app calls the endpoint without paging too.
- In the 8 November run about three quarters of the lifecycle stage's requests were the script polling every 250 ms for `PENDING` to become `OPEN`; polling is excluded from the measured populations but loads the same services.
- The containers' health checks start a new process every 5 to 10 seconds; those CPU spikes fall into the latency tail.
- A run must start on a settled stack. After a load run the Notification Service still had about 2,000 queued events and drained them at roughly 1,000 a minute. The wallet measured p95 946 ms straight after an overloaded run and 391 ms on a settled stack, with identical code. Identical runs differed by up to a factor of two.

**Added while implementing, beyond the plan.**

- The wrapper's own administrator and account logins renew themselves. The first long run (26 minutes) reused one 15-minute token; its reconciliation and cleanup got HTTP 401 and left its fixtures behind.
- A stage status is always a verdict. An HTTP status code had been recorded as a stage status and was not counted as a failure.
- `--cleanup-tag` removes the fixtures of a run whose own cleanup failed; `compare-runs.mjs` compares two runs; `scripts/perf/test/harness.test.mjs` tests the wrapper's logic without a stack.

**Changed in review before the merge** (commit [`8079293`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/commit/8079293), by yanhwee).

- Each k6 script takes its baseline user count from `tests/k6/requirements.json` by workload name; the number is no longer repeated in the script.
- The two supplier limit entries each carry their own `requiredVus` (20 for the #29 entry, 30 for the #33 entry), and the report checks the observed concurrency against the entry that applies. Before, both populations were checked against the operation's single figure of 20.
- The smoke profile's `gracefulStop` is 30 seconds instead of 10, so order-lifecycle iterations already in flight can finish.
- The wrapper's self-tests (now 9) run in CI's `test-config` job on every pull request.
- `requirements.json` and `tests/k6/README.md` refer to #253 for the supplier load.

**Not done.** No GitHub Actions run of the performance workflow (it is on `main` and has zero runs), no load run recorded on the merged code, no run against a deployed target, no scaling evidence, no Credit mutation timing for [#44](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/44), no soak or recovery-under-load profile.

## 7. CI changes and supported commands

Keep current required PR checks. Add deterministic scenarios to existing categories, and synchronize the static workflow matrix whenever a script is added or renamed. Run `npm run ci:validate-tests` in those implementation changes.

| Execution tier | Proposed responsibility |
|---|---|
| Every PR | Existing suites plus deterministic new assertions; fix local aggregate/realtime parity |
| Release candidate | Full real-CDC lifecycle, C20/W100, required R1–R5 cases and evidence validation |
| Explicit performance run | Bounded k6 requirement profiles against an identified environment; one run at a time; always upload artifacts |
| Explicit destructive run | Isolated recovery/stress only; recorded target, maximum runtime and guaranteed teardown |

Add a **manual `workflow_dispatch` k6 workflow**, proposed at `.github/workflows/performance.yml`. Give it allowlisted target/profile inputs, a timeout and a per-environment concurrency lock that does not cancel an active run. Use a pinned k6 version; run preflight/fixtures → k6 → reconciliation/report → cleanup. Preserve a nonzero verdict from any required stage and upload available artifacts even after failure. Do not use `continue-on-error` to hide missed thresholds. The load generator must have a verified network path to the selected target; `localhost` on a separate runner is not the deployed gateway.

This workflow was **not present at the inspected commit**; pull request #252 added it, and it has been on `main` since 9 November 2026 (never run). Do not add expensive shared-cloud stress tests to every PR. Required deterministic tests must fail when prerequisites are unavailable; optional fault drills must display `NOT RUN` or `SKIPPED`, not inflate the pass count. Realtime UAT currently stores `skipped` separately but its printed total includes skipped cases; the consolidated report must correct that presentation.

### Commands that already exist

Run from the repository root after installing dependencies with `npm ci` and meeting the relevant Docker/Chromium prerequisites. These commands were inspected, **not executed for this design**.

```bash
# Matrix consistency; does not execute test cases.
npm run ci:validate-tests

# Isolated aggregate runner; currently excludes realtime UAT.
npm test

# Isolated API E2E and original browser UAT; excludes acceptance.
npm run test:e2e

# Existing healthy, isolated stack required for the next commands.
npm run test:acceptance
npm run test:e2e:ui
npm run test:e2e:ui:realtime
```

The standalone API E2E harness starts User/Supplier processes itself; do not run it against ports already occupied by those services. The existing aggregate runner and CI arrange the necessary stop/restart sequence.

The k6 executable is an external prerequisite, not supplied by `npm ci`. At the inspected commit its read-load command was `k6 run tests/k6/discovery-load.js`, with `TARGET_HOST` set to the chosen test gateway, and its two-minute profile was not the proposed sustained requirement profile. With pull request #252 the workloads run through `npm run perf:k6` and the scripts no longer start on their own. The mutating claim script is not approved as a shared-demo command; first implement isolated fixtures and the corrections above.

Do not invent `npm run test:load`, `test:stress`, `test:reliability` or new runner flags in instructions until those commands actually exist and CI recognizes them.

## 8. Evidence bundle and pass/fail contract

Every assessed run needs machine-readable output and a short human explanation. Proposed bundle location: `test-results/<runId>/`, uploaded as a GitHub Actions artifact. Existing drivers may keep their current filenames initially; a collector should copy them into the bundle without changing their content.

| Artifact | Required contents |
|---|---|
| `manifest.json` | Commit/images, environment and topology, tool versions, seed, fixture identities, selected cases, workload and deadline configuration |
| `results.json` | Per-case PASS/FAIL/BLOCKED/SKIPPED; expected/observed values; start/end and exit status |
| `attempts.jsonl` | Every logical operation and attempt, monotonic duration, safe correlation IDs, expected/actual outcome |
| `invariants.json` | Run-scoped before/after snapshots and reconciliation assertions; no credential data |
| `performance.json` | Normalised per-operation verdicts, counts/distributions, achieved load, observed concurrency and thresholds; derived from the recorded run, not a fabricated template |
| `k6-summary.json`, `k6-metrics.json.gz` | Native k6 summary plus bounded time-series output, including phase/scenario tags; schema tied to recorded k6 version |
| `timeline.jsonl` | Fault/restoration times, consumer/CDC readiness, retries/DLQ and pod/node observations |
| `screenshots/` and logs | Relevant UI states and redacted service/CI logs; traces on failure if implemented |
| `summary.md` | What passed, failed or was not exercised; reproducible command; deviations; issue/PR links |

Proposed manifest example, deliberately **not a result**:

```json
{
  "schemaVersion": 1,
  "runId": "assigned-at-execution",
  "commit": "full-sha-recorded-at-execution",
  "status": "NOT_RUN",
  "environment": "isolated-compose",
  "seed": 3219,
  "cases": ["E1", "E2", "C20", "W100", "R1", "R2", "R3", "R4", "R5"],
  "trafficPath": "gateway",
  "cdcMode": "real-user-order-credit",
  "expectedConcurrency": null,
  "observedConcurrency": null,
  "limitations": []
}
```

Use the same `runId` in safe structured log fields and evidence records. Cloud metrics use the shared `FriendOnCampus` namespace and bounded dimensions such as `Environment`, `Service` and `Queue`; per-order/user/run identifiers belong in logs or artifacts, not metric dimensions.

**Overall PASS requires every selected mandatory scenario to pass, its prerequisites to be verified, all invariant checks to pass, and required artifacts to exist.** A blocked mandatory scenario makes the result incomplete and nonzero; an optional skip must be visible. A green workflow that ran no meaningful workload is not evidence.

Link the exact Actions run and artifact to the matching GitHub issue. Include commit, dataset, environment, duration and measurement boundary in the wiki summary. Configure artifact retention long enough for assessment, subject to repository limits, and keep a durable sanitized summary; do not rely solely on expiring screenshots. No new test execution or passing result is claimed by this page.

## 9. Delivery plan: issues first, then bounded implementation

**Before Claude Code or another implementer changes code, create or update GitHub tasks first.** Search for existing issues and reuse them instead of making duplicate requirements. Each task needs scope, acceptance criteria, dependencies, owner and an evidence checklist; link its implementation PR and final run. The rows below are proposed tasks, not newly created issues.

| Task | Existing issue / scope | Done when |
|---|---|---|
| T1 Harness and report consistency | Reuse relevant CI/testing issue; create a scoped task only if absent | Local/CI realtime coverage is explicit; setup failure fails; skip counts are honest; manifests/artifacts collected |
| T2 Real-CDC lifecycle and realtime evidence | Link existing lifecycle/chat/notification issues | E1–E5 run from real business actions with persisted financial assertions; injected cases labeled |
| T3 Concurrency and recovery | [#64](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/64) and its existing implementation tasks | C20/W100/R1–R5 produce their required evidence; no replacement with the one-token k6 race |
| T4 k6 load profiles and manual CI | [#43](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/43), [#44](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/44), [#45](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/45), [#74](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/74), [#36](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/36), [#29](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/29), [#33](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/33) | Existing scripts repaired; bounded profiles/manual workflow; per-operation thresholds, isolated fixtures, reconciliation and k6 evidence including failures |
| T5 Evidence and operational drill | Link recovery/monitoring tasks and final regression [#66](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/66) | A bounded failure produces dashboard/log evidence, recovery assertions and a linked run summary |

The current issue metadata sets **11 November 2026 at 10:00 SGT** as the assessed implementation/evidence cutoff, earlier than the 13 November sprint end. A fresh two-to-three-week implementation is not available on 8 November. The practical order is:

1. **8 November:** inventory completed evidence and open defects; create/update the tasks; freeze the baseline and fixtures. Reuse working coverage before adding new tooling.
2. **9 November:** complete report/fixture gaps and run required CDC, realtime, C20/W100/recovery cases in parallel ownership streams. Fix concrete failures in small PRs.
3. **10 November:** run targeted requirement-load profiles, preserve all failures, freeze a release candidate and collect final evidence. Do not start infrastructure migrations or a new monitoring platform.
4. **Before the cutoff:** rerun checks affected by final changes, link the exact evidence and list unmet criteria honestly. A deadline does not turn unexecuted or failed cases into passes.

This schedule is an ordering plan, not a promise that every outstanding issue can be completed in three days. Assign tasks against actual team capacity. Defer optional extensions before reducing required issue assertions; report a partial deliverable explicitly if the remaining work cannot fit.

## Appendix A. Optional work after the required evidence

- Longer multi-hour soak runs and an additional browser engine.
- Arrival-rate capacity campaigns and representative mixed-user traffic after per-service baselines are sound.
- Repeat concurrency races across more seeds and topologies; one passing schedule is not a proof of all schedules.
- Multi-node stateless pod failover and carefully isolated node-drain tests; database/broker HA remains a separate architecture decision.
- Distributed tracing and automatic timeline joins across gateway, services, CDC and broker.
- Chaos frameworks or large-scale fault campaigns only if simpler controlled process tests become insufficient.

## Appendix B. Verification status and source index

| Work while writing this page | Status |
|---|---|
| Repository instructions, scripts, CI and relevant Credit implementation inspected | Original audit at `7f10ecc`; k6/package/CI rechecked at `d49e883` and unchanged |
| Existing wiki concurrency/recovery design and testing catalogue compared | Completed; historical results not reused as current evidence |
| Linked NFR issue criteria inspected | Completed |
| Unit/integration/system/performance tests executed for this page | **Not run** for the original page. Update of 9 November 2026: k6 smoke and load profiles were run locally (section 6); nothing else was executed for this update |
| Live AWS access, stress/fault injection, capacity measurement | **Not performed** |
| Implementation or GitHub issue creation | Not performed for the original page. Since then: issues #236 (open) and #237 (closed), pull request #252 for the k6 harness (T4, merged 9 November 2026), and issue #253 for the supplier load (open) |

Additional pinned sources: [package scripts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/package.json), [Compose isolation](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/docker-compose.test.yml), [matrix validator](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/scripts/ci/validate-test-matrix.mjs), [Credit event handler](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/services/credit-service/src/credits/events.ts), [Credit transaction service](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/services/credit-service/src/credits/service.ts), [Credit store](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/services/credit-service/src/credits/store.ts), [API E2E process harness](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/scripts/test-d2-e2e.ts), [k6 notes](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d49e8832d1dd1b96f36c599867e645500aa3c06d/tests/k6/README.md).
