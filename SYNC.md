# Keeping the app and website in sync
The **site is now the single source of truth** for the Privacy Policy and Terms
(2026-10-21): the app links out to these pages instead of maintaining its own
copies.

1. Edit `legal/privacy.md` or `legal/terms.md`.
2. Bump `policyVersion` and `effectiveDate` in `site.config.json`.
3. Run `node build.js --strict`.
4. Deploy `site/`. That is the whole sync — the app picks the policies up
   automatically once `LEGAL_BASE_URL` is set (see below). **There is no copy
   step and no second place to edit.**

## The app side
- Since 2026-11-14 the app's cloud backup runs through `habitgate-backup-worker/`
  (Cloudflare Worker + R2) — Cloudflare is therefore named as a processor on this
  site (privacy, terms) and the old 30-day backup-retention claim is gone:
  backups persist until account deletion, which purges them first (Worker README:
  explicit DELETE only, no auto-purge).
- `solo-leveling-dashboard/lib/legal-external.ts` holds `LEGAL_BASE_URL` — set
  to **https://habitgate.pages.dev** since 2026-10-24, so the Settings footer
  and the paywall footer open `<site>/privacy/`, `<site>/terms/` and
  `<site>/subscriptions/` in the system browser. `docs/legal/` is now only the
  offline fallback plus the companion web build's `/legal/*` pages:
  - `legal/embed/privacy.md` -> `solo-leveling-dashboard/docs/legal/privacy-policy.md`
  - `legal/embed/terms.md`   -> `solo-leveling-dashboard/docs/legal/terms.md`
  - Absolute folder: `e:\solo-levelling\solo-leveling-dashboard\docs\legal\`
  - `scripts/copy-legal.mjs` mirrors `docs/legal/` -> `public/legal/` on every
    `npm run dev` / `npm run build`; the in-app viewer
    (`components/hud/legal-screen.tsx:19-23`) fetches
    `legal/privacy-policy.md` / `legal/terms.md`. Edit `docs/legal/`, never
    `public/legal/` (it is a generated copy).
- `subscriptions` is mirrored too since 2026-10-27 (BUG-06): the site builds
  `legal/subscriptions.md` to `/subscriptions/`, links it in the footer, and
  the paywall's "Subscription & Purchases" link opens it
  (`SITE_PATH.subscriptions` in `lib/legal-external.ts`). Edit this copy and
  `solo-leveling-dashboard/docs/legal/subscriptions.md` together — the bundled
  one is the offline fallback.
- The signup consent line (under the "Initialize" CTA) also follows this rule:
  site first, bundled viewer as the fallback (`useLegalDoc()` in
  `lib/legal-external.ts`; rendered in `app/(auth)/onboarding/page.tsx` and
  passed `handleOpenLegal` in the `app/page.tsx` overlay).

## Parity (only matters for the offline fallback)
The parity check still works: `node build.js --check privacy=<app copy of
privacy.md> terms=<app copy of terms.md>` prints both sha256 values and exits
non-zero on mismatch (`legal/policy-version.json` holds the hashes). The
app-side paths are `solo-leveling-dashboard/docs/legal/privacy-policy.md` and
`.../terms.md`. Current state: **OK (byte-copied 2026-11-15)** — the last
CONFIRM item resolved 2026-10-22, so the app's fallback copies are now
byte-copies of `legal/embed/*.md` (privacy and terms; parity check passes),
which also retired their stale claims (Vercel analytics, the pre-Worker
backup story). From here, re-copy the embeds and re-run the check on every
page change — with the site live this is cosmetic, since the app opens these
pages directly and the fallback only shows with no network.

**Suggestion only (not implemented):** record accepted version, and ask again
when it changes materially.
```sql
alter table public.users add column accepted_policy_version text, add column accepted_policy_at timestamptz;
```

Do not change Settings navigation: it keeps opening the same footer entries.
