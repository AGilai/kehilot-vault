---
topic: P198 זמני היום מול כל השיטות
related: [[designs/P198-zmanim-range]]
---
# P198 Zmanim vs all methods, against now — decisions

| Date | Decision (owner) | Notes |
|---|---|---|
| 16.12 | From report 01M9ZMAW (per-zman method): no per-zman setting; a read-only view of each zman's window across all methods vs now. | Fable draft 1: C list / A axis / B dial. |
| 16.12 | Phone = hybrid (A axis overview, tap → C detail); web = A + list. No Sephardi/Ashkenazi toggle: methods already cover it, the member knows their method. Rows: dawn/fast start, shema, tefila, mincha, mincha ketana, plag, tzeit/fast end; + Shabbat end on Shabbat. Ma'ariv not a row (early Ma'ariv = plag row). | Tzeit row shows the methods we already compute, like every row. |
| 16.12 | No rabbi question for tzeit: show what we know. | |
| 16.12 | Never label a method "לוח הקהילה": use "הזמן המקובל". צאת השבת shows 5 common opinions (Geonim/GRA, הזמן המקובל, Chazon Ish, רבנו תם, 90 min). Spelling "רבנו תם". | Draft 2.1. Fable chose Geonim 4.61°, Chazon Ish 45 min (40 = same as 8.5° that date), 90 fixed min — owner to confirm. |
| 16.12 | Owner: "great work - approved for coding" (draft 2.1 as drawn: Chazon Ish 45 min, "90 דקות", no 120). | Next: copy editor → dev build on a branch behind a switch → :8100 review. |
| 16.12 | Personal "my view" for day times: simple (today) or all-methods. Pinned from inside each view ("pin as my view"), symmetric links between the two; pinned all-methods = Home card shows ranges + status dots. Also one line in הזמנים שלי. | Answers report 01M9ZMAW better than per-zman methods. Fable round 3 → owner → copy editor → added on feat/p198-zmanim-range. |
| 16.12 | Replaces round 3 "pin": the Home card's bottom row is a toggle — simple ↔ all methods ("הזמנים לפי כל השיטות" / "לתצוגה הפשוטה"); the last choice is remembered. All-methods card = each time as a range + status dot; tapping a time opens its page. The day-timeline sheet (axis with bars and now line) is dropped. | Owner: "we are aligned". Card look = round 3 figure ד; zman page = round 2.1. |
| 16.12 | Correction: owner prefers the day timeline (round 3 section 1) over the range-list card (section 2). The toggle switches the Home card in place between the simple list and the day timeline; last choice remembered; tap a row → zman page. Range-list card dropped. | Supersedes the previous row. |
| 16.12 | :8100 rounds: axis always includes now; dawn closes at sunrise, mincha ketana and plag at sunset; toggle with a swap icon (web: header, left end; phone: bottom). Weekday row "ערבית" replaces צאת הכוכבים: opens at tzeit (all methods), closes at chatzot halayla. | Owner reviewing on :8100. |
| 16.12 night | Owner: "Release all. Approved" — P198 released with its switch on (ZMANIM_RANGE_V1 = true), bundled with PR #46 (Safari flicker), the fonts cache fix, the empty-poll fix and PR #47 once its recheck passes. Past squeeze also squeezes open-ended rows once all methods came (CTO choice, shown to owner). ערבית page list sorted by time (מוקדם first). | Owner approval in chat. |
| 16.12 night | Owner: עלות השחר is a point (no close at sunrise). Its zman page shows the halachic landmarks: שחרית בדיעבד (dawn), טלית ותפילין (משיכיר), שחרית לכתחילה (הנץ). | Owner in chat after release. |
| 20.12 | **P207 (owner, after report 01MA9WH3 / 01M9ZMAW):** replaces the 16.12 "view only" decision. Zman page: no ✓ circle for status. Tint + short word/icon per method row: "from" zman — before light red, arrived green; "until" zman — before green, near after light red, far after grey; a "from" zman that stops mattering → grey. The circle becomes ONE choice per zman = the method I follow; default from הגדרת היום; "שונה" + reset; applies to Home, fast card, reminders, personal print; others read in the app; saved on the account; community sheet unaffected. Designer → frame P207. | owner |
