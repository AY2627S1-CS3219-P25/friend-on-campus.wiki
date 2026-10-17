<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Sonnet 5.5 subagent, Claude Fable 5.1 session), date: 2026-10-18
Scope: Marked as the historical D2 record; corrected forward-looking statements and removed links to deleted repo paths.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Section 1 is a D2-scope component diagram (User and Supplier Services only, mocks and RabbitMQ left out at the author's request, main @ 57cf5c2); sections 2-5 embed the Mermaid diagrams from docs/diagrams/ unchanged. As built; no design content.
Author review: <to be completed by Reallyeasy1>
-->

[[Milestone D2]] › Diagrams

# D2 Diagrams

*Historical record of the D2 progress check (Week 7), as built on `main` @ 43ce6f0 on 2026-09-30. The current system is described on [[Architecture]] and [[Milestone D3]].*

The supporting diagrams the D2 instructions ask for, limited to what is implemented for the User Service and the Supplier Service. Sections 2-5 exist in the repository as a Mermaid block and a PlantUML file with the same content and a legend, for slides: `docs/diagrams/`, since removed from the repo in #113 and #117 (the diagrams are embedded below). Each section starts with the rendered PlantUML image (with legend) for slides, then the Mermaid source. Rendering instructions are in `component.md`, since removed from the repo in #113 and #117.

## 1. Component diagram (D2 scope)

Only what is implemented for the User Service and the Supplier Service. The order, credit and notification mocks and RabbitMQ are left out on purpose: nothing has been built there yet and they are not part of D2 (Order Service built in #112, Credit Service in #91, Notification Service in #111). The whole-system as-built diagram, mocks included, stays in the repository (`docs/diagrams/component.md`, since removed from the repo in #113 and #117; the current architecture is on [[Architecture]]).

![component-d2](images/component-d2.png)


PlantUML source: [`diagrams/component-d2.puml`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/wiki/diagrams/component-d2.puml) in this wiki. Facts: the Supplier Service never calls the User Service; the gateway only routes; `http://localhost/admin/` does not render the admin portal (use `:5174`).

## 2. User Service schema (`user_db`)

![user-schema](images/user-schema.png)

<details><summary>Mermaid source</summary>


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
    text refresh_token_hash UK "hash of the opaque refresh token"
    boolean persistent "true when keepLoggedIn"
    timestamptz created_at
    timestamptz last_used_at
    timestamptz idle_expires_at
  }
```

</details>

Indexes: `users_username_case_insensitive_uq` and `users_email_case_insensitive_uq` (expression indexes on `LOWER(...)`, in the migration SQL because Prisma cannot express them); `sessions_user_expiry_idx` on (`user_id`, `idle_expires_at`). PlantUML: `user-schema.puml`.

## 3. Supplier Service schema (`supplier_db`)

![supplier-schema](images/supplier-schema.png)

<details><summary>Mermaid source</summary>


```mermaid
erDiagram
  suppliers {
    text id PK "default uuid(), stored as text"
    text supplier_code UK "SUP-NNN, generated when not supplied"
    text name
    text campus_zone "filter: case-insensitive equality"
    text exact_location
    text category "filter: case-insensitive equality; not validated against SupplierCategory"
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

</details>

Indexes: primary key; unique on `supplier_code`; unique expression index `suppliers_location_case_insensitive_uq` on `LOWER(name), LOWER(category), LOWER(building), LOWER(floor)`. PlantUML: `supplier-schema.puml`.

## 4. Sequence: login and token refresh

![auth-login](images/auth-login.png)

PlantUML: `auth-login.puml`.
