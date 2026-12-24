# Do-not-contact rules for sends a person makes (2026-12-24)

Context: automations and sequences already respect the workspace do-not-contact list. Manual emails, texts and calls did not (SCRUM-1436, which includes SCRUM-620). Two questions had to be answered to close that gap.

## Decisions

1. **An email unsubscribe blocks email only.** New emails and forwards to that person are blocked. An email reply is allowed only if the person wrote to us in that same thread. Texts and calls are not affected: they are blocked only by an entry for that channel or by an all-channels (do-not-contact) entry, and texts also by STOP. An entry for all email (not only marketing) or for all channels blocks email replies too. Why: we cannot tell a personal email from a promotion, but answering somebody who wrote to us is a one-to-one message, and unsubscribing from email is not a request to stop texts or calls.
   - Accepted cost: an unsubscribe made by the person is permanent and nobody in the workspace can remove it. One click on the link in an automation email ends every new one-to-one email to that person. Only replies in a thread they wrote in remain.
2. **One blocked person in To, Cc or Bcc refuses the whole email.** The error names the blocked people, so the rep can remove them and send again. This replaces SCRUM-620, which asked to send to the others. Why: a rep must never believe everybody got an email when somebody did not.

Release order: the app messages (SCRUM-1438) go live before or together with the server check (SCRUM-1436).

The rules are in [inbox.md](../docs/areas/inbox.md), [phone-and-sms-setup.md](../docs/areas/phone-and-sms-setup.md) and [contacts.md](../docs/areas/contacts.md).
