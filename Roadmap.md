<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Wrote this wiki page from README.md, CLAUDE.md, the GitHub issues and the open pull requests on main @ 43ce6f0. Facts only; no prioritisation.
Author review: <to be completed by Reallyeasy1>
-->

# Roadmap and status

## Milestones

| Milestone | Scope | Status |
|---|---|---|
| D1 | System design, product backlog, wireframes, contracts | Done |
| D2 (Week 7) | User Service and Supplier Service: PostgreSQL via Prisma, registration and login, Ed25519 tokens and RBAC middleware, cross-service authorisation, admin portal CRUD, student app directory, end-to-end suite | Built; the demo is prepared in [[Milestone D2]]. Issue #59 stays open for the design rationale and the role-lifecycle safeguards |
| D3 | Order Service and Credit Service: escrow, state machine | Upcoming; both are still mocks ([[Mock Services]]) |
| D4 | Notification Service: RabbitMQ event choreography, WebSockets | Upcoming |

Sprint 2 ends 2026-10-11. The D2 and D3 mentor appointments were not confirmed at the time of writing (`conflicts.md` row 7).

## Open pull requests

| PR | What it is | State |
|---|---|---|
| #97 | Stateless session cookie, gateway `auth_request` verification with role enforcement at nginx, `jose` tokens, user-service domain reorganisation. Replaces the Ed25519 model on `main`. Supersedes #95 and #96. | Open, review clean at the last push with 8 unresolved threads; merges cleanly. The team agreed to present `main` for D2 and look at this afterwards |
| #91 | Persistent credits, RabbitMQ integration, JWT reads in the Credit Service | Open |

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

## Known gaps on `main` (2026-09-30)

- No last-admin or self-delete guard; a disabled account can still log in.
- `/admin/` through the gateway renders the student app.
- Order, Credit and Notification Services are mocks; RabbitMQ has no publisher or consumer.
- No CI beyond the PR review workflow; no unit tests or lint.
- Initial credit grant on registration is not designed (no event from the User Service).
