---
topic: P191 הודעה עם פרסום שיעור
related: [[P159-shiur-in-schedule]]
---
# P191 הודעה עם פרסום שיעור — decisions

| Date | Decision (owner) | Notes |
|---|---|---|
| 14.12 | When a definer saves a shiur (new, one-week change, cancel, one-off) they can also publish a message about it to the board; the message is linked to the shiur (its עלון, as P189). A checkbox "also publish a message" turns the save into a 2-step wizard (shiur → message, text or designed). Owner stressed PC (larger screen). Sent to the designer. | owner |
| 14.12 | **Frame approved with answers:** 1 a published message replaces the personal "מה משתנה" notice (no double push); 2 checkbox unticked by default every time; 3 press: message with a file → the file, message without a file → the message, no linked message → the info sheet as today; 4 one server request, all or nothing; 5 a one-week change keeps an existing file brochure (the message goes to the board but doesn't replace it). | owner ~17:00 |
| 14.12 | Built and merged (c2ee50fa, CI #271 green; runner npm 5125/0, server 5241 OK). Also: P189 week-change and עלון sheets are web dialogs on PC. Goes out with the late-night deploy. | CTO |
| 14.12 | Deployed in 0.1.202 (20:14); QA E2E in קהילת בדיקות passed (one request, notified 0, checkbox unticked on reopen). Side effect to confirm with owner: a one-week change message replaces a text-only link, so after that week the shiur still opens the old change message. | CTO |
| 14.12 | **Rule 5 replaced (owner ~20:45):** a one-off shiur has its own brochure (as built). A one-week change never touches the shiur's brochure: a message published with the change belongs to that change only (stored on the change); while that changed occurrence is the next one, pressing the shiur opens the change's message; after its date the shiur goes back to its main configuration (its own brochure, or the info sheet). | owner |
| 14.12 | Change-message rule built and merged (f11059a9), CI green; ships with the next deploy. | CTO |
