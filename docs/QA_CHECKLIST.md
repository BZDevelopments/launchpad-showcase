# QA Checklist

Run this top-to-bottom after any setup to confirm everything actually
works — not just that pages load, but that the flows complete. Skip
sections for modules you haven't enabled.

## 0. Environment
- [ ] `npm run launchpad:check` passes (or shows only expected warnings for
      disabled modules)
- [ ] `npm run db:push` completes with `✓ Connected successfully` and no
      further errors
- [ ] `npm run dev` starts with no errors in the terminal

## 1. Public pages (no login required)
- [ ] `/` — loads, matches your chosen `siteType` (portfolio shows
      projects, ecommerce shows products, etc.)
- [ ] `/pricing` — loads (saas)
- [ ] `/docs` — loads
- [ ] `/blog` — loads, shows published posts or empty state (content)
- [ ] `/changelog` — loads
- [ ] `/privacy`, `/terms` — load
- [ ] `/contact` — loads (portfolio/agency/marketing)
- [ ] Nav links (`/#features`, `/#pricing`) work from every page, not
      just the homepage
- [ ] Dark mode toggle works and persists on reload

## 2. Authentication
- [ ] Register with email/password using the SAME email you signed up
      to Resend with → verification email arrives (if you haven't set
      RESEND_FROM_EMAIL with a verified domain yet, emails ONLY deliver to
      this address — see docs/ENVIRONMENT_VARIABLES.md)
- [ ] Click verification link → redirected to dashboard, marked verified
- [ ] Log out, log back in with email/password
- [ ] Wrong password shows "Incorrect email or password" (not a generic
      error, not a silent failure)
- [ ] "Forgot password" → email arrives → reset link works → can log in
      with new password
- [ ] Google sign-in works (after completing README's Google setup,
      including adding yourself as a test user)
- [ ] GitHub sign-in works
- [ ] Magic link sign-in works (if enabled)
- [ ] Visiting `/dashboard` while logged out redirects to `/login`
- [ ] Visiting `/login` while logged in redirects to `/dashboard`

## 3. Dashboard (core)
- [ ] Sidebar shows only the modules you enabled — no AI-only assumption
      if you disabled the ai module
- [ ] Dashboard home page stats reflect your enabled modules
- [ ] Disable a module (e.g. set `features.modules.ai` to `false`), restart
      the dev server, then try visiting its dashboard page by direct URL
      (e.g. `/dashboard/chat`) → confirm you get a 404, not a working page
- [ ] With that same module disabled, try POSTing to its API route
      directly (e.g. with `curl` or your browser's dev tools) → confirm a
      404 JSON response, not a successful write to the database
- [ ] Settings: update name, change password, both work
- [ ] Settings: account deletion sends confirmation email (don't
      actually confirm unless testing deletion)

## 4. AI module (if enabled)
- [ ] Chat: send a message, response streams token-by-token
- [ ] Chat: rate limit triggers after configured requests/minute
- [ ] Image Lab: generate an image, appears and downloads correctly
- [ ] Knowledge Base: create one, upload a `.txt` file, shows "Ready"
      status with a chunk count
- [ ] Knowledge Base: ask a question in the Chat tab, answer references
      the uploaded document

## 5. Billing (siteType: saas)
- [ ] Upgrade a plan → Stripe/LemonSqueezy checkout opens
- [ ] Complete test payment → subscription status updates on `/dashboard/billing`
- [ ] "Manage Billing" opens the correct customer portal
- [ ] Cancel subscription in portal → status reflects `cancelAtPeriodEnd`

## 6. Shop module (if enabled)
- [ ] Add a product from `/dashboard/products`
- [ ] Product appears on homepage and at `/shop/[slug]`
- [ ] Add to cart, adjust quantity, remove item — cart persists on reload
- [ ] Checkout with test card → order appears in `/dashboard/orders` as
      "paid"
- [ ] Inventory decrements after purchase (if inventory was set)
- [ ] Customer receives order confirmation email

## 7. Content module (if enabled)
- [ ] Write and publish a post from `/dashboard/posts`
- [ ] Post appears on `/blog` and at `/blog/[slug]`
- [ ] Unpublishing (toggle to draft) removes it from public `/blog`

## 8. Leads module (if enabled)
- [ ] Submit `/contact` form
- [ ] Submission appears in `/dashboard/leads`
- [ ] Admin notification email arrives
- [ ] Changing lead status in the dashboard persists on reload

## 9. Projects module (if enabled)
- [ ] Add a project from `/dashboard/projects`
- [ ] Appears on homepage (portfolio/agency) and at `/work/[slug]`
- [ ] Toggling "Published" off removes it from public pages
- [ ] Toggling "Featured" affects homepage ordering

## 10. Admin
- [ ] Non-admin account redirected away from `/admin`
- [ ] After promoting your account to `role = 'admin'` in the database,
      `/admin` loads and shows accurate stats

## 11. API health
- [ ] `/api/health` returns `{"status":"ok", ...}`

If every applicable box is checked, the build is genuinely working end
to end for your configuration — not just "the pages render."
