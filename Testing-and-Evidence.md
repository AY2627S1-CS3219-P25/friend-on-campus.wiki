<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Wrote this wiki page from scripts/test-d2-e2e.ts, scripts/uat/*.mjs, tests/postman/ and CLAUDE.md on main @ 43ce6f0. Facts as built.
Author review: <to be completed by Reallyeasy1>
-->

# Testing and evidence

There is no unit-test runner and no lint script yet (issue #68). Three suites exist, all end-to-end against real services and a real database. Before saying a change works, the repo rule is: `npm run typecheck`, and `npm run test:d2` if user-service, supplier-service or either app was touched.

## 1. `npm run test:d2` — the D2 contract suite

`scripts/test-d2-e2e.ts`. It **spawns user-service and supplier-service itself** on 8001 / 8002 against `localhost:5432`, using throwaway Ed25519 keys, so:

- Postgres must be up and both databases seeded;
- ports 8001 and 8002 must be free: `docker compose stop user-service supplier-service` first, or it tests whatever is already listening.

| Scenario | Covers |
|---|---|
| 1 Account registration and validation | invalid email, short password, duplicates, 201 with no password in the body |
| 2 Authentication and JWT login | wrong password, login, token claims, refresh rotation and replay, logout |
| 3 User profile and immutable fields | `/me`, username change, rejection of `email` / `role` / `status` in the body |
| 4 User listing, status and role administration | student 403, admin list, `toggle-status` and `toggle-role` both ways, own-id refusal, unknown id 404 |
| 5 Supplier querying and pagination | list, by id and code, search, filters, sort, pagination |
| 6 Cross-service RBAC | anonymous 401, student 403, admin create (with building and floor) → read → update → toggle → soft delete → permanent delete; missing building → 400 |

The test supplier's name carries a random code so an aborted run cannot leave a row that trips the uniqueness rule.

## 2. UAT drivers — `scripts/uat/`

Run against an already running stack (`docker compose up --build -d`). No npm dependencies for the API driver.

| Driver | Checks | Notes |
|---|---|---|
| `node scripts/uat/uat-d2-api.mjs` | 63: R (register), L (login and sessions), P (profile), A (admin), S (supplier reads), W (supplier writes and RBAC) | goes through `http://localhost` and directly to `:8002`; results JSON to the OS temp folder or `UAT_OUT` |
| `node scripts/uat/uat-d2-ui.mjs` | 29: admin portal at 1440 px and 390 px (UA, UM), student app (US, UD) | needs `npm i --no-save playwright@1.63.0 && npx playwright install chromium`; screenshots to `docs/evidence/d2/screenshots/`; `ADMIN_URL` defaults to `http://localhost:5174/` |

The check IDs (for example `[W4]`) are what the diagrams and the D2 question guide cite. They are defined in the drivers; the recorded results are kept in `docs/evidence/d2/`, which the team keeps local (git-ignored).

Last recorded run: `main` @ `f0ee632`, 2026-09-26 and 28: API 56/63, UI 29/29. The seven API failures were the open gaps at the time (disabled account can still log in, self-disable allowed, non-UUID id gives 500, promotion not implemented, name sort order). The drivers were updated for PR #93 but have not been re-run on the current `main`; re-run them after pulling.

## 3. Postman collection — `tests/postman/`

`postman_collection.json` (57 requests in five folders) and `postman_environment.json`. Runs top to bottom against a freshly seeded stack, hitting ports 8001 / 8002 directly:

```bash
postman collection run tests/postman/postman_collection.json -e tests/postman/postman_environment.json
```

| Folder | Requests |
|---|---|
| 1 Setup and auth lifecycle | 5 |
| 2 User Service: registration and login | 8 |
| 3 User Service: profile and admin management | 26, including toggle-status, toggle-role, self-delete |
| 4 Supplier Service: public reads | 3 |
| 5 Supplier Service: admin CRUD | 15, including the 409 duplicate cases |

Request 3.15 (malformed UUID on `toggle-status`) accepts 400, 404 or 500; 500 is the current behaviour and is recorded as a defect.

## Typecheck

`npm run typecheck` runs `tsc --noEmit` in all nine workspaces. It needs the Prisma clients generated (`npm install` does this; in a fresh clone with `--ignore-scripts`, run `npm run db:generate --workspace=@campus-errand/<service>` first).

## Where evidence is recorded

- `docs/evidence/d2/README.md` — pass/fail table per D2 acceptance check, with reproduction steps (local).
- `docs/evidence/d2/d2-checklist.md` — the D2 instructions point by point with status (local).
- `docs/d2-question-guide.md` — cites the check IDs per question (in the repository).
