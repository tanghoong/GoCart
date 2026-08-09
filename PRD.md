# GoCart — Product Requirements Document (PRD)

> A self-hosted e-commerce system for a one-person company. MVP is single-tenant for personal use; the long-term path is a multi-tenant SaaS sold to other small merchants.

- **Document version**: v2.0
- **Last updated**: 2026-08-09
- **Status**: MVP planning
- **Supersedes**: v1.0 (2026-07-04) — rewritten in English, framework stack replaced with a standard-library-only stack, and the missing foundational sections (data model, money handling, idempotency, concurrency, security, testing) filled in.

---

## 1. Overview

### 1.1 Background

Build an owned e-commerce system instead of depending on third-party platforms (WooCommerce, Shopify). Initially it sells one physical product and one digital product. Long term the system becomes a multi-tenant SaaS for individual sellers and small merchants.

### 1.2 Goals

- **Short term (MVP)**: a stable, secure, production-ready single-tenant store supporting physical and digital products.
- **Mid term**: validate stability and the real selling workflow; collect feedback from real usage.
- **Long term**: convert to a multi-tenant SaaS other merchants can sign up for.

### 1.3 Engineering goal (equal in weight to the product goal)

This project is also a vehicle for learning Go deeply. The system is built on the Go standard library, without web frameworks or ORMs, so that routing, middleware, SQL, connection pooling, concurrency, and background work remain visible and understood rather than hidden behind abstractions. Where a hand-written implementation is the lesson, we write it by hand.

This goal is binding: a change that ships faster but hides a core mechanic is the wrong trade for this project.

### 1.4 Non-goals (out of scope for this phase)

- Multi-merchant / multi-tenant runtime behaviour (schema readiness only, see §6.3)
- Multi-currency, multi-language UI
- Native mobile apps (responsive web only)
- A promotion rules engine (stacked discounts, tiered member pricing)
- Advanced analytics dashboards
- Storing card data of any kind (see §7.1)

---

## 2. Actors

| Actor | Description | Required for MVP |
| --- | --- | --- |
| **Customer** | Browses products, uses the cart, checks out, looks up orders | Yes |
| **Admin** | Creates products, manages orders, views sales figures | Yes (single account, the owner) |
| **Merchant** | Future multi-tenant role owning their own store | No — schema column reserved, no UI |

---

## 3. Functional requirements (MVP scope)

### 3.1 Product management

- [ ] Create / edit / archive products (admin)
- [ ] Product kind: `physical` or `digital`
- [ ] Product image upload (see §5.7 storage)
- [ ] Stock management (physical products only)
- [ ] Digital product asset or license-key binding

### 3.2 Storefront

- [ ] Product list page and product detail page (server-rendered, see §5.3)
- [ ] Cart (add / remove / change quantity)
- [ ] Checkout (shipping details collected only when the cart contains a physical product)
- [ ] Payment integration (ECPay or NewebPay, one to start)
- [ ] Order confirmation page and confirmation email

### 3.3 Orders and payments

- [ ] Order state machine (see §6.4)
- [ ] Payment webhook handling — signature verified and idempotent (see §7.3)
- [ ] Order lookup by email + order number

### 3.4 Digital delivery

- [ ] On successful payment, generate a download grant with an expiry and a download limit
- [ ] Or email a license key to the customer

### 3.5 Admin back office

- [ ] Admin login (session cookie, see §7.2)
- [ ] Product CRUD screens
- [ ] Order list and status transitions
- [ ] Basic sales figures (today / this month revenue, order count)

### 3.6 Notifications

- [ ] Order confirmation email
- [ ] Payment success email (including download link for digital products)
- [ ] Shipment notification email (physical products)

All emails are sent from the background job runner (§5.6), never inline in a request handler.

---

## 4. Non-functional requirements

| Category | Requirement |
| --- | --- |
| **Performance** | Home page and product pages render in under 2s on a typical connection; server-side handler time under 100ms p95 excluding network |
| **Security** | Server-side validation on every input; password hashing per §7.2; rate limiting on auth and webhook endpoints; parameterised queries via `database/sql` placeholders only — no string-concatenated SQL; CSRF tokens on every state-changing form; no card data ever reaches this server |
| **Availability** | Target 99%+ uptime (single-tenant MVP; not a contractual SLA) |
| **SEO** | Product and category pages are server-rendered HTML with correct `<title>`, meta description, canonical URL, and JSON-LD product markup |
| **Extensibility** | Every business table carries `tenant_id` from day one so multi-tenancy is a policy change, not a migration |
| **Maintainability** | Package-per-domain layout (§5.8); no package may import another domain package's internals |
| **Correctness of money** | All amounts are `int64` minor units (TWD cents). Floating point is banned in any money path (§6.2) |
| **Dependency budget** | `go.mod` contains exactly one third-party `require` (the database driver). Any addition requires a recorded decision in §11 |

---

## 5. Technical architecture

### 5.1 Dependency policy

| Tier | Rule | Examples |
| --- | --- | --- |
| **Tier 0 — standard library** | The default. Reach here first, always. | `net/http`, `database/sql`, `html/template`, `log/slog`, `context`, `crypto/*`, `encoding/json`, `testing` |
| **Tier 1 — `golang.org/x/*`** | Official extended library. Acceptable when the stdlib genuinely lacks the primitive. Must be noted in §11. | `golang.org/x/time/rate` (only if the hand-written limiter proves insufficient) |
| **Tier 2 — third party** | Requires an explicit recorded justification. Currently exactly one is approved. | `github.com/jackc/pgx/v5` (PostgreSQL driver) |

Frameworks (Gin, Echo, Fiber), ORMs (GORM, ent, sqlc-generated runtimes), and DI containers are **not permitted** in this project.

### 5.2 Stack

| Layer | Choice | Note |
| --- | --- | --- |
| Language | Go 1.25+ | Uses `ServeMux` method+pattern routing (1.22+) and `crypto/pbkdf2` (1.24+) |
| HTTP server | `net/http` + `http.ServeMux` | Patterns like `"POST /admin/products/{id}"` |
| Middleware | Hand-written `func(http.Handler) http.Handler` chain | Logging, recovery, request ID, session, CSRF, rate limit |
| Templating | `html/template` | Contextual auto-escaping is the XSS defence |
| Database | PostgreSQL 16+ | Run locally via Docker |
| DB access | `database/sql` + `github.com/jackc/pgx/v5/stdlib` | Hand-written SQL; no ORM |
| Migrations | Hand-written runner over `migrations/*.sql` | See §5.5 |
| Sessions | HMAC-signed cookie + server-side session row | See §7.2 |
| Password hashing | `crypto/pbkdf2` + SHA-256, per-user salt, tuned iteration count | Stdlib; algorithm and cost stored per row for future rotation |
| Background jobs | PostgreSQL job table + Go worker pool | `FOR UPDATE SKIP LOCKED`; see §5.6 |
| Logging | `log/slog` (JSON handler in production) | |
| Config | Environment variables, validated at startup | See §5.9 |
| File storage | `Storage` interface; local filesystem for MVP | Cloudflare R2 later via hand-signed SigV4 |
| Email | `net/smtp` behind a `Mailer` interface | Console mailer in dev |
| Frontend | Server-rendered `html/template` + plain CSS + minimal vanilla JS | No Node toolchain, no build step |
| Deployment | Single static binary in a distroless Docker image | Railway or Fly.io |
| CI | GitHub Actions: `go vet`, `go test -race`, `gofmt` check | |

### 5.3 Frontend decision

The storefront is server-rendered with `html/template`. Rationale:

- SSR is a hard requirement for SEO; `html/template` provides it with no build step.
- A JS framework would add a second toolchain (Node/npm/vite), a second deploy target, cross-origin session handling, and would dilute the Go learning goal.
- `html/template` auto-escaping is context-aware (HTML, attribute, JS, URL), which removes a whole class of XSS bugs.

Interactive parts (cart quantity, add-to-cart) are progressively enhanced: every action works as a plain HTML form POST, and a small amount of vanilla JS upgrades it to an inline update. If the cart UX later proves too limiting, adding HTMX is a reversible, single-file change.

### 5.4 Request flow

```
net/http Server
  └─ middleware chain (recover → requestID → logger → rateLimit → session → CSRF)
       └─ ServeMux route pattern
            └─ handler  (decode + validate input → call service → render template / JSON)
                 └─ service  (business rules, transaction boundary)
                      └─ store  (SQL, *sql.DB / *sql.Tx)
```

Rules:
- Handlers never contain SQL. Stores never contain business rules.
- The transaction boundary lives in the service layer; a store method accepts an interface satisfied by both `*sql.DB` and `*sql.Tx`.
- `context.Context` is threaded from `*http.Request` all the way to every query, so a client disconnect cancels the database call.

### 5.5 Migrations

`migrations/NNNN_name.up.sql` and `.down.sql`, applied in filename order by `cmd/migrate`. A `schema_migrations` table records applied versions. Each migration runs inside a transaction and takes a Postgres advisory lock so two instances cannot race.

This is deliberately hand-written (~80 lines): it teaches transactional DDL, advisory locks, and `embed.FS`.

### 5.6 Background jobs

No Redis, no asynq. A `jobs` table plus a worker pool:

- Producers `INSERT` a job row inside the same transaction as the business change (transactional outbox — an order and its "send confirmation email" job commit atomically or not at all).
- Workers claim work with `UPDATE ... WHERE id IN (SELECT ... FOR UPDATE SKIP LOCKED LIMIT n) RETURNING *`.
- Retries use exponential backoff with `attempts` / `max_attempts`; exhausted jobs move to a dead state and are surfaced in the admin.
- The pool is N goroutines reading from a channel, shut down via `context` cancellation on SIGTERM.

This is the project's main concurrency exercise: goroutines, channels, `select`, context cancellation, and DB-level locking in one place.

### 5.7 File storage

```go
type Storage interface {
    Put(ctx context.Context, key string, r io.Reader, contentType string) error
    Get(ctx context.Context, key string) (io.ReadCloser, error)
    Delete(ctx context.Context, key string) error
}
```

MVP implementation writes under a configured directory. Digital product files are stored outside the web root and are **never** served statically — they are streamed by an authenticated handler that validates a download grant (§7.4).

### 5.8 Package layout

```
/cmd
  /gocart            # HTTP server entry point
  /migrate           # migration runner entry point
/internal
  /platform          # shared: config, db, logging, httpx, crypto, validation
  /auth              # admin accounts, sessions, password hashing
  /catalog           # products, images, categories
  /inventory         # stock levels and movements
  /cart              # cart and cart items
  /orders            # orders, order items, state machine
  /payments          # provider adapters, webhook ingestion, idempotency
  /delivery          # digital download grants and license keys
  /notify            # email templates and sending
  /jobs              # job queue and worker pool
  /web               # handlers, middleware, template rendering
/web
  /templates         # html/template files
  /static            # css, js, images
/migrations          # *.up.sql / *.down.sql
```

Import rule: domain packages may import `platform`, never each other. Cross-domain coordination happens in the service layer under `web` or in a dedicated orchestration service, wired in `cmd/gocart`.

### 5.9 Configuration

All configuration comes from environment variables, read once at startup into a `Config` struct and validated before the server binds its port. A missing or malformed required variable is a fatal startup error, never a runtime surprise.

| Variable | Required | Purpose |
| --- | --- | --- |
| `GOCART_ADDR` | no (`:8080`) | Listen address |
| `GOCART_DATABASE_URL` | yes | PostgreSQL DSN |
| `GOCART_SESSION_KEY` | yes | 32-byte hex HMAC key for session cookies |
| `GOCART_BASE_URL` | yes | Public URL, used in emails and payment callbacks |
| `GOCART_STORAGE_DIR` | yes | Local file storage root |
| `GOCART_SMTP_*` | yes in prod | Mail transport |
| `GOCART_PAYMENT_*` | yes in prod | Provider merchant ID, hash key, hash IV |
| `GOCART_ENV` | no (`development`) | Switches log format, cookie `Secure`, error verbosity |

Secrets are never committed. `.env.example` documents the full set with placeholder values.

### 5.10 Coding conventions

- Every `.go` file opens with a header comment stating the file's purpose and its role in the system.
- Non-obvious Go mechanics (goroutines, channels, `context` cancellation, `defer`, interface satisfaction, `database/sql` pooling, `http.Handler` composition, slice/map behaviour) carry a short comment explaining *why it works that way*.
- All code, comments, identifiers, log messages, commit messages, and documentation are in English.
- Errors are wrapped with `fmt.Errorf("...: %w", err)`; sentinel errors (`ErrNotFound`, `ErrConflict`) are declared per package and matched with `errors.Is`.
- Handlers map domain errors to HTTP status codes in one place; internal error detail is logged, never rendered to the user.
- `gofmt` and `go vet` are clean before every commit.

---

## 6. Data model

### 6.1 Conventions

- Primary keys: `bigint generated always as identity` (or UUID for anything exposed publicly, e.g. download tokens).
- Every business table has `tenant_id bigint not null references tenants(id)` and an index leading with `tenant_id`.
- Timestamps are `timestamptz`, stored in UTC, rendered in the store's configured timezone.
- Soft delete is not used; products have a `status` and orders have a state machine.

### 6.2 Money

All monetary values are `bigint` columns named `*_cents`, holding TWD minor units, paired with a `currency char(3)` column on `orders` and `products`. Go maps these to `int64`. Rounding happens once, at tax/shipping calculation, using integer arithmetic. `float64` must not appear anywhere in a money path — this is enforced by review and by a test that asserts totals are exact.

Order line items snapshot the product name, SKU, kind, and unit price at purchase time. Changing a product's price must never change a historical order.

### 6.3 Tables

| Table | Key columns | Notes |
| --- | --- | --- |
| `tenants` | `id`, `name`, `slug` | One row in MVP; `slug` reserved for future subdomains |
| `admin_users` | `tenant_id`, `email`, `password_hash`, `password_algo`, `password_params`, `last_login_at` | `unique(tenant_id, email)` |
| `sessions` | `id`, `admin_user_id`, `token_hash`, `expires_at`, `ip`, `user_agent` | Only the hash of the token is stored |
| `products` | `tenant_id`, `sku`, `slug`, `name`, `description`, `kind`, `price_cents`, `currency`, `status` | `kind in ('physical','digital')`; `unique(tenant_id, slug)`, `unique(tenant_id, sku)` |
| `product_images` | `product_id`, `storage_key`, `alt`, `position` | |
| `inventory` | `product_id`, `on_hand`, `reserved` | Physical products only; see §7.5 |
| `stock_movements` | `product_id`, `delta`, `reason`, `order_id` | Append-only audit trail |
| `digital_assets` | `product_id`, `asset_kind`, `storage_key`, `license_key` | `asset_kind in ('file','license_key')` |
| `carts` | `id`, `tenant_id`, `token_hash`, `expires_at` | Guest carts keyed by cookie token |
| `cart_items` | `cart_id`, `product_id`, `quantity`, `unit_price_cents` | `unique(cart_id, product_id)` |
| `orders` | `tenant_id`, `order_number`, `email`, `status`, `subtotal_cents`, `shipping_cents`, `tax_cents`, `total_cents`, `currency`, shipping address fields, `placed_at`, `paid_at`, `shipped_at`, `completed_at` | `unique(tenant_id, order_number)` |
| `order_items` | `order_id`, `product_id`, `name_snapshot`, `sku_snapshot`, `kind`, `unit_price_cents`, `quantity`, `line_total_cents` | |
| `payments` | `tenant_id`, `order_id`, `provider`, `provider_txn_id`, `amount_cents`, `status`, `raw_response` | `unique(provider, provider_txn_id)` |
| `payment_events` | `provider`, `provider_event_id`, `payload`, `received_at`, `processed_at`, `result` | `unique(provider, provider_event_id)` — the idempotency guard |
| `download_grants` | `order_item_id`, `token_hash`, `max_downloads`, `download_count`, `expires_at`, `revoked_at` | |
| `download_events` | `grant_id`, `ip`, `user_agent`, `downloaded_at` | Abuse detection |
| `jobs` | `kind`, `payload`, `run_after`, `attempts`, `max_attempts`, `status`, `locked_at`, `last_error` | Index on `(status, run_after)` |

An ER diagram and the authoritative column definitions live in the migration files; this table is the map, not the source of truth.

### 6.4 Order state machine

```
pending_payment ──pay──► paid ──►  processing ──ship──► shipped ──────► completed
       │                  │                    └─deliver──► delivered ──► completed
       ├─expire──► expired│
       └─cancel──► cancelled
                          ├─refund──► refunded
                          └─fail────► payment_failed
```

- Digital-only orders skip `shipped` and use `delivered`.
- Mixed carts (physical + digital) follow the physical path; digital items are delivered immediately at `paid`.
- Transitions are validated in one function; an invalid transition is an error, not a silent no-op.
- Every transition writes an entry to an order history/audit table so the admin can see who changed what and when.

---

## 7. Security design

### 7.1 Payment data

The server never receives, stores, logs, or proxies card numbers, CVVs, or expiry dates. Checkout redirects to the provider's hosted payment page; we only handle the return redirect and the server-to-server webhook. This keeps the system out of PCI-DSS scope.

### 7.2 Authentication and sessions

- Admin passwords are hashed with `crypto/pbkdf2` (SHA-256, 32-byte random salt, iteration count tuned so hashing takes ~100ms on the deploy target). The algorithm, iteration count, and salt are stored per row so the cost can be raised and hashes upgraded on next login.
- Password comparison uses `crypto/subtle.ConstantTimeCompare`.
- Sessions are server-side rows; the cookie carries a random 32-byte token, HMAC-signed. Only `sha256(token)` is stored in the database, so a database leak does not yield usable sessions.
- Cookie flags: `HttpOnly`, `Secure` (outside development), `SameSite=Lax`, `Path=/`.
- Session rotation on login; explicit invalidation on logout; absolute and idle expiry.
- Login is rate limited per IP and per account, with a constant-time-ish failure path so valid emails cannot be enumerated.

JWT is explicitly rejected: for a server-rendered app with a session cookie, JWT adds revocation problems and gains nothing.

### 7.3 Webhook handling

Payment webhooks are hostile input. The pipeline is:

1. Read the raw body (bounded by `http.MaxBytesReader`) before any parsing.
2. Verify the provider signature/checksum over the raw bytes using `crypto/hmac` + `subtle.ConstantTimeCompare`.
3. `INSERT` into `payment_events` keyed on `unique(provider, provider_event_id)`. A unique-violation means this is a replay: acknowledge with 200 and stop.
4. Inside a transaction: re-read the order `FOR UPDATE`, validate the state transition and that the amount matches `orders.total_cents` exactly, apply the transition, enqueue delivery/notification jobs.
5. Respond with the provider's expected acknowledgement string.

Never trust the amount, order status, or currency from the callback body without comparing against our own record. Late, duplicated, and out-of-order deliveries are all expected and must be safe.

### 7.4 Digital download grants

- The download token is 32 random bytes from `crypto/rand`, delivered once by email; only its SHA-256 hash is stored.
- Each request re-validates: grant not revoked, `now < expires_at`, `download_count < max_downloads`, and the owning order is in a delivered/completed state.
- The counter is incremented with a conditional `UPDATE ... WHERE download_count < max_downloads RETURNING`, so concurrent requests cannot exceed the limit.
- Files are streamed via `io.Copy` from the `Storage` interface; the storage key is never exposed to the client.

### 7.5 Stock and oversell prevention

Stock is decremented at the database, never in Go:

```sql
UPDATE inventory
   SET on_hand = on_hand - $2
 WHERE product_id = $1 AND on_hand >= $2
RETURNING on_hand;
```

Zero rows affected means insufficient stock, which aborts the transaction. Reservation happens when an order is created (`pending_payment`), is released by a scheduled job when the order expires, and is converted to a permanent decrement on payment. Every change writes a `stock_movements` row.

### 7.6 CSRF

Every state-changing form (login, add to cart, checkout, all admin mutations) carries a per-session CSRF token rendered into a hidden field and verified with `subtle.ConstantTimeCompare`. Webhook endpoints are exempt and are instead protected by signature verification (§7.3). `SameSite=Lax` is defence in depth, not the primary control.

### 7.7 Other controls

- Rate limiting: a hand-written token-bucket keyed by IP, applied to login, order lookup, and webhook endpoints.
- Request body size limits and read/write/idle timeouts on `http.Server` (no default-zero timeouts).
- Security headers middleware: `Content-Security-Policy`, `X-Content-Type-Options`, `Referrer-Policy`, `X-Frame-Options`.
- Uploads: validate content type by sniffing bytes, cap size, and store under a generated key — never the client-supplied filename.
- Structured logs must never contain passwords, session tokens, download tokens, or full payment payloads with personal data.

---

## 8. Operations

| Concern | Approach |
| --- | --- |
| **Graceful shutdown** | SIGINT/SIGTERM cancels the root context; `http.Server.Shutdown` drains in-flight requests; the worker pool finishes or requeues claimed jobs; the process exits non-zero only on failure |
| **Health checks** | `GET /healthz` (process alive) and `GET /readyz` (database reachable, migrations current) |
| **Logging** | `log/slog` JSON in production, text in development; every request logs method, path, status, duration, and request ID |
| **Backups** | Nightly `pg_dump` to object storage with a documented, actually-tested restore procedure. A backup that has never been restored does not count as a backup |
| **Migrations in deploy** | `cmd/migrate up` runs as a release step before the new binary starts serving |
| **Error visibility** | Failed jobs and unprocessed `payment_events` are surfaced in the admin dashboard, not only in logs |

---

## 9. Testing strategy

| Level | Tooling | What it covers |
| --- | --- | --- |
| Unit | `testing`, table-driven tests | Money arithmetic, order state machine, validation, template helpers, token generation |
| HTTP | `net/http/httptest` | Middleware chain, routing, auth, CSRF, status/redirect behaviour |
| Integration | Real PostgreSQL in Docker, migrations applied per run | Stores, transactions, oversell under concurrency, webhook idempotency under replay |
| Concurrency | `go test -race`, `testing/synctest` where time is involved | Worker pool, stock decrement races, rate limiter |
| End-to-end | Scripted happy paths against a running binary | Physical purchase, digital purchase, refund |

Non-negotiable tests before launch: an oversell test that fires N concurrent checkouts against stock of 1, and a webhook test that delivers the same event five times and asserts exactly one state transition.

CI runs `gofmt -l`, `go vet ./...`, and `go test -race ./...` on every push.

---

## 10. Milestones (8–10 weeks, part-time)

Re-sequenced for the standard-library stack: more foundation work up front (router, middleware, migrations, sessions are hand-written), and no separate frontend project at the end.

| Week | Task | Deliverable / definition of done |
| --- | --- | --- |
| 1 | Project skeleton: config, `slog`, `database/sql` + pgx, migration runner, `http.Server` with timeouts and graceful shutdown, middleware chain, `/healthz` | `go run ./cmd/gocart` serves a page; `go run ./cmd/migrate up` applies migrations; `go test -race ./...` passes in CI |
| 2 | Schema for all tables; auth: admin user, PBKDF2 hashing, session cookies, CSRF, login rate limit | Admin can log in and out of an empty back office; session and CSRF tests pass |
| 3 | Catalog: product CRUD, image upload, `Storage` interface, admin screens | A physical and a digital product can be created and edited |
| 4 | Storefront: product list and detail templates, SEO metadata, JSON-LD, static asset serving | Products are publicly browsable and pass a Lighthouse SEO check |
| 5 | Cart and checkout: cart cookie, cart mutations, shipping form, order creation with stock reservation | An order reaches `pending_payment` with stock correctly reserved; oversell test passes |
| 6 | Payments: provider adapter, hosted-page redirect, webhook verification and idempotency, order state machine | A full sandbox payment moves an order to `paid`; replay test passes |
| 7 | Jobs and notifications: job table, worker pool, SMTP mailer, order and payment emails | Emails are sent from jobs with retry; failed jobs are visible in admin |
| 8 | Digital delivery: assets, download grants, authenticated streaming, license keys | Buying a digital product yields a working, expiring, count-limited download |
| 9 | Admin order management, sales figures, security headers, backup + restore drill | Restore from backup verified on a scratch database |
| 10 | End-to-end testing, bug fixes, deploy, launch the two real products | Live site processing real orders |

Each week ends with the code formatted, vetted, tested, and committed. A milestone is not done because the code exists; it is done when its tests pass.

---

## 11. Open questions and risks

| Risk / question | Detail | Status |
| --- | --- | --- |
| Payment provider | ECPay vs NewebPay — compare fees, sandbox quality, webhook/checksum documentation | Open — decide before week 6 |
| Deployment platform | Railway vs Fly.io — price and latency from Taiwan | Open — decide before week 10 |
| Domain and brand name | Confirm final repo/product name (currently `gocart`) | Open |
| E-invoice (電子發票) | Taiwan online sales require e-invoice issuance; ECPay offers it built in — this may decide the provider choice | Open — investigate alongside provider choice |
| Personal data handling | Taiwan PDPA: retention period for shipping addresses and emails, deletion on request | Open — define before launch |
| PBKDF2 vs bcrypt/argon2 | PBKDF2 is stdlib and adequate with a tuned iteration count; bcrypt/argon2 would add a Tier 1 dependency | Decided: stdlib PBKDF2 for MVP, revisit if hashing cost becomes an issue |
| Approved third-party dependency | `github.com/jackc/pgx/v5` — the stdlib has no PostgreSQL driver, and writing the wire protocol is out of scope | Decided |

---

## 12. Success metrics

### MVP

- Both products complete the full purchase flow in production
- Zero critical security incidents (data leak, payment mis-accounting, oversell, duplicate charge)
- Page load meets the performance requirement in §4
- Backup restore has been performed successfully at least once

### SaaS phase (future)

To be defined after the MVP proves stable — merchant sign-ups, monthly active stores, platform GMV.

---

## 13. Post-MVP roadmap (SaaS)

- [ ] Merchant self-service sign-up and store creation (activate the `tenants` table fully)
- [ ] Multi-merchant role and permission model
- [ ] Subdomain / custom domain support (`merchant.gocart.com`)
- [ ] Enable PostgreSQL Row-Level Security for database-level tenant isolation
- [ ] Subscription billing for merchants
- [ ] Multiple payment providers
- [ ] Multi-currency and multi-language
- [ ] Public API and outbound webhooks for third-party integration

---

## Appendix A — Technical decision record

- **Go over PHP/Rust/Bun** — the concurrency model, safety, and development speed hit the right balance for a solo operator running production.
- **No web framework (reverses the v1.0 choice of Gin)** — the learning goal outranks the delivery-speed goal, and `net/http` with Go 1.22+ routing patterns already covers what Gin was wanted for. A framework would hide routing, middleware composition, and the request lifecycle — exactly the mechanics this project exists to learn. `net/http` also means zero framework upgrade risk and full compatibility with every Go HTTP tool.
- **No ORM (reverses the v1.0 choice of GORM)** — hand-written SQL keeps query cost visible, makes `FOR UPDATE`, `SKIP LOCKED`, and conditional updates natural instead of awkward, and teaches `database/sql` connection pooling and `context` propagation.
- **Server-rendered `html/template` over SvelteKit (reverses the v1.0 choice)** — SSR is required for SEO anyway; a JS framework would add a second toolchain and deploy target, split the session story across origins, and reduce the Go surface area of the project. Contextual auto-escaping is a security win. HTMX remains an easy, reversible upgrade if cart interactivity demands it.
- **PostgreSQL job table over Redis + asynq** — removes an entire piece of infrastructure, gains transactional job enqueueing (an order and its email cannot diverge), and makes the worker pool something we write and understand.
- **Session cookies over JWT** — revocation is trivial, tokens are opaque, and there is no cross-origin requirement that would justify JWT's trade-offs.
- **`pgx/v5` as the single third-party dependency** — the standard library has no database driver; implementing the PostgreSQL wire protocol is out of scope. Used through the `database/sql` interface so the driver stays replaceable.

## Appendix B — Commands

```bash
# Prerequisites: Go 1.25+, Docker
go version

# Start a local PostgreSQL instance
docker run --name gocart-db -e POSTGRES_PASSWORD=dev -e POSTGRES_USER=gocart \
  -e POSTGRES_DB=gocart -p 5432:5432 -d postgres:16

# Configure the environment
cp .env.example .env

# Apply / roll back migrations
go run ./cmd/migrate up
go run ./cmd/migrate down 1
go run ./cmd/migrate status

# Run the server
go run ./cmd/gocart

# Tests
go test ./...
go test -race ./...
go test -race -run TestOversell ./internal/inventory

# Quality gates (must be clean before every commit)
gofmt -l .
go vet ./...

# Build a production binary
CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o bin/gocart ./cmd/gocart
```
