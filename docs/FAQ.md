# Frequently Asked Questions

### Is this open source?

No. This is a commercially licensed template. This showcase repo is
public for evaluation; the full source is delivered after purchase.

### What license do I get?

Unlimited use in personal and client projects. Redistribution or resale
of the source code itself is not permitted. Full terms are included with
purchase.

### Can I use this for a client project and re-theme it completely?

Yes — that's exactly the intended use. Rebrand, retheme, and ship it as
the client's product freely under the license.

### How is this different from a free Next.js starter on GitHub?

Free starters usually cover one concern (auth, or a landing page) and
leave you to integrate the rest. Launchpad ships auth + billing + AI +
storage + email + rate limiting already integrated and tested together,
plus six different front-end layouts controlled by one config value, so
you're not assembling five separate templates into something coherent.

### Do I need to know all six site types, or can I just use one?

Just pick one. The other five site types' components simply don't
render — no dead code to clean up, no unused dependencies added to your
bundle for the ones you don't use.

### What database do I need?

Any standard PostgreSQL instance. Free tiers on Neon, Supabase, or
Railway all work. Full setup docs included.

### Does this include hosting or a domain?

No — you deploy it yourself (Vercel is documented, but any Node.js host
works). This is source code, not a hosted service.

### What if I get stuck during setup?

The included docs cover the setup steps in detail — Google/GitHub OAuth
console configuration (including the specific "add yourself as a test
user" step that trips up most people), Stripe/LemonSqueezy webhook
setup, database connection pooling gotchas on Supabase/Neon, and a full
manual QA checklist to verify everything works end-to-end before you
launch.

### Does it support [some other database/auth provider/payment processor]?

Not out of the box. The architecture (Drizzle ORM, Better Auth's plugin
system, a dedicated payments engine module) is built to make swapping
providers realistic, but that's development work you'd do yourself.

### Is there a demo I can try before buying?

See the [Live Demo](../README.md#-live-demo) section in the main README.

### How often is this updated?

Check this repo's commit history / releases for the latest update
cadence and changelog.
