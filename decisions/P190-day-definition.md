---
topic: P190 הגדרת היום (שיטות זמנים)
related: [[P159-shiur-in-schedule]]
---
# P190 הגדרת היום — decisions
Origin: member change request 01M9R01T (13.12, "לאפשר בחירת זמנים לפי שיטות נוספות"), plus another app's list of dawn methods the owner forwarded.

| Date | Decision (owner) | Notes |
|---|---|---|
| 14.12 | The setting is **how the day is defined** (a variant: 16.1°, 18°, 72/90/96 proportional minutes, 60/72 fixed minutes, Baal HaTanya), not just "מג״א". Every MGA time follows it (עלות, ק״ש, תפילה, מנחה, פלג, צאת). חצות does not change (all these methods are symmetric around solar noon). | owner + CTO, ~13:00 |
| 14.12 | Send to the designer: collapsed choice in "הזמנים שלי" (default 16.1° as today), a gentle hint for people who don't know the methods, "לא מצאתי את השיטה שלי" request, web view. Frame P190. | owner |
| 14.12 | **Frame approved** ("very good design"). Open points not answered → CTO defaults: phone picker = option B (luach table); add the 4 MGA rows; the evening one named "סוף היום · מג״א" (not צאת, to avoid reading it as Shabbat end); existing alot72 row renamed "עלות השחר · 72 דקות קבועות"; בעל התניא left out of the first build until a rabbi confirms its scope; link keeps the owner's wording "לא מצאתי את השיטה שלי"; definition row at the top. | owner + CTO defaults, ~15:10 |
| 14.12 | Built and merged to main (d349cfa2, CI #269 green) for 0.1.201. PC = centred dialog (shared WebPane, P189 pane reuses it). Request toast without "הדיווחים שלי" action (root toast refactor deferred). | CTO |
