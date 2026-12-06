---
topic: P153 חברי הקהילה
related: [[P130-invites]], [[P64-directory]]
---
# P153 חברי הקהילה — decisions
Design: [[designs/P153-community-members]]

| Date | Decision (owner) | Notes |
|---|---|---|
| 3.11 | "חברים והרשאות" is only people marked as members, not the whole gabbai list; one people base, two views |  |
| 3.11 | Tags belong to a layer (management / gabbai); קבוע/אורח become built-in gabbai tags |  |
| 4.12 | **Every living adult of a family whose head is חבר/ת קהילה ('א') counts as חבר/ת קהילה — in the members list and the chips too, not only in the internal count (P135).** A stored classification of their own still wins. (Report 01M903RZ, family with the wife joined through an unclassified invite.) | owner ~11:50, approving CTO recommendation |
| 6.12 | **A card other than the head's no longer says "חבר/ת קהילה · נקבע אצל {head}".** The spouse reads the family's membership (כן / לא) with "נקבע לכל המשפחה יחד" under it. A son reads his own class, "סיווג: דור ב׳" (or דור ב׳-נשוי), with "נקבע לפי החברות של המשפחה" under it (copy editor: the family itself is not דור ב׳). A daughter has no class and gets no row (דור ב׳ is for boys only, 4.12). The switch stays on the head's card. Cause: the card wording predates the 5.12 family rule, and it shows up the moment a family registers (the gabbai's card turns read-only). (Reports 01M96B6D, משפחת מולד.) | CTO, delegated 6.12 |
| 6.12 | **The gabbai's read-only card (a family that hasn't allowed edits) shows the bar mitzvah parasha with its date, and a daughter's bat mitzvah date, as the family's own card does.** Before, only the birth date showed. (Report 01M96B6D.) | CTO, delegated 6.12 (bug) |
| 6.12 | ~~SUPERSEDED ~22:05, see below~~ **A son of a member family IS a member: his card reads "חבר/ת קהילה: כן · דור ב׳", with no line under it.** He's a member because he's דור ב׳. Only a married son (דור ב׳-נשוי), or one the gabbai marks otherwise, is not a member: "לא · דור ב׳-נשוי". This replaces the "סיווג: דור ב׳" row of earlier the same evening. | owner ~21:35 |
| 6.12 | ~~CORRECTED ~22:05, see below~~ **דור ב׳ is derived, never stored (owner ~22:00):** every child, boy or girl, of a member family is דור ב׳ and a member. Exceptions are gabbai badges (עזב …). **A married son is a דור ב׳ who left:** he stays "דור ב׳", with the status "עזב", whether that comes from his marriage (derived from the tree) or from a badge. He is not a member and not in the aliyot דור ב׳ group. That changes today's "כולל דור ב׳", which adds married sons and sons-in-law to the group. Checked 6.12: no child has a stored class in נריה, נריה טסט or גילאי. Open: how members are counted (families / people / both; CTO recommends both). | owner; CTO to design and build tests-first, show before/after counts before live |
| 6.12 | **The model (owner ~22:05, final): the PARENTS are the members. A child is not a member: a child of a member family is דור ב׳, boy or girl, derived from the parents and never stored. A married son is a דור ב׳ who left ("דור ב׳ · עזב"); a gabbai badge "עזב" does the same. Member counts stay adults only, so no numbers change. Aliyot: married sons and those who left are out of the דור ב׳ group.** The card's line for a child: "דור ב׳" / "דור ב׳ · עזב", never "חבר/ת קהילה: כן". | owner |
