---
area: Inbox
status: built
verified_against: frontend@1bb6aa5d, backend@577bae44
verified_on: 2026-10-06
---
# Inbox

## What it does
The Inbox is one screen (`/inbox`) where a team reads and answers its email, text messages and calls. Email comes from **Gmail** mailboxes the team connects through Google's hosted sign-in. Gmail is the only supported provider today (owner decision, 2026-10-09). Threads sync in the background, open in a reader, and can be replied to, forwarded, starred, archived, deleted and labelled. SMS conversations run on the workspace's own phone numbers, with picture messages (MMS) attached inside the SMS thread. The Calls tab is the workspace call log plus the in-browser dialer. The "All" tab is a merged, newest-first feed across email, SMS/MMS and calls. Everything is workspace-shared: every member sees every connected mailbox, every SMS conversation and every call. Recipients of automated email can opt out on a public unsubscribe page.

## Screens
| Route (app) | Prototype page id | Purpose |
|---|---|---|
| `/inbox` (default tab: Email; deep links `?channel=`, `?thread=`, `?call=`, `?conversation=`) | `inbox` | Channel tabs: All, Email, SMS, Calls inline; Push, In-app (and an MMS pointer) under "More". |
| `/inbox` → All | `inbox` (tab `all`) | Merged feed from `GET /inbox/feed`, with cross-channel search. A row click switches to the item's tab. Hidden behind the connect prompt until a mailbox exists. |
| `/inbox` → Email | `inbox` (tab `email`) | Folder rail (Inbox, Starred, Drafts, Sent, Archived, Trash), workspace labels, connected mailboxes, thread list with filter chips, reader, inline reply composer. |
| `/inbox` → SMS | `inbox` (tab `sms`) | Conversation list, thread with inline MMS, composer with sender-number picker and segment counter, "New message" modal. |
| `/inbox` → Calls | `inbox` (tab `calls`) | Call log with filter chips, call detail with editable notes, "Log a call", inline dialer. Covered in detail in `phone-and-sms-setup.md`. |
| `/inbox` → Push / In-app (under "More channels") | `inbox` (More → Push / In-app) | Read-only notification history. Owned by the Notifications area. |
| Compose modal (Email tab, All-tab "Compose" menu, quick-add) | `EmailComposeModal` | New email from a chosen mailbox. |
| `/settings?tab=integrations` → email accounts card | `settings-integrations` | List, connect, reconnect and disconnect mailboxes. Shared with the Integrations area. |
| `/unsubscribe/[token]` (public, outside the app shell) | none | Recipient confirms opt-out from an automation email. |

## Behaviour and rules
**Mailboxes**
- Connect posts `serviceType: "Google"` and sends the browser to Google's hosted consent page. The backend also accepts `Office365`, `Exchange`, `EWS` and `IMAP` (`inbox/service.go` `mapServiceType`), but only Gmail is offered: Microsoft 365 waits on SCRUM-1043 and the IMAP path is untested. See Known gaps for what the app shows today.
- The callback returns to `/inbox?connected=1`, and the modal then polls until the account appears. On failure it returns `?error=<reason>` (`invalid_state`, `not_completed`, `connect_failed`, `plan_limit_reached`).
- Each connected mailbox in the folder rail shows one of: Synced, Syncing…, Sync error, or Reconnect needed (an expired or failed grant). An unknown status is shown as an error and never as healthy. Separately, the top bar shows a workspace-level pill: "Checking mailbox…", "Mailbox status unknown", "Inbox not synced", or "<provider> · reconnect needed". A healthy mailbox shows no top-bar pill, by product decision.
- A status footer under the inbox reads "N accounts · live sync", "N accounts · reconnect needed", or "No mailbox connected".
- The first sync backfills 30 days. After that, a webhook drives incremental sync on the worker. Message bodies and attachments are not stored: they are fetched from the provider when a thread is opened (`internal/modules/inbox`).
- Plan cap `mailboxes`: a trial gets 0 (no mailbox until a plan is bought). Solo gets 1. Team, Pro and Business get 1 per user, with add-on mailboxes up to a ceiling. The cap is checked at connect (422 `PLAN_LIMIT_REACHED`) and again at the callback. The frontend checks it in advance with `useCapGate("mailboxes")` and offers the owner a "$5/mo" add-on. Reconnect is never blocked by the cap.
- Disconnect permanently deletes the account and all its synced threads and messages. It cannot be undone.

**Email threads**
- The list uses cursor pages with infinite scroll. Filters `unread`, `starred` and `needs-reply` (which maps to `unread`) run on the server. "With deals" runs in the client, with a bounded auto-loader of 5 pages. Search is debounced by 300 ms.
- Opening an unread thread marks it read right away in the UI and also marks it read at the provider. Star, archive and delete call the provider.
- The reader renders HTML in a sandboxed iframe with a strict CSP (no scripts, no remote images). Inline `cid:` images go through the authenticated proxy. A message whose body failed to load shows a quiet "couldn't load" note.
- The CRM context strip shows the matched contact, plus a deal chip when the contact has a linked deal, and a "View contact" link.
- Sequence-sent mail shows a "Sequence · <name>" chip in the list and a "Sent automatically by…" line with links on the message. Automation-sent mail shows nothing.
- Reply, reply-all and forward use the inline composer. Reply-all is disabled on one-to-one threads. Compose has From (mailbox picker), To, Cc, Bcc and Subject, a rich-text body with links, attachments and Save draft. Attachments are capped at 20 MiB in total and 100 files, sent inline and never stored. A single download is capped at 25 MiB.
- Sends accept an optional `Idempotency-Key`. A failed send shows a toast. A failed mark-read stays silent.

**Labels**
- Workspace labels are listed from `GET /inbox/labels`. Owners and admins can create, rename, recolour and delete them: name 1–60 characters, colour `#RRGGBB`. Any member can apply or remove a label on a thread.
- No label shows a count. Clicking a label in the rail does not filter the list.

**All feed**
- The feed covers email, SMS, MMS and calls only. Push and in-app notifications never appear in it. Rows are two lines with a channel badge (icon and label) and carry no subject or star. A call with no summary reads "No summary".
- The tab badge comes from the feed's own unread rollup. Clicking an email row selects that thread in the Email tab. MMS rows open the SMS tab. Call rows open the call.
- The "Compose" menu on All offers Email, SMS and Call. Each option is disabled with a reason: "No mailbox", "No number" or "Not ready".

**SMS conversations** (send rules: see `phone-and-sms-setup.md`)
- The conversation list polls every 5 s. Previews show only the direction ("New message" / "You sent a message"); the backend does not provide message text for previews.
- Replies are sent from the thread's own number, which is never replaced by the workspace default. "New message" reuses an existing thread's number for that recipient. Otherwise it lets the backend choose the sender.
- A thread whose contact texted STOP shows an "opted out" banner in place of the composer. A START reply re-enables the thread.
- Inbound MMS media shows in the thread and in a media gallery. Outbound media is uploaded to workspace storage first (`POST /files`), with at most 10 parts. "Attach media" is blocked by the `attachment_bytes` storage cap. Sending text alone is never blocked by plan caps.
- An empty prepaid wallet blocks a send (402 `WALLET_INSUFFICIENT_BALANCE`). The UI shows an empty-wallet notice and no toast.

**Unsubscribe and compliance footer**
- Automation (flow) emails include a footer with the workspace mailing address and a per-recipient unsubscribe link (`<frontend>/unsubscribe/<token>`). Manual reply and forward include the address only, with no link (`inbox/compliance.go`). An automation email step fails (no auto-retry) while the workspace compliance mailing address is empty (`automations/service/executor_email.go`). The unsubscribe base URL is optional: when it is empty, the link falls back to `<frontend>/unsubscribe`; it is only for a workspace on a vanity domain.
- The unsubscribe page never submits when it loads. It shows no address or workspace. It sends `POST /unsubscribe/{token}` only after an explicit click. The result writes a permanent suppression and ends live enrollments. Error states: invalid link (400, no retry), too many attempts (429, retry), generic failure (retry), incomplete link.
- No `List-Unsubscribe` header is sent, because the provider API cannot set custom headers.

**What blocks a send to a suppressed or do-not-contact recipient** (checked against the backend)
There are two stop lists. The workspace suppression list (`suppressions`, `/suppressions` API; channels `email`, `sms`, `calls`, or `all` = do-not-contact) is written by the unsubscribe page and by owners/admins on a contact's Communication preferences. Telephony's `sms_suppressions` is written only by an inbound STOP and cleared by START.
- **Automation and sequence sends (email and SMS):** blocked. The flow runner's suppression gate checks every send step at dispatch against the suppression list (and, for SMS, also `sms_suppressions`). A suppressed contact's step is skipped and the enrollment exits as "Suppressed from this channel" (`automations/runner/gate_suppression.go`, `adapters/automations/suppression.go`).
- **Manual SMS (`POST /telephony/sms/send`):** blocked only for numbers in `sms_suppressions`, that is after a STOP: 409 `TELEPHONY_RECIPIENT_OPTED_OUT` (`telephony/sms_service.go`). An SMS or `all` row on the suppression list does not block a manual text.
- **Manual email (compose, reply, forward via `/inbox/...`):** not blocked. `inbox/send.go` performs no suppression lookup, and the inbox composers do not check either.
- **Calls:** not blocked. No voice path reads either list; `calls` rows are stored but never enforced.
- In the app, the only UI-side checks are the contact page's quick actions (disabled by the matching suppression row; see `contacts.md`) and the stage bulk flows' consent check. The inbox composers, the New SMS modal and the dialer check no suppression list. The one exception is the SMS thread: it reflects a STOP opt-out by locking its composer and showing an "Opted out" chip on the conversation row. A New SMS to an opted-out number is refused by the server (409 `TELEPHONY_RECIPIENT_OPTED_OUT`).

**Do-not-contact rules for manual sends** (decided 2026-12-24, see [2026-12-do-not-contact.md](../../decisions/2026-12-do-not-contact.md); backend change pending SCRUM-1436, app messages pending SCRUM-1438). The app messages go live before or together with the backend change. Until then, the "not blocked" lines above still describe the live app.
- The server checks the workspace suppression list on every manual email, text and outbound call sent through nrtur, on web, mobile and the API. The `mailto:` links on the lead page and in the contact page's About panel open the computer's mail app and skip the check (see Known gaps).
- A row blocks its own channel; an `all` row blocks every channel. An email unsubscribe writes an `email` row, so it blocks new emails and forwards, and does not block texts or calls. Those are blocked only by an `sms`, `calls` or `all` row, and texts also by STOP.
- An email reply to somebody who wrote to us in that thread is allowed after a marketing-only unsubscribe. A row that covers all messages, not only marketing, blocks the reply too. This exception is for email only: a text is checked the same way whether or not it answers one.
- An unsubscribe made by the person is permanent: removing it is refused with 422 `SUPPRESSION_PERMANENT`. A row added by an owner or admin can be removed, and removing it lifts the block.
- One blocked person in To, Cc or Bcc refuses the whole email. The answer is 409 `SUPPRESSED`, and `details[]` names each blocked person, the reason and the field.
- A row on any of a person's addresses counts for all of them on that channel. For example, an `email` row on an old lead email also blocks the contact's current email. An `all` row on any address blocks every channel.
- "A person" here is every contact and lead that shares the address. So one lead's `calls` or `all` row also blocks calls to an office line that other leads share.
- Deleting the contact or lead does not lift the block.
- Scheduled emails are checked when they are scheduled and again when they are due. If one is refused when it is due, it is marked `failed` with the reason. Nobody is asked to try again.
- A blocked text (409 `SUPPRESSED`) or call costs nothing. On a blocked call the rep hears a spoken message.
- STOP works as before and is checked first (409 `TELEPHONY_RECIPIENT_OPTED_OUT`). A STOP from one of a person's numbers also blocks manual texts to their other numbers. Those answer 409 `SUPPRESSED` with reason `unsubscribed`. There is no row in the list to remove: only START from the number that sent STOP lifts it. Today the SMS thread shows this case as "Couldn't deliver" (`smsView.ts`; SCRUM-1438).
- If the list cannot be read, nothing is sent: 503 `SUPPRESSION_CHECK_UNAVAILABLE`, and the user is asked to try again. A call gets a spoken "try again" message. A scheduled email that is due tries the list again for about 20 seconds and is then marked `failed`.

**Routing (built)**
- Inbound email and SMS are matched to contacts by email address or phone number (`contact_identifiers`). Unknown senders stay unmatched, and no lead is created automatically.
- An inbound reply on a thread that a sequence sent ends that enrollment (inbox inbound observer). Email and SMS write timeline activities that link back to the thread.
- Calls logged before a contact or lead existed are linked to it afterwards (call-link backfill).

## Permissions
- **Any active member** (owner, admin or member): read every mailbox, thread, SMS conversation and call; connect a mailbox; reconnect; send, reply and forward email; save drafts; star, archive, delete and mark read; apply or remove labels; send SMS; read and edit the call log.
- **Owner and admin only**: disconnect a mailbox (403 otherwise), and create, rename or delete labels (`config:manage`). The frontend hides Disconnect from members with `isWorkspaceManager` (folder rail and the Settings email accounts card), and the label controls with `canManageWorkspaceConfig`. Disconnect asks for confirmation first.
- **Owner only**: buy the mailbox add-on from the cap prompt. Everyone else sees who to ask.
- The unsubscribe endpoint is public. It is authenticated by its signed token and rate limited per IP.

## API
- `GET /inbox/accounts`, `POST /inbox/accounts/connect`, `DELETE /inbox/accounts/{id}`
- `GET /integrations/aurinko/callback` (public), `POST /inbox/webhooks/aurinko` (public)
- `GET /inbox/emails`, `GET /inbox/emails/{threadId}`, `GET /inbox/counts`, `GET /inbox/feed`
- `POST /inbox/emails/{threadId}/read`, `/star`, `/archive`, `/delete`
- `POST /inbox/emails/{threadId}/labels`, `DELETE /inbox/emails/{threadId}/labels/{labelKey}`
- `GET /inbox/labels`, `POST /inbox/labels`, `PATCH /inbox/labels/{key}`, `DELETE /inbox/labels/{key}`
- `POST /inbox/emails/{threadId}/reply`, `POST /inbox/emails/{threadId}/forward`, `POST /inbox/messages`, `POST /inbox/drafts`
- `GET /inbox/emails/{messageId}/attachments/{attachmentId}`
- `GET /sequences/{id}` (sequence chip lookup only)
- `GET /telephony/sms/conversations`, `GET /telephony/sms/conversations/{id}`, `POST /telephony/sms/conversations/{id}/read`, `POST /telephony/sms/send`, `GET /telephony/sms/media/{id}`
- `GET /telephony/calls`, `GET /telephony/calls/{id}`, `GET /telephony/calls/stats`, `POST /telephony/calls/log`, `PATCH /telephony/calls/{id}`
- `GET /notifications`, `GET /notifications/counts` (Push and In-app tabs)
- `POST /unsubscribe/{token}` (public)

## API only (no UI yet)
- **Scheduled send**: `scheduledAt` on compose, reply and forward, at most 365 days ahead; `GET /inbox/scheduled` and `DELETE /inbox/scheduled/{id}` to list and cancel. A cancel and the scheduled send cannot both win: the request that arrives first takes effect.
- `DELETE /telephony/calls/{id}`: soft-deletes a call that was logged by mistake.

## Not built (lives in the vision design)
- Email templates and SMS templates, both the pages and the template picker in compose. There is no email builder.
- AI draft in compose and reply, AI "suggested next steps" chips, and the "AI sort" ordering.
- Schedule send in the UI, Snooze, Mark as unread, "Mark all read", the list Sort control, and filtering by label.
- Microsoft 365 / Outlook connect. The backend accepts the `Office365` service type, but the connect is broken (SCRUM-1043), so the app shows the card disabled, "coming soon".
- Send-time suppression or do-not-contact checks on manual email, manual SMS (beyond STOP) and calls (see Known gaps).
- Mailbox providers other than Gmail: Microsoft 365 / Outlook (SCRUM-1043), Business email / Other over IMAP, Yahoo and iCloud.
- An in-app IMAP/SMTP connect form, and the account-picker and consent steps (consent happens on the provider's hosted page).
- On an unknown sender: the "Create lead" card and "Lead captured from this email" card.
- SMS: merge-variable "Insert" chips, "Link to deal", the shared-media strip in the thread header, separate image, video and file attach buttons (the app has one "Attach media"), the "Configure SMS" button, and the carrier-registration (A2P) banner.
- MMS as its own channel. The MMS tab only points to the SMS tab.
- The "Simulate inbound" demo menu, and the vision footer's "Sending as…" / "Unified inbox · Email · Messages · Calls" text (the app's own status footer is built; see Mailboxes).
- Call recordings, transcripts, talk ratio, voicemail and Hold.

## Known gaps

- **The app's connect dialog still offers non-Gmail providers.** It shows Business email, Yahoo, iCloud and Other as clickable. **Yahoo and iCloud fail**: the frontend sends `serviceType` `Yahoo` / `iCloud`, which the backend rejects with `400 UNSUPPORTED_SERVICE_TYPE`. Business email and Other send `IMAP`, which reaches Aurinko but has not been verified end to end. The design offers Gmail only; FE ticket to match.
- The app shows a decorative "AI sort" label and a Sort button that does nothing (`EmailList.tsx`). Both are cut from the design. The app should drop them as well.
- The app still renders disabled "coming soon" controls: Templates, AI draft and Schedule send in compose; Snooze and More in the reader; Mark all read; label rows. These are cut from the design.
- A feed row for an email outside the loaded Inbox pages opens an empty reader. This needs `starred` on the feed item, which is a backend follow-up.
- The Starred folder has no live count. Labels have no counts.
- No draft list or management exists beyond Save draft (drafts appear in the provider's Drafts folder after sync).
- SMS list previews lack message text, and `contactName` is not yet filled by the backend, so rows show the number with a "CRM" badge.
- The `inbox_labels` cap is unlimited on every tier today, so the label cap gate never triggers.
- **Compliance gap: manual email to a suppressed address is not blocked.** A recipient who unsubscribed, or who has an email or `all` (do-not-contact) suppression row, can still be emailed from compose, reply or forward: neither `inbox/send.go` nor the composers check the suppression list. Only automation and sequence sends are gated. Needs a server-side check at send time (`features/deals/lib/stageConsentGuard.ts` documents the same hole). Fix pending release: SCRUM-1436.
- **Compliance gap: manual SMS and calls ignore the suppression list.** Manual SMS is refused only after an inbound STOP (`sms_suppressions`); an SMS or `all` row added from Communication preferences does not block it. No call path checks suppression at all, so a `calls` row is never enforced. Fix pending release: SCRUM-1436.
- **Compliance gap: two `mailto:` links skip the server check.** The email link on the lead page (`LeadDetailView.tsx`) and the mail icon in the contact page's About panel (`RecordProperties.tsx`) open the computer's mail app, so SCRUM-1436 does not cover them. Fix pending: SCRUM-1438.
- The inbox status footer counts only `status === "error"` as "reconnect needed" (`InboxWorkspace.tsx`). An account in the needs-reconnect state (expired or failed grant) still reads "live sync".
- Microsoft 365 / Outlook is rendered as a disabled "coming soon" card in the connect screens; per the Soon rule it is left out of the design.
- The app has screens the prototype does not: the Reconnect flow, the sequence chip and line, and the unsubscribe page. (The prototype shows per-mailbox sync states and the status footer through a demo toggle, not a real reconnect.)
- Per-IP rate limiting on unsubscribe sits behind the frontend proxy. It is unconfirmed whether the backend reads the real client IP, so recipients could share one bucket.
