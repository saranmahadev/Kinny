# Kinny: product proposal

See [research.md](research.md) for the market analysis behind this.

## Positioning

**Kinny remembers the people in your life. It works offline, the data is yours, and adding to it takes seconds.**

For people who care about family, friends and colleagues and keep forgetting details.
It is not a sales CRM: no pipelines, no deals.

## Principles

1. **Local-first.** The full database lives on the device, encrypted. Sync is optional and end-to-end encrypted.
2. **Capture in under 10 seconds.** Voice or one line of text, filed automatically.
3. **Suggest, never silently write.** Every automatic or AI change waits for a tap, and shows its source.
4. **Context over nagging.** A reminder says why and what to talk about. No streaks, no scores that shame.
5. **Never held hostage.** Export to vCard, CSV, JSON and Markdown, always free.
6. **Only official integrations.** No scraping, no unofficial messaging gateways.

## Features

Phase 1 is the first usable release. Phases 2 and 3 complete the set.

| Area | Feature | Phase |
|---|---|---|
| People | Add, edit, archive, delete, search | 1 |
| People | Profile: names, nicknames, photo, contact methods, addresses, custom fields | 1 |
| People | Tags and circles (family, close, work), each with a contact rhythm | 1 |
| People | Import from phone contacts, vCard, CSV; duplicate merge with undo | 1 |
| People | Relationships between people, households, family tree | 2 |
| People | Pets, preferences, sizes, allergies, how you met | 2 |
| Memory | Notes and interaction timeline | 1 |
| Memory | Important dates with reminders, including custom recurring ones | 1 |
| Memory | Quick capture: share sheet, home screen widget | 1 |
| Memory | Voice capture that drafts notes, dates and follow-ups | 2 |
| Memory | Promises, gift ideas and history, money and items lent | 2 |
| Staying in touch | Reminders per person or circle, snooze, pause | 1 |
| Staying in touch | "Today" screen: dates, due follow-ups, who to reach out to | 1 |
| Staying in touch | One-tap call, message or email | 1 |
| Staying in touch | Brief before a meeting or call | 2 |
| Staying in touch | Sensitive periods (bereavement, illness) that change prompts | 2 |
| Connect | Calendar sync to log meetings | 2 |
| Connect | LinkedIn: import the user's own data export file | 2 |
| Connect | Business card and QR scan | 2 |
| Connect | Gmail and Outlook, processed on the device; WhatsApp chat export import | 3 |
| Connect | CardDAV two-way sync; public API and MCP server | 3 |
| AI (opt-in) | Ask: "who do I know in Berlin who likes climbing?" | 2 |
| AI (opt-in) | On-device model where possible, or the user's own API key | 2 |
| Trust | App lock, hidden sensitive notes, full export, delete everything | 1 |
| Trust | Encrypted sync and backup, multiple devices | 2 |
| Platforms | Android and iOS | 1 |
| Platforms | Web and desktop | 3 |
| Sharing | Shared household space, with private notes kept private | 3 |

## Why it would be better

| Gap in the market | Kinny's answer |
|---|---|
| Automation or privacy | Automation runs on the device; nothing is uploaded readable |
| Manual data entry | Voice and share-sheet capture, confirmed with a tap |
| Networking bias | Households, gifts, promises and sensitive periods are core |
| Empty reminders | Each reminder carries the last conversation and open promises |
| Apps shutting down | Works fully offline; open formats; open source |

This is a hypothesis until users try it. Dex and Mesh will stay ahead on automatic capture,
because they process data on their servers and Kinny chooses not to.

## Architecture

- **App:** React Native (Expo) with TypeScript, one codebase for Android and iOS, with native modules for widgets and contacts.
- **Storage:** SQLite with SQLCipher encryption and full-text search. The key sits in the device keystore.
- **Sync (phase 2):** encrypted change log with per-field merge. The server stores only ciphertext.
- **AI:** one provider interface (on-device or user key). The app works fully with AI off. With a cloud key, show what will be sent first.
- **Integrations:** adapters that emit *suggestions* into a review inbox, never direct writes.

### Core data model

| Entity | Holds |
|---|---|
| Person | Identity, contact methods, custom fields, rhythm, archived flag |
| Relationship | Person to person, typed (partner, child, colleague) |
| Circle | Group with a default rhythm |
| Interaction | When, channel, who was there, note |
| Fact | A detail about a person, with source and sensitivity |
| Event | Birthday, anniversary, custom; recurrence |
| Task | Follow-up, promise, gift, loan |
| Suggestion | Proposed change waiting for approval |

## Roadmap

| Phase | Goal | Exit test |
|---|---|---|
| 0 | Interview 10 to 15 target users; prototype capture | People can say what they would replace |
| 1 | People, notes, dates, reminders, import, export | 20 testers; many still use it after 4 weeks |
| 2 | Voice, briefs, sync, relationships, calendar | Users pay for sync or AI |
| 3 | Mail, web, API, household sharing | Demand from phase 2 users |

Suggested success measure: share of users who log something in week 4.

## Business model

Free and open source app with every local feature. Paid subscription for hosted encrypted sync
and bundled AI, priced below Dex's $12/month (for example $4 to $6, to be tested).

## Risks

| Risk | Response |
|---|---|
| People stop after a week | Import on day one, a useful Today screen, widgets |
| Encryption limits server features | Accept it; do the work on the device |
| Lost key means lost data | Recovery code at setup, local backups |
| Gmail verification cost and delay | Leave mail to phase 3; fetch on device and confirm whether assessment still applies |
| Store policy changes on contacts | Use system contact pickers from the start |
| Sensitive data about others | Data minimisation, sensitivity flags, legal review before hosted launch |
| Small paying market (several apps have closed) | Keep running costs near zero |

## Decisions needed

1. Personal use only, or also freelancers and small teams?
2. Is phone-first right, or is web needed in phase 1?
3. Open source and local-first, or a hosted product with more automation?
4. Is React Native acceptable, or is another stack preferred?
