# Tech Stack

Every choice below was made for a reason — not just "what's trendy right
now." Here's the reasoning, so you know what you're actually building on.

## Framework

**Next.js 15 (App Router)** — Server Components by default, streaming,
and the App Router's route-group pattern is what makes the
`(auth)` / `(dashboard)` / `(admin)` separation clean without extra
routing libraries.

## Language

**TypeScript, strict mode** — `noUncheckedIndexedAccess`,
`noImplicitReturns`, and the rest of the strict flags are on. Not
loosened for convenience.

## Styling

**Tailwind CSS v4** — the new CSS-first config (`@theme` in
`globals.css` instead of `tailwind.config.js`). Colors use OKLCH for
perceptually even light/dark mode instead of guessing hex values that
look muddy in dark mode.

## Authentication

**Better Auth** — chosen over NextAuth/Auth.js for first-class
TypeScript support, a cleaner plugin API (magic link, email verification,
account deletion all as configured plugins, not hand-rolled), and active
maintenance. Wired up with:
- Email/Password
- Google OAuth
- GitHub OAuth
- Magic Link
- Email verification (auto-sent on signup)
- Password reset (full email flow)
- Account deletion (email-confirmed, not a bare button)

## Database

**PostgreSQL + Drizzle ORM** — Drizzle over Prisma for a lighter runtime,
SQL-like query syntax, and native `pgvector` column support (used by the
AI module's Knowledge Base feature) without a plugin.

Works with any standard Postgres host — Neon, Supabase, Railway, or
self-hosted. Docs cover the pooled-vs-direct-connection distinction
that trips up serverless deployments on Supabase/Neon specifically.

## AI

**Vercel AI SDK v5** — unified interface across OpenAI, Anthropic, and
Google. Streaming chat uses the SDK's current `UIMessage`/`parts` message
shape and `toUIMessageStreamResponse()` — not a stale v4-era tutorial
pattern (a specific, easy mistake this project verified against directly).

RAG (Knowledge Base module) uses `pgvector` with an HNSW index for
approximate nearest-neighbor cosine search, `embedMany()` for batched
embedding generation, and a hand-rolled overlapping-chunk text splitter.

## Payments

**Stripe + LemonSqueezy** — both wired for recurring subscription
billing (switch via one env var), with webhook handlers that correctly
read Stripe's Basil-era API shape (where `current_period_end` moved off
the top-level Subscription object onto each subscription item — a change
that broke a lot of older boilerplate code). The e-commerce module uses a
separate one-time-payment Stripe Checkout flow, distinct from
subscription billing.

## Storage

**Cloudflare R2 or AWS S3** — presigned-URL uploads, so the server never
buffers raw file bytes. R2 is recommended for zero egress fees.

## Email

**Resend** — chosen for its clean API and a generous free tier. Ships
with the specific gotcha around its default testing address
(`onboarding@resend.dev`) documented up front, since it silently only
delivers to the account owner's own inbox until a real domain is
verified — a common source of "why didn't my verification email arrive"
confusion this project addresses directly in setup docs.

## Rate Limiting

**Upstash Redis**, with an automatic in-memory sliding-window fallback
when Redis isn't configured — so local development and single-instance
deployments never silently skip rate limiting, they just use a simpler
mechanism until you scale to multiple instances.

## Animation

**Framer Motion** — used sparingly for entrance animations and
scroll-triggered reveals, not as a crutch for the entire UI.
