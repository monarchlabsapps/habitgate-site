# Privacy Policy
> **The short version:** habitGate: Level up system stores the account and progress data needed to run the app. We do not sell your personal data. You can delete your account and data at any time: see [Delete your account](/delete-account/).

## Who we are
habitGate: Level up system is operated by Monarch Labs, Uttar Pradesh, India. Contact: monarchlabsapps@gmail.com.

## Information we collect
**Information you provide**
- Account details: your email address and a password. Authentication is handled by Supabase Authentication, which stores only the credential hash — we never store your password in readable form. The app also shows Google and Apple sign-in buttons, but **neither provider is currently enabled**: sign-in today is email and password only, and no email-confirmation step is required — you can use your account as soon as you sign up. We will update this policy when a provider is switched on.
- Profile: your hunter name, class archetype, rank and level, with a sigil or emblem as your avatar. If you choose a photo as your avatar it is processed on your device and stays on your device — photo avatars are not uploaded to our servers.
- Bug reports: the text you write in the app's Report a Bug form (up to 2000 characters). It is stored in our database and mirrored to Sentry so we can act on it (see Service providers).

**Information created by using the app**
- Quests, dungeon raids and check-ins, XP, levels and streaks, stats, sprint sessions, skill arcs and their training sessions, companion bonds, achievements, owned items and their item-history events (purchases and uses), coin transactions, settings, an encrypted cloud backup of your progress, loot boxes, and purchase-entitlement records. When you calibrate your training in the app, the resulting training profile also syncs: the self-reported body-scan flags you set (for example knee, back or shoulder care), your honest baseline exercise numbers and your chosen rest days.

**Device and technical information**
- App version, platform, operating-system version and a device identifier are attached only to bug reports you choose to send. The app bundles no usage analytics. Crash and diagnostic reports are sent to Sentry: device model, OS version, app version and the app's own log breadcrumbs, captured when something breaks.

**Purchase information**
- Purchases are handled by Google Play. We receive purchase and entitlement status (product, purchase date, expiry), not payment card details; entitlements are validated for us through RevenueCat.

## Permissions the app requests
- Photo access: only when you choose to set a profile photo — the app opens the system photo picker for camera or gallery; it does not itself hold Android's camera permission.
- Notifications: local reminders while a focus sprint runs. The Android notification permission is requested at runtime and can be refused without losing any other feature.
- Other: internet access and network-state access to sync your progress; from its notification library, permission to post notifications, keep the device awake during a sprint, reschedule after a reboot, and schedule exact alarms. The app requests no location, microphone, contacts or advertising identifier, and contains no advertising SDK.

## How we use information
To run the app and sync your progress, provide rewards and features, fix bugs, keep accounts secure, answer support requests and meet legal obligations. The app contains no analytics SDK — nothing about your in-app usage is measured by a third party. Crash reports and the bug reports you submit are used only to diagnose and fix problems.

## Legal bases (EEA and UK users)
| Purpose | Legal basis |
|---|---|
| Providing your account and the app | Contract |
| Security, bug fixing, abuse prevention | Legitimate interests |
| Local sprint reminders (notifications), which you can decline | Consent |
| Legal obligations | Legal obligation |

## Service providers and sharing
- **Supabase**: authentication and database hosting. Data is hosted on Supabase's managed infrastructure; the hosting region is determined by Supabase and depends on server availability. All data is encrypted at rest, so we cannot read the contents of your stored data.
- **Cloudflare**: transport and encrypted storage for premium cloud backups. Backup snapshots are AES-GCM-encrypted with a key derived for your account before they are stored, so nothing sits in storage as plaintext, and every request is authenticated with your Supabase session — the service can only read or delete the backup objects that belong to your own account.
- **Google**: Google Play billing — payments are completed in Google Play, never in the app.
- **RevenueCat**: subscription and purchase-entitlement processing; its webhooks reach a Supabase Edge Function.
- **Sentry (Functional Software, Inc.)**: crash reporting and bug-report mirroring, active in shipped builds. Diagnostic events (device model, OS version, app version, log breadcrumbs) are sent automatically when something breaks; a bug report you submit carries the text you wrote, your account id — or a random device id if you are not signed in — and the IP address, from which Sentry derives an approximate country or city. Sentry deletes event data after 90 days; account deletion removes our database copies while Sentry's own copy ages out on the same schedule (see [Delete your account](/delete-account/)). Sentry's privacy policy: [sentry.io/privacy](https://sentry.io/privacy/). Apart from the providers listed above, no other third-party online service receives your data — the app's remaining dependencies are client-side libraries that run on your device and make no network requests of their own.

We may disclose data if legally required, or in a business transfer. We do not sell personal data and do not share it for advertising.

## Retention
We keep your data while your account exists. When you delete your account we delete your profile and app data (see [Delete your account](/delete-account/)). Encrypted cloud backups are kept while your account exists; when you delete your account the backup is purged FIRST, before the account itself is removed — there is no automatic expiry. Security logs are kept for up to 90 days. Purchase and billing records required by law or fraud prevention may be kept for up to 1 year. Diagnostic and bug-report events in Sentry are kept for up to 90 days.

## Your rights and choices
You can ask to access, correct, export or delete your data, to object to processing, or to withdraw consent. You can also export your progress yourself from the app (Stats → export; available to Premium users). Delete in the app (Settings -> Data & Account -> Delete Account) or see [Delete your account](/delete-account/). Email monarchlabsapps@gmail.com; we reply within 30 days.

## Regional notices
**EEA and UK:** you can lodge a complaint with your local data protection authority. Data may be transferred to and processed in countries outside your own, including by processors located outside the EEA and UK. Where the GDPR applies, these transfers are protected by the Standard Contractual Clauses approved by the European Commission, which our processors make available.

**California:** we collect the categories listed above, and we do not sell or share personal information as defined by CCPA/CPRA. You may request access, deletion and correction.

**Other regions:** We do not share any personal data with third parties.

## Children
habitGate: Level up system is not directed to children under 13. We do not knowingly collect their data. If you believe a child has given us data, email monarchlabsapps@gmail.com and we will remove it.

## Security
We use reasonable technical and organisational measures, including encrypted connections. Cloud backups are AES-GCM-encrypted with a per-account key before they are stored. No system is perfectly secure and we cannot guarantee absolute security.

## Changes to this policy
We will update the date and version above, and notify you in the app for material changes.

## Contact
Monarch Labs, monarchlabsapps@gmail.com

## Version history
- 0.4, effective 2026-12-09: crash reporting and the bug-report mirror described as live (Sentry, active in shipped builds — device/diagnostic data, the text you submit in a bug report, your account or device id, an IP-derived approximate country or city, 90-day event retention); the deletion page and the Play Console data-safety checklist updated to match.
- 0.3, effective 2026-12-05: the synced training profile (self-reported body-scan flags, exercise baselines, rest days) and item-history events added to the data list; the deletion order clarified — the encrypted cloud backup is purged first, then the account (app version 1.2.0).
- 0.2-draft, effective 2026-11-15: cloud backup moved to an encrypted Cloudflare transport that is purged when you delete your account; Rain ambience became a Premium feature; companion bonds added to the data list.
- 0.1-draft, effective 2026-11-01: draft.
