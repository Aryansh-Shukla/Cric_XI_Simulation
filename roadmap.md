# Run 3: Tournament Immersion

- [x] Add canonical-data-driven campaign analytics, storylines, qualification context, AI result feed, records, and recap.
- [x] Replace seeded champions with locally stored, score-ranked completed runs for wins and losses.
- [x] Verify completion recording, all five tournament formats, mobile layout, type safety, lint, and production build.

# Run 4: Final Polish and Release Readiness

- [x] Add and verify live Slow/Medium/Fast Match Centre playback without changing match outcomes.
- [x] Harden completed-run validation and algorithmically verify tournament progression across all five formats.
- [x] Align page metadata and confirm mobile presentation and public SEO assets.
- [x] Run typecheck, changed-file lint, production build, package audit, and targeted regression checks.

Run 4 snapshot (before V2.1): browser coverage was ODI-only, Test replay was not explicitly checked, full lint had legacy failures, and Zod 3 had a high advisory. The V2.1 follow-up below supersedes those findings.

# V2.1: Release Stabilisation and Final Verification

- [x] Upgrade Zod to patched 4.6.6 and patch development-only cross-spawn 7.1.0 and ws 8.23.0; production scan reports no known vulnerabilities and no critical/high package advisories remain.
- [x] Fix repository lint errors and exclude generated `.oj-cache`; full lint exits successfully with six existing Fast Refresh warnings.
- [x] Verify Test Match Centre's actual innings-only replay, pause/speed changes, innings progression, close/reopen, final result, and scorecard.
- [x] Complete browser campaigns in ODI World Cup, T20 World Cup, Champions Trophy, Franchise League, and Test; each recorded once in local Top Runs and rendered a campaign recap.
- [x] Verify limited-overs playback controls in all four formats and on the live production site; Fast is the default, and skip/scorecard paths work.
- [x] Re-run 125 deterministic campaigns, 501 match/10,658 snapshot checks, 15,000 draft integrity checks, and Top Runs malformed-data/deduplication checks.
- [x] Verify live production metadata, canonical URL, favicon, robots.txt, sitemap.xml, empty Top Runs state, and an ODI replay with no page errors or failed requests.

Remaining verification limits: two moderate minimatch advisories (GHSA-g3hv-75wg-m249 and GHSA-c859-jr93-m5j4) affect development tooling at 10.2.5; its parent requires ^10.2.2 while the first common fixed version is 11.0.8, so a major-version override would violate that range. Limited-overs browser campaigns ended by early elimination, so later knockout/bracket UI paths were not traversed; those structures remain covered by algorithmic audits. Production playback controls are live, but the Vercel deployment commit/build identifier was unavailable, so the exact deployed dependency lockfile cannot be confirmed. Build succeeds with non-fatal Vite/Nitro configuration warnings. Rain-interrupted and abandoned-match handling are unsupported and were not added.

# Official Branding & Freemium Monetisation Release (in progress)

- [ ] Integrate the supplied CRIC XI crest in the app, footer, favicon, and social-sharing metadata.
- [ ] Add account profiles and a server-backed allowance of two genuinely completed tournament runs.
- [ ] Add a ₹149 one-time Razorpay unlock, verified payment records, restore access, and modular conversion events.
- [ ] Verify desktop/mobile flows, preserve gameplay and history, run lint/typecheck/build, and do not deploy.
