---
title: "Privacy Policy"
description: "How Friction handles local information, purchases and permissions."
---

**Effective date:** 25 December 2026

Friction is provided by Chirag Dua, operating under the Google Play developer name “Minor Character” (“we”, “us”, “our”). This policy explains how
the Friction Android app and its purchase-verification services handle information.

## Summary

Friction keeps your presets, app selections and History on your device. Text
you type in **Set Intent** is for the current gate only. Friction does not
upload this information to our servers or require a separate Friction account.

Friction also uses Google Play billing and an online backend to check purchases,
restore Pro access, acknowledge transactions and respond to purchase-status changes.
These functions send purchase and installation-verification information off
your device, as explained below.

We do not sell your personal data or use your local activity, intent text or
saved thoughts for advertising or behavioural profiling.

## Information handled on your device

Friction uses the following information on your device:

- **Presets and preferences.** Friction saves the names, schedules, pause
  lengths and apps you choose. In versions with per-preset Essentials, new
  Apps and Lockscreen pauses can last up to **1 minute on Free** or
  **7 minutes on Pro**. Friction also stores theme and vibration preferences,
  setup status, your Silver Pass balance, timing information and pending
  Hard mode changes.
- **App picker and Essentials.** Friction reads installed app names, package
  identifiers and icons to show your choices. It identifies a compatible
  dialer for the pinned Phone shortcut. Phone is the only Essential on Free.
  With Pro you can save up to three additional shortcuts for each Lockscreen
  preset. The longest active Lockscreen preset supplies the shortcuts.
- **Gate detection.** Friction uses foreground app and window identifiers,
  screen-off and unlock events, and permission and battery settings to decide
  when to show a pause and to check whether setup is complete.
- **History.** Friction records which gates appeared, the relevant app
  identifier, timing, time spent pausing, outcomes and passes used. A device
  upgraded from an earlier version may also contain records of timed sessions
  (start and end times, duration, status and allowed apps) and thoughts you
  previously saved, with their timestamps and session references.

**Set Intent is optional.** You can type up to 40 characters on a gate.
Closing the keyboard leaves the text visible on that gate so you can edit it
again. Friction does not save this text in History, carry it into a future
gate or send it to our servers. Your keyboard may process what you type
under its own settings and privacy policy.

History and older saved thoughts are stored in a local database. Friction
does not include your presets, app selections, Accessibility events or History
in purchase-verification requests. Friction opts out of Android cloud backup
and device-to-device backup for its app storage and does not offer cloud sync
for this content.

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
prevention. Friction does not include your intent text, presets or local
History in these requests.

Our custom error handling avoids logging purchase tokens and request bodies.
Automatic Worker traces are disabled because provider URLs can contain purchase
tokens. This does not mean that our hosting/payment providers receive no network
metadata or maintain no operational records.

We use this information for purchase functionality, restoring access, transaction
recovery, security, abuse prevention and diagnosing service failures.

## Retention

Different kinds of information have different lifecycles:

- Local settings, History, older saved thoughts and cached purchase-access data
  can remain until you remove them in the app, clear app storage or uninstall
  Friction. Ownership checks can also update or clear cached purchase access.
  Set Intent text is not part of these saved records.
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

**Accessibility access (Monitor)** lets Friction detect changes to the active
app or window, show configured gates and bring back an unfinished pause when
you leave an Essential. The service is not configured to retrieve window
contents, messages, passwords, screenshots or text typed into other apps.
If you select Settings in an Apps preset, its main screen may show a pause.
Friction is designed to give priority to calls and system controls for
managing permissions or uninstalling the app. You can disable Monitor in
Android's Accessibility settings.

Display-over-other-apps access supports gates. Optional battery settings help
Friction work in the background. Notifications provide local reminders,
vibration provides feedback and boot events help reschedule reminders and
pending changes. Internet access supports purchase services.

Friction does not request Device Admin, microphone, contacts or device-location
permissions. That statement concerns Android permission requests; it is not a
claim that a network provider never receives an IP address. Call-related checks
use Android audio state and trusted call-app identities, not call contents.
The Phone shortcut opens the dialer without placing a call.

## Your choices, local deletion and privacy requests

You can edit presets, revoke Android permissions and delete individual thoughts
from earlier versions in History. **More → Settings → Reset setup** removes
your presets and their Essentials. It does not, by itself, clear History,
your Silver Pass balance or purchase records.

To delete your local history and older saved thoughts as part of a reset,
select **Clear history** before confirming. This deletion is permanent and
is not delayed by Hard mode, even if the preset reset takes effect later.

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
presets, History, saved thoughts or Set Intent text to those links.

## Children, security and changes

Friction is not directed to children under 13. If you believe a child has provided
information to us, contact us.

Local app storage protections, HTTPS, installation keys, signed receipts and
limited encrypted recovery storage help protect data, but no system is risk-free.
Friction is not an encrypted notes service. Avoid typing sensitive information
on a gate where someone else might see it.

We will update this policy and its effective date when our practices change,
with additional notice where required. Your applicable privacy rights are not
limited by this policy.

For privacy questions, contact Minor Character / Chirag Dua at cdua.friction@gmail.com.
