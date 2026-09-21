# LLM-OVERVIEW — Notary
> Current compressed briefing. Updated 2026-09-19. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
Notary (`notary-platform`, v0.1.0) is a mobile notary scheduling and operational management web application tailored for the Los Angeles market (East Side LGBT-friendly service area). It provides customer booking workflows, distance-based travel fee calculation via Google Maps, payment processing via Stripe (credit cards and Afterpay), automated client notifications via Resend (email) and Twilio (SMS), California statutory fee compliance tracking ($15/signature standard), and administrative dashboard management. Managed under a homelab project contract (`homelab.project/v1`, project `notary`) currently in the `development` lifecycle, it is architected for a hybrid deployment model pairing a Vercel serverless frontend/API layer with a homelab-hosted PostgreSQL database.

## Machine & Host Ownership
No multi-host information is available; status probe is disabled and configuration in `homelab.yaml` designates `runtime.production.host: unknown` (`managed_by: unknown`, monitoring state: `standby`).

## What is actually built
- **Core Framework & Runtime**:
  - Built on Next.js 14.2.15 (`next`), React 18.3.1 (`react`, `react-dom`), TypeScript 5.6.3, and Tailwind CSS 3.4.14 with PostCSS 8.4.49.
  - `next.config.js` configures image domains (`localhost`) and explicitly ignores build-time TypeScript (`typescript.ignoreBuildErrors: true`) and ESLint (`eslint.ignoreDuringBuilds: true`) errors during production compilation.
  - `tailwind.config.ts` configures custom brand palettes including `navy` (primary `navy-900`: `#1a365d`), `gold` (primary `gold-500`: `#D4AF37`), and `sky`.
- **Frontend App Router Structure (`app/`)**:
  - `app/layout.tsx` & `app/page.tsx`: Global layout and customer landing page presenting mobile notary service offerings.
  - `app/book/`: Multi-step client booking wizard.
  - `app/appointments/`: Appointment tracking, lookup, and customer status interface.
  - `app/pricing/`: California statutory fee breakdown and dynamic travel quote estimator.
  - `app/services/`: Detailed breakdown of California-compliant notarial acts.
  - `app/receipts/`: Client transaction and fee receipt view.
  - `app/dashboard/`: Administrative operations and appointment coordination dashboard.
- **UI Components (`components/`)**:
  - `DateTimePicker.tsx`: Date and timeslot selector built with `react-calendar` (v5.1.0) and `date-fns` (v4.1.0).
  - `PriceBreakdown.tsx`: Itemized calculation display showing base statutory fees, signature fees, and travel surcharges.
  - `TrustBadges.tsx`: Visual verification badges for California commission status and bonding.
  - `PersonalityProfile.tsx`: LA-themed personality, local UX elements, and brand identity.
  - `LoadingSpinner.tsx`: Global asynchronous loading indicator.
- **Server API Routes (`app/api/`)**:
  - `app/api/health/route.ts`: Health check probe supporting `GET` (JSON health payload) and `HEAD` (HTTP 200/503 status code), executing database and external API checks via `lib/health.ts`.
  - `app/api/receipts/[id]/route.ts`: `GET` route querying Prisma (`prisma.appointment.findUnique` with user `name` and `email`), returning formatted receipt data (date, address, signature counts, base fee).
  - `app/api/appointments/verify/route.ts`: `GET` route validating cancellation tokens against Prisma storage, returning customer contact details (`name`, `email`, `phone`) and verifying appointment cancellation state.
  - `app/api/appointments/cancel/route.ts`: `POST` route verifying appointment tokens, preventing redundant cancellations for `CANCELLED` records, and orchestrating Stripe refunds using the Stripe SDK v17.3.1 pinned to `apiVersion: '2025-02-24.acacia'`.
- **Domain Libraries & Business Logic (`lib/`)**:
  - `lib/prisma.ts`: Centralized Prisma client singleton for PostgreSQL connections.
  - `lib/health.ts`: Service health check implementations (`getHealthStatus`, `createHealthResponse`).
  - `lib/pricing.ts`: Pricing engine combining California statutory fees ($15/signature) and travel surcharge calculations.
  - `lib/distance.ts`: Distance matrix and mileage calculation integrating Google Maps.
  - `lib/address-validation.ts`: Location and address verification for service area boundaries.
  - `lib/appointment-confirmation.ts`: Booking confirmation orchestration and dispatch.
  - `lib/email.ts`: Transactional email delivery via Resend (`resend` v3.2.0).
  - `lib/retention.ts`: Record retention and data cleanup policies.
  - `lib/middleware.ts` & `lib/api-wrapper.ts`: Request wrappers, error handlers, and route middleware.
- **Data Layer & Persistence (`prisma/`)**:
  - Managed through Prisma ORM (`@prisma/client` and `prisma` CLI v5.22.0) targeting PostgreSQL.
  - Key data models referenced across codebase: `Appointment` (fields: `id`, `appointmentDate`, `serviceAddress`, `serviceCity`, `serviceZip`, `numberOfSignatures`, `baseFee`, `status`, `cancellationToken`, `userId`) and `User` (`name`, `email`, `phone`).
- **Integrations & Third-Party Dependencies**:
  - Payments: `stripe` (^17.3.1) and `@stripe/stripe-js` (^4.8.0).
  - Authentication: `next-auth` (^4.24.8).
  - Communications: `resend` (^3.2.0) for email, `twilio` (^5.10.6) for SMS.
  - Validation & Icons: `zod` (^3.23.8) and `lucide-react` (^0.460.0).
- **Deployment & Infrastructure Configurations**:
  - `homelab.yaml`: Declares project identity `notary`, service type, development lifecycle, and `standby` monitoring state.
  - `homelab/docker-compose.yml` & `homelab/scripts/`: Local PostgreSQL 15 database container setup with PgBouncer connection pooling.
  - Migration tooling (`scripts/`): `migrate-from-railway.sh`, `setup-vercel.sh`, and `validate-migration.sh` transitioning infrastructure away from legacy Railway deployment configs (`Dockerfile`, `railway.json`, `railway.toml`) toward Vercel serverless deployment (`vercel` ^48.12.0) with SOPS secrets decryption.

## Canonical entry points
- **Web Application & UI**:
  - `app/layout.tsx`: Root application shell and global styling (`app/globals.css`).
  - `app/page.tsx`: Customer landing page and service overview.
  - `app/book/`: Client booking wizard entry point.
  - `app/dashboard/`: Administrative management interface.
- **API Routes**:
  - `app/api/health/route.ts`: Health and uptime monitoring (`GET`, `HEAD`).
  - `app/api/receipts/[id]/route.ts`: Receipt detail retrieval (`GET`).
  - `app/api/appointments/verify/route.ts`: Token verification for appointments (`GET`).
  - `app/api/appointments/cancel/route.ts`: Appointment cancellation and Stripe refund processing (`POST`).
- **Database & Schemas**:
  - `prisma/schema.prisma`: Data models, migrations, and PostgreSQL relations.
  - `lib/prisma.ts`: Database client instantiation.
- **Build & Project Configuration**:
  - `package.json`: NPM scripts (`dev`, `build`, `start`, `lint`, `db:push`, `db:studio`, `db:generate`).
  - `next.config.js`: Next.js build and runtime behavior configuration.
  - `homelab.yaml`: Homelab project governance contract.
