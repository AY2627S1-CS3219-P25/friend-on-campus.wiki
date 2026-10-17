<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Sonnet 5.5 subagent, Claude Fable 5.1 session), date: 2026-10-18
Scope: Marked as the historical D2 record; corrected forward-looking statements and removed links to deleted repo paths.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Part 2 of the D2 instructions (Supplier Service, points 1-5), moved from the Milestone D2 page; content from docs/d2-question-guide.md on main @ 43ce6f0. Facts as built and the authors' statements quoted word for word; no rationale, trade-off or justification written by the AI.
Author review: <to be completed by Reallyeasy1>
-->

[[Milestone D2]] › Part 2 — Supplier Service

# D2 Part 2 — Supplier Service questions

*Historical record of the D2 progress check (Week 7), as built on `main` @ 43ce6f0 on 2026-09-30. The current system is described on [[Architecture]] and [[Milestone D3]].*

Each question has three parts. **Facts**: what the code does, with the UAT check ID in brackets (see [[D2 Evidence]]). **Show**: what to put on screen. **Team's answer**: the "why", written by the team and never by an AI tool ([[Team Conventions]]).

## 1. Database choice and schema design

See also [[Data Model]] and [[Supplier Service]].

### 1a. Which database, and why?

**Facts**
- PostgreSQL 16 through Prisma, database `supplier_db`, separate from `user_db`.
- Every supplier has the same fixed set of columns; five of them are nullable. There are no free-form or nested fields.
- Migrations `20260919090038_init` and `20260929134701_add_location_uniqueness`; seeded with 21 rows from `data/csv/supplier-seed-data.csv` on container start.
- Indexes: primary key, the unique index on `supplier_code`, and a unique index on the lower-cased `name`, `category`, `building` and `floor`.

**Author's statement** — the same as Part 1 §2a (`decisions/0001-database-choice.md`, since removed from the repo in #113 and #117 (same content on [[D2 Design Decisions]])).

**Team's answer** — the PDF asks about structured vs flexible data, query patterns and scalability.

> for database choice, we picked PostgreSQL as it is ACID and can support concurrency, other decisions include MongoDB, MySQL, SQlite.
>
> — Reallyeasy1, 2026-09-28 (the team's answer; recorded in the decision record linked above)

### 1b. Concrete schema

**Facts** — one table, `suppliers`, no relations.

| Column | Type | Notes |
|---|---|---|
| `id` | text, PK | uuid stored as text |
| `supplier_code` | text, unique | `SUP-NNN`, generated when not supplied |
| `name` | text | |
| `campus_zone` | text | |
| `exact_location` | text | |
| `category` | text | not validated against `SupplierCategory` |
| `building`, `floor` | text | required; with `name` and `category` they must be unique, ignoring case |
| `description` | text, nullable | |
| `latitude`, `longitude` | float, nullable | |
| `starting_time`, `closing_time` | text, nullable | |
| `image_url` | text, nullable | |
| `is_active` | boolean | default `true`; soft delete sets `false` |
| `created_at`, `updated_at` | timestamp | |

**Show** `diagrams/supplier-schema.md`, since removed from the repo in #113 and #117 (same content on [[D2 Diagrams]]).

### 1c. Supplier metadata: how stored and queried

| Metadata | Columns | Queried by |
|---|---|---|
| Name | `name` | `search` (contains, case-insensitive), `sortBy=name` |
| Type | `category` | `category` filter (equality, case-insensitive), `sortBy=category` |
| Location | `campus_zone`, `exact_location`, `building`, `floor`, `latitude`, `longitude` | `campusZone` filter; `search` covers `exact_location` and `building` |
| Opening hours | `starting_time`, `closing_time` | returned, not filterable |
| Availability | `is_active` | `isActive` filter |

`latitude` and `longitude` are stored and returned. No query uses them; "by location" means by campus zone or text search.

## 2. Query patterns and API design

### 2a. Key query patterns and their endpoints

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

### 2b. How endpoints use identity and role from the User Service

**Facts** — as in Part 1 §4.

| Request | Response |
|---|---|
| Write without a token | 401 `MISSING_TOKEN` |
| Write with a bad or tampered token | 401 `INVALID_TOKEN` |
| Write with an expired token | 401 `TOKEN_EXPIRED` |
| Write as `STUDENT` | 403 `ADMIN_REQUIRED` |
| Write as `ADMIN` | 2xx |

## 3. CRUD operations in the backend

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

## 4. End-to-end integration

**Facts**
- Path: browser → nginx gateway → Supplier Service → PostgreSQL. `diagrams/component.md`, since removed from the repo in #113 and #117 (same content on [[D2 Diagrams]]).
- A supplier created in the admin portal is readable through the API and is still there after `docker compose restart` [UA11, W5].

| Who | Sees |
|---|---|
| Guest | Supplier list and details through the API |
| `STUDENT` (alice) | Student app Spots directory, search, Post form; no admin controls [US5-US7]; refused by the admin portal login [UA2]; 403 on writes |
| `ADMIN` (admin) | Admin portal: suppliers and users pages; all writes |

## 5. Responsive supplier management UI

See also [[Frontend Apps]].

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
