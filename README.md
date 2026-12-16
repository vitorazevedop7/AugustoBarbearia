<div align="center">

English · [Português](README.pt-BR.md)

<img src="docs/design/assets/logo.png" alt="Augusto Barbearia logo" width="96">

# Augusto Barbearia

**Online booking and shop management for a real barbershop with three barbers.**
Customers book from their phone. The shop staff manage the schedule, appointments, payments and revenue.

[![CI](https://github.com/vitorazevedop7/AugustoBarbearia/actions/workflows/ci.yml/badge.svg)](https://github.com/vitorazevedop7/AugustoBarbearia/actions/workflows/ci.yml)
![Next.js](https://img.shields.io/badge/Next.js_16-000000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Python](https://img.shields.io/badge/Python_3.14-3776AB?logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_17-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?logo=docker&logoColor=white)

[Demo](#demo) · [Features](#features) · [Architecture](#architecture) · [Engineering decisions](#key-engineering-decisions) · [Testing](#testing-and-ci) · [Run locally](#running-locally) · [Status](#project-status)

</div>

Built and maintained by one developer, from requirements gathered with the shop owners to a tested MVP. The MVP was presented to the shop owners; it has not been deployed to production yet.

The project documentation (ADRs, specs, business rules) is written in Portuguese. Code identifiers are in English; [docs/dominio/modelo.md](docs/dominio/modelo.md) has a Portuguese-to-code glossary.

## Demo

[![Watch the 1-minute demo](docs/media/demonstracao-capa.webp)](docs/media/demonstracao.mp4)

The 1:11 video clicks through the real screens. A customer books from the public page (barber, service, day, time, confirmation) and checks "My appointments". The same flow is shown on a phone. Then the admin opens the dashboard, the daily and weekly schedule, completes an appointment with its payment and opens the financial report. All data is fictitious and comes from the demo seed. [Download the video (MP4, 10 MB)](docs/media/demonstracao.mp4).

A [longer 2:34 version (MP4, 6 MB)](docs/media/demo.mp4) also covers customer search, the admin registries and booking on behalf of a customer. The 1-minute video is generated from code with [Remotion](https://www.remotion.dev/) in [`promo/`](promo/README.md). The UI is in Portuguese, since the users are in Brazil.

<table>
  <tr>
    <td width="50%"><img src="docs/media/painel.webp" alt="Admin dashboard"><br><sub><b>Dashboard</b>: month to date compared with the previous month</sub></td>
    <td width="50%"><img src="docs/media/agenda-semana.webp" alt="Weekly schedule for the three barbers"><br><sub><b>Schedule</b>: day or week, all barbers or one</sub></td>
  </tr>
  <tr>
    <td><img src="docs/media/agendar-horario.webp" alt="Picking a time slot"><br><sub><b>Booking</b>: only slots the API guarantees are free are shown</sub></td>
    <td><img src="docs/media/relatorio.webp" alt="Financial report with CSV export"><br><sub><b>Report</b>: by barber and payment method, with CSV export</sub></td>
  </tr>
</table>

<p align="center">
  <img src="docs/media/mobile-vitrine.webp" alt="Public page on a phone" width="220">
  &nbsp;&nbsp;
  <img src="docs/media/mobile-agendar.webp" alt="Booking on a phone" width="220">
  &nbsp;&nbsp;
  <img src="docs/media/painel-completo.webp" alt="Full dashboard with charts and a peak-hours heatmap" width="300">
</p>

## Features

**For customers**
- Public page with services, team, opening hours and contact details, all served by the API.
- Five-step booking: barber, service, day, time, confirmation. The state lives in the URL, and the flow works without JavaScript.
- Google sign-in, requested only at the confirmation step.
- "My appointments": reschedule or cancel within the deadline rules, with a warning for last-minute changes.
- Emails for confirmation, rescheduling, cancellation, and a reminder 24 hours before. Appointments can be downloaded as `.ics` files.

**For the shop staff**
- **Dashboard**: revenue, appointments, average ticket and no-show rate, with change versus the previous month; daily revenue, occupancy per barber and a peak-hours heatmap. Charts are SVG rendered on the server, without a charting library.
- **Schedule** by day and week. Staff can book phone or walk-in customers, reschedule, cancel and block time (lunch, days off).
- **Appointment completion** with amount and payment method (Pix, credit, debit, cash), no-show recording and payment correction.
- **Financial report** by period, barber and payment method, with a CSV export that opens correctly in Excel with Brazilian locale settings.
- **Registries** for customers (including those without a Google account), barbers, services, shop details and opening hours.

## Architecture

```mermaid
flowchart LR
    U[Browser<br/>customer / staff]
    subgraph Planned deployment
        W[web<br/>Next.js + Better Auth<br/>BFF]
        A[api<br/>FastAPI<br/>business rules]
        J[jobs<br/>hourly cron]
        D[(PostgreSQL)]
    end
    G[Google OAuth]
    R[Resend<br/>email]

    U -- HTTPS --> W
    W -- sign-in --> G
    W -- "Bearer JWT (private network)" --> A
    A -. validates via JWKS .-> W
    A -- SQLAlchemy --> D
    W -- sessions --> D
    A -- sends --> R
    J -- reminders --> D
    J -- sends --> R
```

- **web** (Next.js App Router, strict TypeScript, Tailwind) is the only public service. It works as a **BFF** (backend for frontend): Server Components read, Server Actions write, and the browser never calls the API directly.
- **api** (FastAPI, SQLAlchemy 2, Alembic, Pydantic v2) holds **all** business rules. It has 14 modules, each split into `router → service → models`, and every rule references the `RN-xx` code that defines it.
- Sign-in uses Google through Better Auth in the web app. The API validates the JWT against the web app's JWKS and gets each user's role from an allowlist of emails.
- The web/API contract is **OpenAPI**. TypeScript types are generated from it, and CI fails if the committed types are out of date.
- The topology above follows the hosting plan in [ADR 0005](docs/decisoes/0005-hospedagem.md) (Railway). That deployment has not been done; today the system runs locally and in a local demo exposed through a temporary tunnel ([ADR 0010](docs/decisoes/0010-demonstracao-local-com-tunel.md)).

More detail in [docs/arquitetura.md](docs/arquitetura.md) (Portuguese).

## Tech stack

| Area | Tools |
|---|---|
| Web | Next.js 16 (App Router), React, TypeScript (strict), Tailwind CSS, Better Auth (Google OAuth) |
| API | Python 3.14, FastAPI, SQLAlchemy 2, Alembic, Pydantic v2, uv |
| Database | PostgreSQL 17 (`btree_gist` exclusion constraints, `timestamptz`, `numeric`) |
| Email | Resend, through a transactional outbox |
| Quality | pytest, Vitest, Testing Library, Ruff, Pyright (strict), ESLint, Prettier |
| Infra | Docker Compose, multi-stage images with a non-root user, GitHub Actions |
| Video | Remotion (`promo/`) |

## Key engineering decisions

**Double-booking is blocked by the database, not only by application code.**
A PostgreSQL exclusion constraint (`btree_gist` over each barber's time range) rejects overlapping appointments even when two requests arrive at the same time. A check in the service layer alone would have a race window between "is it free?" and the insert. Availability itself is a pure function, tested separately.

**Row locks are always taken in the same order.**
Booking, rescheduling, blocking time and editing opening hours touch overlapping rows. Each path takes its locks (`FOR SHARE`, `FOR NO KEY UPDATE`, `FOR UPDATE`) in one agreed order, which prevents deadlocks between them. Concurrency tests run these paths in parallel threads on real database connections, synchronised with `threading.Barrier`.

**Emails go through a transactional outbox.**
The notification is written in the same transaction as the action and sent after the commit. A failed email never rolls back a booking, and a rolled-back booking never sends an email.

**The reminder job is idempotent.**
The hourly job selects due appointments with `FOR UPDATE SKIP LOCKED`. Running it twice, or two runs overlapping, does not send a second email. The job receives the clock as an argument, so tests fix the time.

**Next.js as a BFF.**
The browser only talks to the Next.js server. The API is not exposed publicly, the web server forwards a JWT, and the main flows work without client-side JavaScript.

**Time and money are handled explicitly.**
The database stores `timestamptz`; conversion to the São Paulo time zone happens only at the edges, and routes receive an injectable clock. Money uses `Decimal` / `numeric(10,2)`, never `float`, and travels as a decimal string.

**Traceable business rules.**
41 business rules (`RN-xx`) are listed in [docs/dominio/regras.md](docs/dominio/regras.md). Each has a test carrying its code in the name (for example `test_rn14_…`). Every feature has a spec with acceptance criteria in [docs/specs/](docs/specs/).

The reasoning behind the main choices is recorded in 11 [architecture decision records](docs/decisoes/) (Portuguese): web/API split, database, authentication, Docker, hosting, email and jobs, quality and testing, OpenAPI contract, and the demo setup.

## Testing and CI

Every pull request and every push to `main` runs GitHub Actions with:

- **API**: Ruff (lint and format check), Pyright in strict mode, Alembic migrations, and **970 pytest tests** against a real PostgreSQL 17 service container, including the concurrency tests above.
- **Web**: ESLint, Prettier, `tsc`, **617 Vitest tests** (Testing Library) and a production `next build`.
- **Contract**: the OpenAPI schema is exported from the API, TypeScript types are regenerated, and the job fails if they differ from the committed ones.

That is about 1,590 automated tests in total. Work was tracked as GitHub issues: 105 pull requests, each linked to an issue, merged by rebase, with documentation updated in the same PR.

## Running locally

Requirement: Docker with Compose v2.

```bash
cp .env.example .env
```

In `.env`, to sign in without a Google account:

```bash
BETTER_AUTH_SECRET=<openssl rand -base64 32>
DEMO_LOGIN_ENABLED=true
ADMIN_EMAILS=admin@demo.augustobarbearia.local
```

```bash
docker compose up -d
docker compose exec api alembic upgrade head
docker compose exec web pnpm auth:migrate
```

Open http://localhost:3000/entrar and choose **Entrar como administração (demo)** (staff) or **Entrar como cliente (demo)** (customer). Interactive API docs are at http://localhost:8000/docs.

For a copy with months of fictitious data (full schedule, populated dashboard and report) and a temporary public link, use `scripts/demo.sh up` ([spec](docs/specs/demonstracao-local.md)). [Demo mode](docs/specs/modo-demonstracao.md) is off by default and is refused in a production image unless explicitly confirmed.

Tests and checks:

```bash
docker compose exec api uv run pytest
docker compose exec api sh -c "uv run ruff check . && uv run pyright"
docker compose exec web sh -c "pnpm lint && pnpm typecheck && pnpm test"
```

The full guide (Google sign-in, email, migrations, OpenAPI contract, production images) is in [docs/desenvolvimento.md](docs/desenvolvimento.md) (Portuguese).

## Project structure

```
api/                 FastAPI: app/modules/<module>/{router,service,models,schemas}.py, alembic/, tests/
web/                 Next.js: src/app (routes), src/components, src/lib/api (generated typed client)
docs/                product, domain, architecture, ADRs, specs, design, media
promo/               Remotion project for the demo video
scripts/demo.sh      demo with fictitious data and a public link
docker-compose*.yml  development and demo
```

## Project status

- **MVP presented to the shop owners; not deployed to production yet.** There is no live demo. The production plan (Railway) is documented in [ADR 0005](docs/decisoes/0005-hospedagem.md) and [docs/specs/deploy-railway.md](docs/specs/deploy-railway.md) but was not carried out.
- Requirements came from interviews with the owners ([docs/cliente/registro.md](docs/cliente/registro.md)). Real prices, photos and a vector logo are still pending from the shop; barber photos are placeholders.
- The project is currently maintained as a portfolio project.

## License

No license file has been added yet, so all rights are reserved by default. The Augusto Barbearia name and information are published with the owners' permission. Barber photos and all data shown in the screens and videos are fictitious.
