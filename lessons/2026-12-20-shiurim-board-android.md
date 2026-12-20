# Lesson — shiurim board blank on Android (20.12)

**What happened:** owner report 20.12 07:52 (deploy 217, Android): the שיעורים week board showed one row, then a long empty area. Model and web render of live נריה data show all 9 rows; the space is laid out, only Android didn't draw it (or the in-app capture missed it). Suspect (unconfirmed): the prayer-anchor line, an absolute view with top:'50%' (week.tsx 203–213), used by the Shabbat rows anchored to שחרית since 15.12.

**Why tests missed it**
1. Board tests use invented data: one anchored row (weekday מנחה), none on Shabbat שחרית, no fast day.
2. Deploy QA runs on the web; nothing draws this board on Android.
3. The live read-only check (65 reads) only checks the routes answer; it doesn't build the board.
4. Core gap: no check of how a screen *draws on Android* with real-shaped data — model tests can't catch drawing bugs.

**Guards**
- tests/shiurimBoardGuard.test.ts (branch fix/shiurim-board-rows): every day 13.12–3.1 × 4 times, נריה-shaped data, one row per shiur.
- To add: live read-only check builds the board and compares rows to SHR# count; Android visual check of שיעורים in the phone QA sheet.

**Rule going forward:** when a screen's data shape changes (anchors, new row kinds), test with the community's real shape, and check it once on Android before calling it done.
