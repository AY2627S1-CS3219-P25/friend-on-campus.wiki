<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Sonnet 5.5 subagent, Claude Fable 5.1 session), date: 2026-10-18
Scope: Marked as the historical D2 record; corrected forward-looking statements and removed links to deleted repo paths.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Turned this page into the root of the D2 deliverables: status, the deliverable-by-deliverable index with links to the six D2 sub-pages, and the open items. Content moved from the previous version of this page and docs/d2-question-guide.md on main @ 43ce6f0. Facts only; no rationale.
Author review: <to be completed by Reallyeasy1>
-->

# Milestone D2

*Historical record of the D2 progress check (Week 7), as built on `main` @ 43ce6f0 on 2026-09-30. The current system is described on [[Architecture]] and [[Milestone D3]].*

The Week 7 progress check (issue #59). The mentor expects a near-complete User Service **or** Supplier Service, significant progress on the other, a brief live demo, supporting diagrams, and a concise explanation of the design decisions, in 20–30 minutes, with "why" questions. This page is the root of everything prepared for it. **Start tomorrow from [[D2 Presentation Runbook]]** (the check was demonstrated in Week 7).

## Where the project stands

| Service | D2 points met | Level |
|---|---|---|
| Supplier Service | 1–5 of 5 | near-complete; the written database justification is still the team's to add |
| User Service | 1–5 and part of 6, of 6 | significant progress (points 1–4) plus profile management and role promotion; the last-administrator safeguards are not built (last-admin guard added in #104 on 2026-09-30; it counts roles, not enabled admins, open as #109) |

Built on `main` @ `43ce6f0` (30 Sep 2026). PR #97, which replaces the authentication model, is open and **not** part of what is demonstrated.

## Deliverables

| # | Deliverable | Page | State |
|---|---|---|---|
| 0 | Presentation runbook: T-30 checklist, running order with minutes, what to say and show per segment, likely questions, fallback | [[D2 Presentation Runbook]] | ready; timings are a proposal |
| 1 | Live demo script: set-up, step-by-step calls and screens with expected results | [[D2 Demo Script]] (with copy-paste commands in §7) | ready; re-run the evidence suites on the current `main` first |
| 2 | Part 1, User Service: the six question groups with facts, what to show, and the team's answers | [[D2 Part 1 User Service]] | facts complete; 4 answers given (statements 0001–0004), 4 slots open: 2c, 5b, 6b, 6c |
| 3 | Part 2, Supplier Service: the five question groups | [[D2 Part 2 Supplier Service]] | facts complete; answer given (statement 0001) |
| 4 | Diagrams: D2-scope component (User and Supplier Services only), both schemas, login sequence, supplier-write sequence | [[D2 Diagrams]] | ready |
| 5 | Evidence: UAT and test-suite results, check IDs, how to reproduce | [[D2 Evidence]] | recorded on `f0ee632`; re-run pending |
| 6 | Design decisions: the four records, the authors' statements, what is still to be written | [[D2 Design Decisions]] | 4 statements confirmed as the team's answers; reasoning sections of the records empty |
| 7 | Screenshots of every UI state from the recorded run, as a fallback | [[D2 Screenshots]] | from f0ee632; Users page predates #93 |

Supporting reference pages, not D2-specific: [[Architecture]], [[Authentication and Roles]], [[Data Model]], [[User Service]], [[Supplier Service]], [[Frontend Apps]], [[Testing and Evidence]].

Repository copies: `docs/d2-question-guide.md`, since removed from the repo in #113 and #117 (same content as pages 2 and 3), `docs/diagrams/`, since removed from the repo in #113 and #117 (same content on [[D2 Diagrams]]), `docs/decisions/`, since removed from the repo in #113 and #117 (same content on [[D2 Design Decisions]]), `docs/evidence/d2/` (local).

## What the D2 instructions ask, in one table

| Part | Point | Asks for | Where answered |
|---|---|---|---|
| 1 | 1 Role design | roles, why, each role's capabilities | [[D2 Part 1 User Service]] §1 |
| 1 | 2 Database and schema | technology and why, concrete schema, credential storage | §2; [[D2 Diagrams]] 2 |
| 1 | 3 Authentication and authorization | approach, how RBAC is enforced, live demo | §3; [[D2 Demo Script]] 1 |
| 1 | 4 Integration with the Supplier Service | RBAC working across services | §4; [[D2 Demo Script]] 2 |
| 1 | 5 Profile management | validation, protected fields | §5; [[D2 Demo Script]] 3 |
| 1 | 6 Role lifecycle | first admin, promotion, self-revoke and last-admin edge cases | §6; [[D2 Design Decisions]] |
| 2 | 1 Database and schema | technology and why, schema, supplier metadata | [[D2 Part 2 Supplier Service]] §1; [[D2 Diagrams]] 3 |
| 2 | 2 Query patterns and API | key queries, endpoints, denied requests | §2; [[D2 Demo Script]] 4 |
| 2 | 3 CRUD without the UI | running service, API-only demonstration | §3; [[D2 Demo Script]] 5 |
| 2 | 4 End-to-end | authenticated user → API → database; roles get different access | §4 |
| 2 | 5 Responsive UI | all workflows at desktop and mobile widths, live data | §5; [[D2 Demo Script]] 6 |

## Open items before the demo

1. Four "why" slots still have no statement: credentials (2c), profile protection (5b), promotion workflow (6b), last-admin edge cases (6c). [[D2 Design Decisions]] lists them.
2. Settle the two places where a recorded statement differs from the code: gateway session auth (0002) and role naming and scope (0003).
3. Re-run `uat-d2-api`, `uat-d2-ui` and `test:d2` on the current `main` and update [[D2 Evidence]].
4. Decide the role-lifecycle edge cases the PDF names: an admin deleting or disabling their own account, and the last admin. Today both are allowed and nothing counts remaining admins (last-admin guard added in #104 on 2026-09-30; it counts roles, not enabled admins, open as #109).
5. Demo the admin portal from `http://localhost:5174/`, not `/admin/` (`/admin/` through the gateway fixed by #103/#105).

## Known gaps to state rather than hide

- `status` is stored but not enforced: a disabled account can still log in (resolved by #107: disabled accounts cannot log in).
- No last-admin guard on status, role or deletion (guard added in #104; it counts roles, not enabled admins, open as #109).
- A non-UUID id on `toggle-status` returns 500.
- Name sort is byte-order (lower-case names sort last) (case-insensitive sort still open as #110).
- Order, Credit and Notification Services are mocks; RabbitMQ is idle (Credit Service built in #91, Notification Service in #111, Order Service in #112; RabbitMQ carries their events).
