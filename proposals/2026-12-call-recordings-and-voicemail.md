---
title: Call recordings and voicemail, with transcripts and summaries
status: proposed        # proposed | approved | in-progress | built | dropped
owner: Qamar Ul Islam
area: docs/areas/phone-and-sms-setup.md, docs/areas/inbox.md, docs/areas/contacts.md, docs/areas/leads.md, docs/areas/notifications.md, docs/areas/billing.md, docs/permissions.md, pricing/pricing.md
screens: [settings-phone-numbers, inbox, contact-detail, lead-detail, settings-notifications, settings-billing]
tickets: [SCRUM-1435 (planning); SCRUM-1320 and SCRUM-1321 will be rewritten; build tickets come after approval]
created: 2026-12-24
---

# Call recordings and voicemail, with transcripts and summaries

## Problem
- **No voicemail.** When nobody answers, the call rings for 25 seconds and ends. The caller can't leave a message, and the team sees only "Missed call".
- **No recordings.** After a call, the only record is what the rep typed. Details are lost, and a teammate who takes over has to ask the customer again.

## Proposal
Two releases, one design.

**Release 1: Voicemail.** Callers can leave a message. The team can play it, read it and see a short summary.

**Release 2: Call recordings.** An admin can turn on recording for each phone number. After the call, the team gets the audio, a transcript with speakers and times, and a short summary.

**Screens** (design.nrtur.io). A **Recordings** preview toggle on `settings-phone-numbers` and on the Calls tab of `inbox` switches between the states: all on, all off, balance empty, Solo/Team, and member view.
- `settings-phone-numbers`: each number has a **Voicemail and recording** panel. Below the list is **Keep recordings and voicemails for**. A notice shows when voicemail is off.
- `inbox` (Calls tab): voicemails with a "new" dot, the player, the summary, the transcript, the **Recording** sign with **Stop recording**, and the empty-balance notice.
- `contact-detail` (timeline and softphone): the same player on the call card, and the same sign in the softphone. `lead-detail` works the same way; the sample data shows it on contacts only.
- `settings-notifications`: "Missed call" becomes "Missed call or voicemail".
- `settings-billing`: the Add credit dialog explains what happens to incoming calls when the balance is empty.

## Rules

### Release 1: Voicemail

**Turning it on**
- One switch per phone number. **Off by default**, for existing and new numbers.
- While it is off, owners and admins see a notice in Settings › Phone numbers with a **Turn on voicemail** button.

**Greeting**
- **Standard:** "Sorry, we can't take your call right now. Please leave a message after the tone."
- **Your own text:** up to 300 characters, read by a computer voice. If it is empty, the standard greeting plays.
- There is no audio upload.

**What the caller hears**
- If nobody answers in 25 seconds, everyone declines, or nobody is online, the greeting plays, then a tone.
- A message can be up to **2 minutes** long.
- If the caller hangs up before the tone, or leaves less than 2 seconds, it stays a normal missed call.
- Only incoming calls can have a voicemail. The outcome **"Left voicemail"** is something else: a rep left a message on someone else's phone. The **Voicemails** filter shows only real messages, not that outcome.

**New and listened**
- "New" is shared by the team. A voicemail is **new until one person plays it**. Then it is "Listened to by {name}" for everyone.
- Opening the call or reading the transcript does not change it. Only Play does.

**Notifications**
- One notification, not two. If the caller leaves a message, the team gets **"New voicemail"** instead of "Missed call".
- It goes to the same people as a missed call, in the bell and as a phone push, and follows the same on/off setting (`call.missed`).
- The app waits for the message to finish before it notifies, with a time limit. If the voicemail result never arrives, the normal "Missed call" goes out.
- The push shows the caller and the length. It never shows the transcript, because a phone's lock screen is public.

### Release 2: Call recordings

**Turning it on**
- Two switches per number: **Record incoming calls** and **Record outgoing calls**. Both are **off by default**.
- Turning one on asks for a confirm. It says what the other person will hear, and that the customer is responsible for following recording laws.
- When a switch is on, every call in that direction is recorded from the start. A rep can't start a recording by hand.

**The message**
- One fixed text for every customer: **"This call is recorded and transcribed."** It can't be edited or turned off.
- **Incoming:** the caller hears it before the phones ring.
- **Outgoing:** the person hears it when they pick up, before they are connected. The rep hears ringing until it ends.
- **If the message can't play, the call is not recorded.** The call still goes through.
- The message must be part of the recording, because some places require it. This must be proven with test calls before release (see "Checks before release").
- We save that the message was played, and when.

**During the call**
- Everyone in nrtur who is on a recorded call sees the **Recording** sign, on web and mobile, for as long as it records.
- The dialer says "This call will be recorded" before the rep calls.
- The rep can **Stop recording**. It can't start again on that call. The part before it is kept, and the call shows who stopped it and when.
- Customers should stop the recording before someone reads out a card number. nrtur does not remove card numbers from audio or text. Recording is not offered for health data (HIPAA).

### Both: player, transcript, summary

- **Player:** play, pause, move, and 1×, 1.5× or 2× speed.
- **Transcript:** made automatically for every voicemail and every recording. A recording shows who spoke and when; a click on a line moves the audio there. A recording has a search box for its own transcript.
- **Summary:** one or two sentences plus next steps, written by AI from the transcript. It is always marked "Written by AI from the transcript. It can contain mistakes." It doesn't change the outcome, notes, tasks or any field.
- They show in two places: the call in Inbox › Calls, and the call on the contact's or lead's timeline.

| State | What people see |
|---|---|
| Audio is being saved | "Saving the recording. It will show here in a few minutes." |
| Transcript is being written | The player works. "Writing the transcript and summary." |
| Transcript failed after our retries | The player works. "The transcript could not be written", with **Try again** |
| No speech | "No speech was found, so there is no transcript." No invented text and no summary |
| Summary failed | Audio and transcript show; the summary is left out |
| Audio could not be saved | "This recording could not be saved. The call itself was logged." |
| Deleted by a person | "Deleted by {name}." |
| Deleted by the time limit | "Deleted after 1 year, as set in Settings › Phone numbers." |

### Storage and deletion

- We store the audio in private storage, encrypted. The app plays it through our own server after an access check. There are no public links and no carrier links.
- **The carrier's copy (Twilio) is deleted as soon as we have checked our saved file.** If our save fails, we keep the carrier's copy, try again and alert ourselves. We never delete first.
- **Keep recordings and voicemails for:** 30 days, 90 days, **1 year (default)** or forever. It is one setting for the workspace. After that time the audio, transcript and summary are deleted, and the call stays in the call log.
- Choosing a shorter time asks for a confirm, because older items are deleted within a day.
- **Contact or lead deleted:** its audio, transcripts and summaries are deleted **after 30 days**. Restoring the record in that time keeps them. The call stays in the call log.
- **Workspace cancelled:** the chosen time keeps running. "Forever" becomes **1 year after cancelling**.
- **Deleted means deleted:** audio, transcript and summary, with no restore.
- Logs never contain transcript text or audio links.

### Empty balance (changes today's behaviour)

- **Incoming calls don't ring when the balance can't pay for one minute of the call.** Today they always connect.
- The caller goes to voicemail if it is on for that number. If it is off, they hear "Sorry, nobody is available right now" and the call ends.
- The call is logged as missed, and the team is notified as usual.
- A call that is already connected is not cut off by this rule.
- The Calls tab shows everyone a notice. The owner gets an **Add credit** button; others are told to ask the owner.
- Calls ring again as soon as credit is added.
- Incoming **texts** don't change: they still arrive.

### AI provider

- Transcripts and summaries are made with OpenAI. The two sides of a call are recorded separately, so we know who spoke.
- Audio is sent only to make the transcript, and the transcript only to make the summary. Neither is used to train AI models.
- The provider may keep the transcript text used for the summary for up to 30 days, to check for abuse.
- We don't identify people by their voice.

## Permissions

| Action | Owner | Admin | Member |
|---|:-:|:-:|:-:|
| Change voicemail, greeting, recording and time limit | ✓ | ✓ | read-only |
| Play, read and search | ✓ | ✓ | ✓ (calls they can see) |
| Stop recording on their own call | ✓ | ✓ | ✓ |
| Try a failed transcript again | ✓ | ✓ | ✓ |
| Download audio | ✓ | ✓ | — |
| Delete a recording or voicemail | ✓ | ✓ | — |
| Delete a call that has a recording or voicemail | ✓ | ✓ | — |

- **Whoever can see the call can hear it.** Calls of a private contact or lead stay with the people who can see that record, for audio, transcript, summary, search and notifications. Everyone else gets a 404.
- **nrtur staff can't listen or read.** They see only the status and errors.
- Plays, downloads and deletes are saved with the person and time.

## Plan and pricing impact

- **Voicemail:** every plan that has a phone number. Free: nothing is taken from the balance for the time a caller spends in voicemail.
- **Call recording:** **Pro and Business**. Solo and Team see it locked, with a link to the plans.
- **Recording, transcripts, summaries and storage cost the customer nothing extra.** The call itself costs the same as today, from the moment the other person picks up.
- **Moving to a lower plan** stops new recordings. Old ones can still be played until their time limit.
- **Trial:** no change. A trial has no phone number.
- `pricing/pricing.md` has pointers to this proposal. The tables there change at close-out.

## Mobile

- **In version 1:** the **Recording** sign, **Stop recording**, and voicemail playback with the "new" mark.
- **Later:** call recordings, transcripts and summaries on mobile.
- Recording can't be turned on for customers until the mobile version with the sign is released. Otherwise a rep on mobile would be recorded without seeing it.

## Out of scope

- "Ask about this call" (questions to an AI about a call) and search across all calls.
- Uploading or recording your own greeting, or your own recording message.
- Pause and resume, or starting a recording by hand.
- Marking a voicemail as new again, or as listened without playing it.
- Hiding card numbers, share links, email alerts and talk-time reports.
- Better transcript accuracy. A later ticket will compare other tools and settings.

## Checks before release

1. **Test calls prove that the message is inside the recording**, incoming and outgoing.
2. **The legal text.** The owner approves this as CEO and for legal. **No outside lawyer has checked it yet.** Recording laws differ by US state, and nrtur can also call Canada, which we have not researched. The risk is open until someone checks it.
3. The Terms and the privacy policy mention recording, the AI provider and the storage time.

## Open questions

The main choices were made by the owner on 2026-12-24. These smaller ones are new. Merging this PR accepts them as written:

1. **The exact message.** "This call is recorded and transcribed." It mentions transcription because an AI company processes the call.
2. **The confirm when recording is turned on**, which tells customers that they are responsible for recording laws.
3. **Moving to a lower plan** keeps old recordings playable.
4. **Recording waits for the mobile sign.**
