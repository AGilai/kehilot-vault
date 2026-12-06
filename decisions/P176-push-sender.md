---
topic: P176 שם השולח בהתראה
related: [[push-notifications]]
---
# P176 שם השולח בהתראה — decisions
Design: [[designs/P176-push-sender]]

| Date | Decision | Who |
|---|---|---|
| 6.12 | **Request (owner):** add the sender's name to a message notification; find a good place; a short, small design | owner |
| 6.12 | Frame P176 draft 1 sent: recommend B, "{name}: {text}" in the body, title unchanged; all message types but condolence; gabbai's own name; name ≤20 code points on whole words, body cut to 80; system pushes unchanged. Alternative A (name in title) shown and not recommended. Est. 0.5 day, server only. https://claude.ai/artifact/47ywM3Mztz1EhGXYgy24Ze | designer |
| 6.12 | **Option B adopted (CTO, delegated 6.12; owner may veto before tonight's deploy):** body `{name}: {text}` for every sent message incl. the gabbai's and typed ones; title unchanged; no name on condolences and system pushes; name capped at 20 code points at a word boundary; RLM before a Latin name | CTO, delegated 6.12 |
| 6.12 | **Shipped as 0.1.182 (2eed09cf), QA 26/26; push look not checked on a device** | CTO |
