# CRIC XI Branding & Freemium Release

## Scope

- Add the supplied crest as the official brand mark across the landing page, navigation, footer, favicon, and social-sharing image while preserving its original proportions and colours.
- Add two free completed tournament runs per account, followed by the requested ₹149 one-time unlimited-access offer.
- Keep the tournament engines, drafting, progression, scorecards, Match Centre, and existing local Top Runs history intact. Do not deploy.

## Implementation

1. Copy the original crest to `public/cric-xi-logo.png`; derive a padded square favicon from that image. Add a shared branded header, landing-page and footer marks, and Vercel-hosted Open Graph/Twitter image metadata.
2. Enable Lovable Cloud for account sign-in and persistent records. Add a minimal profile (`display_name`, optional `avatar_url`), user-owned trial/run history, and purchase ledger with restrictive row-level policies. Keep existing browser history; add account history rather than replacing it.
3. Require sign-in when a user is ready to start a tournament, after drafting. Create a server-owned run record and seed at the existing “Simulate Tournament” action. Do not count a draft, a started-but-abandoned run, or a screen visit. On completion, replay the submitted run inputs with the existing deterministic engine on the server and record it once only when the canonical state reaches `complete`—including elimination and championship outcomes. Enforce the two-run limit from persistent account records; paid accounts bypass it.
4. Show the quiet remaining-run indicator. After run one, show the requested Continue message. After run two, reveal the premium unlock screen only after the outcome is complete, with the ₹149 offer and a full tournament-history action. Never interrupt an active tournament or simulate a successful payment when credentials are absent.
5. Add a one-time Razorpay checkout, server-side Checkout signature verification, payment-status/amount confirmation, signed webhook handling, idempotent purchase updates, and account-based restoration. Grant unlimited access only to a verified ₹149 INR payment. Emit the requested conversion events through a small analytics module; success/revenue events fire only after verification.

## Technical details

- **Production target:** Keep the existing Vercel site as production. The source currently defaults to Cloudflare for Lovable builds; configure the existing Nitro wrapper for Vercel self-host builds without changing the app’s gameplay or Lovable preview target. TanStack Start server functions handle signed-in app operations; a public server route handles Razorpay webhooks.
- **Persistent data:** Lovable Cloud supplies authentication and the database. Profiles are separate from trial and payment records. Browser code can read only the signed-in user’s rows; server-only writes validate the signed-in user, and the public webhook verifies its signature before privileged access.
- **Credentials:** Keep Razorpay key secret, webhook secret, and database service key server-only. Since Vercel is the production host, these values must be added to Vercel’s environment settings; they are not available in this repository or chat. Missing credentials produce a clear unavailable state, never a fake paid state.
- **Verification:** Add deterministic checks for the exact two-run rule, completion-only counting, duplicate completion, paid bypass, and ₹149 amount. Run the existing tournament audits, lint, typecheck, production build, and desktop/mobile browser checks. Report any sign-in or live-payment path that cannot be exercised without owner credentials.

## Not included

- No changes to player selection, match simulation rules, tournament format/progression, or existing saved history.
- No subscriptions, automatic charges, fake payments, or automatic publishing/deployment.

## Owner setup after implementation

- Approve Lovable Cloud activation for account, profile, and purchase persistence.
- Add Cloud client/server configuration and Razorpay key ID, key secret, and webhook secret to the Vercel environment; configure the Razorpay webhook URL and publish from the owner’s Vercel account.
- Confirm the Vercel production URL used for the webhook and social image if it differs from `https://cric-xi-simulation.vercel.app/`.