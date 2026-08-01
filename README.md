<div align="center">

# ⚡ Launchpad

### The full-stack Next.js starter for whatever you're building next.

**SaaS · Portfolio · Agency · E-commerce · Content · Marketing** — one codebase, six site types, controlled by a single setting.

[**Get Launchpad →**](#-get-launchpad) · [Live Demo](#-live-demo) · [Feature Tour](#-feature-tour) · [FAQ](#-faq)

</div>

---

## What is this repo?

This is the **public showcase** for Launchpad — a production-grade,
commercially licensed Next.js boilerplate. This repo contains
documentation, screenshots, and setup previews so you can evaluate it
before buying. **The full source code is delivered separately** after
purchase (private repo access or a direct download — see
[Get Launchpad](#-get-launchpad)).

---

## Why Launchpad

Most boilerplates pick one lane: a SaaS starter, or a portfolio theme, or
an e-commerce kit. You end up buying three different templates for three
different projects, relearning a new auth setup and a new payment
integration every time.

Launchpad is built differently. The hard, easy-to-get-wrong parts —
auth, billing, storage, email, rate limiting — are built once, correctly,
and shared across every project type. What changes is a single config
value:

```ts
// src/user-control/site-config.ts
siteType: "saas", // or "portfolio" | "agency" | "ecommerce" | "content" | "marketing"
```

Pick your type, toggle the dashboard modules you need, and you have a
real, working application — not a scaffold you have to finish building.

---

## 🎯 Who this is for

- **Indie hackers** launching a SaaS MVP who don't want to rebuild auth
  and Stripe billing for the fifth time
- **Freelancers/agencies** who need a portfolio or client site with a
  working contact-form-to-inbox pipeline, not just static HTML
- **Anyone selling products online** who wants real cart + checkout +
  order tracking without duct-taping together three plugins
- **Builders shipping an AI-powered product** who want streaming chat,
  image generation, and RAG wired up correctly from day one — verified
  against the current AI SDK v5 API, not a stale tutorial

---

## 🧩 Feature Tour

### One engine, six front doors

| Site Type | What you get on day one |
|---|---|
| 🚀 **SaaS** | Hero, pricing tiers, subscription billing, AI dashboard |
| 🎨 **Portfolio** | Work showcase, project case studies, no forced auth |
| 🏢 **Agency** | Services, case studies, lead-capturing contact form |
| 🛒 **E-commerce** | Product catalog, cart, one-time checkout, order history |
| ✍️ **Content** | Blog-first homepage, post editor, newsletter capture |
| 📣 **Marketing** | Single-page pitch, waitlist, zero auth required |

### The engine underneath (same for every type)

- **Authentication** — Better Auth: Email/Password, Google, GitHub, Magic
  Link, email verification, password reset, account deletion — all
  wired, not stubbed
- **Payments** — Stripe *and* LemonSqueezy for subscriptions, plus
  separate one-time-purchase checkout for the shop module
- **AI (optional module)** — Vercel AI SDK v5 streaming chat, image
  generation, and a real RAG pipeline (pgvector + chunking + embeddings)
- **Database** — PostgreSQL + Drizzle ORM, full relational schema across
  every module
- **Storage** — Cloudflare R2 or AWS S3, presigned uploads
- **Email** — Resend, with auth emails, contact notifications, and order
  confirmations already templated
- **Security** — rate limiting (Redis + in-memory fallback), CSP
  headers, CSRF protection, role-gated admin panel
- **Module-level access control** — disabled features are actually
  disabled (404'd at the middleware level), not just hidden from the nav

---

## 🖥️ Live Demo

> Replace this section with your actual deployed demo link(s) once live —
> e.g. one demo per site type, or a single demo with a type-switcher note.

- 🚀 SaaS demo: `https://repositories.bzdevelopments.me/launchpad`
- 🎨 Portfolio demo: `https://repositories.bzdevelopments.me/launchpad`
- 🛒 E-commerce demo: `https://repositories.bzdevelopments.me/launchpad`

*(Demo login: `demo@example.com` / `demo1234` — read-only where applicable)*

---

## 📸 Screenshots

> Add real screenshots to `/assets` and reference them here before publishing.

| Landing (SaaS) | Dashboard | AI Chat |
|---|---|---|
| ![landing](./assets/screenshot-landing.png) | ![dashboard](./assets/screenshot-dashboard.png) | ![chat](./assets/screenshot-chat.png) |

See [docs/FEATURES.md](./docs/FEATURES.md) for the full per-site-type
breakdown of exactly what's included versus what you'd still build
yourself.

---

## 🛠️ Tech Stack

Next.js 15 (App Router) · TypeScript (strict) · Tailwind CSS v4 ·
Better Auth · Drizzle ORM · PostgreSQL · Vercel AI SDK v5 · Stripe ·
LemonSqueezy · Resend · Upstash Redis · Cloudflare R2 / AWS S3 ·
Framer Motion

See [docs/TECH_STACK.md](./docs/TECH_STACK.md) for full version details
and why each choice was made.

---

## 💰 Get Launchpad

| | |
|---|---|
| **License** | Unlimited personal + client projects |
| **What you get** | Full source (94+ files), setup docs, QA checklist |
| **Support** | Setup docs cover Google/GitHub OAuth, Stripe/LemonSqueezy webhooks, DB pooling, and every gotcha found during real-world testing |

👉 **[Purchase / request access here]** — replace with your Gumroad,
Lemon Squeezy storefront, or DM/contact link.

---

## ❓ FAQ

*(See [docs/FAQ.md](./docs/FAQ.md) for the extended FAQ — licensing,
demo access, support, and more.)*

**Is this a SaaS template with extra pages bolted on, or a real
multi-purpose starter?**
Each site type has genuinely different homepage components and,
where needed, its own database tables and CRUD routes (products/orders
for e-commerce, posts for a blog, leads for a contact form). Nothing is
a reskinned SaaS demo.

**Do I need to know all six site types to use one?**
No — you pick one `siteType`, and only that type's pages and dashboard
modules are active. Everything else stays dormant.

**What if I disable a module — is it really gone?**
Yes. Disabled modules are blocked at the middleware level (page routes
and API routes both return 404), not just hidden from navigation.

**Which AI models does it support?**
OpenAI, Anthropic, and Google via a single provider switch in config.
Image generation uses OpenAI's current model. Embeddings for the
Knowledge Base/RAG feature use OpenAI's embedding model.

**Do I need to already own a domain to test emails?**
No — Resend's default testing address works immediately for your own
inbox. The docs explain exactly when and how to verify a real domain
before onboarding real users.

**Is there a free trial or a demo I can click through first?**
See [Live Demo](#-live-demo) above.

---

<div align="center">

**[⬆ Back to top](#-launchpad)**

</div>
