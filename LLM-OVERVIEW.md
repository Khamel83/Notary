# LLM-OVERVIEW — Notary
> Current compressed briefing. Updated 2026-09-13. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
A private Next.js/TypeScript mobile-notary booking platform. The implemented application combines public service/pricing/booking pages, appointment lifecycle APIs, receipt retrieval, database access through Prisma, Stripe payment/refund integration, email/SMS provider dependencies, address/distance pricing utilities, and operational health checks.

Repository evidence describes a Vercel-serverless frontend/API connected to homelab PostgreSQL, while deployment artifacts and history also retain Railway support. Treat deployment prose as potentially stale: `homelab.yaml` currently marks the service `development`, monitoring `standby`, and the production host/manager unknown. No `AGENTS.md` is present, so there are no repository-local agent instructions or controlled vocabulary in the supplied tree.

## Machine & Host Ownership
No confirmed runtime machine or host is available from the disabled status probe or current configuration. `homelab.yaml` assigns ownership to `homelab` but records `runtime.production.host: unknown`, `managed_by: unknown`, unit `notary`, monitoring `standby`, and no configured health checks; README deployment claims and Vercel/Railway files do not prove a live host.

## What is actually built
- **Web application:** Next.js `14.2.x` App Router with React 18 and TypeScript. Routes live under `app/`; observed route groups/pages include the root site, appointments, booking, dashboard, pricing, receipts, and services.
- **Presentation layer:** global styles in `app/globals.css`; shared UI in `components/`, including:
  - `DateTimePicker.tsx`
  - `LoadingSpinner.tsx`
  - `PersonalityProfile.tsx`
  - `PriceBreakdown.tsx`
  - `TrustBadges.tsx`
- **Styling:** Tailwind CSS 3 with scanning configured for `pages/`, `components/`, and `app/`. `tailwind.config.ts` defines an extended branded palette including navy and gold.
- **API layer:** Next.js route handlers under `app/api/`. Directly observed handlers:
  - `GET /api/receipts/[id]`: loads an appointment by ID through Prisma, includes selected user name/email fields, returns 404 when absent, and formats appointment/customer/address/signature/fee information as receipt data.
  - `POST /api/appointments/cancel`: accepts a JSON cancellation token, validates presence, loads the appointment and selected user fields, rejects missing or already-cancelled appointments, and initializes Stripe for payment-related cancellation/refund handling.
  - `GET /api/appointments/verify?token=...`: validates a cancellation token, loads the associated appointment and selected user name/email/phone fields, and rejects invalid or cancelled appointments.
  - `GET /api/health`: delegates service checks to `lib/health.ts`; on failure returns an error health payload identifying database and external APIs as errored.
  - `HEAD /api/health`: provides an uptime-oriented empty response, returning 503 when health status is `error` or health evaluation throws, otherwise 200.
- **Domain/data layer:** Prisma 5 with PostgreSQL configuration represented by `prisma/schema.prisma` and a shared client in `lib/prisma.ts`. Source evidence confirms an `appointment` model/relation with:
  - unique lookup by `id`
  - unique lookup by `cancellationToken`
  - relation to `user`
  - appointment status including `CANCELLED`
  - appointment date
  - service address, city, and ZIP
  - number of signatures
  - fee information used for receipts  
  Confirm exact model names, fields, constraints, indexes, and enums in `prisma/schema.prisma` before changing persistence behavior; the supplied schema body was not included.
- **Domain utilities in `lib/`:**
  - `address-validation.ts`: address-validation boundary.
  - `api-wrapper.ts`: shared API wrapping behavior.
  - `appointment-confirmation.ts`: appointment confirmation workflow.
  - `distance.ts`: travel/distance calculation support.
  - `email.ts`: outbound email integration.
  - `health.ts`: health aggregation and HTTP response creation.
  - `middleware.ts`: shared middleware logic.
  - `pricing.ts`: pricing calculations.
  - `prisma.ts`: shared Prisma client access.
  - `retention.ts`: data-retention behavior.
- **Authentication:** `next-auth` is installed, but no specific auth route, provider, session policy, or middleware wiring was included in the observed source. Do not assume authentication protects dashboard or APIs without inspecting the relevant files.
- **Payments:** Stripe server and browser SDKs are installed. Cancellation code uses `STRIPE_SECRET_KEY` and Stripe API version `2025-02-24.acacia`. Historical commits mention runtime Stripe initialization and SSL/build compatibility fixes; inspect all payment routes before altering initialization, webhook, refund, or checkout behavior.
- **Notifications:** Resend and Twilio packages are installed; documented environment variables cover email sender/API credentials and Twilio account/auth/phone credentials. Actual send timing, templates, retries, and failure policy must be verified in `lib/email.ts`, `lib/appointment-confirmation.ts`, and relevant API routes.
- **Maps/location:** Google Maps public API configuration and base-location coordinates/ZIP are documented. `distance.ts`, `address-validation.ts`, pricing code, and booking flows are the likely integration boundary; verify implementation rather than inferring API behavior from dependencies.
- **Health/operations:** Application health is implemented at `/api/health`. The homelab contract declares `health.source: homelab-api` but currently configures no checks or repair IDs. Its observability sink is `homelab-api:/observations` with sanitized evidence policy; no source-level event emission was supplied.
- **Deployment/build behavior:**
  - `npm run build` runs `prisma generate && next build`.
  - `next.config.js` deliberately allows production builds to succeed despite TypeScript and ESLint errors through `ignoreBuildErrors: true` and `ignoreDuringBuilds: true`.
  - Image optimization permits only `localhost` as an explicit image domain.
  - The rewrite hook exists but returns no rewrites.
  - Deployment assets include `Dockerfile`, `railway.json`, `railway.toml`, a `railway` artifact, Vercel setup scripts, homelab Compose files, and Railway migration scripts.
  - README’s stated target is Vercel serverless plus homelab PostgreSQL; Railway remains represented by files and deployment-fix commits. Neither target is confirmed live.
- **Package/runtime evidence:** `package.json` does not declare a Node `engines` constraint. Commit history records Node 18/20 and Railway compatibility work, but current runtime requirements must be derived from lockfile/package compatibility and the active deployment environment.
- **Testing evidence:** No test runner or test script is declared in `package.json`. `TESTING_GUIDE.md` and `VERIFICATION.md` are documentation, not evidence of an automated suite. Build and direct endpoint/workflow checks are therefore important validation gates.
- **Project contract:** `homelab.yaml` was added in recent commit `3bb8fd0`; it identifies this repository as service `notary`, lifecycle `development`, owner `homelab`, with no required/optional infrastructure dependencies or secret references registered in that contract.

## Canonical entry points
- `app/layout.tsx` — App Router root layout and shared document shell.
- `app/page.tsx` — root web page.
- `app/globals.css` — global application styling.
- `app/book/` — booking UI flow.
- `app/appointments/` — appointment-facing pages.
- `app/dashboard/` — dashboard pages; verify authentication enforcement locally.
- `app/pricing/` — pricing pages.
- `app/receipts/` — receipt pages.
- `app/services/` — service-description pages.
- `app/api/` — serverless HTTP boundary; inspect every route before changing contracts.
- `app/api/health/route.ts` — operational liveness/dependency endpoint.
- `app/api/appointments/cancel/route.ts` — token-based cancellation/payment boundary.
- `app/api/appointments/verify/route.ts` — token-based appointment verification boundary.
- `app/api/receipts/[id]/route.ts` — dynamic receipt lookup endpoint.
- `components/` — reusable client/server presentation components.
- `lib/prisma.ts` — shared database-client boundary.
- `lib/pricing.ts` and `lib/distance.ts` — pricing and travel calculation core.
- `lib/address-validation.ts` — location-input validation.
- `lib/appointment-confirmation.ts` and `lib/email.ts` — confirmation/notification workflow.
- `lib/health.ts` — health status model and response generation.
- `lib/retention.ts` — retention policy implementation.
- `prisma/schema.prisma` — canonical database model and relational contract.
- `next.config.js` — framework/build policy, including suppressed type/lint build failures.
- `tailwind.config.ts` — design tokens and style source scanning.
- `package.json` / `package-lock.json` — scripts and dependency lock.
- `Dockerfile` — container build/runtime path.
- `homelab/docker-compose.yml` — homelab-local service orchestration.
- `homelab.yaml` — machine-readable homelab ownership/operations contract.
- `railway.json` / `railway.toml` — retained Railway deployment configuration.
- `scripts/setup-vercel.sh` — Vercel setup automation.
- `scripts/migrate-from-railway.sh` — Railway migration path.
- `scripts/validate-migration.sh` — migration validation.
- `README.md` — documentation index named by `homelab.yaml`; useful orientation, not runtime proof.

## Data and request flow
1. Users enter through App Router pages under `app/`, especially service, pricing, and booking surfaces.
2. Shared components collect date/time and show trust, profile, loading, and price-breakdown UI.
3. Booking/pricing logic is supported by address validation, distance calculation, and pricing modules in `lib/`.
4. API route handlers parse and validate HTTP inputs, then access PostgreSQL through the shared Prisma client.
5. Appointment records relate to user records and support receipt retrieval plus cancellation-token verification/cancellation.
6. Payment operations cross the Stripe server SDK boundary; browser payment support is represented by `@stripe/stripe-js`.
7. Confirmation/reminder behavior can cross Resend and Twilio boundaries.
8. Health requests aggregate database/external-service state through `lib/health.ts`.
9. Production build generates Prisma client code before compiling Next.js.

## External boundaries and configuration
Environment names documented by current repository evidence:
- **Database:** `DATABASE_URL`
- **Authentication/application URL:** `NEXTAUTH_SECRET`, `NEXTAUTH_URL`
- **Stripe:** `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY`, `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`
- **Google Maps/base location:** `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY`, `BASE_LOCATION_LAT`, `BASE_LOCATION_LNG`, `BASE_LOCATION_ZIP`
- **Notary identity:** `NOTARY_NAME`, `NOTARY_COMMISSION_NUMBER`, `NOTARY_EMAIL`, `NOTARY_PHONE`
- **Email:** `RESEND_API_KEY`, `RESEND_FROM_EMAIL`
- **SMS:** `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_PHONE_NUMBER`
- **Runtime:** `NODE_ENV`

Do not expose server-only values through `NEXT_PUBLIC_*`, logs, API responses, generated receipts, health payloads, or client components. `homelab.yaml` currently registers no secret references despite application documentation requiring these values.

## Commands and validation
- `npm run dev` — start Next.js development server.
- `npm run build` — generate Prisma client and build production assets.
- `npm run start` — run the production Next.js server after a successful build.
- `npm run lint` — invokes `next lint`; note that this script may be incompatible with newer CLI behavior despite the repository using Next 14.
- `npm run db:generate` — regenerate Prisma client after schema changes.
- `npm run db:push` — push schema state directly to the configured database; understand environment and migration consequences first.
- `npm run db:studio` — inspect the configured database with Prisma Studio.
- `docker compose -f homelab/docker-compose.yml up -d` — start the defined homelab stack after supplying its required environment.
- For behavioral changes, validate the specific route/page scenario plus `npm run build`. Build success alone is insufficient because TypeScript and ESLint failures are explicitly ignored by framework configuration.
- For schema changes, regenerate Prisma client and exercise all affected CRUD, relation, receipt, cancellation, and verification paths against a disposable database.
- For health changes, verify both `GET /api/health` payload/status and `HEAD /api/health` status in healthy and failed-dependency conditions.
- For payment changes, test missing credentials, declined/failed provider calls, idempotency, already-cancelled appointments, and refund state consistency without using production transactions.

## Operational risks and reconciliation notes
- **No authoritative agent constitution:** `AGENTS.md` is absent even though the overview header points agents to it. README and other docs are informative only.
- **Deployment ambiguity:** Vercel + homelab PostgreSQL is the README’s described architecture; Railway artifacts and compatibility history remain; `homelab.yaml` cannot identify a production host. Determine the active environment before deployment or migration.
- **Unchecked production builds:** Next.js suppresses both TypeScript and ESLint build failures. Run explicit type/lint checks or inspect diagnostics when modifying source; a green build does not establish correctness.
- **No automated test command:** there is no package-level test suite entry. Changes require targeted manual/integration verification.
- **Sensitive token endpoints:** appointment verification and cancellation rely on cancellation tokens. Preserve token uniqueness, unpredictability, non-disclosure, and appropriate expiration/authorization semantics after inspecting the full schema and handlers.
- **Receipt exposure:** `GET /api/receipts/[id]` retrieves customer and appointment data by record ID in the observed code. Verify authentication/authorization and identifier entropy before treating it as safe for public access.
- **Module-level Stripe initialization:** observed cancellation code constructs Stripe from `STRIPE_SECRET_KEY || ''` at module scope. Missing configuration may fail at import/runtime or defer failure to provider calls; preserve deployment compatibility or improve it with explicit runtime validation.
- **Health semantics:** failed checks can reveal only coarse database/external API states in observed code. Keep health responses useful but sanitized.
- **Schema is canonical:** documentation claims such as PostgreSQL 15, PgBouncer, backups, 30-day retention, and compliance tracking are not substitutes for inspecting Compose, Prisma schema, retention code, and deployed infrastructure.
- **Historical deployment fixes:** recent history includes dependency downgrades, Node compatibility work, Docker multi-stage fixes, legacy peer dependency handling, Stripe initialization fixes, SSL compatibility changes, and Next.js dynamic-route typing fixes. Re-test container/serverless builds when upgrading Next.js, Prisma, Stripe, Resend, Node, or deployment tooling.
- **Repository artifacts:** bundled Railway binaries/tarballs are operational artifacts, not application entry points; avoid editing or relying on them as source truth.
