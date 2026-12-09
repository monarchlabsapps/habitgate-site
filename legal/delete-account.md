# Delete your {{appName}} account and data
> This page explains how to delete your {{appName}} account (by {{developerName}}) and data.

## Option 1: in the app
1. Open {{appName}} and go to {{inAppDeletePath}}.
2. Type DELETE to confirm. Typing DELETE is the final confirmation — no password is asked (since app version 1.1.1, 2026-12-04).
3. If a cloud backup exists for your account, it is deleted first, before anything else happens. If that step cannot be completed, the app tells you and offers a retry — or you can choose to delete the account anyway and leave the encrypted backup behind.
4. The account is then deleted immediately: there is no grace period or scheduled delay. The app clears the data it holds on your device and signs you out.

## Option 2: by email
If you no longer have the app or cannot sign in, [email us]({{mailto}}) with the subject "Delete my {{appName}} account". Include the email or username you signed up with and your sign-in method. We verify you by replying to the registered email address, and respond within {{deletionResponseDays}} days. We do not use forms or third-party services.

## What is deleted
Your authentication record, and with it your profile (hunter name, avatar, rank, level, XP, coins, streak), stats, quests and quest history, dungeon raids and check-ins, sprint sessions, skill arcs and their training sessions, your training profile (self-reported body-scan flags, exercise baselines and rest days), achievements, owned items, item-history events, coin transactions, settings, your cloud backup, loot boxes, entitlement records, purchase-event records, and any bug reports you sent from this account. Copies of your data on your device are cleared and you are signed out.

## What may be kept
- Purchase and billing records required by law or fraud prevention — kept for up to 1 year.
- Security logs ({{logRetentionDays}} days).
- Diagnostic and bug-report events already sent to Sentry are not deletable individually: Sentry retains them for up to 90 days from collection, after which they are gone. They are not linked back to your account after deletion.
- In the rare case the backup deletion in step 3 could not be completed and you chose to continue, the encrypted backup snapshot remains in backup storage.

These are not used for any other purpose.

## Deleting only some data
There is no screen for deleting selected categories of data from the server. You can, however, erase your progress on this device without deleting your account: Settings -> Data & Account -> Reset progress — the device copy is wiped and your cloud backup is kept (restore it any time from the same screen). Full account deletion is the only way to remove your data from the server.
