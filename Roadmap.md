<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Fable 5.1), date: 2026-10-17
Scope: Milestones table and known-gaps list brought up to main @ a5e732b: Order, Credit and Notification Services are built (PRs #91, #111, #112, #116), CI exists (#115), D3 points to the new Milestone D3 page; open-PR table replaced by the merged-PR note. Facts only.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Wrote this wiki page from README.md, CLAUDE.md, the GitHub issues and the open pull requests on main @ 43ce6f0. Facts only; no prioritisation.
Author review: <to be completed by Reallyeasy1>
-->

# Roadmap and status

## Milestones

| Milestone | Scope | Status |
|---|---|---|
| D1 | System design, product backlog, wireframes, contracts | Done |
| D2 (Week 7) | User Service and Supplier Service: PostgreSQL via Prisma, registration and login, Ed25519 tokens and RBAC middleware, cross-service authorisation, admin portal CRUD, student app directory, end-to-end suite | Demonstrated; [[Milestone D2]] |
| D3 (Week 10) | Integrated order and credit lifecycle over RabbitMQ: Order Service state machine with transactional outbox (#112, #116), Credit Service escrow and ledger (#91), Notification Service consumer, store and WebSocket push (#111), CI with isolated test orchestration (#115) | Built on `main`; the demo is prepared in [[Milestone D3]]. Appointment to be confirmed (issue #63) |
| D4 | Final delivery: performance NFRs (#41, #74, #50), final regression (#66), admin overrides | Upcoming |

Sprint 3 ends 2026-10-23. The D3 mentor appointment in Week 10 was not confirmed at the time of writing.

## Pull requests

No open pull requests at the time of writing (main @ a5e732b, 2026-10-17). The merged ones that built D3 are listed on [[Milestone D3]].

## Work tracked in issues

Acceptance criteria live in the GitHub issues, with IDs from D1 (`[F3.2]`) and the service requirements (`[Order Service] [N3]`). Related groups:

| Area | Issues |
|---|---|
| User Service F1 and N1–N3 | #2–#5, #23–#26, #49, #79 |
| Supplier Service F2 and N1 | #6–#8, #27–#33 |
| Order Service F3 and N1–N4 | #9–#14, #34–#41, #50, #72, #74 |
| Credit Service F4 and N1–N3 | #15–#22, #42–#46, #69 |
| Notification F5, F8 | #51, #52, #56 |
| Infrastructure and CI | #61, #67, #68 |
| Responsive UI verification | #47, #71 |
| Milestone evidence | #59 (D2), #63 (D3) |

## Known gaps on `main` (2026-10-17)

- Credit Service endpoints other than health do not yet all require an authenticated request (#42).
- The last-admin guard on demote and delete counts roles, not enabled admins (#109).
- Admin unassign of a courier publishes no event, so the requester is not notified.
- Performance NFRs (#41, #74, #50) are not measured yet; deferred to Sprint 4.

Fixed since 2026-09-30: last-admin and self-delete guards and the disabled-account login refusal (#104, #107); `/admin/` through the gateway (#103, #105); the three services and the broker (#91, #111, #112); CI, unit tests and lint (#102, #115); the initial credit grant via `user.registered` (#91).
