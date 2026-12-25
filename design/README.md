# Design

`index.html` is the whole prototype in one self-contained file (React, Babel and Tailwind from CDNs). It is published to **design.nrtur.io** on every push to `main` that touches this folder.

## Preview locally

```bash
python3 -m http.server 4317 --directory design
```

Then open http://localhost:4317/.

## Page ids

Screens are selected by a page id in `function App()` (`page==='…'`). Refer to screens by these ids in proposals and tickets, never by line number.

| Group | Page ids |
|---|---|
| Auth | `signup` `signin` `forgot-password` `verify-email` `reset-expired` `accept-invite` `connect-ai-app` `unsubscribe` `onboarding-1` … `onboarding-4` |
| Core | `dashboard` `reports` (the activity feed) `tasks` `inbox` |
| Records | `contacts` `contact-detail` `add-contact` `leads` `lead-detail` `add-lead` `companies` `company-detail` `add-company` |
| Deals | `pipeline` `deal-detail` `add-deal` |
| Engage | `engage` `automation-builder` `sms-sequence-builder` `email-sequence-builder` |
| Settings | `profile` `settings-notifications` `settings-general` `settings-team` `settings-compliance` `settings-tasks` `settings-properties` `settings-tags` `settings-statuses` `settings-duplicates` `settings-integrations` `settings-ai-apps` `settings-phone-numbers` `settings-billing` |

In the browser console, `window.__nrturGoTo('<page id>')` jumps to a page. `window.__nrturBillingState(...)` switches the billing page between its states (trial, active, read-only and so on). `window.__nrturTemplates('empty')` empties the template library (`'seed'` restores it). `window.__nrturPrivacy('admin' | 'member-own' | 'member-other' | 'plan-without')` switches the private mailboxes and records preview (proposed). `window.__nrturRecordings('on' | 'off' | 'incoming' | 'empty' | 'team' | 'member')` switches the call recordings and voicemail preview (proposed). `window.__nrturAiApps('on' | 'off' | 'none' | 'readall' | 'member' | 'memberoff' | 'readonly')` switches the AI apps preview (proposed).

## Screens from proposals (not built yet)

The design also shows features that are **proposed** (open PR) or **approved but not built**. Look here before building from a screen:

| Feature | Status | Screens it adds or changes | Spec |
|---|---|---|---|
| Lead API | approved (not built) | `settings-integrations` (Lead API card), `leads` and `lead-detail` (Source "API") | [proposals/2026-10-lead-api.md](../proposals/2026-10-lead-api.md) |
| Billing page polish | approved (not built) | `settings-billing` (wallet history infinite scroll; Plan usage layout and subtitle) | [proposals/2026-10-billing-page-polish.md](../proposals/2026-10-billing-page-polish.md) |
| Email and SMS templates | approved (not built) | `engage` (new Templates tab; `email-templates` and `sms-templates` open it), `inbox` (Templates button in new email, reply/forward, SMS thread and New SMS), `email-sequence-builder` and `sms-sequence-builder` (step editor), `automation-builder` (Send email / Send SMS steps) | [proposals/2026-10-message-templates.md](../proposals/2026-10-message-templates.md) |
| Invite at seat purchase, plus billing copy | approved (not built) | `settings-billing` ("Users added" done state, "K open seats · Invite teammates", the post-checkout "Payment received" dialog, "phone numbers" wording, shorter Add credit dialog), `settings-team` (multi-person Invite dialog and deep link), `settings-phone-numbers` ("local number" wording) | [proposals/2026-10-invite-at-seat-purchase.md](../proposals/2026-10-invite-at-seat-purchase.md) |
| Duplicates: fast scan | approved (not built) | `settings-duplicates` (scan status line, scan states, paging, saved Not a duplicate and Restore, Merge all near-certain; the Duplicates preview toggle switches states); the same view in duplicates mode on `contacts`, `companies` and `leads` | [proposals/2026-10-duplicates-fast-scan.md](../proposals/2026-10-duplicates-fast-scan.md) |
| Live merge fields | approved (not built) | `inbox` (merge fields fill for a known recipient; To suggests contacts and leads; fill panel only for unknown people), `contact-detail` / `lead-detail` / `deal-detail` (Send email opens the in-app composer with the person set) | [proposals/2026-10-live-merge-fields.md](../proposals/2026-10-live-merge-fields.md) |
| Template editor upgrades | approved (not built) | `engage` (Templates › email template editor: formatting toolbar, chips, "/" menu, preview toggle, test send), `inbox` (composers use the same editor), SMS template editor (emoji) | [proposals/2026-10-template-editor-upgrades.md](../proposals/2026-10-template-editor-upgrades.md) |
| Lead API v2: named keys, docs, request log | approved (not built) | `settings-integrations` (key list, New key / Rename / Regenerate / Revoke, View API docs drawer, Recent requests) | [proposals/2026-10-lead-api-v2.md](../proposals/2026-10-lead-api-v2.md) |
| Facebook Lead Ads | approved (not built) | `settings-integrations` (Facebook Lead Ads card: connect, choose pages, forms with mapping, import past leads, Recent Facebook leads, reconnect states), `leads` / `lead-detail` (Source "Facebook", "Created from Facebook Lead Ads") | [proposals/2026-10-facebook-lead-ads.md](../proposals/2026-10-facebook-lead-ads.md) |
| Private mailboxes and private records | approved (not built) | `settings-integrations` and `inbox` (Private / Shared mailbox choice, badges, mailbox settings, thread Private switch), `add-lead` / `add-contact` / `add-deal` and the detail pages (Visibility field, lock icon), `leads` / `contacts` / `pipeline` (lock icon, Private filter), `company-detail` (hidden private records line). The **Privacy** preview toggle switches the viewer and plan states | [proposals/2026-11-private-mailboxes-and-records.md](../proposals/2026-11-private-mailboxes-and-records.md) |
| New lead flow | approved (not built) | `automations` (Lead created and New ad lead received triggers), `lead-detail` (Tracking card with UTM values, on Priya Desai), `settings-integrations` (Lead API docs drawer: new sources, `custom_fields`, `utm_*`, `Idempotency-Key`, new responses) | [proposals/2026-11-new-lead-flow.md](../proposals/2026-11-new-lead-flow.md) |
| AI apps | approved (not built) | `settings-ai-apps` (new page: switch, Read only for everyone, Allowed AI apps, how to connect, connections, Recent AI actions), `connect-ai-app` (new: the Allow screen), `settings-integrations` (AI apps card), `lead-detail` (a note "via Claude", on Priya Desai). The **AI apps** preview toggle switches the states | [proposals/2026-12-ai-apps.md](../proposals/2026-12-ai-apps.md) |
| Call recordings and voicemail | approved (not built) | `settings-phone-numbers` (Voicemail and recording panel per number, Keep recordings and voicemails for), `inbox` (Calls tab: voicemails, player, summary, transcript, a locked recording with no contact, Recording sign, empty-balance notice), `contact-detail` (call card on the timeline, softphone), `settings-notifications` (Missed call or voicemail), `settings-billing` (Add credit dialog text). The **Recordings** preview toggle switches the states | [proposals/2026-12-call-recordings-and-voicemail.md](../proposals/2026-12-call-recordings-and-voicemail.md) |

When a feature ships, its row is removed here as part of the close-out.
