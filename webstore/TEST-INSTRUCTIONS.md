# Chrome Web Store reviewer instructions

> **Internal pre-paste gate. Do not paste this block into the Store.**
>
> Status on 2026-12-15: the Google OAuth project is **External / Testing**, not
> In Production. The live signed-in Gmail pilot has not been run, no
> demonstration video exists, and nothing has been uploaded or submitted.
>
> The "Gmail path" section below describes the planned state. Before pasting:
>
> 1. Confirm in the Google Auth Platform console that Audience shows In
>    Production and no test-user list is in use. Replace `[DATE]` with the date
>    that was observed.
> 2. Confirm the exact-package live pilot passed, and replace the bracketed
>    warning wording with what Google actually displayed.
> 3. Add the video line only if a sanitized video exists; otherwise delete it.
> 4. Delete every `[CONFIRM ...]` marker. If any item is not true, do not paste
>    the Gmail path as written.

No credentials or Google account are required to review the packaged UI and
classifier through the disconnected demo. The first public release supports
Google Chrome only. The demo does not exercise the Gmail integration; that
flow is described under "Gmail path".

## Disconnected demo

1. Install the submitted package.
2. Click the Inbox Island toolbar action.
3. Choose **Open full triage**.
4. Choose **Try demo**.
5. Confirm the page labels the data **Synthetic demo** and **Gmail not
   connected**.
6. Inspect Needs me, Review, Waiting, Records, Low signal, and All mail.
7. Confirm synthetic results have no functional **Open in Gmail** link.
8. Choose **Clear local data** and confirm the demo state clears.

The demo uses bundled `.example.test` fixtures, makes no Google/Gmail request,
and requires no test credentials.

## Gmail path

`[CONFIRM BEFORE PASTING: not true as of 2026-12-15]`
As of `[DATE]`, the External Google OAuth
project is In Production and has no test-user dependency. Its restricted
`gmail.readonly` scope is under Google review and is not yet verified.

No shared Google password, token, or mailbox is provided. A reviewer who wants
to exercise Gmail can use their own Google identity through Google's normal
authorization flow.

Prerequisites: desktop Google Chrome, with a Google account that has Gmail
available to that Chrome profile. Chrome may ask the reviewer to sign in or
choose an account.

1. Open **Open full triage** and read the disclosure beside **Connect Google
   in Chrome**. No authorization request has been made yet.
2. Click **Connect Google in Chrome**. Google's own account chooser or consent
   page opens.
3. Because verification is pending, Google is expected to show its standard
   unverified-app warning before consent. `[CONFIRM BEFORE PASTING: exact
   wording from the live pilot; typically "Google hasn't verified this app",
   continued through "Advanced" and "Go to Inbox Island (unsafe)"]`
4. Approve the single read-only Gmail permission. Inbox Island then displays
   the Gmail address returned by Google. No messages have been listed yet.
5. Click **Sync selected account**. Inbox Island reads a bounded recent
   Inbox/Sent slice with read-only Gmail API requests and groups the threads.
6. Open one result and choose **Open in Gmail** to confirm it targets that
   thread. Nothing in Gmail is changed.
7. Choose **Disconnect Gmail**. Inbox Island forgets the in-memory token,
   clears Chrome's cached token for the extension, and clears saved local
   triage. Disconnecting does not revoke Google's grant; that is done at
   https://myaccount.google.com/connections.

Google's authorization may not complete for every account. Organization
administrator controls, account protections such as Advanced Protection, or
Google's pre-verification cap on new users can block it, and Inbox Island
cannot override those. The disconnected demo remains the credential-free
review path.

`[CONFIRM BEFORE PASTING: include only if recorded]` A sanitized end-to-end
video of this flow on the submitted package, showing no real message prose
beyond what is needed: `[VIDEO URL]`
