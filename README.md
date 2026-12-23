# i-dolly-monolith

English | [日本語](README_JP.md)

**I-Dolly** is an idol-concert **ticket reservation** platform — direct sales and lotteries — with
an **album and merch marketplace**, built to show backend engineering end to end: schema design,
concurrency and money correctness, authorization, a data pipeline, and load testing, with a Vue 3
SPA on top. This umbrella repo wires the two apps together as git submodules and is the place to
land; each app keeps its own README, docs, CI and deploy.

**Built and maintained solo** since September 2026. Every decision below is documented with the
reasoning at the time. Two starters were forked as a base and are credited under
[License](#license): the backend's generic shop (cart, orders, payment, shipping) and the
frontend's Vue scaffolding. Everything I-Dolly-specific is my own work: ticketing, the lottery, RBAC,
analytics, scheduled jobs, the load tests, and the fixes in the bug log.

**Not a production system,** and the docs say plainly what's unfinished
([Status and roadmap](docs/status-and-roadmap.md)). Current release: **1.7.0** (both apps).
**PayPal runs in sandbox mode only,** and reconciliation isn't built yet: a capture that succeeds at
PayPal but fails to commit here isn't recovered automatically.

**🚀 Live demo** — [i-dolly-app.site](https://i-dolly-app.site) · API
[api.i-dolly-app.site](https://api.i-dolly-app.site) · [API docs](https://api.i-dolly-app.site/docs)

The API runs on Render's free tier, which sleeps after 15 minutes without traffic: the first
request can take about a minute while it wakes up.

<img width="1919" height="1030" alt="Concert page" src="https://github.com/user-attachments/assets/8480700a-cecc-4360-865b-7f151fd360ec" />

<img width="1918" height="1013" alt="Store page" src="https://github.com/user-attachments/assets/a4502c75-a702-4325-9dec-034a520b6772" />

---

## Engineering highlights

The decisions most worth a reviewer's time, each with what proves it. Full reasoning and
trade-offs: [Engineering decisions](docs/engineering-decisions.md).

| Problem | Decision | Evidence |
|---|---|---|
| Hundreds of fans hit the same tier at the same second | [Row locks in a fixed order, business rules re-checked under the lock](docs/engineering-decisions.md#concurrency), and a [Postgres trigger behind every money/seat rule](docs/engineering-decisions.md#rules-enforced-twice) | 200 buyers for 25 seats → exactly 25 sold, 175 `sold_out`; race tests fail when a lock is removed |
| A spike of ~50 requests froze the whole API (found by load testing) | [Admission control below the worker-thread count](docs/engineering-decisions.md#sync-handlers) instead of a bigger pool | 100 / 200 / 400 simultaneous buyers: from 80 HTTP 500s to 0 errors, p99 1.9 s at 400 |
| Reports shouldn't slow down checkout | [Transactional outbox + exactly-once ETL](docs/engineering-decisions.md#analytics) into an `analytics` schema | 4 concurrent ETL runs over 300 events count each once; a crash mid-batch leaves no partial facts |
| Coarse roles and copy-pasted scope checks hid real data leaks | [Permissions in code, company roles in two columns, deny-by-default contract test](docs/engineering-decisions.md#authorization) | Owner / editor / viewer, invitations, audit log; a route without a permission fails CI |
| PayPal can say "COMPLETED" while the money hasn't moved | [Judge the capture, not the order](docs/engineering-decisions.md#paypal-capture); [idempotency from the domain, not an event ledger](docs/engineering-decisions.md#webhooks) | `PENDING` captures stay pending ("processing" in the UI); duplicate webhooks are no-ops |
| Abandoned lottery wins held seats forever | [Scheduled jobs that are safe to run twice](docs/engineering-decisions.md#scheduled-jobs), on the existing worker at no extra cost | Lock order + `SKIP LOCKED` + re-check; removing any one fails a test |
| A leaked database copy would hand out sessions | [Refresh tokens stored as SHA-256](docs/engineering-decisions.md#sessions), migrated in place | Nobody was logged out by the migration; reset links work once |
| Redis down took the site down | [Each Redis use decides how to degrade](docs/engineering-decisions.md#redis-outage) | Pages served from Postgres, 1 s timeouts, a clear 503 only where silent failure is worse |

## By the numbers (release 1.7.0)

| | Backend | Frontend |
|---|---|---|
| Tests | 1,088 unit, 688 integration on real Postgres + Redis, migration round trip | 164 unit, 103 mocked end-to-end, plus a live end-to-end suite |
| CI | lint + both suites on every PR | lint, type check, unit, build, end-to-end on every PR |
| Audit backlog | 42 bugs fixed, 3 open (`docs/bugs.md`) | — |
| Load test | 650 cached reads/s (p99 ~300 ms); 400 simultaneous checkouts, 0 errors | — |
| Schema | 37 tables, one linear migration chain, triggers and `CHECK` constraints | — |

## A 10-minute tour

1. [Architecture and data flow](docs/architecture.md): the system diagram, then the PayPal checkout
   flow, where locking, webhooks and caching meet.
2. [Engineering decisions](docs/engineering-decisions.md): read *Synchronous handlers* (a deadlock
   found by load testing, fixed and re-measured) and *Analytics* (an outbox and an exactly-once ETL).
3. [Business logic](docs/business-logic.md): every rule and where it's enforced.
4. The backend's [`docs/bugs.md`](https://github.com/TranXuanAnh930/i-dolly-backend/blob/main/docs/bugs.md):
   how problems were found, prioritized and closed, including the ones still open.

## Contents

| Doc | What's inside |
|---|---|
| [Overview](docs/overview.md) | Domains and their tables, roles and company roles, features, tech stack |
| [Architecture and data flow](docs/architecture.md) | System diagram, backend layering, cached reads, mock and PayPal checkout, the lottery draw, the analytics pipeline |
| [Engineering decisions](docs/engineering-decisions.md) | The *why*: locking, trigger backstops, admission control, Redis degradation, rate limiting, authorization, tokens, payments, whole-yen money, the outbox and ETL, API types from the schema, caching, soft deletes, testing |
| [Business logic](docs/business-logic.md) | Every rule and whether a database trigger backs it up, the lottery algorithm, status lifecycles |
| [Use case flows](docs/use-case-flows.md) | Seven journeys endpoint by endpoint: password reset, checkout, lottery, direct-sale ticket, concert setup, shipping, contact form |
| [Running both locally](docs/local-development.md) | One-command Docker setup, `.env` essentials, ports, seed data, tests |
| [Deployment](docs/deployment.md) | What runs where and what it costs, DNS, cross-service settings, CI/CD |
| [Status and roadmap](docs/status-and-roadmap.md) | Known limitations, how it's verified, open issues, future work |

## Layout

A submodule-based monorepo, not a shared codebase: backend and frontend never import from each
other, they only talk over HTTP.

- [`i-dolly-backend/`](https://github.com/TranXuanAnh930/i-dolly-backend) — FastAPI + PostgreSQL +
  Redis + Celery API
- [`i-dolly-frontend/`](https://github.com/TranXuanAnh930/i-dolly-frontend) — Vue 3 + Vite + Pinia
  SPA

### Clone

```bash
git clone --recurse-submodules https://github.com/TranXuanAnh930/i-dolly-monolith.git
```

Already cloned without `--recurse-submodules`?

```bash
git submodule update --init --recursive
```

Each submodule is pinned to a commit of its own repo (here, the 1.7.0 release on each `main`).
`git submodule update --remote` pulls the latest from each submodule's `main`.

### Run everything with Docker

```bash
cp i-dolly-backend/.env.example i-dolly-backend/.env   # then fill in the secrets
docker compose up --build
```

The frontend is at `http://localhost:8080` and the API docs at `http://localhost:8000/docs`. See
[Running both locally](docs/local-development.md) for the `.env` settings, seed data and tests.

## Submodule documentation

Each submodule owns its own docs; nothing here duplicates them:

| Repo | Docs |
|---|---|
| Backend | [`database-design.md`](https://github.com/TranXuanAnh930/i-dolly-backend/blob/main/docs/database-design.md) (schema, ERD, lottery logic, analytics schema), [`architecture.md`](https://github.com/TranXuanAnh930/i-dolly-backend/blob/main/docs/architecture.md) (layering, conventions), [`api-spec.md`](https://github.com/TranXuanAnh930/i-dolly-backend/blob/main/docs/api-spec.md) (every route and its permission), [`project_status.md`](https://github.com/TranXuanAnh930/i-dolly-backend/blob/main/docs/project_status.md), [`bugs.md`](https://github.com/TranXuanAnh930/i-dolly-backend/blob/main/docs/bugs.md), [`plans/`](https://github.com/TranXuanAnh930/i-dolly-backend/tree/main/docs/plans) (design docs, e.g. the RBAC redesign), [`benchmark/`](https://github.com/TranXuanAnh930/i-dolly-backend/tree/main/benchmark), [`CHANGELOG.md`](https://github.com/TranXuanAnh930/i-dolly-backend/blob/main/CHANGELOG.md) |
| Frontend | [`architecture.md`](https://github.com/TranXuanAnh930/i-dolly-frontend/blob/main/docs/architecture.md), [`business_logic.md`](https://github.com/TranXuanAnh930/i-dolly-frontend/blob/main/docs/business_logic.md), [`CHANGELOG.md`](https://github.com/TranXuanAnh930/i-dolly-frontend/blob/main/CHANGELOG.md) |

## License

**Source-available for review; not licensed for reuse.** Read, clone and run it to evaluate the
work; please don't reuse it in your own projects.

Credits for the forked bases:
- The frontend began from **beauty-vuejs-boilerplate** by Oleksandr Zmiievets (MIT License). Its
  copyright and MIT notice still apply to the parts that remain from it.
- The backend began from the **E-commerce** FastAPI project by
  [VinayParmar555](https://github.com/VinayParmar555/E-commerce): the generic shop (users, cart,
  orders, payment, shipping).
