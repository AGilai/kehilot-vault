# P187 שיעורים בכרטיס הזמנים (בית)
Source: owner reports 01M9NXRZ + 01M9NXTP (12.12). Frame: design/mockups/frames/P187-home-shiurim.html · artifact https://claude.ai/artifact/MLfZGL569rW9Kmm5AaJEHc

## Draft 1 (13.12)
- A shiur on the shown day becomes a schedule row (at its time, or after the prayer it follows), styled like the דף יומי rows.
- "זמני התפילות לכל השבוע" comes right under the rows, then the "עוד שיעורים השבוע" section (up to 3 lines + "ועוד {n} שיעורים"), then "השיעורים לכל השבוע". The gabbai's עריכה sits at the end of that link row.
- Cause in the code: only a shiur held every weekday is a row (inHomeTimes in src/shiurim/week.ts).
- Open question: the section shows only shiurim still ahead this week (recommended), or also past ones.
- Build note: update he.json shiurimManyInfo.
- Draft 2 (13.12, owner: group them): one soft block inside the tile = header "עוד שיעורים השבוע" + up to 3 lines + "השיעורים לכל השבוע" (+ gabbai עריכה at its end); prayer-times link outside, under the rows; no other shiurim → block = just the link.
- Draft 3 (13.12, owner: "not clear, needs full separation, title שיעורים"): separate שיעורים card under the times card (olive edge), title + up to 3 upcoming rows in normal ink + "השיעורים לכל השבוע"; gabbai עריכה by the title; none upcoming → title + link. Moves with the times card, hidden when it is collapsed.
- Draft 4 (13.12, owner rules): card = next 3 not in the shown day, rolling 7 days, rows "יום ראשון, 20.12 · הרב …"; nothing to list → no card, two links at the times card foot (gabbai עריכה at the end of the shiurim link). Copy-edited.
- Draft 5 (13.12): shown-day row "היום!/מחר! ובכל יום ראשון · …"; card rows "ימי ראשון · …"; no dates (owner rule: dates are Hebrew). Copy-edited.
- Status: approved by owner 13.12 (building)
