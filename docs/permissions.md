---
status: built
verified_against: frontend@1bb6aa5d, backend@577bae44
verified_on: 2026-10-06
---
# Permissions

nrtur has exactly **three roles**:
- **Owner:** one per workspace, the person who signed up.
- **Admin:** set up the workspace.
- **Member:** do the work.

Roles are enforced in the backend by `internal/platform/authz/policy.go` plus checks in each service. A legacy `manager` role still exists in old data and cannot be assigned. It holds admin's *capabilities* (configuration, labels, phone numbers, automations and sequences), but service checks that test for owner/admin literally refuse it: team management (invite, resend, revoke, role change, remove), General settings edits, mailbox disconnect, and pipelines/stages.

There is **no record-level visibility**: every member sees every contact, lead, company, deal, task, conversation and call in the workspace. Record scope (own / team / all), field redaction and "view as role" are vision-only.

## The model in one line

**Members do the work, admins set up the workspace, and the owner holds the money and the workspace itself.**

## Matrix

| Action | Owner | Admin | Member |
|---|:-:|:-:|:-:|
| **Records** (contacts, leads, companies, deals, tasks): view, create, edit, delete, import, export, merge, bulk edit, convert | ✓ | ✓ | ✓ |
| Notes: edit or delete | author only | author only | author only |
| Saved views: personal | creator | creator | creator |
| Saved views: shared, edit or delete | ✓ | ✓ | creator only |
| **Inbox**: read everything, send email and SMS, connect a mailbox (from the Inbox; Settings › Integrations hides Connect from members), label threads, log calls, place calls | ✓ | ✓ | ✓ |
| Inbox: disconnect a mailbox; create, rename or delete labels | ✓ | ✓ | — |
| **Phone numbers**: search, buy, assign, release | ✓ | ✓ | — |
| **Automations and sequences**: view (read-only builder) | ✓ | ✓ | ✓ |
| Automations and sequences: enroll records | ✓ | ✓ | ✓ |
| Automations and sequences: create, edit, activate, pause; folders; test run; retry | ✓ | ✓ | — |
| Automations: delete | ✓ | ✓ | — |
| Sequences: delete or archive | not possible for anyone (no endpoint) | | |
| Deliverability guardrails, workspace automation pause | ✓ | ✓ | — |
| Lead-scoring rules: edit | ✓ | ✓ | read-only |
| **Configuration**: pipelines, stages, statuses, custom fields, compliance, task defaults, general settings | ✓ | ✓ | read-only |
| Contact communication preferences (do-not-contact / suppressions): add or remove (`POST /suppressions`, `DELETE /suppressions/{id}`, `config:manage`; a legacy manager passes) | ✓ | ✓ | read-only |
| Tags: create | ✓ | ✓ | ✓ |
| Tags: delete | ✓ | ✓ | hidden in the UI, but allowed by the API (gap) |
| **Team**: invite, resend, revoke | ✓ | ✓ | — |
| Team: change role, remove | anyone | members only | — |
| Invite as | admin, member | admin, member | — |
| **Billing**: view wallet, usage, unpaid charges | ✓ | ✓ | ✓ |
| Billing: buy or change plan, seats, add-ons, top up the wallet, Stripe portal | ✓ | — | — |
| Billing alerts | ✓ | — | — |
| Delete workspace | ✓ | — | — |
| Duplicates: scan, dismiss, merge (plan feature) | ✓ | ✓ | ✓ |
| Dashboard: Recent Activity and team feed | ✓ | ✓ | hidden in the UI, but the API returns it (gap) |
| Own profile, password, sessions, notification preferences | ✓ | ✓ | ✓ |

Plan limits are checked **before** role checks where both apply. For example, sequences are a Pro and Business feature, so on other plans every role is refused. See [../pricing/pricing.md](../pricing/pricing.md).

## Approved (not built yet)

- **Lead API key** (generate, regenerate, revoke) and **Allow duplicate leads**: owner and admin; members read-only. See [../proposals/2026-10-lead-api.md](../proposals/2026-10-lead-api.md).
- **Email and SMS templates:** everyone can see, insert, create and duplicate templates; editing or deleting one needs its creator, an owner or an admin. See [../proposals/2026-10-message-templates.md](../proposals/2026-10-message-templates.md).
- **Duplicates bulk merge** ("Merge all near-certain"): owner and admin only. Single merge, Not a duplicate and Restore stay open to every member. See [../proposals/2026-10-duplicates-fast-scan.md](../proposals/2026-10-duplicates-fast-scan.md).
- **Private mailboxes and private records:** a private mailbox is readable only by the person who connected it, even by the owner and admins; owners and admins can still disconnect it. Private leads, contacts and deals are visible only to their owner, plus owners and admins. See [../proposals/2026-11-private-mailboxes-and-records.md](../proposals/2026-11-private-mailboxes-and-records.md).
- **Pre-launch permission fixes:** tag delete, other people's call logs and tasks, converted-lead edits and the activity feed become owner/admin only (members keep their own calls and tasks); a read-only workspace refuses every write. See [../proposals/2026-11-pre-launch-permission-fixes.md](../proposals/2026-11-pre-launch-permission-fixes.md).
- **Lead API v2** (named keys, request log): owner and admin create, rename, regenerate and revoke keys and see Recent requests; members see the key list read-only and no log. See [../proposals/2026-10-lead-api-v2.md](../proposals/2026-10-lead-api-v2.md).
- **AI apps:** owner and admin turn it on or off, choose which AI apps are allowed, see and remove every connection, and see Recent AI actions; every member can connect their own AI app and remove it. The AI has the same rights as the person, without delete, direct sending, adding or changing an email or phone on an existing record, changing the main contact on an existing deal, changing who can see a record, starting automated emails or texts, editing a record while a running automation on it can still send a message, creating or editing tasks for other people, reading emails, settings or billing. See [../proposals/2026-12-ai-apps.md](../proposals/2026-12-ai-apps.md).

## Proposed (under review)

- **Call recordings and voicemail:** owner and admin change the settings, download and delete; everyone who can see a call can play it and read its transcript, with two exceptions. A recorded call with no contact plays only for the people on the call, owners and admins; this covers recorded calls with leads. If the number was a private lead's when the call was made and that lead is later converted to a private contact, the lead's owner can play it too. Saving the number as a contact opens nothing. The recordings and voicemails of a deleted private contact play only for its owner at the moment of deletion, plus the workspace's owners and admins. A recorded call that had no contact when it was made keeps its own rule, so the people on that call can still play it. The whole team can hear a voicemail from a private lead's number. A member can't delete a call that has a recording or voicemail. See [../proposals/2026-12-call-recordings-and-voicemail.md](../proposals/2026-12-call-recordings-and-voicemail.md).

## Known gaps (code, not design)

- **The activity feed is not role-checked in the API.** `GET /activities` has no role gate, so a member can fetch the whole workspace's activity feed through the API. Only the UI hides it.
- **Tag delete is not role-checked in the API.** `DELETE /tags/{id}` lets any member delete a tag. Only the UI hides the button.
- **Legacy `manager` is half-admin.** It passes capability checks (`authz.Can`) but fails the literal owner/admin checks in team management, General settings, mailbox disconnect and pipelines/stages. Old manager rows should be migrated to admin or member.
- **Calls have no ownership check.** Any member can edit or delete any call log entry.
- **Admins and members on the billing page.** The subscription and invoice cards are mounted for every role, but `GET /billing/subscription` is owner-only, so for others the request is refused and the cards render nothing (one wasted 403 per visit).
