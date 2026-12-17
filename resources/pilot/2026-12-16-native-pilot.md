# Native Chrome live pilot — 2026-12-16

## Result

Functional UI pilot completed on the existing 0.5.0 candidate using the
owner-authorized QA account. This is not network-level proof and does not mean
Google verification or Store review has been submitted.

- Store ZIP SHA-256 rechecked:
  `7dd54e1586f35c59d93a0dfdbaf171c3287a33a0f9d26d1d9ff6a1123dcd464c`.
- Existing `extension/build` loaded through native Chrome's Load unpacked UI;
  version 0.5.0 and expected ID `jeemdbgakejlmmmbngpihndfkjiddbhl` observed.
- Dedicated ordinary Chrome profile, without DevTools/automation flags.
- Peekaboo native UI capture/input, not the previous CDP login harness.
- No extension source, package, or manifest changed.

## Authentication

Google accepted the account identifier and password, with the password consumed
from 1Password at runtime without printing it. A checkbox challenge passed.
A phone/device verification required the owner; the first challenge expired.
After completing a fresh challenge, Chrome initially displayed HTTP 400 at the
sign-in completion endpoint and a native Service unavailable dialog. A fresh
Connect attempt completed sign-in without another phone verification.

Chrome history/tab sync was declined. The app then showed its own Google
account chooser, the unverified-app warning, and the permission consent page.
Only the expected read-only Gmail permission was displayed:
"View your email messages and settings." Consent was granted for this test.

Warning wording observed: "Google hasn't verified this app" and
"Go to Inbox Island (unsafe)". The developer shown was the delegated support
identity. No additional scopes were accepted.

## Functional checks

| Check | Observed result |
|---|---|
| Returned-account confirmation | Pass: intended QA account displayed before sync; no message cards yet |
| Explicit sync | Pass: UI reports 12 messages processed locally, 11 threads |
| Categories | Needs me 9; Review 1; Waiting 0; Records 0; Low signal 1 |
| Open in Gmail, first attempt | Landed at Gmail inbox instead of selected thread in the freshly signed-in Gmail session |
| Open in Gmail, second attempt | Pass: intended security-alert thread opened after Gmail had initialized |
| Disconnect | Pass: Gmail disconnected, all displayed counts/cards cleared |
| Clear local data | Pass by UI: Local triage cleared, all displayed counts/cards zero |
| Reconnect | Pass: grant reused, selected-account confirmation required again before sync |
| Second sync | Pass by UI |
| Second disconnect and clear | Pass by UI; final state is disconnected and empty |

The extension's read-only permission does not prevent Gmail's own UI from marking
a message read when its thread is opened. No mail was sent, deleted, archived,
or explicitly modified through the extension during this test.

## Limits and remaining work

- No instrumented network capture: GET-only, origin restrictions, and token
  removal were not independently measured in this native run.
- Clearing was verified through UI, not direct IndexedDB/token inspection.
- The first-link inbox landing needs a cold-session regression check; do not
  describe every Open in Gmail attempt as passing.
- Native screencapture attempt produced no video artifact. The verification
  video remains outstanding; screenshots are not a substitute for that video.
- No verification or Store submission performed.
- No raw mailbox content, account identifiers, secrets or tokens belong in this
  public report. Mailbox inspection screenshots are not included.

## Instrumented follow-up

The same authenticated dedicated profile was restarted with loopback-only CDP
for observation in Chrome 159.0.8154.59. The native sign-in above preceded this.
A fresh comparison confirmed every packaged file matches the loaded build,
normalizing only the development manifest key. No package bytes changed.

- No message reads occurred before the explicit returned-account confirmation.
- Observed extension page/worker traffic: local assets and Gmail API GETs only
  (3 profile requests and 13 message requests); no page errors.
- Warm-session Gmail link reached a thread route, not the inbox. This is not
  a fresh-profile/cold-session regression and does not erase the first failure.
- Disconnect plus Clear left the IndexedDB derived store at zero records and
  localStorage/sessionStorage at zero keys.
- Reconnect required account confirmation again with no intervening mail reads.
- Final extension state disconnected and empty. The Google-side grant remains.
- Browser-process traffic and Chrome's internal token cache were not inspected;
  token removal is requested by the source, not independently proven here.

Sanitized instrumented evidence: `2026-12-16-network-proof.json`.

## Follow-up link trials and recording

Three cache-cleared Gmail-tab trials in the existing authenticated profile
reached a thread route with the selected subject visible, not the inbox.
Gmail rewrote the URL's thread identifier; simple hash equality was false, so
this is route/subject evidence, not independent exact-thread-ID verification.
It is not three fresh Google sign-ins and does not erase the initial cold failure.
See `2026-12-16-link-regression.json`.

A second consent was recorded after revoking only this QA account's Inbox Island
grant. The observed warning, read-only consent, account confirmation, sync and
Disconnect/Clear succeeded again. Raw capture remains private. A sanitized
video draft is being checked; no hosted verification-video URL exists yet.
The capture tool's MP4 compresses retained frames to constant 8fps, so the
review copy is reconstructed from original frame timestamps, not presented as
an uninterrupted real-time video. No audio narration has been recorded.
