# Play Console checklist
The site is live at **https://habitgate.pages.dev** (`LEGAL_BASE_URL` in
`solo-leveling-dashboard/lib/legal-external.ts` points at it, so the app's
Settings/paywall footers already open these pages):
- Privacy policy field: `https://habitgate.pages.dev/privacy/`
- Subscription disclosure: `https://habitgate.pages.dev/subscriptions/` (in every footer; also shown in-app on the paywall)
- Data deletion URL field (App content > Data safety): `https://habitgate.pages.dev/delete-account/`
- Developer name and email must match the site footer.

## Signup consent screen
**Implemented 2026-10-21.** A consent line now sits below the `Initialize` button in `solo-leveling-dashboard/components/auth/step-1-identity.tsx`: "By initializing you agree to our Terms of Service and Privacy Policy", with both docs as inline buttons (`auth.step1.consentPre/Mid/Post` strings in all 8 `locales/*/auth.json`; the doc names reuse the existing `settings.termsOfService` / `settings.privacyPolicy` labels). The buttons route through the existing site-first choke point — `handleOpenLegal` for the `app/page.tsx` auth overlay, and the new `useLegalDoc()` hook (`lib/legal-external.ts`) for the standalone `app/(auth)/onboarding` page, which renders `LegalScreen` while a doc is open — so they open `<site>/terms/` / `<site>/privacy/` once `LEGAL_BASE_URL` is set and fall back to the bundled viewer until then. No accepted-policy version is recorded (deliberately out of scope; the suggestion stays in SYNC.md).

## Data safety draft (verified against DATA-INVENTORY.md; rows marked confirmed vs [[CONFIRM]])
| Data type | Collected | Shared | Optional | Purpose | Encrypted in transit | Deletable |
|---|---|---|---|---|---|---|
| Email / user ID | Yes | No (Supabase and RevenueCat act as processors) | No | Account management | Yes | Yes |
| Hunter name, sigil/emblem avatar id | Yes | No | Yes (name has a default; sigil is selectable) | App functionality | Yes | Yes |
| Avatar photo | **No** — photos stay on the device (`lib/avatar.ts:6-12`) | No | N/A | N/A | N/A | N/A |
| App activity (quests, raids/check-ins, XP, streaks, stats, sprints, items, coins, settings, cloud backup) | Yes | No | No (for sync; guest mode transmits nothing) | App functionality | Yes | Yes (full cascade on delete) |
| Purchase status (product, dates, expiry via Google Play/RevenueCat) | Yes | No (RevenueCat + Google as processors) | No | App functionality | Yes | Partly (our rows cascade; Google/RevenueCat keep their own records) |
| Bug-report content (message, app version, platform, OS, device id, user id) | Yes, only when the user sends one | **Yes — Supabase (DB row) + Sentry (mirror) as processors** (the report text is mirrored to Sentry since build 1.2.1 / F124, 2026-12-09) | Yes | App functionality | Yes | DB copies cascade with the account (0055, applied); Sentry's copy ages out within 90 days |
| Crash logs / diagnostics (Sentry) | **Yes** — the DSN is configured in shipped builds (key verified in `.env.local` 2026-12-09; envelope POST device-verified 2026-12-09) | **Yes — Sentry (Functional Software, Inc.) as processor** (privacy 0.4 names it; IP-derived geo, 90-day retention) | No (sent automatically) | App functionality (crash fixes) | Yes | No — event data ages out of Sentry within 90 days; not linked back after account deletion |

Not collected (leave unchecked): location, contacts, microphone, camera permission, photos other than the on-device avatar, health/fitness sensor data, advertising ID, usage/analytical data (no analytics SDK in the APK).

## Pre-submission tests
Open all five URLs in a private window with JavaScript off; confirm no login, no PDF, no third-party requests; both themes; print preview; Lighthouse mobile 95+; send a test deletion email; `node build.js --strict` passes.