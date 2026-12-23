# Status and roadmap

[← Back to README](../README.md)

As of release **1.7.0** (2026-12-23) of both apps. The submodules hold the current, detailed lists:
the backend's [`docs/project_status.md`](https://github.com/TranXuanAnh930/i-dolly-backend/blob/main/docs/project_status.md)
and its bug backlog [`docs/bugs.md`](https://github.com/TranXuanAnh930/i-dolly-backend/blob/main/docs/bugs.md).
This is a portfolio project, not a system under continuous production traffic — treat it
accordingly.

## Known limitations

- **PayPal capture under row locks, no reconciliation** (#8, #30). The PayPal calls run while the
  rows are locked, and a capture that succeeded at PayPal but failed to commit here isn't
  reconciled. It needs a design (recovery, reconciliation, applying webhook events instead of
  re-capturing), so it's tracked, not patched. PayPal runs in sandbox mode.
- **The lottery draw is O(entries × preferences)** (#24). Fine at demo scale; measured, not yet
  optimized.
- **The free web service sleeps** after 15 minutes without traffic, so the first request can take
  about a minute. The worker is paid and always on, so the scheduled jobs keep running.
- **Analytics start at 1.6.0.** The outbox didn't exist before, so earlier sales aren't in the
  facts (no backfill from OLTP rows yet), and refunds aren't events yet.
- **A company needs an owner named** by an admin (since 1.6.0) before anyone in it can invite people
  or manage the team (existing managers keep working as editors).
- **The frontend is partly TypeScript.** Everything outside the components and the money pages is
  typed against the backend's schema; 74 of 93 `.vue` files are still JavaScript.
- **PayPal hasn't been run end to end for this release.** The sandbox credentials used for testing
  aren't valid, so a real sandbox purchase is still to be tested; the mocked tests pass.
- **Contact form:** questions are saved and confirmed by email, but staff can't read them in the
  app yet, and the AI answers haven't been run against the real Claude API.

## How it's verified

- **Backend:** 1,088 unit tests (mocked sessions, an in-memory fake Redis) and 688 integration tests
  on the real HTTP stack against real Postgres and Redis, on a freshly migrated database. They
  include race tests that run two transactions at once (checkouts, draws, applies racing a draw,
  the expiry sweep racing late payments, concurrent ETL runs), each checked to fail when the lock
  it relies on is removed; a migration round trip (every migration down to an empty database and
  back up); and a contract test that fails when a staff route declares no permission.
- **Frontend:** 164 unit tests (Vitest), 103 end-to-end tests against a mocked API (Playwright),
  and a live end-to-end suite against a real backend (purchases, the RBAC flows, analytics).
- **Load:** the backend's [`benchmark/`](https://github.com/TranXuanAnh930/i-dolly-backend/tree/main/benchmark)
  runs rate-limit, cached-read and checkout-contention scenarios with pass/fail checks (no
  overselling, exact rate-limit budgets). Latest: about 650 cached reads/s at p99 about 300 ms;
  400 simultaneous buyers with 0 errors.
- **CI:** both repositories run lint and their suites on every pull request, and the frontend a type
  check; the backend also
  uploads coverage to Codecov.
- **How fixes are checked:** a fix's test is run against the old code and must fail first.

## Open issues

Three open items in the backend's [`docs/bugs.md`](https://github.com/TranXuanAnh930/i-dolly-backend/blob/main/docs/bugs.md)
(42 closed):

| Area | Issue | Status |
|---|---|---|
| Payments | PayPal capture runs under row locks; a capture that succeeded but didn't commit isn't reconciled; the capture half of #36 (a PayPal error at capture is a bare 500) (#8) | Needs design |
| Payments | PayPal `create_order` runs under row locks at checkout (#30) | With #8 |
| Performance | The lottery draw is O(entries × preferences) (#24) | Open, not urgent |

**Closed in 1.7.0:** order lines that didn't add up to what was charged (#44) and seed scripts that
crashed on an empty database (#45). **Closed in 1.6.0, among others:** a spike of ~50 requests stalling the whole API (#38, found by
load testing); a late PayPal capture leaving a lottery payment pending (#37); five access holes
found while planning the RBAC redesign, among them a manager whose company was deleted seeing every
company's orders (#39–#43). **Closed in 1.5.0:** forged `X-Forwarded-For` bypassing rate limits
(#7), hard-deleted products erasing order history (#2), Redis outages taking the site down (#11),
abandoned PayPal checkouts locking fans out (#12, #27), unpaid orders being shippable (#26),
cancelled orders using up the resale cap (#13), password changes not ending sessions (#18),
reusable reset links (#19), plain-text refresh tokens (#20), and PayPal captures judged by the
order's status instead of the capture's (#32).

## Future work

Named here rather than designed speculatively:

- **PayPal reconciliation (#8, #30)** — the design above, and a working sandbox key to test it
  end to end.
- **The rest of the TypeScript migration** — the remaining 74 components, then turning `allowJs` off.
- **Expire abandoned direct-sale PayPal checkouts on a schedule** — they're cancelled when the fan
  comes back or checks out again; a sweep (like the lottery one) would close the rest.
- **The deeper fix behind #38** — ending the auth transaction before the handler runs, so a waiting
  request holds no pooled connection at all. Admission control made it unnecessary at current load.
- **Remove the deprecated `POST /profile/make-admin` and `/profile/create-manager`** (kept in
  1.7.0), and the last RBAC migration step (M7) that waits on it.
- **Event reminders** — remind ticket holders before their concert. The `event_reminder`
  notification type already exists, but nothing sends it yet; it fits the existing Beat schedule.
  How far ahead to remind, and on which channels, is still undecided.
- **Contact (お問い合わせ): the staff side.** The form itself is built: questions are saved, the
  sender gets a confirmation through Resend, and an instant answer from the FAQ comes first (see
  [use case flow 7](use-case-flows.md#7-ask-a-question--instant-faq-answer--contact-form)). Still
  missing:
  - **Getting inquiries to a person.** Nobody is notified when one arrives and there's no staff
    view. One option is forwarding to an address on `i-dolly-app.site` (for example
    `support@i-dolly-app.site`) through Cloudflare Email Routing, which can receive and forward
    mail for the domain but can't send it; replies would still go out through Resend. The other is
    an admin inbox page in the app.
  - **FAQ policies.** Refunds, ticket transfers, venue entry, shipping fees and payment methods
    aren't decided anywhere yet, so the FAQ (and therefore the AI) can't answer them.
  - **A Japanese confirmation email.** It's English-only today, like every other email.
