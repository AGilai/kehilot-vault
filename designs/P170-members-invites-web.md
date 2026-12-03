---
topic: P170 חברים והזמנות במחשב (שירות נפרד)
decisions: "[[decisions/P170-members-invites-web]]"
---
# P170 חברים והזמנות במחשב — designs

Decisions: [[decisions/P170-members-invites-web]] (row 1: the owner's brief, 3.12 ~21:10–21:20) · built on [[topics/invites-service]] · supersedes the drafts in [[designs/P169-invites-flow]] · the dashboard it follows: [[designs/P167-users-table]]

## P170-members-invites-web
- Date: 2026-12-03 (Israel time) · **draft 1**, for owner approval · orange "חדש" = does not exist today
- Source: `~/work/kehilot-drafts/invites/P170-members-invites-web.html` (copy-editor reviewed 3.12)
- Artifact: https://claude.ai/artifact/SHoaoFk7v3HMPki5K7toTa
- Frames (web only, no phone): 1 members home 1440 light (tiles, "ממתינים לכם" open, the families table) · 1ב 1440 dark (band closed, two filters active) · 2 invite creation 1440 (family with a card, after "יצירת ההזמנה") + the three other kinds' first column + the second column before a classification is chosen · 3 invite status board 1440 · 4 family card as a 540 side panel over the list + person card + account without a card · 5 the four screens at 1280×800 (status filter menu open)
- Design: one service, three views (משפחות ואנשים · הזמנה חדשה · מצב ההזמנות) on the 1240 admin column; rows 40–44, buttons 28–32, details in a side panel instead of full-screen sheets · creation = את מי (four kinds: family_card / family_new / individual / shared) → כמי (mandatory, no default; listener and tech only for an individual or a shared link) → the message with the code and a send row per person (WhatsApp direct, copy message, copy link, "עוד…") · status = 4-step track (נשלחה → נפתחה → נרשם → הצטרף) + end states, count tiles that filter, header filters, one action per row by status (send, resend, extend, approve / decline, create / connect card, revoke) · nothing hidden: unclassified member, account without a card and a possible duplicate stay in the list and come to "ממתינים לכם"
- Functions the screens need that the service spec lacks (listed in the frame): invite state per person in the members list · inviter's name · change classification on a live invite · the duplicates themselves (and a dry run) · ids on a shared link's people + its counters in the list · search / paging / expiring filter · whether e-mail is sent by the server · a label for a shared link · one "waiting for you" counter
- Open questions: where the service sits (replaces the members screen + "הזמנה" on PC) · listener / tech only for individual and shared · one message per adult vs one family link · individual by e-mail fills the family himself · retire the old invite screens

![[designs/img/P170-members-invites-web.jpg]]
![[designs/img/P170-members-invites-web-2.jpg]]
