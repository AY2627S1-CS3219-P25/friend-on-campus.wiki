<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Sonnet 5.5 subagent, Claude Fable 5.1 session), date: 2026-10-18
Scope: Marked as the historical D2 record; corrected forward-looking statements and removed links to deleted repo paths.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Evidence summary compiled from the team's local docs/evidence/d2/README.md and today's re-run of all suites on main @ 57cf5c2 (2026-09-30) with a database inspection. Results only, no interpretation.
Author review: <to be completed by Reallyeasy1>
-->

[[Milestone D2]] › Evidence

# D2 Evidence

*Historical record of the D2 progress check (Week 7), as built on `main` @ 43ce6f0 on 2026-09-30. The current system is described on [[Architecture]] and [[Milestone D3]].*

How the D2 acceptance checks were verified, and where the results are. The detailed pass/fail files and the screenshots are kept by the team locally in `docs/evidence/d2/` (git-ignored); this page is the summary.

## Runs

| Suite | What it is | 2026-09-30 on `main` @ 57cf5c2 (fresh volume) | 2026-09-26/28 on f0ee632 |
|---|---|---|---|
| `node scripts/uat/uat-d2-api.mjs` | 63 API checks through the gateway and directly to `:8002` | **57/63** | 56/63 |
| `node scripts/uat/uat-d2-ui.mjs` | 30 browser checks with Playwright: admin portal at 1440 px and 390 px, student app | **30/30** | 29/29 |
| `npm run test:d2` | the repository's end-to-end contract suite | **56/56** | 40/44 (stale assertions since fixed) |
| `npm test` | 139 unit tests, no database | **139/139** | did not exist |
| API with both UI containers stopped | `GET /api/suppliers` and `POST /api/auth/login` through the gateway | not repeated | 200 |

The six API failures on 30 Sep are the documented gaps, not test bugs: `GET /api/users` without a trailing slash is a 301 (A0), a disabled account can still log in and its sessions keep working (A6, A11), an admin can disable their own account (A8), a non-UUID id returns 500 (A10), byte-order name sort (S8). A3 (promotion) passes since #93.

Database checked on the same run: both services' migrations applied on boot; `users` has the three seed accounts with scrypt hashes and case-insensitive unique indexes; `suppliers` has 21 rows, 21 distinct codes, no blank building or floor, no duplicates under the uniqueness index; `order_db` and `credit_db` have no tables. One data defect: the seed CSV is Windows-1252 encoded, so "Prince George's Park" for SUP-013 and SUP-018 is stored with the control character U+0092 in place of the apostrophe.

Set-up note from the run: a `rabbitmq_data` volume left by an earlier Docker version made RabbitMQ exit with an `.erlang.cookie` permission error; removing the volume fixed it. The gateway returned 502 for about 30 s after the services were restarted individually, until their healthchecks passed.

## Results per D2 acceptance check (D2 plan §5)

| Check (D2 plan §5) | Result | Evidence (command output, screenshot, test name) |
|---|---|---|
| Authentication | **Pass** | `uat-d2-api` R1-R5, L1-L10 all pass: register validation/409s, login 200 + HttpOnly refresh cookie (`Path=/api/auth`, 1 d vs 30 d with `keepLoggedIn`), token claims (`sub sid role iat exp iss aud`, 900 s), refresh rotation, replay refused, logout 204 then refresh 401. `test:d2` auth block 100 %. Screenshots `student-login-*`, `admin-login-*`. |
| RBAC (direct API calls + UI) | **Pass** | API: P1/P2 (401 `MISSING_TOKEN`/`INVALID_TOKEN`), A1/A4 (STUDENT 403 `ADMIN_REQUIRED` on `/api/users`), W1/W2/W6/W10 (supplier writes: anon 401, STUDENT 403), W12 (tampered token 401), A2/W4-W11 (ADMIN 2xx). UI: `admin-login-student-denied-desktop.png` (admin gate refuses a STUDENT login); student app shows no admin controls (`student-spots-mobile.png`). |
| Supplier CRUD | **Pass** | API W3-W11: 400 missing fields, 201 `SUP-022`, read-back, PUT 200, toggle, soft delete (`isActive=false`), permanent delete → 404. UI UA11-UA14 with `admin-add-*`, `admin-edit-modal-desktop.png`, `admin-delete-*`. `test:d2` supplier block 100 %. |
| Directory (search, filters, sort, pagination, details, no-results) | **Pass** (note) | API S1-S10: 21 seeded rows, by id / by code / 404, search, zone + category filters, sort, `page=1&limit=5` → `totalPages=5`, empty result. UI UA5-UA10 (`admin-search-*`, `admin-filter-*`, `admin-sort-desktop.png`, `admin-page2-desktop.png`, `admin-details-*`), student US5-US6 (`student-spots-*`). Note: `sortBy=name` is byte-order (lower-case names sort last, S8 flagged). |
| UI at desktop and mobile widths; API works with UI stopped | **Pass** (caveat) | 1440 px and 390 px screenshots for both apps (`*-desktop.png`, `*-mobile.png`; mobile has no horizontal overflow, cards replace the table, hamburger drawer `admin-drawer-mobile.png`). With `student-app` and `admin-portal` containers stopped: `GET /` and `/admin/` → 502, `GET /api/suppliers` → 200 (total 21), `POST /api/auth/login` → 200, `:8002` direct → 200. **Caveat:** the admin portal only renders on `http://localhost:5174/`; `http://localhost/admin/` through nginx renders the student app because the Vite assets are root-absolute. |
| Reproducibility (fresh start from README; data survives restart) | **Pass** (notes) | Fresh volume: `docker compose up --build -d` → both services applied their Prisma migrations and seeded (`[seed] Done. created=21`, 3 users). `docker compose restart` of the whole stack: 21 suppliers still there, `alice` still logs in, seed reports `created=0 updated=21`. Notes: `.env` must hold `JWT_PRIVATE_KEY`/`JWT_PUBLIC_KEY` first (`npm run generate:jwt-keys -- --print > .env`); on this machine ports 5432 and 5672/15672 were taken by native services, so an override mapped postgres to 5440 and rabbitmq to 5673/15673; restarting only `user-service`/`supplier-service` leaves nginx with stale upstream IPs (502 on `/api/*`) until the gateway restarts. `npm run test:d2`: 40/44, the 4 failures are the suite's stale 501 expectations for the now-implemented `GET /api/users` and the non-existent `GET /api/users/:id`. |

## Check IDs

| Family | Covers | Defined in |
|---|---|---|
| R1–R5 | registration | `scripts/uat/uat-d2-api.mjs` |
| L1–L10 | login, token claims, refresh rotation, replay, logout | same |
| P1–P9 | profile, protected fields, password change | same |
| A0–A11 | admin user management, role lifecycle edge cases | same |
| S1–S11 | supplier reads: by id and code, search, filter, sort, pagination, direct port | same |
| W1–W12 | supplier writes: RBAC and CRUD | same |
| UA1–UA16, UM1–UM3 | admin portal desktop and mobile | `scripts/uat/uat-d2-ui.mjs` |
| US1–US9, UD1 | student app mobile and desktop | same |

## Reproduce

```bash
npm run generate:jwt-keys -- --print > .env        # once
docker compose up --build -d
node scripts/uat/uat-d2-api.mjs
npm i --no-save playwright@1.63.0 && npx playwright install chromium
node scripts/uat/uat-d2-ui.mjs
docker compose stop user-service supplier-service && npm run test:d2 && docker compose start user-service supplier-service
```
