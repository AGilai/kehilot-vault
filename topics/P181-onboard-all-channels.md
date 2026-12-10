---
topic: P181 everyone onboards; four standing channels
related: [[P121-channels]], [[P153-community-members]], [[P170-members-invites-web]]
---
# P181: everyone onboards, four standing channels (research 9.12)

Owner (9.12, after a talk with Noam): a קבוע who onboards gets every capability (מי שברך, tree); the gap is choosing a channel when sending; four standing channels (everybody / members / men members / women members); דור ב׳ onboard as listeners: they read channels, no מי שברך, no heart flag.

## What the code does today
- Permissions follow the ROLE (listener / member / gabbai / tech), never the classification (א / קבוע / אורח). A קבוע who claims a family card is role member: מי שברך, heart, own tree already work.
- Only self/spouse can claim a family card (`repo_families.adult_figures`). A child (דור ב׳) can join only by a general link as a listener: reads audience-all channels with listenersCanRead; no post, no מי שברך, no tree.
- Channels already support: all+listenersCanRead (everybody), all without (members), men, women (gender on the membership). Only one channel is created per community (announcements). Compose already has a channel picker (WhereCard), shown only with >1 postable channel, defaults to the first.
- A member posts only if canBroadcast AND the channel's postPolicy is broadcasters (2.11: public posting = management only).

## Gaps
1. Seed the four channels in every new community + idempotent backfill; mark as system (no rename/delete/audience change); fixed order.
2. Compose: explicit "למי?" with no default.
3. Who may post where (reverses 2.11 "public = management only" if members post to everybody).
4. Listeners never read men/women channels (closed audiences exclude listeners).
5. Members with no stamped gender drop out of men/women silently.
6. Posts in closed channels never reach the printed sheet (by design).
7. Side bug: PUT family/tree accepts `ill` straight from the client (heart without a name).
8. 2.11 "drop registered listeners" vs. listeners as the דור ב׳ path: to be restated.

## Owner split (9.12 evening)
1. **What a קבוע and a דור ב׳ can do** — capabilities only; communication left out: for now every message is public.
2. **Channels** — back to channel management as built: per channel who receives and who may publish; a message arrives with its channel's badge; the feed can filter by channel.

## Part 1 findings (9.12): קבוע and דור ב׳
- קבוע = a family card claimed by self/spouse → role member → everything a חבר has. No gap, provided the gabbai invites by the family card.
- דור ב׳ = only a general link → listener, with NO link to the family card (no familyId, the child figure never gets a userId). As a listener he can't: מי שברך / heart / tree (wanted), and also can't: private reply or blessing, join a simcha/condolence, see celebration/condolence by default, own family's seats, event forms, date reminders, directory/phone list, invite, shiurim mark.
- No case of a shown button that the server refuses.

## Part 2 findings (9.12): channels
- Built: per channel who receives (כל הקהילה / גברים / נשים / רשימה, listeners read toggle), colour, chat; badge in feed and message page; channel filter chips; per-channel mute.
- Gaps: who publishes is only management / management + members with the global "הרשאת שליחה" (no "all members", no per-channel publishers); badge and filter hidden while a community has one channel; uncoloured channel shows only a muted name; push doesn't name the channel; compose defaults to the first channel. 2.11 "device follow channels" never built; "drop listeners" not done (now needed for דור ב׳).

## Owner idea (9.12 eve): distribution lists (קהלים)
Owner: seats, the menu entry, event forms and מי שברך each get a distribution list, like a message; a list = men / women / all / members / דור ב׳ / ... (so a community that wants קבוע in seats can add them).
CTO proposal (not yet decided): one list concept (group: all/חברים/קבוע/אורח/דור ב׳ × gender: all/men/women, + custom names), computed from data; every feature's "for whom" uses the one picker; defaults = today's behaviour; server enforces. Preconditions: דור ב׳ linked to the family card (part 1); unclassified families counted. Order: lists + channels → מי שברך/seats/forms → דור ב׳ link + list.

## Built and deployed (9.12 night, dev 0.1.196)
Channel populations live on dev (merge of feat/p181-channel-populations; QA 26/26). Unmigrated channels behave as before. Dry run of tools/p181_migrate_channels.py on dev: 12 communities, 16 channels, 14 to migrate, 43 popClass stamps. נריה and נריה טסט: announcements receivers unchanged (10→10, 5→5), publishers management. Drops only in test communities: קהילת הדגמה "צעירי הקהילה" 2→0, Smoke chats 9→0 (unclassified). --apply waits for the owner.

## Owner 10.12: דור ב׳ joins AS דור ב׳
Owner: a child joins with the status דור ב׳; the gabbai knows who he is, approves him and onboards him only as such.
Code check 10.12: not built. Approval (`routes_admin.approve`) attaches only to adult figures (self/spouse, `adult_figures`) or makes a NEW family; invites have no דור ב׳ kind; the approve UI has no דור ב׳ option. Today a child either joins by a general link as a listener (no family link), or, if his join request is approved, becomes a full member with a new family of his own (more rights than intended).
Next: design "approve as דור ב׳ of family X" (pick his child figure), plus a דור ב׳ invite from the child figure; the account is tied to the figure and gets the דור ב׳ rights (sends מי שברך names; no heart in the family tree — the family owner only; no tree edit). This also activates the דור ב׳ chip in P181/P181b.

## 10.12 — owner: audiences beyond channels
דור ב׳ (and other) abilities are set per feature by an audience, not by fixed rules: seats (who may set the family seats), forms (who sees each form), later menu and מי שברך. The P181 population block is the one control to reuse ([[feedback-one-box-control]] spirit: one picker, no copies).
