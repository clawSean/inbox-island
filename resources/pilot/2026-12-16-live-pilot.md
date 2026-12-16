# Live Chrome pilot attempt — 2026-12-16

**Result: BLOCKED at Google sign-in. Not a pass.** Google refused the sign-in
on its identifier step, before any password, account chooser, unverified-app
warning, or consent screen. No consent was granted, no token was issued, and no
Gmail API request was made. The signed-in half of the runbook is still unproven.

This file is sanitized: no address, password, code, token, or mail content.

## Candidate under test

| Item | Value |
|---|---|
| Repository HEAD at run time | `ff3391c` |
| Package source commit (receipt) | `6387e10574919ead47585313ddd3497483b1a03b` |
| Store ZIP | `extension/dist/inbox-island-web-store-0.5.0.zip`, 81,486 bytes |
| ZIP SHA-256 (recomputed) | `7dd54e1586f35c59d93a0dfdbaf171c3287a33a0f9d26d1d9ff6a1123dcd464c` — matches `webstore/PACKAGE-RECEIPT.json` |
| Build loaded by the harness | `extension/build`; byte-identical to the extracted ZIP except the development manifest `key` and the internal build marker file |
| Extension | Inbox Island `0.5.0`, ID `jeemdbgakejlmmmbngpihndfkjiddbhl` |
| Browser | Google Chrome `159.0.8154.59`, macOS arm64 |
| Harness | `scripts/run-profile-free-oauth-probe.mjs --browser chrome --exact-build --live-pilot-wait` (unchanged) |
| Pilot identity | owner-authorized QA Google account; address SHA-256 prefix `eca8c5654223…` |

Nothing under `extension/` and no ZIP was rebuilt or modified.

## What happened

Sign-in was driven over the harness's DevTools connection: the account
identifier was read from the credential manager inside a script and typed
straight into Google's field. The password was never read, because the flow
never reached a password step.

| # | Screen (exact visible text) | Action |
|---|---|---|
| 1 | Extension page: **Connect your Gmail.** with the disclosure "Connecting Google in Chrome means you agree to let Inbox Island read addresses, subjects, and message text from a bounded recent Inbox/Sent slice for on-device triage. It does not send that data to an Inbox Island server or cloud AI." | Harness clicks **Connect Google in Chrome** |
| 2 | `accounts.google.com/v3/signin/identifier` — "**Sign in to Chrome** / Use your Google Account / Email or phone / Forgot email? / Not your computer? Use Guest mode to sign in privately. Learn more about using Guest mode / Create account / Next" | Typed the QA identifier, clicked **Next** |
| 3 | `accounts.google.com/v3/signin/rejected` — "**Couldn’t sign you in** / This browser or app may not be secure. Learn more / Try using a different browser. If you’re already using a supported browser, you can try again to sign in. / Try again" | Stopped. No retry, no workaround |

Screenshots: `01-signin-identifier.png` (before any input) and
`02-signin-rejected.png`. Neither shows an address.

The account chooser, the unverified-app warning, and the consent screen were
**not reached**, so their wording and click path are still unrecorded.

## Runbook steps

| Step | Result |
|---|---|
| Package and receipt agree | PASS |
| Exact build loads with the expected ID, page reaches `ready` | PASS |
| Disconnected demo | PASS, with two observations below (run separately, no sign-in) |
| Clear local data after demo | PASS — 0 cards, all counts 0, the one IndexedDB store (`derived`) holds 0 records, `localStorage` empty |
| Connect opens Google's own page | PASS |
| Sign in and consent | **FAIL — blocked by Google** (screen 3) |
| Returned-address confirmation | NOT RUN |
| Bounded sync and per-category counts | NOT RUN |
| Open one result in Gmail | NOT RUN |
| Disconnect Gmail | NOT RUN (never connected) |
| Clear local data after a real sync | NOT RUN |
| Reconnect once, disconnect again | NOT RUN |

Harness exit for both launches: `{"passed": false, "code": "LIVE_PILOT_FAILED_SAFELY"}`
(produced when the disposable browser was closed after the stop).

### Disconnected demo detail

Run in a second fresh disposable profile with the Google sign-in tab left
untouched at screen 2.

- After **Try demo**: badge **Synthetic demo**, connection label
  **Demo · Gmail not connected**, heading "3 threads likely need you."
- Synthetic counts: Needs me 3, Review 8, Waiting 1, Records 2, Low signal 1,
  All mail 15.
- All 15 cards use `example.test` senders. No `mail.google.com` link exists
  anywhere on the page, and the opened detail pane has no link at all.
- After **Clear local data**: heading "Local triage cleared." / "Local triage
  is gone. Google permission, if previously granted, is unchanged."; all
  counts 0.

Screenshots: `03-demo.png`, `04-cleared.png` (synthetic fixtures only).

## Per-category counts from real mail

None. No sync ran.

## Network and method summary

Recorded per DevTools target (pages, workers, the extension service worker).
Requests made by the browser process itself are not visible to this method.

- Requests originating from the extension page or service worker: **0**.
- `gmail.googleapis.com` requests: **0** (no GET, no mutation).
- Inbox Island server, analytics, telemetry, or model origins: **0**.
- Every recorded request came from Google's own sign-in page:

| Origin | Methods | Sign-in run | Demo run |
|---|---|---|---|
| `https://accounts.google.com` | GET, POST | 4 GET, 4 POST | 4 GET, 2 POST |
| `https://www.gstatic.com` | GET | 16 | 13 |
| `https://play.google.com` | POST, OPTIONS | 5 POST, 1 OPTIONS | 3 POST, 1 OPTIONS |
| `https://fonts.gstatic.com` | GET | 1 | 1 |
| `https://accounts.youtube.com` | GET | 1 | 1 |
| `https://csp.withgoogle.com` | POST | 1 | 0 |

The demo run's Google traffic exists only because the harness always clicks
Connect on launch. The demo itself produced no request.

## Tokens, local data, and cleanup

- No access token was ever issued, so there was none to clear.
- No Google-side grant exists from this run: consent was never shown.
- Both disposable profiles were deleted by the harness; no
  `inbox-island-chrome-oauth-probe-*` directory and no harness Chrome process
  remains.
- Screencast frames captured during the attempt showed the typed identifier and
  were deleted. They are not in this repository.

## Verification video

Not recorded. There is no consent flow to film until sign-in succeeds. Frame
capture through DevTools `Page.startScreencast` worked, and an ffmpeg binary is
already present on this machine, so the capture path is practical once a
session can sign in.

A human recording would need to show, in one take on the exact `0.5.0` build:
the disclosure and the **Connect Google in Chrome** click, Google's sign-in,
the unverified-app warning and its continuation, the consent screen with the
app name and the single read-only Gmail permission, the returned-address
confirmation, **Sync selected account**, one **Open in Gmail**, then
**Disconnect Gmail** and **Clear local data** — with a mailbox whose visible
subjects are safe to publish.

## Differences from the written material

1. **Automation flag was not the cause.** `STATUS.md` records an earlier
   rejection "before the password step" and describes removing Chrome's
   automation launch flag. With that flag absent, Google still rejected the
   sign-in at the same point when the identifier was typed over DevTools. This
   run does not establish which signal Google used.
2. **First Google screen is "Sign in to Chrome", not an account chooser.** In a
   fresh profile, `README.md`, the runbook, and `webstore/TEST-INSTRUCTIONS.md`
   say "account chooser or consent page"; the reviewer will first be asked to
   sign in to Chrome.
3. **The harness does not cover the whole runbook.** It clicks Connect
   immediately and, after consent, runs sync, one thread link, Disconnect, and
   Clear. It has no disconnected-demo step and no reconnect/second-disconnect
   step; those need a manual pass or a harness extension.
4. **Pilot identity wording.** The runbook says to use "only Sean's designated
   Google account"; this run used the separately authorized QA account.
5. **"Confirm the demo disappears."** After Clear the cards and counts are gone
   but the badge still reads **Synthetic demo**.
6. **Disconnect Gmail is visible while not connected**, both before the demo
   and after Clear. Not exercised here; worth a look.
7. `webstore/TEST-INSTRUCTIONS.md` still carries its internal gate saying the
   project is External / Testing; `STATUS.md` records In Production as of
   2026-12-16. The `[CONFIRM ...]` warning-wording marker cannot be resolved
   from this run.
8. The harness reports only the generic `LIVE_PILOT_FAILED_SAFELY`; it does not
   detect Google's `/v3/signin/rejected` page, so it would otherwise wait out
   its 15-minute window.

## Not done

- Sign-in, consent, address confirmation, sync, thread link, Disconnect, Clear
  after sync, reconnect, second disconnect.
- Wording of the unverified-app warning and consent screen.
- Real-mail category counts and GET-only proof against Gmail.
- Verification video.

## Next step

A person must complete Google sign-in by hand in the harness window
(`npm run proof:live:chrome` with `INBOX_ISLAND_PILOT_ACCOUNT_SHA256` set),
typing on the physical keyboard. Whether Google accepts a manual sign-in in a
browser launched with a DevTools port is untested.
