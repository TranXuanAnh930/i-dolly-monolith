# Engineering decisions

[← Back to README](../README.md)

The backend README covers *what's* built; these are the *why* behind the choices a reviewer
skimming the code might otherwise read as either over- or under-engineered. Each one says what the
problem was, what was decided, what it costs, and what proves it works. Numbers are from the
test suites and the load-test tool as of release 1.7.0; the load tests were last run
for 1.6.0.

**Data correctness under concurrency**
- [One row-locking pattern for money and seats](#concurrency)
- [Business rules enforced twice: service first, trigger as backstop](#rules-enforced-twice)
- [Scheduled jobs that are safe to run twice](#scheduled-jobs)

**Reliability under load**
- [Synchronous handlers, and the deadlock they caused under load](#sync-handlers)
- [Degrade, don't fail, when Redis is down](#redis-outage)
- [Rate limiting](#rate-limiting)

**Security and access**
- [Authorization: permissions in code, roles in two columns](#authorization)
- [Sessions and tokens](#sessions)

**Payments**
- [Webhooks: idempotency from the domain, not an event ledger](#webhooks)
- [Judge a PayPal capture by the capture, not the order](#paypal-capture)
- [Money is whole yen, not `float` or `Decimal`](#integer-yen)

**Data pipeline**
- [Analytics: a transactional outbox and an exactly-once ETL](#analytics)

**Reads, history and the rest**
- [Caching](#caching)
- [Soft deletes and `RESTRICT` where history points at a row](#soft-deletes)
- [Lottery notifications](#lottery-notifications)
- [Contact form and AI answers](#contact-form)

**How the decisions are checked**
- [The frontend's API types come from the backend's schema](#api-types)
- [Tests that must fail on the old code](#testing)

---

<a id="concurrency"></a>
## One row-locking pattern for money and seats

Checkout (`order_service.checkout`), ticket purchase (`ticket_service.checkout_ticket`), and the
lottery draw (`lottery_draw_service.draw_lottery`) all follow the same shape: take a
`with_for_update()` lock on every row the operation will read-then-write, check the business rule
*while holding the lock*, do the writes, commit exactly once at the end — never commit partway
through, and never check a condition before the lock that could still change before the write
lands. The checkout path locks every affected `Product` row in a fixed order (by primary key)
specifically so two concurrent checkouts touching an overlapping cart can't deadlock each other by
acquiring the same two rows in opposite order. Every payment path locks in the same order too:
payment → ticket or order → ticket type or products.

Operations that only need the lottery campaigns to *stay put* take a weaker lock. Applying to a
lottery and changing a tier ranking load the campaign rows `FOR SHARE`: many fans can apply at once
without blocking each other, but the draw's `FOR UPDATE` has to wait for them, and an apply that
arrives mid-draw waits for the draw, then sees the campaign as `drawn` and is rejected.

**Evidence:** integration tests race each of these against a real Postgres and fail if the lock is
removed. Under load, 200 fans buying 25 seats at the same instant gives exactly 25 purchases and
175 `sold_out`, with the database consistent (`benchmark/`).

One detail that bit once: when a row has already been loaded into the SQLAlchemy session before
it's locked, the locking query must use `populate_existing()`, or the session hands back the stale,
unlocked copy and the check runs against old data.

<a id="rules-enforced-twice"></a>
## Business rules enforced twice: service first, trigger as backstop

Every rule that protects money or a scarce seat (fan-only purchases, one ticket per concert, ticket
capacity, the resale cap, lottery entry rules) is checked in the service, where it can return a
clear message, and again by a Postgres trigger, so it holds against a bug in a new code path or a
direct database write. The backend translates each trigger's `RAISE EXCEPTION` text into a typed
exception with its own HTTP status, so a trigger rejection reaches the client as a clean 400/403
rather than a 500. Single-row invariants use `CHECK` constraints instead (a company role only on a
manager, a company and a role together), the cheapest guard there is. The full list is in
[Business logic](business-logic.md#rules-and-where-theyre-enforced).

**Trade-off:** the rule lives in two places and can drift. Each pair has a test on each side, and
when the resale-cap rule changed (cancelled orders stopped counting), the trigger and the service
changed in the same migration and PR.

<a id="scheduled-jobs"></a>
## Scheduled jobs that are safe to run twice

An unpaid lottery win used to keep its seat until the fan came back. Now a sweep expires overdue
wins every 5 minutes; an analytics ETL runs every minute; old audit events are pruned daily.

- **Where they run: Celery Beat embedded in the one worker** (`celery worker --beat`). The worker
  already existed (email, the draw), so this costs nothing extra on Render (about $7/month for the
  worker, unchanged). The alternative, running jobs inside the free web service, would save that
  $7 but stop every job while the free instance sleeps. Measured: the worker with Beat uses about
  164 MB of its 512 MB.
- **Safe to run twice, by construction.** One worker means one scheduler, but a deploy briefly
  overlaps two. So every job only acts on rows still in the state it's looking for, under a row
  lock, with `SKIP LOCKED`: a duplicate run finds nothing left to do.
- **The sweep locks in the payment path's order** (payment → ticket → ticket type) so it can't
  deadlock with a PayPal capture, skips a ticket whose payment a capture is holding (`SKIP LOCKED`),
  and re-checks the ticket after locking it, because the candidate query ran without locks. One
  function, `expire_win`, is the only place a win is expired; the sweep and both lazy paths call
  it, so the seat is released exactly once whichever runs first.

**Evidence:** tests remove the re-check, `SKIP LOCKED` and the payment fix one at a time, and each
removal fails a test; a race of sweeps and late payments releases the seat once.

<a id="sync-handlers"></a>
## Synchronous handlers, and the deadlock they caused under load

Every route handler is a plain `def`, not `async def`. The stack below them — SQLAlchemy sessions,
bcrypt, the PayPal HTTP client, boto3, the Claude API client — is synchronous, and FastAPI runs
`def` handlers in a threadpool, so a slow query or PayPal call occupies one worker thread instead of
stalling the event loop (in a small benchmark, five concurrent one-second blocking requests took
5 s under `async def` versus 1 s under `def`).

**What load testing found (bug #38).** Each sync dependency (session, auth, rate limiter) and the
handler run as separate hops on the 40-thread pool, and the request's database session keeps its
pooled connection across those hops. Once threads + pool connections (40 + 10) requests were in
flight, every thread waited for a connection held by a request that was waiting for a thread.
Nothing moved until the pool timed out: 100 simultaneous buyers gave 80 × 500 after 10 or 20 s, and
the whole API froze meanwhile. `pg_stat_activity` showed every connection `idle in transaction`
right after the auth query.

**Decision: admission control, not a bigger pool.** A pool of 50 only moved the threshold (40 of
100 still failed). An ASGI middleware now keeps in-flight requests below the thread count (32 <
40). With fewer requests than threads, a request holding a connection always finds a free thread,
so the deadlock can't form. The rest wait on a semaphore, holding no thread and no connection, and
after 10 s get a fast 503 `server_busy`. The health check is exempt, so the platform never restarts
a busy-but-healthy instance. `uvicorn --limit-concurrency` was rejected: it counts connections, so
idle keep-alive connections from Render's proxy would be refused too.

**Evidence:** 100 / 200 / 400 simultaneous buyers now all succeed (p99 0.67 / 1.13 / 1.90 s), 0
pool timeouts; switching the cap off brings back exactly the old failure. Cached reads are
unchanged (about 650 req/s, p99 about 300 ms). The deeper fix, ending the auth transaction before
the handler runs, wasn't needed at these numbers.

<a id="redis-outage"></a>
## Degrade, don't fail, when Redis is down

Redis holds the cache, the rate-limit counters and the Celery queue, so its outage used to take
the site down. Now each use decides what an outage means for it: a cached page is built from
Postgres instead; a write that committed reports success even if its cache invalidation failed;
the rate limiter fails open (availability matters more than the limiter during an outage);
transactional emails are best-effort and logged when the broker is unreachable; triggering the
lottery draw answers 503, since a draw that silently never runs is worse than a clear error. Redis
calls time out after 1 s with one retry instead of redis-py's three with backoff, and the email and
draw dispatch don't wait on the result backend, so a down broker fails in seconds, not minutes.
Plan: [`docs/plans/redis-outage.md`](https://github.com/TranXuanAnh930/i-dolly-backend/blob/main/docs/plans/redis-outage.md).

<a id="rate-limiting"></a>
## Rate limiting

A fixed window in Redis, keyed by the route template plus the user id or the client IP. The counter
is created with its expiry and incremented in one `MULTI` transaction, so it can't exist without a
TTL. Limits are tiered by what a route protects (auth, checkout, staff CRUD, public reads), not set
per route by feel. On top of the IP limits, two per-account limits stop an attacker with many IPs:
5 failed logins per 15 minutes and 3 password-reset requests per hour per email, counted the same
for unknown addresses so the 429 doesn't reveal which accounts exist.

**The client IP is read from the right.** Behind Render's proxies, the connecting IP is the proxy,
and `X-Forwarded-For`'s leftmost entry is written by the client, so trusting it (uvicorn's
`ProxyHeadersMiddleware` with `trusted_hosts="*"`) let anyone mint a fresh bucket per request. The
limiter now reads the entry `TRUSTED_PROXY_HOPS` from the right, the one Render's own proxies
appended; the hop count (3) was measured on the live service, not assumed.

**Evidence:** the load tool lets exactly the budget (30) through from one client and 429s the other
11,984 in a 5-second run, at about 2 ms per rejection. Plan:
[`docs/plans/rate-limit-client-ip.md`](https://github.com/TranXuanAnh930/i-dolly-backend/blob/main/docs/plans/rate-limit-client-ip.md).

<a id="authorization"></a>
## Authorization: permissions in code, roles in two columns

Auditing the original `admin` / `manager` / `fan` model found real holes, among them a manager whose
company was deleted seeing every company's orders, because `None` meant "no company" in one place
and "all companies" in another. The redesign (1.6.0):

- **Two axes.** The account type (`fan` / `manager` / `admin`) still decides who may buy. A
  manager also has a company role: `owner`, `editor` or `viewer`. A viewer reads the console and
  sales numbers but never a buyer's data, and changes nothing.
- **Two columns, not a memberships table.** One company per user makes a join table pure overhead
  on the auth path, which is exactly where the pool ran out under load (#38). `users.company_role`
  sits next to `users.company_id`, and two `CHECK` constraints make the invalid combinations
  unrepresentable. If several companies per user are ever needed, the path is a table backfilled
  from these two columns.
- **Permissions defined in code, one module.** Routes declare the permission they need
  (`product.manage`, `buyer.read`, `lottery.draw`, …); the role → permission matrix and the
  company check live in `app/authz`, replacing a dozen copy-pasted scope checks. `/profile/me`
  returns the caller's permissions, so the frontend shows pages and buttons from them instead of
  role strings, and a 403 names the missing permission.
- **Deny by default, enforced by a test.** A contract test fails when a route that needs a logged-in
  user declares no permission, so a new route can't silently ship open.
- **People join by invitation.** Owners invite by email with a role (7-day single-use links, only a
  hash stored). A company keeps an owner while it has members (409 `last_owner`). Access and money
  changes write an audit event in the same transaction, kept 90 days.
- **The migration changes nobody's access.** Every existing manager became an `editor`, the same
  rights as before; naming owners is a manual step after the deploy.

Plan and the full matrix: [`docs/plans/rbac-redesign.md`](https://github.com/TranXuanAnh930/i-dolly-backend/blob/main/docs/plans/rbac-redesign.md).

<a id="sessions"></a>
## Sessions and tokens

- **Refresh tokens are stored as SHA-256, not bcrypt.** A refresh token is a random UUID4 (122 bits),
  so it can't be guessed the way a password can; a fast deterministic hash is enough, and it keeps
  the lookup an indexed equality. A copy of the table no longer logs anyone in. The migration hashed
  existing rows in SQL with the same digest, so **nobody was logged out by the change**; its
  downgrade deletes the rows, since raw tokens can't be recovered.
- **Changing the password ends other sessions**, and the caller gets a fresh pair so they stay in.
- **Reset links work once.** A link carries a fingerprint of the password hash it was issued for, so
  it stops working as soon as the password changes — no server-side token table needed.
- **The API lives on a subdomain of the site**, so the refresh cookie is first-party and isn't
  blocked by Safari and Firefox.

<a id="webhooks"></a>
## Webhooks: idempotency from the domain, not an event ledger

The original plan was a `processed_webhook_events` table keyed on PayPal's event id. It turned out
unnecessary: `finalize_paypal_payment` only ever does real work when `payment.status == pending`,
and a payment's status only ever leaves `pending` once — so whether PayPal's webhook fires before,
after, or instead of the frontend's own capture call, or fires the same event twice, the second
caller always finds a non-pending payment and no-ops. Authenticity is checked by posting the event
back to PayPal's verify-webhook-signature API rather than re-implementing its certificate checks.
Events that don't refer to an order are acknowledged with a 200 so PayPal doesn't retry them for
days.

**Still open (#8, #30):** the PayPal calls run while row locks are held, and a capture that
succeeded at PayPal but failed to commit here isn't reconciled. It needs a design (recovery,
reconciliation, applying webhook events instead of re-capturing), so it's tracked rather than
patched.

<a id="paypal-capture"></a>
## Judge a PayPal capture by the capture, not the order

A capture response's top-level `status: COMPLETED` is the *order's* status; the money moved only if
the capture itself is `COMPLETED`. A completed order can carry a `PENDING` capture (held for review)
or a `DECLINED` one, and both used to be confirmed as paid. Now: `COMPLETED` is paid, `DECLINED`
fails the payment, and `PENDING` keeps everything pending — the fan sees "being processed", never
"failed", because the money may still move. Captures ask PayPal for the full response
(`Prefer: return=representation`); the minimal default has no capture at all, so neither its status
nor the capture id needed for refunds could be read.

Two related rules: if the goods are gone by capture time (tier sold out, product short or taken off
sale), the payment fails *before* anything is captured, so no money moves; and a PayPal outage at
checkout answers 502 `payment_gateway_unavailable` with nothing created, instead of a bare 500.

<a id="integer-yen"></a>
## Money is whole yen, not `float` or `Decimal`

Prices were `float`. Rounding hid it, until an order page showed ¥34 for a line that was charged ¥33
(#44): checkout taxes the line (2 × ¥15 = ¥30 → ¥33), while the page multiplied the taxed unit price
(¥17 × 2). Yen has no smaller unit, so the exact type is an integer: every amount is `INTEGER` or
`BIGINT` in Postgres, an `int` in Python and a whole number in JSON, and a price of ¥1,000.5 is a 422.
`Decimal` would also be exact, but it allows fractions that don't exist here and turns into a string
or a float in JSON.

- **Tax is integer arithmetic**, `(amount * 110 + 50) // 100`, the same on both sides.
- **Each order line stores what was charged** (`line_total`), so no page works it out again.
- **The migration shouldn't change a price silently:** a read-only query, run before deploying, counts
  any value that isn't already whole yen. Existing orders are backfilled so their lines add up to
  their totals.

**Trade-off:** a currency with cents would need another change (storing the smaller unit).

**Evidence:** the new formula gives the same yen as the old one for every price up to ¥200,000; a
migration test covers the rounding, the backfill and the downgrade.

<a id="analytics"></a>
## Analytics: a transactional outbox and an exactly-once ETL

Reports (sales per concert and day, the lottery funnel, fan activity) shouldn't run heavy
aggregations on the tables that take purchases.

- **A transactional outbox.** Each business event (a ticket or order paid, a lottery entry made or
  decided) adds a `domain_events` row in the *same transaction* as the change: it commits with it
  or not at all. No polling `updated_at`, which misses deletes and clock skew. The payload carries
  what the facts need, so the ETL never reads OLTP rows that may have changed since.
- **An exactly-once ETL.** A worker job claims a batch of unprocessed events (`FOR UPDATE SKIP
  LOCKED`), applies each one as an `INSERT … ON CONFLICT DO UPDATE` that adds to the fact row, and
  marks the batch processed in the same transaction. A crash halfway rolls back both; concurrent
  runs take different batches. A `rebuild` truncates the facts and replays the whole outbox.
- **A separate `analytics` schema in the same Postgres**, not a warehouse: three pre-aggregated
  fact tables, days in Japan time, no foreign keys into the OLTP tables (facts must survive deletes
  and are rebuilt, not joined). At this scale a second database would add cost and operations for
  nothing; the outbox is what keeps the path to Kafka or a warehouse open.
- **Read side:** `GET /analytics/concerts/{id}` reads only the facts, company-scoped; the console's
  analytics page charts it. Numbers lag purchases by up to a minute, on purpose.

**Evidence:** four concurrent ETL runs over 300 events count each exactly once; claiming without the
row lock double-counts, and UTC days fail the Japan-day test.

<a id="caching"></a>
## Caching

Every unauthenticated page-shaped read and every manager settings page is cached in Redis
(msgpack, 5-minute TTL) and **invalidated on write**, right after the write commits and gated on
the same success condition, so a declined or still-pending write never clears a cache that isn't
stale. Two problems that only show up once caching covers more than one table:

- **Cross-domain invalidation.** A group's cached page embeds a computed `member_count`; an idol
  moving between groups changes it without touching `groups`. Idol writes invalidate the groups
  cache too.
- **Scoped keys.** Company-scoped pages are cached per company, so one company's page can never be
  served to another or to an admin.

Every cached page is built by validating the real response Pydantic model and dumping *that*, so a
renamed field fails loudly the next time the cache is written instead of drifting silently. The
concert detail page caches nothing viewer-specific; whether *this* fan holds a ticket or won is
computed per request and merged in.

<a id="soft-deletes"></a>
## Soft deletes and `RESTRICT` where history points at a row

Groups, idols and products are deactivated (`is_active = false`) and concerts are cancelled instead
of deleted: tickets, lottery entries, credits and past order lines reference them, and a hard
delete would cascade that history away. The database backs this up: order lines → products,
products → categories, concerts → companies and users → companies are `ON DELETE RESTRICT`, so a
delete that would erase history fails instead of cascading, and the API answers 409 with a reason
(`category_in_use`, `company_not_empty`). Fan order lines keep the product's name even after it's
deactivated.

<a id="lottery-notifications"></a>
## Lottery notifications

`PUT /concerts/lottery-draw/{id}` only enqueues a Celery task and returns immediately, so managers
learn what stage a draw is in from three in-app notifications: triggered, completed and failed. The
draw ends at its commit; clearing the cache and notifying afterwards are best-effort, each logged
and skipped on failure, so a committed draw is never reported as failed. Fans get in-app results
and payment reminders but no win/loss email: those templates were removed once test draws against
seed addresses kept sending real mail. Confirmation emails are queued only after the transaction
commits, so a fan is never emailed about a purchase that rolled back.

<a id="contact-form"></a>
## Contact form and AI answers

- **Save, then email.** Every inquiry is written before its confirmation is queued, so a failed
  email never loses a question.
- **The confirmation can't be used to send spam.** It goes to whatever address was typed, so it
  never includes the user's text, only the topic and a reference id, and one address gets at most 3
  per hour on top of the route's own limit.
- **FAQ-bound answers, not open chat.** Claude Haiku 4.5 answers only from a curated FAQ (English
  and Japanese) with structured output (`answerable_from_faq`, `answer`), so the page shows an answer
  only when the FAQ covers the question. No tools, no account data: a prompt injection can at worst
  produce one bad paragraph.
- **It can't break the page.** A missing key, `DEBUG` mode, a refusal, a timeout or an API error all
  come back as `answerable: false`, and the form still works.
- **Cheapest model, no prompt caching.** The FAQ prompt is below Haiku's minimum cacheable size, and
  a low-traffic site would mostly miss the cache window anyway.
- **Tests can't spend money.** Unit tests fake the Claude client wherever the call would run.

<a id="api-types"></a>
## The frontend's API types come from the backend's schema

The two apps agreed on JSON shapes only by convention, so a renamed field showed up as a wrong number
on a page. The backend now commits its OpenAPI schema (`openapi.json`), and its CI fails when the file
doesn't match the app. The frontend generates TypeScript types from it, and its services call routes
through them: renaming a route or a field fails the frontend's type check.

**Trade-offs:** the repositories stay independent, so a backend change isn't blocked by the frontend;
the frontend's CI only warns when the types are out of date. The migration is in phases, starting
where a wrong field costs money: 74 of 93 components are still JavaScript.

**Evidence:** ten simulated schema changes each fail the type check.
Typing the pages also found real bugs, among them a PayPal ticket purchase that waited for a status
no ticket has.

<a id="testing"></a>
## Tests that must fail on the old code

A passing test proves little if it would also pass without the change. Fixes here are checked the
other way round: the test is run against the old code (or with the fix removed) and must fail.
Concrete habits that came out of that:

- **Race tests** run two real transactions at once and fail when the lock they rely on is removed.
- **A migration round trip** walks every migration down to an empty database and back up, on a
  throwaway database, with the integration suite. CI only ever ran `upgrade head`; the round trip
  immediately found three old downgrades that left enum types behind.
- **The load-test tool has correctness checks**, not just timings: a run fails on an oversold tier,
  a lost purchase, or a rate limiter that lets the wrong number through. That's how #38 was found.
- **Contract tests** catch a route without a permission, or a translation key missing in one
  language.
- **Both repositories run CI on every pull request:** backend lint, 1,088 unit and 688 integration
  tests on real Postgres and Redis; frontend lint, type check, 164 unit tests, the build and 103 mocked
  end-to-end tests, plus a live end-to-end suite against a real backend.
