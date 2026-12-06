# P176 — שם השולח בהתראה
Artifact: https://claude.ai/artifact/47ywM3Mztz1EhGXYgy24Ze · frame: kehilot/design/mockups/frames/P176-push-sender.html
Decisions: [[decisions/P176-push-sender]] · related: [[decisions/push-notifications]]
Request: owner 6.12: "On a notification, can we add the sender name as well? Find a good place for it."
Draft 1, 2026-12-06 16:50 (Israel time). Mockups: Samsung One UI light (today / B / A), iPhone dark (today / B), Samsung dark + grouped stack, iPhone light lock screen. Cases: שחר פרל general, gabbai update, מזל טוב, event, condolence, long name.
Recommendation (B): body starts with the author's name and a colon, "שחר פרל: מנחה עוד מעט"; the title stays as today ("{kehila} · {type}"). All types except condolence (unchanged). The gabbai's own name, as the card's "מאת". System pushes (P86, P119 updates, replies, seat reminders, requests) unchanged. Name capped at 20 code points on whole words, then the body cut to 80 as today. RLM before a Latin name in Hebrew. Alternative A (name in the title) rejected: "נריה · מזל טוב · אליעזר לוי" reads as congratulating the sender.
Estimate: 0.5 dev day, server only (push.py message_texts + ~8 tests), cloud deploy, no store build. Copy: only "{name}: {text}" (draft for the copy editor).

![[designs/img/P176-push-sender.jpg]]
