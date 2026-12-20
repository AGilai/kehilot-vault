---
topic: P102 עובד בלי אינטרנט
related: [[P99-update-required]]
---
# P102 עובד בלי אינטרנט — decisions
Design: [[designs/P102-offline]]

| Date | Decision (owner) | Notes |
|---|---|---|
| 18.11 | Retry label "נסו שוב" on offline screens only; sign-out wipes cached data except a signed-out follower's follow list | CTO |
| 18.11 | No local drafts in v1; 14 days count from the last connection |  |
| 20.12 | **Brochures offline (owner):** shown from the phone first, refreshed in the background; this week's brochures (community + chosen shiurim) downloaded ahead of time on open; cleanup of past weeks / deleted messages, ~50 MB budget (LRU, never this week's); wiped on sign-out. Native only; no UI change. | owner |
| 20.12 | Brochure offline cache shipped in 0.1.221 (e1bdc93a); owner checked on his phone in flight mode — works. | owner |
