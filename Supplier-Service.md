<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Fable 5.1), date: 2026-10-19
Scope: Added a "How it works" section: component, list-query pipeline, create-with-duplicate-check and availability diagrams (Mermaid) with descriptions, drawn from services/supplier-service on main @ 6327aac. No design or rationale content.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Opus 5.5 subagent, Claude Fable 5.1 session), date: 2026-10-18
Scope: Verified every route, config key and behaviour against services/supplier-service on main @ 7f2d972 and updated what changed since 2026-09-30: entry point src/index.ts with routes and repository in src/suppliers/, case-insensitive in-memory sort (issue #110), isActive filter when omitted, supplier-code fallback, the location-uniqueness migration, unit tests, CI. Replaced links to the deleted docs/services/ and docs/api/ files.
Author review: <to be completed by the service owner>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Wrote this wiki page from docs/services/supplier-service.md and docs/api/supplier-service.yaml on main @ 43ce6f0. Facts as built; no rationale or design content.
Author review: <to be completed by the service owner>
-->

# Supplier Service

Port **8002**, database **`supplier_db`**, entry `services/supplier-service/src/index.ts`; routes in `src/suppliers/supplierRoutes.ts`, queries in `src/suppliers/supplierRepository.ts`. A directory of verified suppliers and pickup locations: everyone can list, search, filter, sort, paginate and read details; administrators create, edit, toggle availability and remove records. The Order Service reads a supplier from it when an errand is created.

Sources of truth: the code above, request / response types in [`packages/common-dtos/src/index.ts`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/packages/common-dtos/src/index.ts). The former `docs/services/supplier-service.md` and `docs/api/supplier-service.yaml` were removed by #113 / #117.

## How it works

Diagrams drawn from the code on main @ 6327aac (service code unchanged since 7f2d972).

### Components

```mermaid
flowchart LR
  ANY["anyone (no token)"] -->|"GET /api/suppliers<br/>GET /api/suppliers/:id"| R["suppliers/supplierRoutes.ts"]
  ADM["admin portal<br/>(Bearer token, role ADMIN)"] -->|"POST, PUT /:id,<br/>PATCH /:id/toggle, DELETE /:id"| R
  OS["order-service"] -->|"GET /api/suppliers/:id<br/>when an errand is created"| R
  R --> AUTH["@campus-errand/auth<br/>authenticateToken + requireAdmin<br/>on the write routes only"]
  R --> REPO["suppliers/supplierRepository.ts<br/>filters in SQL, sort and page in memory"]
  REPO --> DB[("supplier_db<br/>suppliers")]
  SEED["database/seed.ts<br/>21 CSV rows, upsert by supplierCode<br/>on every container boot"] --> DB
```

The service has one table and no background workers. Reads are public; writes need an `ADMIN` access token, verified locally with the public key. The Order Service is its only service-to-service caller.

### Listing: filter in SQL, sort and page in memory

```mermaid
flowchart TD
  Q["GET /api/suppliers with search, campusZone, category,<br/>isActive, sortBy, sortOrder, page, limit"] --> W["WHERE: campusZone and category by case-insensitive equality;<br/>isActive only when exactly true or false;<br/>search as case-insensitive contains over<br/>name, exactLocation, building, description, supplierCode"]
  W --> F["prisma.supplier.findMany({ where })<br/>every matching row is loaded"]
  F --> S["sort in memory: sortBy in name, campusZone, category,<br/>createdAt, supplierCode (anything else: name);<br/>text with localeCompare('en', sensitivity base),<br/>createdAt numerically; ties broken by id"]
  S --> P{"page or limit sent?"}
  P -- yes --> SL["page at least 1; limit 1 to 100, default 10;<br/>slice the sorted array"]
  P -- no --> ALL["the whole sorted list as one page"]
  SL --> OUT["{ suppliers, total, page, limit, totalPages }"]
  ALL --> OUT
```

Sorting happens after the query because the Postgres image compares text by byte, which puts `he by He Brews` after every capitalised name; `localeCompare` with base sensitivity ignores case. The trade-off is that every matching row is loaded before paging, which is fine for a directory of a few hundred rows and is tracked in issue #110.

### Creating a supplier and the duplicate rule

```mermaid
sequenceDiagram
  actor A as Admin
  participant R as supplierRoutes.ts
  participant REPO as supplierRepository.ts
  participant DB as supplier_db
  A->>R: POST /api/suppliers (Bearer token, role ADMIN)
  R->>R: required and non-blank after trim: name, campusZone, exactLocation, category, building, floor
  R->>REPO: findDuplicateLocation(name, category, building, floor)
  REPO->>DB: SELECT one row equal on all four, ignoring case
  alt a row matches
    R-->>A: 409 with duplicate {name, category, building, floor}
  else no match
    R->>REPO: createSupplier
    REPO->>DB: supplierCode given? else COUNT(*) + 1 as SUP-NNN, or SUP-<last 4 digits of now> if that code exists
    REPO->>DB: INSERT (isActive true)
    alt the unique index suppliers_location_case_insensitive_uq fires (two concurrent creates)
      DB-->>R: P2002
      R-->>A: 409 without the duplicate object
    else inserted
      R-->>A: 201 supplier
    end
  end
```

The pre-check gives the portal a readable message with the conflicting record; the expression index on `LOWER(name), LOWER(category), LOWER(building), LOWER(floor)` is the guarantee when two creates race. `PUT /:id` runs the same pre-check, excluding the record being edited.

### Availability

```mermaid
stateDiagram-v2
  [*] --> Active : POST (isActive true) or the seed
  Active --> Inactive : PATCH /:id/toggle, DELETE /:id (soft delete), PUT with isActive false
  Inactive --> Active : PATCH /:id/toggle, PUT with isActive true
  Active --> Removed : DELETE /:id?permanent=true
  Inactive --> Removed : DELETE /:id?permanent=true
  Removed --> [*]
  note right of Inactive
    Still listed unless isActive=true is sent.
    order-service refuses a new errand for it (400).
    Existing orders keep their copied supplierName.
  end note
```

There is no `version` column, so two admins editing the same record are last-write-wins, and `DELETE` does not check whether any order references the supplier (orders keep the `supplierName` and `campusZone` copied at creation).

## Run

```bash
docker compose up postgres -d
npm run db:migrate --workspace=@campus-errand/supplier-service   # prisma migrate dev; only when the schema changed
npm run db:seed    --workspace=@campus-errand/supplier-service   # 21 rows from data/csv/supplier-seed-data.csv
npm run dev:supplier
```

In Docker the container runs `prisma migrate deploy`, then the seed, then `exec node dist/index.js`. The service registers no SIGTERM handler; Compose's `init: true` delivers the signal.

## Configuration

| Variable | Used for | Default |
|---|---|---|
| `PORT` | HTTP port | `8002` |
| `DATABASE_URL` | Prisma connection (read by the Prisma schema) | required; Compose: `postgresql://postgres:postgres@postgres:5432/supplier_db` |
| `JWT_PUBLIC_KEY` | Ed25519 access-token verification | required; the service throws at start without it |
| `JWT_ISSUER` | required `iss` claim | `friend-on-campus-user-service` |
| `JWT_AUDIENCE` | required `aud` claim | `friend-on-campus-services` |
| `SEED_CSV_PATH` | seed input (also the seed's first argument) | `data/csv/supplier-seed-data.csv` |

The service never calls the User Service. It verifies tokens locally through `@campus-errand/auth`; `docker-compose.yml` does not give it the private key.

## API (mounted at `/api/suppliers`)

All responses are `{ success, data }` on success.

### Reads (no token)

| Method and path | Result |
|---|---|
| `GET /api/suppliers` | 200 `{ suppliers, total, page, limit, totalPages }` |
| `GET /api/suppliers/:id` | 200 supplier; `:id` may be the uuid or the `supplierCode` (`SUP-007`); 404 otherwise |

Query parameters for the list:

| Parameter | Effect |
|---|---|
| `search` | case-insensitive "contains" over `name`, `exactLocation`, `building`, `description`, `supplierCode`; whitespace-only is ignored |
| `campusZone`, `category` | case-insensitive equality filters |
| `isActive` | `true` or `false` filters; omitted (or any other value) returns active and inactive suppliers |
| `sortBy` | `name`, `campusZone`, `category`, `createdAt`, `supplierCode`; anything else falls back to `name` |
| `sortOrder` | `desc` only when exactly `desc`, otherwise ascending |
| `page`, `limit` | pagination applies only when one of them is sent; default page 1, limit 10, maximum 100; without them the whole list is one page |

Filters combine with AND. The matching rows are sorted in memory after the query: text fields with `localeCompare('en', { sensitivity: 'base' })`, so letter case is ignored (`he by He Brews` sorts among the H names), `createdAt` by time, ties by `id` so pages are stable. Whether to keep the in-memory sort or move to a database collation is open in issue #110.

Example: `GET /api/suppliers?campusZone=COM3&category=Food&sortBy=name&page=1&limit=5`

### Writes (access token with `role: ADMIN`)

| Method and path | Body | Success | Errors |
|---|---|---|---|
| `POST /api/suppliers` | `CreateSupplierRequest`; required `name, campusZone, exactLocation, category, building, floor`; optional `supplierCode, description, latitude, longitude, startingTime, closingTime, imageUrl` | 201 supplier, `isActive: true`; `supplierCode` generated as `SUP-NNN` (row count + 1) when not supplied, or `SUP-<4 digits of the time>` if that code is taken | 400 missing or whitespace-only required field; 401; 403; 409 duplicate |
| `PUT /api/suppliers/:id` | any subset of fields, including `isActive` | 200 supplier | 400 when `name`, `category`, `building` or `floor` is sent blank; 401; 403; 404; 409 duplicate |
| `PATCH /api/suppliers/:id/toggle` | — | 200 supplier with `isActive` flipped | 401; 403; 404 |
| `DELETE /api/suppliers/:id` | — | 200; soft delete sets `isActive=false` | 401; 403; 404 |
| `DELETE /api/suppliers/:id?permanent=true` | — | 200; the row is removed | 401; 403; 404 |

Write routes look up `:id` by uuid only (no `supplierCode` fallback).

Duplicate rule (since PR #93): a supplier whose `name`, `category`, `building` and `floor` match another one, trimmed and ignoring case, is rejected:

```json
{
  "success": false,
  "error": "A supplier already exists with this name, category, and location.",
  "duplicate": { "name": "Smooy", "category": "Food", "building": "COM3", "floor": "1" }
}
```

A unique index backs the rule, so a duplicate that slips past the pre-check (two concurrent creates) is also answered with 409, without the `duplicate` object.

Denials: no token → 401 `MISSING_TOKEN`; bad signature, issuer or audience → 401 `INVALID_TOKEN`; expired → 401 `TOKEN_EXPIRED`; `STUDENT` → 403 `ADMIN_REQUIRED`. Other errors have no `code` field: `{ success: false, error: "<message>" }`; a 500 returns the underlying error message.

### Service endpoint

`GET /health` → `{ service: "supplier-service", status: "UP", port, timestamp }` (the Compose healthcheck). There is no `/ready`.

## Data

One table, `suppliers`, no relations. Migrations `20260919090038_init` and `20260929134701_add_location_uniqueness`.

| Column | Type | Notes |
|---|---|---|
| `id` | text PK | uuid stored as text |
| `supplier_code` | text unique | `SUP-NNN` |
| `name`, `campus_zone`, `exact_location`, `category` | text | required; `category` is not validated against the `SupplierCategory` list (Beverages, Food, Printing, Parcels, Shopping, General) |
| `building`, `floor` | text | required since #93; part of the uniqueness rule |
| `description`, `latitude`, `longitude`, `starting_time`, `closing_time`, `image_url` | nullable | `latitude`/`longitude` are stored and returned; no query uses them |
| `is_active` | boolean | default true |
| `created_at`, `updated_at` | timestamp | |

Indexes: primary key; unique on `supplier_code`; unique expression index `suppliers_location_case_insensitive_uq` on `LOWER(name), LOWER(category), LOWER(building), LOWER(floor)` (migration `20260929134701_add_location_uniqueness`). Diagram: [[Data Model]].

## Seed

`src/database/seed.ts` upserts the 21 rows of `data/csv/supplier-seed-data.csv` by `supplierCode` on every container boot (`created=21` on a fresh volume, then `created=0 updated=21`). It puts the seeded rows' fields back to the CSV values; rows created through the API are not touched. Every CSV row has a building and floor and no two rows collide on the uniqueness rule.

## Behaviour worth knowing

- No `version` column, so concurrent edits are last-write-wins.
- `DELETE` does not check whether any order references the supplier. The Order Service rejects a new errand for an inactive supplier (400) and answers 503 if this service is unreachable.
- The migration that made `building` and `floor` NOT NULL has no backfill. On a volume that already holds a supplier without them (possible through the admin portal before #93), `prisma migrate deploy` fails and the service does not start; `docker compose down -v` recreates the volume.
- The whole filtered result is loaded before sorting and paging (code comment in `supplierRepository.ts`, issue #110).

## Tests

| Suite | Command | Covers |
|---|---|---|
| Unit, 48 tests (2026-10-18) | `npm run test:unit --workspace=@campus-errand/supplier-service` | `test/supplierRepository.test.ts`, `test/supplierRoutes.test.ts`; Prisma client and repository replaced with `mock.module` |
| D2 E2E | `npm run test:d2` | Scenarios 5 (queries and pagination) and 6 (cross-service RBAC and CRUD) |
| API UAT | `node scripts/uat/uat-d2-api.mjs` | H3, S1–S11, W1–W12 |
| Postman | `tests/postman/` | folders 4–5 |

See [[Testing and Evidence]].
