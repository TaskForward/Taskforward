# SIMPLIFY Digital Starter — Prototype and next steps

## What is included
- `index.html`: responsive browser prototype for SIMPLIFY.
- Dashboard, Bills & Budget, Home, Vehicles, Subscriptions, and Assistant demo.
- Add/remove records in each tracker.
- Data is saved in the current browser using localStorage.

## Important prototype limitations
This is a functional front-end demo, not a live multi-customer SaaS product:
- No customer login or cloud database.
- No real AI API connection; the assistant uses sample responses.
- No Stripe subscription checkout or billing.
- Browser data is stored locally on the device and is not synced between devices.
- No native iOS or Android app-store package.

Do not enter sensitive personal, financial, medical, or identity information into this demo.

## Recommended low-cost production architecture
1. Front end: keep the responsive web app; deploy to a static host such as Vercel.
2. Accounts and cloud data: Supabase Auth + Postgres with row-level security.
3. Payments: Stripe Billing / Checkout; use webhook events to activate and cancel subscriptions.
4. AI: OpenAI API called only from a secure server-side function; never expose API keys in browser code.
5. Email: transactional email provider for receipts, reminders and account notices.
6. Mobile: launch as a mobile-friendly web app / PWA first. Consider native wrappers or separate apps after demand is proven.

## Suggested build order
1. Register a legally cleared brand/domain and create business email.
2. Create Supabase project; configure authentication and per-user data access.
3. Replace localStorage with authenticated database tables.
4. Add server-side AI endpoint with rate limits and usage caps.
5. Add Stripe test-mode checkout and webhook handling.
6. Add subscription gating and customer billing portal.
7. Add privacy policy, terms, deletion/export flows, backups and monitoring.
8. Test with 10–20 invited users before public launch.
9. Publish web app; evaluate native app-store distribution after paid retention is demonstrated.

## Budget ceiling: $500
Treat these as spending caps, not vendor quotes:
- Domain + business email: $30–$60
- Hosting: $0 initially on a free tier
- Database/auth: $0 initially on a free tier
- AI API test usage: $25–$50 cap
- Payment setup: typically no large fixed setup fee; transaction fees apply
- Privacy/terms review or professional consultation: $150–$250
- App-store fees if/when submitting native apps: reserve separately; avoid this in the first launch
- Contingency: keep at least $100 unspent

Do not spend on paid ads until the app is tested and customers demonstrate willingness to pay.

## Subscription proposal
- Basic: $4.99/month — dashboard, reminders, core trackers.
- Plus: $9.99/month — all six sections and a capped AI allowance.
- Family: $14.99/month — multiple household profiles (only after permissions and data separation are implemented).

The current prototype does not collect payments. Publish prices only after Stripe, tax handling, cancellation, refunds and account entitlements are tested.

## Security and trust requirements
- Never store bank passwords, payment-card details, government ID numbers or medical records.
- Use row-level security and least-privilege access.
- Keep AI keys server-side.
- Ask permission before sending messages or taking consequential actions.
- Provide account export and deletion.
- Publish clear privacy and retention policies.
- Use human review for disputes, refunds, security incidents and sensitive support cases.
