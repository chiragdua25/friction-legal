---
title: "Privacy Policy"
description: "How Friction handles local information, purchases and permissions."
---

**Effective date:** 30 October 2026

Friction is provided by Chirag Dua, operating under the Google Play developer name “Minor Character” (“we”, “us”, “our”). This policy explains how
the Friction Android app and its purchase-verification services handle information.

## Summary

Your presets, selected-app information, Focus activity, history and saved thoughts
are processed and stored on your device, not uploaded to our purchase-verification
backend. Friction does not require a separate Friction account.

Friction also uses Google Play billing and an online backend to check purchases,
restore Pro access, acknowledge transactions and respond to purchase-status changes.
These functions send limited purchase and installation-verification information
off your device. It would therefore be inaccurate to describe the whole app as
having no Internet access, server or remote records.

We do not sell your personal data. We do not use your local activity history or
saved thoughts for advertising or behavioural profiling.

## Information handled on your device

Friction handles the following locally to provide its features:

- Installed-app package names and labels shown in its app picker, and the apps you
  select for presets or allow during Focus.
- Preset names, schedules, durations, gate designs, theme/haptic preferences,
  onboarding state, pass balances and pending Hard mode changes.
- Focus session start/end times, duration, status and allowed apps.
- History of gates, pause time, outcomes, passes used and Focus sessions.
- Thoughts you deliberately save during Focus, with their save time and session
  reference. A saved thought is limited to 140 characters.
- Foreground-window app/package information and screen lock/unlock events needed
  to decide when to show a gate.
- Permission, notification and battery-reliability status used for setup and
  on-device operation.

Friction's purchase-verification requests do not send these presets, installed-app selections,
Accessibility events, history or thoughts to our purchase-verification server.
History and thoughts are stored in a local Room database. Friction disables
Android cloud backup and device-transfer backup for its own app storage; there
is no Friction cloud-sync service for this local content.

## Purchases, Pro access and installation verification

Google Play handles checkout and payment processing. Our custom verification
request does not ask for or receive your card number, bank details or Google
account password. Google handles information you provide directly to its payment
services under its own policies.

For purchase verification, Friction sends our backend the Google Play purchase
token, product identifier, a fresh request value, the installation's public
cryptographic key and a proof made with that installation's key. A key or key
fingerprint identifies an app installation for receipt verification; it is not
an advertising identifier. The private key remains in Android Keystore and is
not sent to our server.

Our backend checks purchase state with Google, acknowledges eligible purchases
and returns a signed Pro-access receipt. The app stores receipt/access information
locally. Server-side verification records include a purchase-token hash, product,
environment, entitlement state, verification revision and check timestamps.
A token hash is still purchase-related information, not a promise of anonymous data.

Google Play ownership checks may run when you open the app or Pro screen, not
only after you tap Buy. Server verification can occur when ownership changes,
on a periodic refresh or when you use Restore. Google purchase-status notifications
also reach our backend. These checks help reflect pending purchases, cancellations,
refunds that remove access, chargebacks and other ownership changes. Friction
does not require you to create a separate account to restore a Play purchase.

If an acknowledgement cannot finish immediately, the backend can temporarily
retain an encrypted purchase token to retry it. Our servers must be able to
process that token; HTTPS and server-side encryption are not end-to-end encryption
that hides purchase information from us.

## Hosting, technical information and other services

We use Cloudflare Workers and D1 for purchase verification and related records.
Google Play provides billing and purchase checks, and Google Cloud Pub/Sub carries
purchase-status notifications. These services receive the information necessary
to perform their roles.

Network and hosting services also receive normal connection/request information,
which can include IP address, request time, route, status and diagnostic/security
metadata. Google Play and its billing components may process operational information
when they are initialized or used, including for service operation and fraud
prevention. This activity is distinct from uploading your Friction thoughts,
settings or Accessibility history.

Our custom error handling avoids logging purchase tokens and request bodies.
Automatic Worker traces are disabled because provider URLs can contain purchase
tokens. This does not mean that our hosting/payment providers receive no network
metadata or maintain no operational records.

We use this information for purchase functionality, restoring access, transaction
recovery, security, abuse prevention and diagnosing service failures.

## Retention

Different kinds of information have different lifecycles:

- Local settings, history, thoughts and cached purchase-access data remain until
  the relevant app control removes them, app storage is cleared or the app is
  uninstalled. Cached purchase-access data can also be updated or cleared by
  ownership/verification results. Deleting a thought or clearing History does
  not delete other data.
- Server entitlement-verification records currently have no automatic expiry.
  They can remain to support ownership verification, restores, purchase disputes
  and abuse prevention. Clearing your phone does not remove those records.
- Encrypted acknowledgement-recovery jobs have a retry window of approximately
  72 hours, bounded by purchase timing. Completed/revoked jobs are removed.
  Failed jobs have token ciphertext removed when processed; failed-job metadata
  becomes eligible for cleanup after 30 days.
- Completed notification-ledger records normally become eligible for cleanup
  after 35 days. Unresolved notification records may remain for investigation.
- Our purchase-notification messaging subscriptions are configured with seven-day
  message retention and do not retain acknowledged messages under that setting.
- Operational logs, provider backups and provider security records have separate
  configured/provider retention, not necessarily the same lifetime as D1 rows.

Scheduled cleanup can be delayed by failures or backlog. The retry and cleanup
windows above are not guarantees that every copy is erased at an exact hour.
Provider retention and any lawful retention requirements also apply.

## Permissions and device features

Accessibility access lets Friction detect the app/window in use, show configured
gates and return to Focus when a non-allowed app opens. Friction is configured not
to retrieve window contents, messages, passwords, screenshots or text typed into
other apps. Trusted Android settings and call screens remain accessible.
You can disable the service in Android settings.

Display-over-other-apps access supports gates. Battery-reliability settings help
background operation. Notifications support Focus timing and local reminders;
vibration supports haptics; boot events support recovery and rescheduling.
Internet/network access supports purchase services.

Friction does not request Device Admin, microphone, contacts or device-location
permissions. That statement concerns Android permission requests; it is not a
claim that a network provider never receives an IP address. Call-related checks
use Android audio state and trusted call-app identities, not call contents.

## Your choices, local deletion and privacy requests

You can edit presets, revoke Android permissions, delete individual thoughts and
clear local History. Hard mode can delay preset changes or preset reset; choosing
Clear history deletes history/thoughts immediately. Reset setup alone does not
erase all app data, purchase records or pass balances.

Clearing app storage or uninstalling removes local Friction data and cached access.
It does not cancel/refund a Google Play purchase or automatically delete our
server-side verification records. Restoring an eligible purchase may require
Google Play ownership checks, an Internet connection and server verification.

Friction has no separate Friction account to delete. For questions or privacy
requests about remote purchase-verification records, contact cdua.friction@gmail.com.
We may need information sufficient to identify the relevant records and verify
your request. Do not send passwords, private keys or full payment-card details.
We will explain what can be located and handled under applicable requirements;
this is not an in-app one-click or automatic server-deletion service.

## Support emails and external websites

If you email us, we receive the address and information you include. We use it to
respond and maintain appropriate support records, not automatically add you to a
marketing list. Please avoid unnecessary sensitive information.

Legal and troubleshooting pages open in your browser. Their hosting providers
may receive normal web-request information. Friction does not attach your
presets, history or thoughts to those links.

## Children, security and changes

Friction is not directed to children under 13. If you believe a child has provided
information to us, contact us.

Local app storage protections, HTTPS, installation keys, signed receipts and
limited encrypted recovery storage help protect data, but no system is risk-free.
Local thoughts are not an end-to-end encrypted notes service.

We will update this policy and its effective date when our practices change,
with additional notice where required. Your applicable privacy rights are not
limited by this policy.

For privacy questions, contact Minor Character / Chirag Dua at cdua.friction@gmail.com.
