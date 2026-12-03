---
topic: P165 כרטיסים מעוצבים — סגנונות ועורך
decisions: "[[decisions/cards]], [[decisions/P161-barmitzvah-card-sets]], [[decisions/P162-cards-in-app]], [[decisions/P163-card-editor]]"
---
# P165 כרטיסים מעוצבים — סגנונות ועורך — designs

Decisions: [[decisions/cards]] · [[decisions/P161-barmitzvah-card-sets]] · [[decisions/P162-cards-in-app]] · [[decisions/P163-card-editor]]
Owner request 2.12 night: the designed cards also lying down (landscape), and an editor where a card comes with a closed list of styles. Owner 3.12: the subject is the rich designed card; only the editor is limited.

## P165-designed-cards — round 2 (bar-mitzvah illustrations)
- Date: 2026-12-03 (Israel time), round 2 · designer frame, awaiting owner review
- Owner feedback 3.12 on round 1: overall impression good; not fond of the stars; each card needs an illustration related to bar mitzvah (there is room, it is not an icon).
- Source: `~/work/kehilot-drafts/cards/P165-designed-cards/P165-designed-cards.html` (check shot `P165-shot.png`, 1600 wide). Round 1 kept as `P165-designed-cards-r1.html`. The page is built by `build_r2.py` from round 1 + `art_r2.py` (the drawings).
- Art files: `~/work/kehilot-drafts/cards/P165-designed-cards/art/<set>-<portrait|landscape>.svg` (+ `-mono.svg`, one ink for black-and-white print). All 12 pass the packages/cards SVG check (`svgProblems`), 4–6 KB each.
- What changed:
  - כוכבים is replaced by a new set, proposed name **תפילין** (id `tefillin`): same dark ground and the same 3 colour sets, no stars; a boy putting on tefillin inside an arched window (top of the card standing, right side lying down, facing the text).
  - ברכה: an open Torah scroll on the bimah with a yad (bottom of the card standing, beside the text lying down). Frame, "מזל טוב" and the diamond rule as approved.
  - מכתב: a folded tallit with a siddur replaces the small tefillin seal (bottom of the letter standing, in the blue band lying down). The small star in the arch became a diamond.
  - Each illustration is recoloured by the set's colour-swap map; a one-ink version exists for print (data: optional `imageMono`).
  - The boy: drawn in profile with no facial features (recommended: modest, not a particular child, readable small and in one ink). Alternative shown: the arm and hand only.
- Unchanged: wording, the 5 styles, the editor sections (only the card images in them), the data proposal, the 8 open questions + P162 1–6. Added 3 questions on the art: how to draw the boy, the name תפילין, which illustration goes with which card.
- Not checked: print on paper; contrast of the colour sets (by eye only).

![[designs/img/P165-designed-cards.jpg]]
![[designs/img/P165-designed-cards-2.jpg]]

- Artifact (round 1 only; round 2 is not published yet): https://claude.ai/artifact/SBQU2kDJff3QHtvYGxqivD

## Round 1 (2026-12-03 09:10)
- Approach: a card = set (art) × orientation (לאורך as approved / לרוחב, new art per set) × a closed list of 3 colour sets per set (a colour-swap map in the set's data). Editor: card → orientation → colours → details (parents, boy, Shabbat line, community line) → lines with one of the set's 5 styles each; no free font/colour/size. "עריכה מתקדמת" link opens the P163 editor.
- Covers: all 3 sets × both orientations × 3 colour sets (+ long-name fit check); editor on PC 1280 (one screen) and phone 390 (P162's phases); feed, Home and sheet (P162 print option A); data proposal (`landscape`, `variants`, `Message.card.orientation/variant`); open questions + P162 pending decisions 1–6 with recommendations; strings table (copy editor reviewed: לאורך/לרוחב, צבעים).
- Round-1 previews were replaced by the round-2 ones above; the round-1 source is `P165-designed-cards-r1.html`.
