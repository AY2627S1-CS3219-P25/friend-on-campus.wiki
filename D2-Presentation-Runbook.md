<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Sonnet 5.5 subagent, Claude Fable 5.1 session), date: 2026-10-18
Scope: Marked as the historical D2 record; corrected forward-looking statements and removed links to deleted repo paths.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: A presenter's runbook for the D2 check: pre-demo checklist, a segment order that follows the D2 instructions, the page and screen to have open per segment, the facts to state, the "why" questions the PDF says the mentor will ask, and a fallback if the stack fails. Order and timings are a proposal for the team to change; facts as built; no rationale written.
Author review: <to be completed by Reallyeasy1>
-->

[[Milestone D2]] › Presentation runbook

# D2 Presentation runbook

*Historical record of the D2 progress check (Week 7), as built on `main` @ 43ce6f0 on 2026-09-30. The current system is described on [[Architecture]] and [[Milestone D3]].*

One page to run the 20–30 minute check from. Segments follow the order of the D2 instructions so the mentor can tick them off. Facts and demo steps are on the linked pages; the "why" column names the decision record whose statement is the team's answer; four questions (2c, 5b, 6b, 6c) still have none.

## T-30 minutes: checklist

- [ ] `git pull` on `main`; `docker compose down -v && docker compose up --build -d` for a clean seed (about 2 minutes). Check `docker compose ps` shows every container healthy and the gateway up.
- [ ] `node scripts/uat/uat-d2-api.mjs` passes except the known six (A0, A6, A8, A10, A11, S8; verified 57/63 on 30 Sep); if anything else fails, stop and fix.
- [ ] Browser tabs open, in this order: this page; [[D2 Diagrams]]; `http://localhost:5174/` logged in as `admin@nus.edu.sg`; `http://localhost/` logged in as `alice@u.nus.edu` in a **second browser or private window** (two logins in one browser share cookies); Postman with `tests/postman/` loaded, or a terminal with the commands from [[D2 Demo Script]] §7.
- [ ] Browser zoom at 125 % or more; DevTools closed unless showing headers.
- [ ] Mobile view ready: DevTools device toolbar at 390 × 844 on the admin tab, or a phone on the same Wi-Fi pointing at the laptop's IP (`:5174`).
- [ ] Fallback ready: [[D2 Screenshots]] open in a tab in case the stack dies mid-demo.
- [ ] One person drives, one talks, one watches the clock.

## Running order

| # | Min | Segment | D2 point | Have open | Say (facts) | Show | Likely "why" (team's answer) |
|---|---|---|---|---|---|---|---|
| 1 | 2 | Context and architecture | — | [[D2 Diagrams]] §1 | Two services, each with its own PostgreSQL database; nginx routes only; tokens signed by user-service and verified by supplier-service locally. The diagram shows only what is built; order, credit and notification are later milestones | the component diagram, point at the two blue data-flow arrows and the dotted auth package | why database per service; why the gateway does not authenticate |
| 2 | 2 | Roles | 1.1 | [[D2 Part 1 User Service]] §1c | `STUDENT` (every registration) and `ADMIN` (seeded); guest is "no token"; the capability table | the table | why these two roles; where courier and requester went (0003) |
| 3 | 3 | User schema and credentials | 1.2 | [[D2 Diagrams]] §2 | `users` + `sessions`, case-insensitive unique username and email, scrypt hash never returned, refresh tokens stored hashed | the ER diagram, then `psql -d user_db -c "\d users"` if asked | why PostgreSQL (0001); why a sessions table |
| 4 | 4 | Authentication and RBAC, live | 1.3 | [[D2 Demo Script]] §1 | Ed25519 access token 15 min in the header, opaque refresh cookie rotated on use, `requireAdmin` reads the role from verified claims | wrong password 401 → login 200 → `/me` 401 without token → `/api/users/` 403 as alice → 200 as admin → refresh, replay old cookie 401 | why token-based, why local verification (0002) |
| 5 | 3 | Cross-service RBAC, live | 1.4 | [[D2 Demo Script]] §2 | supplier-service holds only the public key and never calls user-service | `POST /api/suppliers`: no token 401, alice 403, admin 201, tampered signature 401 | what happens if user-service is down (answer: existing tokens still verify) |
| 6 | 2 | Profile protection | 1.5 | [[D2 Demo Script]] §3 | `PATCH /me` accepts `username` only; `role`, `status`, `userId`, `email` in the body → 400 | the 400, then `/me` unchanged; the student app's read-only Profile fields | — |
| 7 | 3 | Admin lifecycle | 1.6 | [[D2 Part 1 User Service]] §6 | first admin is seeded and recreated on every boot; promotion is `toggle-role` from the Users page; own id refused; last-admin not guarded | Users page: Upgrade bob, show his next login has `ADMIN`; try Downgrade on own row → 403 | how the seed is secured (0004); what should happen to the last admin (open) |
| 8 | 3 | Supplier schema, queries, API-only CRUD | 2.1–2.3 | [[D2 Diagrams]] §3, [[D2 Demo Script]] §4–5 | one table, required building and floor, 409 on duplicate name + category + building + floor; reads public; writes admin | search/filter/sort/paginate calls, then create 201 → read → update → toggle → delete, with both UI containers stopped if time allows | why PostgreSQL for a directory (0001); why guests can read (conflicts row 10) |
| 9 | 4 | Supplier UI, desktop and mobile | 2.4–2.5 | admin tab, student tab | every write goes through the API and is read back; student app shows the same live directory | create, edit, search with empty state, filter, sort, page 2, details, delete; then 390 px: cards and drawer; student Spots tab | — |
| 10 | 2 | Gaps and next steps | — | [[Milestone D2]] "Known gaps" | say them before being asked: status not enforced, no last-admin guard (added in #104), 500 on non-UUID id, mocks (Credit Service built in #91, Notification Service in #111, Order Service in #112; RabbitMQ carries their events) | — | — |

Total 28 minutes; drop segment 6 or the API-only part of 8 if behind.

## Facts to have ready for follow-up questions

| Question | Fact |
|---|---|
| Token lifetime and rotation | access 15 min; refresh cookie ~1 day, ~30 days with keep-me-logged-in; rotated on every refresh; replay refused |
| What a token contains | `sub`, `sid`, `role`, `iat`, `exp`, `iss`, `aud`; Ed25519 signature |
| How a role change reaches a user | on their next login or refresh, at most 15 minutes |
| Password storage | scrypt N=16384 r=8 p=1, 16-byte salt, timing-safe compare, dummy hash for unknown emails |
| Uniqueness | username and email unique ignoring case (expression indexes); supplier name + category + building + floor unique ignoring case |
| Seed | 3 accounts and 21 suppliers, re-applied on every container boot |
| Test coverage | `test:d2` 6 scenarios; UAT 63 API + 29 browser checks; Postman 57 requests |
| What is mock | order, credit, notification; RabbitMQ idle (Credit Service built in #91, Notification Service in #111, Order Service in #112; RabbitMQ carries their events) |

## If the stack fails

1. `docker compose restart api-gateway` fixes 502s after a single service restart.
2. `docker compose down -v && docker compose up --build -d` is a two-minute full reset.
3. If it will not come back: [[D2 Screenshots]] has every UI state from the recorded UAT run, and [[D2 Evidence]] has the recorded results; walk the demo script from the tables instead.
