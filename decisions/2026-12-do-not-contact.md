# Do-not-contact rules for sends a person makes (2026-12-24)

Context: automations and sequences already respect the workspace do-not-contact list. Manual emails, texts and calls did not (SCRUM-1436, which includes SCRUM-620). Two questions had to be answered to close that gap.

## Decisions

1. **After a marketing unsubscribe, a new email, forward, text or call to that person is blocked. A reply is allowed only if the person wrote to us in that same thread.** A full do-not-contact entry blocks replies too. Why: we cannot tell a personal note from a promotion, but answering somebody who wrote to us is a one-to-one message.
2. **One blocked person in To, Cc or Bcc refuses the whole email.** The error names the blocked people, so the rep can remove them and send again. This replaces SCRUM-620, which asked to send to the others. Why: a rep must never believe everybody got an email when somebody did not.

The rules are in [inbox.md](../docs/areas/inbox.md), [phone-and-sms-setup.md](../docs/areas/phone-and-sms-setup.md) and [contacts.md](../docs/areas/contacts.md).
