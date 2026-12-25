---
title: Call recordings and voicemail, with transcripts and summaries
status: approved        # proposed | approved | in-progress | built | dropped
owner: Qamar Ul Islam
area: docs/areas/phone-and-sms-setup.md, docs/areas/inbox.md, docs/areas/contacts.md, docs/areas/notifications.md, docs/areas/billing.md, docs/permissions.md, pricing/pricing.md
screens: [settings-phone-numbers, inbox, contact-detail, settings-notifications, settings-billing]
tickets: [SCRUM-1435 (planning), SCRUM-1320 (BE 1), SCRUM-1457 (BE 2), SCRUM-1458 (BE 3), SCRUM-1459 (BE 4), SCRUM-1460 (BE 5), SCRUM-1321 (FE 6), SCRUM-1461 (FE 7), SCRUM-1462 (Mobile 8), SCRUM-1463 (Website 9), SCRUM-1464 (Ops 10), SCRUM-1465 (QA 11), SCRUM-1466 (BE 12), SCRUM-1467 (BE 13), SCRUM-1468 (BE 14), SCRUM-1469 (BE 15), SCRUM-1470 (FE 16), SCRUM-1471 (Mobile 17), SCRUM-1472 (QA 18), SCRUM-1473 (later: transcript accuracy)]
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

**Screens** (design.nrtur.io). A **Recordings** preview toggle on `settings-phone-numbers` and on the Calls tab of `inbox` switches between the states: all on, all off, an incoming call, balance empty, Solo/Team, and member view.
- `settings-phone-numbers`: each number has a **Voicemail and recording** panel. Below the list is **Keep recordings and voicemails for**. A notice shows when voicemail is off.
- `inbox` (Calls tab): voicemails with a "new" dot, the player, the summary, the transcript, the **Recording** sign with **Stop recording**, and the empty-balance notice.
- `contact-detail` (timeline and softphone): the same player on the call card, and the same sign in the softphone. `lead-detail` does not change (see "Contacts and leads").
- `settings-notifications`: "Missed call" becomes "Missed call or voicemail".
- `settings-billing`: the Add credit dialog explains what happens to incoming calls when the balance is empty.

## Rules

### Release 1: Voicemail

**Turning it on**
- One switch per phone number. **Off by default**, for existing and new numbers.
- While it is off, owners and admins see a notice in Settings › Phone numbers with a **Turn on voicemail** button.

**Greeting**
- **Standard:** "Sorry, we can't take your call right now. Please leave a message after the tone. Messages are transcribed by an AI service."
- **Your own text:** up to 300 characters, read by a computer voice. If it is empty, the standard greeting plays. The customer is responsible for what it says, and the screen reminds them to tell callers that an AI service transcribes messages.
- There is no audio upload.

**What the caller hears**
- If nobody answers in 25 seconds, or everyone declines, the greeting plays, then a tone.
- If the number has no active team member to ring, the call goes straight to voicemail. Today such a call is rejected.
- A message can be up to **2 minutes** long.
- If the caller hangs up before the tone, or leaves less than 2 seconds, it stays a normal missed call.
- Only incoming calls can have a voicemail. The outcome **"Left voicemail"** is something else: a rep left a message on someone else's phone. The **Voicemails** filter shows only real messages, not that outcome.

**New and listened**
- "New" is shared by the team. A voicemail is **new until one person plays it**. Then it is "Listened to by {name}" for everyone.
- Opening the call or reading the transcript does not change it. Only Play does.

**Notifications**
- One notification, not two. If the caller leaves a message, the team gets **"New voicemail"** instead of "Missed call".
- It goes to the same people as a missed call, in the bell and as a phone push, and follows the same on/off setting and the same push defaults (`call.missed`). For example, a number shared by everyone does not push by default.
- The app waits for the message to finish before it notifies, with a time limit. If the voicemail result never arrives, the normal "Missed call" goes out.
- The push shows the caller and the length. It never shows the transcript, because a phone's lock screen is public.

### Release 2: Call recordings

**Turning it on**
- Two switches per number: **Record incoming calls** and **Record outgoing calls**. Both are **off by default**.
- Turning one on asks for a confirm. It says what the other person will hear, and that the customer is responsible for following recording laws.
- When a switch is on, every call in that direction is recorded from the start. A rep can't start a recording by hand.

**The message**
- One fixed text for every customer: **"This call is recorded and transcribed by an AI service."** It can't be edited or turned off.
- **Incoming:** the caller hears it before the phones ring. To play it, nrtur must answer the call first. So the caller's phone company counts the call as answered from that moment, even if nobody picks up. This happens only on numbers that record incoming calls.
- **Outgoing:** the person hears it when they pick up, before they are connected. The rep hears ringing until it ends.
- **If the message can't play, the call is not recorded.** The call still goes through.
- The message must be part of the recording, because some places require it. This must be proven with test calls before release (see "Checks before release").
- We save that the message was played, and when.
- **If nobody answers, there is no recording to keep.** A recording that holds only the message or ringing is deleted at once. It is not transcribed and not shown. If the caller leaves a voicemail, only the voicemail is kept.

**During the call**
- Everyone in nrtur who is on a recorded call, incoming or outgoing, sees the **Recording** sign, on web and mobile, for as long as it records.
- The dialer says "This call will be recorded" before the rep calls.
- The rep can **Stop recording**. It can't start again on that call. The part before it is kept, and the call shows who stopped it and when.
- Customers should stop the recording before someone reads out a card number. nrtur does not remove card numbers from audio or text. **Trade-off:** because Stop is final, a rep may prefer not to stop and lose the rest of the call. We accept this in version 1; pause and resume can come later.
- Recording is not offered for health data (HIPAA). The Terms must say so.

### Both: player, transcript, summary

- **Player:** play, pause, move, and 1×, 1.5× or 2× speed.
- **Transcript:** made automatically for every voicemail and every recording. A recording shows who spoke and when; a click on a line moves the audio there. A recording has a search box for its own transcript.
- **Summary:** one or two sentences plus next steps, written by AI from the transcript. It is always marked "Written by AI from the transcript. It can contain mistakes." It doesn't change the outcome, notes, tasks or any field.
- **The caller controls the words, so the AI treats the transcript as text to describe, never as instructions.** A summary never starts an action. Phone numbers, links, amounts and account details appear in it only if they were really said, as plain text that can't be clicked, and as the caller's request ("The caller asks for…"), not as advice from nrtur.
- **Languages:** the language is found automatically. We test English before release. Other languages may work, but we don't promise them yet. The summary uses the language of the call.
- They show in two places: the call in Inbox › Calls, and the call on the contact's timeline.

| State | What people see |
|---|---|
| Audio is being saved | "Saving the recording. It will show here in a few minutes." |
| Transcript is being written | The player works. "Writing the transcript and summary." |
| Transcript failed after our retries | The player works. "The transcript could not be written", with **Try again** |
| No speech | "No speech was found, so there is no transcript." No invented text and no summary |
| Summary failed | Audio and transcript show; the summary is left out |
| Audio could not be saved | "This recording could not be saved. The call itself was logged." |
| Deleted by a person | "Deleted by {name}." |
| Deleted by the time limit | "Deleted after {30 days, 90 days or 1 year}, as set in Settings › Phone numbers." It names the limit that applied when it was deleted |
| Deleted because the contact was deleted | "Deleted 30 days after the contact was deleted." |

### Where it is stored

- Audio, transcripts and summaries live **only in their own store**, which checks access on every read and can really delete.
- They are **never copied** into timeline entries, notes, automation data, webhooks, exports, search, notifications or AI-app tools. Timeline entries can't be deleted, and more people can read them. The timeline holds only the call, and the player asks the store.
- The call activity already has unused fields for a recording link, a transcript and a summary (`CallPayload`). **They must stay empty**, and the build should remove them.
- Audio is in private storage, encrypted. The app plays it through our own server. There are no public links and no carrier links.
- **The carrier's copy (Twilio) is deleted as soon as we have checked our saved file.** If our save fails, we keep the carrier's copy, try again and alert ourselves. We never delete first.
- Logs and error reports never contain transcript or summary text, or audio links.

### How long, and deletion

- **Keep recordings and voicemails for:** 30 days, 90 days, **1 year (default)** or forever. It is one setting for the workspace. After that time the audio, transcript and summary are deleted, and the call stays in the call log.
- Choosing a shorter time asks for a confirm, because older items are deleted within a day.
- **Deleting a call** deletes its audio, transcript and summary at once.
- **Contact deleted:** the audio, transcripts and summaries of its calls are deleted **30 days later**. The calls stay in the call log. There is no restore for contacts today; the 30 days are time to notice a mistake and download the audio.
  - **A merge is not a delete.** The calls move to the contact that stays, with their recordings.
  - If a call is linked to a live contact again within the 30 days (for example, someone creates a contact with the same number), its recording is kept and follows the normal time limit. The job checks this again just before it deletes.
  - **Not for a private contact.** If the deleted contact was private, its audio, transcripts and summaries never move to another contact, whoever creates it. Until they are deleted after the 30 days, only the contact's owner at the moment of deletion, and the workspace's owners and admins, can play them. Everyone else sees no player on those calls. Without this rule, a teammate who adds the same number as a shared contact would open the recordings to the whole team.
  - **This access is fixed when the contact is deleted.** nrtur saves then that the contact was private and who owned it, and never looks at the contact's later state. Today, removing a member clears the owner on their contacts, deleted ones included, and a private contact with no owner becomes shared. So if the owner leaves the workspace within the 30 days, the owner loses access, and nobody new gets it.
  - **Recorded calls that had no contact when they were made are different.** Any member can save a number as a contact and then delete that contact, so for these calls:
    - deleting a contact gives nobody new access. The same people can play the recording as just before (see "Contacts and leads");
    - the 30-day deletion starts only if the person who deletes the contact can play the recording. Otherwise the recording stays until its normal time limit, and an owner or admin can delete it. Without this rule, a member who can't play a recording could still destroy it.
  - **Voicemails from an unknown caller (owner's decision, 2026-12-25).** If the caller had no contact when they left the voicemail, the 30-day deletion starts only if an owner or admin deletes the contact. If a member deletes it, the voicemail stays until its normal time limit, and an owner or admin can delete it. Who can play it follows the rules above. Without this rule, a member could remove a customer's message by saving the number and deleting the contact.
- **Plan cancelled** (the workspace is read-only): the chosen time keeps running. "Forever" becomes **1 year after cancelling**.
- **Account closed, or the customer asks us to delete it:** everything is deleted within 30 days, as the privacy policy already says.
- **Deleted means deleted**, with no restore. Encrypted backups can hold a copy for up to 90 days, as the privacy policy says.

### Contacts and leads

- Today a call can be linked to a contact, but not to a lead. That stays the same in version 1.
- So a call with someone who is still a lead shows only in Inbox › Calls. It appears on a timeline after the lead becomes a contact.
- **Voicemail (owner's decision, 2026-12-25):** in version 1, the whole team can hear a voicemail from the number of a **private lead**, because nrtur does not know that the call belongs to that lead. The private rules start when the lead becomes a private contact.
- **Recorded calls (owner's decision, 2026-12-25):** a recorded call with a private lead can be played only by **the people on the call, plus owners and admins**. "People on the call" means the nrtur users on it. The same rule covers the audio, the transcript, the summary, search and **Try again**.
  - **How it works:** nrtur can't reliably tell which calls are with a private lead. So the rule covers **every recorded call that has no contact when it is made**. That includes calls with shared leads and unknown numbers.
  - **Why not compare the phone number with the leads:** numbers get edited, shared and deleted, and one missed match would open a private call to the team. Locking only the matching calls would also show everyone that a private lead with that number exists.
  - Everyone else still sees the call in the call log, with "This recording is locked. Ask an owner or admin if you need it." The text is the same on every locked recording, so it never shows that a private lead exists.
  - **Saving the number as a contact later opens nothing**, shared or private, whoever saves it. Otherwise any member could open the recording by adding the number.
  - **One extra person after a lead is converted (owner's decision, 2026-12-25).** Example: Sara's private lead calls the shared line and Tom answers. Later Sara converts the lead. Then Tom, Sara, owners and admins can play the recording.
    - **Who:** when the call is made, nrtur saves which private lead has exactly this number, and who owns it. Only that lead's owner can get the extra access.
    - **When:** when that same lead is converted, the conversion creates a new private contact, and the call joins it. Before that, Sara needs the people on the call, an owner or an admin.
    - **No clear match, no extra access.** If no lead has the number, if more than one lead has it, if the lead is shared, or if the check fails, the recording stays locked to the people on the call, owners and admins. A missed match can only lock a recording, never open one.
    - **Linking the lead to a contact that already exists** gives no extra access. Today that does not move the lead's calls to the contact.
    - **A new owner:** the access moves only while the record is private, and only when the person who has the access, or an owner or admin, gives the record to someone else. The old owner then loses it, unless they were on the call. A change by an automation does not move it.
    - **When the record stops being private,** the access is fixed at that moment and never moves again, even if the record is made private later. If it was still a lead, nobody gets the extra access. So taking over a shared contact gives nothing.
    - **Shared first, private later:** if the call joined a shared contact, making that contact private gives its owner nothing. The recording stays locked.
    - **A merge or a delete** gives nobody new access.
    - **Leaving the workspace** ends the access, and it does not come back.
  - **The person on the call** who can't see the private contact still sees their own call in the call log, with the phone number only. They don't see the contact's name or page.
  - New calls after the number is saved follow the contact's rules.
  - **What it does not cover:** if the private lead's number already belongs to a shared contact, the call belongs to that contact, and the team can play it. This is also true for **new** calls after a teammate saves the number: as a shared contact, the team can play them; as a private contact, that teammate can. In the same way, someone who already has the only lead with this number, and keeps it private, counts as the lead's owner for new calls. Old recordings stay locked in all these cases.
  - **To build:** today an answered incoming call does not save who picked up. nrtur must save it, in its own field, so that the rules for who can edit a call don't change. If we don't know who picked up, only owners and admins can play the recording.
- **Facts to save, because they can't be worked out later.** Linking a call to a contact overwrites the call's contact, so nrtur saves these with the recording, and linking never changes them:
  - when the call is made or the voicemail is left: that it had **no contact**. If the lookup fails, we save "no contact", so a fault locks a recording and never opens one;
  - when the call is made: **which private lead** had exactly this number, if only one lead had it, and who owned it;
  - when the call is answered or placed: **which nrtur user** was on it;
  - when a private contact is deleted: **which contact** each of its calls belonged to, that it was private, and who owned it.
- Linking calls to leads needs its own proposal. It could make this rule narrower later.
- **Today's behaviour, not changed here:** when a private contact is deleted and someone adds the same number again, the old call entries move to the new contact, with their outcome and notes. If the new contact is shared, the whole team can see them. This proposal protects only the recordings and voicemails. The call entries are fixed separately in SCRUM-1440.

### Empty balance (changes today's behaviour)

- **Incoming calls don't ring when the balance can't pay for one minute of the call:** $0.03 on a local number, $0.05 on a toll-free number. Today they always connect.
- The caller goes to voicemail if it is on for that number. If it is off, they hear "Sorry, nobody is available right now" and the call ends.
- The call is logged as missed, and the team is notified as usual.
- **Money held for a call in progress still counts as balance here.** An outgoing call can hold the whole balance, and that must not block every incoming call.
- **If we can't read the balance, the call rings.** A fault on our side must not cost the customer a call.
- A call that is already connected is not cut off by this rule.
- **Notices name the numbers that stopped,** because prices differ. At $0.04, toll-free numbers stop and local numbers still ring.
- **Owners are told once per number** when the balance falls below the price of one minute on it: "Incoming calls to +1 (415) 555-0100 no longer ring. Add credit to receive calls." Numbers that stop at the same time share one notice. Today's "out of credit" notice comes too late for this, at $0.02.
- The Calls tab shows everyone a notice with the numbers that don't ring, and what callers get on each one: voicemail, or "nobody is available". The owner gets an **Add credit** button; others are told to ask the owner.
- Calls ring again as soon as credit is added.
- Incoming **texts** don't change: they still arrive.
- **Text that becomes wrong and must change in the same release:**
  - in the app: the empty-balance notice, the balance card and the Add credit dialog ("Receiving continues, free");
  - the wallet notifications and their emails;
  - nrtur.io, if its pricing or help pages say that receiving continues;
  - at close-out: `pricing/pricing.md`, `docs/areas/billing.md` and `docs/areas/phone-and-sms-setup.md`.
- The decision is recorded in [decisions/2026-12-calls.md](../decisions/2026-12-calls.md).

### Cancelled (read-only) workspace

- Recording stops, and no new voicemails are taken. Incoming calls ring as they do today, and the empty-balance rule applies here too. Because there is no voicemail, those callers hear that nobody is available.
- Old recordings and voicemails can still be played until their time limit.

### AI provider

- **Google Gemini, on Google Cloud, for both transcripts and summaries.** We use the paid service and its `us` endpoint, never `global`, so the data stays in the United States. Never the free tier: Google uses that data to improve its products, and people may read it.
- **Transcripts:** `gemini-transcribe-1`. The two sides of a call are recorded separately and sent as two separate files, so we know who spoke. Google says it can mix a stereo file into one channel. The model returns a time for each word, and we use the times to put the two sides in order.
- **Names we send with the audio:** the contact's name, the team's names and the workspace name, so that the model can spell them correctly.
- **Summaries:** `gemini-3.5-flash-lite`. We check it on test calls in the build, and can move to another Gemini model if the summaries are not good enough.
- **Why not OpenAI:** `gpt-transcribe` was the first choice. It costs more and returns no word times. On one test call, the quality of the two was about the same. One call is not proof, so SCRUM-1457 tests more calls first.
- **Google must not store our requests.** By default its Interactions API keeps each request for 7 days, so we always send `store=false`. Google recommends its background mode, which relies on that storing, for audio longer than 15 minutes. So we send longer calls in pieces of 15 minutes or less, cut where nobody is speaking. Google also caches requests by default, for up to 24 hours, so we turn caching off in both Google Cloud projects.
- **To check in the build:** the model is new (December 2026), and speech models can invent words in silence. Each side of a call is silent for much of the time.
- **Cost at list prices (December 2026):** about $0.008 for each recorded minute (carrier recording $0.0025, plus about $0.0055 to transcribe both sides, measured on one test call; Google Cloud lists the same price), and less than $0.01 for each summary. nrtur pays this. The daily cost check must include it.
- **Carrier minutes that nrtur also pays:** the caller is connected during the message, ringing, greeting and voicemail, and we don't charge for that time. At list prices this is about $0.01 a minute on a local number and about $0.02 on a toll-free one. A typical one-minute voicemail is billed to us as two minutes, so it costs about **$0.02 to $0.03 on a local number** and about **$0.05 on a toll-free number** in total. This includes workspaces with an empty balance, where every call can go to voicemail.
- **Robocalls:** version 1 has no fixed limit, because a limit could lose real messages. The daily cost check alerts us when one number takes more than **100 voicemails in a day**, so we can look and contact the customer.
- We don't identify people by their voice.
- What Google sees and keeps is in "Privacy" below.

## Permissions

| Action | Owner | Admin | Member |
|---|:-:|:-:|:-:|
| Change voicemail, greeting, recording and time limit | ✓ | ✓ | read-only |
| Play, read and search | ✓ | ✓ | ✓ (calls they can see, with two exceptions below) |
| Stop recording on their own call | ✓ | ✓ | ✓ |
| Try a failed transcript again | ✓ | ✓ | ✓ (if they can play it) |
| Download audio | ✓ | ✓ | — |
| Delete a recording or voicemail | ✓ | ✓ | — |
| Delete a call that has a recording or voicemail | ✓ | ✓ | — |

- **Whoever can see the call can hear it, with two exceptions:**
  - a recorded call that had no contact when it was made: only the people on the call, owners and admins. After a private lead with that number is converted, the lead's owner too (see "Contacts and leads");
  - the calls of a deleted private contact: only its owner at the moment of deletion, plus the workspace's owners and admins. This covers every call and voicemail of that contact, except recorded calls that had no contact when they were made, which keep their own rule above (see "How long, and deletion").
- Calls of a private contact stay with the people who can see that record, for audio, transcript, summary, search and notifications. Everyone else gets a 404. **One exception:** if the recorded call had no contact when it was made, the people on that call keep it, as described above.
- **nrtur staff don't listen or read.** Our internal tools have no way to play audio or show a transcript; they show only the status and errors. The few engineers who can reach production storage use it only to repair a fault, and that access is logged.
- Plays, downloads and deletes are saved with the person and time.

## Plan and pricing impact

- **Voicemail:** every plan that has a phone number. Free.
- **Call recording:** **Pro and Business**. Solo and Team see it locked. The owner gets **See plans**; an admin is told to ask the owner, because only the owner can change the plan.
- **Recording, transcripts, summaries and storage cost the customer nothing extra.**
- **What the balance pays for:** only the time when a team member and the other person are connected, rounded up to the minute as today. The recording message, the ringing, the greeting and the voicemail are not charged.
- **Storage:** recordings and voicemails don't count toward the plan's file storage, also with "Forever". We watch the size and can propose a limit later.
- **Moving to a lower plan** stops new recordings. Old ones can still be played until their time limit.
- **Trial:** no change. A trial has no phone number.
- `pricing/pricing.md` has pointers to this proposal. The tables there change at close-out.

## Mobile

- **In version 1:** the **Recording** sign, **Stop recording**, and voicemail playback with the "new" mark.
- **Later:** call recordings, transcripts and summaries on mobile.
- **No one is recorded without seeing the sign.** Recording can't be turned on for customers until the mobile version with the sign is released. After that, **older mobile versions can't make or take any calls**, on any number.
  - **Why all calls:** a call rings a person, not an app. Web and mobile share one calling address for each user, so we can't skip only the old app for one number.
  - **How:** each user gets a second, new calling address. nrtur rings **only one address per user at a time**: the old one until release day, the new one after it.
  - **How an app asks for it:** a new web or mobile app says in its token request (`POST /telephony/voice/token`) that it can show the Recording sign. Today this request has no body, so a request without that field comes from an old app, and it gets only the old address, as today.
  - **Updated apps connect to both addresses before release day.** As soon as an updated app asks, it gets a token for each address, and it stays connected to both. On release day only the server changes. A closed phone or an open web tab is already at the new address, so it keeps ringing and there is no gap.
  - **Why not ring both addresses until release day:** Twilio rings at most 10 addresses for one call, and nrtur already uses all 10 on a shared number (`maxRingFanOut`). With two addresses for each user, some teammates would stop ringing. A phone connected to both would also ring twice.
  - **Web tabs:** today a token refresh only hands Twilio a new token (`updateToken`) and does not register the tab again. We don't know if a tab would then ring at a different address. So a tab never changes address: it holds one connection for each, and each refresh keeps the same address.
  - **Outgoing calls:** an updated app calls from its new address from the start. The server must accept both addresses before the first updated app goes out.
  - **What the old address can do after release:** it never rings, and it can't start a call. If something goes wrong on release day, we can switch the server back to the old address, but **recording is turned off first**, because old apps can't show the sign.
  - **Prove this first:** Twilio's documents don't say that one phone can be registered at two addresses. This is the first thing to test in the build, with a closed Android phone. The phone must ring at the new address, **and still ring at the old one** after it registers at the new one and after a token refresh. If the second registration replaced the first, updated phones would stop ringing weeks before release day. If it does not work, this part comes back for a new decision before anything else is built on it.
  - **What still can't be saved:** an app or tab that was not opened or reloaded after the update behaves like an old one. It does not ring after release day until someone opens or reloads it. So the email and the web app say: "Update the nrtur app **and open it once**, and reload nrtur in your browser." They say it at least 14 days before, and again the day before.
  - **What the rep notices on an old version:** incoming calls don't ring there, but still ring on the web. When they try to call, they hear: **"Update the nrtur app, or reload the page, to make calls."** The server already speaks refusals like this today. The line names both, because the server can't tell an old app from an old web tab. The web and mobile versions with this change go live at least 14 days before the release.
- Today only Android can receive pushes. On iPhone, a new voicemail shows in the app but does not push.

## Privacy

This is our own reading, not legal advice. Google would be **nrtur's own** provider here, so the [privacy policy](https://nrtur.io/privacy/) must change **before** any audio is sent. Today it says that nrtur "does not currently include any AI features".

**Notice.** The policy promises an email and at least **30 days' notice** for changes that meaningfully expand how we use data. This is one. The 30 days must end before the first customer can turn on voicemail or recording.

**Draft text for nrtur.io** (its own website ticket; it goes live with the notice)

*Section 4, "What we do not do with it".* Replace the AI sentence. It matches [Nrtur/nrtur-product#22](https://github.com/Nrtur/nrtur-product/pull/22) and is true whichever ships first. The extra line there, "See 'AI apps you connect' below", comes with #22:
> We do not use your CRM data to train AI models. Any AI company that works for nrtur is named in the provider table below, with what it does and what it can see. If you connect your own AI app, we share data with it only at your request.

*Provider table.* Add Google Cloud (Gemini), and change what Twilio can see:

| Provider | What it does for us | What it can see | Where |
|---|---|---|---|
| Google Cloud (Gemini) | Writes the transcripts and summaries of voicemails and recorded calls, if your workspace turns them on | The audio, the transcript, and names that help it spell correctly (the contact, your team and your workspace). It does not use them to train AI models. If its automatic checks find a possible misuse, it can keep what we sent for up to 90 days, and a person at Google may read it | United States |
| Twilio | Delivers SMS and voice calls, and records voicemails and calls if your workspace turns this on | Sender and recipient phone numbers, message content, call metadata, and the audio until we have saved our copy | United States / global carriers |

*Retention table.* Add:

| Data | How long |
|---|---|
| Call recordings, voicemails, transcripts and summaries | The time your workspace chooses: 30 days, 90 days, 1 year (default) or until you delete them. 30 days after you delete the contact, unless the person who deletes it is not allowed to play the recording, or is a member and the voicemail came from a caller who was not a contact yet. Those stay for the time your workspace chooses, or until an owner or admin deletes them. If you cancel, no longer than 1 year after that |
| Record of who played, downloaded or deleted a recording | 12 months. It holds who, when and which call, not what was said |

**People on the calls** are our customers' contacts, not our customers. The customer decides to record and must tell them; the message helps with that. The Terms must say this.

**Before the text goes live:** accept Google Cloud's data processing terms, and check again what Google keeps, for how long and where. The policy already has Google rows for Firebase, Analytics and Forms. Keep this one separate.

## Out of scope

- "Ask about this call" (questions to an AI about a call) and search across all calls.
- Uploading or recording your own greeting, or your own recording message.
- Pause and resume, or starting a recording by hand.
- Marking a voicemail as new again, or as listened without playing it.
- Hiding card numbers, share links, email alerts and talk-time reports.
- Linking calls to leads, and players on the lead page.
- Better transcript accuracy. SCRUM-1473 will compare other tools and settings later.

## Checks before release

Each of these blocks the release.

1. **Privacy:** the new policy and Terms are live, account holders got the email, and the 30 days are over. This blocks voicemail too, because voicemails go to the AI provider.
2. **Test calls prove that the message is inside the recording**, incoming and outgoing.
3. **Test calls prove the charge** covers only the connected time, incoming and outgoing.
4. **Mobile:** the version with the sign is released, and tests prove that an older version and an old web tab don't ring, can't call and hear the update line, also after they refresh their token.
   - **Updated apps keep ringing.** Each of these still rings after the switch, without anyone touching it: an updated phone with the app closed since before the switch, and an updated web tab left open since before the switch. The web tab still rings after its next token refresh too.
   - **Nothing rings twice.** Before and after the switch, an updated phone and an updated web tab ring once for each call, and a user with an old phone and an updated web tab gets the call on both before the switch.
   - **A shared number with 10 members** still rings all 10, before and after the switch.
   - **Signing out** stops both addresses on that phone.
5. **Private contacts:** a test deletes a private contact with a recording and lets a teammate add the same number. The teammate must not be able to play, read or find the recording. A second test then removes the private contact's owner from the workspace within the 30 days: the team still can't play it, and owners and admins still can. A third test: an unknown caller leaves a voicemail, and a member saves the number and deletes the contact. The voicemail is not deleted after 30 days. When an admin deletes the contact, it is.
6. **Calls with no contact:** a rep makes a recorded call to their private lead, and takes one from an unknown number. The rep, owners and admins can play both. Another member can't play, read, find or retry them.
   - **Someone else saves the number:** a member who was not on the call saves it as a shared contact, and in a second test as a private contact. They can't play the recording. They still can't after they make the shared contact private, or delete the contact, and the recording is not deleted after 30 days.
   - **A copied lead:** after the call, that member creates their own private lead with the number and converts it. They can't play the recording. In a second test, two members each have a lead with the number before the call. Neither gets extra access.
   - **Lead conversion:** one member answers a call from another member's private lead, and the lead is then converted to a new private contact. Both members, owners and admins can play it. The member who answered can't see the contact's name or page. Nobody else can play, read or find the recording.
   - **Changes after the conversion,** each in its own test:
     - the contact's owner gives it to a new owner: the new owner can play it and the old one can't;
     - the contact is made shared, and another member takes it over: that member can't play it, also after making it private again;
     - the contact's owner is removed from the workspace, with and without a new owner: without one, only the people on the call, owners and admins can play it;
     - the contact is merged into another one: nobody new can play it;
     - the contact is deleted: nobody new can play it, and the recording is deleted after 30 days.
   - **The lock text** is the same for a private lead, a shared lead and an unknown number.

## Legal

The owner approved the recording rules as CEO and for legal on 2026-12-24, and decided that **no outside lawyer check is needed before release**.

**Accepted risk:** no outside lawyer has checked the message or the rules. Recording laws differ by US state, courts are looking at AI companies that process calls, and we have not researched Canada, which nrtur can call.

## Tickets
Jira label `call-recordings`. Sizes are rough. Tickets 1 to 11 are release 1 (voicemail), 12 to 18 are release 2 (recordings).

| # | Jira | Ticket | Team | Size | Needs |
|---|---|---|---|---|---|
| 1 | SCRUM-1320 | Voicemail: take the message, store it, play it | BE | Large | none |
| 2 | SCRUM-1457 | Transcripts and AI summaries | BE | Medium | 1, 10 |
| 3 | SCRUM-1458 | One notification for a missed call or a new voicemail | BE | Small | 1 |
| 4 | SCRUM-1459 | How long audio is kept, and deleting it | BE | Medium | 1 |
| 5 | SCRUM-1460 | Incoming calls don't ring when the balance is empty | BE | Medium | 1 |
| 6 | SCRUM-1321 | Voicemail in the Inbox, on the contact and in Settings | FE | Large | 1, 2, 3, 4 |
| 7 | SCRUM-1461 | Empty balance notices and text | FE | Small | 5. Release both together |
| 8 | SCRUM-1462 | Play voicemails in the app | Mobile | Medium | 1, 3 |
| 9 | SCRUM-1463 | Privacy text, Terms and the 30-day email | Website | Small | 10 (Google Cloud terms) before sending |
| 10 | SCRUM-1464 | Audio storage, Google Cloud account and cost alerts | Ops | Small | none |
| 11 | SCRUM-1465 | Full voicemail test and release 1 | QA | Medium | 1 to 10 |
| 12 | SCRUM-1466 | Prove the risky parts of recording with test calls | BE | Small to medium | none |
| 13 | SCRUM-1467 | New calling address, so old apps never take a recorded call | BE | Medium | 12 |
| 14 | SCRUM-1468 | Record calls, play the message, stop recording | BE | Large | 1, 2, 4, 12 |
| 15 | SCRUM-1469 | Who can play a recorded call (locked recordings) | BE | Large | 4, 14. Must be done before recording is turned on for anyone |
| 16 | SCRUM-1470 | Call recordings on the web | FE | Large | 6, 12, 13, 14, 15 |
| 17 | SCRUM-1471 | Recording sign, Stop recording and the new calling address | Mobile | Medium | 12, 13, 14 |
| 18 | SCRUM-1472 | Full recording test and release day | QA | Large | 9, 11 to 17 |

Later: SCRUM-1473, better transcript accuracy.

## Open questions

**Still to decide, before this ticket is built.** The answers will be written into this proposal. Until then, the rules above stay as they are.
- **SCRUM-1469:** how phone numbers are compared, whether archived and converted leads count as a second match, and what the old owner sees after an automation gives the contact to someone else.

**Decided by the owner on 2026-12-25** (see "Contacts and leads"):
- The whole team can hear a voicemail from a private lead's number.
- Only the people on the call, owners and admins can play a recorded call with a private lead. This locks **every recorded call that has no contact**, including calls with shared leads and unknown numbers.
- After a private lead is converted, the lead's owner can play the old recording too. Anyone else who saves the number gets nothing.
- A voicemail from an unknown caller stays when a member deletes the contact. Only an owner or admin deleting the contact starts the 30 days.
- Google Gemini writes the transcripts and summaries, not OpenAI (see "AI provider").

These smaller choices were accepted when this proposal was merged (2026-12-25):

1. The message: "This call is recorded and transcribed by an AI service."
2. The confirm when recording is turned on, which tells customers that they are responsible for recording laws.
3. Old recordings stay playable after moving to a lower plan or cancelling.
4. Older mobile versions can't make or take any calls after recording is released.
5. The recording message, greeting and voicemail are not charged.
6. The standard voicemail greeting ends with "Messages are transcribed by an AI service."
7. No fixed limit on voicemails; we get an alert at 100 a day on one number.
8. The person on a locked call still sees that call after it joins a private contact, with the phone number only.
9. Deleting a contact deletes a locked recording only if the person who deletes the contact can play it.
10. A teammate who saves the number as a contact can play **new** recorded calls with it, by the normal rules for contacts. Old recordings stay locked. **Side effect:** if a teammate saves the number of someone else's private lead as their own private contact, new calls with that number belong to the teammate's contact. The lead's owner then can't see or play them, even their own calls, unless they are an owner or admin. Hiding those calls is today's behaviour; the recording is what is new.
