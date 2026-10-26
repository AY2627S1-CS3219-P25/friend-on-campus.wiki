<!--
AI Assistance Disclosure:
Tool: Codex (model: GPT-6), date: 2026-10-26
Scope: Adapted the isolated UAT runbook and historical evidence for GitHub Wiki; reconciled PR #194 and the 41-ID validator. Preserved initial failures and blocked live cases.
Author review: <to be completed by Reallyeasy1>
-->

**Read with:** [Claude handoff](Simulated-UAT-Plan-and-Claude-Code-Handoff) · [56 scenarios](Simulated-UAT-Test-Scenarios) · [Findings](Simulated-UAT-Findings-and-Follow-up).

**Publication update:** setup/source reconciliation uses main [`d2f750b`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/commit/d2f750baa18bce4baaffe38179e56817625182d4), including PRs #194 and #196. The browser-result validator below now expects **41 IDs**, including `UO0`. Commands are instructions, not executed results. No new runtime checks were run while publishing this page.

**Artifact availability:** historical raw logs, JSON and ZIP were supplied in the original local UAT export and are not uploaded to this wiki. References marked “original local export” identify that package only. If Claude cannot access it, preserve the reported summary with that provenance and generate fresh evidence in a new run; never reconstruct missing logs as though they were captured.

**Historical run baseline:** [`f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/commit/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96), inspected 26 October 2026 (SGT). Read [execution results](Simulated-UAT-Environment-and-Evidence#historical-execution-record) for the actual run record. A command below is not evidence that it ran.

## Historical authoring environment: ENV-01

| Item | Observed state | Consequence |
|---|---|---|
| Node / npm | 24.22.1 / 11.9.0 | Meets the repository's Node >=22.3 requirement |
| Dependency installation | `npm ci --ignore-scripts --offline --no-audit --no-fund` succeeded: 470 packages | Install scripts were intentionally skipped; generated Prisma clients are a separate preparation step |
| Prisma generation and checks | Root session owns execution and records outcomes in the results document | Do not infer successful generation, typecheck or unit tests from dependency installation |
| Docker / PostgreSQL / RabbitMQ | No runnable Docker, PostgreSQL or RabbitMQ environment available | Integrated application journeys, real persistence, CDC and broker recovery are blocked in this environment |
| Frontend-only execution | May be attempted separately if the runtime/browser can reach the served app | Page rendering or unavailable-API behaviour does not establish authenticated end-to-end success |

The setup checklist below was source-inspected, not executed. The historical supporting checks are recorded at the end of this page. Claude must run a new preflight in its own environment; ENV-01 describes the earlier authoring host and is not automatically a blocker on another host.

## What each verification layer establishes

| Layer | Existing command | Required environment | Evidence boundary |
|---|---|---|---|
| Test configuration | `npm run ci:validate-tests` | Node, repository files | Script/CI coverage consistency only |
| Types and lint | `npm run typecheck`; `npm run lint` | Installed dependencies; generated Prisma clients for typecheck | Static correctness; no user journey executed |
| Unit tests | `npm run test:unit` | Node, dependencies, generated clients; loopback sockets for selected route/hub tests | Fake stores/module mocks; not real database, broker or browser acceptance |
| Database tests | `npm run test:integration` | Migrated disposable PostgreSQL databases, suite-specific variables | Persistence assertions; not complete user journeys |
| Messaging tests | `npm run test:messaging` | PostgreSQL, RabbitMQ, dedicated Credit CDC for the Order saga suite | Selected transport/recovery cases; each fixture's actual path matters |
| Acceptance drivers | `npm run test:acceptance` | Healthy complete stack | API, synthetic-event Notification and real-CDC checks |
| API E2E | `npm run test:e2e:api` | Seeded PostgreSQL and free selected User/Supplier ports | Driver starts its own User/Supplier processes |
| Browser UAT | `npm run test:e2e:ui` | Complete stack, Chromium, Playwright and direct broker access | Rendered UI checks; requires inspection of JSON, not just exit status |
| All categories | `npm test` | Docker engine, Compose, Node and dependencies | Orchestrates isolated infrastructure, all categories, browser setup and teardown |
| System subset | `npm run test:e2e` | Same infrastructure | API E2E followed by browser UAT; excludes the acceptance chain |

At this baseline, unit scripts exist for all six services and student-app. There are eleven workspaces: six services, two apps and three packages. Older README/reference counts mentioning five services or ten workspaces are stale. The aggregate runner checks `docker info` before unit tests; use the direct `test:unit` command when Docker is unavailable.

## Full isolated run on a capable host

Use a clean checkout of the intended commit. Do not import shared application data or an existing production/development `.env`. A human configures any required local placeholders privately; never read or print an existing `.env` or publish credentials. The aggregate runner generates its own temporary JWT key pair in memory.

Prerequisites:

- Node >=22.3 and npm.
- A running Docker engine and Compose supporting the `!reset` and `!override` tags in `docker-compose.test.yml`.
- Access to the locked npm packages, container images and Chromium download, or preloaded equivalents.
- Permission to create and remove this run's disposable containers, databases and volumes.

From the repository root, in Bash:

```bash
# AI-generated (edited by Codex)
set -euo pipefail
export UAT_RUN_ID="uat-$(date -u +%Y%m%dT%H%M%SZ)-$$"
export UAT_EVIDENCE="$PWD/test-results/$UAT_RUN_ID"
mkdir -p "$UAT_EVIDENCE"

git rev-parse HEAD > "$UAT_EVIDENCE/commit.txt"
git status --short > "$UAT_EVIDENCE/working-tree.txt"
node --version > "$UAT_EVIDENCE/node-version.txt"
npm --version > "$UAT_EVIDENCE/npm-version.txt"
docker version > "$UAT_EVIDENCE/docker-version.txt"
docker compose version > "$UAT_EVIDENCE/compose-version.txt"

npm ci
npm run ci:validate-tests
npm run typecheck
if npm test 2>&1 | tee "$UAT_EVIDENCE/full-suite.log"; then
  UAT_SUITE_EXIT=0
else
  UAT_SUITE_EXIT=$?
fi
printf '%s\n' "$UAT_SUITE_EXIT" > "$UAT_EVIDENCE/full-suite-exit.txt"
```

Preparation stops on the first failure. The suite status is captured explicitly so its evidence remains available; inspect it before continuing. The final recorded status covers the suite, not preceding commands. Existing dependency installations do not need reinstalling during the same unchanged run. If `npm ci --ignore-scripts` was used, explicitly generate clients before typechecking/tests:

```bash
# AI-generated (edited by Codex)
npm run db:generate --workspaces --if-present
```

For only API E2E plus browser UAT, use this alternative **instead of** the full `npm test` command:

```bash
# AI-generated (edited by Codex)
if npm run test:e2e 2>&1 | tee "$UAT_EVIDENCE/system-suite.log"; then
  UAT_SUITE_EXIT=0
else
  UAT_SUITE_EXIT=$?
fi
printf '%s\n' "$UAT_SUITE_EXIT" > "$UAT_EVIDENCE/system-suite-exit.txt"
```

This invokes `node scripts/ci/run-all-tests.mjs --system-only`. `--system-only` is the runner's only supported flag. Do not invent filters such as `--uat-only` or assume this subset includes the acceptance drivers.

### Isolation provided by the existing runner

The runner uses a unique `foc-test-<pid>-<timestamp>` project, both Compose files, available loopback ports, generated JWT keys and explicit endpoint overrides. It creates disposable integration, messaging, migration and seed databases. It starts a dedicated Credit CDC connector for the Order messaging suite and verifies that its replication slot is active and streaming.

For system tests, it starts the complete stack, runs acceptance when requested, stops User/Supplier before the API E2E driver starts its own processes, then restarts those services and the gateway before browser UAT. It installs Chromium if needed. Its `finally` cleanup removes only the named test project's containers and volumes.

The runner does **not** leave the application running for subsequent persona exploration. Its 41 declared browser checks at the publication snapshot (40 at the original baseline) do **not** execute the 56 scenarios in [the UAT scenario catalogue](Simulated-UAT-Test-Scenarios). Those scenarios need a separately retained, isolated stack and an explicit result record per case.

### Retaining a stack for the 56 persona scenarios

The following is a preparation checklist tied to the existing runner's actual setup. It is not an additional implemented command, and it has not been executed in ENV-01. Use a capable host; keep all generated values in the launching process's environment rather than printing keys or copying an existing `.env`.

1. **Use a dedicated clean checkout without application `.env` files.** Do not remove another checkout's files to achieve this. Record the commit and working-tree status. Install the locked dependencies and generate clients as above.
2. **Choose a unique project name**, for example `foc-uat-<pid>-<timestamp>`, following the runner's `projectName` construction. This name must be carried into every subsequent Compose invocation, including failure injection and cleanup.
3. **Allocate five available loopback ports.** Reuse the behaviour of `reserveAvailablePort()` / `selectAvailablePorts()` in [the pinned runner, lines 52–85](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/scripts/ci/run-all-tests.mjs#L52-L85): bind Node `net.createServer()` to `127.0.0.1` with port `0`, retain each reservation until all five are chosen, then close them immediately before launching Compose. Set the resulting **`TEST_GATEWAY_PORT`, `TEST_POSTGRES_PORT`, `TEST_RABBITMQ_PORT`, `TEST_USER_PORT`, `TEST_SUPPLIER_PORT`** variables. A port may be claimed between reservation release and startup; if binding fails, select another set rather than stopping an unrelated listener.
4. **Generate a fresh Ed25519 key pair in the same local launching process**, following [runner lines 87–95](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/scripts/ci/run-all-tests.mjs#L87-L95). Use `generateKeyPairSync('ed25519')`; export the private key as DER/PKCS8 and the public key as DER/SPKI, then encode each with `toString('base64url')`. Pass them as **`JWT_PRIVATE_KEY`** and **`JWT_PUBLIC_KEY`** in the child environment, with `JWT_ISSUER=friend-on-campus-user-service` and `JWT_AUDIENCE=friend-on-campus-services`. Do not log the environment or key values.
5. **Launch Compose using that environment and the explicit project name.** The exact argument shape is `docker compose --project-name <unique-project> -f docker-compose.yml -f docker-compose.test.yml up --build -d --wait --wait-timeout 300`. This is the same pair of files and startup operation used by `composePrefix` and `runSystemSuites()`. The dedicated checkout avoids loading a pre-existing `.env`; no default project or fixed `campuserrand-*` container name should be used. Confirm the selected project's resources and loopback mappings before testing.
6. **Derive the driver URLs from those selected ports**, following [runner lines 96–109](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/scripts/ci/run-all-tests.mjs#L96-L109): `GW=http://127.0.0.1:<gateway>`, `ADMIN_URL=<GW>/admin/`, `USER_DIRECT=http://127.0.0.1:<user>`, `SUP_DIRECT=http://127.0.0.1:<supplier>`, and `WS_URL=ws://127.0.0.1:<gateway>/ws/`. Set `AMQP_URL` and `CREDIT_AMQP_URL` privately using the selected RabbitMQ port, the local test publisher identities and the `campus` vhost. Browser navigation uses `GW`, not the apps' unexposed container ports.
7. **Verify the business preconditions in the phase table below**, including a fresh registration/welcome grant and a new errand reaching `OPEN`. Then run the 56 scenarios against this retained stack, recording PASS/FAIL/BLOCKED/NOT RUN independently of the existing 41-check driver at this snapshot. Keep separate browser contexts for each actor.
8. **Preserve sanitized evidence, then clean up only this project.** Use the same explicit `--project-name` and both `-f` arguments with `down -v --remove-orphans`, after checking the project's identity. Do not attach the aggregate runner's automatic cleanup while interactive testing is still in progress. Discard the temporary keys and dispose of only this run's fixtures and volumes.

This checklist uses existing startup mechanisms without adding an application script. For a repeatable automated launch, the existing runner's setup functions provide the implementation reference; its automatic suite execution and `finally` teardown must not be mistaken for an interactive retained-stack mode.

## Standalone drivers against a retained test stack

Prepare the gateway, both frontend apps, User, Supplier, Order, Credit, Notification and Chat services, PostgreSQL, RabbitMQ and User/Order/Credit CDC. Apply the committed migrations and normal seed routines. No direct state editing is needed to create normal persona fixtures.

Use the repository's current RabbitMQ definitions and permissions. The Notification driver and part of browser UAT publish synthetic events directly to `campus.events`; a reachable AMQP port alone is insufficient. The configured Order publisher must have permission to publish the tested `order.*` events, and the Credit publisher must have permission for `credit.*` receipts in the correct `campus` vhost. The test-only `credit_test` identity is for dedicated `credit-test.*` resources; it is not a substitute for the application's publishers. Do not expand shared broker permissions to make a test pass.

| Driver | Environment variables actually read | Defaults / evidence |
|---|---|---|
| `uat-d2-api.mjs` | `GW`, `USER_DIRECT`, `SUP_DIRECT`, `UAT_OUT` | Gateway `http://localhost`; direct ports 8001/8002; JSON `test-results/uat-d2-api-results.json` |
| `uat-d2-ui.mjs` | `GW`, `ADMIN_URL`, `AMQP_URL`, `SHOTS`, `UAT_OUT` | Admin at `GW/admin/`; JSON `test-results/uat-d2-ui-results.json`; screenshots `test-results/screenshots/` |
| `uat-notifications.mjs` | `GW`, `WS_URL`, `AMQP_URL`, `CREDIT_AMQP_URL` | WS at gateway `/ws/`; stdout results; no `UAT_OUT` or `SHOTS` support |
| `uat-cdc.mjs` | `BASE_URL`, `GW`, `CDC_TIMEOUT_MS`, `UAT_OUT` | `BASE_URL` takes precedence; 60,000 ms default polling deadline; JSON `test-results/uat-cdc-results.json` |

Explicitly set endpoints for the selected isolated project. Changing `GW` does not change `AMQP_URL`. Set both publisher URLs: the Notification driver's fallback for `CREDIT_AMQP_URL` only replaces the default Order username/password substring and may be wrong for custom credentials.

After privately setting `GW`, `USER_DIRECT`, `SUP_DIRECT`, `AMQP_URL` and `CREDIT_AMQP_URL` to that test stack, the existing driver commands are:

```bash
# AI-generated (edited by Codex)
set -euo pipefail
: "${UAT_EVIDENCE:?Set the run-specific evidence directory}"
: "${GW:?Set the isolated gateway URL}"
: "${USER_DIRECT:?Set the isolated User Service URL}"
: "${SUP_DIRECT:?Set the isolated Supplier Service URL}"
: "${AMQP_URL:?Set the isolated Order publisher URL}"
: "${CREDIT_AMQP_URL:?Set the isolated Credit publisher URL}"
export GW USER_DIRECT SUP_DIRECT AMQP_URL CREDIT_AMQP_URL
export ADMIN_URL="$GW/admin/"
# Set WS_URL explicitly if the gateway has a nonstandard WebSocket route.

UAT_OUT="$UAT_EVIDENCE/api.json" node scripts/uat/uat-d2-api.mjs \
  2>&1 | tee "$UAT_EVIDENCE/api.log"
node scripts/uat/uat-notifications.mjs \
  2>&1 | tee "$UAT_EVIDENCE/notifications.log"
BASE_URL="$GW" UAT_OUT="$UAT_EVIDENCE/cdc.json" node scripts/uat/uat-cdc.mjs \
  2>&1 | tee "$UAT_EVIDENCE/cdc.log"
SHOTS="$UAT_EVIDENCE/screenshots" UAT_OUT="$UAT_EVIDENCE/ui.json" \
  npm run test:e2e:ui 2>&1 | tee "$UAT_EVIDENCE/ui.log"
```

Run each command after the preceding preparation/readiness check succeeds; record its exit status separately. Do not export one shared `UAT_OUT` for the entire acceptance chain: drivers would overwrite each other's reports. A top-level crash can also prevent a report from being written; a missing report is not a pass.

The declared source coverage is 63 API checks, 41 browser checks (including the merged UO0 preflight), 22 Notification checks and seven CDC checks. These numbers describe this commit's drivers, not observed results. Notification synthetic events and browser notification injections do not prove that Order/Credit production paths emitted those events. The CDC driver uses actual HTTP business operations and verifies real grant/reservation/refund outcomes.

### Mandatory browser-result validation

The current browser driver catches individual failures and writes JSON without setting a failing process exit status. Therefore, validate the report even when the command exits zero. For the aggregate runner's default output:

```bash
# AI-generated (edited by Codex)
node --input-type=module <<'JS'
// AI-generated (edited by Codex)
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';
const report = 'test-results/uat-d2-ui-results.json';
const rows = JSON.parse(readFileSync(report, 'utf8'));
const expected = [
  'UA1','UA2','UA3','UA4','UA5','UA6','UA7','UA8',
  'UA9','UA10','UA11','UA12','UA13','UA14','UA15','UA16',
  'UM1','UM2','UM3','US1','US1A','US2','US3','US4','US5',
  'US6','US7','US8','US9','UD1','UD2','UD3','UD4','UD5',
  'UO0','UO1','UO2','UO3','UO4','UO5','UO6',
];
assert.ok(Array.isArray(rows), 'Missing result array');
assert.deepEqual(rows.map(row => row.id).sort(), expected.sort(),
  'Missing, duplicate or unexpected checks; verify the intended commit');
const failures = rows.filter(row => row.pass !== true);
for (const row of failures) console.error(`${row.id}: ${row.name}`);
assert.equal(failures.length, 0, 'Browser UAT contains failed checks');
console.log(`${rows.length}/${rows.length} recorded browser checks passed`);
JS
```

For standalone execution, change `report` to that run's `ui.json`. Verify the report timestamp/run manifest so an old passing file cannot satisfy a new run. This validation does not fix the driver or expand its coverage. At the publication snapshot, UO0 verifies at least 8 available credits for the two lifecycle fixtures. If it fails, UO1–UO6 contain failed records with a skipped-after-UO0 detail. Classify the prerequisite and dependent checks honestly; do not reset a shared credit database or treat reseeding as a refill.

## Fixture accounts and phase ordering

The following credentials are **documented local seed fixtures only**, intended for a newly isolated test stack:

| Role | Email | Test-only password | Intended use |
|---|---|---|---|
| Administrator | `admin@nus.edu.sg` | `Password123!` | Directory/user/order administration |
| Alice | `alice@u.nus.edu` | `Password123!` | Requester or student journey |
| Bob | `bob@u.nus.edu` | `Password123!` | Courier or second student journey |

Never try these against shared or production deployments. The seeded accounts are convenient for existing scripts, but independent persona scenarios should use run-scoped accounts and separate browser contexts. Add a third student for unrelated-user access checks. Record fixture IDs and descriptions without recording session secrets.

| Phase | Entry check | Observable completion condition |
|---|---|---|
| Infrastructure | Correct project, port mappings, empty disposable state | PostgreSQL/RabbitMQ readiness; services start with committed schemas |
| Identity and initial credit | Fresh account registered and logged in | Correct user identity; wallet and one welcome grant observed through the real pipeline |
| Directory | Active supplier exists and is selectable | UI choice resolves to the intended current supplier |
| Post errand | Requester baseline balance recorded | `202 PENDING` followed by `OPEN`; wallet reservation and one matching hold |
| Courier lifecycle | Distinct authenticated courier | Accept, pickup, deliver and requester confirmation persist expected states |
| Settlement/refund | Terminal Order state observed | Actual wallet/ledger receipt matches the expected delta; Order state alone is insufficient |
| Notifications/chat | Relevant participants and lifecycle state | Intended recipient, actual content, unread/history behaviour and access rules observed |
| Recovery | Healthy baseline and evidence captured | Restored business operation plus no duplicate committed effect |

Sample orders can reserve seed-account funds. Do not assume Alice or Bob still has exactly 100 available credits. Record initial balances, escrow and ledger state, then check deltas. Create lifecycle fixtures through supported UI/API actions; a directly edited database row cannot establish success of the preceding user journey.

Begin with one requester/courier pair and one errand at a time. Use the existing 1440×900 desktop and 390×844 mobile viewports as repeatable starting points. The normal persona pass is low load; two-user competing actions are a separate case. Issue #64's 20-courier race and exact 100-attempt workload are separate reliability coverage and must not be claimed from this smaller UAT exercise.

## Failure injection, evidence and cleanup

Use only the dedicated UAT environment. For every interruption record the precondition, exact component/client affected, injection time, observed failure, restoration time and final business state. Distinguish an actual process kill or broker outage from a mocked exception. Socket reconnection alone does not prove history recovery; check REST/history and duplicate effects. A lost Order-creation response does not establish safe resubmission because that operation has no idempotency-key contract at this baseline.

The existing Credit messaging suite has a real commit-before-ACK worker-kill case for a grant. The Order messaging suite uses real Credit CDC but manually relays Order outbox records. Those paths must be labelled accurately. Do not stop PostgreSQL, RabbitMQ or services belonging to any other project.

Preserve evidence before cleanup: run manifest, exact commit, working-tree state, commands, timings, actual outcome counts, screenshots, traces where captured, and relevant sanitized logs. Keep raw local logs private until checked for tokens, cookies, passwords, connection strings and personal records. `/health`, a successful build or a green process exit is not an acceptance verdict.

For a manually retained project, inspect its recorded project name and resources before using project-qualified teardown. Delete only its disposable fixtures/volumes. Never reset shared or production databases, purge their broker queues, or use a global Docker prune. If preparation or access is unavailable, mark dependent scenarios **BLOCKED** and preserve runnable instructions; do not invent results.

## Source references

- [Root commands and seed accounts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/README.md)
- [Workspace scripts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/package.json)
- [Isolated runner](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/scripts/ci/run-all-tests.mjs) and [Compose overrides](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/docker-compose.test.yml)
- [Full stack](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/docker-compose.yml) and [RabbitMQ definitions/ACLs](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/docker/rabbitmq/definitions.json)
- [CDC readiness check](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/scripts/ci/wait-for-cdc.mjs)
- [API driver](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/scripts/uat/uat-d2-api.mjs), [browser driver](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/scripts/uat/uat-d2-ui.mjs), [Notification driver](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/scripts/uat/uat-notifications.mjs), [CDC driver](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/scripts/uat/uat-cdc.mjs)
- [Credit messaging tests](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/services/credit-service/tests/messaging.integration.test.ts) and [Order saga messaging tests](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/services/order-service/test/reservation.messaging.test.ts)
- [Existing testing reference](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/docs/development/testing-strategy.md): some service counts and driver variables predate this baseline.


## Historical execution record

Run ID: `uat-20261026-f046d97`. Source: `f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96`. Date: 26 October 2026, SGT. All timestamps in raw command JSON are UTC with an explicit offset; add eight hours for SGT.

**No integrated application journey was executed. All 56 proposed live cases are BLOCKED by ENV-01.** Source inspection and automated unit/type checks were performed. No human participant session, mock post-task interview, rendered application screenshot, live API/DB transaction, actual CDC recovery drill or browser trace was collected. The package's hypothetical persona feedback is not an execution result.

## Environment and preparation

Environment preflight (original local export: `evidence/environment-preflight.json`) records Node `v24.22.1`, npm `11.9.0` and absence of Docker, PostgreSQL, RabbitMQ and Chromium executables in the execution shell. No separate isolated application endpoint was supplied. Installing npm dependencies cannot replace these runtime services. No shared deployment was selected or probed for credentials.

An isolated Git worktree was created at the verified main commit. `npm ci --ignore-scripts --offline --no-audit --no-fund` installed 470 locked packages successfully. `npm run db:generate --workspaces --if-present` then generated the six service Prisma clients successfully (generation log (original local export: `evidence/prisma-generation.log`)). These are dependency/generated preparation steps; no package manifest, lockfile, application source or configuration changed.

## Actual supporting checks

| Check | Actual outcome | Duration | Evidence |
|---|---|---|---|
| `npm run ci:validate-tests` | PASS, exit 0: 17 workspace suites and 3 system commands consistent | 3.027 s | log (original local export: `evidence/test-matrix.log`), record (original local export: `evidence/test-matrix.json`) |
| `npm run test:unit` initial run | FAIL, exit 1: 367 tests, 366 pass, 1 fail, 0 skipped | 90.823 s | log (original local export: `evidence/unit-tests.log`), record (original local export: `evidence/unit-tests.json`) |
| `npm run typecheck` initial run | BLOCKED by the recording harness's 180 s time budget, no completed aggregate verdict | 180.552 s | log (original local export: `evidence/typecheck.log`), record (original local export: `evidence/typecheck.json`) |
| Notification workspace unit rerun | PASS, exit 0: 68/68, 0 skipped; run separately without concurrent typechecking | 7.868 s | log (original local export: `evidence/notification-recheck.log`), record (original local export: `evidence/notification-recheck.json`) |
| `npm run typecheck` separate rerun | PASS, exit 0 across all 11 workspaces | 104.374 s | log (original local export: `evidence/typecheck-recheck.log`), record (original local export: `evidence/typecheck-recheck.json`) |

The initial aggregate unit run and typecheck ran concurrently. The reruns ran sequentially. No test or application code was changed between attempts. The successful isolated Notification rerun establishes that its failure did not reproduce in that attempt; it does not erase the initial failure or prove that the aggregate run was green. The underlying cause was not conclusively diagnosed.

### Initial unit totals by workspace

| Workspace | Tests | Pass | Fail | Boundary |
|---|---:|---:|---:|---|
| Student app | 19 | 19 | 0 | Pure logic/mocked tests, not rendered browser tasks |
| Chat | 36 | 36 | 0 | Unit/local socket boundary, not full service stack |
| Credit | 22 | 22 | 0 | Fake-store business assertions, not PostgreSQL accounting |
| Notification | 68 | 67 | 1 | Unit/local socket boundary |
| Order | 60 | 60 | 0 | Fake repository/service/HTTP boundary |
| Supplier | 49 | 49 | 0 | Mocked persistence/service boundary |
| User | 113 | 113 | 0 | Mocked persistence/service boundary |
| **Total** | **367** | **366** | **1** | **Not a live UAT success rate** |

### Verification finding V-01: Notification authentication timeout

The failing test was `pushes a notification to every socket of its user and to nobody else` in [Notification hub tests](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/notification-service/test/hub.test.ts). It timed out waiting for `AUTH_OK` at the three-client authentication wait. The fixture uses a 150 ms authentication timeout; the helper waits up to 10 seconds for the expected frame. This is a timing-sensitive test setup, but the precise reason for the missed frame was not instrumented in this run. The isolated workspace rerun passed all 68 checks.

Treat V-01 as a verification reliability concern. If it recurs on the team's normal host, capture socket-close codes and timing under the same workload before deciding whether the fixture or production path needs change. No user-visible Notification failure or production outage is asserted here.

## Live scenario results

| Journey | Planned cases | Pass | Fail | Blocked | Not Run |
|---|---:|---:|---:|---:|---:|
| A — Onboarding | 7 | 0 | 0 | 7 | 0 |
| B — Posting | 7 | 0 | 0 | 7 | 0 |
| C — Fulfilment | 7 | 0 | 0 | 7 | 0 |
| D — Credits | 7 | 0 | 0 | 7 | 0 |
| E — Notifications | 7 | 0 | 0 | 7 | 0 |
| F — Administration | 7 | 0 | 0 | 7 | 0 |
| G — Failure recovery | 7 | 0 | 0 | 7 | 0 |
| H — Chat | 7 | 0 | 0 | 7 | 0 |
| **Total** | **56** | **0** | **0** | **56** | **0** |

The scenario result records (original local export: `evidence/scenario-results.json`) contain one entry per specification (original local export: `scenarios.json`), with actual result “Not executed: ENV-01”, no invented artifacts and no claimed timings. Execution coverage is 0/56. A pass rate is **N/A**, not 0% or 100%, because no live cases were attempted.

Database integration, messaging, migration/seed, acceptance, API E2E and browser E2E commands were not run: their prerequisites were unavailable. The 20-courier/100-credit-operation suite in issue #64 was not run. Neither simulated event publishing nor source inspection is presented as real pipeline evidence. Real participant usability, screen-reader output, mobile layout, latency, reconnection and financial outcomes remain unverified.

## Findings and historical evidence

The [findings register](Simulated-UAT-Findings-and-Follow-up) contains 11 STATIC candidates/hypotheses. These have source references and reproduction instructions, not live UAT failure IDs. In addition, issue #195 reports another author's four-client run and PR #196 reports 14/14 checks twice on its branch. Those are attributed external reports only: their git-ignored driver was not present or executed here, and that PR was outside the pinned baseline. PR #196 is now merged into the publication snapshot; its reported results remain attributed historical evidence, not a new run by this handoff author.

Older wiki acceptance totals refer to earlier commits. The browser driver at this historical run declared 40 checks; the publication snapshot declares 41 checks after PR #194. The driver can exit zero despite failed JSON rows. The [runbook](Simulated-UAT-Environment-and-Evidence) therefore validates result identities and pass flags explicitly. A current green CI indicator was not substituted for this missing execution evidence.

## Evidence inventory and next run

Read run-manifest.json (original local export: `evidence/run-manifest.json`), check-results.json (original local export: `evidence/check-results.json`), the command logs above, GitHub discovery (original local export: `evidence/github-discovery.json`) and the scenario result file. That earlier task changed only local documentation and its usage record; it made no external GitHub writes. This later publication task adds the wiki handoff and navigation, without executing new tests.

On a capable host, follow [page 05](Simulated-UAT-Environment-and-Evidence), retain a dedicated isolated stack for the new persona cases, and execute the essential requester/courier/admin paths first. Record new outcomes in a new run directory. Reproduce the candidate findings with controlled fixtures, and validate understanding with real participants before asserting learnability or adoption readiness. Preserve this blocked run and its initial failing check as historical evidence.
