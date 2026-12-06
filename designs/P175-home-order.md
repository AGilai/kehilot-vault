# P175 — סדר הכרטיסים בבית, לכל אחד
Artifact: https://claude.ai/artifact/SjjVtzXjknaY8qsww4p4x4 · frame: kehilot/design/mockups/frames/P175-home-order.html
Decisions: [[decisions/P175-home-order]] · related: [[decisions/P106-home-wide]] (the wide tiles, "תצוגה" picker, choice saved in the browser), [[decisions/P173-daf-yomi]] (the daf band rides in זמני היום), [[decisions/design-system]] (web is not a phone copy)
Request: owner 5.12 (CR), approved 6.12: whoever wants זמני היום (and the daf yomi band) scrolls far down Home; let each person move the cards they care about up.
Draft 1, 2026-12-06 (Israel time), for CTO approval (delegated for the trip). Figures: נריה, Mon 7.12.2026 09:15, zmanim from schedule/zmanim.ts, daf from schedule/dafYomi.ts (ערכין כ׳); Friday 11.12 14:30 (ערכין כ״ד, candles 15:56); משפחת גילאי Sun 6.12 11:00 with the trip day-1 rows.
Movable: the four P106 sections, same model on phone and PC — זמני התפילות (daily: week card + שיעורים היום + solo specials), שבת (Shabbat card or its Yom Tov replacement + extra specials + Hebcal fallback), מה חדש בקהילה, זמני היום (chip, הזמנים שלי, daf band). Fixed: date/greeting header, the transient top cards (invite, test build, store update, first steps, open seat form, one-time cards), the bottom rows (guest cards, quiet seat row).
Storage (rec.): on the device, one order for all communities, as `order` in the existing P106 choice (`kehilot.homeView`); no server, no gabbai default. Alternative: account-wide like עריכת הפעולות (+~0.5 day).
Phone: quiet "סידור הבית" link at the foot of Home (+ a row in the אני menu) → sheet with 4 rows (⠿ + visible ▲▼, the KehilotOrder/ActionsEdit row), saved at once, "חזרה לסדר הרגיל" + undo toast. Friday/Shabbat: the prayer and Shabbat cards swap within their chosen slots, as today. Hide on phone: out of scope.
PC (1280): drag a tile in place by the ⠿ that shows on its header (no edit mode, HTML5 drop + "שחררו כאן"), keyboard arrows on the grip; the "תצוגה" popover's sections list gains ⠿/arrows and "חזרה לסדר הרגיל".
New cards later: placed right after their default neighbour; no saved order = always the default.
Build estimate: 2.5–4 dev days. Status: awaiting approval. New strings are drafts for the copy-editor (listed at the frame's end).

![[designs/img/P175-home-order.jpg]]
![[designs/img/P175-home-order-2.jpg]]
![[designs/img/P175-home-order-3.jpg]]
![[designs/img/P175-home-order-4.jpg]]
