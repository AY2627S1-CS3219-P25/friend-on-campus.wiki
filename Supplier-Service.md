<!--
AI Assistance Disclosure:
Tool: Antigravity (model: Claude Opus 4.6), date: 2026-10-22
Scope: Synced with main @ 7c43af1 (PRs #159, #162): added GET /ready database probe and Compose healthcheck, deterministic UUIDs in seed.ts (10000000-0000-4000-8000-000000000001..21), and updated unit test count to 49.
Author review: <to be completed by yanhwee>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-10-21
Scope: Refreshed for main @ 3fd1921: the app.ts / config.ts / supplierService.ts split and its typed errors (components, create, update and request-handling diagrams), the SIGTERM handler in index.ts, supplier_svc database role and root .env loading, /images/ seed URLs served by the gateway, prisma/schema.prisma and src/generated/prisma paths, the migrate and dev runners, test:e2e:api.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-10-19
Scope: Added five more "How it works" subsections: reading one supplier and the Order Service's use of it, updating a supplier, soft / permanent delete and toggle, seeding on every boot, request handling and errors (Mermaid sequence diagrams and flowcharts with descriptions), drawn from services/supplier-service, services/order-service/src/clients/supplier.client.ts and the Dockerfile on main @ 6327aac. No design or rationale content.
Author review: <to be completed by Reallyeasy1>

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

Port **8002**, database **`supplier_db`** (role `supplier_svc`), entry `services/supplier-service/src/index.ts`; Express app in `src/app.ts`, settings in `src/config.ts`, routes in `src/suppliers/supplierRoutes.ts`, validation and duplicate rules in `src/suppliers/supplierService.ts`, queries in `src/suppliers/supplierRepository.ts` (split in PR #125). A directory of verified suppliers and pickup locations: everyone can list, search, filter, sort, paginate and read details; administrators create, edit, toggle availability and remove records. The Order Service reads a supplier from it when an errand is created.

Sources of truth: the code above, request / response types in [`packages/common-dtos/src/index.ts`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/packages/common-dtos/src/index.ts). The former `docs/services/supplier-service.md` and `docs/api/supplier-service.yaml` were removed by #113 / #117.

## How it works

Diagrams drawn from the code on main @ 7c43af1.

### Components

```mermaid
flowchart LR
  ANY["anyone (no token)"] -->|"GET /api/suppliers<br/>GET /api/suppliers/:id"| R["suppliers/supplierRoutes.ts<br/>(mounted by app.ts)"]
  ADM["admin portal<br/>(Bearer token, role ADMIN)"] -->|"POST, PUT /:id,<br/>PATCH /:id/toggle, DELETE /:id"| R
  OS["order-service"] -->|"GET /api/suppliers/:id<br/>when an errand is created"| R
  R --> AUTH["@campus-errand/auth<br/>authMiddleware + requireAdmin<br/>built in app.ts, on the write routes only"]
  R --> SVC["suppliers/supplierService.ts<br/>required fields, duplicate rule,<br/>typed errors (400, 404, 409)"]
  SVC --> REPO["suppliers/supplierRepository.ts<br/>filters in SQL, sort and page in memory"]
  REPO --> DB[("supplier_db<br/>suppliers")]
  SEED["database/seed.ts<br/>21 CSV rows, upsert by supplierCode<br/>on every container boot"] --> DB
  GW["gateway /images/<br/>(data/images mounted read-only)"] -. "image_url values<br/>point here" .-> DB
```

The service has one table and no background workers. Reads are public; writes need an `ADMIN` access token, verified locally with the public key. The Order Service is its only service-to-service caller. Supplier photos are not served by this service: the seed stores `/images/<file>.jpeg` and the gateway serves `data/images/` at that path (PR #124).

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
  participant S as supplierService.ts createNewSupplier
  participant REPO as supplierRepository.ts
  participant DB as supplier_db
  A->>R: POST /api/suppliers (Bearer token, role ADMIN)
  R->>S: createNewSupplier(body)
  S->>S: required and non-blank after trim: name, campusZone, exactLocation, category, building, floor (else SupplierValidationError)
  S->>REPO: findDuplicateLocation(name, category, building, floor)
  REPO->>DB: SELECT one row equal on all four, ignoring case
  alt a row matches
    S-->>R: SupplierConflictError with the duplicate
    R-->>A: 409 with duplicate {name, category, building, floor}
  else no match
    S->>REPO: createSupplier
    REPO->>DB: supplierCode given? else COUNT(*) + 1 as SUP-NNN, or SUP-<last 4 digits of now> if that code exists
    REPO->>DB: INSERT (isActive true)
    alt the unique index suppliers_location_case_insensitive_uq fires (two concurrent creates)
      DB-->>S: P2002
      S-->>R: SupplierConflictError without a duplicate
      R-->>A: 409 without the duplicate object
    else inserted
      R-->>A: 201 supplier
    end
  end
```

The pre-check gives the portal a readable message with the conflicting record; the expression index on `LOWER(name), LOWER(category), LOWER(building), LOWER(floor)` is the guarantee when two creates race. `PUT /:id` runs the same pre-check, excluding the record being edited. The rules live in `supplierService.ts` and surface as three error classes (`SupplierValidationError`, `SupplierNotFoundError`, `SupplierConflictError`); `supplierRoutes.ts` only maps them to 400, 404 and 409.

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

### Reading one supplier, and how the Order Service uses it

```mermaid
sequenceDiagram
  actor Req as Requester
  participant OS as order-service
  participant SC as clients/supplier.client.ts
  participant R as supplierRoutes.ts getSupplier
  participant DB as supplier_db
  Req->>OS: POST /api/orders {supplierId, ...}
  OS->>OS: supplierId must be a UUID (400 otherwise)
  OS->>SC: getSupplier(supplierId)
  SC->>R: GET /api/suppliers/:id (no token, 4 s timeout)
  R->>DB: findUnique by id
  alt no row by id
    R->>DB: findUnique by supplierCode
  end
  alt still no row
    R-->>SC: 404 { success false, error "Supplier '<id>' not found" }
    SC-->>OS: not_found
    OS-->>Req: 400 Selected supplier does not exist or is invalid
  else timeout, network error, or any status other than 2xx, 400, 404
    SC-->>OS: unavailable
    OS-->>Req: 503 Supplier service is temporarily unavailable
  else 200 { success true, data }
    R-->>SC: the supplier row
    SC-->>OS: found {id, name, campusZone or "Campus", isActive}
    alt isActive is false
      OS-->>Req: 400 Selected supplier is currently inactive
    else active
      OS->>OS: continue with the escrow reserve, copy supplierName and campusZone onto the order
    end
  end
```

`findSupplierByIdOrCode` in `supplierService.ts` (called by `getSupplier` in `supplierRoutes.ts`) resolves `:id` twice: `getSupplierById` (the uuid primary key) and, when that returns nothing, `getSupplierByCode` (the unique `supplierCode`, for example `SUP-007`). The Order Service only ever sends a uuid, because `validateCreateOrderRequest` in `order.service.ts` rejects anything else before the call. On the order side `supplier.client.ts` folds the answer into three kinds: `not_found` for a 404 or 400 (and for a 200 whose body has no `data`), `unavailable` for a timeout, a network error or any other non-2xx status, and `found` with `campusZone` defaulting to `Campus` when the row has none. `handleCreateOrder` maps those to 400, 503 and 400 as shown, then copies `name` and `campusZone` onto the new order; the supplier row itself is not touched. Listing, filtering and paging are covered under [Listing: filter in SQL, sort and page in memory](#listing-filter-in-sql-sort-and-page-in-memory).

### Updating a supplier

```mermaid
sequenceDiagram
  actor A as Admin
  participant R as supplierRoutes.ts updateSupplier
  participant S as supplierService.ts updateExistingSupplier
  participant REPO as supplierRepository.ts
  participant DB as supplier_db
  A->>R: PUT /api/suppliers/:id (Bearer token, role ADMIN), any subset of fields
  R->>S: updateExistingSupplier(id, body)
  S->>REPO: getSupplierById(id), uuid only
  alt no row
    S-->>R: SupplierNotFoundError
    R-->>A: 404 Supplier '<id>' not found
  else row found
    S->>S: name, category, building, floor: absent is fine, present but blank after trim is SupplierValidationError "<field> cannot be empty" (400)
    S->>S: effective = body value if sent, else the stored value, trimmed
    S->>REPO: findDuplicateLocation(effective name, category, building, floor, excludeId = id)
    REPO->>DB: findFirst, all four equal ignoring case, id not equal to this record
    alt another record matches
      S-->>R: SupplierConflictError with the duplicate
      R-->>A: 409 with duplicate {name, category, building, floor}
    else no match
      S->>REPO: updateSupplier(id, body)
      REPO->>DB: UPDATE only the fields that were sent (text trimmed, category as sent, isActive as sent)
      alt the unique index suppliers_location_case_insensitive_uq fires (a concurrent write took the spot)
        DB-->>S: P2002
        S-->>R: SupplierConflictError without a duplicate
        R-->>A: 409 without the duplicate object
      else updated
        R-->>A: 200 { data: supplier, message "Supplier updated successfully" }
      end
    end
  end
```

A `PUT` is a partial update: `updateSupplier` in `supplierRepository.ts` copies only the keys present in the body into the Prisma `data`, trimming every text field except `category`, and `isActive` can be set directly this way (the same effect as a toggle). The duplicate pre-check (`updateExistingSupplier` in `supplierService.ts`) runs on the merged, post-update values so that editing an unrelated field never trips over the record's own name and location. `:id` must be the uuid here: unlike `GET /:id`, the write routes do not fall back to `supplierCode`. The `suppliers` table has no `version` column, so two admins saving the same record are last-write-wins.

### Soft delete, permanent delete and toggle

```mermaid
flowchart TD
  T["PATCH /api/suppliers/:id/toggle"] --> TL["findUnique by uuid"]
  TL --> TF{"row?"}
  TF -- no --> N404["404 Supplier '<id>' not found"]
  TF -- yes --> TU["UPDATE is_active = NOT is_active"]
  TU --> TR["200 { data: the updated row,<br/>message: Supplier activated / deactivated successfully }"]
  D["DELETE /api/suppliers/:id"] --> DL["getSupplierById, uuid only"]
  DL --> DF{"row?"}
  DF -- no --> N404
  DF -- yes --> DP{"query permanent = true?"}
  DP -- no --> SOFT["UPDATE is_active = false"]
  SOFT --> SR["200 { success, message: Supplier marked as inactive<br/>(soft delete to preserve order history) }"]
  DP -- yes --> HARD["DELETE the row"]
  HARD --> HR["200 { success, message: Supplier permanently deleted }"]
```

Toggle and soft delete (`toggleSupplierStatus` and `removeSupplier` in `supplierService.ts`) both write `is_active` only; a soft-deleted supplier is an ordinary inactive row that `PATCH /:id/toggle` (or `PUT` with `isActive: true`) brings back, which is why the [Availability](#availability) state machine has no separate "deleted" state. The delete responses carry no `data`, only `success` and `message`. A permanent delete is a plain `prisma.supplier.delete`: nothing checks whether orders reference the supplier, and a seeded supplier removed this way is recreated by the next container boot (next subsection). Any database error on these routes is a 500 with `err.message`.

### Seeding on every boot

```mermaid
flowchart TD
  CMD["container CMD: prisma migrate deploy,<br/>then node dist/database/seed.js,<br/>then exec node dist/index.js"] --> READ["read data/csv/supplier-seed-data.csv<br/>(UTF-8, falls back to windows-1252), 21 data rows"]
  READ --> HDR{"header equals the 10 expected columns?"}
  HDR -- no --> FAIL["throw: seed logs [seed] Failed,<br/>exit code 1, the service does not start"]
  HDR -- yes --> ROW["for row i: supplierCode = SUP-00i (by position),<br/>Building and Floor required, Latitude / Longitude numeric or empty,<br/>campusZone derived from the building name,<br/>exactLocation = Location Description or Building Level Floor"]
  ROW --> BAD{"row valid?"}
  BAD -- no --> FAIL
  BAD -- yes --> UP["upsert by supplierCode<br/>(imageUrl = the CSV's ImageURL, e.g. /images/ANNA.jpeg)"]
  UP --> EX{"row exists?"}
  EX -- no --> CR["create with deterministic UUID 10000000-...-0000000000XX and isActive true"]
  EX -- yes --> UPD["overwrite name, campusZone, exactLocation, category,<br/>description, building, floor, latitude, longitude,<br/>times and imageUrl. Keep isActive, id, createdAt"]
  CR --> NEXT{"more rows?"}
  UPD --> NEXT
  NEXT -- yes --> ROW
  NEXT -- no --> DONE["[seed] Done. created=n updated=m"] --> START["node dist/index.js, GET /health answers UP and GET /ready probes SELECT 1"]
```

`seed.ts` parses the CSV itself (quoted fields, Windows line endings) and assigns codes by row position, so row 7 of the file is always `SUP-007`; renumbering the CSV renumbers the suppliers. The `ImageURL` column holds gateway-relative paths such as `/images/ANNA.jpeg` (five files in `data/images/`, mounted read-only into the `api-gateway` container and served by its `location /images/` with a 7-day `expires`), so the apps load supplier photos through `http://localhost/images/…` rather than from an external host. `mapBuildingToCampusZone` turns the building name into one of the zones the apps filter by (`COM3`, `UTown`, `PGPR`, `Central Lib`, `FASS`, `Science`, `Engineering`, otherwise the building name itself, or `Kent Ridge` when empty). On an existing row the upsert rewrites every descriptive column but leaves `isActive` alone, so an admin's soft delete of a seeded supplier survives a restart, while an admin's edit of its name or location is undone. Rows are upserted one by one without a transaction: a bad row stops the seed with `process.exitCode = 1` after the earlier rows were already written, and because the Dockerfile chains the three commands with `&&`, the service process is not started. `npm run db:seed` on the host does the same, minus the start-up consequence.

### Request handling and errors

```mermaid
flowchart LR
  REQ["request to /api/suppliers"] --> ROUTE{"route"}
  ROUTE -- "GET /, GET /:id" --> H["handler"]
  ROUTE -- "POST, PUT, PATCH, DELETE" --> AUTH["authMiddleware<br/>(@campus-errand/auth)"]
  AUTH -- "no Bearer header" --> E401a["401 MISSING_TOKEN"]
  AUTH -- "exp passed" --> E401b["401 TOKEN_EXPIRED"]
  AUTH -- "bad signature, issuer, audience or shape" --> E401c["401 INVALID_TOKEN"]
  AUTH -- "verified, res.locals.auth set" --> ADM["requireAdmin"]
  ADM -- "role is not ADMIN" --> E403["403 ADMIN_REQUIRED"]
  ADM -- ADMIN --> H
  H -- "SupplierValidationError<br/>(required field missing or blank)" --> E400["400 { success false, error }"]
  H -- "SupplierNotFoundError<br/>(unknown uuid, or code, on GET)" --> E404["404 Supplier '<id>' not found"]
  H -- "SupplierConflictError<br/>(same name, category, building, floor)" --> E409["409 + duplicate object,<br/>or 409 alone on P2002"]
  H -- "any other throw" --> E500["500 { success false, error: err.message }"]
  H -- ok --> OK["200 or 201 { success true, data, message }"]
```

`createApp` in `app.ts` builds `authMiddleware` once from `JWT_PUBLIC_KEY` (`defaultAuthMiddleware` throws `JWT_PUBLIC_KEY must be configured` without it), `JWT_ISSUER` and `JWT_AUDIENCE`, and passes it with `requireAdmin` to `createSupplierRouter` in `supplierRoutes.ts` (the unit tests inject their own middlewares through `createApp`'s options). The middleware errors use the shared shape `{ success: false, error, code }`; the handlers' own errors are `{ success: false, error }` with `duplicate` added on a 409 from the pre-check. Every handler is a try/catch that maps the three error classes of `supplierService.ts` to 400, 404 and 409 and turns any other throw into a 500 carrying the error message. Compose polls `GET /ready` (every 5 s, 10 retries, 10 s start period, running `SELECT 1` via Prisma) before the gateway is allowed to start (PR #159; the Order Service waits only for postgres and rabbitmq).

## Run

```bash
docker compose up postgres -d
npm run db:migrate --workspace=@campus-errand/supplier-service   # scripts/prisma-migrate.mjs supplier dev; only when the schema changed
npm run db:seed    --workspace=@campus-errand/supplier-service   # 21 rows from data/csv/supplier-seed-data.csv
npm run dev:supplier                                             # or: npm run dev supplier
```

`db:migrate` and `db:deploy` run `scripts/prisma-migrate.mjs`, which loads the root `.env` and takes the database URL from `DATABASE_URL`, else `SUPPLIER_DATABASE_URL`, else the `supplier_svc` default below. In Docker the container runs `prisma migrate deploy --schema prisma/schema.prisma`, then the seed, then `exec node dist/index.js`. Since PR #125 `index.ts` registers a `SIGINT` / `SIGTERM` handler that disconnects Prisma and closes the HTTP server; Compose's `init: true` delivers the signal.

## Configuration (`src/config.ts`)

`config.ts` loads `.env` from the service folder and then from the repository root; when `DATABASE_URL` is unset it copies `SUPPLIER_DATABASE_URL` into it.

| Variable | Used for | Default |
|---|---|---|
| `PORT` (or `SUPPLIER_SERVICE_PORT`) | HTTP port | `8002` |
| `DATABASE_URL` (or `SUPPLIER_DATABASE_URL`) | Prisma connection, passed to the client in `src/database/client.ts` | `postgresql://supplier_svc:supplier-service-dev@localhost:5432/supplier_db`; Compose: `…@postgres:5432/supplier_db` |
| `JWT_PUBLIC_KEY` | Ed25519 access-token verification | required; `createApp` throws without it |
| `JWT_ISSUER` | required `iss` claim | `friend-on-campus-user-service` |
| `JWT_AUDIENCE` | required `aud` claim | `friend-on-campus-services` |
| `CORS_ORIGIN` | read into `config.corsOrigin`; `app.ts` calls `cors()` with no options, so any origin is allowed | `http://localhost:5173` |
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

### Service endpoints

`GET /health` → `{ service: "supplier-service", status: "UP", port, timestamp }`, and `GET /ready` → `200 { service: "supplier-service", status: "READY", port, timestamp }` when `SELECT 1` succeeds or `503 { service: "supplier-service", status: "NOT_READY", port, timestamp, error: "Database connectivity check failed" }` (the Compose healthcheck, PR #159).

## Data

One table, `suppliers`, no relations. Schema `prisma/schema.prisma` (client generated into `src/generated/prisma`, exported through `src/database/client.ts`), migrations `prisma/migrations/20260919090038_init` and `20260929134701_add_location_uniqueness`. The container connects as the `supplier_svc` role, which owns `supplier_db`.

| Column | Type | Notes |
|---|---|---|
| `id` | text PK | uuid stored as text |
| `supplier_code` | text unique | `SUP-NNN` |
| `name`, `campus_zone`, `exact_location`, `category` | text | required; `category` is not validated against the `SupplierCategory` list (Beverages, Food, Printing, Parcels, Shopping, General) |
| `building`, `floor` | text | required since #93; part of the uniqueness rule |
| `description`, `latitude`, `longitude`, `starting_time`, `closing_time`, `image_url` | nullable | `latitude`/`longitude` are stored and returned; no query uses them. Seeded `image_url` values are gateway paths (`/images/ANNA.jpeg`) |
| `is_active` | boolean | default true |
| `created_at`, `updated_at` | timestamp | |

Indexes: primary key; unique on `supplier_code`; unique expression index `suppliers_location_case_insensitive_uq` on `LOWER(name), LOWER(category), LOWER(building), LOWER(floor)` (migration `20260929134701_add_location_uniqueness`). Diagram: [[Data Model]].

## Seed

`src/database/seed.ts` upserts the 21 rows of `data/csv/supplier-seed-data.csv` by `supplierCode` on every container boot (`created=21` on a fresh volume, then `created=0 updated=21`). New rows receive deterministic UUIDs (`10000000-0000-4000-8000-000000000001`..`000000000021`, `supplierSeedId`) so `SUP-001` and `SUP-002` match the sample orders in `order-service` (PR #162). It puts the seeded rows' fields back to the CSV values; rows created through the API are not touched. Every CSV row has a building and floor and no two rows collide on the uniqueness rule.

## Behaviour worth knowing

- No `version` column, so concurrent edits are last-write-wins.
- `DELETE` does not check whether any order references the supplier. The Order Service rejects a new errand for an inactive supplier (400) and answers 503 if this service is unreachable.
- The migration that made `building` and `floor` NOT NULL has no backfill. On a volume that already holds a supplier without them (possible through the admin portal before #93), `prisma migrate deploy` fails and the service does not start; `docker compose down -v` recreates the volume.
- The whole filtered result is loaded before sorting and paging (code comment in `supplierRepository.ts`, issue #110).

## Tests

| Suite | Command | Covers |
|---|---|---|
| Unit, 49 tests (2026-10-22) | `npm run test:unit --workspace=@campus-errand/supplier-service` | `test/supplierRepository.test.ts`, `test/supplierRoutes.test.ts`; Prisma client and repository replaced with `mock.module` |
| D2 E2E | `npm run test:e2e:api` (`scripts/test-d2-e2e.ts`; the `test:d2` alias was removed) | Scenarios 5 (queries and pagination) and 6 (cross-service RBAC and CRUD) |
| API UAT | `node scripts/uat/uat-d2-api.mjs` | H3, S1–S11, W1–W12 |
| Postman | `tests/postman/` | folders 4–5 |

See [[Testing and Evidence]].
