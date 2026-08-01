# Feature Breakdown by Site Type

Pick your siteType, then see exactly what's included versus what
you'd need to build yourself.

## Saas

**Included:**
- Landing page: hero, feature grid, pricing tiers (monthly/yearly toggle), social proof, CTA
- Subscription billing (Stripe or LemonSqueezy) - checkout, customer portal, webhook-driven status sync
- Dashboard with plan-aware stat cards
- Optional AI module: streaming chat, image generation, RAG knowledge base
- Admin panel: user list, role gating, module-aware stats

**You'd still need to build:** your actual core product feature (the
thing people are paying for), unless it's AI-shaped, in which case the
AI module may already be most of it.

## Portfolio

**Included:**
- Work/project grid homepage pulled live from your database
- Case study detail pages (/work/[slug]) with Markdown body, tags,
  external link
- Contact page wired to a real backend (saves to DB, emails you)
- No forced authentication for visitors

**You'd still need to build:** anything beyond a standard project
showcase - e.g. testimonials, a resume/CV page.

## Agency

**Included:**
- Services section, case studies grid, lead-generation contact form
- Leads inbox in the dashboard with status tracking (New -> Contacted ->
  Closed)
- Admin email notification on every submission

**You'd still need to build:** a full CRM if leads volume gets serious -
this is a lightweight inbox, not a sales pipeline tool.

## Ecommerce

**Included:**
- Product catalog (dashboard CRUD: name, price, inventory, image)
- Public product grid + detail pages
- Client-side cart (persists across page loads)
- One-time Stripe checkout (separate from subscription billing)
- Order history in the dashboard, inventory auto-decrements on purchase
- Order confirmation emails

**You'd still need to build:** shipping/tax calculation, multi-currency,
subscriptions-for-physical-goods, or a full inventory management system
for high-SKU catalogs.

## Content

**Included:**
- Blog-first homepage, post list, post detail pages
- Dashboard post editor (Markdown, draft/publish states)
- Newsletter-style waitlist capture

**You'd still need to build:** categories/tags, comments, RSS feed, or a
CMS-style editor if you need one beyond a Markdown textarea.

## Marketing

**Included:**
- Single-page pitch layout, waitlist capture, feature/stat sections
- Zero required authentication

**You'd still need to build:** anything beyond a pre-launch capture
page - this type intentionally ships the least.

---

## Shared across every type

| Feature | Notes |
|---|---|
| Auth | Email/password, Google, GitHub, Magic Link, verification, reset, deletion |
| Dark mode | Full theme toggle, persists across sessions |
| Security headers | CSP, X-Frame-Options, HSTS, etc. |
| Rate limiting | Redis-backed, in-memory fallback |
| Admin panel | Role-gated, shows stats relevant to your enabled modules |
| Module isolation | Disabled modules 404 at the middleware level - not just hidden UI |
