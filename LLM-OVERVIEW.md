# LLM-OVERVIEW — Notary
> Current compressed briefing. Updated 2026-10-04. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is

Mobile notary platform for California handling online booking, distance-based pricing, Stripe payments (cards + Afterpay), automated SMS/email reminders, and compliance tracking. Built as a Next.js 14 App Router application deployed to Vercel serverless with a homelab-hosted PostgreSQL database. The codebase includes LA-themed UX personality, a rating system joke, and comprehensive validation. Railway deployment was previously configured but migration to Vercel is the current path.

## Machine & Host Ownership

No multi-host status probe data available (probe disabled). Evidence from configs indicates two deployment targets: Vercel (serverless frontend + API routes) and a homelab PostgreSQL instance (via `homelab/docker-compose.yml` and `homelab.yaml`). Railway configs (`railway.json`, `railway.toml`, `railway/` directory, migration scripts) represent prior deployment history, not current production.

## What is actually built

**Core Application:**
- Next.js 14.2.15 with App Router, React 18.3.1, TypeScript 5.6.3
- Tailwind CSS 3.4.14 with custom navy/gold/sky brand palette
- NextAuth.js 4.24.8 for authentication
- Prisma ORM 5.22.0 with PostgreSQL

**API Routes (all under `app/api/`):**
- `appointments/cancel/route.ts` — POST endpoint for appointment cancellation via token, integrates Stripe for refunds
- `appointments/verify/route.ts` — GET endpoint for appointment verification via cancellation token
- `receipts/[id]/route.ts` — GET endpoint generating receipt data from appointment records
- `health/route.ts` — GET/HEAD health check with database and external API status

**Pages (App Router):**
- `app/page.tsx` — main landing page
- `app/layout.tsx` — root layout
- `app/book/` — booking flow
- `app/appointments/` — appointment management
- `app/dashboard/` — user dashboard
- `app/pricing/` — pricing display
- `app/receipts/` — receipt viewing
- `app/services/` — services listing

**Library Modules (`lib/`):**
- `prisma.ts` — Prisma client singleton
- `middleware.ts` — Next.js middleware
- `health.ts` — health check logic
- `pricing.ts` — distance-based pricing calculations
- `distance.ts` — distance computation utilities
- `address-validation.ts` — address validation logic
- `email.ts` — email sending via Resend
- `appointment-confirmation.ts` — confirmation workflow
- `api-wrapper.ts` — API utility wrapper
- `retention.ts` — data retention logic

**Components (`components/`):**
- `DateTimePicker.tsx` — date/time selection
- `LoadingSpinner.tsx` — loading indicator
- `PersonalityProfile.tsx` — LA-themed personality display
- `PriceBreakdown.tsx` — pricing breakdown display
- `TrustBadges.tsx` — trust indicator badges

**External Service Integrations:**
- Stripe 17.3.1 — payment processing with webhook support
- Twilio 5.10.6 — SMS notifications
- Resend 3.2.0 — email delivery
- Google Maps — distance calculation and location services

**Database:**
- PostgreSQL 15 with PgBouncer connection pooling
- Prisma schema at `prisma/schema.prisma`
- Models include Appointment, User with fields for service address, signatures, cancellation tokens, Stripe integration

**Deployment Infrastructure:**
- `Dockerfile` — multi-stage build for containerized deployment
- `homelab/docker-compose.yml` — homelab database service
- `homelab.yaml` — homelab project contract (schema: homelab.project/v1)
- `railway.json` / `railway.toml` — Railway deployment configs (legacy)
- `scripts/migrate-from-railway.sh` — migration utility
- `scripts/setup-vercel.sh` — Vercel setup script
- `scripts/validate-migration.sh` — migration validation

**Configuration:**
- `next.config.js` — TypeScript and ESLint checks disabled for build compatibility
- `tsconfig.json` — TypeScript configuration
- `tailwind.config.ts` — Tailwind with custom brand colors
- `postcss.config.mjs` — PostCSS pipeline

**Documentation:**
- 20+ markdown docs covering deployment, cost optimization, features, testing, verification, market research, implementation guides

## Canonical entry points

- `app/page.tsx` — main landing page
- `app/layout.tsx` — root layout with global styles
- `app/api/health/route.ts` — health check endpoint
- `app/api/appointments/cancel/route.ts` — appointment cancellation API
- `app/api/appointments/verify/route.ts` — appointment verification API
- `app/api/receipts/[id]/route.ts` — receipt generation API
- `prisma/schema.prisma` — database schema definition
- `lib/prisma.ts` — database client initialization
- `lib/middleware.ts` — request middleware
- `package.json` — dependency and script definitions
- `next.config.js` — Next.js configuration
- `homelab/docker-compose.yml` — homelab database service definition
- `homelab.yaml` — homelab project contract

<!-- janitor:brief-provenance
{"body_sha256": "ce1289548de2d7c2182add2b431ccb459ba75edf301363be446a29bbac31d5da", "default_branch": "claude/notary-platform-setup-014k1bMk5wVHjNgWABdsridd", "generated_at": "2026-10-04T11:49:16+00:00", "input_dirty": false, "input_hashes": {"LLM-OVERVIEW.md": "d76fb6b895f5e9b76c22447077c771754ff0d5bd7569dd7cc4006f21dd386771", "README.md": "dc52a6be111c8efc1cabc976f68f42352e67fda0475841592c3a4969698e0131", "app/api/appointments/cancel/route.ts": "5eaef7aa43d8a47565e743bcefde5ef1e51ed1014b6f567f4b12646a2b5bbfdc", "app/api/appointments/verify/route.ts": "d3c569b62010eecc991794c101f1376de942a3bf2ae3320ce2048ee26cd9ede6", "app/api/health/route.ts": "ccc48898d842b08e8721f2d883abe99eb291be82cf2b7d896ecc8775b5380613", "app/api/receipts/[id]/route.ts": "c2da901d320174f26fd19ffa71a76a73946d97c465e47531fc8356b47d8e0da0", "homelab.yaml": "992f4165f33c503e86402a700f1f4d4140d2fb5f8cda34e165045e8f2d505037", "next.config.js": "ea2af87c1b1f61020e5ef02d1c877b50a77049e6a5cae52d25e4eb4fe38c0a2f", "package.json": "7d13e33738cc8960f8c4c0567012f345cdbbef4b43e760e37d90d9458f7e6012", "tailwind.config.ts": "5e5993fd1ee7a96362213bfe8cac5b31c809d9f35b6c70e1eede27ad0d2c2012"}, "lifecycle": "archived", "observed_default_branch_sha": "b81fa7ce344e38577880cde8743a7cf919c6a9ee", "origin_repository": "Khamel83/Notary", "prompt_sha256": "59ed24a78a5703fc438c086b1501a2b834bbe108df2d5c92fddd3614a924170d", "repository": "Khamel83/Notary", "repository_id": "R_kgDOQbG6Ww", "schema": "janitor.brief/v1", "source_observed_at": "2026-10-04T11:48:38+00:00", "source_sha": "919554d6bd04922ab7dc2feb9629b5cbba68d502", "source_status": "local_commit", "visibility": "public"}
-->
