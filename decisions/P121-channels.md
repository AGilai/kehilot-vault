---
topic: P121 ערוצים: מי בערוץ וצבע
related: [[P122-navigation]]
---
# P121 ערוצים: מי בערוץ וצבע — decisions
Design: [[designs/P121-channels]]

| Date | Decision (owner) | Notes |
|---|---|---|
| 2.11 | Drop registered "listeners". Two channel kinds: public (anyone follows per device, no sign-up, community knows only a count) and private member groups; public posting = management only; follows are device-only; no web push in v1 | follower count visible to management only |
| 9.12 | **P181 channel populations: direction approved with the CTO recommendations** — per channel "מי מקבל" + "מי מפרסם", each by group (כולם / חברי קהילה / קבוע / אורח / דור ב׳) × gender, or a list of names; management always publishes. (1) הרשאת שליחה removed: today’s holders move onto the publisher list of the channels that allow them; (2) today’s "כל הקהילה" channels migrate to the four groups (listeners not opened without a decision); (3) דור ב׳ chip shown greyed until children are linked to the family card; (4) no separate מאזינים chip ("כולם" covers them); (5) chip counts follow the gender choice. Frame v2 to show before build. | owner "adopting your recommendations"; frame https://claude.ai/artifact/252cmAHqt2B3ndH7tafphC |
| 9.12 | **P181 frame draft 2 approved** — build per the frame, tests first. | owner "approved"; https://claude.ai/artifact/252cmAHqt2B3ndH7tafphC |
| 10.12 | **P181b: channels page back to the designer (owner).** PC page unclear: "ערוץ חדש" on top, save at the bottom of the 2nd column, cancel on the left, cards too big; part of the configuration integrated, part not. "סוגי הודעות" (who publishes מזל טוב / ניחום, listeners see) still uses the old הרשאת שליחה / listeners concepts — moves to the same population model. | owner ~09:50 |
| 10.12 | **Explicit save per section (owner):** no instant-save choice cards (today a click on "who publishes מזל טוב" saves at once with "your selection was saved" and wasn't noticed as a button). Each feature/section gets its own שמירה, shown/enabled when something changed; choices look like choices. Into P181b. | owner ~10:00 |
| 10.12 | **P181b approved; Noam (Codex) builds it.** Plain "הודעה" follows the channel's מי מפרסם (no own row); "מי רואה" for types = groups only. Population blocks made lighter ("groups too big, gigantic — make it gentle"): v2 before handoff. | owner ~10:05 |
| 10.12 | **The דור ב׳ chip is built with its real logic in P181b (owner):** a selectable chip with a real count (0 until P183 onboarding ships), not greyed. This replaces 9.12 Q3. Noam was sent the onboarding model + data shape (membership `genb: {familyId, pid}`), resolver, and rights (may send מי שברך, no heart, no tree edit). | owner ~10:45 |
| 10.12 | **Channel managers (Noam's request, built unasked in PR37): to be designed first (owner "yes, let's go"); split out of PR37.** **Printed sheet stays general:** what the gabbai puts on the sheet is for everyone; a type's "מי רואה" does not filter the sheet. | owner ~11:20 |
| 10.12 | **P184 channel managers — the model (owner):** management creates the channel and appoints its managers; a manager then runs the channel: add/remove people, מי מקבל (groups, gender, names), מי מפרסם, posting, name, colour, chat settings. **A manager can appoint managers and remove them — himself too — as long as at least one manager remains.** Management only: delete the channel, the main channel. Fixed protections: directory-hidden families not shown by name; the gabbai sees and can undo every change. | owner ~12:10 |
| 10.12 | **A channel always keeps at least one manager — management too cannot remove the last one (owner).** To take a channel back, management appoints itself and then removes the others, or deletes the channel. | owner ~12:40 |
