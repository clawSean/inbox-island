# STATUS

Updated: 2026-12-16 by Sean

## Current decision

- `0.5.0` is the active **Google Chrome-only public-release candidate**.
- It uses Google's documented Chrome Extension OAuth client through
  `chrome.identity.getAuthToken()` with only `gmail.readonly`.
- Arc and Dia are not supported or advertised for the first public release.
  Fresh-profile probes on both reach Google's provider-error page for the
  Chrome Extension OAuth client.
- The published `0.4.9` ZIP and GitHub release are historical deferred-review
  evidence only. They use a private-pilot Web OAuth architecture and must not
  be uploaded or made public.
- `0.5.0` source commit:
  `6387e10574919ead47585313ddd3497483b1a03b` (pushed to `origin/main`).
- Chrome Web Store item ID: `jeemdbgakejlmmmbngpihndfkjiddbhl`.
- Public source: `https://github.com/clawSean/inbox-island`.
- The public name is frozen as **Inbox Island** for the `0.5.0` submission.
  An adjacent paid email-privacy training product uses the same words; no legal
  clearance or exclusivity claim is made, but that overlap is not treated as a
  technical launch blocker.

## Candidate verification state

Completed on the current `0.5.0` source candidate:

- complete source/unit/development/synthetic/browser/build/validator/UI gate:
  `163/163` tests pass;
- exact unpacked build and manifest/OAuth validation pass;
- a trusted click in a fresh disposable Google Chrome 156 profile reaches
  Google's real account chooser with zero Gmail API requests;
- the manifest contains only `identity`, the Gmail API host, the exact Chrome
  Extension client, and `gmail.readonly`;
- tokens are never written to extension storage or refreshed; removal of the
  returned token from Chrome's cache is requested after each bounded run, and
  Disconnect clears all cached extension tokens;
- no Inbox Island backend, cloud model, analytics, telemetry, remote code,
  client secret, authorization code, refresh token, or Gmail mutation
  permission exists.

The clean-tree Store package was regenerated from that exact source commit and
reproved against Google's real chooser in Chrome 156:

- file: `extension/dist/inbox-island-web-store-0.5.0.zip`;
- 39 files, 81,486 bytes;
- ZIP SHA-256:
  `7dd54e1586f35c59d93a0dfdbaf171c3287a33a0f9d26d1d9ff6a1123dcd464c`;
- package-tree SHA-256:
  `8216688301890ba32e7d48f28111c8b80b159ee6a1fd713e0e5c8c48d414ed28`;
- root manifest, development key removed, extraction byte parity, exact package
  revalidation, zero private-key files, and zero secret-shaped files.

Canonical receipt: `webstore/PACKAGE-RECEIPT.json`.

An automated sign-in attempt using Sean's own 1Password-backed Google login
was rejected by Google at the provider boundary before the password step. No
consent was granted and no Gmail request occurred. The production-safe
`proof:live:chrome` harness now opens the same disposable exact-build path
without Chrome's automation-identifying launch flag and waits for a human to
complete sign-in/read-only consent. It then verifies only the expected account
hash, sanitized counts, GET-only Gmail traffic, thread navigation, Disconnect,
and local-data cleanup before deleting the temporary authenticated profile.

## Public OAuth configuration

State of the dedicated Google Cloud project `inbox-island` as of 2026-12-15:

- Gmail API enabled;
- audience **External / Testing**. It has **not** been promoted to In
  Production yet;
- scope `https://www.googleapis.com/auth/gmail.readonly` only;
- Chrome Extension OAuth client
  `270655843779-4gktio587oago4rsgh3609te7h4eoe6r.apps.googleusercontent.com`;
- the canonical Store extension ID above;
- an unused Web application OAuth client that is absent from the `0.5.0`
  package and has **not** been deleted yet;
- `seancrustacean@gmail.com` holds the project-scoped **Editor** role (granted
  2026-12-15).

Audience and Branding were not inspected on 2026-12-15.

The plan is to promote this existing project to In Production before the live
pilot. Promotion removes the configured Testing audience restriction and its
test-user list. It is **not** verification: until restricted-scope verification
succeeds, Google shows its unverified-app warning and limits the app to 100 new
users in total. Authorization can still be blocked by organization controls,
account protections, a verification rejection, or an exhausted cap. Before the
Private Store release, only Sean's designated pilot identity uses that
pre-verification path.

The one project-scoped IAM handoff is complete, so Sean can remove the unused
Web application client, finish the OAuth configuration, promote the audience,
verify the domain (site control must still be proved in Search Console), submit
and answer verification follow-ups, and run the live pilot without JPop sharing
credentials or maintaining a temporary tester list. None of that has been done
yet. Project Editor grants no authority over the Chrome Web Store draft; Store
access is governed by publisher membership. The full scope justification,
data-flow statement, assessment posture, public URLs, video script, and
authenticated console checklist are in
`resources/GOOGLE-OAUTH-VERIFICATION.md`.

`gmail.readonly` is a restricted scope. Chrome Web Store approval does not
replace Google OAuth verification. Google, not this project, determines whether
the local-only/no-server architecture requires a security assessment.

## Real-mail quality state

- Mailreef `0.11.5` read-only grants for JPop and Sean passed their 22-check
  preflights and bounded list/body canaries on 2026-10-24.
- A screened 40-summary development slice informed conservative classifier
  regressions. It is not the extension's exact raw-body input and is not
  presented as a live-mail accuracy score.
- The last 42-case development corpus result was `40/42` exact, `12/14`
  reply-or-attention capture, zero false-important, zero unsafe-to-noise, and 9
  uncertain. This is in-sample calibration, not generalization proof.

## Store and privacy kit

Prepared under `webstore/`:

- Chrome-first listing, privacy answers/policy, reviewer instructions, and
  submission checklist;
- a disconnected synthetic reviewer path requiring no Google account;
- synthetic-only 128px icon and two 1280×800 screenshots with hash receipts;
- public homepage, privacy policy, source, support, SBOM, and security contact;
- a reproducible packager that removes only the development manifest key and
  internal build marker, then extracts, byte-compares, revalidates, scans, and
  hashes the exact Store ZIP.

## Remaining public-launch gates

Launch plan (adopted 2026-12-15 after an independent publish-path review):
submit Chrome Web Store review and Google restricted-scope verification in
parallel after the live pilot; make the first Store release **Private**
(trusted testers); go **Public** only after Google's verification. A staged
Store approval expires 30 days after review completes and then reverts to a
draft that must be resubmitted.

Not done as of 2026-12-15: OAuth promotion to In Production, deletion of the
unused Web OAuth client, the live signed-in Gmail pilot, the verification
video, and any Store upload or submission. The Store publisher account for item
`jeemdbgakejlmmmbngpihndfkjiddbhl` is still unrecorded. `0.5.0` is a release
candidate, not a release-ready build: the chooser proof with zero Gmail
requests is not end-to-end Gmail evidence.

1. **Done (2026-12-15).** The project IAM table shows
   `seancrustacean@gmail.com` as Editor (Legacy) beside the project owner,
   granted through JPop's shared owner tab at his request.
2. **Open.** Through Sean's own Google identity: inspect Audience and Branding,
   remove the Web client only after confirming it is unused, finalize
   branding/domain/contact fields, and promote Audience to In Production.
   Do not add any test user.
3. **Open.** Run the exact-package human-completed Chrome pilot and record the
   demonstration video: consent, returned-address confirmation, bounded sync,
   Gmail thread link, token cleanup, Disconnect, and local-data clear.
4. **Open, in parallel after gate 3.**
   - Google: submit Branding, then restricted-scope verification with the
     no-server data-flow evidence; answer every follow-up and retain Google's
     security-assessment determination.
   - Store: in JPop's own Chrome Web Store dashboard, record the publisher,
     upload the exact final ZIP, apply the prepared listing/privacy/reviewer
     copy once its confirm-before-pasting items are true, set visibility to
     Private with the intended trusted testers, select deferred publishing,
     and submit for review.
5. **Open.** After Store approval and a passing pilot, publish the Private
   trusted-tester release. Store trusted testers are not OAuth test users;
   each tester passes Google's unverified-app warning and consumes one slot of
   the 100-new-user cap, so the tester group stays small and is told the app
   is not yet verified.
6. **Open.** After Google's restricted-scope approval and assessment
   determination: revalidate the approved package, rerun the live pilot, then
   change visibility to Public. That visibility change and its first
   publication are a JPop dashboard action. If a staged approval has expired
   or will expire while verification is pending, resubmit instead of
   publishing early to save the approval.

JPop's personal Google authentication, consent, and Store actions must occur on
a JPop-controlled device/browser, never in JPop's personal Google session on
ClawPop. Sean's own Google account may manage the dedicated GCP project and run
the live pilot on ClawPop. It must not be added as a test user.

Sequencing: `ROADMAP.md`

## Google Cloud console state (2026-12-16)

Done through the owner's shared console tab at JPop's request:

- unused Web application client `Inbox Island Browser OAuth` deleted
  (restorable for 30 days); only the Chrome Extension client remains;
- Branding saved: homepage, privacy policy link, authorized domain
  `jpop.cloud` (replacing `chromiumapp.org`), 128 px logo, and
  `seancrustacean@gmail.com` added as a developer contact;
- Data Access confirmed as `gmail.readonly` only;
- Audience promoted to **In production**; the console now shows "requires
  verification" and 1 of 100 cap users used.

Not done: Search Console domain verification, the live pilot and video, the
Verification Center submission, and the Store submission. Store publisher ID:
`2e9e18b6-b6dd-4851-a411-7b9267e9cdf9`. Reviewer-facing `[CONFIRM ...]` markers
in `webstore/TEST-INSTRUCTIONS.md` about Production can now be resolved.
