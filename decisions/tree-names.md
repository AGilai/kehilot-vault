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
| 6.12 | **Rule (owner): every person has only TWO name fields: the everyday name (השם ביום־יום) and the name for aliyah (השם העברי), plus the family surname. Every other place that shows or stores a person's name must take it from these. A name anywhere that is not overridden by them, from any flow (account sign-up, invite, join request, membership, message author, push, lists, prints), is a bug.** | owner ~21:15 |
| 6.12 | **Following the owner's two-name rule, the earlier ruling that "an account's app first name wins over the figure" is reversed.** For anyone with a tree figure, every server and client view takes the name from the figure (everyday name, else the Hebrew name; surname = the figure's, else the family's). The account profile name is only a seed for a new figure and the fallback for an account that has no figure (listeners, pending requests). Old message authors are overlaid with the current name while the author is still a member. The content of messages (mazal tov names) and aliyot records stay as history. `gabbai.aliyahName` is used only when the figure has no Hebrew name. Audit: 6.12 evening (profile override in core/families, family name from profile lastName, membership snapshot, aliyahName fallback, client appFirst). | CTO, delegated 6.12, executing the owner rule |
| 6.12 | Shipped in dev 0.1.184 (a23b8cc8): names from the tree on the server, the son line "כן · דור ב׳", the read-only card bar mitzvah. Backfill run: Gilai 4, נריה טסט 4, live נריה 0. Still open: P177 (the app's own name editor, greeting, avatar). The frame is ready and copy-edited, waiting for the owner to look at it. | CTO |
