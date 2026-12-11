# BAZARINO 🌍
**AI-assisted global marketplace — built mobile-first.**

Bazarino is a multi-country marketplace foundation combining listings, storefronts, social discovery, messaging and AI-assisted operations. This repository is the first runnable foundation, not a claim that payments, shipping or autonomous AI operations are already live.

## Architecture
- API: NestJS + TypeScript
- Database: PostgreSQL + Prisma
- Mobile: Flutter / Dart (Android + iOS, single codebase)
- API prefix: `/api/v1`
- International-ready fields: ISO country codes, BCP-47 locale codes, ISO currency codes, localized product content.

## Mobile app
The mobile client uses Flutter; Expo and React Native have been removed. See `mobile/README.md` for local run instructions. GitHub Actions runs Flutter static analysis.

## Start the API
```bash
cp .env.example .env
npm install
npx prisma generate
npm run start:dev
```
Set `DATABASE_URL` to a PostgreSQL database before running migrations:
```bash
npx prisma migrate deploy
```

## API
- `GET /api/v1/health` — liveness check
- `GET /api/v1/ai/status` — AI module readiness and configured provider status
- `POST /api/v1/auth/register` — register with email or phone
- `POST /api/v1/auth/login` — sign in with email or phone
- `POST /api/v1/stores` — create a free seller store (Bearer token required); defaults to IRR for Iran and USD elsewhere
- `GET /api/v1/stores/me` — retrieve the signed-in seller's store
- `POST /api/v1/listings` — create a product draft for the signed-in seller's store (Bearer token required)
- `GET /api/v1/listings/mine` — list the signed-in seller's products (Bearer token required)
- `GET /api/v1/listings` — search active products; optional `q`, `category`, and `countryCode` query parameters
- `PATCH /api/v1/listings/:id/publish` — publish one of the seller's own product drafts (Bearer token required)
- `PATCH /api/v1/listings/:id/archive` — archive one of the seller's own products (Bearer token required)

New products start as drafts and are not publicly searchable until a later publishing/moderation flow activates them.

## Payments and seller commission
- Platform commission is **0% (zero basis points)** by default; seller proceeds are not reduced by a Bazarino platform commission.
- Each payment stores an immutable checkout-time snapshot: gross amount, commission rate, platform fee, seller net amount and currency.
- Seller payout accounts store only the payment provider's beneficiary token/reference and masked account suffix; never store card numbers, CVV or raw banking credentials.
- Payouts are tracked separately from successful customer payments. A payment is not marked as paid out until the provider confirms the transfer.
- The provider integration must support split settlement or an approved payout/transfer API for the seller's country and currency. Until a provider is configured and legally enabled, checkout and automatic payouts remain disabled.
- Payment webhooks must be signature-verified and idempotent before they can mark a payment paid or initiate a payout. Refunds, disputes and payout failures require audited handling.
- Do not assume one gateway can serve every country. Enable providers only after merchant onboarding, country eligibility and settlement support are verified.

## AI operating principle
AI is an assistant for moderation triage, listing enrichment, translation and support drafts. Financial actions, payouts, account bans and dispute outcomes must require explicit policy checks and/or human review. No fake autonomous actions or guaranteed earnings.

## Security
Never commit secrets. Configure production secrets in the deployment platform. Do not store card data. Configure a strong random `JWT_SECRET` of at least 32 characters. Use a licensed payment provider for each supported country and verify legal availability before enabling checkout.


## Orders API

- `POST /api/v1/orders` — create an order for one active listing (Bearer token; body: `listingId`, `quantity`)
- `GET /api/v1/orders/mine` — list the signed-in buyer's orders
- `GET /api/v1/orders/seller` — list orders for the signed-in seller

Order creation snapshots the current listing price. The platform commission default is 0%; payment collection and seller payouts remain disabled until a supported payment provider is configured. This creates an order only; checkout, payment collection, and seller payout remain disabled until a supported payment provider is configured.


## Cart and order management

- `GET /api/v1/cart` — view the authenticated buyer's persistent cart
- `POST /api/v1/cart/items` — add quantity of a listing (body: `listingId`, `quantity`)
- `DELETE /api/v1/cart/items/:listingId` — remove a listing from the cart
- `POST /api/v1/cart/checkout` — create one order per cart line; mixed currencies remain separate
- `POST /api/v1/orders/:id/cancel` — buyer cancels their pending unpaid order
- `POST /api/v1/orders/:id/fulfill` — seller fulfills a paid order

Checkout creates orders only. It does not collect money; payment remains disabled until a supported payment provider is connected.


## Free marketplace policy
- Standard classified-ad plans (30, 60, 90, 120 and 150 days) currently have a zero platform plan price.
- Platform commission defaults to 0 basis points. Production deployments must also set `PLATFORM_COMMISSION_BPS=0` in their environment; an old deployment override can otherwise supersede the repository default.
- The public website at `web/index.html` is currently a bilingual visual preview with sample listings. Its login, listing and store dialogs are demos and do not yet submit data to the API.
- The live API is not deployed by GitHub Pages. Deploy the NestJS API and PostgreSQL separately, configure `DATABASE_URL` and a strong `JWT_SECRET`, then connect the website/mobile clients to the deployed API base URL.
- “Free” means no Bazarino listing-plan charge or platform commission. Hosting, domain names, payment-provider fees, taxes and third-party services may have their own costs or free-tier limits.

## Free-tier API deployment (Render + external PostgreSQL)
1. Create a free PostgreSQL database with a provider such as Neon and copy its pooled or direct connection string. Keep the password private.
2. In Render, choose **New → Blueprint**, connect this repository and select the `main` branch. Render will read `render.yaml` and create the free `bazarino-api` web service.
3. When prompted, set the secret `DATABASE_URL` to the PostgreSQL connection string. Render generates `JWT_SECRET` automatically. Confirm `PLATFORM_COMMISSION_BPS=0` remains set.
4. The service runs Prisma schema synchronization at startup, then starts NestJS. Its health endpoint is `/api/v1/health`.
5. Copy the public Render service URL. The static GitHub Pages website still needs its API client configured to use that URL before registration, search and listing forms become live.

Free Render web services can sleep after inactivity, so the first request may be slow. A free-tier deployment is suitable for a prototype, not a guaranteed always-on production marketplace. Never commit database URLs, passwords or JWT secrets.
