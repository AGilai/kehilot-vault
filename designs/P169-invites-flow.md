---
topic: P169 הזמנות — דרך אחת מהמזמין ועד הכרטיס
decisions: "[[decisions/P169-invites-flow]]"
---
# P169 הזמנות: דרך אחת מהמזמין ועד הכרטיס — designs

Decisions: [[decisions/P169-invites-flow]] (row 3.12 20:30: the owner's complaint) · follows [[designs/P130-invites]], [[designs/P153-community-members]] · related [[decisions/android-beta]]

## P169-invites-flow
- Date: 2026-12-03 (Israel time) · draft 1, for owner approval
- Source: `~/work/kehilot-drafts/invites/P169-invites-flow.html` (copy-editor reviewed 3.12)
- Artifact: https://claude.ai/artifact/1qLWHiF4auzbm8b5TaPd1C
- Frames: the path strip · 1 wide 1440: "הזמנה" as the centred two-column window (who → the message and send) · 1ב the other two states (new person, group link) + the who→type table · 2 the invitee, phone 390: the link's page without the app (3 steps + code), the code screen, the end; the same link on a computer (QR + code) · 3 wide 1440: "ממתינים" as a compact list, one main action per row · 4 phone 390: who, message, "ממתינים"
- Design: who first, the app picks the type (on the list → personal link; not on the list → the gabbai types a name, a card is made, personal link; an account without a card → no invite, "יצירת כרטיס מהחשבון" / connect; many people → "קישור משותף", joiners fill the family and wait for approval) · one short message for every invite: install, open-close-open, tap the link; the 6-letter code as fallback · the link's page detects a phone without the app and shows the same three steps; a computer sends to the phone · one name for the code entry ("קיבלתי הזמנה") · "ממתינים": who, how they came, one main action (approve + connect / approve + make a card / make a card from the account), at the admin lists' width
- Not part of this frame: "יצירת כרטיס מהחשבון" itself (branch fix/orphan-new-family, in build)
- Open questions: a person not on the list gets a card at invite time · the general link becomes "קישור משותף" and moves down, its joiner fills the family · one short message, the Play-beta notes move to the link's page · one entry: mail is a send button, not a type

![[designs/img/P169-invites-flow.jpg]]
