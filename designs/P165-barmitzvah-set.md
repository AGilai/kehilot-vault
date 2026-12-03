---
topic: P165 כרטיסי בר מצווה — הסט המלא (קלאסיים + מאוירים)
decisions: "[[decisions/P165-designed-cards]], [[decisions/P161-barmitzvah-card-sets]]"
---
# P165 כרטיסי בר מצווה — הסט המלא — designs

Decisions: [[decisions/P165-designed-cards]] · [[decisions/P161-barmitzvah-card-sets]] · previous rounds: [[designs/P165-designed-cards]], [[designs/P165-illustration-concepts]]

## P165-barmitzvah-set — round 3 (one iteration of the entire set)
- Date: 2026-12-03 11:05 (Israel time) · designer frame, awaiting owner approval. Not published as an artifact.
- Owner 3.12 ~11:10: keep the entire set — the clean cards as in the beginning and the illustrated ones; people choose. Real verses on the Torah scroll.
- Source: `~/work/kehilot-drafts/cards/P165-set/P165-barmitzvah-set.html` (self-contained; check shot `P165-set-shot.png`, 1600 wide). Built by `build.py` from `clean.json` (P161 set data + round-1 landscape art and colour sets, pulled by `tools/extract_r1.mjs`), `s1.py`–`s5.py` (the illustrations), `kit.py`, `stam.py` (the verses), `glyphs.json` (letter outlines, `tools/extract_glyphs.py`), `copy.json` (Hebrew, reviewed by the copy editor), `page.js`/`page.css`. `check.mjs` runs `svgProblems` + the 200 KB cap; `tools/shots.mjs` makes the shot and previews.
- Art: `art/<card>-<portrait|landscape>[-<colours>].svg` (+ `aron-*-mono.svg`), 50 files, all pass `svgProblems`. Portrait 360 × 460/480, landscape 560 × 360.

| Group | Card | What | Colour sets | Portrait / landscape bytes |
|---|---|---|---|---|
| קלאסיים | ברכה `bracha` | as approved in P161 | זהב וכחול · רימון · זית | 1,112 / 1,106 |
| קלאסיים | כוכבים `kochavim` | as approved (kept: people's choice) | כחול לילה · בורדו · ירוק עמוק | 3,224 / 3,101 |
| קלאסיים | מכתב `mikhtav` | as approved | כחול · רימון · שחור וזהב | 1,612 / 1,626 |
| מאוירים | קורא בתורה `kore` | ink + watercolour; larger parchment with real verses (37:1–4) | תכלת · חול · זית | 76,542 / 79,431 |
| מאוירים | הנחת תפילין `tefillin` | hand redrawn (relaxed fingers, nails, three turns on the middle finger); sleeve runs off the card | שמש · תכלת · חמרה | 18,876 / 18,862 |
| מאוירים | מול ארון הקודש `aron` | cut paper; one-ink version for black-and-white print | כחול · בורדו · ירוק + mono | 18,505 / 18,697 (mono 10,159 / 10,333) |
| מאוירים | היד על האותיות `yad` | real verses in STaM letters (37:1–16), justified lines; gold word ישראל | כחול · חום · בורדו | 55,060 / 54,713 |
| מאוירים | כתר תורה `keter` | tablets carry א–י; hills run under the text in landscape | כחול · רימון · ירוק | 22,945 / 23,149 |

- Verses: Bereshit 37:1–16 (opening of Vayeshev; 37:17 checked and held in reserve), consonants only, no Divine Name; every word checked against Sefaria "Tanach with Text Only" and UXLC Leningrad consonants (tanach.us), identical. `stam.py` stops the build if a Name appears. Letters are outlines (`<use>` of one `<path>` per letter) from Stam Ashkenaz CLM (Culmus, GPL-2 with the font exception — CTO to confirm before go-live).
- Group names (copy editor): **קלאסיים / מאוירים** — "נקיים" reads as a blank card to a gabbai; the owner's own word was "clean", his call.
- Chooser: the round-1 editor, only the "כרטיס" section changes — PC shows both groups as two rows, phone 390 switches by a tab; the rest unchanged.
- Page also has: long-name check (all 8, both orientations), greyscale print simulation, the verses enlarged, the files table.
- Not finished / not checked: print on paper; contrast of the colour sets (by eye); one-ink art only for aron (keter is borderline in grey); phone rendering of `<use>` letters (react-native-svg) — browser only; font licence confirmation; the colour-set/landscape fields are still the round-1 data proposal, not in the set format.
- Owner questions (recommendation first): 1) approve all eight (3 + 5)? — yes; if trimming, yad first. 2) real verses in STaM letters on a card that is thrown away — ask the community rabbi once before go-live; fallback: break the lines so no three consecutive words of a verse show. 3) each boy's own parasha later? — not now; the art is a fixed file.

![[designs/img/P165-barmitzvah-set.jpg]]
![[designs/img/P165-barmitzvah-set-2.jpg]]
![[designs/img/P165-barmitzvah-set-3.jpg]]

- Artifact: https://claude.ai/artifact/ERcTkXWUF8FJwkcj7xiBZH
