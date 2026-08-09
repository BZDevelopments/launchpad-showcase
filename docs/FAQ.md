# Frequently Asked Questions

---

**Is this open source?**

No. Launchpad is a commercially licensed boilerplate. This showcase repository is public so you can review the architecture, documentation, and feature breakdown before purchasing. The full source code is delivered via private repository access after purchase.

---

**What does the license actually allow?**

One purchase, unlimited projects. You can use Launchpad as the foundation for as many sites as you want — your own products, client sites, internal tools, anything. The restriction is that you cannot redistribute or resell the source code itself as a boilerplate or starter kit.

---

**Can I use this for client work?**

Yes. That's one of the main use cases. You can build a client's site on top of Launchpad, deliver it, and move on to the next project with the same foundation. The client gets the site; the code is yours to use as a starting point again.

---

**Do I have to use all six site types? Can I just use one?**

You pick one. Set `siteType` to whatever you're building, and only that type's pages and dashboard modules are active. The code for the other five types doesn't render, doesn't add routes, and doesn't affect your bundle.

---

**Is this actually different from a free Next.js template on GitHub?**

Free starters usually cover one concern — a landing page, or basic auth, or a Stripe integration — and leave the rest to you. What takes time is assembling those pieces and getting them to work together correctly. Launchpad ships auth, billing, storage, email, rate limiting, and AI all integrated with each other, plus six different front-end configurations, all in a codebase that actually builds and runs.

---

**Which database providers work?**

Any standard PostgreSQL instance. Neon, Supabase, and Railway all have free tiers and work without any changes to the codebase. The documentation covers the specific pooled vs. direct connection distinction that causes silent failures on Supabase and Neon.

---

**Does it come with hosting?**

No — you deploy it yourself. The docs cover Vercel (recommended for Next.js) and Railway. Since it's standard Next.js, it runs anywhere that can host a Node.js application.

---

**What if I need a feature that isn't included?**

The codebase is yours to modify. The module system is designed to be extended — the `AGENTS.md` file in the root of the delivered source includes a step-by-step guide for adding a new module (tables, API routes, dashboard page, sidebar entry, middleware protection). It's not a black box.

---

**Which AI models does it support?**

The chat interface supports OpenAI, Anthropic, and Google — you switch between them with a single config value. The default is `gpt-4o-mini`. Image generation uses OpenAI's image model regardless of which chat provider you've selected. Embeddings for the Knowledge Base also always use OpenAI.

---

**Do I need Redis?**

No, not for local development or simple single-server deployments. If `UPSTASH_REDIS_REST_URL` isn't set, the app automatically uses an in-memory rate limiter. You only need Redis if you're running multiple server instances in production (where in-memory state doesn't share across processes).

---

**What happens if I disable a module — is it really disabled?**

Yes. Disabled modules are blocked at the middleware level. The dashboard page route returns 404. The API routes return 404. It's not just a hidden link — the routes genuinely don't exist while the module is off.

---

**Can I switch site types later?**

Yes. `siteType` only controls which components render and which dashboard modules appear. Your data isn't affected. If you start as `"marketing"` and later switch to `"saas"`, the waitlist table and your existing data stay in place — you just get different pages active.

---

**What does "verified against AI SDK v5" mean?**

The AI SDK releases breaking changes between major versions. The streaming chat in Launchpad uses the v5 message format (`UIMessage` with typed `parts`, `DefaultChatTransport`, `toUIMessageStreamResponse()`). This is different from the v4 API that most tutorials and older boilerplates still reference. The implementation here was written against and tested with the current v5 API.

---

**Is there a demo?**

The interactive demo is available at [bzdevelopments.me](https://bzdevelopments.me). You can change the site type, site name, primary color, and module toggles and see how the preview updates in real time.

---

**Are updates included?**

Yes. Purchase includes access to the private repository, which receives dependency updates, bug fixes, and compatibility updates going forward.

---

**What's the support situation?**

The setup documentation covers every major configuration step in detail — OAuth setup, Stripe webhook configuration, Resend domain verification, database connection pooling, and a full QA checklist for verifying every module works end-to-end. If you get stuck on something the docs cover, re-reading the specific section usually surfaces the issue. For anything beyond that, reach out via [bzdevelopments.me](https://bzdevelopments.me).
