---
topic: P90/P107 העץ: לב, סיווג ומצב
related: [[P153-community-members]], [[P136-date-reminders]]
---
# P90/P107 העץ: לב, סיווג ומצב — decisions
Design: [[designs/P107-tree-life-status]]

| Date | Decision (owner) | Notes |
|---|---|---|
| 28.10 | Gabbai sees the whole tree; Kohen/Levi default from father, editable; keep kippah figures; icon + first name only, details on tap; phone-first | family tree §17 |
| 18.11 | One positive control: heart + "ב״ה בריא/ה"; tapping opens other states; no stark word on the main screen | P107 |
| 18.11 22:40 | He meant the MAIN design (one control, sheet with 3 rows), not the alternative |  |
| 19.11 | ז״ל saves immediately on confirm |  |
| 24.11 | Never write "דמות/דמויות" on screen |  |
| 10.12 | **Tree "missing" dot = mandatory fields only (owner): the Hebrew first name and the father's name. The mother's name is not mandatory (asked only where מי שברך needs it). Tribe dropped from the dot (CTO reading: not named as mandatory).** All four rules (dot, card head, my details, gabbai card) become one. Report: Monderer family, 2 daughters-in-law flagged for their parents' names. | owner ~10:35 |
| 10.12 | **Correction (owner ~10:40): tribe IS mandatory for males (the gabbai must know it). A daughter-in-law is not checked for her father's name (Hebrew first name only).** Son-in-law keeps first + father + tribe (CTO reading). Mother's name never mandatory. | owner |
| 10.12 | **P182 frame approved (owner)** — what is missing, for whom: one wording, links to fields, menu names the people and opens the first flagged card. | owner ~12:00 |
| 13.12 | **P182 merged to main (owner OK); deploy waits** until a few items gather into one deploy. | owner |
| 13.12 | **PR40 (Noam, "born after sunset" checkbox) closed (owner):** no extra control. Like the bar mitzvah date: a typed Gregorian date fills its Hebrew equivalent, and the Hebrew day/month/year stay open to change — whoever knows he was born after sunset moves the day forward. The Hebrew date is the source of truth; the Gregorian shown is derived from it. (Main already works this way: the Hebrew selects stay visible and editable after typing.) | owner ~10:30 |
| 13.12 | **Reversed: PR40 evening-birth flag goes ahead (owner, at Noam's request).** Noam wants a stored flag so the civil and Hebrew birth dates never drift. Owner: "let's go with this — show me the design". Frame P186 first, then Noam aligns PR40 to it. Replaces the 10:30 row above. | owner ~12:30 |
| 13.12 | **P186 evening birth (owner): one flag, both directions.** Fill Hebrew or Gregorian; one checkbox "הלידה הייתה אחרי השקיעה" in both modes moves the other side (Hebrew set → Gregorian one day back; Gregorian typed → Hebrew one day forward). No "אור ל…" checkbox, no "תאריך עברי" link. Card afterwards: "…, אחרי השקיעה". Open: בין השמשות rule needs a rabbi before go-live. | owner ~12:45 |
| 13.12 | **P186 refined (owner): a small toggle עברי / לועזי — fill one, the other is locked, shown and computed; never both.** Flag per side: Gregorian chosen → "after sunset" (Hebrew +1); Hebrew chosen → "before midnight" (Gregorian −1). Draft 3. | owner ~13:00 |
| 13.12 | **P186 owner spec (rejects draft 4 look):** two rows × four equal controls — pencil + day/month/year dropdowns, same size and style, nothing decorative. Both rows always dropdowns; the closed one locked with computed values. Pencil opens a row and locks the other; filling its three fields populates the other. One flag below whose words follow the open side: Gregorian → "אחרי השקיעה" (Hebrew +1); Hebrew → "before" wording, evening before midnight (Gregorian −1). Draft 5. | owner ~13:40 |
| 13.12 | **P186 draft 5 feedback (owner): rows look the same.** Put עברי / לועזי inside the row as its first control (press = choose the set); default Hebrew; active row clearly coloured, the other greyed; maybe a ⇅ swap icon; a short hint by "תאריך לידה" ("לוחצים על עברי או לועזי…"). Draft 6. | owner ~14:00 |
| 13.12 | **P186 concept approved (owner, draft 6):** label inside each row (עברי/לועזי), default Hebrew, active row distinct, other locked + computed, hint, one checkbox per side. Look must be lighter ("boxes massive, buttons big") — draft 7 = visual only. | owner ~14:15 |
| 13.12 | **P186 draft 7 approved (owner: "now I am happy").** Noam aligns PR40 to the frame. | owner ~14:25 |
| 13.12 | **P186 built in-house on Noam's PR40 branch (his server work and flag kept) and merged to main** (runner npm 5060/0, server 5206 OK). For the next deploy. Rabbi confirmation of the sunset rule still before go-live. | CTO |
| 14.12 | **P186 wording (owner):** no "בליל". Hebrew side's checkbox = "הלידה הייתה ב־{greg date}, אחרי השקיעה" (the evening that opens the chosen day); without a full date "הלידה הייתה בערב הקודם, אחרי השקיעה". Gregorian side unchanged. | owner |
