# Stockmanager → Supabase-native design

**Status:** Draft design — no code changes yet.
**Goal:** Remove Django + Fly.io. React talks directly to Supabase
(PostgREST + RLS + Postgres functions). All company apps share one Supabase
project, one Auth user pool, and per-app roles.

Related existing apps/conventions:
- `welding-task-manager`: `welding` schema, Auth email/password, `app_metadata.welding_role`.
- `transaction-ledger`: `ledger` schema, Auth email/password, `ledger.user_roles`, RPC-only access.
- Shared-project notes: `welding-task-manager/docs/multi-app-schema.md`.

---

## 1. Target architecture

```
                one Supabase project
┌──────────────────────────────────────────────────────────────┐
│ auth.users  (shared email/password accounts, no signup)      │
│                                                              │
│ core schema                                                  │
│   app_roles, app_memberships, global_admins                  │
│   has_app_role(), is_global_admin()                          │
│                                                              │
│ stock schema                                                 │
│   groups, brands, items, instocks, outstocks, join tables    │
│   customers, jobs (or views over external/shared tables)      │
│   create_instock/update_instock/delete_instock (RPC)         │
│   create_outstock/update_outstock/delete_outstock (RPC)      │
│   RLS on every table + grants                                │
│                                                              │
│ ledger schema (existing)                                     │
│   ...                                                        │
│                                                              │
│ welding schema (existing)                                    │
│   ...                                                        │
└──────────────────────────────────────────────────────────────┘
            ▲                              ▲
            │ supabase-js (anon key)       │
   stockmanager (Vercel)            other dashboards
```

No Edge Functions are needed for stockmanager. CSV import/backfill and account
provisioning are operational scripts/dashboard tasks, not request-time code.

---

## 2. Shared accounts and roles (`core` schema)

### 2.1 Identity

- One `auth.users` identity per person, managed by Supabase Auth (email +
  password, sign-ups disabled). This is the "same account for every app"
  requirement.
- Apps never store passwords, and never duplicate a user table just to log in.
- `auth.users` is the only source of identity. Optional shared profile data
  (employee names, avatars) can live in `core.people` later; stockmanager does
  not need it initially.

### 2.2 Role model

Roles are **per app**. A person can be:

- `sales` in the sales dashboard only — no `stock` membership → no inventory access.
- `editor` in `stock` + `viewer` in another app.
- `admin` in `stock` only, or a **global admin** who is admin everywhere.

Proposed tables in `core`:

```sql
create schema if not exists core;

create table core.app_roles (
    app         text not null,              -- 'stock', 'ledger', 'welding', 'sales', ...
    role        text not null,              -- 'admin', 'editor', 'viewer', ...
    description text,
    primary key (app, role)
);

create table core.app_memberships (
    user_id     uuid not null references auth.users(id) on delete cascade,
    app         text not null,
    role        text not null,
    granted_by  uuid references auth.users(id),
    granted_at  timestamptz not null default now(),
    primary key (user_id, app),
    foreign key (app, role) references core.app_roles(app, role)
);

create table core.global_admins (
    user_id    uuid primary key references auth.users(id) on delete cascade,
    created_at timestamptz not null default now()
);
```

Seeded roles for this app:

| app | role | Meaning |
|---|---|---|
| `stock` | `admin` | Full read/write including deletes; can be extended to manage stock memberships |
| `stock` | `editor` | Read + create/update instock, outstock, items, groups, brands; no deletes |
| `stock` | `viewer` | Read-only + export |

Existing apps migrate into the same model later:
- `ledger`: `admin`, `withdrawal`, `income` (keep the type-scoped roles).
- `welding`: `admin`, `designer`, `user` (replaces `app_metadata.welding_role`).
- `sales`: whatever roles that dashboard needs; sales users simply have no
  `stock` row, so inventory is unreachable even if they know the URL.

### 2.3 Authorisation helpers

`core` owns the single source of truth. RLS checks the tables at query time, so a
role change takes effect **immediately** — no JWT refresh / re-login required
(unlike `app_metadata` claims).

```sql
create or replace function core.is_global_admin()
returns boolean
language sql stable security definer
set search_path = core, pg_temp
as $$
    select
        coalesce(auth.jwt() ->> 'role', '') = 'service_role'
        or exists (
            select 1 from core.global_admins where user_id = auth.uid()
        );
$$;

create or replace function core.has_app_role(target_app text, allowed_roles text[])
returns boolean
language sql stable security definer
set search_path = core, pg_temp
as $$
    select
        coalesce(auth.jwt() ->> 'role', '') = 'service_role'
        or core.is_global_admin()
        or exists (
            select 1
            from core.app_memberships m
            where m.user_id = auth.uid()
              and m.app = target_app
              and m.role = any(allowed_roles)
        );
$$;

create or replace function core.has_app_access(target_app text)
returns boolean
language sql stable security definer
set search_path = core, pg_temp
as $$
    select core.has_app_role(target_app, array[
        'admin', 'editor', 'viewer', 'withdrawal', 'income', 'designer', 'user'
    ]) or core.is_global_admin()
      or coalesce(auth.jwt() ->> 'role', '') = 'service_role';
$$;
```

Security rules for these helpers:

- `security definer`, owned by `postgres`, `set search_path = ...` pinned.
- `revoke all on function ... from public, anon;`
  `grant execute on function ... to authenticated, service_role;`
- They only return a boolean for the current `auth.uid()`; they cannot be used
  to enumerate other users.
- Do **not** use `app_metadata` as the enforcement source. Optionally mirror
  roles into the JWT later for client UI speed, but Postgres stays authoritative.
- Add `alter default privileges in schema core` so new functions are not
  executable by `public`/`anon` (same pattern as `ledger` migration).

### 2.4 `core` RLS and access

Enable RLS on all `core` tables:

- `core.app_memberships`: `select` own rows (`user_id = auth.uid()`) or global
  admin; writes only global admin (or managed via SQL/dashboard/service role
  initially). `core.app_roles`: readable by authenticated, admin-writable.
  `core.global_admins`: self-select or global admin; no client writes.
- `grant usage on schema core to authenticated, service_role;`
  `revoke all on schema core from anon;`
- Expose `core` in Supabase API settings if the frontend reads memberships
  directly. Alternative to avoid exposing the whole shared schema: put a
  `stock.my_access()` wrapper RPC in `stock` and expose only `stock`.

### 2.5 Client-side role use

- After sign-in, fetch current user's access (e.g. `core.app_memberships` own
  row, or `my_access` RPC).
- Route guard: no `stock` access → show "no access" page (not just hide nav).
- UI hides/disables create/edit/delete for `viewer` and deletes for `editor`,
  but **RLS/RPC checks are the real enforcement**; UI is only convenience.
- After an admin changes a role, DB access changes immediately. Have the client
  refetch access on window focus / next navigation so the UI catches up.

### 2.6 Account provisioning without Edge Functions

Edge Functions are not required for stock operations. For account management
you have three options:

1. **Supabase Dashboard / SQL** (same as current first-admin bootstrap):
   create user in Authentication → Users, then insert `core.app_memberships`.
   Good enough initially; zero extra infrastructure.
2. **Local admin script** using the Supabase Admin API + `service_role` key
   (run from a developer machine / CI, never shipped to the browser).
3. **Optional later:** a shared `manage-accounts` Edge Function (like
   `welding-task-manager`'s `manage-employee`) if admins need in-app user
   creation/password resets.

Disable public sign-ups and anonymous sign-ins in Auth settings. Password reset
can use Supabase's built-in email flow once SMTP is configured.

### 2.7 Migrating existing apps onto `core` (optional, phased)

- Create `core`, seed roles, and copy existing roles:
  - `ledger.user_roles` → `core.app_memberships(app='ledger', ...)`
  - `auth.users.raw_app_meta_data->>'welding_role'` → `app_memberships(app='welding', ...)`
- Update each app's `is_admin()` / RLS / RPC checks to call `core.has_app_role`.
- Remove the old role tables/app_metadata checks once verified.
- This can happen after stockmanager ships; `core` is additive.

---

## 3. `stock` schema

### 3.1 Tables

Use the `stock` schema (matches the multi-app example doc). Keep existing
integer IDs and field names to minimise the frontend/data migration. Use
`bigint generated by default as identity` for integer PKs and preserve IDs
during migration.

```sql
create schema if not exists stock;

create table stock.groups (
    id          bigint generated by default as identity primary key,
    name        varchar(50)  not null,
    description varchar(200) not null,
    modified    timestamptz  not null default now()
);

create table stock.brands (
    id       bigint generated by default as identity primary key,
    name     varchar(50) not null,
    modified timestamptz not null default now()
);

create table stock.items (
    id              bigint generated by default as identity primary key,
    code            varchar(50)  not null unique,
    description     varchar(1000) not null,
    brand_id        bigint references stock.brands(id) on delete set null,
    unit            varchar(50),
    -- derived / maintained by RPCs (see 3.3)
    instock_number  integer not null default 0,
    outstock_number integer not null default 0,
    max_price       numeric(50,2),
    sum_price       numeric(50,2) not null default 0,
    min_price       numeric(50,2),
    quantity        numeric(50,2) not null default 0,
    group_id        bigint references stock.groups(id) on delete set null,
    notes           varchar(1000),
    min_quanity     numeric(50,2),
    max_quanity     numeric(50,2),
    modified        timestamptz not null default now()
);

create table stock.instocks (
    id                bigint generated by default as identity primary key,
    stock_date        date not null default current_date,
    created_date      timestamptz not null default now(),
    modified          timestamptz not null default now(),
    item_id           bigint references stock.items(id) on delete set null,
    quantity          numeric(50,2) not null check (quantity >= 0),
    notes             varchar(1000),
    store_type        varchar(20) not null default 'metal'
                      check (store_type in ('metal','accessory','machine','service')),
    invoice_id        varchar(50) not null default 'UNDEFINED',
    price             numeric(50,2) check (price >= 0),
    purchase_order_id varchar(50),
    supplier          varchar(50)
);

create table stock.outstocks (
    id                bigint generated by default as identity primary key,
    stock_date        date not null default current_date,
    created_date      timestamptz not null default now(),
    modified          timestamptz not null default now(),
    item_id           bigint references stock.items(id) on delete set null,
    quantity          numeric(50,2) not null check (quantity > 0),
    notes             varchar(1000),
    store_type        varchar(20) not null default 'metal'
                      check (store_type in ('metal','accessory','machine','service')),
    stock_id          varchar(200),
    requester         varchar(200) not null,
    department        varchar(200),
    remaining_quantity numeric(50,2) check (remaining_quantity >= 0),
    customer_id       bigint references stock.customers(id) on delete set null
);

create table stock.instock_jobs (
    instock_id bigint not null references stock.instocks(id) on delete cascade,
    job_id     varchar(50) not null references stock.jobs(job_id) on delete cascade,
    primary key (instock_id, job_id)
);

create table stock.outstock_jobs (
    outstock_id bigint not null references stock.outstocks(id) on delete cascade,
    job_id      varchar(50) not null references stock.jobs(job_id) on delete cascade,
    primary key (outstock_id, job_id)
);
```

Notes:
- Dates: `stock_date` is a `date`. Existing API accepts `DD/MM/YYYY` and
  `YYYY-MM-DD`; convert in frontend or accept ISO in RPC and format at display.
  `current_date` uses DB timezone; if Bangkok date matters, either pass the date
  from the client or define a Bangkok-date helper.
- Keep `min_quanity` / `max_quanity` spelling for migration compatibility;
  optionally rename later with a view/type update.
- `remaining_quantity` is a **snapshot** of `items.quantity` after the outstock
  is applied. It is not a running balance and is recalculated on update
  according to the new operation (see 3.3).
- Add indexes on `items(code)`,
  `instocks(item_id, stock_date)`, `instocks(modified)`,
  `outstocks(item_id, stock_date)`, `outstocks(modified)`, join-table `job_id`,
  and optionally `pg_trgm` GIN indexes for search fields.
- Add a shared `set_modified()` trigger for `modified = now()` on update.

### 3.2 `customers` and `jobs` (external data)

Current Django models are `managed=False` (`customer`, `job`), indicating an
external system owns them. Decide before implementation:

- **If stockmanager exclusively owns them:** move/copy into `stock.customers`
  and `stock.jobs` (preserve `id` / `job_id`) and manage normally.
- **If shared with other apps/another system:** keep them in a shared schema
  (`core` or their existing schema) and reference them by FK from `stock`, or
  expose security-invoker views in `stock` for PostgREST reads. PostgREST
  embedded selects work best when the related table is in the same exposed
  schema, so views or an RPC may be needed for read models.

This is the main schema-boundary question to confirm against the live DB.

### 3.3 Stock invariants — move manager logic into Postgres

Django currently maintains `items` aggregates and stock validation in
`InstockManager` / `OutstockManager` and in `InstockViewSet`. That logic must
move to Postgres because the browser cannot be trusted with multi-row
invariants.

Recommended split:

- **Reads:** direct PostgREST `select` with RLS.
- **Simple admin CRUD:** direct PostgREST writes with RLS for `groups`,
  `brands`, and editable columns of `items`.
- **Stock events (`instocks`, `outstocks`):** **RPC only**. Revoke direct
  `insert/update/delete` on these tables from `authenticated`; expose
  security-definer functions in `stock` that enforce role + invariants.
- **Derived item columns:** not writable by clients. Either column-level grants
  on `items` (preferred) or a trigger that rejects changes to derived columns.
  Keep derived columns out of the frontend form config (already excluded in
  Django `ItemFieldView`).

#### Canonical recalculation

To eliminate drift and the multiple code paths in Django, after any
instock/outstock mutation call a helper that recomputes the affected item(s):

```sql
-- conceptual shape; implementation locks item row first
update stock.items i
set
  instock_number  = (select count(*) from stock.instocks where item_id = i.id),
  outstock_number = (select count(*) from stock.outstocks where item_id = i.id),
  quantity        = coalesce((select sum(quantity) from stock.instocks where item_id = i.id), 0)
                  - coalesce((select sum(quantity) from stock.outstocks where item_id = i.id), 0),
  sum_price       = coalesce((select sum(round(price * quantity, 2)) from stock.instocks where item_id = i.id), 0),
  min_price       = (select min(price) from stock.instocks where item_id = i.id),
  max_price       = (select max(price) from stock.instocks where item_id = i.id),
  modified        = now()
where i.id = p_item_id;
```

**Important:** validate this against production data before cutover. Existing
Django logic has some inconsistencies (e.g. update paths, `sum_price` not
decremented by outstock, `min/max_price` reset behavior). Decide whether
`sum_price` means "sum of all historical instock receipts" (matches current
create code) or "value of current stock" (would subtract outstock). Document and
test the chosen definition. If legacy data doesn't reconcile with the formula,
either fix data in migration or keep legacy aggregate semantics via delta
updates.

#### RPCs

All in `stock`, `security definer`, pinned `search_path = stock, core, public, pg_temp`,
explicit role check inside the function, `revoke ... from public, anon`,
`grant execute ... to authenticated, service_role`:

```sql
-- reads/writes
stock.create_instock(
  p_item_id bigint, p_quantity numeric, p_price numeric,
  p_stock_date date default current_date,
  p_invoice_id text default 'UNDEFINED',
  p_purchase_order_id text default null,
  p_supplier text default null,
  p_notes text default null,
  p_store_type text default 'metal',
  p_job_ids text[] default '{}'
) returns stock.instocks;

stock.update_instock(p_id bigint, ...same fields...) returns stock.instocks;
stock.delete_instock(p_id bigint) returns void;

stock.create_outstock(
  p_item_id bigint, p_quantity numeric,
  p_stock_date date default current_date,
  p_stock_id text default null,
  p_requester text default null,
  p_department text default null,
  p_customer_id bigint default null,
  p_notes text default null,
  p_store_type text default 'metal',
  p_job_ids text[] default '{}'
) returns stock.outstocks;

stock.update_outstock(p_id bigint, ...same fields...) returns stock.outstocks;
stock.delete_outstock(p_id bigint) returns void;
```

Behaviour requirements:

- **Role checks inside every RPC** (do not rely on RLS in a security-definer
  function): create/update require `stock` `admin` or `editor`;
  delete requires `stock` `admin` (or relax to editor if business wants).
- **Atomic transaction** (function call is one transaction).
- **Lock items** with `select ... for update`; when changing item on
  update/delete, lock old and new item IDs in sorted order to avoid deadlocks.
- **Instock create:** insert row + job rows; recalc item.
- **Instock update:** reverse old contribution/recalc old item; apply new
  row/fields; recalc old and new item if item changed.
- **Instock delete:** delete row (cascade job rows); recalc item.
- **Outstock create:** lock item; reject `p_quantity <= 0` or
  `p_quantity > item.quantity` with a clear `42501`/`22003`-style error; insert
  outstock with `remaining_quantity = item.quantity - p_quantity`; recalc item.
- **Outstock update:** lock old/new items; reverse old outstock effect, apply
  new quantity/item (validate against post-reversal stock); set
  `remaining_quantity` snapshot; recalc affected item(s).
- **Outstock delete:** reverse effect / delete; recalc item.
- **Item change on instock/outstock:** both items recalculated; if item_id was
  nullable in old data handle null gracefully.
- **Errors:** raise SQL exceptions with useful messages; map them in the
  frontend to field errors (today `ValidationError({"quantity": [...]})`).
- **Job IDs:** RPC replaces join rows atomically from `p_job_ids`; clients never
  write join tables directly.
- **Import/backfill:** reuse the same SQL logic or insert with a service-role
  script in one transaction, then recalc all items. Do not let a script bypass
  invariants.

#### Direct-write tables

- `stock.groups`, `stock.brands`: direct PostgREST CRUD for `admin`/`editor`,
  delete for `admin`; `viewer` select-only.
- `stock.items`: direct select; direct insert/update only for
  admin/editor on editable columns; derived columns excluded via column grants
  or guard trigger; delete admin only (careful: `on delete set null` keeps
  historical stock rows; decide whether delete should be allowed at all).
- `stock.instocks`, `stock.outstocks`, join tables: `select` only for
  authenticated; mutations via RPC only.
- `stock.customers` / `stock.jobs`: read-only for stock users unless owned and
  editable.

### 3.4 RLS and grants

Row-level policies should express the same matrix as the RPCs (defence in
depth):

```sql
alter table stock.groups          enable row level security;
alter table stock.brands          enable row level security;
alter table stock.items           enable row level security;
alter table stock.instocks        enable row level security;
alter table stock.outstocks       enable row level security;
alter table stock.instock_jobs    enable row level security;
alter table stock.outstock_jobs   enable row level security;
-- plus customers/jobs

-- read policy on each table
create policy stock_read on stock.items
for select to authenticated
using (core.has_app_access('stock'));

-- simple-table write examples
create policy stock_groups_editor_write on stock.groups
for insert to authenticated
with check (core.has_app_role('stock', array['admin','editor']));

create policy stock_groups_editor_update on stock.groups
for update to authenticated
using (core.has_app_role('stock', array['admin','editor']))
with check (core.has_app_role('stock', array['admin','editor']));

create policy stock_groups_admin_delete on stock.groups
for delete to authenticated
using (core.has_app_role('stock', array['admin']));
```

Grants:

```sql
revoke all on schema stock from anon;
grant usage on schema stock to authenticated, service_role;

grant select on all tables in schema stock to authenticated;
-- only for tables with direct writes:
grant insert, update, delete on stock.groups, stock.brands to authenticated;
-- items: grant only editable columns (example)
grant insert (code, description, brand_id, unit, group_id, notes, min_quanity, max_quanity)
  on stock.items to authenticated;
grant update (code, description, brand_id, unit, group_id, notes, min_quanity, max_quanity)
  on stock.items to authenticated;
-- instocks, outstocks, join tables: select only; RPC handles writes
grant all on all tables in schema stock to service_role;
```

- No policies for `anon`; anonymous access is denied.
- Enable RLS on everything, including join tables.
- Since `authenticated` gets table SELECT, RLS must be correct; default-deny
  otherwise.
- Add `alter default privileges in schema stock` so future tables/functions
  don't accidentally grant to `anon`/`public`; explicitly grant after each
  migration.
- After schema/privilege changes, reload PostgREST schema cache
  (`notify pgrst, 'reload schema'` / Supabase does this on migration in cloud;
  verify).

---

## 4. Frontend changes (`stockmanagement-fe`)

### 4.1 Dependencies and configuration

- Add `@supabase/supabase-js`.
- Replace `VITE_BASE_URL` with:
  ```env
  VITE_SUPABASE_URL=https://<project-ref>.supabase.co
  VITE_SUPABASE_ANON_KEY=<anon-key>
  ```
  Add both to Vercel for dev/prod. Never put `service_role` in Vercel/browser.
- Create `src/lib/supabase.ts`:
  ```ts
  import { createClient } from '@supabase/supabase-js'
  export const supabase = createClient(
    import.meta.env.VITE_SUPABASE_URL,
    import.meta.env.VITE_SUPABASE_ANON_KEY,
    {
      auth: { persistSession: true, autoRefreshToken: true, detectSessionInUrl: true },
      db: { schema: 'stock' }
    }
  )
  ```
  Or use `.schema('stock')` per query; expose `stock` (and `core` if needed) in
  Supabase API settings.

### 4.2 Auth

- Replace `Login.tsx` token flow (`POST /login/` + `sessionStorage`) with
  `supabase.auth.signInWithPassword({ email, password })`.
- Login form changes from username to email (shared account identity). No
  self-signup; show a clear "ask an admin for access" message.
- Replace `AuthProvider` with Supabase session state
  (`supabase.auth.getSession()`, `onAuthStateChange`), `signOut()`, and a
  `RequireAuth` guard. Remove `Requests`/`authHeader` token handling.
- Fetch role/access after session is available:
  - query `core.app_memberships` for `user_id = auth.uid()` with `app = 'stock'`
    (or call `stock.my_access()` if `core` is not exposed);
  - store `{ role, isGlobalAdmin }` in context; `RequireAuth` requires
    membership/global admin.
- Role change while signed in: DB sees it immediately; client refresh access on
  focus/navigation. No need to force re-login (unlike `app_metadata` claims).

### 4.3 Data layer mapping

Replace `Requests.get/post/put/delete` with a small `src/lib/api/` module
wrapping supabase queries/RPCs. Suggested mapping:

| Current DRF call | New Supabase call |
|---|---|
| `GET /api/instock/?page=&search=` | `.from('instocks').select(..., { count: 'exact' }).order('modified', { ascending: false }).range(...)`; search with `.or(...)` and embedded filters |
| `POST /api/instock/` | `supabase.rpc('create_instock', {...})` |
| `PUT /api/instock/:id/` | `supabase.rpc('update_instock', { p_id, ... })` |
| `DELETE /api/instock/:id/` (if added) | `supabase.rpc('delete_instock', { p_id })` |
| `POST/PUT /api/outstock/` | `create_outstock` / `update_outstock` RPCs |
| `GROUP`/`BRAND` CRUD | direct `.from('groups')` / `.from('brands')` insert/update/delete |
| `ITEM` CRUD | direct `.from('items')` select/insert/update (editable columns only); delete if allowed |
| `GET /fields/:model` | static field config module (see 4.4) |
| `GET /api/:model/export/` | client-side CSV generation from paginated query (see 4.5) |
| `/cypress` helpers | local SQL seed/reset scripts for E2E, not production endpoints |

- Pagination: keep 19 per page; `range(from, to)` + `count: 'exact'`; preserve
  `hasNextPage`/`hasPreviousPage` logic from response count.
- Search: PostgREST `.or('code.ilike.%term%,description.ilike.%term%,...')`
  and embedded relation filters for `item.code`, `group.name`, etc. Verify
  OR/embedded filter syntax against PostgREST version; complex cross-table
  searches may be cleaner as a security-invoker view or an RPC (still no Edge
  Function).
- Autocomplete: direct select on related table with `.ilike(...)`, limit, RLS
  applies; keep debounce behaviour.
- Row shape: current serializers return nested shapes (`item: {id, code}`,
  `job: ['J1']`, `customer: 'Acme'`, formatted dates `DD/MM/YYYY`). PostgREST
  embeds return arrays/objects in a different shape (`job: [{job_id: ...}]`).
  Either:
  - adapt `Table`/`EditableRow` rendering to embedded shapes, or
  - create security-invoker read views (`stock.v_instocks`, etc.) that expose
    the same display shape.
  Recommend direct embeds + a small mapper in the frontend; views if the shape
  churn gets large. Date formatting can stay in the UI.
- Error mapping: replace `RequestError`-based `mapServerErrors` handling with
  Supabase/PostgREST errors (`error.message`, `error.details`, codes). Keep
  field-error display behavior; RPC `raise exception` messages can be mapped to
  the right field (e.g. insufficient quantity).
- Real-time/optimistic updates not required; refresh after RPC like today.
- Remove/keep `decimal.js` for total-price calculation (still useful client-side).

### 4.4 Field metadata (`/fields/*` replacement)

The frontend's dynamic form depends on `FieldsDataTypeRow`:
`fieldName`, `fieldType`, `fieldChoices`, `required`. Replace `GET /fields/:model`
with a static `src/config/fields.ts` keyed by page (`instock`, `outstock`,
`item`, `group`, maybe `brand`) using the same fieldType vocabulary
(`AutoField`, `IntegerField`, `DecimalField`, `DateField`, `ChoiceField`,
`ForeignKey`, `ManyToManyField`) so `fieldMapper.ts`, `EditableCell`, and
`validation.ts` keep working.

- Replicate current exclusions/order from `FieldViewMixin`:
  - instock: exclude created_date, modified, size, stock_ptr, outstock; order includes id, stock_date, item, job, invoice_id, price, supplier, purchase_order_id, quantity, notes, store_type.
  - outstock: exclude created_date, modified, size, stock_ptr, instock, remaining_quantity; order includes id, stock_date, item, job, stock_id, requester, department, customer, quantity, notes, store_type.
  - item: exclude stock, modified, quantity, instock, outstock, max_price, sum_price, min_price, instock_number, outstock_number.
  - group: exclude item, modified.
- Use `supabase gen types typescript --schema stock` to generate DB types and
  keep field config/answer types checked by TypeScript.
- `store_type` choices come from the DB check/enum (`metal`, `accessory`,
  `machine`, `service`).

### 4.5 CSV export

No backend export endpoint. Options (no Edge Function):

- Query all filtered rows in chunks (PostgREST default `max_rows` = 1000) and
  generate CSV in the browser with existing `js-file-download`; simple and
  matches current columns/format via an export mapper.
- Or add a `stock.export_*` RPC returning rows (same filters) and still
  generate CSV client-side; useful if filters/joins are complex.
- Watch out for large exports and browser memory; cap or chunk with a progress
  indicator if needed.

### 4.6 Files likely touched

- `package.json` / lockfile — add `@supabase/supabase-js`.
- `src/lib/supabase.ts` (new), `src/lib/api/*` (new data access).
- `src/pages/context/Login.tsx`, `PageChanger.tsx`, `InlineEditingContext.tsx`.
- `src/pages/table/ModelAutocomplete.tsx`, `MultiModelAutocomplete.tsx`,
  `TableToolbar.tsx`, `Table.tsx`/`EditableRow` if row shapes change.
- `src/util/requests.tsx` — remove or leave unused.
- `src/config/fields.ts` (new).
- Tests: update mocks/property tests (`__tests__`), Cypress setup; remove
  `Requests` assumptions.

---

## 5. Data migration and cutover

### 5.1 Database

Current Django tables are expected in `public` with Django names. Confirm with
`\dt` / `information_schema` before writing migration:

- `stockmanagement_group`, `stockmanagement_brand`, `stockmanagement_item`,
  `stockmanagement_instock`, `stockmanagement_outstock`,
  `stockmanagement_instock_job`, `stockmanagement_outstock_job`,
  `customer`, `job` (unmanaged), plus Django auth/admin/token tables.

Migration steps:

1. Backup/snapshot current DB (Supabase backup or `pg_dump`).
2. Create `core` + `stock` schemas, tables, constraints, indexes, functions,
   triggers, grants, RLS.
3. Copy data in FK order, preserving IDs:
   groups/brands → items → customers/jobs → instocks/outstocks → join tables.
   Keep old tables untouched for rollback.
4. Reset identity sequences to `max(id)` / `setval`.
5. Recalculate/validate aggregates; compare old `items` values against
   `stock.recalculate` results and report mismatches before cutover.
6. Verify row counts, FK integrity, spot-check searches/totals.
7. Map users: list Django users, create/map Supabase Auth users (email + temp
   password), insert `core.app_memberships` rows (e.g. admin/editor/viewer).
   Django password hashes are not Supabase Auth hashes; users need new/reset
   passwords.
8. Cutover:
   - Stop writes on old Fly Django app (maintenance window / disable app).
   - Run final data sync/copy into `stock` schema.
   - Deploy new frontend pointing at Supabase; smoke test login, roles, CRUD,
     stock invariants, export.
   - Keep old public tables + Fly app dormant for a short rollback window.
   - Remove Fly app/secrets, Django backend, old tables after verification and
     backup retention.

### 5.2 Operational scripts

- `loadstock` Excel import: rewrite as a standalone local script (Python or
  Node) using `service_role`/Postgres connection and the same SQL invariant
  functions (or a bulk-import RPC run as service role). The Excel files/data
  directory and CSV logs stay local, not on Vercel.
- `reset_django_tables` + backups: replace with a local script using
  `pg_dump`/SQL or Supabase dashboard backup/restore; it's an ops task, not an
  app feature.
- `createsu`: replaced by Supabase Auth user creation + membership row.

---

## 6. Local dev, deployment and operations

### 6.1 Supabase project/schema config

- Shared project already hosts `welding` and `ledger`. Add `stock` and `core`
  to API exposed schemas (cloud dashboard: Project Settings → API → Exposed
  schemas; local `supabase/config.toml`: `schemas = ["public","graphql_public","welding","ledger","core","stock"]`
  or per-app local config).
- Add `supabase/` to this repo (`migrations/`, `config.toml`, `tests/`,
  `seed.sql`) using the Supabase CLI, mirroring `transaction-ledger`.
- Choose distinct local ports that don't collide with existing stacks
  (welding uses 55321–55327; ledger 54321–54327). E.g. stock uses 55331–55337.
- **Migration coordination:** one shared Postgres = shared migration history.
  With separate repos pushing migrations to the same remote project, coordinate
  `supabase db push` (one repo at a time, never edit applied migrations, keep
  timestamps ordered). Longer term consider a shared Supabase repo/workspace
  for all schemas to avoid drift. At minimum, verify remote migration history
  before pushing from stockmanager.

### 6.2 Environment and Vercel

- Vercel project: root `stockmanagement-fe` (unchanged), env vars
  `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`; remove `VITE_BASE_URL`.
- Update `.env.development` / `.env.production` (remove elasticbeanstalk/fly
  URL), README, AGENTS.
- No Fly.io resources, no backend Dockerfile/fly.toml, no Django secret/env
  management, no `stockmanagement_bg` deploy.
- Keep Supabase Auth settings: sign-ups disabled, anonymous disabled; configure
  site URL/redirect URLs for the Vercel frontend; optionally custom SMTP.

### 6.3 Testing

- **SQL / pgTAP** (`supabase/tests`):
  - role matrix: anon denied, roleless authenticated denied, viewer can select
    but not write, editor can insert/update but not delete, admin can delete,
    global admin can all;
  - RPC invariants: create instock updates quantity/counts/prices; duplicate
    item code rejected; outstock over available quantity rejected; outstock
    updates/deletes restore quantity; changing item on instock/outstock
    recalculates both items; `remaining_quantity` snapshots; job arrays
    replace correctly; direct client write to instocks/outstocks denied;
    tampering with derived `items` columns denied.
  - cross-schema role helper tests (`core.has_app_role` with service role,
    global admin, per-app role).
- **Frontend:** update Vitest tests/mocks for Supabase client; keep property
  tests for validation/search/mapping where applicable.
- **E2E:** Cypress against local Supabase with seeded users/roles; replace
  `/cypress` Django helper endpoints with SQL seed/reset scripts.

---

## 7. Phased implementation plan

1. **Confirm decisions/open questions** (section 8), inspect live DB schema.
2. **Bootstrap `core`** schema, roles, helpers, RLS, seed roles; create first
   global admin / stock admin.
3. **Create `stock` schema** tables, constraints, indexes, triggers, grants,
   RLS, RPCs; add pgTAP tests.
4. **Data migration script** from existing public tables + aggregate validation
   on a copy/staging DB; fix any discrepancies.
5. **Frontend branch:** Supabase client + Auth + access guard; replace
   Requests/data layer page by page (group, item, instock, outstock); static
   field config; autocomplete; export; error mapping.
6. **Local verification:** Vitest + pgTAP + Cypress; role tests.
7. **Staging/cutover:** migrate snapshot, deploy frontend, smoke test with
   real roles; freeze old backend, final sync, go live.
8. **Cleanup:** remove Fly/Django artifacts; update docs (`AGENTS.md`,
   `README.md`, `.agents/summary`, `CONTEXT.md`); optionally migrate other
   apps onto `core` roles.

---

## 8. Decisions / open questions

1. **`sum_price` semantics:** current create code sums all instock receipts and
   never subtracts outstock. Confirm whether to preserve that or change to
   current-stock value. This affects migration validation and UI display.
2. **Aggregate recalculation:** recompute counts/quantity/min/max/sum from
   instocks/outstocks after every mutation (recommended), or preserve legacy
   incremental semantics. Check production data for drift first.
3. **Delete permissions:** admin-only vs allow editors to delete stock events.
4. **`customers`/`jobs`:** owned by stockmanager or external/shared? Which
   schema?
5. **Sales access:** sales users should have no `stock` membership; confirm
   whether any sales role needs read-only stock visibility (`viewer`).
6. **Account/role management:** dashboard/SQL/local script initially, or build
   an admin UI (would need an Edge Function/service-role backend)?
7. **Row shape/read views:** direct PostgREST embeds with frontend mapper vs
   security-invoker views for list rows.
8. **Shared schema exposure:** expose `core` (query own memberships) or expose
   only `stock` with a `stock.my_access()` wrapper.
9. **Local Supabase setup:** shared local project vs separate per-repo local
   stacks; migration coordination across repos.
10. **Timezone/date defaults:** Bangkok date vs UTC for `stock_date` default and
    `DD/MM/YYYY` parsing.
11. **Search endpoints:** simple PostgREST filters vs security-invoker views/RPC
    for multi-table search fields (`item__code`, `group__name`, etc.).
12. **CSV export size:** client-side chunked export is fine for expected data
    volumes? If very large, consider a dedicated export RPC/ops job.
