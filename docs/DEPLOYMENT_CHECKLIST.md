# Deployment Checklist

Work through this top-to-bottom before you share the URL with anyone. Skip sections for modules you haven't enabled.

---

## Environment

- [ ] All required environment variables are set in your hosting provider's dashboard (not just in `.env.local`, which doesn't get deployed)
- [ ] `NEXT_PUBLIC_APP_URL` matches your actual production domain, including `https://`
- [ ] `BETTER_AUTH_SECRET` is a different value from your dev environment — generate a fresh one for production
- [ ] `npm run launchpad:check` passes when run with production environment variables

---

## Database

- [ ] `CREATE EXTENSION IF NOT EXISTS vector;` run on production database (required if the AI Knowledge Base module is enabled)
- [ ] `npm run db:push` completed successfully against production database
- [ ] At least one test connection to the database works from within the production environment (not just from your local machine)

---

## Authentication

- [ ] Google OAuth: redirect URIs in Google Cloud Console point at your production domain, not `localhost`
- [ ] Google OAuth: app is **Published** (Audience → Publish app in Google Auth Platform) — if it's still in Testing mode, only accounts you've explicitly added as test users can sign in
- [ ] GitHub OAuth: callback URL in GitHub Developer Settings points at your production domain
- [ ] Test a full sign-up → email verification → sign-in cycle on the production URL before announcing it

---

## Payments

- [ ] Webhook endpoints in Stripe/LemonSqueezy dashboard point at the production URL
- [ ] Stripe/LemonSqueezy keys switched from test (`sk_test_...`) to live (`sk_live_...`)
- [ ] `STRIPE_WEBHOOK_SECRET` updated with the signing secret from the production webhook endpoint (it changes when you create a new endpoint)
- [ ] Completed one real test transaction end-to-end — checkout, webhook received, subscription status updated in database, billing page reflects the correct state

---

## Email

- [ ] Resend domain verified (Domains → Add Domain in your Resend dashboard)
- [ ] `RESEND_FROM_EMAIL` set to an address on the verified domain
- [ ] Sent yourself a test verification email from the production environment and confirmed it arrives in inbox, not spam

---

## Content and branding

- [ ] `src/user-control/site-config.ts` updated: `name`, `tagline`, `description`, `url`, and contact emails are your real values, not the placeholder defaults
- [ ] `/privacy` and `/terms` pages reviewed — these are structural templates and do not constitute legal advice. Replace the content with your actual policies before going live.

---

## Admin access

Promote your account to admin after registering on the production site:

```sql
UPDATE "user" SET role = 'admin' WHERE email = 'your@email.com';
```

Run this in your database's SQL console (or via `npm run db:studio`). Do this before testing the admin panel — the panel redirects non-admin users away, so you won't see it until your account has the role.

---

## Storage (if enabled)

- [ ] R2 or S3 bucket created and accessible from the production environment
- [ ] Presigned URL generation works (test by uploading a file through the dashboard on the live site)
- [ ] Bucket CORS settings allow requests from your production domain if you're uploading directly from the browser

---

## Final smoke test

Run through [QA_CHECKLIST.md](./QA_CHECKLIST.md) against your live URL. Every section that applies to your enabled modules should pass before you share the URL publicly.
