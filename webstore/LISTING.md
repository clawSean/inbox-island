# Store Listing form copy

## Product details

- **Name:** Inbox Island
- **Category:** Productivity
- **Language:** English (United States)
- **Manifest description (132 characters maximum):**

  > Prioritize recent Gmail locally, without changing your mailbox or sending mail to an Inbox Island server.

## Detailed description

> Inbox Island helps you find recent Gmail threads that likely need a reply or
> attention, without Inbox Island changing your mailbox.
>
> You connect the Google account available through Chrome and start each sync.
> Inbox Island supports Google Chrome for this first public release. It reads a
> bounded recent Inbox/Sent slice, classifies it in your browser, and groups
> threads into Needs me, Review, Waiting, Records, Low signal, and All mail.
> Each real result links back to Gmail. On a newly signed-in Gmail session, the first click may open the inbox; choosing the link again opens the thread. Viewing mail in Gmail itself may mark it read.
>
> Privacy by architecture:
> • Mail goes directly from Google to your browser.
> • No Inbox Island server, cloud AI, telemetry, ads, or remote code receives
>   mailbox content.
> • Inbox Island holds the short-lived OAuth access token only in
>   extension-page memory and never writes it to extension storage or
>   refreshes it. Chrome may temporarily cache that token as part of browser
>   authorization; Inbox Island requests its removal after every run and on
>   Disconnect.
> • Raw bodies, HTML, attachments, summaries, and OAuth credentials are not
>   stored by Inbox Island.
> • Only minimal account-scoped derived triage state is stored locally.
>
> Google classifies `gmail.readonly` as a restricted scope. It can read mailbox
> content, but Inbox Island cannot send, reply, edit, label, archive, delete, or
> mark messages read. Inbox Island voluntarily limits each run, but the Google
> grant itself is broader than that runtime limit.
>
> Try the disconnected synthetic demo without a Google account. Triage is
> advisory; Gmail remains the source of truth.

## URLs

- **Official URL / homepage:** https://inboxisland.jpop.cloud/
- **Privacy policy:** https://inboxisland.jpop.cloud/privacy/
- **Support:** https://github.com/clawSean/inbox-island/issues
- **Source:** https://github.com/clawSean/inbox-island

All four URLs are publicly reachable (rechecked 2026-12-15). Reachability is
not ownership proof. Two separate verifications are still open:

- **Store Official URL field.** Its pull-down lists only sites verified in
  Search Console for the Google account signed in to the Developer Dashboard.
  The Store publisher account is not recorded yet; if JPop submits the
  listing, that verification and the dashboard step happen in JPop's account
  on JPop's own device.
- **Google OAuth authorized domain.** A project Owner or Editor can do this, so
  the delegated `seancrustacean@gmail.com` identity is eligible. Eligibility is
  not verification: the account must still prove control of the site in Search
  Console, which depends on actual DNS or site access.

## Graphic assets

- Store icon: `assets/store-icon-128.png` (`128×128`)
- Screenshot 1: `assets/screenshot-01-needs-you.png` (`1280×800`)
- Screenshot 2: `assets/screenshot-02-low-signal.png` (`1280×800`)
- Promo tiles/video: optional and intentionally deferred.

Both screenshots contain synthetic `.example.test` data only and were rendered
with zero external requests.
