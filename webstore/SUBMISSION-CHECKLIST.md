# Chrome Web Store and Google submission checklist

Status date: 2026-12-16. Google Branding is verified; restricted-scope
verification is submitted and under review. The privacy-redacted live demo is
hosted unlisted. The exact-package QA pilot and instrumented follow-up passed
with the documented first-open Gmail link caveat. Store submission remains
owner-controlled and unconfirmed; no public-launch approval is implied.

The first public release is Google Chrome-only. Chrome Web Store review and
Google restricted-scope verification are separate processes, submitted in
parallel after the live pilot. Neither submission waits for the other.

Two release gates apply, and they are different:

- **Private (trusted testers):** Store approval of the exact package plus a
  passing live pilot. This is a limited test release under Google's
  unverified-app warning and its cap of 100 new users in total. It is not an
  unrestricted launch and needs its own explicit go-ahead from JPop.
- **Public:** everything above, plus Google's restricted-scope approval and
  its security-assessment determination.

## Automated/source gates

- [x] Canonical Store item ID and manifest key are pinned.
- [x] Manifest V3 package uses only `identity`, the Gmail API host, the Chrome
      Extension OAuth client, and `gmail.readonly`.
- [x] No side panel, content script, remote code, telemetry, broad host,
      refresh token, client secret, or Gmail mutation permission exists.
- [x] Disconnected synthetic demo and synthetic Store assets exist.
- [x] Public source, support, privacy, SBOM, and reproducible package tooling
      exist.
- [x] Public auth architecture is frozen on `getAuthToken()` for Google Chrome.
- [x] Fresh Arc and Dia probes record Google provider errors, so neither browser
      is advertised as supported.
- [x] Complete `0.5.0` verification gate passes after the public-auth change:
      `163/163` tests plus quality, synthetic, browser, build, validator, and UI
      proofs.
- [x] Final Store ZIP is built from clean committed source, extracted,
      byte-compared, revalidated, scanned, hashed, and recorded in
      `PACKAGE-RECEIPT.json`.
- [x] Final exact-diff release review has no unresolved P0–P2 finding.

## Product/quality gates

- [x] Screened Mailreef summaries informed conservative classifier regressions;
      they are not presented as exact live-extension accuracy.
- [x] Exact `0.5.0` disposable Chrome proof reaches Google's real chooser from
      a trusted click with zero Gmail requests. This proves the authorization
      entry point only, not Gmail functionality.
- [x] Authorized QA pilot: consent, account confirmation, bounded sync,
      reconnect, Disconnect and empty local stores verified. Loaded files match
      the Store ZIP after development-key normalization. First cold Gmail click
      landed on the inbox; subsequent thread navigation passed. Token removal
      is requested, not independently inspected. See `resources/pilot/`.
- [x] Public name is frozen as **Inbox Island** for `0.5.0`. An adjacent paid
      email-privacy training product uses the same words; no legal clearance or
      exclusivity claim is made.

## Google OAuth gates

Done through the delegated `seancrustacean@gmail.com` project identity, not
through JPop's personal Google session.

- [x] Verification packet, scope justification, no-server data-flow statement,
      assessment posture, and video script are drafted in
      `resources/GOOGLE-OAUTH-VERIFICATION.md`.
- [x] Sean's Google identity holds project-scoped Editor access (granted
      2026-12-15). No test user was created.
- [x] Audience and Branding inspected on 2026-12-16.
- [x] Remove the unused Web application OAuth client from the dedicated
      `inbox-island` project after confirming it is unused.
- [x] Branding/support contacts finalized; owner confirmed Search Console
      proof and Verification Center reports Branding verified and active.
- [x] Confirm Data Access contains only `gmail.readonly` and switch Audience to
      In Production before the live pilot.
- [x] Host the exact-candidate consent/use video unlisted; edited timing and
      privacy redactions are disclosed in the submission.
- [x] Submit Branding, then restricted-scope verification; receipt confirms
      Trust and Safety received the form. Approval is still pending.
- [ ] Obtain Google's security-assessment determination and resolve every
      review follow-up.

## Authenticated Chrome Web Store steps

Project Editor grants no access to the Store draft. These steps run in the
Store publisher account, which is JPop's unless JPop adds a publisher member
or links a service account.

- [ ] Record which publisher account owns item
      `jeemdbgakejlmmmbngpihndfkjiddbhl`.
- [ ] Confirm developer-account 2-Step Verification and publisher contacts.
- [ ] Upload the final exact ZIP to existing item
      `jeemdbgakejlmmmbngpihndfkjiddbhl`.
- [ ] Paste `LISTING.md`, upload `assets/`, select Productivity/English, and set
      the homepage/support URLs. The Official URL pull-down offers only sites
      verified in Search Console for the signed-in dashboard account.
- [ ] Paste `PRIVACY-PRACTICES.md`, link the privacy policy, and complete all
      User Data/Limited Use certifications truthfully. Keep every applicable
      data category selected; never choose "no user data".
- [ ] Resolve every confirm-before-pasting item in `TEST-INSTRUCTIONS.md`, then
      paste it; provide no shared Google credentials.
- [ ] Set visibility to **Private**, add the intended trusted testers, choose
      **deferred publishing**, then submit for review.
- [ ] Record the date review completes. The staged approval expires 30 days
      later and reverts to a draft that must be resubmitted.

## Private trusted-tester release

- [ ] Store review approved and every follow-up resolved.
- [ ] Approved package verified against `PACKAGE-RECEIPT.json`.
- [ ] Live pilot passed on the exact package.
- [ ] JPop has explicitly approved the limited test release.
- [ ] Testers are told the app is not yet verified by Google. Store trusted
      testers are not OAuth test users; each consumes one slot of the
      100-new-user cap.

## Public release

- [ ] Google restricted-scope verification approved and assessment
      determination recorded.
- [ ] Approved package re-verified and the live-account Chrome pilot repeated
      on the installed version.
- [ ] Staged approval still inside its 30-day window. If it has expired, or
      Google's verification is still pending as it nears expiry, resubmit for
      review. Do not publish early only to save an approval.
- [ ] JPop changes visibility from Private to Public in the dashboard and
      publishes. A changed visibility must be published manually once before
      any API publish works.
- [ ] Opt into Verified CRX Uploads only after its separate signing key is
      generated, securely backed up, and recovery-owned.

JPop's personal Google and Store actions must occur in JPop's own browser, not
in a personal Google session on ClawPop. Work in the dedicated Cloud project
runs under Sean's own delegated Google identity and may happen on ClawPop.

Do not manually publish the Private release until Store approval, exact-byte
revalidation, and the live-account Chrome pilot all pass. Do not manually
publish Public until Google verification has also passed.
