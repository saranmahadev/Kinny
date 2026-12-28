# Existing personal relationship managers: pros and gaps

Researched 28 December 2026. Based on vendor pages and third-party reviews, not hands-on testing.
Many reviews are written by competing products. Check prices before relying on them.

## Summary

| Product | Type | Price | Main strength | Main gap |
|---|---|---|---|---|
| [Dex](https://getdex.com/pricing.md) | Hosted, networking-focused | $12/mo billed annually, $20 monthly; Professional $20 / $34; 7-day trial, card required | Broad sync: LinkedIn, mail, calendar, WhatsApp; pre-meeting research | No free plan listed; LinkedIn sync capped (2,500 / 9,000) |
| [Mesh](https://me.sh/pricing.md) (formerly Clay) | Hosted, auto-built contact book | Free to 1,000 contacts (card on file); Pro $10/mo annual, $20 monthly | Builds itself from email, calendar, social, iMessage | Needs very broad data access; no self-hosting stated |
| [Monica](https://github.com/monicahq/monica) | Open source (AGPL) | Self-host free; cloud $90/year | Rich personal memory, data ownership, API and MCP | No contact-service sync stated, no built-in AI, no native mobile app |
| [Nametag](https://github.com/mattogodoy/nametag) | Open source (AGPL) | Self-host free; hosted tier | CardDAV sync with Google, iCloud, Outlook, Nextcloud | Web/PWA only, no AI, young (breaking changes warned) |
| [Cloze](https://kinu.care/blog/personal-crm-apps-shut-down) | Hosted, automatic timeline | Not checked | Automatic capture | Positioning has moved toward real estate |
| [Covve](https://trygrip.io/blog/best-personal-crm/) | Mobile | Not checked | Business card and badge scanning | Keeping in touch is secondary |
| Folk | Team sales CRM | Not checked | Shared contacts for small teams | No longer aimed at personal use |
| Light reminder apps ([KeepTies](https://play.google.com/store/apps/details?id=com.fjordstudio.orbit&hl=en), BondBoost, Smart Contact Reminder, CatchUp) | Mobile | Varies | Fast to start | Shallow memory: mostly reminders and dates |
| Notion / Airtable templates | DIY | Free tiers | Fully customisable | Everything is manual |

## Products that stopped

[One survey](https://kinu.care/blog/personal-crm-apps-shut-down) (written by a competitor) reports:

- UpHabit closed its personal CRM apps on 9 April 2026.
- Keep My Friends closed sign-ups in 2023.
- Garden, Nat and Amicu appear dormant.

People put years of memories into these tools, so export and survival without the vendor matter.

## Gaps across the market

These are my reading of the products above, not a claim that no app anywhere addresses them.

1. **Automation or privacy, rarely both.** Dex and Mesh capture a lot by taking broad access to your accounts. Monica keeps data yours but you type it in. (A builder of their own tool [stopped using it over data entry](https://ellemorrill.substack.com/p/prototyping-a-personal-crm-lessons-learned-so-far); that is one anecdote.)
2. **Built for networking more than for family and friends.** Gifts, households, health events and promises get little attention in the hosted tools.
3. **Mobile capture is weak in the open source options**, which is where the moment after a conversation happens.
4. **Reminders without context.** "Contact Sam, it has been 90 days" does not say what to talk about.
5. **Continuity risk.** See the list above.
6. **The other person's privacy.** Notes often hold sensitive facts about people who never agreed to it.

## Platform limits that bind any competitor

| Source | Limit |
|---|---|
| Gmail | Reading mail uses restricted scopes. A yearly [third-party security assessment](https://deepstrike.io/blog/google-casa-security-assessment-2025) applies when that data touches your servers. Quotes vary from about $500 to several thousand dollars. |
| LinkedIn | Connections access through the official API is [restricted](https://www.swarmhit.com/blog/linkedin-connections-api), and its terms bar scraped data. |
| WhatsApp | No official history API for personal accounts that I could confirm. Unofficial gateways [break the terms](https://usetenashi.com/blog/is-unofficial-whatsapp-api-allowed) and risk bans. |
| Android | Call log access is [restricted to narrow uses](https://support.google.com/googleplay/android-developer/answer/17134731). Broad contacts access is restricted from 25 August 2027 ([deadlines](https://support.google.com/googleplay/android-developer/table/12921780)). |
| iOS | Users may grant [only some contacts](https://developer.apple.com/videos/play/wwdc2024/10121/). |
| iMessage | As far as I know there is no iOS API for message history. Not verified in this research. |
| GDPR | The household exemption covers the user, [not necessarily the app vendor](https://usercentrics.com/knowledge-hub/gdpr-exemptions-2/). Needs legal advice. |
