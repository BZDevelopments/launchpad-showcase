# Tech Stack

Every library here was a deliberate choice. Here's what's in use, what version, and why it was picked over the alternatives.

---

## Framework

**Next.js 15 with App Router**

The App Router's route group pattern is what makes the three-tier layout clean without any external routing library. `(auth)` handles sign-in and registration. `(dashboard)` handles all authenticated user pages. `(admin)` is gated separately. Server Components are used where there's no interactivity needed, which keeps client bundles smaller.

Turbopack is enabled in dev (`next dev --turbopack`) for faster HMR.

---

## Language

**TypeScript — strict mode, all flags on**

`noUncheckedIndexedAccess`, `noImplicitReturns`, `strict: true`. No exceptions made to quiet warnings. If a type isn't right, it gets fixed instead of `as`-cast away.

---

## Styling

**Tailwind CSS v4**

Using the new CSS-first configuration approach — the theme is defined in `@theme` blocks inside `globals.css`, not in `tailwind.config.js`. Colors use OKLCH rather than hex or HSL, which gives perceptually even color across light and dark mode without having to manually adjust brightness values for each. The dark mode theme is a proper dark, not just a darkened version of the light palette.

---

## Authentication

**Better Auth**

Picked over NextAuth/Auth.js for a few reasons. The TypeScript types are first-class — callback types are correct, not widened to `any`. The plugin system is cleaner: magic link, email verification, account deletion, and password reset are all configured plugins, not hand-rolled email-and-token logic you have to maintain yourself.

The session reading pattern differs between server and client code and is documented clearly in the codebase:

```ts
// Server (Server Components, Server Actions, Route Handlers)
import { auth } from "@/engine/auth/auth";
import { headers } from "next/headers";
const session = await auth.api.getSession({ headers: await headers() });

// Client
import { useSession } from "@/engine/auth/auth-client";
const { data: session } = useSession();
```

Supported providers: Email/Password, Google, GitHub, Magic Link.

---

## Database

**PostgreSQL + Drizzle ORM**

Drizzle was chosen over Prisma for a lighter runtime and SQL-like query syntax that's easier to reason about. The bigger reason is native `pgvector` column support for the Knowledge Base module — Prisma doesn't support vector columns natively, which would require either raw SQL or a separate query layer just for the AI module.

Works with any standard Postgres host. Neon, Supabase, Railway, and self-hosted all work. The docs cover the pooled vs. direct connection distinction that causes silent failures with `drizzle-kit` on Supabase and Neon specifically.

The `db:push` command runs a connectivity pre-flight check before any schema operation. If the database isn't reachable, you get a clear error with the specific reason rather than a generic timeout.

---

## AI

**Vercel AI SDK v5**

The AI SDK moves fast. This codebase targets v5 specifically — the `UIMessage` and `parts`-based message format, `DefaultChatTransport`, and `toUIMessageStreamResponse()`. The v4 patterns (`messages`, `handleSubmit`, `append`) don't apply here. The README includes a working code snippet for both the server and client side that matches the current v5 API.

Three providers are supported via a single switch in config: OpenAI, Anthropic, and Google. The RAG Knowledge Base always uses OpenAI's `text-embedding-3-small` for embeddings, regardless of which provider you've selected for chat.

The RAG pipeline:
1. Uploaded text files are chunked using a hand-written overlapping-window splitter (~500 words per chunk with overlap)
2. Each chunk is embedded with `embedMany()` — one batched API call, not N individual calls
3. Chunks and their embedding vectors are stored in `document_chunks`, indexed with HNSW for approximate nearest-neighbor cosine search
4. At query time, the user's message is embedded, the top 5 matching chunks are retrieved, and they're injected into the system prompt before the chat response streams

---

## Payments

**Stripe + LemonSqueezy**

Both are fully wired for recurring subscriptions. You switch between them with a single environment variable (`PAYMENT_PROVIDER`). No code changes needed.

The Stripe webhook handler uses the current Basil-era API format. In older Stripe API versions, `current_period_end` and other billing dates were on the top-level `Subscription` object. They've since moved to the individual subscription item level. A lot of older boilerplate code reads from the old location and silently fails to update subscription status as a result. This one reads from the right place.

The e-commerce shop module uses a completely separate Stripe Checkout flow in `mode: "payment"` rather than `mode: "subscription"`. Both flows share the same `/api/webhooks/stripe` endpoint, which dispatches internally based on whether `metadata.orderId` or `metadata.userId` is present in the session.

LemonSqueezy doesn't have a "create portal session" API the way Stripe does. Instead, every subscription webhook from LemonSqueezy includes a signed customer portal URL, which Launchpad stores and surfaces on the billing page.

---

## Storage

**Cloudflare R2 (default) or AWS S3**

Configured via the `storage.provider` key in site-config.ts. R2 is the recommended default — no egress fees means file downloads from your application don't cost anything.

Uploads work via presigned URLs generated server-side. The browser uploads directly to R2 or S3; the file bytes never pass through your Next.js server. This matters for the Knowledge Base module where users might upload larger text files.

---

## Email

**Resend**

Chosen for its clean API and a genuinely useful free tier. All auth emails, contact form notifications, and order confirmations are pre-built using Resend's React Email SDK.

One specific thing worth knowing before you set it up: Resend's default testing sender address (`onboarding@resend.dev`) only delivers to the email address you used to create your Resend account. It will not deliver to other addresses — not your test users, not your own secondary email, not anyone else. This isn't a bug in Launchpad; it's an intentional Resend policy to prevent their testing infrastructure from being used for spam. Once you verify a domain in your Resend dashboard and set `RESEND_FROM_EMAIL` to an address on that domain, it delivers to everyone. The environment variables documentation covers exactly when and how to make this switch.

---

## Rate Limiting

**Upstash Redis + in-memory fallback**

Upstash Redis handles rate limiting in production. If `UPSTASH_REDIS_REST_URL` isn't set (which is normal in local development), the app automatically falls back to an in-memory sliding-window implementation. This means you're never running without rate limiting — local dev uses the simpler mechanism, production uses Redis.

The in-memory fallback doesn't share state across multiple server instances, so if you scale horizontally, you need Redis configured.

---

## Animation

**Framer Motion**

Used for entrance animations on landing page sections and scroll-triggered reveals on content. It's not used throughout the entire UI — just where motion adds something meaningful to the experience.

---

## Version reference

| Dependency | Version in use |
|---|---|
| Next.js | ^15.3.0 |
| React | ^19.0.0 |
| TypeScript | ^5.7.0 |
| Tailwind CSS | ^4.1.0 |
| Better Auth | ^1.3.0 |
| Drizzle ORM | ^0.45.2 |
| Vercel AI SDK | ^5.0.0 |
| @ai-sdk/react | ^2.0.0 |
| Stripe | ^18.0.0 |
| Resend | ^4.0.0 |
| Framer Motion | ^12.0.0 |
| Upstash Redis | ^1.34.0 |
