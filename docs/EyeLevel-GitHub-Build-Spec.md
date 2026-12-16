# EyeLevel: GitHub build specification

Internal stock replenishment, purchasing and receiving system for **Eye Institute Whangārei** (an eye clinic). This document is written to be committed to a GitHub repository and handed to **GitHub Copilot coding agent** (or any engineer) so the app can be rebuilt **exactly** as it runs today: same screens, same rules, same database, same look.

It is derived from the running app (React + TypeScript front end, serverless-style TypeScript endpoints, PostgreSQL), not from a generic idea of the product. Where this document and an older Copilot Studio / Power Apps prompt disagree, **this document wins**. The old prompt's Dataverse, Entra ID and Power Apps parts do not apply.

---

## 0. How to use this with GitHub

1. Create an empty repository (suggested name `eyelevel`). Commit this file as `docs/SPEC.md`.
2. Copy section 0.1 into `.github/copilot-instructions.md` so every Copilot session sees the ground rules.
3. Create one GitHub issue per **build step** in section 12 (they are written as issue bodies). Assign them to **@copilot** one at a time, in order. Review and merge each pull request before assigning the next.
4. Run the acceptance checklist (section 13) at the end of each step. Do not start step N+1 until step N's checks pass.
5. Section 14 is optional phase 2 (three planned fixes). Build it only after sections 1 to 13 pass.

### 0.1 Text for `.github/copilot-instructions.md`

```markdown
# EyeLevel: instructions for Copilot

- The single source of truth is docs/SPEC.md. Build exactly what it describes. Do not add features, fields or screens.
- If something is unspecified, choose the simplest option and list it under "Assumptions" in the pull request description.
- Stack: TypeScript everywhere. React 18 + Vite + react-router-dom + @tanstack/react-query on the front end. Endpoint files in /endpoints, each exporting `handle(request: Request): Promise<Response>`. PostgreSQL through kysely + postgres (CamelCasePlugin). zod for validation. superjson for every request and response body.
- Every rule marked "enforce on the server" must be enforced in the endpoint, never only on screen.
- Styling: CSS Modules (one .module.css per component or page) using only the CSS variables in docs/SPEC.md section 3. No Tailwind, no UI kit with its own theme, no dark mode.
- Never show a numeric stock balance on Stock Items or on the Consumption "Available now" screen except where the spec says so.
- Identity fields (requested by, received by, used by, recorded by) always come from the signed-in session on the server. Ignore any value the client sends.
- After each change run: npm run typecheck && npm test && npm run build.
```

---

## 1. Brief

Staff scan a product barcode to request more of it. A purchasing officer groups requests by **supplier and delivery location** and raises purchase orders (POs). Staff confirm deliveries against POs, and stock and lot records update. The system also records consumption from clinic cupboards and stock adjustments, with lot traceability from GS1 barcodes.

### Core principles

1. **Scan first, type last.** A scanner (USB keyboard-style, or the phone camera) fills the scan field and presses Enter. Fill automatically whatever can be: the item from the scan, the requester's name from their sign-in, their site from their profile.
2. **Identify products by GTIN only.** A real barcode carries GTIN plus lot, expiry and serial. Only the GTIN identifies the product, so another lot or serial of the same product still matches.
3. **Never silently accept bad data.** A scan that can't be matched, or looks damaged, goes to a Review queue and is never committed.
4. **Audit everything.** Every stock change records who, when and why.
5. **Units everywhere.** Every quantity is shown with its unit (for example "6 × Box of 6").
6. **No numeric stock balances on item screens.** Show status only: Available, Low or Out of stock.
7. **Login required.** Role-based access managed by a sysadmin.
8. **Identity fields are never typed.** Requested By, Received By, Used By and Recorded By are always the signed-in person.
9. **Locations and suppliers are compared by name, ignoring case and extra spaces**, everywhere ("Clinic 2" = "clinic 2").

---

## 2. Stack, repository layout and conventions

### 2.1 Stack (pin these versions)

| Area | Choice |
|---|---|
| Language | TypeScript (strict) |
| Front end | React 18, Vite, react-router-dom 6, @tanstack/react-query 5, react-helmet, sonner (toasts), Radix UI primitives for Dialog, Tabs, Select, Popover, Checkbox, Tooltip (wrapped in local components, see section 3.4) |
| Back end | Plain Node 20 server (Hono + @hono/node-server) that mounts the endpoint files (section 2.3) and serves the built front end |
| Database | PostgreSQL 15+, `postgres` 3.4.9, `kysely` 0.26.3, `kysely-postgres-js` 5.0.1, kysely's `CamelCasePlugin` (snake_case in SQL, camelCase in code) |
| Validation | zod |
| Wire format | **superjson** for every request body and every response body (including errors) |
| Auth | `bcryptjs` 3.0.3 (password hashes), `jose` 6.x (HS256 session JWT), `nanoid` |
| Camera scanning | `@zxing/library` 0.21.3 plus the browser `BarcodeDetector` when available |
| Tests | Vitest + Testing Library |
| CI | GitHub Actions: install, typecheck, test, build on every pull request |

Environment variables: `DATABASE_URL`, `JWT_SECRET` (required), `PORT` (default 3000).

### 2.2 Repository layout

```
/endpoints            one file per endpoint: name_GET.ts | name_POST.ts + name_GET.schema.ts | name_POST.schema.ts
/endpoints/auth       login_with_password_POST, logout_POST, register_with_password_POST, session_GET
/helpers              shared code (gs1.tsx, barcodeMatch.tsx, capabilities.tsx, requireAccess.tsx, poNumber.tsx,
                      locationStock.tsx, userLocations.tsx, db.tsx, schema.tsx (generated types), useAuth.tsx, ...)
/components           shared UI (Button, Input, Select, Dialog, Tabs, Badge, AppLayout, CameraScanner, ...)
/pages                one file per route: _index.tsx (Request, route "/"), purchasing, receiving, consumption,
                      development, items, users, login  (+ .module.css each)
/db/migrations        numbered .sql files (section 5); /db/seed.sql
/server               index.ts (Hono app), router.ts (mounts /endpoints at /_api)
/static               logo files
base.css              global tokens and rules (section 3.1)
```

### 2.3 Endpoint contract (replicate exactly)

- An endpoint file `endpoints/<path>/<name>_<METHOD>.ts` exports `handle(request: Request): Promise<Response>` and is served at `/_api/<path>/<name>` for that HTTP method only (GET or POST, nothing else).
- Its `.schema.ts` exports the zod `schema` for the input (POST), the `InputType` and `OutputType` types, and a client function, for example:

```ts
export const postRequests = async (body: InputType, init?: RequestInit): Promise<OutputType> => {
  const validatedInput = schema.parse(body);
  const result = await fetch(`/_api/requests`, {
    method: "POST",
    body: superjson.stringify(validatedInput),
    ...init,
    headers: { "Content-Type": "application/json", ...(init?.headers ?? {}) },
  });
  if (!result.ok) {
    const errorObject = superjson.parse<{ error: string }>(await result.text());
    throw new Error(errorObject.error);
  }
  return superjson.parse<OutputType>(await result.text());
};
```

- Success: `new Response(superjson.stringify(output))`. Failure: `new Response(superjson.stringify({ error: message }), { status })` (400 for validation and business-rule errors, 401 not signed in, 403 no permission, 500 unexpected).
- The front end only ever calls endpoints through these client functions.
- Access is checked on the server by `requireAccess(request, ...capabilities)`: no capabilities means any signed-in user; one or more means the user needs **at least one** of them; sysadmins always pass; `"sysadmin"` alone means sysadmin only. 401 for "Not authenticated", 403 for "You don't have permission to do that." / "Only a sysadmin can do that."
- Anything that changes several rows runs in **one database transaction**.
- Because a phone app may wrap this API later, **never change an existing input or output shape**; only add optional fields.

---

## 3. Design system (match exactly)

Light theme only. Precision-instrument look: hairline rules, tabular numerals, monospace for barcodes, PO numbers and quantities, brand blue as the single signal colour against cool clinical neutrals. Dense and compact. Flat (shadows only on overlays). Status is shown with icon + label + subtle tint, not a rainbow.

### 3.1 `base.css` (global, verbatim)

```css
@import url('https://fonts.googleapis.com/css2?family=Newsreader:opsz,wght@6..72,400;6..72,500;6..72,600&family=IBM+Plex+Sans:wght@400;500;600&family=IBM+Plex+Mono:wght@400;500;600&display=swap');

:root {
  --z-overlay: 400;
  --z-spotlight: 1000;
  --z-critical: 2000;

  --spacing-1: 0.25rem;  --spacing-2: 0.5rem;  --spacing-3: 0.75rem;  --spacing-4: 1rem;
  --spacing-6: 1.5rem;   --spacing-8: 2rem;    --spacing-12: 3rem;    --spacing-16: 4rem;  --spacing-20: 5rem;

  --background: #f4f8fa;          --foreground: #142430;
  --surface: #e8f1f5;             --surface-foreground: #142430;
  --sidebar: #e8f1f5;             --sidebar-foreground: #142430;
  --card: #ffffff;                --card-foreground: #142430;
  --popup: #ffffff;               --popup-foreground: #142430;
  --primary: #0f6ba3;             --primary-foreground: #f5fafd;
  --secondary: #d7e6ed;           --secondary-foreground: #142430;
  --accent: #4a9d4f;              --accent-foreground: #f5fbf5;
  --muted: #e1edf2;               --muted-foreground: #5c7585;
  --success: #3f8a46;             --success-foreground: #f5fbf5;
  --error: #b3382c;               --error-foreground: #fdf5f2;
  --warning: #b6791f;             --warning-foreground: #fdf8f2;
  --info: #0f6ba3;                --info-foreground: #f5fafd;
  --info-hover: #0c5783;          --info-active: #0a4769;
  --border: #cfe0e8;

  --font-family-base: 'IBM Plex Sans', system-ui, sans-serif;
  --font-family-display: 'Newsreader', Georgia, serif;
  --font-family-monospace: 'IBM Plex Mono', 'SFMono-Regular', monospace;

  --shadow: 0 1px 2px rgba(20, 36, 48, 0.06);
  --shadow-md: 0 2px 6px rgba(20, 36, 48, 0.08);
  --shadow-lg: 0 8px 24px rgba(20, 36, 48, 0.12);
  --shadow-focus: 0 0 0 3px rgba(15, 107, 163, 0.25);

  --radius-sm: 2px;  --radius: 4px;  --radius-md: 6px;  --radius-lg: 8px;  --radius-full: 9999px;

  --animation-duration-fast: 100ms;
  --animation-duration-normal: 180ms;
  --animation-duration-slow: 280ms;
}

/* Adaptive table columns, all screens: headings and short values (codes, numbers, dates) stay on one
   line; text columns wrap at word breaks but never get squeezed below a readable width. */
th { white-space: nowrap; vertical-align: bottom; }
td { vertical-align: middle; min-width: 3.5rem; overflow-wrap: break-word; }

/* Phones and small tablets */
@media (max-width: 768px) {
  :is(div, section):has(> table) { overflow-x: auto !important; -webkit-overflow-scrolling: touch; max-width: 100%; }
  table { min-width: 36rem; }
  th, td { padding-left: var(--spacing-3) !important; padding-right: var(--spacing-3) !important; }
  td:not([class*="mono"]):first-child,
  td:not([class*="mono"]):nth-child(2) { min-width: 8rem; }
  /* 16px inputs stop iPhones zooming the page when a field is tapped. */
  input, select, textarea { font-size: 16px; }
}

/* Touch screens: comfortable tap targets. */
@media (pointer: coarse) {
  button,
  input:not([type="checkbox"]):not([type="radio"]),
  select { min-height: 44px; }
}
```

Chart colours (if ever needed): `#0f6ba3`, `#4a9d4f`, `#b6791f`, `#7a4ea3`, `#5c7585`.

### 3.2 Colour roles

- **Brand blue `#0f6ba3`**: primary actions, links, active nav and active tab.
- **Brand green `#4a9d4f` / `--success`**: positive confirmation only (the "Good" condition, confirm buttons, "Available").
- **Warning `#b6791f`**: alert bars, count badges, "Low", expiring soon.
- **Error `#b3382c`**: errors, destructive actions, "Out of stock", expired.
- Page background `--background`; panels one step darker `--surface`; cards white `--card`; text deep ink-blue `--foreground`; hairline 1px `--border` everywhere. Prefer dividers and grid alignment over card-in-card nesting.
- The logo always sits on a white or pale-blue surface, never directly on brand blue.

### 3.3 Typography and numerals

- Body: IBM Plex Sans. Page titles and the brand name: Newsreader (display). Barcodes, PO numbers, quantities, dates in tables: IBM Plex Mono with `font-variant-numeric: tabular-nums` (a `.mono` class in each module).
- Page title (`h1`): Newsreader 1.75rem, weight 500, letter-spacing -0.01em, margin 0. Subtitle: 0.9375rem, `--muted-foreground`, max-width 46rem.
- Table heading cells: 0.75rem, weight 500, uppercase, letter-spacing 0.04em, `--muted-foreground`, background `--surface`, bottom border 1px `--border`, padding `--spacing-3 --spacing-4`.
- Table body cells: 0.875rem, padding `--spacing-2 --spacing-4`, bottom border 1px `--border` (none on the last row).
- Form labels (login and dialogs): 0.75rem, weight 500, uppercase, letter-spacing 0.04em, `--muted-foreground`. Hints: 0.8125rem `--muted-foreground`.

### 3.4 Components (local wrappers; same props everywhere)

**Button** (`variant`: primary, secondary, destructive, outline, ghost, link; `size`: sm 1.5rem high, md 2.5rem (default), lg 3rem, icon sizes). Inline-flex, gap `--spacing-2`, IBM Plex Sans weight 500, radius `--radius` (lg: `--radius-md`), 1px border. Primary: brand fill, light text. Secondary: `--secondary` fill. Destructive: `--error` fill. Outline: transparent with brand border and brand text; hover tints 12% brand. Ghost: no border, brand text, hover tint. Link: brand text, underline on hover, min-height 2.75rem. Focus ring: 2px `--background` then 2px `--primary` (error for destructive). Disabled: opacity 0.5, no pointer events. Hover/active mix the base colour 90% / 85% with its foreground.

**Input / Textarea / Select**: height 2.5rem, `--card` background, 1px `--border`, radius `--radius`, padding `--spacing-2 --spacing-3`, font 1rem. Hover: border 80% brand. Focus: border brand plus `0 0 0 3px` brand at 15%. Disabled: `--muted` background, 0.75 opacity. Placeholder `--muted-foreground` at 0.7 opacity.

**Badge** (`variant`: primary, secondary, outline, success, warning, destructive): pill (`--radius-full`), padding `--spacing-1 --spacing-3`, 0.875rem, weight 500. Success, warning and destructive are the colour at 15% over `--surface` with colour text and a 20% border.

**Tabs** (Radix): list has a 1px bottom border and scrolls horizontally with the scrollbar hidden; trigger 0.9rem weight 500 muted, padding `--spacing-3 --spacing-4`; active trigger is brand, weight 600, with a 2px brand underline; hover shows a 2px 30% muted underline.

**Dialog** (Radix): overlay black at 50%; content centred, width 32rem, max 90vw by 85vh, `--popup` background, radius `--radius-md`, `--shadow-lg`, padding `--spacing-6`, round close button top right, header title 1.25rem weight 600 + muted description 0.875rem, footer right-aligned with gap `--spacing-2`.

**Toasts**: sonner, success and error; used for every save result.

### 3.5 Shell (every signed-in page)

- Sticky header, `--surface` background, bottom hairline, inner max-width **1180px**, padding `--spacing-3 --spacing-6`. Left: the logo (44px high), a 1px × 24px divider, then **EyeLevel** in Newsreader 1.125rem weight 500. Middle: the nav. Right: user name (0.8125rem weight 500) over role name (0.75rem muted), right-aligned, then an outline small **Sign out** button.
- Nav links: 0.875rem weight 500, muted, padding `--spacing-2 --spacing-3`, radius `--radius-sm`; hover `--muted` fill; active: brand text, `--background` fill, 1px border.
- Page content: max-width 1180px, padding `--spacing-6` (`--spacing-4` on phones).
- Under 720px the header stacks, the nav becomes **one swipeable row** (no wrap, horizontal scroll, links never shrink) and the user box spans the width.
- **Alert bars** below the header (warning fill, centred, 0.875rem, a bold underlined "Review now" link):
  - `1 delivery arrived without a purchase order and needs your confirmation.` / `N deliveries arrived without a purchase order and need your confirmation.` → `/purchasing?tab=unordered`
  - `1 free-text request is waiting to be matched to a stock item.` / `N free-text requests are waiting to be matched to a stock item.` → `/purchasing?tab=unlisted`
- Purchasing nav item carries a warning-coloured count pill (monospace 0.6875rem) of unordered deliveries + unlisted requests, only for people with purchasing. The count refreshes on window focus, on mount, and after the person's own actions. **No timer polling.**

### 3.6 Navigation

Nav items come from the capability list in this order, one item per path (duplicates removed): Request `/`, Purchasing `/purchasing`, Receiving `/receiving`, Consumption `/consumption`, **Development** `/development` (shown once for anyone holding any of adjustments, lots, review, barcode_test), Stock Items `/items`, then **People & Roles** `/users` for sysadmins only. After sign-in, land on the first allowed path (sysadmins land on `/`). Page titles: "Stock Items", "Sign in · EyeLevel", and so on.

### 3.7 Branding assets

Logo: Eye Institute "the visionaries" logo with a transparent background (supplied by the clinic; commit as `static/ei-visionaries-logo-small.png`). Menu bar height 44px; sign-in card height 64px. Alt text "Eye Institute Whangārei".

### 3.8 Login page

Centred card, max-width 24rem, white, 1px border, radius `--radius-md`, padding `--spacing-8 --spacing-6`, on `--background`. Logo (64px, left), title (Newsreader 1.5rem), subtitle (0.875rem muted), form with uppercase labels.

- First run (no users exist): title "Set up your sysadmin account", subtitle "This is the first run. The account you create here becomes the sysadmin, who manages everyone else's access." Fields: Your name, Email, Password (min 8, hint "At least 8 characters."), Confirm password. Button "Create sysadmin account" (lg, primary; "Please wait…" while busy). Mismatch error: "The two passwords don't match."
- Normal: title "Sign in", subtitle "EyeLevel — stock, purchasing and receiving". Fields Email (autofocus), Password. Button "Sign in". Hint under the form: "Forgotten your password? Ask a sysadmin to reset it."
- Errors show in a box with a 3px `--error` left border on `--muted`.

---

## 4. Authentication and roles

### 4.1 Authentication (local accounts)

- **No self-registration.** The very first account is created through the first-run screen and becomes the **Sysadmin**. `register_with_password` refuses everything after the first user (403 "Setup has already been completed. Ask a sysadmin to create your account."). It takes a Postgres advisory lock (`pg_advisory_xact_lock(7342001)`) so two simultaneous first-run requests cannot both succeed. All later accounts are created by a sysadmin in People & Roles.
- `setupStatus_GET` (public) returns `{ needsSetup: boolean }` (true when the users table is empty).
- **Sign-in**: email is lowercased; password compared with bcrypt. A wrong password, an unknown email and a **deactivated account all fail identically** with 401 "Invalid email or password". **Lockout**: 5 failed attempts for an email within 15 minutes locks it for 15 minutes (429 "Too many failed login attempts. Account locked for N more minutes."). Attempts for the same email are serialised with `pg_advisory_xact_lock(hashtextextended(email,0))`. A successful sign-in clears that email's failed attempts. Blocked attempts are not logged (so hammering can't extend the lockout). 10% of sign-ins also delete expired attempts and sessions.
- **Session**: a random 32-byte hex token stored in `sessions` (expires in 7 days); the cookie holds an HS256 JWT (`jose`) carrying `{ id, createdAt, lastAccessed }`. Cookie: `HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=604800`, name `eyelevel_session`. `session_GET` returns `{ user }` or `{ error }`. `logout_POST` deletes the session row and clears the cookie.
- **User payload** (`User`): `id, email, displayName, avatarUrl (always null), siteLocation (default site), siteLocations (default first), roleId, roleName, isSysadmin, capabilities`. Sysadmins always get every capability.
- A deactivated account can't sign in and any existing session stops working.

### 4.2 Capabilities

| Capability | Unlocks |
|---|---|
| request | Replenishment Request (`/`) |
| purchasing | Purchasing, its alerts and the Suppliers tab |
| receiving | Receiving |
| consumption | Consumption |
| adjustments | Development page, Adjustments tab |
| items | Stock Items |
| lots | Development page, Lots tab |
| review | Development page, Review tab |
| barcode_test | Development page, Barcode Test tab |

- **Sysadmin** is a built-in role (`is_system = true`) with every capability plus People & Roles. It can't be deleted or renamed away from its capabilities.
- Seed roles (as in the running app): **Sysadmin**; **Staff** (consumption, receiving, request); **Purchasing Officer** (adjustments, consumption, items, purchasing, receiving, request); **Charge Nurse** (consumption, lots, purchasing, receiving, request). Sysadmins can edit these.
- **Read access**: any signed-in person can read the stock list, the Locations list, and look up an item. People with purchasing, items or receiving can read Supplier details; only purchasing can change them. Receiving users can also read PO data. Everything else needs its capability (**enforce on the server**).
- **Profile**: Name, Email, Role, Site locations (one or more, default first), Active. Only a sysadmin edits profiles. Navigation shows only the areas the role allows, plus the person's name and role. **Do not show their sites in the header.**
- Page guards in the browser are a convenience; the server is what enforces access.

---

## 5. Database (PostgreSQL)

Create with numbered migrations in `/db/migrations`. All timestamps are `timestamptz` unless stated. Names are snake_case in SQL and camelCase in code.

```sql
-- roles and access
create table roles (
  id serial primary key,
  name text not null unique,
  is_system boolean not null default false,
  created_at timestamptz not null default now()
);
create table role_permissions (
  role_id integer not null references roles(id) on delete cascade,
  capability text not null,
  primary key (role_id, capability)
);
create table users (
  id serial primary key,
  email text not null unique,
  name text not null,
  password_hash text not null,
  role_id integer not null references roles(id),
  site_location text,
  site_locations text[] not null default '{}',
  active boolean not null default true,
  created_at timestamptz not null default now()
);
create table sessions (
  token text primary key,
  user_id integer not null references users(id) on delete cascade,
  expires_at timestamptz not null,
  created_at timestamptz not null default now()
);
create index sessions_user_idx on sessions (user_id);
create index idx_sessions_expires_at on sessions (expires_at);
create table login_attempts (
  id serial primary key,
  email varchar not null,
  attempted_at timestamp default current_timestamp,
  success boolean default false
);
create index login_attempts_email_fail_idx on login_attempts (lower(email::text), attempted_at desc) where success = false;
create index login_attempts_cleanup_idx on login_attempts (attempted_at) where attempted_at is not null;

-- reference data
create table suppliers (
  id serial primary key,
  name text not null,
  account_number text,
  ordering_method text not null default 'Email',   -- Email, Phone, Online portal, Fax, Rep visit, Other
  ordering_details text,
  phone text, website text, address text, notes text,
  created_at timestamptz not null default now()
);
create unique index suppliers_name_lower_idx on suppliers (lower(btrim(name)));
create table supplier_contacts (
  id serial primary key,
  supplier_id integer not null references suppliers(id) on delete cascade,
  name text not null, role text, email text, phone text
);
create table locations (
  id serial primary key,
  name text not null,
  address text, phone text, contact_name text, contact_email text,
  notes text,                                       -- "Delivery notes" in the UI
  created_at timestamptz not null default now()
);
create unique index locations_name_lower_idx on locations (lower(btrim(name)));

-- purchase orders (before stock_lots, which refers to them)
create table purchase_orders (
  id serial primary key,
  po_number text not null unique,
  supplier text not null,
  delivery_location text,                             -- one per PO; null on older POs
  status text not null default 'Ordered'
    check (status in ('Ordered','Awaiting Delivery','Partially Received','Received','Cancelled')),
  created_by text,
  created_at timestamptz not null default now()
);
create table po_number_sequence (year_month text primary key, last_number integer not null default 0);

-- stock
create table stock_items (
  id serial primary key,
  barcode text not null unique,                      -- the identifier: the GTIN when the scan had one
  gtin text unique,
  additional_product_id text,                        -- AI 240
  name text not null,
  supplier text not null,                            -- main supplier, by name
  secondary_supplier text,                           -- backup supplier, by name
  unit text not null default 'each',
  reorder_threshold integer not null default 0,
  stock_level integer not null default 0,            -- internal only, never shown as a number
  created_at timestamptz not null default now()
);
create table stock_location_levels (
  id serial primary key,
  item_id integer not null references stock_items(id) on delete cascade,
  location text not null,
  quantity integer not null default 0,
  updated_at timestamp not null default now()
);
create unique index stock_location_levels_item_loc_idx on stock_location_levels (item_id, lower(btrim(location)));
create table stock_lots (
  id serial primary key,
  item_id integer not null references stock_items(id),
  lot_number text,
  expiry_date date,
  manufacture_date date,
  serial_number text,
  gtin text,
  additional_product_id text,
  supplier text,
  po_id integer references purchase_orders(id),
  quantity_received integer not null default 0,
  quantity_remaining integer not null default 0,
  status text not null default 'active' check (status in ('active','depleted','expired','quarantined')),
  created_at timestamptz not null default now()
);
create index stock_lots_item_idx on stock_lots (item_id);
create table stock_lot_movements (                    -- the audit trail
  id serial primary key,
  lot_id integer references stock_lots(id),
  item_id integer not null references stock_items(id),
  change_quantity integer not null,                   -- signed
  reason text not null check (reason in ('receipt','issue','adjustment_recount','adjustment_damage',
                                         'adjustment_expired','adjustment_found','adjustment_other')),
  reference text, notes text, created_by text, location text,
  created_at timestamptz not null default now()
);

-- requests and receipts
create table replenishment_requests (
  id serial primary key,
  staff_name text not null,
  location text not null,
  notes text,
  created_at timestamptz not null default now()
);
create table request_lines (
  id serial primary key,
  request_id integer not null references replenishment_requests(id) on delete cascade,
  item_id integer references stock_items(id),         -- null for free text
  quantity integer not null check (quantity > 0),
  quantity_received integer not null default 0,
  po_id integer references purchase_orders(id),
  delivery_location text,
  supplier_override text, supplier_switch_note text, supplier_switched_by text, supplier_switched_at timestamptz,
  free_text_description text, free_text_supplier text,
  free_text_resolved_at timestamptz, free_text_resolved_by text, free_text_resolution text,
  constraint request_lines_item_or_free_text check (item_id is not null or free_text_description is not null)
);
create index request_lines_item_idx on request_lines (item_id);
create index request_lines_po_idx on request_lines (po_id);
create index request_lines_free_text_open_idx on request_lines (id) where item_id is null and free_text_resolved_at is null;
create table receipts (
  id serial primary key,
  po_id integer not null references purchase_orders(id),
  received_by text not null,
  location text,
  notes text,
  created_at timestamptz not null default now()
);
create table receipt_lines (
  id serial primary key,
  receipt_id integer not null references receipts(id) on delete cascade,
  item_id integer not null references stock_items(id),
  quantity_received integer not null check (quantity_received >= 0),
  condition text not null default 'Good' check (condition in ('Good','Damaged','Incorrect Item'))
);
create table unordered_receipts (
  id serial primary key,
  received_by text not null,
  received_by_user_id integer references users(id),
  supplier text, reference text, location text, notes text,
  status text not null default 'pending' check (status in ('pending','confirmed','rejected')),
  decided_by text, decided_at timestamptz, decision_notes text,
  created_at timestamptz not null default now()
);
create index unordered_receipts_status_idx on unordered_receipts (status, created_at);
create table unordered_receipt_lines (
  id serial primary key,
  receipt_id integer not null references unordered_receipts(id) on delete cascade,
  item_id integer not null references stock_items(id),
  quantity integer not null check (quantity > 0),
  condition text not null default 'Good' check (condition in ('Good','Damaged','Incorrect Item')),
  lot_number text, expiry_date date, serial_number text, gtin text, additional_product_id text
);
create index unordered_receipt_lines_receipt_idx on unordered_receipt_lines (receipt_id);

-- barcode scanning
create table barcode_scans (
  id serial primary key,
  raw_barcode text not null,
  parsed jsonb not null,
  status text not null check (status in ('matched','unmatched','review')),
  matched_item_id integer references stock_items(id),
  context text not null check (context in ('request','receiving','adjustment','test','consumption')),
  resolved boolean not null default false,
  resolution_notes text,
  created_at timestamptz not null default now()
);
create index barcode_scans_status_idx on barcode_scans (status, resolved);
create table gs1_ai_definitions (
  ai text primary key, label text not null, description text,
  type text not null check (type in ('fixed','variable')),
  length integer, max_length integer,
  is_date boolean not null default false,
  separator_required boolean not null default false,
  updated_at timestamptz not null default now()
);
create table barcode_rules (                           -- optional manufacturer rules; no screen edits these
  id serial primary key,
  manufacturer text not null, gtin_prefix text,
  require_lot boolean not null default false,
  require_expiry boolean not null default false,
  require_serial boolean not null default false,
  notes text, active boolean not null default true,
  created_at timestamptz not null default now()
);
```

Notes:
- Other tables refer to a **supplier or location by its name as text**, not by a foreign key. Comparisons are case-insensitive and ignore extra spaces.
- The running app's database check on `purchase_orders.status` accidentally omits `'Cancelled'` even though the code sets it. The DDL above includes it, as intended.
- `login_attempts` and `po_number_sequence` are small helper tables; `po_number_sequence.year_month` is `YYMM`.
- Seed (`/db/seed.sql`): the four roles above with their `role_permissions`; the **full GS1 Application Identifier table** (541 rows in the running app). Seed it from GS1's public registry (`https://ref.gs1.org/ai/GS1_Application_Identifiers.jsonld`) with a one-off script `npm run seed:gs1` that upserts `ai, label, description, type (fixed|variable), length, max_length, is_date` (dates are `is_date = true`). Minimum rows the parser must have if the registry can't be reached: 00 SSCC fixed 18; 01 GTIN fixed 14; 02 CONTENT fixed 14; 10 BATCH/LOT variable max 20; 11, 12, 13, 15, 16, 17 dates fixed 6 (`is_date`); 20 VARIANT fixed 2; 21 SERIAL variable max 20; 240 ADDITIONAL ID variable max 30; 241 variable max 30; 30 VAR. COUNT variable max 8; 37 COUNT variable max 8; and the fixed 6-digit measure families 310x to 369x.
- **Stock Location Level**: one row per item per location (case/space-insensitive). Kept in step with `stock_items.stock_level`: a Good receipt adds at the PO's delivery location (else the receiver's site); a confirmed unordered delivery adds at its location; consumption subtracts at the chosen location (not below 0 there); an adjustment applies at its chosen location. Implement as `applyLocationStock(trx, itemId, location, delta)`: `insert ... on conflict (item_id, lower(btrim(location))) do update set quantity = greatest(quantity + delta, 0), updated_at = now()`. Stock counted before the table existed has no location and shows only in the all-locations total.

---

## 6. GS1 barcode parsing (build and test this first)

One reusable parser in `helpers/gs1.tsx`: `parseBarcode(db, raw) → ParsedBarcode`.

```ts
interface ParsedField { ai: string; label: string; rawValue: string; value: string }   // dates as YYYY-MM-DD
interface ParsedBarcode {
  raw: string; isGs1: boolean;
  fields: ParsedField[];             // only the reported AIs found, first occurrence of each
  gtin: string | null; lot: string | null; expiryDate: string | null; serial: string | null;
  quantity: string | null;           // AI 37
  additionalProductId: string | null;
  gtinChecksumValid: boolean | null; // null = not applicable
}
```

**Reported AIs** (everything else is walked past, never reported): 01 GTIN (14 digits, fixed), 10 Batch/Lot (variable, up to 20), 17 Expiry (YYMMDD fixed 6), 21 Serial (variable, up to 20), 37 Quantity (variable, digits only, up to 8), 240 Additional product ID (variable, up to 30). Only the **first** occurrence of each reported AI is used.

**Accepted input**: (1) concatenated GS1-128 / DataMatrix / QR text, with FNC1 (ASCII 29, "GS") after variable fields; (2) bracketed form `(01)00312345678912(17)271231(10)LOT1`; (3) a plain 8, 12, 13 or 14 digit number: a GTIN only; (4) anything else: not GS1, no GTIN, so "unmatched". Trim the input, strip a leading symbology identifier (`]` + letter + digit, such as `]C1`, `]d2`, `]Q3`) and a leading GS.

**Walking the concatenated string.** Load the AI table once (cached in memory) and look up the AI at each position by trying 4, 3 then 2 characters. For a fixed AI consume exactly `length` characters (if short, stop and keep what was found). Stop at the first unrecognised AI and keep what was found before it. Use the **full** table so digits inside an ignored AI's value (for example an ignored production date `250101` contains "10") are never mistaken for a wanted AI.

**Where a reported variable field (10, 21, 37, 240) ends**, whichever comes first: the first GS; a trigger for a **higher-numbered** reported AI found after at least one value character; the end of the data. There is no maximum-length cut-off. AI 10 can be cut by 17, 21, 37 or 240; AI 21 by 37 or 240 (never 10); AI 37 only by 240; AI 240 never. A non-reported variable AI ends at the GS, or at its max length (then look ahead for the earliest position where a recognised AI starts and the rest of the string parses cleanly).

**Trigger validity**: "17" only if exactly 6 digits follow. "37" only if 1 to 8 digits follow and they run to a GS, the end of the data, or "240". "21" and "240" count wherever they appear after the first value character.

**Dates**: two-digit year 00 to 50 is 2000 to 2050; 51 to 99 is 1951 to 1999. Day 00 becomes 01. An invalid month gives no date (keep the raw text).

**GTIN checksum**: GS1 mod-10 (weights 3,1 alternating from the right of the body) for 8, 12, 13 and 14 digits. Any other length: not applicable (`null`).

**Matching and status** (`helpers/barcodeMatch.tsx`, read-only so it is safe to call before any write): find the stock item whose `gtin` or `barcode` equals the parsed GTIN; if none, whose `barcode` equals the whole raw scan. Issues: an invalid checksum adds "GTIN check digit is invalid — the scan may be damaged or mistyped." Optional manufacturer rules: an active `barcode_rules` row matches by `gtin_prefix` (GTIN starts with it) or, when the prefix is empty, by `manufacturer` equal to the item's supplier; each missing required lot, expiry or serial adds an issue such as "<manufacturer> requires a lot number, but none was found in this scan." Status: **matched** (item found, no issues), **review** (item found but there are issues), **unmatched** (no item).

`parseBarcode_POST` (any signed-in user): `{ barcode, context: request|receiving|adjustment|test|consumption, log (default true) }` → `{ parsed, status, item, issues, rule, scanId }`. It logs to `barcode_scans` **except** when `log` is false (Barcode Test passes false, so nothing is saved). Unmatched and review scans appear in the Review queue.

**Test cases (all must pass; put them in `helpers/gs1.spec.tsx`)**
1. `(02)00312345678905(11)250101(01)00312345678912(17)271231(10)LOTZZZ` → GTIN `00312345678912`, expiry 2027-12-31, lot `LOTZZZ`.
2. `0100312345678912112501011727123110LOTABC` → lot `LOTABC` (not corrupted by "10" inside `250101`).
3. `10LOTABC21SN77240ADD-XYZ` → lot `LOTABC`, serial `SN77`, additional ID `ADD-XYZ`.
4. `21SN1099240ADD` → serial `SN1099` (not cut at "10"), additional ID `ADD`.
5. `21SN17AB240ADD` → serial `SN17AB` ("17" lacks 6 digits).
6. `21SN773712240ADD` → serial `SN77`, quantity `12`, additional ID `ADD`.
7. `21SN3712` → serial `SN`, quantity `12`. `21SN37AB` → serial `SN37AB`.
8. `]C1` + `010031234567891210LOT1` → GTIN found, lot `LOT1` (prefix stripped).
9. `(01)00312345678912(10)A(01)00000000000000` → first AI 01 wins.
10. `5012345678900` → plain GTIN; `ABC123` → not GS1, no GTIN.
11. A GTIN with a wrong check digit → status review, not matched-clean.

---

## 7. API reference

All paths are under `/_api`. Bodies are superjson. "Any" means any signed-in person.

| Endpoint | Method | Access | Purpose and shapes |
|---|---|---|---|
| `setupStatus` | GET | public | `{ needsSetup }` |
| `auth/register_with_password` | POST | public (first run only) | `{ email, password(min 8), displayName }` → `{ user }` |
| `auth/login_with_password` | POST | public | `{ email, password }` → `{ user }` |
| `auth/logout` | POST | any | clears session |
| `auth/session` | GET | any | `{ user }` or `{ error }` |
| `items` | GET | any | `{ items: StockItem[] }` |
| `items` | POST | items or barcode_test | add: `{ barcode, gtin?, additionalProductId?, name, supplier, secondarySupplier?, unit="each", reorderThreshold=0, stockLevel=0 }` → `{ item }` |
| `itemsUpdate` | POST | items | `{ id, barcode, gtin?, additionalProductId?, name, supplier, secondarySupplier? (omitted = unchanged, "" = clear), unit, reorderThreshold }` → `{ item }` |
| `itemDelete` | POST | items | `{ id }` → `{ ok }` (only if no history, see 8.5) |
| `parseBarcode` | POST | any | see section 6 |
| `outstandingRequests` | POST | request | `{ itemId }` → `{ requests: { lineId, quantity, quantityReceived, requestedAt, requestedBy, location, poNumber, poStatus }[] }` |
| `requests` | POST | request | `{ location?, notes?, lines: ({ itemId, quantity>=1, deliveryLocation?, supplier? } \| { freeText:{ description(min 3), supplier?, confirmedNotListed: true }, quantity, deliveryLocation? })[] (min 1) }` → `{ requestId, lineCount }`. Ignores any `staffName`. |
| `purchasing` | GET | purchasing or receiving | `{ pending: PendingLine[], purchaseOrders: PurchaseOrderSummary[] }` (shapes below) |
| `nextPoNumber` | GET | purchasing | `{ suggestedPoNumber }` |
| `purchaseOrders` | POST | purchasing | `{ poNumber, supplier, deliveryLocation?, lineIds[] }` → `{ poId, poNumber, lineCount }` |
| `purchaseOrderStatus` | POST | purchasing | `{ poId, status: "Ordered" \| "Awaiting Delivery" }` |
| `purchaseOrderMoveItem` | POST | purchasing | `{ poId, itemId, supplier, note? }` → `{ released, poCancelled }` |
| `lineSupplierSwitch` | POST | purchasing | `{ lineIds[], supplier, note? }` → `{ updated }` |
| `deliveryLocationUpdate` | POST | purchasing | `{ deliveryLocation, lineIds[] }` **or** `{ deliveryLocation, poId }` (exactly one) → `{ updated }` |
| `requestLineRemove` | POST | purchasing | `{ lineIds[] }` **or** `{ poId, itemId }` → `{ removed, posCancelled }` |
| `unlistedRequests` | GET | purchasing | `{ requests: { lineId, description, supplier, quantity, requestedBy, location, requestNotes, requestedAt }[] }` |
| `unlistedRequestResolve` | POST | purchasing | `{ action:"link", lineId, itemId }` or `{ action:"handled", lineId, notes(required) }` |
| `unorderedReceipts` | GET | purchasing | `{ pending: UnorderedReceipt[], resolved: UnorderedReceipt[] }` (last 20 decisions) |
| `unorderedReceipts` | POST | receiving | `{ supplier?, reference?, notes?, lines:{ itemId, quantity>=1, condition, lotNumber?, expiryDate?, serialNumber?, gtin?, additionalProductId? }[] }` → `{ receiptId }` |
| `unorderedReceiptDecision` | POST | purchasing | `{ receiptId, action:"confirm"\|"reject", notes? }` → `{ status }` |
| `unorderedCount` | GET | purchasing | `{ pending, unlisted }` |
| `receipts` | POST | receiving | `{ poId, notes?, lines:{ itemId, quantityReceived>=0, condition, lotNumber?, expiryDate?, manufactureDate?, serialNumber?, gtin?, additionalProductId? }[] }` → `{ receiptId, poStatus }` |
| `consumption` | GET | consumption | `{ available: AvailableItem[], recent: ConsumptionEntry[], locationLevels?: { itemId, location, quantity }[] }` |
| `consumption` | POST | consumption | `{ itemId, quantity>=1, location?, notes? }` → `{ ok }` |
| `adjustments` | POST | adjustments | `{ itemId, lotId?, changeQuantity(non-zero), reason, notes?, location? }` → `{ ok, newStockLevel }` |
| `lots` | GET | lots | `{ lots: LotRow[] }` (only lots with quantity remaining > 0 and status not depleted) |
| `reviewQueue` | GET | review | `{ scans: { id, rawBarcode, parsed, status, context, matchedItemId, matchedItemName, createdAt }[] }` (unresolved, unmatched or review, never tests) |
| `reviewQueue` | POST | review | `{ scanId, action:"link_to_item"\|"dismiss", itemId?, notes? }` |
| `suppliers` | GET | purchasing, items or receiving | `{ suppliers: SupplierRecord[] }` with contacts |
| `supplierSave` | POST | purchasing | `{ id?, name, accountNumber?, orderingMethod="Email", orderingDetails?, phone?, website?, address?, notes?, contacts:{ name, role?, email?, phone? }[] }` → `{ id }` |
| `supplierDelete` | POST | purchasing | `{ id }` |
| `locations` | GET | any | `{ locations: LocationRecord[] }` |
| `locationSave` | POST | sysadmin | `{ id?, name, address?, phone?, contactName?, contactEmail?, notes? }` → `{ id }` |
| `locationDelete` | POST | sysadmin | `{ id }` |
| `adminOverview` | GET | sysadmin | `{ users: AdminUser[], roles: AdminRole[] }` |
| `adminUserCreate` | POST | sysadmin | `{ email, name, password(min 8), roleId, siteLocation?, siteLocations? }` → `{ id }` |
| `adminUserUpdate` | POST | sysadmin | `{ id, name?, roleId?, active?, siteLocation?, siteLocations?, newPassword? }` |
| `adminRoleSave` | POST | sysadmin | `{ id?, name(1..60), capabilities[] }` → `{ id }` |
| `adminRoleDelete` | POST | sysadmin | `{ id }` |

Response shapes used by several screens:

```ts
PendingLine = { id, itemId, barcode, name, supplier /* effective */, primarySupplier, secondarySupplier|null,
  supplierOverride|null, supplierSwitchNote|null, supplierSwitchedBy|null, unit, quantity,
  staffName, location, deliveryLocation, createdAt }
PurchaseOrderLine = { itemId, barcode, name, unit, primarySupplier, secondarySupplier|null, ordered, received }
PurchaseOrderSummary = { id, poNumber, supplier, status, createdBy|null, deliveryLocation|null, createdAt,
  totalOrdered, totalReceived, lines: PurchaseOrderLine[] }
AvailableItem = { id, barcode, name, supplier, unit, stockLevel, reorderThreshold }
ConsumptionEntry = { id, itemId, itemName, changeQuantity, location|null, createdBy|null, notes|null, createdAt }
LotRow = { id, itemId, itemName, barcode, lotNumber, expiryDate, manufactureDate, serialNumber, gtin,
  additionalProductId, supplier, quantityReceived, quantityRemaining, status, createdAt }
UnorderedReceipt = { id, receivedBy, supplier, reference, location, notes, status, decidedBy, decidedAt,
  decisionNotes, createdAt, lines: { id, itemId, itemName, barcode, unit, quantity, condition, lotNumber,
  expiryDate, serialNumber, additionalProductId }[] }
```

**Effective supplier** of a request line = `coalesce(request_lines.supplier_override, stock_items.supplier)`.

**PO numbers** (`helpers/poNumber.tsx`): format `EI-YYMMNNN` (two-digit year, two-digit month, 3-digit counter starting at 001 each calendar month, for example `EI-2611001`). `nextPoNumber` suggests the next number from `po_number_sequence`. The number is editable. When a PO is created with a number matching `^EI-(\d{2})(\d{2})(\d{3})$` for the **current** month, upsert the sequence to `GREATEST(last_number, seq)` so numbers are never reused. PO numbers are unique ("That PO number is already in use.").

---

## 8. Screens and workflows

### 8.1 Replenishment Request (`/`, capability request)

- **How-to box:** (1) Scan the barcode. (2) Can't scan? Search the stock list and add from results. (3) Only if you searched and it isn't listed, request it as free text. Please check the stock list first.
- **Scan field** (auto-focused) plus a **Scan with camera** button: parse, match, add a line with quantity 1; scanning the same item adds 1. Unmatched scan: an error telling them to search instead, and the scan is logged to Review.
- **Search the stock list:** every word typed must appear in name, supplier, code or additional ID. Up to 8 results, each with **Add** (or **Add another** if already on the order). No match: offer "Still not there? Request as free text", prefilled with their words.
- **Collapse after choosing:** choosing an item from search results, or from the free-text suggestions, adds it, clears the search box (closing the results), closes and resets the free-text panel, and scrolls the order table into view. Scanning doesn't need this.
- **Free text:** Description (3+ characters, required), Supplier (optional), Quantity. Cannot be added until they tick "I've searched the stock list and this item isn't listed" (also **enforce on the server**: `confirmedNotListed` must be `true`). While typing, show up to 3 matching stock items with "Add this instead". Free-text lines carry a "free text" badge and a note that purchasing will match or order it.
- **"Already requested" notice** (any added stock item): call `outstandingRequests`. A line is outstanding while Quantity Received < Quantity and its PO (if any) is not Received. Show under the line: the total still outstanding in its unit, and per earlier request the quantity, date, who, site, amount received so far, and the PO number or "not yet ordered". Never blocks adding.
- **Table:** Barcode, Additional ID, Barcode qty (AI 37, display only), Item, Supplier, Unit, Qty needed (editable, min 1), **Deliver to**, Remove.
- **Locations.** Requested by is read-only. "Your site / location" is the default delivery location, prefilled from the profile and editable. Each line has its own **Deliver to**, prefilled from that default and editable per line; a line not edited follows the default if it changes. A line with no location can't be submitted. If the person's profile has one site, these are free-text boxes; if several, they are drop-downs of only those sites (default first) labelled "Ordering for", and the server refuses any other location for them. If both the field and the profile are empty: "Enter a location, or ask a sysadmin to set a site location on your profile."
- **Supplier per line.** If the item has a backup supplier, its Supplier cell is a drop-down of exactly two choices, "main (main)" and "backup (backup)", defaulting to the main. Items without a backup show the supplier as plain text. Choosing the backup sends `supplier` and saves a Supplier Override on the line (note "Chosen when requested", requester and time), so Purchasing groups it under the backup supplier. The server refuses any supplier that isn't the item's main or backup.
- Notes optional. Disable the submit button while saving. On submit create the request and all lines in one transaction and toast "Request #N submitted with X items".

### 8.2 Purchasing (`/purchasing`, capability purchasing). Tabs: Pending requests, Purchase orders, Unordered deliveries, Unlisted requests, Suppliers (`?tab=` in the URL: `unordered`, `unlisted`, etc.)

**Pending requests**
- Lines with no PO, grouped by **effective supplier and delivery location**. Group header: supplier, "Deliver to: location", that location's address / phone / contact / notes if a Location record exists, and the supplier's ordering method, account number and contacts if a Supplier record exists. The header and its action buttons wrap on narrow screens.
- Columns: Barcode, Item, Qty with unit, Requested by, Requester's site, Date, Change location, Out of stock — switch supplier, Remove. A line shows "Backup: name" when the item has a secondary supplier, and "Switched from X by Y — note" when switched.
- **Out of stock — switch supplier** (per line, for lines not yet on a PO). A dialog offers **only the item's own main and backup suppliers** (never the current one, never any other), backup first, with an optional note. The server refuses any other supplier. Saving sets Supplier Override, Note, Switched By and Switched At, so the line regroups under the new supplier. Choosing the item's main supplier clears the override. The item's own supplier settings never change. Unlisted free-text lines can't be switched.
- **Remove**: takes a requested item off the list when it is no longer needed. Available on a pending line, and on an item of a PO that is Ordered or Awaiting Delivery with nothing received. A confirmation explains it can't be undone. Refuse anything already received. A PO left with no lines becomes **Cancelled**, and a request left with no lines is deleted.
- **Change location** (to correct requester error): per line, or for a whole group. Lines then regroup. Refused for lines already on a PO.
- **Generate PO** per group opens a dialog titled "supplier → location" showing the location details, the lines with tick boxes (all ticked), and a PO number field prefilled from `nextPoNumber`.
- **Enforce on the server:** all lines on a PO share one effective supplier **and** one delivery location (refuse otherwise with "A PO can only cover one delivery location. The selected lines go to: X, Y. Raise a separate PO for each."); lines already on a PO can't be added to another ("Some selected lines already have a PO."); mixed suppliers refused ("All lines on a PO must be from the same supplier."). The PO stores its Delivery Location.

**Purchase orders**
- Each PO: number, supplier, created date, delivery location with its details, the supplier's ordering method and contacts, status badge, received/ordered totals, an items table (Ordered, Received, with units).
- **Out of stock — move to backup** on each item row while the PO is Ordered or Awaiting Delivery and none of that item has been received. Pick the new supplier (only the item's main or backup, backup first) and an optional note. The item's lines come off this PO and go back to Pending requests with the new supplier as Supplier Override; the officer then generates a normal PO for that supplier and location. If that leaves the PO with no lines, set its status to **Cancelled** (kept on record, hidden from Receiving). Refuse if the new supplier equals the PO's supplier, or if any of the item was received.
- **Email this PO:** when the supplier's Ordering Method is Email and an order email (or first contact email) exists, show an "Email this PO" `mailto:` link with the PO number, items, quantities and delivery location filled in. Nothing is sent automatically. For Phone, Portal, Fax or Rep visit, just show the details.
- **Mark awaiting delivery** while status is Ordered. Status becomes Partially Received or Received from receipts only.
- **Change location** on a PO still Ordered or Awaiting Delivery (updates the PO and its lines). Refused once anything is received.

**Unordered deliveries**
- Pending deliveries with receiver, time, site, supplier, reference, notes, lines (item, qty, condition, lot, expiry).
- **Confirm receipt:** adds only Good lines to stock (and to the receiver's location level), creates or tops up lots (see 8.3), optional note. **Reject:** adds nothing, keeps the record, note required. Show the last 20 decisions.

**Unlisted requests**
- Free-text lines not yet matched. **Link to stock item** (search, pick, link): the line becomes a normal pending line for that item's supplier, keeping its delivery location. Or **Mark handled** with a required note ("Say how this was handled"). A new product is added in Stock Items first.

**Suppliers**
- A list of suppliers: organisation (with account number and phone), ordering method and details, and all contacts (name, role, email, phone). **Add supplier** and **Edit** open a form: Organisation name, Account number, Order by (Email, Phone, Online portal, Fax, Rep visit, Other) with a details box whose hint changes with the method, Phone, Website, Address, Notes, and a **Contacts** list where any number can be added or removed (each needs a name; blank rows are ignored). Saving replaces the contact list.
- **Rename** carries through to every item (main and secondary supplier), PO, open request line (override and free-text supplier), lot and unordered receipt that uses the old name. A duplicate name (ignoring case and spaces) is refused. **Remove** deletes only the supplier details and contacts, not names already in use.
- On first deployment, create a Supplier record for every distinct supplier name already used on items and POs (a one-off migration).

### 8.3 Receiving (`/receiving`, capability receiving). Tabs: Against a PO, No PO

**Against a PO**
- Pick an open PO (status not Received and not Cancelled), shown as "PO number, supplier → delivery location (status)".
- **Expected on the PO** checklist: Item, Ordered, Received so far, Outstanding, This delivery, with partial / over / complete badges. Ticking a line adds its full outstanding quantity as an editable line; "Tick all outstanding" does every line; un-ticking removes it; scans count toward the same totals; fully received lines are greyed and locked.
- **Scan** each unit (hand scanner or camera, camera stays open for repeated scans): match, check it is on this PO (else error "A scanned item is not on this PO."), parse lot, expiry, serial, quantity and additional ID. Lines are keyed by item + lot + expiry: same lot adds 1, a new lot is a new line, and scans without lot data merge into the plain ticked line. Show the barcode quantity (AI 37) column, display only.
- Each line: editable Quantity and **Condition** (Good, Damaged, Incorrect Item). Received by is the signed-in person. Notes optional.
- **On confirm, in one transaction** (`receipts_POST`): insert the receipt (with the receiver's site as its location) and lines; apply each line's quantity to that item's PO request lines in order, never exceeding what each requested; only **Good** lines increase `stock_level` and the location level (at the PO's delivery location, else the receiver's site); if the scan carried lot, expiry, manufacture date, serial or AI 240, create a Stock Lot or top up the one with the same item + lot + expiry (and set AI 240 if it is newly known) and write a "receipt" movement with reference `PO receipt #<id>` (ticked lines have no lot data, so they update stock but create no lot); recompute PO status (all lines complete = Received, some received = Partially Received, none = Ordered).

**No PO (unordered delivery)**
- Scan items; set condition and quantity; Supplier (prefilled from the first item), Delivery note / reference, Notes, Received by (signed-in person). Show the barcode quantity column.
- Submitting saves it as **pending**. **Stock and lots do not change** until purchasing confirms. It raises the Purchasing alert.

### 8.4 Consumption (`/consumption`, capability consumption)

- A **Location** drop-down at the top (default their default site; their own sites first, then every Location record; a typed box if none exist) sets where usage is logged and which location's stock is shown. Scan an item used (hand scanner or camera). Enter quantity and notes. Used by is the signed-in person. Show the barcode quantity (AI 37) beside the item, display only.
- **Block** if quantity exceeds stock. Draw down **FIFO**: active lots by earliest expiry first (no expiry last), marking a lot depleted at 0 and writing an "issue" movement that carries the location. Any remainder with no lot cover is logged against the item with no lot. Subtract at the chosen location (never below 0 there).
- Views: **Available now** (lists only items with stock currently available at the selected location; an item drops off once its quantity there reaches 0, with a "No stock currently available at <location>" message when none are left; search box; columns Item, Supplier, quantity **in the selected location**, quantity across all locations, and a status badge: Available / Low when at or below threshold / Out of stock, judged on the all-locations total; a footnote counts any units not assigned to a location) and **Recent usage** (item, qty, location, by, when).
- **Stocktake list** for the selected location: **Print stocktake** opens a printable sheet (title with the location, date, who generated it, then Item, Barcode, Supplier, Unit, Expected, a blank Counted box, Notes, and Counted by / Date / Signature lines) and **Export CSV** downloads the same rows. Expected is the quantity recorded at that location. By default only items with stock recorded there are listed; a tick box, "Include items with none recorded here", lists every item. Sorted by item name.

### 8.5 Stock Items (`/items`, capability items)

- Add by scanning a full unit barcode into one field. **Parse it and save only the GTIN** as the identifier (raw text if no GTIN). Save AI 240 as Additional ID if present; it can be typed. Fields: Name (required), Manufacturer/supplier, **Backup supplier (optional)**, Unit, Reorder threshold. The supplier fields suggest names from the Suppliers list and existing items. On edit, a client that doesn't send the backup supplier must leave it unchanged; an empty value clears it. The backup supplier must differ from the main supplier (the server refuses otherwise). Identifier and GTIN stay unique.
- Columns: GTIN/Identifier, Additional ID, Item, Manufacturer/supplier, Backup supplier, Unit, Reorder at, Edit. **Every header sorts**: first click ascending, second descending; text A to Z (case-insensitive, embedded numbers compared as numbers); Reorder at numeric; blanks always last. A search box filters by name, supplier or code, with an "N of M items" count.
- **Hand-held scanner on this page:** a scan made anywhere on the page (no need to click the barcode box first; ignored while typing in another field, in a dialog, or in Edit list mode) is recognised as scanner input when characters arrive faster than about 80 ms apart and end with Enter (at least 6 characters). The Camera button uses the same path. Remove any symbology prefix (`]d2`, `]C1`, `]Q3`, `]E0`) and group separators, parse it and keep the GTIN. If the item already exists, say so and open its Edit dialog. If it is new, fill the barcode box with the GTIN and the Additional ID from AI 240, and move the cursor to the Name box; the person finishes the details and presses Enter to add. Enter in the barcode box never submits the add form by itself.
- **Adjustable column widths:** fixed column widths that the person can change by dragging the right edge of any heading (a thin handle that highlights on hover, wider on touch screens; arrow keys also resize when the handle has focus, 10 px per press). Minimum 60 px per column; double-click a handle to reset that column. The table can be wider than the screen and scrolls sideways inside its box. Widths are remembered per browser (local storage `eyelevel.items.columnWidths`). Defaults in px: identifier 170, Additional ID 170, Item 240, supplier 190, backup supplier 170, Unit 90, Reorder at 110, Edit 80.
- **Edit list** button: turns Item, Manufacturer/supplier, Backup supplier, Unit and Reorder at into editable boxes on every row (barcode and Additional ID are still changed in the row's Edit dialog). A **Save N changes** button saves only rows that changed, reports any that failed and keeps those for retry; Cancel discards.
- **Remove item** in the Edit dialog deletes an item added by mistake, but only if it has no request lines, receipt lines, lots, movements, unordered lines or scans; otherwise refuse with "already has requests, deliveries or stock records, so it can't be removed. Edit it instead." **No stock-on-hand column or opening-stock field.**

### 8.6 Development page (`/development`, any of adjustments, lots, review, barcode_test). Tabs: Lots, Adjustments, Review, Barcode Test

One menu item, "Development". Each tab appears only if the person is a sysadmin or has its capability; the first allowed tab opens by default and the tab is kept in the link (`?tab=`).

**Lots** (lots): Item, Lot, Expiry, Serial, Additional ID, Supplier, Received, Remaining, Status. Flag "expired" if the expiry is past, "expiring soon" within 60 days. Show only lots that still have stock: a lot disappears once its Remaining reaches 0 (status depleted). The record and its movements are kept, so traceability is unaffected.

**Adjustments** (adjustments): Scan an item (barcode quantity shown beside it, display only). Enter a signed change (negative removes), a reason (Recount correction, Damaged / write-off, Expired write-off, Found stock, Other), notes. A **Location** drop-down (default their default site; their sites first, then all Locations) says where the stock is. Recorded by the signed-in person. Refuse if the change would take stock (or a lot) below zero. Write a movement. Apply the change to that location's stock level too. Don't show the resulting number.

**Review** (review): Unresolved scans with status unmatched or review (never tests): raw barcode, context, time, parsed GTIN / lot / expiry / quantity. **Link to stock item:** pick an item, save the scan's GTIN on it, mark resolved. **Dismiss** marks resolved. Nothing from these scans was ever committed.

**Barcode Test** (barcode_test): Paste or scan a barcode and show: format (GS1 / plain), GTIN with checksum valid/invalid, Lot, Expiry, Serial, Quantity (AI 37), Additional ID (AI 240), the field breakdown table (AI, label, raw, decoded), the matched item with its on-file GTIN and Additional ID, issues and status. **Nothing is saved or logged.** No match: **Create stock item from this scan** shows the identifier to save (GTIN, else raw scan), an editable Additional ID prefilled from AI 240, and asks Name, Supplier, Unit, Reorder level. Re-run the test afterwards. Lot, expiry and serial are not saved on the item. (The add-item endpoint therefore accepts either the items or the barcode_test capability.)

### 8.7 People & Roles (`/users`, sysadmin only). Tabs: People, Roles, Locations

- **People:** add (name, email, password of at least 8 characters, role, sites), edit (name, role, sites, active), **reset password** (sysadmin sets a new one). **Sites** are an ordered list: type a site and Add; remove; "Make default" moves one to the front (the first is the default filled in on requests and usage). Suggestions come from existing sites and Location records.
- **Roles:** create, rename, delete (not the Sysadmin role, not a role in use), tick capabilities.
- **Locations:** add, edit, remove with address, phone, contact name, contact email, delivery notes. Seed from sites already in use. Renaming updates every person, request line, request and PO using the old name; removing deletes only the saved details. Details appear on Purchasing (pending groups, POs, the Generate PO dialog).

---

## 9. Cross-cutting rules

- **Phone use and camera scanning.** Every screen must work on a phone (the app is used standing at a cupboard or goods-in bench). Tables adapt their column widths (section 3.1); the menu is one swipeable row; inputs are at least 16px and tap targets at least 44px on touch screens. Every barcode field also has a **Scan with camera** button (Request, Receiving against a PO, Receiving no-PO, Consumption, Adjustments, Barcode Test, and the barcode box on Stock Items add/edit). It opens the rear camera in a window with a framing box, reads GS1 DataMatrix, GS1-128, QR, EAN and UPC, and passes the text into exactly the same parsing and matching as a typed or hand-scanner scan. Remove any leading symbology prefix or group separator. Ignore the same code seen again within 2.5 seconds. On Request and both Receiving tabs the camera stays open for repeated scans with an "N scanned, last: code" line and a Done button; elsewhere it closes after one scan. Vibrate briefly on a successful read where supported.
- **Camera phone tuning** (`components/CameraScanner.tsx`): open the rear camera at up to 1080p with continuous autofocus; read only the area inside the framing box (plus a small margin) about ten times a second, trying the inverted picture on alternate frames for light-on-dark labels; use the native `BarcodeDetector` when it supports `data_matrix`, otherwise ZXing's `MultiFormatReader` on a cropped canvas (the crop must account for `object-fit: cover`); start with a slight zoom (about 1.5x) where the phone supports zoom, with a zoom slider; a Light (torch) button where the phone has one; tap the picture to refocus; on a successful read flash the box green, beep and vibrate. In portrait on a phone the viewfinder is tall (3:4) and the window fills the screen width. Show a clear message if the camera is blocked, missing, or the page is not https.
- Stock increases only from **Good** items on a confirmed receipt or a "found stock" adjustment; it decreases from consumption and negative adjustments; never below zero. Every change writes a Stock Movement.
- Lots are created only when a scan carries lot, expiry, serial or AI 240.
- Reorder status: **Low** when stock ≤ threshold and threshold > 0; **Out of stock** when 0 or less.
- Free-text lines never enter a PO until linked to a stock item.
- AI 37 is **display only**: it never changes a quantity and is not stored on items or lots.
- Buttons that save are disabled while saving, so double-clicks can't create duplicates.
- Locations are compared by trimmed, lower-cased name everywhere (`sameLocation`). A person's location list is `normalizeLocations(primary, list)`: trimmed, de-duplicated case-insensitively, default first.
- Receiving, request, consumption and adjustment pages must use the signed-in user's name and site from the session, never from the request body.

---

## 10. Quality gates

- `npm run typecheck`, `npm test` (Vitest), `npm run build` must pass in CI on every pull request.
- Required unit tests: all section 6 parser cases; PO number format and sequence; location normalisation; FIFO drawdown ordering; receipt status calculation; the Stock Items scan-detection timing rule.
- Required endpoint tests (against a throwaway Postgres): each "refuse" rule in section 8 returns 400 with its message; each capability gate returns 403 for a user without it.

---

## 11. Assumptions the builder may make

Hosting target (any Node host with Postgres), logo file name, and email wording for the PO `mailto:` body are unspecified. Pick the simplest option and record it in the pull request.

---

## 12. Build order (one GitHub issue each, in this order)

1. **Foundations.** Repo, Vite + React + TypeScript, Hono server mounting `/endpoints` at `/_api`, superjson contract, `base.css` tokens, shared components (Button, Input, Select, Dialog, Tabs, Badge, toasts), migrations and seed (roles, GS1 table), CI. Pass section 10 gates on an empty app.
2. **Auth and shell.** First-run sysadmin setup, sign-in with lockout, sessions, `requireAccess`, capabilities, `AppLayout` (header, nav, alert bars), login page, People & Roles (People and Roles tabs).
3. **GS1 parser and Barcode Test.** `helpers/gs1.tsx`, `barcodeMatch.tsx`, `parseBarcode`, the Development page shell with the Barcode Test tab. Pass every section 6 test first.
4. **Stock Items.** Add/edit/remove, sort, search, Edit list, scanner detection, adjustable column widths, Suppliers list read for suggestions.
5. **Locations and Suppliers admin.** Locations tab (rename cascade), Suppliers tab on Purchasing (rename cascade, contacts).
6. **Request.** Scan, search, free text, already-requested notice, deliver-to and supplier-per-line rules.
7. **Purchasing.** Pending groups, switch supplier, remove, change location, Generate PO and numbering, Purchase orders tab, move to backup, email link, mark awaiting delivery.
8. **Receiving.** Against a PO (checklist, scanning, receipt transaction, lots, location levels), No PO tab.
9. **Unordered deliveries and alerts.** Confirm/reject, Unlisted requests, alert bars and nav badge.
10. **Consumption.** Location drop-down, FIFO, Available now, Recent usage, stocktake print and CSV.
11. **Development tabs.** Lots, Adjustments, Review.
12. **Camera scanning and phone polish.** `CameraScanner`, camera buttons on every scan field, mobile layout, touch targets.
13. **Hardening.** Full acceptance run, accessibility pass (labels, focus rings), README with setup steps.

---

## 13. Acceptance checklist

- [ ] All eleven section 6 test cases pass.
- [ ] First run shows "Set up your sysadmin account"; after that, registration is refused; five wrong passwords lock the email for 15 minutes; a deactivated user gets the same error as a wrong password.
- [ ] Scanning a full GS1 barcode into Stock Items stores only the GTIN; another lot of the product then matches on Request. A hand-scanner scan anywhere on Stock Items opens the existing item or starts a new one with the cursor in Name.
- [ ] Quantity (AI 37) shows on Barcode Test, Request, both Receiving tabs, Adjustments, Consumption and Review, and changes no quantity.
- [ ] Choosing an item from search clears the results, closes free text, and shows the order table.
- [ ] Free text can't be added without the "I searched" tick, even by calling the endpoint directly.
- [ ] Requesting an item with an unreceived request shows quantity, date, requester, site, PO status; it disappears once fully received.
- [ ] Each line has a Deliver-to; a multi-site person gets drop-downs limited to their sites; a single-site person types.
- [ ] Purchasing shows separate groups per supplier and location; a PO from mixed locations is refused with the message in 8.2.
- [ ] Suppliers tab: add a supplier with two contacts and an ordering method; edit and remove contacts; a duplicate name is refused; a rename updates items, POs and open lines.
- [ ] An item with a backup supplier shows it on Stock Items and as "Backup: X" on its pending line.
- [ ] On Request, an item with a backup shows a two-option supplier drop-down; choosing the backup puts the line under that supplier in Purchasing. The Purchasing switch dialog lists only that item's main and backup suppliers, and calling the endpoint with any other supplier is refused.
- [ ] Switching a pending line regroups it under the new supplier; switching back to the main supplier clears the override.
- [ ] Out of stock on an ordered PO moves the item back to Pending under the backup supplier; a PO emptied this way becomes Cancelled and disappears from Receiving; an item with anything received can't be moved.
- [ ] A supplier set to Email shows an "Email this PO" link on Ordered POs; nothing is sent automatically.
- [ ] Purchasing can change a location on a line, a group, or an unreceived PO; not on a PO line or a received PO.
- [ ] Location details appear on pending groups, POs and the Generate PO dialog; a rename carries through everywhere.
- [ ] POs number `EI-YYMM001`, `002`…; a new month restarts at 001; typing `010` makes the next suggestion `011`; two users can't get the same number.
- [ ] Edit list changes several items and saves once; a failed row is reported and kept. Remove item works only for an item with no history. A backup supplier equal to the main supplier is refused. Stock Items columns can be dragged wider/narrower, are remembered, and double-click resets one.
- [ ] On a phone: tables scroll sideways, the menu swipes, nothing runs off screen; the camera button reads a GS1 DataMatrix and a plain EAN on Request, both Receiving tabs, Consumption, Adjustments, Barcode Test and Stock Items; a denied camera shows a clear message; typing still works.
- [ ] Part delivery sets Partially Received; the rest sets Received; Damaged adds nothing to stock.
- [ ] An unordered delivery raises the alert and changes no stock until confirmed; Confirm adds Good items and lots; Reject adds nothing and needs a note.
- [ ] Consumption draws earliest-expiring lot first and refuses to exceed stock.
- [ ] Consumption defaults to the person's site, the drop-down switches location and the stock shown; items with none left at the location disappear from Available now; Print stocktake and Export CSV list the selected location. Purchasing can Remove a pending line or an unreceived PO item; a received one is refused.
- [ ] Barcode Test saves and logs nothing; Create stock item from this scan works.
- [ ] The Lots tab shows only lots with stock remaining.
- [ ] Lots, Adjustments, Review and Barcode Test appear only as tabs of one Development page (one menu item); a person sees only the tabs their capabilities allow. A Staff user can't open Purchasing, Development or admin screens, and the endpoints refuse them too (403).
- [ ] No Stock Items or Consumption "Available now" screen shows a numeric stock balance. The header shows name and role only.
- [ ] The design matches section 3 (tokens, fonts, 1180px shell, sticky header, hairline tables, monospace numerals, light theme only).

---

## 14. Phase 2 (NOT in the running app): three planned fixes

These resolve three weaknesses in the original app. Build them only after sections 1 to 13 pass. Where a phase 2 rule conflicts with an earlier section, phase 2 wins. Build in order J1, J2, J3, re-running the section 6 and 13 tests after each.

### J1. Normalise GTINs to 14 digits (fixes EAN-13 vs GS1 mismatch)

A GS1 scan carries a 14-digit GTIN, but a plain EAN-13, UPC-A (12) or EAN-8 scan has fewer digits, so the same product can fail to match.
- **GTIN-14** = the GTIN left-padded with zeros to 14 digits (accept 8, 12, 13, 14 digits only).
- The parser still validates the check digit on the digits as scanned (zero padding doesn't change validity), then **outputs the GTIN as GTIN-14**. Plain 8/12/13/14-digit numbers are normalised the same way.
- Wherever a GTIN is **saved** (Stock Items add and edit, Barcode Test "Create stock item", Review "Link to stock item", lots, unordered lines) store the GTIN-14. If the identifier isn't a valid GTIN length (the raw-text fallback), store it unchanged. Wherever a GTIN is **matched**, compare GTIN-14 to GTIN-14.
- **Migrate** existing items, lots and lines by padding them. If two items become identical after padding, stop and list them for a sysadmin to merge by hand. Never auto-merge. Stock Items shows the GTIN-14.
- Tests: plain `5012345678900` → `05012345678900`. A GS1 scan `0105012345678900` and a plain `5012345678900` match the **same** item. A UPC-A `012345678905` → `00012345678905`. A 9-digit number is not a GTIN (unchanged, no checksum).

### J2. Separator beats guessing (fixes serials/lots containing "37", "21", "17…", "240")

- **Rule 1.** If a variable field (10, 21, 37, 240) is closed by a GS, its value is **everything up to that GS**, with no trigger cutting. Trigger rules from section 6 apply only when no GS appears before the next field.
- **Rule 2.** When a field was cut by a trigger (no GS), the parsed result carries a warning, "Fields were split without separators, so check lot, serial and quantity." Show it on Barcode Test, and in the Review queue entry if the scan is logged for another reason. It doesn't change the status on its own.
- **Rule 3.** Recommend configuring scanners to send FNC1/GS after variable fields. Add this one line to the how-to on Barcode Test.
- Tests: `10LOT1` + GS + `21SN3745` + GS + `240ADD` → lot `LOT1`, serial `SN3745`, no quantity. `21SN3745` (no GS) → serial `SN`, quantity `45`, with the warning. `21SN24099` + GS → serial `SN24099`. All earlier section 6 tests still pass.

### J3. Pick locations from the Locations list (fixes typo-split POs)

Locations are free text today, so "Whangarei", "Whg" and "Whangārei" create separate PO groups.
- The **Locations list is the only source of location names.** Sites on a profile are chosen from the Locations list only (add new sites on the Locations tab first; keep the ordered list and "Make default"). On Request, a person with several sites picks from those sites; a person with one site or none picks from **all** Locations. Free text is no longer allowed and the server refuses a name that isn't in the Locations list. Purchasing "Change location" picks from all Locations. Consumption's location defaults to the default site and may still be edited to a specific cupboard, which stays free text.
- Store a location as a **foreign key to `locations.id`** on users, request lines, requests and POs instead of text. A rename then needs no cascade.
- **Migrate:** list every distinct location name in use, ask a sysadmin to map each to a Location record (merge near-duplicates like "Whg" and "Whangarei" first), then convert. Block the switch-over until every name is mapped.
- Tests: a typed name that isn't a Location is refused on submit; two lines for the same Location always land in one Purchasing group; renaming a Location changes it everywhere with no further updates.

### Phase 2 checklist

- [ ] J1: plain EAN-13 and GS1 scans of the same product match one item; stored GTINs are 14 digits; the migration lists, not merges, collisions.
- [ ] J2: `10LOT1`+GS+`21SN3745`+GS+`240ADD` keeps serial `SN3745`; the separator-less version splits and shows the warning.
- [ ] J3: no free-text location can be saved anywhere; mixed spellings can't produce separate PO groups; the migration mapping is done before switch-over.
