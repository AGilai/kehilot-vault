---
topic: Tree names (Hebrew name vs everyday name)
related: [[P107-tree-life-status]]
---
# Tree names — decisions
Spec: docs/UX-DESIGN.md §17.16 "Two names" (owner, binding): formal texts (מי שברך, aliyah) use the Hebrew name only, never the everyday name.

| Date | Decision | Notes |
|---|---|---|
| 4.12 | **When a person is saved with only an everyday name (השם ביום־יום) and no Hebrew name, the card asks on the spot "זה גם השם העברי?" — one tap copies it into the Hebrew name.** No silent copy. (Reports 01M904WC / 01M904WW: "חסר שם פרטי / חסר שם האב" while the names were typed as everyday names.) | owner ~11:50, approving CTO recommendation |
| 4.12 | "דור ב'" stays an aliyot grouping for males only (a girl gets no chip) — by design, explained to owner | CTO explanation, no change |
| 6.12 | **A member's name in the community follows their tree figure: the everyday name (else the Hebrew name) plus the surname.** Saving the tree updates it, and a one-time backfill fixes existing members. It feeds message authors, the push sender name (P176) and the members lists. Messages already sent keep the name they were sent with. (Report 01M96A7Q: "עדי רות" kept showing after the everyday name became "עדי".) | CTO, delegated 6.12 (bug) |
