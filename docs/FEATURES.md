# Features by site type

This page answers the question every developer asks before buying a boilerplate: "What does it actually give me, and what would I still need to build?"

---

## `siteType: "saas"`

The default. Suited for any subscription product — whether that's an AI tool, a utility, a productivity app, or something else entirely.

**What's included:**

- **Landing page** — Hero section, feature grid, pricing tiers with a monthly/yearly billing toggle, social proof section, and CTA. All content is pulled from your config, not hardcoded.
- **Subscription billing** — Complete checkout flow for both Stripe and LemonSqueezy. Webhook handlers that update subscription status in real time. A customer billing portal link that opens the provider's hosted portal page.
- **User dashboard** — Sidebar navigation that shows only the modules you've enabled. Stats cards on the dashboard home that reflect your active configuration.
- **AI module (optional)** — Streaming chat interface, image generation canvas using OpenAI's image model, and a Knowledge Base manager where users upload documents that get chunked, embedded, and made searchable via pgvector.
- **Admin panel** — A separate `/admin` route gated to `role = "admin"` accounts. Shows user list, module stats, and site-wide activity.

**What you'd build on top:**
Your actual product. The AI module gives you the infrastructure for an AI SaaS, but "the thing users are paying for" is yours to build. If it's not AI-shaped, delete the AI module folder and build your core feature where the dashboard placeholder currently is.

---

## `siteType: "portfolio"`

For individuals or small studios who want to present their work with a real backend, not a static site.

**What's included:**

- **Homepage** — Work grid that renders directly from the `projects` database table. No dummy data, no JSON file to maintain — you manage projects through your dashboard.
- **Project pages** (`/work/[slug]`) — Detail pages with cover image, tag list, Markdown body, and optional external link.
- **Contact form** — Saves to the `leads` database table and sends an email notification to the configured admin address via Resend.
- **No forced auth for visitors** — The public site is fully accessible without a login prompt.

**What you'd build on top:**
A bio or about section with your specific background. Anything beyond a standard project/case study format — testimonials, a downloadable CV, etc.

---

## `siteType: "agency"`

For client services businesses that want a credible public presence and a way to manage incoming leads.

**What's included:**

- **Homepage** — Services presentation, case studies grid (from the `projects` table), and a prominent CTA that drives visitors to the contact page.
- **Contact form → Leads inbox pipeline** — When a visitor submits the contact form, it creates a lead record and sends an email notification. Inside the dashboard, a Leads tab shows all submissions with status fields (`New`, `Contacted`, `Closed`).
- **Case study pages** — Same `/work/[slug]` routing as portfolio, with Markdown body and tag support.

**What you'd build on top:**
Service pricing tables, team member profiles, any sector-specific content. If lead volume gets serious, you'd eventually integrate a real CRM — the leads inbox is a first-inbox, not a sales pipeline.

---

## `siteType: "ecommerce"`

For selling digital or physical goods with a real checkout, not just a Stripe payment link.

**What's included:**

- **Product catalog** — Grid of products managed from the dashboard (`/dashboard/products`). Name, price, description, cover image, inventory count.
- **Product pages** (`/shop/[slug]`) — Detail page with add-to-cart.
- **Shopping cart** — Client-side state managed via a custom React hook, persisted in localStorage so it survives page reloads.
- **Stripe checkout** — One-time payment Stripe Checkout session (separate flow from the SaaS subscription billing). Inventory decrements automatically when a webhook confirms payment.
- **Order history** — Users see their past orders in their account. Dashboard shows all orders with status tracking.
- **Order confirmation email** — Sent via Resend when a purchase completes.

**What you'd build on top:**
Shipping and tax calculation. Multi-currency pricing. Physical fulfillment (connecting to Shippo, EasyPost, or similar). High-SKU inventory management. The built-in system handles a focused product catalog well; for hundreds of SKUs with variants, you'd want to extend it.

---

## `siteType: "content"`

For publication-first sites where the writing is the product.

**What's included:**

- **Homepage** — Recent posts listed in reverse chronological order, loaded directly from the `posts` table.
- **Article pages** (`/blog/[slug]`) — Clean reading layout with Markdown rendering, cover image, and publication date.
- **Dashboard post editor** — Markdown editor with draft and published states. Drafts don't appear on the public site until published.
- **Waitlist/newsletter capture** — Email capture form on the homepage that saves to the `waitlist` table.

**What you'd build on top:**
Categories, tags, and filtering. An RSS feed. A comment system. A CMS-style editor if you need something richer than a Markdown textarea.

---

## `siteType: "marketing"`

For pre-launch landing pages where the goal is collecting emails before you've built anything else.

**What's included:**

- **Single-page layout** — Hero section, feature highlights, and a waitlist capture form. Minimal chrome, maximum focus on the call to action.
- **Waitlist database** — Submissions are stored in the `waitlist` table with email, referral source, and timestamp.
- **No auth requirement** — No login flows are active for visitors, keeping the page fast and friction-free.

**What you'd build on top:**
Your specific product copy. Mockup visuals. Anything beyond the structural layout. This type intentionally ships the least — it's a starting point for a pre-launch page, not a finished one.

---

## Shared across every site type

These are present and functional regardless of which `siteType` you choose:

| Feature | Notes |
|---|---|
| Authentication | Email/Password, Google, GitHub, Magic Link — all four work out of the box |
| Email verification | Required before accessing the dashboard (configurable) |
| Password reset | Full email flow, not a placeholder |
| Account deletion | Email-confirmed deletion, not a bare button that just removes the record |
| Dark mode | Full light/dark theme with a toggle, persists across sessions via `next-themes` |
| Security headers | CSP, X-Frame-Options, HSTS configured in `next.config.ts` |
| Rate limiting | Upstash Redis for production, automatic in-memory fallback for local dev |
| Admin panel | Role-gated to `admin` users. Shows stats and user management. |
| Module isolation | Disabled modules return 404 at the middleware level — both page routes and API routes |
