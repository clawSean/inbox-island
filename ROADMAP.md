# ROADMAP — Inbox Island

Future sequencing only. Current truth and blockers live in `STATUS.md`.

## 1. Freeze the Chrome-first 0.5.0 candidate

- Use Google's documented Chrome Extension OAuth client and
  `chrome.identity.getAuthToken()` with only `gmail.readonly`.
- Keep access tokens in memory only and remove them from Chrome's Identity
  cache after each bounded run and on Disconnect.
- Remove Arc/Dia from initial public support claims; retain their provider-error
  receipts as the reason for the boundary.
- Run the complete source, unit, classifier, synthetic, browser, build,
  validator, UI, and disposable exact-build Chrome OAuth gates.
- Build, extract, byte-compare, scan, hash, and independently revalidate the
  exact Store ZIP.

**Advance when:** the exact `0.5.0` package is clean, reproducible, and tied to
the Chrome chooser proof with zero pre-consent Gmail requests.

## 2. Promote once, then complete the live-account pilot and video

- Done 2026-12-15: Sean's Google identity holds the project-scoped Editor role
  on the dedicated `inbox-island` project.
- Through that identity, remove the unused Web OAuth client once confirmed
  unused, finish Branding/Data Access, verify the domain by proving site
  control, and promote Audience from Testing to In Production before consent.
- Do not create or maintain test users. Before the Private release, allow only
  Sean's designated pilot identity through Google's unverified-app warning;
  this uses one slot of Google's cap of 100 new users in total.
- Run the submitted build in Google Chrome: disclosure, authorization,
  returned-address confirmation, bounded sync, Gmail thread open, token cleanup,
  Disconnect, and local-data clear.
- Record one continuous English verification video using the script in
  `resources/GOOGLE-OAUTH-VERIFICATION.md`.
- Add regressions only for repeatable product failures; rebuild if bytes change.

**Advance when:** the exact package completes a visible authorized-account run
without raw-data persistence, unexpected network traffic, or account drift.

## 3. Submit Chrome and Google reviews in parallel

Both submissions follow the live pilot; neither waits for the other.

- Use the frozen **Inbox Island** public name consistently in the manifest,
  Store, website, OAuth branding, privacy policy, and video.
- On JPop's authenticated device, upload the exact ZIP to Store item
  `jeemdbgakejlmmmbngpihndfkjiddbhl`, complete listing/privacy/test fields
  after confirming every state-dependent sentence is true, set visibility to
  Private with the intended trusted testers, choose deferred publishing, and
  submit.
- In the dedicated `inbox-island` GCP project, submit Branding and then the
  restricted-scope verification packet and video from Sean's delegated project
  access.
- Follow Google's official channel for assessment determination and questions.

**Advance when:** Chrome review and Google's branding/data-access review are
both submitted with receipts and no paused follow-up.

## 4. Private trusted-tester release

- After Store approval, download or inspect the Store-approved package and
  verify it against the frozen receipt.
- Repeat the visible live-account smoke on the approved version, then publish
  with Private visibility.
- Keep the tester group small and tell testers the app is not yet verified by
  Google. Store trusted testers are not OAuth test users; each one consumes a
  slot of the 100-new-user cap.
- Do not use Unlisted as an access control: anyone with the link can install.
- Track the staged approval's expiry date. An approved submission must be
  published within 30 days or it reverts to a draft and needs resubmission.

**Advance when:** the Private listing installs for a trusted tester and the
installed extension completes the Gmail flow.

## 5. Public release after Google's verification

- Wait for Google's restricted-scope approval and its security-assessment
  determination. Store approval alone does not open this gate.
- Revalidate the package and repeat the live-account smoke and clean-Disconnect
  proof on the installed version.
- Change visibility from Private to Public in JPop's dashboard and publish. A
  changed visibility must be published manually once before any API publish
  works. If the staged approval has expired, resubmit first; do not publish
  early only to save an approval.
- Do not plan a percentage rollout: Google offers it only to items with more
  than 10,000 seven-day active users.
- Enable Verified CRX Uploads only after the separate signing key is generated,
  backed up, and recovery-owned.
- Verify the listing, install, auth, sync, privacy, support, and source links.

**Advance when:** the public listing and installed extension are live, exact,
usable, and supported by the approved Google OAuth project.

## 6. Post-launch quality

- Collect explicit user corrections; never silently capture mailbox content.
- Measure Needs-you capture, false-important rate, uncertainty, and latency on
  natural cases.
- Add incremental `history.list`, storage stress, multi-account, update,
  downgrade, and uninstall proof after the core release is stable.
- Revisit Arc/Dia only through a Google-approved cross-browser authorization
  architecture; do not restore direct legacy implicit OAuth by convenience.
