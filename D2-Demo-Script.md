<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Sonnet 5.5 subagent, Claude Fable 5.1 session), date: 2026-10-18
Scope: Marked as the historical D2 record; corrected forward-looking statements and removed links to deleted repo paths.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Demo set-up and the step-by-step demo tables, gathered from the Part 1 and Part 2 pages so the whole demo is one page. Facts as built and the authors' statements quoted word for word; no rationale, trade-off or justification written by the AI.
Author review: <to be completed by Reallyeasy1>
-->

[[Milestone D2]] › Demo script

# D2 Demo script

*Historical record of the D2 progress check (Week 7), as built on `main` @ 43ce6f0 on 2026-09-30. The current system is described on [[Architecture]] and [[Milestone D3]].*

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

**Show** `diagrams/auth-sequence.md`, since removed from the repo in #113 and #117 (same content on [[D2 Diagrams]]) (allowed / denied supplier action), then:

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

Filters combine with AND. Full contract: `api/supplier-service.yaml`, since removed from the repo in #113 and #117.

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
- The student app has a hard-coded fallback list used only when the API call fails (`apps/student-app/src/App.tsx`). Its wallet and escrow figures are mock data (Credit Service built in #91).

**Show** the live apps, or the screenshots in the team's local `docs/evidence/d2/screenshots/` (`admin-*-desktop.png`, `admin-*-mobile.png`, `student-*`).

## 7. Copy-paste commands (Git Bash; in PowerShell use `curl.exe` and `bash` for the `$(...)` lines)

```bash
GW=http://localhost
J='Content-Type: application/json'
tok() { node -pe 'JSON.parse(require("fs").readFileSync(0,"utf8")).data.accessToken'; }

# 1. wrong password -> 401 INVALID_CREDENTIALS [L1]
curl -s -X POST $GW/api/auth/login -H "$J" -d '{"email":"alice@u.nus.edu","password":"wrong"}'; echo

# 2. login as alice (STUDENT) and admin; keep the tokens and alice's cookie [L2]
ALICE=$(curl -s -c alice.txt -X POST $GW/api/auth/login -H "$J" -d '{"email":"alice@u.nus.edu","password":"Password123!"}' | tok)
ADMIN=$(curl -s -X POST $GW/api/auth/login -H "$J" -d '{"email":"admin@nus.edu.sg","password":"Password123!"}' | tok)
node -pe 'Buffer.from(process.argv[1].split(".")[1],"base64url").toString()' "$ALICE"   # claims: sub, sid, role, iat, exp, iss, aud [L3]

# 3. profile without a token -> 401 MISSING_TOKEN [P1]; with it -> 200 [P3]
curl -s $GW/api/users/me; echo
curl -s $GW/api/users/me -H "Authorization: Bearer $ALICE"; echo

# 4. user list: alice -> 403 ADMIN_REQUIRED [A1]; admin -> 200 [A2]   (trailing slash matters through nginx)
curl -s $GW/api/users/ -H "Authorization: Bearer $ALICE"; echo
curl -s $GW/api/users/ -H "Authorization: Bearer $ADMIN"; echo

# 5. refresh rotates the cookie; replaying the old cookie -> 401 [L6, L7]
cp alice.txt old.txt
curl -s -b alice.txt -c alice.txt -X POST $GW/api/auth/refresh | tok; echo
curl -s -b old.txt -X POST $GW/api/auth/refresh; echo

# 6. supplier write, cross-service RBAC: no token 401 [W1], alice 403 [W2], admin 201 [W4], tampered 401 [W12]
BODY='{"name":"Demo Cafe","campusZone":"COM3","exactLocation":"COM3 Level 1","category":"Food","building":"COM3","floor":"1"}'
curl -s -X POST $GW/api/suppliers -H "$J" -d "$BODY"; echo
curl -s -X POST $GW/api/suppliers -H "$J" -H "Authorization: Bearer $ALICE" -d "$BODY"; echo
curl -s -X POST $GW/api/suppliers -H "$J" -H "Authorization: Bearer $ADMIN" -d "$BODY"; echo
curl -s -X POST $GW/api/suppliers -H "$J" -H "Authorization: Bearer ${ADMIN%????}AAAA" -d "$BODY"; echo

# 7. duplicate -> 409 with the existing record; missing building -> 400 [W3]
curl -s -X POST $GW/api/suppliers -H "$J" -H "Authorization: Bearer $ADMIN" -d "$BODY"; echo
curl -s -X POST $GW/api/suppliers -H "$J" -H "Authorization: Bearer $ADMIN" -d '{"name":"No Building","campusZone":"COM3","exactLocation":"x","category":"Food"}'; echo

# 8. profile protection: role in the body -> 400 INVALID_INPUT [P5]
curl -s -X PATCH $GW/api/users/me -H "$J" -H "Authorization: Bearer $ALICE" -d '{"role":"ADMIN"}'; echo

# 9. supplier queries (no token) [S5, S6, S8, S9]
curl -s "$GW/api/suppliers?search=coffee" | node -pe 'JSON.parse(require("fs").readFileSync(0,"utf8")).data.suppliers.map(s=>s.name)'
curl -s "$GW/api/suppliers?campusZone=COM3&sortBy=name&sortOrder=desc&page=1&limit=5" | node -pe 'const d=JSON.parse(require("fs").readFileSync(0,"utf8")).data; [d.total,d.totalPages,d.suppliers.map(s=>s.name)]'

# 10. role lifecycle: promote bob, then admin on own id -> 403 SELF_ACTION_FORBIDDEN
BOB=$(curl -s $GW/api/users/ -H "Authorization: Bearer $ADMIN" | node -pe 'JSON.parse(require("fs").readFileSync(0,"utf8")).data.users.find(u=>u.email==="bob@u.nus.edu").userId')
ME=$(node -pe 'JSON.parse(Buffer.from(process.argv[1].split(".")[1],"base64url")).sub' "$ADMIN")
curl -s -X PATCH $GW/api/users/$BOB/toggle-role -H "Authorization: Bearer $ADMIN"; echo   # userRole ADMIN
curl -s -X PATCH $GW/api/users/$BOB/toggle-role -H "Authorization: Bearer $ADMIN"; echo   # back to STUDENT
curl -s -X PATCH $GW/api/users/$ME/toggle-role  -H "Authorization: Bearer $ADMIN"; echo   # 403

# clean up the demo supplier (permanent delete)
ID=$(curl -s "$GW/api/suppliers?search=Demo%20Cafe" | node -pe 'JSON.parse(require("fs").readFileSync(0,"utf8")).data.suppliers[0].id')
curl -s -X DELETE "$GW/api/suppliers/$ID?permanent=true" -H "Authorization: Bearer $ADMIN"; echo
rm -f alice.txt old.txt
```

Alternatives that need no typing: run the Postman collection (`tests/postman/`) folder by folder, or `node scripts/uat/uat-d2-api.mjs` and read the PASS lines aloud. Both are in [[Testing and Evidence]].

## 8. If the stack fails

`docker compose restart api-gateway` for 502s; `docker compose down -v && docker compose up --build -d` for a full reset (2 minutes). Last resort: [[D2 Screenshots]] and the tables above.
