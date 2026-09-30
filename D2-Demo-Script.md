<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Demo set-up and the step-by-step demo tables, gathered from the Part 1 and Part 2 pages so the whole demo is one page. Facts as built and the authors' statements quoted word for word; no rationale, trade-off or justification written by the AI.
Author review: <to be completed by Reallyeasy1>
-->

[[Milestone D2]] › Demo script

# D2 Demo script

Run in this order; every step is a fact from the current `main` with its UAT check ID. Roles: `alice` is a STUDENT, `admin` is the ADMIN, password `Password123!`.

## 0. Set-up

```bash
npm run generate:jwt-keys -- --print > .env    # once
docker compose up --build -d
```

| Thing | Value |
|---|---|
| Seed accounts | `alice`, `bob` (`STUDENT`), `admin` (`ADMIN`); password `Password123!` |
| Student app | `http://localhost/` |
| Admin portal | `http://localhost:5174/` — not `http://localhost/admin/`, which renders the student app (conflicts row 19) |
| API through the gateway | `http://localhost/api/...` |
| Services directly | User `:8001`, Supplier `:8002` |
| Scripted checks | `node scripts/uat/uat-d2-api.mjs` (56/63), `node scripts/uat/uat-d2-ui.mjs` (29/29) |

After restarting a single service, restart `api-gateway` too, or `/api/*` returns 502.

## 1. Authentication and RBAC (User Service)

| Step | Call | Expected |
|---|---|---|
| 1 | `POST /api/auth/login` wrong password | 401 `INVALID_CREDENTIALS` [L1] |
| 2 | `POST /api/auth/login` as `alice` | 200, access token, `Set-Cookie` HttpOnly [L2] |
| 3 | `GET /api/users/me` without a token | 401 `MISSING_TOKEN` [P1] |
| 4 | `GET /api/users/me` with alice's token | 200 profile [P3] |
| 5 | `GET /api/users/` with alice's token | 403 `ADMIN_REQUIRED` [A1] |
| 6 | `GET /api/users/` with admin's token | 200 user list [A2] |
| 7 | `POST /api/auth/refresh`, then replay the old cookie | 200, then 401 [L6, L7] |

Use the trailing slash on `/api/users/` through the gateway; without it nginx answers 301 [A0].

## 2. Cross-service RBAC (Supplier Service verifies the User Service's token)


**Facts**
- Supplier Service imports `@campus-errand/auth` and verifies the token locally with `JWT_PUBLIC_KEY`, `JWT_ISSUER` and `JWT_AUDIENCE`.
- It makes no call to User Service. `docker-compose.yml` gives it the public key only, not the private key.
- Reads (`GET`) have no auth middleware. Writes need a valid token with `role` = `ADMIN`.

**Show** [`diagrams/auth-sequence.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/diagrams/auth-sequence.md) (allowed / denied supplier action), then:

| Step | Call | Expected |
|---|---|---|
| 1 | `POST /api/suppliers` without a token | 401 `MISSING_TOKEN` [W1] |
| 2 | Same, alice's token | 403 `ADMIN_REQUIRED` [W2] |
| 3 | Same, admin's token | 201, `SUP-NNN` code [W4] |
| 4 | Same, admin's token with one character of the signature changed | 401 `INVALID_TOKEN` [W12] |

## 3. Protected profile fields

**Facts**
- The endpoint accepts `username` only. A body containing `role`, `status`, `userId` or `email` is rejected with 400 `INVALID_INPUT` and nothing is changed [P5].
- Email cannot be changed after registration.
- The student app's Profile page shows Email, Role and Status as read-only [US8].

**Show** `PATCH /api/users/me` with `{"role":"ADMIN"}` as alice → 400, then `GET /api/users/me` → still `STUDENT`.


## 4. Supplier query patterns

| Pattern | Call | Check |
|---|---|---|
| All suppliers | `GET /api/suppliers` | S1 |
| By id | `GET /api/suppliers/<uuid>` | S2 |
| By supplier code | `GET /api/suppliers/SUP-001` | S3 |
| Unknown id | `GET /api/suppliers/<unknown>` → 404 | S4 |
| Search | `GET /api/suppliers?search=coffee` | S5, S10 |
| By location | `GET /api/suppliers?campusZone=<zone>` | S6 |
| By type | `GET /api/suppliers?category=<category>` | S7 |
| Sort | `GET /api/suppliers?sortBy=name&sortOrder=desc` | S8 |
| Paginate | `GET /api/suppliers?page=1&limit=5` → `total`, `totalPages` | S9 |

Filters combine with AND. Full contract: [`api/supplier-service.yaml`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/api/supplier-service.yaml).

**Behaviour the mentor may notice**
- `sortBy=name` is case-sensitive: `he by He Brews` sorts after `TOMORO COFFEE` [S8].
- An unsupported `sortBy` falls back to `name`; the D2 plan expects 400.
- Pagination applies only when `page` or `limit` is sent (default limit 10, max 100).

## 5. Supplier CRUD through the API, without the UI

**Facts and demo order** (admin token)

| Step | Call | Expected |
|---|---|---|
| Create, fields missing | `POST /api/suppliers` | 400 [W3] |
| Create, same name, category, building and floor as an existing supplier | `POST /api/suppliers` | 409 with a `duplicate` object |
| Create | `POST /api/suppliers` | 201, `SUP-022` [W4] |
| Read back | `GET /api/suppliers/<id>` | 200 [W5] |
| Update | `PUT /api/suppliers/<id>` | 200 [W7] |
| Toggle | `PATCH /api/suppliers/<id>/toggle` | `isActive` flipped [W8] |
| Soft delete | `DELETE /api/suppliers/<id>` | row kept, `isActive=false` [W9] |
| Permanent delete | `DELETE /api/suppliers/<id>?permanent=true` | row gone, then 404 [W11] |

**Independent of the UI**
- `http://localhost:8002/api/suppliers` answers directly [S11].
- `docker compose stop student-app admin-portal`: `GET /` and `/admin/` → 502, `GET /api/suppliers` → 200 (21 rows), `POST /api/auth/login` → 200.

**Database connection** — `docker exec -it campuserrand-postgres psql -U postgres -d supplier_db -c "select supplier_code, name, is_active from suppliers order by supplier_code;"`

## 6. Supplier management UI at desktop and mobile widths


**Facts**

| Workflow | Where | Check |
|---|---|---|
| View records | Admin portal table (desktop), cards (mobile) | UA3, UM1 |
| Search, including no results | Admin portal | UA5, UA6 |
| Filter | Admin portal | UA7 |
| Sort | Admin portal | UA8 |
| Paginate (page size 8) | Admin portal | UA9 |
| Details | Admin portal modal | UA10, UM3 |
| Create | Admin portal | UA11 |
| Edit | Admin portal | UA12 |
| Delete, soft and permanent | Admin portal | UA13, UA14 |
| Browse and search as a student | Student app Spots tab | US5, US6 |

- Viewports checked: 1440 px and 390 px. At 390 px there is no horizontal overflow and the navigation becomes a hamburger drawer.
- Live data: both apps fetch `/api/suppliers`; every admin write goes through the API and was confirmed by reading it back from the API.
- The student app has a hard-coded fallback list used only when the API call fails (`apps/student-app/src/App.tsx`). Its wallet and escrow figures are mock data.

**Show** the live apps, or the screenshots in the team's local `docs/evidence/d2/screenshots/` (`admin-*-desktop.png`, `admin-*-mobile.png`, `student-*`).
