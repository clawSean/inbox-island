# Chrome Web Store reviewer instructions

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

As of 2026-12-16, the External Google OAuth
project is In Production and has no test-user dependency. Its restricted
`gmail.readonly` scope has not yet been verified by Google.

No shared Google password, token, or mailbox is provided. A reviewer who wants
to exercise Gmail can use their own Google identity through Google's normal
authorization flow.

Prerequisites: desktop Google Chrome, with a Google account that has Gmail
available to that Chrome profile. Chrome may ask the reviewer to sign in or
choose an account.

1. Open **Open full triage** and read the disclosure beside **Connect Google
   in Chrome**. No authorization request has been made yet.
2. Click **Connect Google in Chrome**. In a profile not signed in to Chrome,
   Chrome first shows its own sign-in page and may offer optional sync;
   otherwise Google's account chooser opens. Chrome sync is not required.
3. Google shows "Google hasn't verified this app". Continue through
   "Go to Inbox Island (unsafe)". The consent screen lists one permission:
   "View your email messages and settings."
4. Approve the single read-only Gmail permission. Inbox Island then displays
   the Gmail address returned by Google. No messages have been listed yet.
5. Click **Sync selected account**. Inbox Island reads a bounded recent
   Inbox/Sent slice with read-only Gmail API requests and groups the threads.
6. Open one result and choose **Open in Gmail** to open Gmail. In a newly signed-in
   Gmail session, the first attempt may land on the inbox; choose the link
   again. Inbox Island itself does not change the mailbox. Viewing the thread
   in Gmail may mark it read, as Gmail normally does.
7. Choose **Disconnect Gmail**. Inbox Island forgets the in-memory token,
   asks Chrome to clear its cached token for the extension, and clears saved local
   triage. Disconnecting does not revoke Google's grant; that is done at
   https://myaccount.google.com/connections.

Google's authorization may not complete for every account. Organization
administrator controls, account protections such as Advanced Protection, or
Google's pre-verification cap on new users can block it, and Inbox Island
cannot override those. The disconnected demo remains the credential-free
review path.
