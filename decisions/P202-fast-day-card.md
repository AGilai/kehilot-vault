# P202 – fast-day Home card

| Date | Decision | By |
|---|---|---|
| 19.12 | Owner request: a Home card for a fast day, like the zmanim card: fast start/end by community location with the place chip, מנחה from the schedule, an illustration tied to the day's meaning. Automatic from the Hebrew calendar for every community. | Owner |
| 19.12 | Icon → small illustration per fast from the day's meaning (Fable). Owner accepts most proposals; each fast handled on its own. עשרה בטבת: replace the triangles (tents) with shields so it reads as a siege; rethink. | Owner |
| 19.12 | Owner approved the card (frame P202) with עשרה בטבת picture א (shields in front of the wall); other pictures as recommended. Suggestions accepted: place chosen the evening before lasts until the fast ends; one card when the gabbai has a fast section; fast end = community time; no card for Yom Kippur; "צאת הצום". | Owner |
| 19.12 | Times are computed (Hebrew calendar + the zmanim engine at the chosen place), never hard-coded. Every מנחה row of that day from the schedule is shown (e.g. מנחה גדולה and מנחה), the gabbai's fast-day change in gold with its note. | Owner |
| 19.12 | Owner, strict rule for now: the card appears at 19:00 the day before the fast day and stays until the fast ends (all fasts, incl. ט׳ באב and a Sunday fast). | Owner |
| 19.12 | Owner: title leads with the day word ('מחר: צום עשרה בטבת', 'היום: …', 'הערב: תשעה באב'). Evening-start fasts (ט׳ באב) show from the morning of the eve ('הערב'); dawn fasts from 19:00 the day before; Shabbat is fine. | Owner |
| 19.12 | Owner: postponed ט׳ באב (starts מוצאי שבת) → card from Friday morning "במוצאי שבת: תשעה באב", Shabbat "הערב, במוצאי שבת", then "היום". Wording computed per moment. No card for תענית בכורות; Yom Kippur keeps its festival card. | Owner |
| 19.12 | Location stays pinned to the community's place; the member changes it with the chip (CTO recommendation; no auto-detect). | CTO / owner open question |
| 19.12 | Owner: reminders on the fast times like everywhere (P200 sheet): tap "תחילת הצום"/"צאת הצום" → reminder (e.g. an hour before to wake and eat); lead up to 120 min for fasts; "רק הצום הזה"/"קבוע". All-methods page via a small link. | Owner |
| 19.12 | Owner correction: no מנחה on the fast card — only start and end (times from the same engine/place as the זמני היום card). Mincha stays in זמני התפילות. | Owner |
| 19.12 | Owner: for now the card ships with the hard-coded rules (both cards may appear if a gabbai turned on a fast section). Next design (tomorrow): ~10 days before a fast the gabbai is offered the default card and when it will launch; he can ignore, keep, or change how long before it appears. | Owner |
| 19.12 | Deployed 0.1.216 (card) 22:19; owner saw it on his phone: 'very good'. 0.1.217: zman page — no ✓/olive after 'הזמן עבר'; moments (הנץ, שקיעה, חצות) hold 'הגיע' 5 min (others 30). | Owner |
| 19.12 | Owner: the card states the method: a footer 'הזמנים לפי …' (start by the member's day definition — named as 'השיטה שלכם' when it differs from the default; end = community's הזמן המקובל); tapping it opens the day-definition setting. | Owner |
