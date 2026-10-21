<!--
AI Assistance Disclosure:
Tool: Antigravity (model: Claude Opus 4.6), date: 2026-10-21
Scope: Synced with main @ 3fd1921 (PR #153) after consolidating repository docs/ into the Wiki: updated links to Wiki specification pages and marked #42 (POST /api/credits/escrow/reserve removed in Approach B2 reservation saga) as resolved.
Author review: <to be completed by yanhwee>

Tool: Claude Code (model: Claude Opus 5.5 subagent, Claude Fable 5.1 session), date: 2026-10-18
Scope: Brought up to main @ 7f2d972: links to the removed docs/decisions/ and docs/requirements/conflicts.md now point at their last version (commit 07efa01, removed by #117); each conflict row marked resolved (with the PR) or still open, from the code; current open items listed from the GitHub issues. The authors' verbatim statements are unchanged. No AI-written rationale, option analysis or recommendation.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Wrote this wiki page from docs/decisions/ and docs/requirements/conflicts.md on main @ 43ce6f0. Lists the records and quotes the authors' statements word for word; contains no AI-written rationale, option analysis or recommendation.
Author review: <to be completed by Reallyeasy1>
-->

# Decisions and open questions

Design decisions and their reasons are written by the team, never by an AI tool (course policy, see [[Team Conventions]]). This page lists what is recorded and where; it adds no reasoning of its own.

## Where decisions are recorded today

`docs/decisions/` and `docs/requirements/` were removed from `main` by #117 (merged 2026-10-14), and the remaining `docs/` folder was consolidated into the Wiki. The decisions as built are now stated on the Wiki pages:

| Topic | Recorded in |
|---|---|
| Database per service, synchronous HTTP vs RabbitMQ events, containers | [[Architecture]] |
| Errand state machine, credit escrow, single-winner accept, expiry sweeper, events, dedupe | [[Order Service]] and [[Credit Service]] |
| Ed25519 tokens, refresh sessions, roles, ownership rules, last-admin guard, DB/RabbitMQ role isolation | [[Authentication and Roles]] |
| D3 consistency trade-offs (the author's) | [[Milestone D3]] §3 |
| Acceptance criteria and decisions taken on an issue | the GitHub issues (for example #108) |

## Records 0001–0004 (as last on `main`, commit 07efa01)

| # | Title | Author's statement (verbatim, from the record) |
|---|---|---|
| [0001](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/07efa01/docs/decisions/0001-database-choice.md) | Database choice for the User and Supplier Services | "for database choice, we picked PostgreSQL as it is ACID and can support concurrency, other decisions include MongoDB, MySQL, SQlite." |
| [0002](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/07efa01/docs/decisions/0002-token-verification.md) | How services authenticate and authorize requests | "As for token based auth, we decided to go with a common middleware for every service that they can use to verify whether they are admin or user and then also have the session auth by the api gateway, rather than make a call at the user service every time to reduce single point of failure." |
| [0003](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/07efa01/docs/decisions/0003-roles.md) | Roles defined for the platform | "For two roles, user have courier and requester, and admin is basically in charge of ensuring that the platforms run well, essentially keeping track of the transactions, orders, etc." |
| [0004](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/07efa01/docs/decisions/0004-first-administrator.md) | How the first administrator is created | "As for admin story, well we wanted to have an admin that everyone can log in to and is reproducible across different machines so we try and keep this consistent" |

The reasoning sections of the four records were never written. Two statements differ from the code on `main` and are for the team to reconcile:

| Record | Statement | Code on main @ 3fd1921 |
|---|---|---|
| 0002 | session authentication at the API gateway | nginx only routes; each service verifies the token itself with `@campus-errand/auth`. PR #97 (gateway subrequest model) was closed without merging. |
| 0003 | a "user" role with courier and requester | one `STUDENT` role is both requester and courier; `ADMIN` can list users and force-cancel, force-complete and unassign errands |

The same records and the D2 answers are on [[D2 Design Decisions]].

## Conflicts list (`docs/requirements/conflicts.md`, last version 07efa01)

[Last version of the file](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/07efa01/docs/requirements/conflicts.md). Rows are observations; the Resolution column was the team's. Status below is what the code on `main` shows on 2026-10-21.

| Row | Disagreement | Status on main @ 3fd1921 |
|---|---|---|
| 3 | `ACCEPTED → EXPIRED` allowed by Order N3.2 vs F3.5.3; `DISPUTED` undefined; no `DELIVERED` state | `DELIVERED` and `PICKED_UP` added (#112, #153). The sweeper expires only `OPEN` errands. `DISPUTED` is in `OrderStatus` with no transition into it. No team resolution recorded. |
| 7 | D2 / D3 appointment dates not confirmed | D2 demonstrated. D3 date still to be confirmed (#63; Sprint 3 ends 2026-10-23). |
| 8 | Session method: D2 plan's opaque cookie and validation endpoint vs Ed25519 access tokens verified locally | code unchanged: Ed25519 access token + opaque refresh cookie; no team resolution recorded |
| 9 | Role names `USER` / `ADMIN` (D2 plan) vs `STUDENT` / `ADMIN` (code) | code unchanged; no resolution recorded |
| 10 | Guests can read the supplier directory; D2 plan's matrix says they cannot | code unchanged (`GET /api/suppliers`, `GET /:id` take no token); no resolution recorded |
| 11 | Supplier edit: plan's `PATCH` with `version` and 409 vs `PUT`, no version | code unchanged; no resolution recorded |
| 13, 14 | Bun vs npm; Spring Boot vs Node/Express | code unchanged (npm workspaces, Express); CLAUDE.md §3 says follow the repo |
| 16 | README marks D2 "Completed" while D2 issues were open | not re-checked for this page |
| 18 | Role lifecycle: last-admin guard, self-revoke, disabled accounts | **Resolved in part:** last-admin guard on demote and delete (#104); last *enabled* admin cannot be disabled, non-UUID ids give 400, refresh refused for a disabled account (#111); login refused for a disabled account (#107); decision on issued tokens recorded in #108. **Still open:** #109, the demote and delete guard counts `ADMIN` roles, not enabled admins. |
| 19 | `/admin/` through the gateway rendered the student app | **Resolved** by #100 (Vite `base: '/admin/'`), #103 and #105 (proxies via the gateway) |
| 20, 21 | stale test assertions and API reference | **Resolved** by #93 and #92 |
| — | Order, Credit and Notification Services were mocks | **Resolved:** #91 (credit), #111 (notification), #112 (order), #116 (admin order management), #153 (asynchronous reservation saga) |

Rows 1, 2, 4, 5, 6 (D1 internal inconsistencies), 15 and 17 (already resolved in the file) are not repeated here.

## Open items on 2026-10-21

| Item | Where | Status |
|---|---|---|
| Last-admin guard on demote and delete counts `ADMIN` roles, not enabled admins | #109 | open |
| Supplier directory: case-insensitive text sort is done in memory after the query; how to sort (in-memory vs database collation) is for the team | #110 | open |
| Password change does not revoke the user's other sessions; no refresh-token reuse detection | #79 | open |
| Credit Service `POST /api/credits/escrow/reserve` was unauthenticated | #42 | **Resolved (#153):** synchronous endpoint removed (403 at gateway, 404 on Credit Service); reservation now runs asynchronously via RabbitMQ (`order.reservation.requested` → `credit.reservation.succeeded` / `credit.reservation.failed`) |
| Admin unassign (`ACCEPTED → OPEN`) writes no outbox event, so neither the courier nor the requester is notified | [[Order Service]] | as built; no issue linked |
| Performance and other NFRs: no measured numbers yet | #41, #74, #50 (deferred to Sprint 4); supplier #28–#31, #33; user #24–#26; credit #43–#46; #36; consolidated #49, #51 | open |
| Features not built: F6, F8, F9 | #53, #56, #57 | open |
| Concurrency test suite | #64 | open |
| D3 appointment date | #63 | to be confirmed |

## Questions the D2 check asked

The D2 question guide (`docs/d2-question-guide.md`, removed by #113) asked: why these roles; why PostgreSQL for each service; why local token verification; how the first administrator is controlled and secured; the promotion workflow; what should happen when an administrator revokes their own privileges or the only administrator deletes or demotes themselves. The recorded answers are on [[D2 Part 1 User Service]], [[D2 Part 2 Supplier Service]] and [[D2 Design Decisions]].
