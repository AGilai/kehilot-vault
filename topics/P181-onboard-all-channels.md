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
