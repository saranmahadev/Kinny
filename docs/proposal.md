# Kinny: product proposal

See [research.md](research.md) for the market analysis behind this.

## Positioning

**Kinny remembers the people in your life. It works offline, the data is yours, and adding to it takes seconds.**

For being close to family and friends. Colleagues and contacts are supported, but secondary.
It is not a sales CRM: no sales pipeline or deal forecasting.

## Principles

1. **Local-first.** The full database lives on the device, encrypted. Sync is optional and end-to-end encrypted.
2. **Capture in under 10 seconds.** Voice note or one line of text, attached to a person.
3. **Never silently write.** Imported or synced changes wait for your approval.
4. **Context over nagging.** A reminder says why and what to talk about. No streaks, no scores that shame.
5. **Never held hostage.** Export to vCard, CSV, JSON and Markdown, always free.
6. **Only official integrations.** No scraping, no unofficial messaging gateways.
7. **No AI and no analytics features.**

## Features

See the full list in [features.md](features.md).

## Why it would be better

| Gap in the market | Kinny's answer |
|---|---|
| Automation or privacy | Imports and matching run on the device; nothing is uploaded readable |
| Manual data entry | Voice notes, share menu and widget capture |
| Networking bias | Households, gifts, promises and sensitive periods are core |
| Empty reminders | Each reminder carries the last conversation and open promises |
| Apps shutting down | Works fully offline; open formats; open source |

This is a hypothesis until users try it. Dex and Mesh will stay ahead on automatic capture,
because they process data on their servers and Kinny chooses not to.

## Architecture

- **App:** Flutter (Dart), mobile first for Android and iOS. Platform channels or plugins for widgets, share menu and contacts.
- **Storage:** SQLite through Drift, encrypted, with full-text search. The key sits in the device keystore.
- **Sync (phase 2):** encrypted change log with per-field merge. The server stores only ciphertext.
- **Integrations:** adapters put incoming items into a review inbox, never direct writes.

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
| Inbox item | Imported change waiting for approval |

## Roadmap

| Phase | Goal | Exit test |
|---|---|---|
| 0 | Interview 10 to 15 target users; prototype capture | People can say what they would replace |
| 1 | People, moments, little things, their news, dates, reminders, import, export | 20 testers; many still use it after 4 weeks |
| 2 | Voice notes, gifts, festivals, memories, sync, relationships | Users pay for sync |
| 3 | Keepsake book, professional extras, mail, web, API, household sharing | Demand from phase 2 users |

Suggested success measure: share of users who log something in week 4.

## Business model

Free and open source app with every local feature. Paid subscription for hosted encrypted sync
priced below Dex's $12/month (for example $4 to $6, to be tested).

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

## Decisions

Made: personal and professional use; Flutter; mobile first.

Still open: open source and local-first (assumed here), or a hosted product with more automation?
