# FairShareMon

**A shared-expense ledger for trips, flatmates and team lunches, with bank-transfer QR codes for settling up.**

One person keeps the book; friends don't need an account. Record who paid and who shares each bill, group
bills into an event, and when the event is closed FairShareMon shows exactly who owes whom, with a
VietQR code for each person that pre-fills the transfer in any Vietnamese banking app.

**Live:** [fairsharemon.minhkakart.com](https://fairsharemon.minhkakart.com) &nbsp;·&nbsp;
**Try it with no backend:** [run the web app in mock mode](#run-the-web-app-without-a-backend)

![A closed event: each member's advanced, owed and outstanding amounts, a total that nets to zero, and the export, QR and share actions](docs/screenshots/event-balance.png)

<table>
  <tr>
    <td width="62%"><img src="docs/screenshots/share-link.png" alt="Creating a public, read-only settlement link that expires after one day"></td>
    <td width="38%"><img src="docs/screenshots/mobile-vi.png" alt="The same event on a phone, in Vietnamese"></td>
  </tr>
  <tr>
    <td>Share a read-only report with friends who have no account</td>
    <td>Responsive layout, Vietnamese and English</td>
  </tr>
</table>

## Features

- **Expenses and shares.** Who paid, who shares the bill and how much; categories, tags, filters and search.
- **Events.** Group expenses into a trip or a month. Closing an event freezes it and computes each
  member's balance.
- **Settling up.** A VietQR transfer code per member, for the exact amount they owe. Partial payments
  are tracked, and settling a member's event balance cascades to their individual shares.
- **Automatic settlement from bank webhooks.** Each QR carries a short code in the transfer memo. When the
  bank-aggregator webhook (SePay) reports the incoming transfer, the matching debt is marked paid with no
  click from the owner.
- **Public share link.** A read-only report for people without an account. It expires after one day, can be
  revoked, and updates live (Server-Sent Events) as payments come in.
- **Stats and CSV export**, an **audit log** of every expense change, **Free/Premium tiers** with usage
  limits, and an **admin** area.
- **Vietnamese and English**, light and dark themes, time-zone-aware dates, installable as a PWA.

## Rules the system never breaks

These are business rules, not guidelines, and each one is covered by tests:

| Rule | How |
|---|---|
| Money is exact | Integer VND end to end, no floating point; an event's balances always sum to zero |
| Data is private | Another user's data looks like it doesn't exist: **404, never 403** |
| A closed event is read-only | Every write path rejects it, forever; only viewing, export and the "paid" toggle remain |
| A bank webhook can arrive twice | Every inbound transaction is recorded and de-duplicated, so a payment counts once |
| Hitting a Free limit never locks data | Limits block only *creating* new items, even after a downgrade |

## Tech stack

| | |
|---|---|
| **API** | ASP.NET Core 8, EF Core + MariaDB (Pomelo), Redis, FluentValidation, AutoMapper, opaque bearer + refresh tokens with BCrypt passwords, API versioning, Swagger (outside production), QRCoder + SkiaSharp |
| **Web** | React 19, TypeScript, Vite, TanStack Query, Zustand, React Router 7, React Hook Form + Zod, Radix UI, i18next |
| **Tests** | xUnit with real-database integration tests (780+ test methods); Vitest + Testing Library + MSW (~1,000 tests); Playwright end-to-end on desktop and phone viewports |
| **Ops** | Docker Compose, nginx + fail2ban, Cloudflare Tunnel, private Docker registry, GitHub Actions |

## Architecture

```mermaid
flowchart LR
  U[Browser / PWA] -->|HTTPS| CF[Cloudflare]
  Bank[SePay webhook] -->|HTTPS| CF
  CF -->|Tunnel| NG[nginx + fail2ban]
  NG --> WEB[fsm-web<br/>React SPA]
  NG --> API[fsm-api<br/>ASP.NET Core 8]
  API --> DB[(MariaDB)]
  API --> R[(Redis)]
```

- **API:** controllers → services → repositories, a uniform `ApiResult<T>` envelope with numeric error
  codes, and versioned routes under `api/v1/`. The client sends `X-Time-Zone` and `Accept-Language`, so
  dates and messages are rendered for the caller.
- **Web:** feature folders (`src/features/expenses`, `events`, `wallet`…), one typed API client that
  handles the token refresh once and retries, and a design system in `src/components/ui`.

## CI/CD

[`.github/workflows/ci.yml`](.github/workflows/ci.yml) builds the two images independently:

- **Pull request:** the API tests run against throwaway MariaDB and Redis containers; the web app is
  linted, type-checked, built and tested. Images are built but not pushed.
- **Push to `master`:** publishes `:edge` images to the private registry.
- **Tag `api-v1.2.3` or `web-v1.2.3`:** publishes that component as `1.2.3`, `1.2` and `latest`, so
  `latest` always means the newest *release*.

Production runs from [`deployment/docker-compose.yml`](deployment/docker-compose.yml).

## Running locally

### Run the web app without a backend

The web app ships with a mock API (MSW), so you can click through every screen without a database:

```sh
cd FairShareMonWeb
pnpm install
VITE_ENABLE_MOCKS=true pnpm dev
```

Sign in as `admin` / `password123` (Premium) or `demo` / `password123` (Free).

### Full stack

Requires the .NET 8 SDK, Node 24 with pnpm, and MariaDB 11 + Redis 7 (or Docker).

```sh
# API: put your connection strings in FairShareMonApi/FairShareMonApi/appsettings.Development.local.json
cd FairShareMonApi
dotnet run --project FairShareMonApi

# Web: the Vite dev server proxies /api to the API
cd FairShareMonWeb
pnpm install
pnpm dev
```

### Tests

```sh
cd FairShareMonApi && dotnet test          # needs a reachable MariaDB (FSM_TEST_CONNECTION or local settings)
cd FairShareMonWeb && pnpm test            # unit and component tests
cd FairShareMonWeb && pnpm test:e2e        # Playwright, against the mock API
```

## Project layout

```
FairShareMonApi/    ASP.NET Core API and its xUnit tests
FairShareMonWeb/    React SPA, Vitest tests and Playwright e2e
deployment/         docker-compose, nginx and fail2ban config for production
planning/           design notes: every feature was planned in writing before it was built
```

The `planning/` folders (and `FairShareMonApi/planning/`, `FairShareMonWeb/planning/`) hold the written
design for each feature: its goal, decisions, edge cases and the business analysis behind it.

## Author

Built by [@minhkakart](https://github.com/minhkakart). I take on freelance work in .NET,
React and self-hosted deployments.
