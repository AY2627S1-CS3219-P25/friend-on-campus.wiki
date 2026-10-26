<!--
AI Assistance Disclosure:
Tool: Codex (model: GPT-6), date: 2026-10-26
Scope: Published the requested simulated UAT handoff, bounded Claude Code instructions and evidence rules; reconciled merged PRs #194/#196. No human research, live UAT or application implementation claimed.
Author review: <to be completed by Reallyeasy1>
-->

**Purpose:** give Claude Code an executable, evidence-based UAT assignment for Friend-on-Campus. Start with the prompt below, then use the three companion pages. The assignment is to inspect, test and document the existing product; application fixes require a separate instruction.

**Status:** prepared for execution. The earlier run could not launch the integrated application: **0 of 56 live scenarios executed, 56 BLOCKED, pass rate N/A**. Eight personas are synthetic. No human interviews or satisfaction scores were collected.

## Start here

| Page | Use it for |
|---|---|
| This page | Claude instructions, scope, personas, deliverables and completion rules |
| [Test scenarios](Simulated-UAT-Test-Scenarios) | All 56 cases, with actors, preconditions, actions, expected results and evidence requirements |
| [Environment and evidence](Simulated-UAT-Environment-and-Evidence) | Isolated setup, existing commands, retained-stack checklist, result validation and historical checks |
| [Findings and follow-up](Simulated-UAT-Findings-and-Follow-up) | Ten source-based candidate defects, one usability hypothesis and bounded recommendations for review |

These pages contain the operational handoff. The previous `docs/uat/` package was prepared locally and is **not assumed to exist on GitHub main**. Claude should reuse it if it is present in the working tree; otherwise create the requested documentation from these wiki pages. Links to unpublished local JSON and logs are deliberately not presented as GitHub artifacts.

## Version and evidence boundaries

| Record | Source | Meaning |
|---|---|---|
| Original inspection and supporting command run | [`f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/commit/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96), 26 October 2026 | Historical static findings, unit/type checks and 56 blocked live cases |
| Publication reconciliation | [`d2f750baa18bce4baaffe38179e56817625182d4`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/commit/d2f750baa18bce4baaffe38179e56817625182d4), 26 October 2026 | Latest fetched main when publishing; source inspected, no new runtime run |
| Claude's next run | Full SHA and clean/dirty state recorded at execution | A new evidence set; it cannot inherit the earlier checks as proof of its own result |

[PR #194](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/pull/194) and [PR #196](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/pull/196) are merged into the publication snapshot. The open-PR search returned none at publication time; refresh that search when starting work.

- **Browser driver:** #194 adds `UO0`, a seed-wallet credit preflight. The declared browser catalogue is now **41 checks**, including `UO0` through `UO6`. When `UO0` fails, the lifecycle checks are recorded as failed/skipped-after-preflight; they must not count as passes. Re-seeding does not replenish an existing wallet.
- **Feed:** #196 adds a visible-tab 15-second refresh and focus/visibility reconciliation. Verify the rendered list after another actor posts without requiring manual navigation. Polling does not remove the first-100-orders limit.
- **Chat:** #196 adds browser offline handling, visible open-thread history reconciliation every 30 seconds and on focus/visibility, and timestamp wrapping. These are implemented paths to test, not observed passes here.
- **Remaining Chat concern:** `useChat.ts` still describes a pending send on socket close as “your message was not sent,” even when persistence may have succeeded. Retry correlation still does not provide persisted deduplication. **FIND-03 remains a candidate to reproduce.**

## Claude Code prompt

Copy this entire block into Claude Code in the repository. It retains the selected UAT-only scope and does not add an issue-creation step.

```text
Work in AY2627S1-CS3219-P25/friend-on-campus. Carry out the simulated UAT
assignment documented in the GitHub wiki:
https://github.com/AY2627S1-CS3219-P25/friend-on-campus/wiki/Simulated-UAT-Plan-and-Claude-Code-Handoff

Read that page and its three companions:
- Simulated-UAT-Test-Scenarios
- Simulated-UAT-Environment-and-Evidence
- Simulated-UAT-Findings-and-Follow-up

The objective is to produce credible acceptance evidence and a usable report
for the existing student app and admin portal. Do the feasible work end to
end. Do not merely describe a plan or invent a successful run.

1. Inspect and reconcile before testing.
Read AGENTS.md, CLAUDE.md, README.md, docs/, package scripts, CI/test runner,
relevant wiki pages and current issues/PRs. Follow repository disclosure and
usage-log rules. Record the exact tested SHA, branch and working-tree state.
Preserve unrelated work. Do not read, print or commit .env files or secrets.
Code establishes current implementation; distinguish it from requirements,
proposals and historical documentation. Flag conflicts rather than silently
turning a proposal into an acceptance requirement.

The original UAT inspection used f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96.
The wiki was reconciled with main d2f750baa18bce4baaffe38179e56817625182d4,
which includes merged PRs #194 and #196. Inspect changes since that snapshot.
Do not repeat their implemented changes as new work. In particular, verify
UO0 and the current browser check IDs, Feed polling, offline Chat handling,
open-thread history reconciliation and long-message timestamp layout.

2. Prepare the documentation and test records.
Reuse docs/uat/ if it exists. Otherwise create the eleven Markdown documents
listed in the handoff's deliverables table, based on the wiki material and
verified repository facts. Keep eight explicitly synthetic personas and all
56 stable case IDs UAT-A01 through UAT-H07. Write scenarios.json with the
full case specifications and a separate result file for this new run.
Do not fabricate the old export's raw logs if they are unavailable.
Preserve the historical 56-BLOCKED record and initial failed check as history.
New unattempted cases start NOT RUN; use BLOCKED only with a specific missing
prerequisite. Record source or expectation updates without renumbering cases.

3. Establish an isolated runtime.
Inspect available tools and run the environment preflight. Use the existing
Compose/test runner conventions, locked dependencies, committed migrations,
fresh temporary signing keys, unique project/resources and loopback ports.
Use disposable synthetic users in independent browser contexts: requester,
courier, competing courier, unrelated student and administrator. Record actual
initial wallets; never assume an old seed account still has 100 credits.
Use normal UI/API lifecycle actions to prepare fixtures. Verify a fresh grant
and an errand reaching OPEN through the actual CDC pipeline before calling
the application ready. A health endpoint or page render alone is insufficient.

The aggregate npm test runner tears its stack down. Retain a separate isolated
stack for the 56 persona cases using the documented setup checklist. Do not
invent a --uat-only or keep-alive flag. Do not target the shared AWS demo,
production, a developer's normal project, or existing volumes. Fault injection
and deletion apply only to resources explicitly created for this test run.

4. Run existing checks and then the scenario catalogue.
Run relevant existing preparation/static/unit/system checks when their
prerequisites are available. Record command, outcome, duration and artifacts
for each attempt. Validate browser JSON IDs and pass fields even when its
process exits zero. The current driver declares 41 checks; verify that count
against the actual tested source. Its result is separate from the 56 cases.

Start with one complete requester/courier journey: register and grant, choose
supplier, post and reserve, accept, pick up, deliver, confirm and settle. Also
cover cancellation/refund, relevant notifications, Chat and administrator
actions. Continue through every eligible case, including permissions,
accessibility/mobile, stale state and controlled interruption/recovery.
Use the student/admin UI for user actions. Label API/WS/SQL observations or
fixture setup as supplements; do not present API-only checks as UI completion.
Keep deliberately unavailable controls clear (password changes and admin
Chat reads are API-only; student inbox shows All/Unread).

Use independent actors, bounded recorded waits, fresh fixtures and exact
failure triggers. Verify financial outcomes using wallet/ledger/receipt
evidence, not Order status. Verify uncertain sends with persisted history;
do not claim retry deduplication or safe Order-create resubmission.
The two-actor cases do not fulfil issue #64's separate 20-courier and exact
100-attempt reliability workload. Do not claim that suite ran unless it did.

5. Record actual results and assess the findings.
For every case record expected/actual result, actor/fixture IDs, viewport,
timestamps, evidence, status and any linked finding. Use PASS only when all
objective checks passed. Preserve failed attempts when a rerun succeeds.
Capture screenshots, traces and sanitized logs where useful and available.
Do not record tokens, cookies, passwords, keys or real student data.

Reproduce FIND-01 through FIND-10 and investigate HYP-01 where feasible.
Keep STATIC, OBSERVED_UAT, HISTORICAL and HYPOTHESIS distinct. If a finding
is obsolete, explain the commit and evidence rather than copying it as open.
FIND-03 is not automatically fixed by merged PR #196. Distinguish a socket
closed before send from a committed message whose echo was lost.
Report severity using actual impact and confidence; leave unknown frequency
unknown. Recommendations are for human review, not assigned sprint work.

6. Keep simulated feedback honest.
Do not impersonate real participants. Persona comments are labelled AI
hypotheses, never quotations from interviews. No invented satisfaction,
learnability, SUS score, adoption rate or task-completion timing. If there are
no real participants, mark interviews NOT CONDUCTED and include a short task
interview guide. Technical execution does not prove human comprehension.

7. Finish within the authorized scope.
Write/update docs/uat/, the documentation index if present, and the required
ai/usage-log.md entry last. Keep raw evidence in run-specific directories and
provide a sanitized, reviewable manifest. Do not change application code,
schemas, APIs, dependencies, CI or persistent test scripts in this assignment.
Ephemeral orchestration may use the existing tools without altering product
behavior. If a harness change is necessary, document the concrete blocker and
proposed change. Do not weaken assertions or silently repair the product.

Do not automatically create GitHub issues/tasks, open PRs, commit, push,
merge, close issues or publish more wiki changes. Those need a separate
explicit instruction. The current task is the local UAT report and evidence.
Prepare bounded follow-up recommendations and search for duplicates so a
later authorized issue-writing task can reuse them.

If Docker, browser access, image downloads or another prerequisite is missing,
complete independent inspection/checks and mark dependent cases BLOCKED with
the exact cause and unblock steps. Do not substitute source inspection for a
runtime pass. Do not stop after planning if the runtime can be established.

End with: tested commit/environment; completed artifacts; counts for each
verification layer; all 56 case statuses; observed versus source-only findings;
remaining blockers; and readiness limits. Link the evidence. If no live case
ran, say execution coverage 0/56 and pass rate N/A. Do not declare production
or D4 acceptance from unit checks, a merged PR or synthetic opinions alone.
```

## Coverage and business checkpoints

Each journey has seven scenarios. These groupings organize test execution and do not expand the agreed product requirements.

| Journey | Cases | Required observation |
|---|---|---|
| A — Onboarding/account | A01–A07 | Registration/login distinction, validation, session restoration, account actions and access |
| B — Posting | B01–B07 | Real supplier selection, valid request, `PENDING → OPEN` and reservation outcome |
| C — Fulfilment | C01–C07 | One claimant, valid pickup/delivery/confirmation, drop and cancellation behavior |
| D — Credits | D01–D07 | Grant, hold, settlement/refund, duplicate handling and reconciled balances |
| E — Notifications | E01–E07 | Relevant recipient/action, All/Unread, read state, catch-up and real financial receipts |
| F — Administration | F01–F07 | Role restrictions, supplier/user operations, audit reasons and truthful health/credit labels |
| G — Recovery | G01–G07 | Lost responses, unavailable services, retained events, sessions/tabs and Feed freshness |
| H — Chat | H01–H07 | Participant access, sends, uncertain outcomes, reassignment, terminal history and recovery |

For a fresh requester with an observed 100-credit grant, a 10-credit reservation should produce **90 available / 10 held**. Completion then leaves the requester at **90 / 0**, and a separately funded courier moves from **100 to 110 available**, with 10 earned. Cancellation returns the requester to **100 / 0**. Actual fixture baselines override this example. Earned credits are a statistic, not a second spendable pool. An Order becoming terminal does not prove the asynchronous Credit effect committed.

## Synthetic personas

These are test lenses, not recruited participants. Use separate accounts when role isolation matters; eight personas do not require eight simultaneous accounts.

| ID | Persona and goal | Test lens | Evidence to collect |
|---|---|---|---|
| PA | First-time student: register and find a first useful action | Fresh 390px session, no knowledge of credits or service names | Entry/validation/recovery states; actions and assistance, without claiming human comprehension |
| PB | Busy requester: post accurately and follow progress between classes | Short phone sessions, interruptions and return from alerts | Selected locations, exactly one intended request, current status and next action |
| PC | Courier: accept, coordinate and receive credits | Phone plus a distinct requester context | Assignment, lifecycle actions, conversation and actual settlement |
| PD | Cautious student: understand funds and access boundaries | Before/after balances, private history and failure recovery | Wallet/ledger reconciliation, authorization results, honest uncertainty |
| PE | Nontechnical student: complete tasks with clear controls | Keyboard navigation, accessible names, zoom and narrow screens | Focus/label behavior and plain-language comprehension questions |
| PF | Heavy user: navigate history and keep tabs current | Many records, multiple tabs, desktop/phone | Pagination bounds, stale-state handling, duplicates and recovery |
| PG | Administrator: perform safe support operations | Supplier/user/order tools, desktop and narrow spot check | Guards, confirmations, reasons, truthful status and service coverage |
| PH | Exploratory user: recover from repeated or interrupted actions | Invalid inputs and controlled faults in disposable fixtures | Reproducible triggers, persisted effects, recovery and cleanup |

## Required deliverables

Create or update these files in the repository working tree. The wiki pages are the portable input; this table describes Claude's output, not files already published on main.

| Path under `docs/uat/` | Required content |
|---|---|
| `README.md` | Entry point, tested version, current status and artifact links |
| `01-uat-strategy.md` | Scope, evidence levels, roles, business checkpoints and completion criteria |
| `02-feature-inventory.md` | Current UI/API features, source paths, coverage and explicit gaps |
| `03-user-personas.md` | Eight synthetic personas, goals, expectations, test lens and human-validation questions |
| `04-test-scenarios.md` | All 56 stable IDs, preconditions, actions, expectations and evidence |
| `05-test-environment.md` | Actual runtime setup, isolation, fixtures, commands and cleanup |
| `06-execution-results.md` | Per-layer outcomes and per-case actual results; historical attempts preserved |
| `07-simulated-user-feedback.md` | Labelled hypotheses and interview guide; interviews NOT CONDUCTED unless real evidence exists |
| `08-usability-findings.md` | Reproduction, expected/actual behavior, evidence class, impact and status |
| `09-improvement-roadmap.md` | Bounded recommendations for author review, dependencies and measurable acceptance checks |
| `10-executive-summary.md` | Evidence-backed readiness assessment, main findings and remaining uncertainty |
| `scenarios.json` | Machine-readable specification for exactly 56 unique case IDs |
| `evidence/<runId>/` | Manifest, scenario results, command attempts and sanitized supporting artifacts |

Each result record needs `caseId`, `runId`, `commit`, `status`, `expected`, `actual`, `blocker`, `startedAt`, `finishedAt`, `fixtures`, `viewport`, `evidence` and `findingIds`. Use null times and empty artifact lists for unexecuted cases. A record is not evidence merely because the expected outcome is copied into `actual`.

## Completion and handoff

The documentation is complete when every case is accounted for, links and source references resolve, counts agree across JSON and Markdown, and missing evidence is explicit. **Acceptance readiness is a separate conclusion** that depends on actual results and human review. A complete report may correctly conclude that readiness is unestablished.

If time or infrastructure prevents a full run, preserve the scope: report unexecuted cases and the exact blocker. Do not reduce the denominator or declare the subset to be the full suite. Keep optional extensions and implementation proposals outside the execution record.

## Appendix: later human validation and implementation

For a real participant session, ask them to explain what they believe happened after registration, posting, acceptance, delivery and refund; where they would find an update; and what they would do after an uncertain send. Record consented observations and assistance without coaching the answer. Keep those records separate from AI hypotheses.

Any later implementation task should first revalidate the finding, check existing issues/PRs, confirm its acceptance criteria and scope, and then follow the author's explicit GitHub instructions. This handoff does not assign owners, promise completion dates or authorize creating a backlog. The existing [issue #64 reliability design](Automated-Concurrency-and-Recovery-Suite-Design) remains a separate test workstream.
