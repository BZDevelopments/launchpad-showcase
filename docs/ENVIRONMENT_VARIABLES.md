# Environment Variables

Copy `.env.example` to `.env.local` and fill in what applies to your configuration. The `npm run launchpad:check` command will validate your setup and tell you what's missing before you try to start the server.

---

## Always required

These four variables are needed regardless of which site type or modules you're using.

| Variable | What it's for |
|---|---|
| `NEXT_PUBLIC_APP_URL` | The full URL the app is running at, including protocol. In dev: `http://localhost:3000`. In production: `https://yourdomain.com`. This is used to build OAuth callback URLs and email links server-side — if it doesn't match what you're actually visiting, auth callbacks will fail. |
| `DATABASE_URL` | Your PostgreSQL connection string. On Supabase or Neon, use the **pooled** connection string (Supabase port 6543, Neon pooler URL). |
| `DIRECT_URL` | A direct (non-pooled) connection to the same database. Used only by `drizzle-kit` during schema operations (`db:push`, `db:generate`, `db:studio`). If your host doesn't provide a separate direct URL, you can use the same string as `DATABASE_URL`. |
| `BETTER_AUTH_SECRET` | A random 32+ character string used to sign and encrypt session tokens. Generate one with: `node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"` |

### Why two database URLs?

Pooled connections (Supabase's Supavisor, Neon's connection pooler) are designed for many short-lived connections from a serverless environment — exactly what your running application needs. But `drizzle-kit` needs to introspect your database schema in a way that isn't compatible with connection poolers. If you point `drizzle-kit` at a pooled connection, it either hangs or fails with a confusing error. Use the direct connection URL for `DIRECT_URL` and the pooled URL for `DATABASE_URL`.

On Supabase specifically: the pooled URL uses port `6543`, and the direct connection uses port `5432` on the same hostname. On Neon: they're different URLs entirely.

---

## OAuth providers

Both are optional — you can use email/password or magic link without either.

| Variable | How to get it |
|---|---|
| `GOOGLE_CLIENT_ID` | Google Cloud Console → Google Auth Platform → Clients. Create an OAuth client for "Web application". |
| `GOOGLE_CLIENT_SECRET` | Same place as above. |
| `GITHUB_CLIENT_ID` | GitHub Settings → Developer settings → OAuth Apps → New OAuth App. |
| `GITHUB_CLIENT_SECRET` | Same place, click "Generate a new client secret". |

**Redirect URIs to configure:**

- Google: `{NEXT_PUBLIC_APP_URL}/api/auth/callback/google`
- GitHub: `{NEXT_PUBLIC_APP_URL}/api/auth/callback/github`

These must be set exactly — including `http` vs `https` and port numbers. Any mismatch produces a redirect_uri_mismatch error from the provider.

**Google-specific:** After creating your OAuth client, you also need to add yourself as a test user in the Audience tab before any Google account can sign in. New apps start in Testing mode, which only allows explicitly listed test accounts. You won't get a clear error message if you skip this — Google will just show a generic "access_denied" screen.

---

## AI module

Only needed when `features.modules.ai` is `true`.

| Variable | When required |
|---|---|
| `OPENAI_API_KEY` | When `ai.defaultProvider` is `"openai"` (the default), or when the Knowledge Base module is enabled. Embeddings always use OpenAI regardless of which chat provider you've selected. Image generation also always uses OpenAI. |
| `ANTHROPIC_API_KEY` | When `ai.defaultProvider` is `"anthropic"`. |
| `GOOGLE_GENERATIVE_AI_API_KEY` | When `ai.defaultProvider` is `"google"`. Note the exact variable name — it's not `GOOGLE_AI_API_KEY`. |

---

## Payments

Only needed when `siteType` is `"saas"` or `features.modules.shop` is `true`.

See [PAYMENT_SETUP.md](./PAYMENT_SETUP.md) for the full setup walkthrough. Short version:

| Variable | What it's for |
|---|---|
| `PAYMENT_PROVIDER` | Either `stripe` or `lemonsqueezy`. Defaults to `stripe` if not set. |
| `STRIPE_SECRET_KEY` | Your Stripe secret key (`sk_test_...` for test mode, `sk_live_...` for production). |
| `STRIPE_WEBHOOK_SECRET` | The signing secret for your Stripe webhook endpoint. Obtained from the Stripe dashboard when you create the webhook. |
| `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` | Your Stripe publishable key (`pk_test_...` or `pk_live_...`). |
| `STRIPE_PRO_MONTHLY_PRICE_ID` | Price ID for the Pro plan, monthly billing. |
| `STRIPE_PRO_YEARLY_PRICE_ID` | Price ID for the Pro plan, yearly billing. |
| `STRIPE_PRO_PRODUCT_ID` | Product ID for the Pro plan. |
| `STRIPE_TEAM_MONTHLY_PRICE_ID` | Price ID for the Team plan, monthly billing. |
| `STRIPE_TEAM_YEARLY_PRICE_ID` | Price ID for the Team plan, yearly billing. |
| `STRIPE_TEAM_PRODUCT_ID` | Product ID for the Team plan. |

For LemonSqueezy (if using that instead):

| Variable | What it's for |
|---|---|
| `LS_API_KEY` | Your LemonSqueezy API key. |
| `LS_STORE_ID` | Your store ID from the LemonSqueezy dashboard. |
| `LS_WEBHOOK_SECRET` | The signing secret for your LemonSqueezy webhook. |
| `LS_PRO_MONTHLY_VARIANT_ID` | Variant ID for the Pro plan, monthly. |
| `LS_PRO_YEARLY_VARIANT_ID` | Variant ID for the Pro plan, yearly. |
| `LS_PRO_PRODUCT_ID` | Product ID for the Pro plan. |
| `LS_TEAM_MONTHLY_VARIANT_ID` | Variant ID for the Team plan, monthly. |
| `LS_TEAM_YEARLY_VARIANT_ID` | Variant ID for the Team plan, yearly. |
| `LS_TEAM_PRODUCT_ID` | Product ID for the Team plan. |

---

## Storage

Only needed for the Knowledge Base module or any feature that involves file uploads.

**Cloudflare R2** (recommended — no egress fees):

| Variable | What it's for |
|---|---|
| `R2_ACCOUNT_ID` | Your Cloudflare account ID, found in the Cloudflare dashboard sidebar. |
| `R2_ACCESS_KEY_ID` | R2 access key. Create one in Cloudflare → R2 → Manage R2 API Tokens. |
| `R2_SECRET_ACCESS_KEY` | The secret half of that access key pair. |
| `STORAGE_BUCKET_NAME` | The name of your R2 bucket. Defaults to `launchpad-uploads` if not set. |

Also set `storage.provider: "r2"` in `src/user-control/site-config.ts`.

**AWS S3** (alternative):

| Variable | What it's for |
|---|---|
| `AWS_ACCESS_KEY_ID` | AWS IAM access key with S3 read/write permissions. |
| `AWS_SECRET_ACCESS_KEY` | The secret access key for that IAM user. |
| `AWS_REGION` | The region your bucket is in, e.g. `us-east-1`. |

Also set `storage.provider: "s3"` in `src/user-control/site-config.ts`.

---

## Email

| Variable | What it's for |
|---|---|
| `RESEND_API_KEY` | Your Resend API key. Required for verification emails, password reset, magic links, account deletion confirmation, contact form notifications, and order confirmations. |
| `RESEND_FROM_EMAIL` | The sender address for outgoing mail. Leave this empty and the app uses Resend's built-in `onboarding@resend.dev` address — but read the note below. |

**Important note about `RESEND_FROM_EMAIL`:**

When you leave `RESEND_FROM_EMAIL` unset, Resend sends from `onboarding@resend.dev`. This works with zero setup, but Resend only delivers mail from this address to the specific email you used to sign up for Resend. Any other recipient — including your own secondary email addresses, or any user you're testing with — will not receive these emails. It's not a bug in the app. It's how Resend prevents their testing infrastructure from being used for spam.

If you're only testing with your own account and you're signed into Resend with that same email, this is fine. But the moment you want to test with a second person, or ship to real users, you need to:

1. Go to your Resend dashboard → Domains → Add Domain
2. Add the DNS records Resend gives you at your registrar
3. Wait for DNS verification (usually a few minutes, occasionally a few hours)
4. Set `RESEND_FROM_EMAIL` to an address on that verified domain, e.g. `noreply@yourdomain.com`

---

## Rate limiting

| Variable | What it's for |
|---|---|
| `UPSTASH_REDIS_REST_URL` | The REST URL for your Upstash Redis database. |
| `UPSTASH_REDIS_REST_TOKEN` | The REST token for that same database. |

Both are optional in local development. If they're not set, the app falls back to an in-memory sliding-window rate limiter automatically. The in-memory fallback works correctly for single-process setups (local dev, single-server deployments) but doesn't share state across multiple instances. Use Upstash if you're running multiple server processes in production.

---

## Analytics

| Variable | What it's for |
|---|---|
| `NEXT_PUBLIC_POSTHOG_KEY` | Your PostHog project API key. Optional — PostHog is only active when this is set. |

---

## Quick validation

After filling in your values, run:

```bash
npm run launchpad:check
```

This checks connectivity and required values before you start the server, so you get a clear message about what's wrong rather than a cryptic runtime error.
