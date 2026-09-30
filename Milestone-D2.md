<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Wrote this wiki page from the repository docs on main @ 6dc22a6 (CLAUDE.md, docs/, README.md). Facts as built; the repo docs are the source of truth and this page links to them. No rationale or design content.
Author review: <to be completed by Reallyeasy1>
-->

# Milestone D2

D2 is the Week 7 progress check: a near-complete User Service **or** Supplier Service, significant progress on the other, a live demo, diagrams, and reasons for the design decisions. Tracked in issue #59.

## Where the project stands

| Service | D2 points met | Level |
|---|---|---|
| Supplier Service | 1–5 | near-complete; the written database justification is the team's to add |
| User Service | 1–5, part of 6 | significant progress plus profile management and role promotion; last-admin safeguards not built |

The question-by-question guide, with facts, demo steps and the slots the team fills in, is [`docs/d2-question-guide.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/d2-question-guide.md).

## Demo in five minutes

1. `docker compose up --build -d`, then open http://localhost:5174/ as `admin@nus.edu.sg` and http://localhost/ as `alice@u.nus.edu` (password `Password123!`).
2. **Auth:** wrong password → 401; login → token and cookie; `GET /api/users/me` without a token → 401.
3. **RBAC:** `GET /api/users/` as alice → 403; as admin → 200.
4. **Cross-service:** `POST /api/suppliers` without a token → 401, as alice → 403, as admin → 201, with a tampered signature → 401.
5. **Profile protection:** `PATCH /api/users/me` with `{"role":"ADMIN"}` → 400.
6. **Supplier UI:** create, edit, search, filter, sort, paginate, details, delete in the admin portal; the student app's Spots tab shows the same live data. Resize to 390 px for the mobile layout.

## Evidence

Two scripted runs live in the repository: `node scripts/uat/uat-d2-api.mjs` (63 API checks) and `node scripts/uat/uat-d2-ui.mjs` (29 browser checks with Playwright), plus `npm run test:d2`. The last recorded results were on an earlier commit (`f0ee632`); re-run them after pulling.

## Known gaps

- No last-admin or self-delete guard; `status` not enforced at login.
- `http://localhost/admin/` renders the student app; use port 5174.
- Order, Credit and Notification Services are still mocks.
- The auth-model change in PR #97 (gateway-level session verification) is open and not part of the D2 build.
