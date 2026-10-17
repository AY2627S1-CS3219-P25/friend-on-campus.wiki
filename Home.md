<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Opus 5.5 subagent, Claude Fable 5.1 session), date: 2026-10-18
Scope: Page index lists every wiki page, including the new Order, Credit and Notification Service pages; "Where the detail lives" points at the flattened docs/ files on main @ 7f2d972.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-10-17
Scope: Added the Milestone D3 row to the page index.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Wrote this wiki page from the repository docs on main @ 6dc22a6; 2026-09-30 later: page index extended (CLAUDE.md, docs/, README.md). Facts as built; the repo docs are the source of truth and this page links to them. No rationale or design content.
Author review: <to be completed by Reallyeasy1>
-->

# Friend of Campus (FoC)

CS3219 Software Design and Architecture, AY26/27 S1, Group 25. A peer-to-peer campus errand platform: NUS students post small errands (coffee from COM3, printing, parcel pickup) and nearby peers take them, paid in a closed credit economy, with a directory of verified campus suppliers.

Team: Reallyeasy1, ngkhengyang, jagdeepsh, yanhwee, huangjiaxi1111.

## Pages

| Page | What it answers |
|---|---|
| [[Getting Started]] | How to run the stack locally, seed accounts, ports, common pitfalls |
| [[Architecture]] | The five services as built, gateway routes, broker topology, outbox, escrow reserve, what talks to what |
| [[Services]] | Every route of every service in one table |
| [[User Service]] | Configuration, full API with examples, data, security details, behaviour |
| [[Supplier Service]] | Configuration, query parameters, duplicate rule, data, seed |
| [[Order Service]] | Configuration, API, order state machine, concurrency, outbox, expiry |
| [[Credit Service]] | Configuration, wallet and ledger API, escrow rules, event consumer, idempotency |
| [[Notification Service]] | Configuration, REST API, WebSocket protocol, event consumer, notification text |
| [[Mock Services]] | Historical: the starter-template mocks, replaced by PRs #91, #111, #112 |
| [[Data Model]] | All five schemas with indexes and migrations |
| [[Authentication and Roles]] | How login works, what each role can do, admin lifecycle |
| [[Frontend Apps]] | Student app and admin portal, screen by screen |
| [[Deployment and Configuration]] | Containers, healthchecks, gateway routes, environment variables |
| [[Testing and Evidence]] | The three suites, how to run them, where results are recorded |
| [[Milestone D2]] | Root of the D2 deliverables: demo script, the questions for both services, diagrams, evidence, decisions |
| [[D2 Presentation Runbook]] | D2: presentation runbook |
| [[D2 Demo Script]] | D2: demo script |
| [[D2 Part 1 User Service]] | D2: Part 1, the User Service questions |
| [[D2 Part 2 Supplier Service]] | D2: Part 2, the Supplier Service questions |
| [[D2 Diagrams]] | D2: diagrams |
| [[D2 Evidence]] | D2: evidence |
| [[D2 Design Decisions]] | D2: design decisions |
| [[D2 Screenshots]] | D2: screenshots |
| [[Milestone D3]] | The Week 10 progress check: integrated order and credit lifecycle demo script, consistency trade-offs, implementation evidence |
| [[Decisions and Open Questions]] | Decision records, conflicts between documents and code |
| [[Roadmap]] | Milestones, open pull requests, issue map, known gaps |
| [[Team Conventions]] | AI usage policy, branches, pull-request rules, where decisions are recorded |

## Where the detail lives

The wiki is a map. The repository's `docs/` folder is the source of truth and is updated in the same change as the code:

- [`docs/README.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/README.md) — index of the repository docs
- [`docs/architecture.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/architecture.md) — component topology, service boundaries, communication patterns, data architecture, containers
- [`docs/errand-specification.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/errand-specification.md) — errand state machine, credit and escrow model, atomic claiming, domain events
- [`docs/security.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/security.md) — Ed25519 access tokens, refresh sessions, role-based and resource-level access control, last-administrator guard
- [`docs/ci.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/ci.md) — the CI workflow and its jobs

The earlier `docs/architecture/overview.md`, `docs/services/`, `docs/diagrams/`, `docs/api/`, `docs/decisions/` and `docs/d2-question-guide.md` were removed by PRs #113 and #117; the D2 material they held is in the [[Milestone D2]] pages.

Source documents: [D1](https://docs.google.com/document/d/1pGy36fN4PxwMNIlgRTL3MW0ZTM3tERtG15KpUSY3c3M) (requirements, NFRs, sprint plan) and the [D2 / Sprint 2 plan](https://docs.google.com/document/d/1I8sma-xUGapxvc6mSDyOLj8kihsAhL5erxinlP82pv8).
