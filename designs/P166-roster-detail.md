---
topic: P166 פרט מהאלפון בתבנית
decisions: "[[topics/P144-message-templates]], [[decisions/P162-cards-in-app]]"
---
# P166 פרט מהאלפון בתבנית — designs

Related: [[topics/P144-message-templates]] (PR #27, Codex draft `docs/TEMPLATE-ROSTER-FIELD.md`) · [[decisions/P162-cards-in-app]] (3.12: templates never store cards; no change here)
Owner request through Noam (3.12): a template detail filled from the community directory (families classified חבר/ת קהילה or קבוע): one person / a couple / the family; stored titles; in a designed template the saved bold/colour on the whole name or the surname only. The choice changes only the text, never who receives the message.

## P166-roster-detail — round 1
- Date: 2026-12-03 (Israel time) · designer frame, awaiting owner review. Invented names only.
- Source: `~/work/kehilot-drafts/templates/P166-roster-detail.html` (self-contained; check shot `P166-shot.png`, 1600 wide).
- Shows: (1) template author: the detail popover gets "איך ממלאים את הפרט?" (הקלדה חופשית / בחירה מאלפון הקהילה) and, in a designed template, "ההדגשה והצבע יחולו על: כל השם / שם המשפחה בלבד" with an example (off with a hint until the detail has bold/colour); (2) publisher fill: family search → אדם אחד / בני זוג / משפחה → person → live box preview; (3) edge cases: no partner, different surnames, titles, "לרב" not "להרב", family not listed + typed fallback; (4) mazal tov: one concept with an explicit "זו המשפחה שעליה ההודעה" checkbox; (5) PC 1280. Phone 390 light + dark; PC light + dark. Strings went through the copy editor.
- Open questions (recommendation first): source chosen by the author (not "מהאלפון" on every detail at fill); one concept with the mazal tov family detail (explicit checkbox); typed fallback when a family is not listed; drop the ה of הרב/הרבנית after attached ב/כ/ל; children listed under "ילדים" in אדם אחד; "בני זוג" disabled with a reason, not hidden; titles always as stored; default mode משפחה.
- Not checked: very long names in the box, phone keyboard/screen reader, dark contrast (by eye), English.

![[designs/img/P166-roster-detail.jpg]]
![[designs/img/P166-roster-detail-2.jpg]]

- Artifact: https://claude.ai/artifact/P928AAA1V4fBYm6CoDB7Py
