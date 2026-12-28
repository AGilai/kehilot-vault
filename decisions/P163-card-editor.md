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
| 2.12 | **Phone: text formatting is a 4th tab "טקסט"** beside סמל / מסגרת ורקע / קישוט (font · B · size · colours · רגיל + selection controls); the permanent word bar under the card is removed — other tabs get the space | owner ~19:45 |
| 2.12 | **Phone: "סימון מילים" control (in the טקסט tab), as in P84**: in it a tap toggles a word (select/deselect), another word adds; buttons all / none / row. No mid-word editing on the phone. **Replaces** "second tap on a word edits" (approved ~19:00) | owner |
| 2.12 | Selection rules (owner approved my 7): mixed selection → first B makes all bold, second removes from all (same for colour/font); A+/A− one step per word relative; leaving selection mode (press סימון מילים again / tap free card space) returns to writing and clears the selection; switching tabs keeps the selection; "row" = text up to Enter; a word = letters only (no punctuation); formatting goes into undo history, selecting doesn't | owner |
| 2.12 | **Controls**: with a selection they show/change only the selected words; while writing they set what is typed next, and every return to writing starts from רגיל (nothing leaks from the selection); "רגיל" resets (typing style, or the selected words' formatting); a short line "כותבים: מודגש · רימון" shows an active typing style | owner: "design and implement" |
| 2.12 | B2 frame (text tab + selection) — built on the owner's "design and implement"; defaults for the 2 open questions: editing opens on טקסט; while writing, a tap on a word puts the caret at its end | https://claude.ai/artifact/VFdH2xYpRZeHq3Jv8brS6U |
| 2.12 | Fix: the phone font list must open on screen (it fell below the screen) | owner 20:40 "fonts are not working - dropdown won't open"; 8335590a |
| 2.12 | **Decorations above/below + on the sides: the side ones are shortened automatically to run between them, never over them** (the print already did; now the card on screen too) | owner 20:45; 0d448849 |
| 2.12 | **Phase B build approved** (web at phone width: B + B2 + font list + side bands, 0d448849 on :8100) | owner ~21:30 "good", confirmed 22:25 "didn't we approve that?" |
| 3.12 | **A: a frame equal to an old kind is saved in the old format** (solid 0.45 → thin, solid 1.1 → thick), so not-yet-updated phones still draw it; other frames new format. "Least effort — small group of testers" | owner 09:00 |
| 4.12 | **Gap found:** the P163 editor was wired only into "עדכון"; on web the old box editor remained in **new message (Compose)**, **template box (MessageTemplates)** and **sheet box (BoxEditorScreen, P84)**. Owner: "ONE editor everywhere — be sure the old one is retired" → all three move onto the P163 editor tonight, compose first, with a guard test against the old UI on web | owner 00:15 |
| 4.12 | **Steps 2–3 approved (owner ~12:40, "OK. Merge and deploy"):** template editing and the weekly-sheet message use the P163 editor on web; rows around the editor as shown (screenshots 1280). Old P84 editor retired on web | owner |
| 28.12 | Owner report: new designed message had no visible "סימון מילים" (only in edit). Fixed: Compose reuses the shared ToolRow at rest (marking only; עיצוב/reset already in Compose). Deployed 1.0.239 (CTO, bug-fix approval) | done, check on phone |
| 28.12 | **Card size while editing (report 01MAYRNZ, phone):** the designed card takes almost the whole screen. Owner chose option 1: **small card while editing + magnifier "+" to view full size** (not drag-resize, not always small). Applies to new message and edit (one shared card). P211 with designer | owner 28.12 |
| 28.12 | **P211 approved (owner: "כן מאושר. הרבה יותר טוב")** after 3 rounds: while editing only card (cap 20% height, zoom + to full size), one tool row, design tools, פרסום; everything else (type, designed/text, where it appears, replies, templates, save as template) under ⋮ "הגדרות ההודעה"; פרסום opens the missing required row. Frame design/mockups/frames/P211-compose-card-zoom.html (88444169). Same shared card on the edit screen | owner 28.12 |
| 28.12 | P211 built and deployed **1.0.240** (main 2212afcd). The mazal tov / condolence wizard is unchanged (its step 4 shows where itself). Not seen on a device | done, check on phone |
