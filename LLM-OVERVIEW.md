# LLM-OVERVIEW — Notary
> Current compressed briefing. Updated 2026-09-27. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
Mobile notary public scheduling, calculation, and booking platform (`notary-platform`) servicing the Los Angeles, California region. The application coordinates real-time appointment booking, Google Maps distance-based travel pricing, Stripe payment and deposit processing, SMS/email confirmations, and California notarial compliance tracking. Formally configured under `homelab.yaml` as an active development service (`lifecycle: development`, `monitoring: standby`) transitioning from standalone Railway container deployment toward a hybrid Vercel serverless frontend and Homelab self-hosted PostgreSQL/PgBouncer persistence layer.

## Machine & Host Ownership
No multi-host information is available (production host and management are recorded as `unknown` in `homelab.yaml`, the status probe is disabled, and no `AGENTS.md` is present).

## What is actually built
- **Frontend Layer (`app/`, `components/`)**:
  - Next.js 14.2.15 App Router application utilizing React 18.3.1, TypeScript 5.6.3, and Tailwind CSS 3.4.14 with customized branding palettes (`navy`, `gold`, `sky`).
  - Core interfaces: Customer landing page (`app/page.tsx`), appointment booking workflow (`app/book/`), client self-service management (`app/appointments/`), operational/administrative portal (`app/dashboard/`), service tier descriptions (`app/services/`), interactive pricing calculator (`app/pricing/`), and receipt views (`app/receipts/`).
  - Reusable components: `DateTimePicker.tsx` (calendar selection via `react-calendar` and `date-fns`), `PriceBreakdown.tsx` (itemized fee calculation), `PersonalityProfile.tsx` (localized branding/UX), `TrustBadges.tsx`, and `LoadingSpinner.tsx`.
- **Backend & API Layer (`app/api/`)**:
  - `app/api/health/route.ts`: System health check endpoints supporting `GET` (JSON status payload via `lib/health.ts`) and `HEAD` (200/503 status code probe).
  - `app/api/appointments/cancel/route.ts`: Token-based cancellation handler querying Prisma, validating cancellation eligibility, and interfacing with Stripe for transaction handling.
  - `app/api/appointments/verify/route.ts`: Verifies appointment cancellation/inspection tokens against the database.
  - `app/api/receipts/[id]/route.ts`: Dynamic parameterized route returning itemized customer receipts, base fees, signature totals, and user contact details.
- **Core Libraries & Business Logic (`lib/`)**:
  - `lib/prisma.ts`: Centralized Prisma client singleton instantiation.
  - `lib/pricing.ts` & `lib/distance.ts`: Calculates travel fees and dynamic appointment surcharges using location coordinates (`BASE_LOCATION_LAT`, `BASE_LOCATION_LNG`, `BASE_LOCATION_ZIP`) and Google Maps Distance API.
  - `lib/address-validation.ts`: Address verification and sanitization for travel logistics.
  - `lib/email.ts`: Transactional email delivery via Resend SDK (`resend` ^3.2.0, pinned for Node compatibility).
  - `lib/appointment-confirmation.ts`: Notification coordination for appointment lifecycle events via email (Resend) and SMS (Twilio ^5.10.6).
  - `lib/health.ts`: Diagnostic aggregation evaluating database and third-party API availability.
  - `lib/middleware.ts` & `lib/api-wrapper.ts`: HTTP request validation and error normalization.
  - `lib/retention.ts`: Data lifecycle and statutory record retention compliance.
- **Data Persistence & Schemas (`prisma/schema.prisma`)**:
  - PostgreSQL database accessed via Prisma ORM (`@prisma/client` ^5.22.0).
  - Core data models evidenced: `User` (customer identity, phone, email) and `Appointment` (service addresses, appointment dates, signature quantities, fee amounts, cancellation tokens, lifecycle status).
- **Infrastructure & Deployment Configurations**:
  - `homelab/`: Container configuration (`docker-compose.yml`) and scripts for local PostgreSQL 15 database operation with connection pooling.
  - `Dockerfile`: Multi-stage build for containerized deployments with legacy peer dependency resolution.
  - `next.config.js`: Configured with `ignoreBuildErrors: true` and `ignoreDuringBuilds: true` to bypass strict compile-time checks during deployment cycles.
  - Migration tooling: `scripts/migrate-from-railway.sh`, `scripts/setup-vercel.sh`, and `scripts/validate-migration.sh` supporting transition from Railway to Vercel.

## Canonical entry points
- **Web Routes**:
  - `app/page.tsx` (`/`): Public homepage.
  - `app/book/` (`/book`): Customer booking interface.
  - `app/appointments/` (`/appointments`): Appointment tracking and lifecycle operations.
  - `app/dashboard/` (`/dashboard`): Operational dashboard.
  - `app/pricing/` (`/pricing`) & `app/services/` (`/services`): Fee schedules and service catalog.
  - `app/receipts/` (`/receipts`): Customer receipt access.
- **API Endpoints**:
  - `GET`, `HEAD` `/api/health`: Uptime and subsystem health checks.
  - `GET` `/api/appointments/verify`: Token authentication for appointments.
  - `POST` `/api/appointments/cancel`: Appointment cancellation request handler.
  - `GET` `/api/receipts/[id]`: Receipt retrieval by ID.
- **Development & Build Scripts**:
  - `npm run dev`: Next.js development server (`next dev`).
  - `npm run build`: Production client generation and compilation (`prisma generate && next build`).
  - `npm run start`: Production server runner (`next start`).
  - `npm run lint`: Code quality checks (`next lint`).
  - `npm run db:push`: Push Prisma schema directly to the database (`prisma db push`).
  - `npm run db:studio`: Launch Prisma Studio UI (`prisma studio`).
  - `npm run db:generate`: Regenerate Prisma Client (`prisma generate`).
- **Infrastructure Entry Points**:
  - `homelab.yaml`: Homelab project contract and runtime configuration.
  - `homelab/docker-compose.yml`: Local persistence stack entry point.
  - `Dockerfile`: Standalone container build entry point.
