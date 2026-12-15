---
topic: P159 שיעורים בעורך הזמנים
related: [[P138-shiurim]]
---
# P159 שיעורים בעורך הזמנים — decisions
Design: [[designs/P159-shiur-in-schedule]]

| Date | Decision (owner) | Notes |
|---|---|---|
| 2.12 | Approved inline in the schedule editor (both open questions answered "no") |  |
| 3.12 | Delete-shiur notice wording: "שמעוניינים בשיעור" (not "שסימנו"): a shiur shown to all counts every adult who didn't turn it off | owner 08:55 |
| 3.12 | **The shiurim switch leaves the times tile** (owner 18:20: "לוח מלא" beside "שיעורים · פעיל" read as a shiurim board and opened prayer times — "not coherent at all"). The integrated / not-integrated choice lives **inside the shiurim board** only; a community whose shiurim are only integrated (נריה) has no switch; "לוח מלא" stands alone with a name that says prayer times | owner 18:20 (his direction) |
| 3.12 | **Refined:** the times tile's foot has two links — "זמני התפילות לכל השבוע" (full prayer times) and under it a link to the **full shiurim board**, shown whenever the community has any shiurim (נריה: the 4 דף יומי). No shiurim → no link. The integrated yes/no switch is **inside the shiurim board** whenever there are shiurim (not only for "many" communities) | owner ~19:00 |
| 3.12 | Shiurim a member marked "מעניין אותי" **stay in their prayer times even with the switch off**; the inner "כל השיעורים" link (שיעורים השבוע) removed — the foot link is the one way to the board | owner ~19:25 |
| 13.12 | **P187 (home shiurim) rules, owner on draft 3:** a shiur on the shown day is a row in the times card. A separate "שיעורים" card under it lists up to 3 NEXT shiurim that are not in the shown day's rows (no repeats; rolling, e.g. on Monday the next Sunday shiur returns). Nothing to list → no card: back to two links at the times card's foot, "זמני התפילות לכל השבוע" then "השיעורים לכל השבוע". Frame draft 4 then build. | owner ~14:40 |
| 13.12 | **P187 wording (owner on draft 4):** a non-daily shiur on the shown day gets a sub-line with a bold "היום!" and then its recurrence (e.g. "ובכל ימי ראשון · הרב … · אחרי …"). Card rows say "בימי ראשון" (plural), with no date. Rule everywhere: dates shown in the app are Hebrew dates; a recurrence wording needs no date. | owner ~14:55 |
| 13.12 | **P187 exact wording (owner):** shown-day row "היום! ובכל יום ראשון · …" (singular after ובכל); card rows "ימי ראשון · …" (no ב). Tomorrow tile: "מחר! ובכל יום ראשון". | owner ~15:05 |
| 13.12 | **P187 draft 5 approved** (including "מחר!" when the times card shows tomorrow). Built in-house. | owner ~15:45 |
| 13.12 | **Owner: shiur occurrences + details (→ frame P189):** move this week's occurrence to another day, a note for one occurrence, a clear cancel; a one-off shiur for a single date ("היום שיעור השלמה…"); link a brochure (attachment notice) to a shiur; pressing a shiur anywhere opens its details: the brochure if linked, otherwise a short info sheet with "השיעורים לכל השבוע" at its bottom. | owner ~18:40 |
| 13.12 | **P188 (shiurim on the week print) draft 1** sent: daily shiurim as rows inside ימי החול and the Shabbat box; an "עוד שיעורים" block (up to 3) only in free space; dropped first. | CTO |
| 13.12 | **P188 approved (owner):** Shabbat shiurim that meet every Shabbat go into the print's Shabbat box. Build. | owner ~18:50 |
| 13.12 | **P189 draft 1 approved (owner): build.** Shiur press → brochure or details sheet; one-week changes (time/day/note/cancel); one-off shiur; brochure linked to a message. | owner ~18:55 |
| 15.12 | **The "הרבה שיעורים בקהילה" switch is cancelled (owner).** It had been turned on in נריה at 13:17 and switched Home to the old P138d view: no shiur rows in the times, a "שיעורים היום" card instead, and no P187 "שיעורים" card (Rav Wasserman's shiur disappeared). One behaviour for every community: P187 on Home (shown-day shiurim as rows, the next 3 in the "שיעורים" card, the two foot links) and P188 on the week print. The many view, its "שיעורים היום" card, the PC link card and the many-only "שיעורים קבועים" print box go away; the switch leaves the shiurim admin and the settings overview. | owner ~13:55 |
| 15.12 | **Bug (owner): the Shabbat card left out shiurim shown only to those who marked "מעניין אותי".** Fixed per P187: every shiur held that Shabbat that is on for the member is a row; it is not repeated in the "שיעורים" card. Merged with the switch removal (9c78137a), ships in the late-night deploy. | CTO (bug-fix approval) |
