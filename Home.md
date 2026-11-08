<!--
AI Assistance Disclosure:
Tool: Codex (model: GPT-6), date: 2026-11-08
Scope: Linked three current-implementation proposals for asynchronous recovery, system testing evidence, and centralised logging, monitoring and alerts.
Author review: <to be completed by Reallyeasy1>

Tool: Codex (model: GPT-6), date: 2026-11-01
Scope: Linked the issue #51 Graceful Degradation and Data Durability Design.
Author review: <to be completed by Reallyeasy1>

Tool: Codex (model: GPT-6), date: 2026-10-26
Scope: Linked the requested simulated UAT handoff and its scenario, setup and findings pages.
Author review: <to be completed by Reallyeasy1>

Tool: Codex (model: GPT-6), date: 2026-10-26
Scope: Linked the issue #64 Automated Concurrency and Recovery Suite Design requested by Reallyeasy1.
Author review: <to be completed by Reallyeasy1>

Tool: Codex (model: GPT-6), date: 2026-10-24
Scope: Linked the Chat Service Design and Reliability Plan requested by Reallyeasy1; marked it as a proposal grounded in PR #148.
Author review: <to be completed by Reallyeasy1>

Tool: Codex, date: 2026-10-22
Scope: Added the proposed AWS Deployment and D4 Delivery Plan to the page index at Reallyeasy1's request.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-10-21
Scope: Page index: Milestone D3 row updated for the release check of main @ 1bcd842 and a D3 Screenshots row added; Mock Services row unchanged.
Author review: <to be completed by Reallyeasy1>

Tool: Google Antigravity Agent, date: 2026-10-21
Scope: Updated source-of-truth references after consolidating the repository docs/ folder into README.md and this Wiki.
Author review: <to be completed by yanhwee>

Tool: Claude Code (model: Claude Opus 5.5 subagent, Claude Fable 5.1 session), date: 2026-10-18
Scope: Page index rebuilt for the as-built system (three new service pages, Mock Services marked historical, links to the flattened docs/ files); the eight D2 sub-pages are listed only from [[Milestone D2]], not in the index.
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
| [[Chat Service Design and Reliability Plan]] | PR #148 review and proposal: access rules, reliable sends, recovery, diagrams, AWS integration and a bounded D4 plan |
| [[Mock Services]] | Historical: the starter-template mocks, replaced by PRs #91, #111, #112 |
| [[Data Model]] | All five schemas with indexes and migrations |
| [[Authentication and Roles]] | How login works, what each role can do, admin lifecycle |
| [[Frontend Apps]] | Student app and admin portal, screen by screen |
| [[Deployment and Configuration]] | Containers, healthchecks, gateway routes, environment variables |
| [[AWS Deployment and D4 Delivery Plan]] | Proposal: AWS architecture, bounded nice-to-haves, ownership and a 2–3 week D4 delivery plan |
| [[Testing and Evidence]] | The three suites, how to run them, where results are recorded |
| [[Failed Asynchronous Message Recovery Design]] | Current K3s proposal: retry classification, safe DLQ inspection and replay, Saga recovery and evidence |
| [[Automated System Testing and Evidence Design]] | Current test coverage, end-to-end and concurrency checks, load/stress profiles and reproducible evidence |
| [[Centralised Logging Health Monitoring and Alerts Design]] | Current K3s proposal: central logs, health signals, dashboards, automated alerts and incident runbooks |
| [[Automated Concurrency and Recovery Suite Design]] | Issue #64 proposal: 20-courier claim race, exact 100-attempt credit workload, failure recovery and evidence |
| [[Graceful Degradation and Data Durability Design]] | Issue #51 proposal: optional-service isolation, committed-data retention, failure drills and a bounded D4 plan |
| [[Simulated UAT Plan and Claude Code Handoff]] | UAT-only Claude assignment: 56 scenarios, isolated runbook, evidence rules and source-based findings |
| [[Milestone D2]] | Historical record of the Week 7 progress check; links to its runbook, demo script, question pages, diagrams, evidence, decisions and screenshots |
| [[Milestone D3]] | The Week 10 progress check: integrated order and credit lifecycle demo script, consistency trade-offs, implementation evidence, acceptance run on main @ 1bcd842 |
| [[D3 Screenshots]] | Every screen of the student app and admin portal on main @ 1bcd842 (2026-10-21), including the order lifecycle in the Tasks tab |
| [[Decisions and Open Questions]] | Decision records, conflicts between documents and code |
| [[Roadmap]] | Milestones, open pull requests, issue map, known gaps |
| [[Team Conventions]] | AI usage policy, branches, pull-request rules, where decisions are recorded |

## Where the detail lives

This Wiki is the canonical documentation home for system architecture, domain specifications, security models, and milestone presentations. Developer operational commands and quick-start setup live in the main repository's [`README.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/README.md), and executable TypeScript contracts live in [`packages/common-dtos`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/tree/main/packages/common-dtos).

Source documents: [D1](https://docs.google.com/document/d/1pGy36fN4PxwMNIlgRTL3MW0ZTM3tERtG15KpUSY3c3M) (requirements, NFRs, sprint plan) and the [D2 / Sprint 2 plan](https://docs.google.com/document/d/1I8sma-xUGapxvc6mSDyOLj8kihsAhL5erxinlP82pv8).
