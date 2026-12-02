---
topic: P163 card editor — how it behaves (the rules)
related: [[decisions/P163-card-editor]], [[topics/P163-card-editor]], [[designs/P163-card-editor]]
---
# עורך הכרטיס — הכללים (P163)

How the card editor behaves, on the PC and on the phone, as the owner decided (1.12–2.12). Each rule is one line; the decisions note has the dates and his words. When a rule changes, change it here in the same step as the new decisions row. Back to [[index]].

## Everywhere (PC and phone)
- One box control for every screen that edits a designed box; the web module may look different from the phone's, the logic is shared.
- You edit inside the card itself (a holistic view). There are no separate detail fields.
- The top bar: ✕ cancel · title · undo with ▾ (the list of changes) · save (the save icon). There is no save/cancel bar at the bottom.
- The undo list shows every formatting change. At its bottom are two actions:
  - **חזרה לעיצוב הרגיל** — "הטקסט שכתבתם נשאר"
  - **חזרה להצעה** — "גם הטקסט חוזר להצעה"
- Works like a word processor: font, B, colour and size apply only to the marked text. With nothing marked, they set what you type next.
- Fonts (8): נקי · קליל · עגול · פשוט | קלאסי · דוד · ספרותי | כותרת. Pick from the list; each name is shown in its own face.
- Colours (6): שחור · תכלת · רימון · זהב · זית · אפור.
- Size: A− / A+ in steps. "אוטומטי" means the card fits the text.
- The card's icon on screen is the two-colour icon (as in the picker). The print stays one colour.
- **Frame:** line × thickness × colour.
  - Line: בלי / רציף / כפול / מקווקו / נקודות.
  - Thickness: 0.25 / 0.45 / 0.7 / 1.1 / 1.6 mm.
  - Old cards are mapped and look unchanged.
- **Decorations** are per side (above, below, right, left, both sides) or the corners. When there are decorations above/below AND on the sides, the side ones are shortened automatically to run between them, never over them. This holds on screen and in print.
- Notify on update (שליחת התראה על העדכון) is a bell in the top bar, off by default. A short message says what will happen on save.

## PC (wide screen)
- The card and the panel are one unit (round 5 layout).
- You mark text per character (drag with the mouse), not per word. The wording says "טקסט", never "מילים".
- Above the card, the word bar: fonts · B · 6 colours · A−/size/A+ · רגיל.
- Panel tabs: סמל · מסגרת ורקע · קישוט.
- Clicking in the panel keeps the marked text marked.

## Phone width (web now, native in phase C)
- The site's top bar is hidden while editing.
- The card takes at most 35% of the height, scaled to fit. It never scrolls away; only the tab body scrolls.
- Four tabs: **טקסט** · סמל · מסגרת ורקע · קישוט. Editing opens on טקסט.
  - Nothing sits permanently under the card.
  - The other tabs get the whole space.
  - Every tab fits at 390×844 without scrolling. The only exception is a long decoration list.
- **The טקסט tab:**
  - the סימון מילים button with the "כותבים: …" line;
  - a hint line;
  - font · B · A−/size/A+ · רגיל;
  - the six colours.
- The font list opens on screen, down or up wherever there is room, and scrolls if neither side is enough.

### Writing (the normal state)
- Tap the card and type.
- A tap on a word puts the cursor at the end of that word. There is no cursor inside a word on the phone.
- The controls set the style of what you type next:
  - B / colour / font are switches (press = on, press again = off);
  - "כותבים: מודגש · רימון" shows an active style. With רגיל the line says "כותבים: רגיל";
  - רגיל resets the typing style.
- Every return to writing starts from רגיל. Nothing carries over from a selection.

### סימון מילים (marking words)
- Press סימון מילים to enter: the card gets an outline, and every word gets a dotted underline.
- **Marking:**
  - a tap on a word marks it; another tap unmarks it; a tap on another word adds it;
  - buttons: הכול · אף מילה · כל השורה ("row" = the text up to Enter, not a line on screen);
  - a word = its letters only, no punctuation.
- **The controls show and change only the marked words:**
  - with a mixed selection, the first B makes all of them bold and the second removes it from all; colour and font work the same way;
  - B shows half-filled when the selection is mixed; colours in use get a dashed ring; size shows "כמה גדלים";
  - A+ / A− moves each word one step from its own size;
  - רגיל removes the formatting from the marked words.
- **Leaving the mode:** press סימון מילים again, or tap free space in the card. This goes back to writing (from רגיל) and clears the marking.
- **Switching tabs** keeps the marking: it stays visible on the card, and the טקסט tab shows the count.
- **Undo:** formatting changes go into the undo list; marking and unmarking don't.

## Wording
- Copy is reviewed by the copy editor: `~/work/kehilot-drafts/p163-card-editor/copy-B.md`.
- The same action has one name everywhere: "חזרה להצעה".

## Still open (not decided yet)
- Phase C (native): the same rules on the phone app. Device questions: the keyboard on the first tap, and the fonts' file size.
