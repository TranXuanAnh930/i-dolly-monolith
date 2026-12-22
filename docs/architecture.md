# Architecture and data flow

[← Back to README](../README.md)

## System

```
                      Cloudflare DNS (i-dolly-app.site)
                 ┌────────────────┴────────────────┐
                 ▼                                 ▼
   i-dolly-app.site (Vercel)          api.i-dolly-app.site (Render)
 ┌──────────────────────────┐        ┌───────────────────────────┐
 │ Frontend                 │  HTTPS │ Backend API               │
 │ Vue 3 + Vite + Pinia     │ ─────▶ │ FastAPI (Python 3.12)     │
 │ (i-dolly-frontend)       │  JSON  │ (i-dolly-backend)         │
 └──────────────────────────┘        └──────┬──────────┬─────────┘
                                            │          │
                                            ▼          ▼
                                ┌──────────────┐  ┌─────────────────────┐
                                │ PostgreSQL   │  │ Redis               │
                                │ (Supabase)   │  │ cache · rate limits │
                                │ OLTP tables  │  │ Celery broker       │
                                │ + analytics  │  └──────────┬──────────┘
                                │   schema     │             ▼
                                └──────▲───────┘  ┌──────────────────────────┐
                                       │          │ Celery worker (1 inst.)  │
                                       └──────────│ lottery draw · email     │
                                                  │ Beat: expiry sweep 5 min │
                                                  │ · analytics ETL 60 s     │
                                                  │ · audit prune daily      │
                                                  └──────────────────────────┘

  External: PayPal (sandbox checkout + webhooks) · Resend (email from mail.i-dolly-app.site)
            · S3-compatible storage (idol/product images)
            · Anthropic Claude API (FAQ answers on the contact page)
```

The frontend and backend are separate deployments that only talk over HTTP. The API lives on a
subdomain of the frontend's domain, so the refresh-token cookie is first-party rather than a
third-party cookie that Safari and Firefox would block.

## Inside the backend

Every feature follows the same three layers, inside a domain package (`identity/`, `talent/`,
`events/`, `marketplace/`, plus `shared/`):

| Layer | Location | Responsibility |
|---|---|---|
| Router | `app/router/<domain>/` | Declares the route, its dependencies (DB session, current user, rate limit) and response model; calls one service method; maps a `ServiceError` to its HTTP status |
| Service | `app/services/<domain>/` | Business rules, company scoping, row locks, transactions; raises `NotFoundError` / `ForbiddenError` / `BadRequestError` |
| Model / schema | `app/db/models/`, `app/schema/` | SQLAlchemy tables; Pydantic request and response models (responses are always separate classes from the ORM models) |

Cross-cutting pieces:

- **Route handlers are plain `def`.** SQLAlchemy, bcrypt, PayPal, boto3 and Claude API calls are
  all synchronous, so FastAPI runs each handler in its threadpool instead of on the event loop. The one
  genuinely async step, reading the raw PayPal webhook body, is an async dependency.
- **Two error channels, one router pattern.** Service rule violations raise `ServiceError`
  subclasses. Database-trigger rejections are translated into `TriggerViolationError` subclasses by
  `commit_or_raise()` / `flush_or_raise()`. Both carry their own HTTP status code.
- **Cache split in two.** `app/cache/invalidation.py` holds the cache keys and `delete_cached_*`
  methods and depends only on Redis, so services can invalidate inside their own flows.
  `CacheService` (the read-through `get_cached_*` methods, which call services) inherits it and is
  only used by routers. That keeps imports one-directional.
- **Background work goes through Celery:** the lottery draw and every transactional email, plus
  three scheduled jobs run by Celery Beat embedded in the one worker. Each job is safe to run twice
  (row locks, `SKIP LOCKED`, only acting on rows still in the state it looks for).
- **Admission control:** a middleware keeps in-flight requests below the worker-thread count, so a
  spike queues instead of deadlocking threads against the connection pool (bug #38). Past 10 s in
  the queue a request gets 503 `server_busy`; the health check is exempt.
- **One authorization module (`app/authz`):** every staff route declares a permission; the role →
  permission matrix and the company check live in one place, and a contract test fails if a route
  that needs a user declares none.
- **Analytics outbox:** services add a `domain_events` row in the same transaction as a sale or a
  lottery event; nothing reads OLTP tables for reports.

## Data flow

**A cached, rate-limited read** (e.g. `GET /products/store-page`):

```
Frontend → FastAPI router
             │
             ├─ rate_limit() dependency: Redis INCR on a route+identity key (expiry set when the
             │  key is created), 429 past the limit, fails OPEN if Redis itself errors
             │
             ├─ cache hit  → msgpack-decode the cached payload, return it — no DB query at all
             │
             └─ cache miss → service builds the response, validates it against the real
                response schema, msgpack-encodes + SETEX with a 5-minute TTL, returns it
```

Writes invalidate the affected keys right after they commit, so the TTL is a backstop, not the
freshness mechanism.

**Direct-sale ticket checkout with the mock gateway** (`POST /tickets/checkout`, 3 requests per
60 s per user):

1. Reject non-fans, a reused idempotency key, a tier that isn't in an open sale window, a sold-out
   tier, a fan who already holds a live ticket for the concert, and a fan with an unresolved
   lottery entry for it.
2. Lock the `ticket_types` row (`SELECT … FOR UPDATE`), check the amount (price + 10 % tax), and
   create the ticket and payment.
3. On a successful payment, increment `sold_quantity` and add a `ticket_confirmation`
   notification — all in one commit.
4. After the commit: invalidate the cached concert detail and queue the confirmation email.

**Ticket checkout with PayPal** — the flow that exercises locking, webhooks and cache invalidation
together:

1. `POST /tickets/checkout` creates a `pending_payment` ticket and a `pending` payment, asks PayPal
   to create an order, and commits. No seat is counted yet.
2. The frontend redirects the fan to PayPal's approval page; PayPal sends them back to
   `https://i-dolly-app.site/payment/paypal/return`.
3. The frontend calls `POST /payment/paypal/capture/{pg_order_id}`. PayPal may also call
   `POST /payment/paypal/webhook` (signature-verified) for the same payment. Both go through
   `finalize_paypal_payment()`.
4. That function locks the payment, ticket and ticket-type rows and returns early unless the
   payment is still `pending` — that check is the idempotency guard. It re-checks remaining stock,
   captures the payment with PayPal, then marks the payment `success` (storing PayPal's capture id,
   which refunds are issued against), the ticket `paid`, and increments `sold_quantity`, in one
   commit. A second caller finds a non-pending payment and does nothing.

The capture is judged by the *capture's* status, not the order's: `DECLINED` fails the payment,
`PENDING` keeps it pending, and if the seat or stock is gone by capture time the payment fails
before anything is captured. A fan who backs out on PayPal, or checks out again, has the abandoned
checkout cancelled, so it no longer blocks them.

Known gap: the PayPal capture call runs while the row locks are held, and a capture that succeeded
at PayPal but failed to commit here isn't reconciled (backend `docs/bugs.md` #8, #30).

**Lottery draw** (`PUT /concerts/lottery-draw/{id}`): the router checks the manager's company,
notifies the company's managers that a draw started, and enqueues
`app.tasks.lottery.draw_lottery`. The worker locks the concert's ticket types, open campaigns and
pending entries; runs the rank cascade (see [Business logic](business-logic.md#lottery)); creates a
`pending_payment` ticket with a payment deadline for each winner; marks every other entry `lost`
and the campaigns `drawn`; commits once; then notifies the managers that it completed or failed.
Full sequence diagram:
[`database-design.md` §5.2](https://github.com/TranXuanAnh930/i-dolly-backend/blob/main/docs/database-design.md).

**Analytics pipeline** (outbox → ETL → facts):

```
Checkout / draw (one transaction)
  ├─ business writes (ticket paid, order confirmed, entry created or decided)
  └─ INSERT domain_events (type, payload with what the facts need)        ← commits together
                │
Worker, every 60 s (Celery Beat)
  BEGIN
    SELECT … FROM domain_events WHERE processed_at IS NULL
      ORDER BY id LIMIT 500 FOR UPDATE SKIP LOCKED
    for each event: INSERT … ON CONFLICT DO UPDATE SET col = col + EXCLUDED.col   (analytics.fact_*)
    UPDATE domain_events SET processed_at = now()
  COMMIT                                                                    ← exactly once
                │
GET /analytics/concerts/{id}  → reads only analytics.fact_*  (company-scoped)
```

Facts are keyed by Japan day and lag purchases by up to one ETL interval. Why it's built this way:
[Engineering decisions](engineering-decisions.md#analytics).

