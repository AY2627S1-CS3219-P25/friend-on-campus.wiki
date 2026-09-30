<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Wrote this wiki page from docs/diagrams/user-schema.md, supplier-schema.md and the Prisma schemas on main @ 43ce6f0. Transcription of the schema as built; no design content.
Author review: <to be completed by Reallyeasy1>
-->

# Data model

One PostgreSQL 16 server, one logical database per service (`user_db`, `supplier_db`, `order_db`, `credit_db`). `docker/postgres-init/01-init-databases.sql` only creates the empty databases; every table belongs to one service and is created by that service's Prisma migrations (`services/<name>/src/database/prisma/`), which run on container start. There are no cross-database foreign keys: other services refer to `users.id` as a logical reference.

Only `user_db` and `supplier_db` hold tables today. `order_db` and `credit_db` exist for D3.

## `user_db`

```mermaid
erDiagram
  users ||--o{ sessions : "has (ON DELETE CASCADE)"

  users {
    uuid id PK "default uuid()"
    varchar(50) username "unique on LOWER(username)"
    varchar(320) email "unique on LOWER(email)"
    text password_hash "scrypt; never returned by the API"
    varchar(20) role "STUDENT (default) or ADMIN"
    boolean status "default true"
    timestamptz created_at
    timestamptz updated_at
  }

  sessions {
    uuid id PK "default uuid(); the token's sid claim"
    uuid user_id FK
    text refresh_token_hash UK "SHA-256 of the opaque refresh token"
    boolean persistent "true when keepLoggedIn"
    timestamptz created_at
    timestamptz last_used_at
    timestamptz idle_expires_at
  }
```

| Index | On | Why it is in raw SQL |
|---|---|---|
| `users_username_case_insensitive_uq` | `LOWER(username)` | Prisma cannot declare an expression index, so the migration adds it by hand |
| `users_email_case_insensitive_uq` | `LOWER(email)` | same |
| `sessions_user_expiry_idx` | `(user_id, idle_expires_at)` | |

Migrations: `20260922170000_initial_user_service`, `20260923150000_add_user_status`.

## `supplier_db`

```mermaid
erDiagram
  suppliers {
    text id PK "default uuid(), stored as text"
    text supplier_code UK "SUP-NNN, generated when not supplied"
    text name
    text campus_zone "filter: case-insensitive equality"
    text exact_location
    text category "filter: case-insensitive equality; not validated"
    text description "nullable"
    text building "required; part of the uniqueness rule"
    text floor "required; part of the uniqueness rule"
    float latitude "nullable"
    float longitude "nullable"
    text starting_time "nullable"
    text closing_time "nullable"
    text image_url "nullable"
    boolean is_active "default true; soft delete sets false"
    timestamp created_at
    timestamp updated_at
  }
```

| Index | On |
|---|---|
| unique on `supplier_code` | |
| `suppliers_location_case_insensitive_uq` | `LOWER(name), LOWER(category), LOWER(building), LOWER(floor)` |

Migrations: `20260919090038_init`, `20260929134701_add_location_uniqueness`. Seeded with 21 rows from `data/csv/supplier-seed-data.csv` on every boot.

## Tables that exist only in the init SQL

`docker/postgres-init/01-init-databases.sql` used to create tables for every service. Since PR #88 it creates only the databases; the `orders`, `credit_wallets` and `credit_transactions` definitions that the mock services' documentation mentions are not created anywhere and no Prisma schema mirrors them. They will be defined when the Order and Credit Services become real.

## Shared types

`packages/common-dtos` is the contract between services and apps. It holds `UserRole`, `UserDTO`, `JWTPayload`, `SupplierDTO`, `CreateSupplierRequest` / `UpdateSupplierRequest`, `SupplierQueryOptions`, `OrderDTO` and `OrderStatus`, the credit DTOs, the event types and the `ApiResponse<T>` envelope. Changing it is an interface change: the author decides, then `npm run typecheck` across all workspaces.

PlantUML versions of both diagrams: [`docs/diagrams/user-schema.puml`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/diagrams/user-schema.puml), [`supplier-schema.puml`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/diagrams/supplier-schema.puml).
