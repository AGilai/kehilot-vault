---
topic: ארכיטקטורה ועקרונות
related: [[deploys]]
---
# ארכיטקטורה ועקרונות — decisions
Design: [[designs/architecture]]

| Date | Decision (owner) | Notes |
|---|---|---|
| 26.10 | Each community is a tenant; one login in several; roles listener / member / gabbai | listener later dropped 2.11 |
| 26.10 | AWS: Lambda + API Gateway + Cognito + DynamoDB single table; Aurora rejected | stay on DynamoDB (28.10) |
| 26.10 | Hebrew + English first, language in Settings, RTL/LTR flips | spec §3b |
| 28.10 | Dates: never Gregorian alone; Hebrew date first, then Gregorian in brackets | every screen, sheet, push |
| 28.10 | 4th role "טכני" = every gabbai permission ("a tech is superman") |  |
| 28.10 | "Me" is read-only; all editing happens in the family tree |  |
| 28.10 | Private replies: any member message can be answered privately; management messages get none | §22 |
| 29.10 | Features as separate modules (client + mini backend) | owner wish |
| 3.11 | Modelling: gabbai layer and membership belong to the community, family facts to the family | CTO rule |
