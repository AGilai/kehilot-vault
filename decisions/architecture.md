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
| 7.12 | **Owner: a family card belongs to its account and is SHARED by all its communities. One card, no copies, no conflicts.** CTO finding the same day: each community stores its own copy of the family, and the copies share no person ids (the owner's family: 22 / 21 / 5 figures, 0 shared ids). Only the names of figures with an account are synced (6.12 to 7.12). Decision: design ONE shared card (stored once; communities point to it; the community layer separate), with an architect and a QA plan. Review with the owner 8.12, before any code. | owner |
| 7.12 | Shared-card design ready for the owner review 8.12: topics/shared-family-card.md (architect, revised after QA §8), topics/shared-family-card-qa.md (174 tests planned), review page https://claude.ai/artifact/EHCQum8e88ains8YvQaWA7. Open: Q1–Q6. ≈30–39 dev-days. | CTO |
| 9.12 | **Owner chose "linked copies" over one stored card.** Each community keeps its own family copy; a key-value link map ties copies and persons together; a save copies the personal fields (and structure: add/remove person) to the linked copies; community fields never copy; nightly reconcile. Reason: only 5 accounts of 31 have a family in 2+ communities (dev count 9.12). Est. ~10–14 days. Architect redoes the design on this basis, QA updates the plan; owner reviews before code. | owner ~09:45 |
