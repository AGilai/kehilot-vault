---
topic: מקומות: חוקי יסוד
related: [[P109-seats-one-screen]]
---
# מקומות: חוקי יסוד — decisions
Design: [[designs/seats]]

| Date | Decision (owner) | Notes |
|---|---|---|
| 26.10 | Show a person's seats in a frame of +-2 rows; own seats "needed" vs "freed"; not red/green alone; others' seats grey without names | CTO advice accepted |
| 28.10 | Auto-link a registering family to a seat holder on a unique certain match; gabbai notified and can undo; uncertain = suggestion |  |
| 28.10 | Gabbai map shows owner surname (+ initial when surnames repeat), default zoom old x1.1 |  |
| 6.11 | Later: "המקומות שלי" map and shortcut | backlog |
| 24.12 | **P209 seats one-tap (owner):** after Friday night is answered and Shabbat morning is not, "next" becomes two buttons: primary "same for all of Shabbat — send" (copy + send, any answer), secondary "Shabbat morning different" (opens the tab). Mixed-mode weeks keep single "next". Frame first, then build. Follows the 13.12 wizard CR. | owner |
| 24.12 | **P209 frame approved (owner):** as drawn, secondary label "תשובה אחרת לשבת בבוקר ‹" (copy-editor text). Build next; also hide the "כמו בליל שבת" chip in mixed-mode weeks. | owner |
| 24.12 | **P209 deployed (owner OK):** dev 1.0.235 (e3640130). npm 5404, smoke 478, QA 27/27, נריה read-only 65/0. Fixture screen check: matches frame at 390x844/360x740 light+dark, label on one line; 360x660 scrolls 6px (P109 one-screen rule) — small follow-up fix. | owner |
