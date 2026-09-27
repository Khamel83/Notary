<!-- janitor:begin:overview -->
<!-- janitor:fingerprint:overview sha256=6e401567b1e83339e08c09c1834711c2145eac399862913a2f68b3df41a85c0c managed=cbd4bb5bb1371de4cc8f7ac6158eb140cdde9785cb37e3c4c645f249a9e96c2a -->
# LLM-OVERVIEW — Notary
> Current compressed briefing. Updated 2026-09-25. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
Notary is a web application and operational platform for a California mobile notary business ("LA Mobile Notary") based in Thai Town, Los Angeles (ZIP 90027). It provides customer-facing online booking, dynamic pricing compliant with California statutory notary fee caps ($15/signature limit), travel and urgency surcharges, distance calculations, integrated payments via Stripe (credit/debit and Afterpay), automated appointment reminders, cancellation and refund handling, digital receipts, and an operator dashboard.

## Machine & Host Ownership
- **Repository Checkout**: Documented local workspace at `/Volumes/2TB_SSD/GitHub/Notary` (with additional references to `/home/user/Notary`).
- **Primary Hosting Target**: Vercel Serverless Functions paired with a self-hosted Homelab PostgreSQL 15 database using PgBouncer for connection pooling (`homelab/docker-compose.yml`). Secrets and environment variables are managed via an encrypted SOPS vault (`~/github/secrets-vault/secrets.env.encrypted`).
- **Alternative Hosting Target**: Configured for Railway deployment (`railway.json`, `railway.toml`) utilizing managed Railway PostgreSQL compute.
- **External Services**:
  - Stripe: Payment processing, Afterpay/Clearpay integration, and webhooks.
  - Google Cloud Platform: Maps JavaScript API, Geocoding API, and Distance Matrix API for travel distance calculations.
  - Resend: Transactional emails (confirmations, cancellation links, reminders).
  - Twilio: SMS notifications and appointment reminders.

## What is actually built
- **Frontend (Next.js App Router, React, TypeScript, Tailwind CSS)**:
  - `app/page.tsx`: Home page with online appointment booking form, dynamic price feedback, and trust badges.
  - `app/services/page.tsx`: Service listing and descriptions.
  - `app/pricing/page.tsx`: Interactive pricing calculator for signature and travel estimates.
  - `app/book/confirm/page.tsx`: Booking review and summary page prior to payment.
  - `app/book/success/page.tsx`: Booking confirmation and post-payment details.
  - `app/receipts/[id]/page.tsx`: Printable digital receipts.
  - `app/dashboard/page.tsx`: Operator dashboard for viewing appointments, revenue stats, and status changes.
- **Backend API & Scheduled Routes**:
  - `app/api/pricing/route.ts`: Endpoint calculating base fees, travel fees, time surcharges (after-hours, weekends, holidays), and rush fees.
  - `app/api/checkout/route.ts` & `app/api/create-payment-intent/route.ts`: Stripe payment session and payment intent setup.
  - `app/api/webhooks/stripe/route.ts`: Ingests Stripe events (`checkout.session.completed`, `payment_intent.succeeded`, `payment_intent.payment_failed`, `charge.refunded`), saves appointment and user records to the database, and computes IRS mileage deductions.
  - `app/api/receipts/[id]/route.ts`: Serves receipt records.
  - `app/api/cron/send-reminders/route.ts`: Cron job handler for 24-hour (email/SMS) and 1-hour (SMS) reminders, secured via `CRON_SECRET`.
- **Core Libraries & Business Logic**:
  - `lib/pricing.ts`: California statutory pricing engine ($15 base signature fee, $75 travel base, first 10 miles free, $0.50/mile thereafter, plus urgency and time surcharges).
  - `lib/distance.ts`: Distance calculation via Google Maps Distance Matrix API with a haversine fallback, including standard IRS mileage deduction calculations ($0.67/mile).
  - `lib/validations.ts`: Zod validation schemas for booking submissions.
  - `lib/prisma.ts` & `lib/stripe.ts`: Database client and Stripe API client configurations.
  - `lib/email.ts`: Email templating for confirmations, cancellations, and notifications.
- **Database (`prisma/schema.prisma`)**:
  - PostgreSQL schema defining `User`, `Appointment`, `Document`, `JournalEntry` (California legal journal compliance), `NotaryAvailability`, and `PricingRule`.
  - Tracks appointment mileage (`distanceInMiles`, `mileageDeduction`), reminder dispatches (`reminder24hSent`, `reminder1hSent`), and cancellation tokens (`cancellationToken`).

## Canonical entry points
- **Local Development**: `npm run dev` (starts local development server on port 3000).
- **Production Build**: `npm run build` followed by `npm run start`.
- **Database Management**:
  - Start Homelab database: `cd homelab && docker-compose up -d`
  - Push schema changes: `npx prisma db push`
  - Generate Prisma client: `npx prisma generate`
  - Open database GUI: `npx prisma studio`
- **Secrets Decryption**: `sops --decrypt ~/github/secrets-vault/secrets.env.encrypted > .env`
- **Deployment Commands**:
  - Vercel: `vercel --prod`
  - Railway: `railway up`
<!-- janitor:end:overview -->
