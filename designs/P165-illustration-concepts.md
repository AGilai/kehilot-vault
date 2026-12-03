---
topic: P165 כרטיסים מעוצבים — סבב קונספט לאיורים
decisions: "[[decisions/P165-designed-cards]], [[decisions/P161-barmitzvah-card-sets]]"
---
# P165 סבב קונספט לאיורים — designs

Decisions: [[decisions/P165-designed-cards]] · [[decisions/P161-barmitzvah-card-sets]] · previous rounds: [[designs/P165-designed-cards]]

## P165-concepts — illustration concept round (five directions, one card each)
- Date: 2026-12-03 10:30 (Israel time) · designer frame, awaiting owner review. Not published as an artifact.
- Owner 3.12 10:12: round-2 illustrations too simple; wants more advanced, modern illustration (reference: ink + watercolour boy reading the Torah). Concept round first: 4–6 ideas, each implemented once, then discuss and only then the full sets.
- Source: `~/work/kehilot-drafts/cards/P165-illustration-concepts/P165-concepts.html` (check shot `P165-concepts-shot.png`, 1600 wide). Built by `build.py` from `c1.py`–`c5.py` (the drawings), `kit.py` (ink strokes, washes) and `copy.json` (Hebrew copy, reviewed by the copy editor). `check.mjs` runs `svgProblems` on the art.
- Art: `art/<concept>.svg`, portrait 360 × 480, text laid over by the page. All five pass `svgProblems`; cap is 200 KB per art.

| # | Concept | Subject | Style | Boy | Bytes |
|---|---|---|---|---|---|
| 1 | קורא בתורה (`kore-batorah`) | boy in a tallit reading the open scroll with a yad | ink line + watercolour washes | face shown, gaze lowered | 55,192 |
| 2 | הנחת תפילין (`tefillin`) | arm and hand close-up, seven turns, the bayit | modern even line + flat colour, print dots | no face | 12,679 |
| 3 | מול ארון הקודש (`aron`) | boy from behind in a tallit before the ark, nested arches | cut-paper layers with soft shadows | from behind | 18,505 |
| 4 | היד על האותיות (`yad`) | the yad on the columns of writing, one gold word | engraving line + hatching, one ink + gold | no figure | 45,055 |
| 5 | כתר תורה (`keter`) | dressed Torah scroll with crown, tallit and tefillin | flat geometric with printed grain | no figure | 17,282 |

- Designer ranking: 1, 3, 5, 2, 4. Recommendation: ink + watercolour as the set style, three subjects (reading the Torah, tefillin, tallit before the ark); cut-paper as an optional second, more festive set.
- Technical note given to the owner: four styles are native to SVG; ink + watercolour in SVG lacks real paper texture and bleed (designer's estimate ~80% of the reference look). Separate option: commissioned hand-painted raster art (PNG/WebP) — needs a raster file type in the set format, sourcing the art, and loses automatic colour swaps.
- The writing in concept 4 is stand-in marks in the manner of scroll script, deliberately not real words (no verses or names on a card).
- Open questions to the owner: which direction(s) go to a full set; face or no face; SVG watercolour or commissioned painting; which subjects make the set.
- Not checked: print on paper, black-and-white versions (assessed by eye only), colour-swap variants, real landscape art (thumbnails are quick crops).

![[designs/img/P165-illustration-concepts.jpg]]

- Artifact: https://claude.ai/artifact/Y49qTpDkzqcDFbhiwK6iJU
