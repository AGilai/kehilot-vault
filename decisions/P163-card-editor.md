---
topic: P163 card editor (עורך הכרטיס)
related: [[P162-cards-in-app]], [[P84-marking]]
---
# P163 · עורך הכרטיס — decisions
Design: [[designs/P163-card-editor]]

| Date | Decision (owner) | Notes |
|---|---|---|
| 1.12 | One box object for every screen; the web module may differ from the phone's | one-box-control |
| 1.12 | Frame approved: "this is what is needed" | https://claude.ai/artifact/9fMZjF1fQurCM1Hwea6gUG |
| 1.12 | Marking inside the card (holistic view), not a separate list | |
| 1.12 | **Phone: marking by whole word (tap a word)** | kept 2.12; phone stays word-level |
| 2.12 | :8100 is the approval bed; quick rounds, one platform | |
| 2.12 | Phases: A wide screen → B web at phone width (checked on PC) → C native | |
| 2.12 | Details fields dropped from the edit screen (PC and phone): edit inside the card | |
| 2.12 | Save/cancel in the top bar with the save/x icons; undo with a list of changes | |
| 2.12 | **Like a word processor: B, colour, size, font apply only to the selection; no selection = what is typed next** | |
| 2.12 | **PC: selection is per character, not per word**; wording says "טקסט", not "מילים" | phone unchanged |
| 2.12 | Size per selection (A−/A+ on the word bar) | round 5 |
| 2.12 | Round 5 layout (card + panel as one unit) — "Much better" | https://claude.ai/artifact/F86MXxGk5dArrxZPKpQzg3 |
| 2.12 | Fonts: 8 (נקי, קליל, עגול, פשוט, קלאסי, דוד, ספרותי, כותרת), dropdown on the word bar, per selection; "סגנון טקסט" tab removed | round 6 |
| 2.12 | Card icon on screen = the two-colour icon (as in the picker); print stays one colour | |
| 2.12 | **Round 6 approved** ("at last I'm happy, this is what I wanted") | :8100 build f1e2059c |
| 2.12 | **Frame (round 7) approved**: line (בלי/רציף/כפול/מקווקו/נקודות) × thickness 0.25/0.45/0.7/1.1/1.6 mm × colour; old cards mapped, look unchanged | frame "סבב 7" |
| 2.12 | **Phase B (web at phone width):** the card is too big and leaves little room for the controls; save/cancel as icons in the top bar; the סימון מילים / עיצוב / חזרה להצעה row to be removed or compacted for space | owner ~18:45; designer frame P163-B-phone.html in progress |
| 2.12 | **Phase B frame approved, all recommendations**: card ≤35% of the height (only the tab body scrolls); top bar x · undo ▾ · save (same save icon as PC), no bottom bar; the סימון מילים/עיצוב/חזרה להצעה row removed (tap a word; tabs always shown; חזרה להצעה + חזרה לעיצוב הרגיל at the bottom of the undo list); (1) site top bar hidden while editing at phone width; (2) שליחת התראה על העדכון = bell toggle in the top bar, off by default; (3) tap marks a word, second tap on it edits | https://claude.ai/artifact/XdAVdbzCp4Hdv1A9oisFRF · copy-B.md (copy editor) |
