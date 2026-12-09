---
topic: P170 חברים והזמנות במחשב (שירות נפרד)
decisions: "[[decisions/P170-members-invites-web]]"
---
# P170 חברים והזמנות במחשב — designs

Decisions: [[decisions/P170-members-invites-web]] (row 1: the owner's brief, 3.12 ~21:10–21:20) · built on [[topics/invites-service]] · supersedes the drafts in [[designs/P169-invites-flow]] · the dashboard it follows: [[designs/P167-users-table]]

## P170-members-invites-web
- Date: 2026-12-03 (Israel time) · **draft 2** (after the owner's review ~22:10), for owner approval · orange "חדש" = does not exist today · violet "סבב 2" = changed since draft 1
- Source: `~/work/kehilot-drafts/invites/P170-members-invites-web.html` (copy-editor reviewed 3.12, both rounds)
- Artifact: https://claude.ai/artifact/Jccs1QWCwhUv1xcZd6xdqT (published 9.12)
- Frames (web only, no phone): 1 tab "חברים" 1440 light (three plain sentences that wait for a decision + the calm families table) · 1ב 1440 dark (nothing waiting, one filter) · 2 tab "הזמנות", open invites 1440 + the "סגורות" view · 3 "הזמנה חדשה" 1440 (family with a card, after "יצירת ההזמנה"; unchanged from draft 1) + the three other kinds + the classification column before a choice · 4 family card as a 540 side panel + person card + account without a card + join request · 5 the screens at 1280×800
- Design (draft 2): two tabs, חברים and הזמנות · חברים = who is in the community: family, adults, in the app / not yet (and when invited), classification, phone, at most one action ("הזמנה"), row click opens the side panel; what needs a decision is a plain sentence with one button · הזמנות = open invites by default (tiles per step, 4-step track, code, one action per row), "סגורות" (joined, approved, declined, revoked, expired) one click away, "הזמנה חדשה" as the main button · creation unchanged: את מי (four kinds) → כמי (mandatory) → the message and a send row per adult (WhatsApp direct, copy message, copy link, "עוד…" opens the gabbai's own mail / SMS app; the server sends nothing)
- Functions: everything the screens need is in [[topics/invites-service]] (branch feat/invites-service); the single "waiting" counter is no longer needed
- Open questions: expired invites go to "סגורות" (flagged before) or stay open · the service replaces today's members screen + "הזמנה" on PC · mail from the gabbai's app (as built) or server-sent
- Draft 1 (superseded 3.12 22:10): members home with seven tiles, the "ממתינים לכם" band and invite state in every row; three views in one bar

![[designs/img/P170-members-invites-web.jpg]]
![[designs/img/P170-members-invites-web-2.jpg]]
![[designs/img/P170-members-invites-web-3.jpg]]
