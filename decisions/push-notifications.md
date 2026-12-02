---
topic: התראות ופעמון
related: [[P86-updates]]
---
# התראות ופעמון — decisions
Design: [[designs/push-notifications]]

| Date | Decision (owner) | Notes |
|---|---|---|
| 26.10 | Muting affects notifications only; members pick channels/types; "broadcasts from management only"; push via Expo from an SQS-triggered Lambda | agreed in brainstorming |
| 18.11 ~21:25 | A new-message push shows the message itself (title = community/type, body = title or first line cut to 80); replies, updates and family pushes unchanged |  |
| 29.11 | Web: poll once a minute while the site is open, browser notification + tab counter; no Web Push, no new service | for the next day |
