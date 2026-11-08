<!--
AI Assistance Disclosure:
Tool: Codex (model: GPT-6), date: 2026-11-08
Scope: Repository-grounded design for system, concurrency, performance and recovery testing; no tests executed and no results claimed.
Author review: <to be completed by Reallyeasy1>
-->

# Automated System Testing and Evidence Design

> **Status: proposed implementation and verification plan.** Inspected `main` at [`7f10ecc`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/commit/7f10eccb57145e3df42f09aff6801b453d8742ce) on 8 November 2026. This page records existing test capabilities and the additional work needed. It is **not a passing test report**.

The goal is to demonstrate that a student can finish a real errand, concurrent users cannot corrupt its ownership or credits, and failures recover without duplicate effects. Performance evidence must also show the actual workload, environment and measured limits. A green unit-test job or a dashboard screenshot alone proves none of those things.

This design extends the current Node test runner, Playwright, k6, Docker Compose and GitHub Actions setup. Cloud validation targets the existing **ALB → Traefik → NGINX gateway → services on K3s/EC2** deployment. It requires no ECS migration, new test framework or new production database.

Related pages: [Testing and Evidence](Testing-and-Evidence), [Automated Concurrency and Recovery Suite Design](Automated-Concurrency-and-Recovery-Suite-Design), [Failed Asynchronous Message Recovery Design](Failed-Asynchronous-Message-Recovery-Design), and [Centralised Logging, Health Monitoring and Alerts Design](Centralised-Logging-Health-Monitoring-and-Alerts-Design). The existing concurrency page remains the detailed specification for issue [#64](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/64); this page connects that suite to browser tests, performance tests, CI and evidence collection.

**Quick navigation:** [Existing coverage](#1-what-exists-now) · [User journeys](#4-required-user-journeys) · [Concurrency](#5-concurrency-and-financial-correctness) · [Load and stress](#6-performance-acceptance-and-workload-profiles) · [Evidence bundle](#8-evidence-bundle-and-passfail-contract) · [Implementation tasks](#9-delivery-plan-issues-first-then-bounded-implementation)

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
| [k6 discovery](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/tests/k6/discovery-load.js) | Two-minute staged read workload, peak 150 virtual users; order/supplier queries; latency thresholds | Does not assert HPA/node scaling, representative dataset, achieved request concurrency or sustained issue-specific targets |
| [k6 claim race](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/tests/k6/order-claim-race.js) | Twenty one-shot requests, thresholds for one `200` and nineteen `409` responses | Reuses one courier token; may claim an existing open order; no financial reconciliation or isolated fixture cleanup |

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

### Existing project requirements

These limits come from the linked GitHub issues, not newly invented course requirements. Preserve each population and measurement boundary; a blended average cannot demonstrate them.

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

### Proposed bounded profiles

The durations, stress ceiling and recovery bounds below are **planning defaults**, not measured capacity or extra grading requirements. Service-specific acceptance limits above remain controlling.

| Profile | Proposed execution | Verdict and purpose |
|---|---|---|
| Smoke | 1–5 clients, 1 minute | Correct responses and complete fixtures before spending time on load |
| Requirement load | 1-minute warm-up; 5-minute steady period at the relevant 50/100 concurrency; 1-minute cooldown | Each endpoint/operation meets its linked issue threshold; zero financial invariant violations |
| C20/W100 | Exact manifests described above, fresh fixtures per run | All attempts accounted for and exact persisted-state invariants satisfied |
| Stress | Separate isolated run; step beyond the measured passing baseline in 25-client increments, 2 minutes per step; initial ceiling 150 clients or 10 minutes | Find saturation and recovery; threshold breach is recorded evidence of a limit, never a passing normal-load result |
| Short soak | 30 minutes at a proven sustainable level, initially 25 clients | No unbounded backlog, connection or memory growth; no invariant violation; compare first/last steady windows |
| Recovery under load | One named interruption under 5–10 clients, then restore | Correct post-recovery state and recorded convergence deadline; availability during the intentional fault is reported separately |

Run load generation outside the measured application node. Capture its CPU and resource limits too. A virtual user can be sleeping or waiting; **100 VUs is not proof of 100 in-flight requests or 100 requests/second**. Instrument observed in-flight concurrency. Use fixed-concurrency workers for requirement checks and, if needed later, arrival-rate scenarios for capacity characterization. Report offered and achieved rate and dropped iterations. [k6 workload model documentation](https://grafana.com/docs/k6/latest/using-k6/scenarios/concepts/open-vs-closed/)

Report p50/p95/p99, counts, actual throughput, timeouts and unexpected status codes per operation and measurement window. Keep warm-up separate. Preserve the full failed run, including setup/cleanup errors. Do not pool fast health checks with business operations or discard slow failures from the latency population.

Expected `409` conflicts belong to the correctness-race population. Normal valid-request load should use independent eligible fixtures so accidental contention does not hide errors. Configure expected status handling only within the explicit race scenario; never globally treat every `409` as success.

Stop stress early on an invariant violation, repeated OOM/restarts, low disk headroom, unexpected DLQ growth or loss of control of the load generator. Initial proposed infrastructure guardrails are less than 20% free data disk or more than 5% unexpected errors for 30 seconds. Record the stopping reason and retain the partial data. These are safety cutoffs, not a relaxation of the normal <1% error requirement.

### Repair the existing k6 scripts before using them as final evidence

| Current gap | Smallest correction |
|---|---|
| Claim race shares one courier and chooses existing feed data | Pre-create twenty distinct couriers and one run-owned open order; record dispatch times and persisted outcome; use the C20 harness for the exact issue requirement |
| Setup can continue after failed login or opening timeout | Abort with a clear failed prerequisite and nonzero exit |
| Discovery custom failure metric records only failed requests | Record one boolean success/failure sample per relevant request, with an explicit threshold and denominator |
| Current discovery mixes endpoint populations and lacks Supplier latency acceptance | Tag endpoints and attach their own thresholds and dataset counts |
| Existing scenario comments promise HPA scaling | Replace assertions of achieved scaling with actual timestamped pod/node observations in the run report |
| Status checks are mistaken for the whole verdict | Add thresholds or explicit assertions that fail the process; include invariant results and skipped/blocked status |

The current discovery script already has global p95 <800 ms and error <1% thresholds; those are script settings, not substitutes for the issue-specific workloads above. k6 checks require a threshold to affect overall success. [k6 checks](https://grafana.com/docs/k6/latest/using-k6/checks/) · [thresholds](https://grafana.com/docs/k6/latest/using-k6/thresholds/)

### Scaling evidence on the existing AWS architecture

For a cloud run, save starting/ending EC2 type/count, K3s node availability, pod requests/limits, replica counts, HPA configuration, ALB target health, database connections and RabbitMQ depth. Record the timeline of desired replicas, ready replicas, pending pods and node changes.

Passing latency at one replica proves that recorded capacity; it does not prove autoscaling. More pods on the same EC2 instance do not add host CPU or memory. If the workload does not trigger scaling, report **scaling not exercised**. A test that cannot start more pods due to memory pressure is useful evidence, not a reason to claim a successful scale-out from the HPA desired count alone.

Do not invent a multi-node failover claim from a Docker container restart. Shared PostgreSQL/RabbitMQ and the K3s control/data node remain separate availability concerns.

## 7. CI changes and supported commands

Keep current required PR checks. Add deterministic scenarios to existing categories, and synchronize the static workflow matrix whenever a script is added or renamed. Run `npm run ci:validate-tests` in those implementation changes.

| Execution tier | Proposed responsibility |
|---|---|
| Every PR | Existing suites plus deterministic new assertions; fix local aggregate/realtime parity |
| Release candidate | Full real-CDC lifecycle, C20/W100, required R1–R5 cases and evidence validation |
| Explicit performance run | Bounded k6 requirement profiles against an identified environment; one run at a time; always upload artifacts |
| Explicit destructive run | Isolated recovery/stress only; recorded target, maximum runtime and guaranteed teardown |

An additional manual performance workflow is **proposed and not present at the inspected commit**. Do not add expensive shared-cloud stress tests to every PR. Required deterministic tests must fail when prerequisites are unavailable; optional fault drills must display `NOT RUN` or `SKIPPED`, not inflate the pass count. Realtime UAT currently stores `skipped` separately but its printed total includes skipped cases; the consolidated report must correct that presentation.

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

The k6 executable is an external prerequisite, not supplied by `npm ci`. Its existing read-load command is `k6 run tests/k6/discovery-load.js`, with `TARGET_HOST` set to the chosen test gateway. Its current defaults and two-minute profile are not the proposed sustained requirement profile. The mutating claim script is not approved as a shared-demo command; first implement isolated fixtures and the corrections above.

Do not invent `npm run test:load`, `test:stress`, `test:reliability` or new runner flags in instructions until those commands actually exist and CI recognizes them.

## 8. Evidence bundle and pass/fail contract

Every assessed run needs machine-readable output and a short human explanation. Proposed bundle location: `test-results/<runId>/`, uploaded as a GitHub Actions artifact. Existing drivers may keep their current filenames initially; a collector should copy them into the bundle without changing their content.

| Artifact | Required contents |
|---|---|
| `manifest.json` | Commit/images, environment and topology, tool versions, seed, fixture identities, selected cases, workload and deadline configuration |
| `results.json` | Per-case PASS/FAIL/BLOCKED/SKIPPED; expected/observed values; start/end and exit status |
| `attempts.jsonl` | Every logical operation and attempt, monotonic duration, safe correlation IDs, expected/actual outcome |
| `invariants.json` | Run-scoped before/after snapshots and reconciliation assertions; no credential data |
| `performance.json` | Per-endpoint counts and distributions, offered/achieved load, real concurrency, thresholds and dropped work |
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
| T4 Correct and execute performance harness | [#43](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/43), [#44](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/44), [#45](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/45), [#74](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/74), [#36](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/36), [#29](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/29), [#33](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/33) | Isolated fixtures and exact boundaries; per-requirement report including failed limits |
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
| Repository instructions, current scripts, CI and relevant Credit implementation inspected | Completed at the pinned baseline |
| Existing wiki concurrency/recovery design and testing catalogue compared | Completed; historical results not reused as current evidence |
| Linked NFR issue criteria inspected | Completed |
| Unit/integration/system/performance tests executed for this page | **Not run** |
| Live AWS access, stress/fault injection, capacity measurement | **Not performed** |
| Implementation or GitHub issue creation | **Not performed** |

Additional pinned sources: [package scripts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/package.json), [Compose isolation](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/docker-compose.test.yml), [matrix validator](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/scripts/ci/validate-test-matrix.mjs), [Credit event handler](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/services/credit-service/src/credits/events.ts), [Credit transaction service](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/services/credit-service/src/credits/service.ts), [Credit store](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/services/credit-service/src/credits/store.ts), [API E2E process harness](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/scripts/test-d2-e2e.ts), [k6 notes](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/tests/k6/README.md).
