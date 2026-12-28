# Kinny: feature specification

A Flutter, mobile-first app (Android and iOS) for being close to the people in your life. Personal relationships come first; professional ones are secondary.
No AI and no insights or analytics.

**P1** = first release, **P2** = next, **P3** = later.

## 1. How the app is laid out

Bottom navigation has four tabs and a quick-add button.

| Screen | What it shows |
|---|---|
| Today | Whose day it is, news to ask about, who to reach out to, and a memory |
| People | Searchable list, filtered by space, circle or tag |
| Reminders | All upcoming, overdue and snoozed items |
| More | Circles, import and export, sync, security, settings |
| Quick add (+) | Moment, note, person, reminder or date, from any tab |

A person's page opens with their photo, how long you have known them, the little things and what to ask next time,
then call and message buttons. Below are **Story** (moments and notes), **Dates**, **About** and **Their people**.

## 2. People

| Feature | Phase | How it works |
|---|---|---|
| Add a person | P1 | Only a name is required. Everything else can be added later. |
| Edit | P1 | Edit any field in place. Changes save without a separate step. |
| Archive | P1 | Hides the person and stops reminders, keeping history. For people you no longer see. |
| Delete and restore | P1 | Deleted people stay in a bin for 30 days, then are removed with their notes. |
| Profile | P1 | Name, nickname, pronunciation, photo, several phones, emails and addresses, social links. |
| Custom fields | P1 | Text, number, date, yes/no or link. Defined once, usable on anyone. |
| Search | P1 | Matches names, company, tags and note text as you type, offline. |
| Sort and favourites | P1 | By name, last contact or date added. Favourites pin to the top. |
| Import | P1 | From phone contacts, vCard or CSV. Choose who to bring in, map CSV columns, preview first. |
| Merge duplicates | P1 | Matches on phone, email or name. You pick which value wins. Undo is available. |
| Scan card or QR | P2 | Card text is read on the device and fills a form you check before saving. |
| Share your card | P2 | Your own details as a QR code or vCard, with a choice of fields. |

## 3. Organising

| Feature | Phase | How it works |
|---|---|---|
| Spaces | P1 | Personal (the default view) and Professional. A person can be in both. |
| Circles | P1 | Groups such as Family, Close friends, Team, Clients, Mentors. A person can be in several. |
| Tags | P1 | Free labels such as "climbing" or "Berlin". |
| Contact rhythm | P1 | "Every 2 weeks", "quarterly" or none. Set on a circle and overridden per person. The shortest circle rhythm applies. |
| Saved filters | P1 | Save a search, for example Clients in Mumbai. |
| Relationships | P2 | Partner, child, parent, sibling, manager, introduced by. Added once, shown on both people. |
| Households and organisations | P2 | A shared address and dates for a household; a staff list for an organisation. |

## 4. Personal touches

The heart of Kinny. Everything here is written or chosen by you.

### Knowing them

| Feature | Phase | How it works |
|---|---|---|
| Little things | P1 | Their coffee order, favourite sweet, what they cannot stand. Shown at the top of their page. |
| Next time, ask or tell | P1 | A running list of things to bring up. Offered when you call or message them. |
| Their news | P1 | "Exam on the 12th", "surgery next week". Kinny reminds you to wish them beforehand and ask how it went after. |
| How we met | P1 | The story and date of your friendship, with a photo. |
| Preferences | P2 | Food, allergies, clothing sizes, interests, dislikes. |
| What makes them feel cared for | P2 | Your note on whether they value calls, visits, gifts or help. |
| Their people and pets | P2 | Partner, children and pets, with names and birthdays. |
| Sensitive periods | P1 | Bereavement or illness. Routine nudges pause and a gentle check-in replaces them. |

### Celebrating

| Feature | Phase | How it works |
|---|---|---|
| Birthdays and anniversaries | P1 | Year is optional. Age or number of years shows when known. |
| Custom dates | P1 | "First trip together", "moved house". Choose how early to be reminded. |
| Festivals and greetings | P2 | Choose who you greet for Diwali, Eid, Christmas, New Year or your own occasion, and tick them off. Dates that move each year need a bundled calendar or your entry. |
| Wish cards | P2 | Make a card from templates with your photo and words, then share it. |
| Gifts | P2 | Ideas, price, link and occasion. Mark as given, and note how it was received. |
| Traditions | P2 | "Sunday call with Mum", "yearly trip with college friends". |

### Shared memories

| Feature | Phase | How it works |
|---|---|---|
| Moments | P1 | Save a memory with photos, date, place and who was there. |
| On this day | P2 | Shows a moment from the same date in an earlier year. Can be turned off per person. |
| Things to do together | P2 | A shared wish list: a film, a restaurant, a trip. Tick off into a moment. |
| Gratitude notes | P2 | Something you appreciate about them, kept private or sent. |
| Letters for later | P3 | Write now, get reminded to hand it over on a chosen date. |
| Keepsake book | P3 | Turn a person's moments into a PDF to print or gift. |
| In memory | P2 | For someone who has died. Keeps their story, stops birthday nudges, and lets you choose whether to remember the day. |

### Practical

| Feature | Phase | How it works |
|---|---|---|
| Lent and borrowed | P2 | Money or items, direction, date and due date, marked when returned. |
| Who is in a city | P2 | Filter by the city on their profile before you travel. No location tracking. |

## 5. Professional (secondary)

The same people, notes and reminders work for colleagues and contacts. Only work details are in the first release.

| Feature | Phase | How it works |
|---|---|---|
| Work details | P1 | Company, title, how and where you met. |
| Meeting notes and action items | P2 | One note linked to all attendees; your actions appear on Today. |
| Job history | P2 | Changing company keeps the old role, and can remind you to congratulate. |
| Introductions | P3 | Who introduced whom, and introductions you promised. |
| Event capture | P3 | Add several people quickly, each tagged with the event. |
| Can help with | P3 | Skills you record per person, searchable. |
| Projects | P3 | A title, status and linked people. No sales pipeline. |

## 6. Memory

| Feature | Phase | How it works |
|---|---|---|
| Notes | P1 | Attach to one or more people. |
| Timeline | P1 | Calls, messages, meetings and notes, newest first. Logging one updates "last contacted". |
| Attachments | P1 | Photos and files, stored encrypted on the device. |
| Share to Kinny | P1 | Send text, a link or a photo from another app and pick the person. |
| Home screen widget | P1 | Add a note, or see today's dates. Sensitive content is never shown. |
| Voice notes | P2 | Record and play back audio on a timeline. No transcription. |
| Promises | P2 | "I will send the book" or "they will review my CV", with an optional due date. |

## 7. Staying in touch

| Feature | Phase | How it works |
|---|---|---|
| Today screen | P1 | Dates, then due follow-ups, then people past their rhythm. |
| Reminders | P1 | One-off or repeating, for a person or a circle. |
| Snooze and pause | P1 | Snooze to tomorrow, next week or a chosen date. Pause a person entirely. |
| Notifications | P1 | Local, so they work offline. Choose the time and quiet hours. |
| One-tap contact | P1 | Opens the phone, SMS, WhatsApp or mail app. On return Kinny asks whether to log it. |
| Brief before a meeting | P2 | One screen with last contact, last notes, open promises and key facts. Built from your records. |

## 8. Connections

| Feature | Phase | How it works and limits |
|---|---|---|
| Calendar | P2 | Reads the device calendar. You confirm which events to log. |
| LinkedIn | P2 | Import the connections file from your own LinkedIn data export. No live sync, and many emails are blank. |
| Gmail and Outlook | P3 | Fetched and matched on the device; you choose what to log. Google's verification is still required. |
| WhatsApp | P3 | Import a chat you exported yourself. There is no live connection. |
| Contact sync (CardDAV) | P3 | Two-way sync of contact details only. Notes are never sent. |
| API and MCP server | P3 | Lets your own tools read and write. Needs a design that respects the encryption, likely a local or self-run bridge. |

## 9. Privacy and data

| Feature | Phase | How it works |
|---|---|---|
| Offline | P1 | Every P1 feature works without a network or an account. |
| Encryption | P1 | Database and attachments encrypted; key kept in Keychain or Keystore. |
| App lock | P1 | Fingerprint, face or PIN. Screen hidden in the app switcher. |
| Sensitive notes | P1 | Marked items need a second unlock and stay out of notifications and widgets. |
| Export | P1 | vCard and CSV for contacts, JSON for everything. Always free. |
| Backup and restore | P1 | Encrypted backup file, saved wherever you choose. |
| Delete everything | P1 | One confirmed action removes all data, including the synced copy. |
| Sync | P2 | Optional account. Data is encrypted before it leaves the device. A recovery code is shown once; without it and your devices, data cannot be recovered. |
| Shared space | P3 | Invite a partner or small team to chosen people or circles. Private notes are never shared. |

## 10. App basics

| Feature | Phase | How it works |
|---|---|---|
| Onboarding | P1 | Start with the five people closest to you, add their birthdays and one little thing each. |
| Personal look | P2 | Choose accent colours and a photo or emoji for each person and circle. |
| Themes and accessibility | P1 | Light and dark, scalable text, screen reader labels. |
| Settings | P1 | Reminder times, week start, default rhythm, security. |
| Languages | P2 | Text is kept translatable from P1. |
| Web and desktop | P3 | Same Flutter code with adapted layouts; some phone features will not exist there. |

## 11. Typical flows

1. **After a coffee:** tap +, add a photo and two lines, note that they have an interview on Friday.
2. **Friday:** Kinny reminds you to wish them luck, and on Monday to ask how it went.
3. **Birthday (with P2 gifts):** a week early you see gift ideas; on the day, one tap sends a message.
4. **A year later (P2):** "On this day" brings the coffee photo back.

## 12. Technical design

**Stack:** Flutter and Dart; Drift over encrypted SQLite with full-text search; Riverpod for state;
go_router for navigation. Plugins or platform channels for contacts, notifications, secure storage,
biometrics, share menu and widgets. Widgets need native code on each platform.

**Layers:** screens, then application logic, then repositories, then database. Screens never query the database directly, so sync can be added underneath.

**Data model**

| Table | Main fields |
|---|---|
| person | id, name, nickname, photo, rhythm, favourite, archived_at, deleted_at |
| contact_method | person_id, type, label, value |
| group | id, kind (space, circle, tag, household, organisation), name, rhythm |
| membership | person_id, group_id |
| relationship | from_person, to_person, type |
| interaction | id, type (call, message, meeting, note, moment), happened_at, place, body, sensitive |
| participant | interaction_id, person_id |
| important_date | person_id, label, day, month, year, repeats, remind_before |
| task | id, kind (reminder, news, ask_next, promise, loan, action), person_id, due_at, recurrence, done_at |
| gift, fact, work_history, custom_field, attachment | linked to a person or interaction |

Every row has a UUID, created_at and updated_at, so sync can be added without migration.

**Quality targets**

- Opens to Today in under 2 seconds on a mid-range phone.
- Search stays instant with 5,000 people.
- No analytics that include personal content.
- Tests for date and recurrence rules, merge, import and backup restore.

**Platform caveats**

- iOS and recent Android versions may give access to only some contacts.
- Kinny cannot detect that a call or message happened, so it asks.
- iOS limits how many notifications can be scheduled ahead, so Kinny schedules the nearest ones and refreshes.

## 13. Build order for P1

1. Project setup, encrypted database, app lock.
2. People: add, edit, list, search, archive, delete.
3. Spaces, circles, tags, custom fields.
4. Notes, moments, timeline, little things, how we met.
5. Dates, news, next-time list, sensitive periods, reminders, Today.
6. Import, merge, export, backup.
7. Share menu, widget, onboarding, polish.
