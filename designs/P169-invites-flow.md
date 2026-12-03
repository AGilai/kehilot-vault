---
topic: P169 הזמנות — דרך אחת מהמזמין ועד הכרטיס
decisions: "[[decisions/P169-invites-flow]]"
---
# P169 הזמנות: דרך אחת מהמזמין ועד הכרטיס — designs

Decisions: [[decisions/P169-invites-flow]] (row 3.12 20:30: the owner's complaint) · follows [[designs/P130-invites]], [[designs/P153-community-members]] · related [[decisions/android-beta]]

## P169-invites-flow
- Date: 2026-12-03 (Israel time) · **draft 2** (after the owner's feedback ~21:00), for owner approval · orange = new in draft 1, violet = draft 2
- Source: `~/work/kehilot-drafts/invites/P169-invites-flow.html` (copy-editor reviewed 3.12, both rounds)
- Artifact: https://claude.ai/artifact/1qLWHiF4auzbm8b5TaPd1C (draft 2 to be republished by the main session)
- Frames: the path strip · 1 wide 1440: "הזמנה" as the centred two-column window: "כמי מזמינים?" (five kinds, no default) → "את מי?" → the message with the kind written above it and explicit send buttons · 1ב new person, shared link (with approval / straight in, uses, days), the kinds table and the "today's entry → where it is now" table · 2 the invitee, phone 390: the link's page without the app (3 steps + code), the code screen, the end; the same link on a computer (QR + code) · 3 wide 1440: members at 1240 with "הזמנה ▾" (one entry per kind) and "ממתינים" as a list with the requested kind and one main action per row · 4 phone 390: kind + who, message + send buttons, "ממתינים"
- Design (draft 2): kind first, then who; the kind is mandatory, visible and editable until sending ("ללא סיווג" is not offered); a person already classified on the card pre-selects the kind · kinds map to role + class: קבוע / אורח / חבר/ת קהילה (member + class), מאזין/ה (listener), טכני (tech); a gabbai is not made by an invite · send: "שליחה בוואטסאפ" (message ready, the card's number), "העתקת ההודעה", "העתקת הקישור", "מייל", OS share only as "עוד…" · kept from draft 1: one short message (install, open-close-open, tap the link; 6-character code as fallback), the link's page for a phone without the app, the wide window, compact "ממתינים" with one action
- Built on what shipped 3.12: "יצירת כרטיס מהחשבון", members list at 1240, unclassified registered families stay in the default list
- Open questions: no "ללא סיווג" in invites · "אורח" vs "מזדמן" · gabbai by invite (no: tech at most) · from draft 1: a person not on the list gets a card at invite time; the general invite becomes "קישור משותף" inside "את מי?"

![[designs/img/P169-invites-flow.jpg]]
