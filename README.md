# RE:STATIC team

[English](README.md) · [Русский](README-RU.md) · [Detailed operations guide (RU)](OPERATIONS-RU.md)

A creative team's website and order workspace. The public landing page supports Russian, English, Korean, and Japanese; customer, creator, moderator, and administrator workspaces support Russian and English.

## Preview and walkthrough

![English landing page running locally](docs/media/landing-en.png)

Captured from this application on 3 December 2026 using its public landing content, without a database or signed-in customer. This screenshot shows the landing page, not the order workspace. The videos in `public/videos/` are creative portfolio content, not recordings of the application's workflow.

For a quick local preview, run `npm ci` and `npm run dev`, then open `http://localhost:4321/en/`. The public landing page can render without PostgreSQL. To explore orders and accounts, follow the full setup below; use local Mailpit and keep payments in test mode.

| Area | Start with | What to inspect |
| --- | --- | --- |
| Interface and localization | [Hero component](src/components/Hero.astro), [localized pages](src/pages/[lang]) | Visual hierarchy, navigation, and the public/account boundary. |
| Order lifecycle | [Order service](src/server/services/orders.ts), [domain tests](tests/domain.test.ts) | Assignments, quote versions, delivery, and revision rules. |
| Access and files | [Security helpers](src/server/security.ts), [file service](src/server/services/files.ts) | How access checks relate to private file delivery. |
| Background processing | [Worker](src/server/worker.ts), [integration checks](tests/integration.ts) | Jobs and provider boundaries; running tests locally is separate from verifying real payments. |

## Contribution and attribution

Nikita Vakhrushev's stated contribution covers product requirements, interface design, architectural decisions, implementation review, and security/operations decisions, using AI-assisted development. This describes product and engineering responsibility, not sole authorship of every implementation detail. Creative work shown by the site retains its respective creator attribution.

## Implemented in the source

- Creative-service requests, briefs, creator assignment, versioned quotes, and order conversations.
- Private file uploads and downloads with video Range requests.
- Preview/final delivery, two creative revision rounds, acceptance, and earnings records.
- Team invitations, availability, catalog administration, manual payout handling, and publication consent.
- Robokassa checkout and signed payment notifications, with a separate worker for email, reminders, expiry handling, and fiscal receipt jobs.

**Status:** an application under development. The payment integration defaults to test mode (`ROBOKASSA_TEST=true`, `PAYMENTS_LIVE_READY=false`). Local tests do not establish that a real merchant account, fiscal receipts, or a production deployment work. Refunds and payouts include operator actions; they are not fully automated transfers.

## Stack and structure

Astro server rendering on Node.js, TypeScript, Tailwind CSS, PostgreSQL, Drizzle ORM, Better Auth, and Nodemailer. Tests use Vitest and a separate integration runner with optional Playwright browser checks.

- `src/pages`: landing, account screens, and API routes.
- `src/server`: access checks, database schema, and order/payment/file services.
- `drizzle/`: SQL migrations; `scripts/`: migrations, seeding, administrator setup, and worker.
- File storage sits outside public assets; database rows control access.

```mermaid
flowchart LR
    Browser --> App[Astro app and API]
    App --> DB[(PostgreSQL)]
    App --> Files[Private file storage]
    App --> Payments[Robokassa]
    Payments --> App
    Worker[Background worker] --> DB
    Worker --> Mail[SMTP]
    Worker --> Receipts[RoboFiscal]
```

## Local setup

Use Node.js 22.12+ and Docker Compose. Use npm with the committed lockfile.

```sh
git clone https://github.com/catoo-hub/NEWGEN-LANDING.git
cd NEWGEN-LANDING
npm ci
cp .env.example .env
```

Configure the copied file before starting:

| Variables | Purpose |
| --- | --- |
| `POSTGRES_PASSWORD`, `DATABASE_URL` | Matching local PostgreSQL credentials. |
| `BETTER_AUTH_SECRET`, `DATA_SECRET` | Independent random secrets, at least 32 bytes each; retain `DATA_SECRET` for recovery of encrypted payout details. |
| `APP_URL` | Application origin; use `http://localhost:4321` locally. |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_FROM` | Local Mailpit: `127.0.0.1`, `1025`, `false`, `noreply@restatic.test`. No SMTP authentication is required for Mailpit. |
| `OWNER_EMAIL`, `ADMIN_INITIAL_PASSWORD` | Initial owner setup; temporary password must have at least 16 characters. |
| `ROBOKASSA_*`, `PAYMENTS_LIVE_READY` | Payment configuration; leave test mode enabled during setup. |

Generate each secret separately, for example with `openssl rand -hex 32`. Never commit `.env`.

```sh
docker compose --env-file .env -f compose.dev.yml up -d
npm run db:migrate
npm run db:seed
npm run dev
```

In a second terminal run `npm run worker`. Open http://localhost:4321/ru/account/ and Mailpit at http://127.0.0.1:8025. Local messages remain in Mailpit.

Create the first administrator with `npm run admin:create`, then remove `ADMIN_INITIAL_PASSWORD` from `.env`. The command does not elevate an existing account with the same email. The default owner email and recovery procedure are documented in the [operations guide](OPERATIONS-RU.md).

The seed adds roster and portfolio data without user accounts or invented attribution. It preserves later administrator edits. Landing fallback content can render without a database; account features require PostgreSQL.

## Checks

```sh
npm run check
npm run build
npm test
npm run test:prepare
npm run test:integration
```

Integration checks need local PostgreSQL and Mailpit. `test:prepare` creates ignored `.env.test` for a separate database whose name ends with `_test`. Integration tests reset that test database and must never target production. Optional browser and 1 GiB upload checks are documented in the operations guide.

## Operations

See [OPERATIONS-RU.md](OPERATIONS-RU.md) for Dokploy deployment, payment setup, role rules, upload limits, migrations, backup and restore, and API routes. Preserve database/file volumes and the original encryption secret during recovery. Production readiness still requires real provider integration and deployment validation.
