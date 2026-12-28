# Kinny: feature specification

A Flutter, mobile-first app (Android and iOS) for managing personal and professional relationships.
No AI and no insights or analytics.

**P1** = first release, **P2** = next, **P3** = later.

## 1. How the app is laid out

Bottom navigation has four tabs and a quick-add button.

| Screen | What it shows |
|---|---|
| Today | Dates today and coming up, follow-ups due, people to get back to |
| People | Searchable list, filtered by space, circle or tag |
| Reminders | All upcoming, overdue and snoozed items |
| More | Circles, import and export, sync, security, settings |
| Quick add (+) | Note, person, reminder or date, from any tab |

A person's page has a header with call, message and email buttons, then four sections:
**About** (details), **Timeline** (history), **Dates and tasks**, **Connections** (related people).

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
| Spaces | P1 | Personal and Professional. A person can be in both. Switch or view all. |
| Circles | P1 | Groups such as Family, Close friends, Team, Clients, Mentors. A person can be in several. |
| Tags | P1 | Free labels such as "climbing" or "Berlin". |
| Contact rhythm | P1 | "Every 2 weeks", "quarterly" or none. Set on a circle and overridden per person. The shortest circle rhythm applies. |
| Saved filters | P1 | Save a search, for example Clients in Mumbai. |
| Relationships | P2 | Partner, child, parent, sibling, manager, introduced by. Added once, shown on both people. |
| Households and organisations | P2 | A shared address and dates for a household; a staff list for an organisation. |

## 4. Professional

| Feature | Phase | How it works |
|---|---|---|
| Work details | P1 | Company, title, department, how and where you met. |
| Job history | P2 | Changing company keeps the old role with its dates, and can set a "congratulate" reminder. |
| Meeting notes | P2 | One note linked to all attendees, shown on each timeline. |
| Action items | P2 | Items from a meeting with an owner and due date. Yours appear on Today. |
| Introductions | P2 | Record who introduced whom, and introductions you promised. |
| Event capture | P2 | Name the event once, then add people quickly; each is tagged with it. |
| Can help with | P2 | Skills you record per person, searchable ("lawyer", "Flutter"). |
| Projects and opportunities | P3 | A title, status and linked people. No pipeline stages or revenue figures. |

## 5. Personal

| Feature | Phase | How it works |
|---|---|---|
| Birthdays and anniversaries | P1 | Year is optional. Age or number of years shows when known. |
| Custom dates | P1 | One-off or yearly, such as "moved house". Choose how early to be reminded. |
| Gifts | P2 | Ideas, price, link and occasion. Mark as given, so you do not repeat it. |
| Preferences | P2 | Food, allergies, clothing sizes, pets, interests, dislikes. |
| Lent and borrowed | P2 | Money or items, direction, date and due date, marked when returned. |
| Sensitive periods | P2 | Mark bereavement or illness with a start and end. Routine nudges pause and a gentle check-in replaces them. |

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
| Onboarding | P1 | Pick spaces, import a few people, set rhythms, turn on notifications. |
| Themes and accessibility | P1 | Light and dark, scalable text, screen reader labels. |
| Settings | P1 | Reminder times, week start, default rhythm, security. |
| Languages | P2 | Text is kept translatable from P1. |
| Web and desktop | P3 | Same Flutter code with adapted layouts; some phone features will not exist there. |

## 11. Typical flows

1. **After a coffee:** tap +, pick the person, type two lines, add "send the article Friday". Last contact updates.
2. **At a conference (P2):** start the event, scan cards, add one line each. Set one follow-up for all.
3. **Birthday:** reminder a week early shows gift ideas; on the day, one tap sends a message.
4. **Before a meeting (P2):** open the brief from the reminder or calendar entry.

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
| interaction | id, type, happened_at, body, sensitive |
| participant | interaction_id, person_id |
| important_date | person_id, label, day, month, year, repeats, remind_before |
| task | id, kind (reminder, action, promise, loan), person_id, due_at, recurrence, done_at |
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
4. Notes, timeline, attachments.
5. Dates, reminders, notifications, Today.
6. Import, merge, export, backup.
7. Share menu, widget, onboarding, polish.
