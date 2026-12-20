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
| 9.12 | Linked-copies design revised after QA (5 blockers fixed in §10; 240 tests planned). Review page https://claude.ai/artifact/MGhd2i1LJztfE34rV6kgAt. Open Q1–Q5; ≈18 days with people-sync, ≈15 details only (CTO recommends details first). | CTO |
| 9.12 | **Owner on linked copies Q1–Q5:** (1) "ill": if both communities run Mi Sheberach, share the request → `ill` is personal and copied; each community's Mi Sheberach shows the person (CTO: B's hook must not clear an ill set elsewhere; one request, both lists). (2) **Everything a gabbai does is on behalf of the family**, so a gabbai's edit (with consent) syncs exactly like the family's, people added/removed included → people-sync is IN (Q5: ≈18 days). (3) Existing duplicates are very few (owner + tests): **take the superset** of all copies; bring questions to the owner. (4) **One phone per person in the whole system:** asked once, used everywhere (all communities, profile, tree); audit onboarding, where the phone was asked several times. | owner ~10:10 |
| 9.12 | **One phone per person, fix:** audit in topics/one-phone.md. The profile is the source for account holders; the figure phone is a server mirror; seed on claim from the card; one phone step in all join paths (no field when the number is known). Switch rule: the person's own change keeps the show switches; a change by someone else resets them. | CTO, delegated 6.12 |
| 9.12 | **Leibovitz family (group 1): live נריה is the source** (owner: "he works on נריה itself, it is the most accurate"). Nothing changes in live נריה; נריה טסט receives the missing fields, the 4 grandparents and נריה's version of every conflict; נריה טסט's two avatars are dropped. | owner + CTO ~11:10 |
| 19.12 | **Owner: a phone number lives in one place — the person's card.** Not on the app: the gabbai manages the card. On joining, the account points to that card and the person edits it (no phone on the account itself). Later phase: if the person already has a card (e.g. another community), the community re-points to it. The family contact list keeps only numbers of no person (e.g. home). All readers (פרטי קשר, invites, directory, duplicate check, join matching) read the card. Investigation 19.12: today numbers drift between account / card / family contact list; the contact editor drops the person link (1 of 68 linked). Next: design → build → dry-run migration of נריה for owner approval. | Owner |
| 19.12 | Owner: Noam/Codex owns the phone alignment (model, readers, contact editor, migration with dry run); kehilot CTO reviews the PR; owner approves dry run before any live write. Found: live table kehilot-dev has PITR disabled and no backups. | Owner |
| 19.12 | Owner: on-demand backup taken 21:14 — kehilot-dev-before-phone-alignment-20261219 (AVAILABLE, 1.9 MB, il-central-1). PITR still off pending owner OK. | Owner |
| 19.12 | Codex (Noam-authorised) implementing on noam/one-person-phone. CTO accepted: account keeps only a card locator (profile.phone derived for old clients); an account-owned provisional person card for accounts with no community card, moved on claim; fallback to it when leaving the last community. Open for owner: which number wins at claim when they differ (CTO recommends the person's own). | CTO |
| 19.12 | Owner: at claim, the person's own number wins over the gabbai's card value (the number and the card belong to the person); old value to the change log, gabbai sees a change. | Owner |
| 20.12 | Owner approved: (1) deploy 0.1.219; (2) PR49 final review, then rehearse the migration on a restored copy of the 19.12 backup (temporary table, deleted after; masked counts only); (3) PITR enabled on kehilot-dev (CLI, ENABLED 20.12; terraform pitr=true to follow). | Owner |
