---
topic: P104 הודעה אחת, עיצוב אחד
group: Messages & cards
---
# P104 הודעה אחת, עיצוב אחד

Decisions: [[P104-one-message]] (decisions/P104-one-message)
**What:** One message with one design: the designed box plus plain text; Home shows the designed box or a plain row; sheet and message share the box.
**Status:** On dev (15:09 18.11, OTA 75); owner round 1 fixes shipped; round 2 (change Home style / sheet of a published message) was stopped mid-work on 18.11 (? current state).
**Links:** frame `design/mockups/frames/P104-one-message.html` · doc `docs/MESSAGE-TEMPLATES.md` · doc `docs/MESSAGE-ICON-AND-WEB-SCROLL.md` · doc `docs/PUBLISHED-MESSAGE-SHEET.md`
**Related:** [[P103-mazaltov-compose]] · [[P84-marking]] · [[P163-card-editor]]

## Icon position and desktop editor scrolling

Shipped in 0.1.157. Designed messages and templates offer Automatic, Above text and Beside text in the Icon tab. Desktop web compose and edit put the preview and form together in a single scroll area. The compose preview had been resizing based on the same scroll offset the resize could push back. Physical Safari acceptance is still unconfirmed. [PR #22](https://github.com/AGilai/kehilot/pull/22) · [[P144-message-templates]]
