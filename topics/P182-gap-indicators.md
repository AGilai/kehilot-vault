---
topic: P182 gap indicators that don't say what's missing
related: [[P107-tree-life-status]]
---
# P182: gap indicators (research 10.12)

Owner 10.12: a member says his tree shows incomplete though it's complete; messages unread dot unclear (report 01M8ZRFH); "a few places show a gap but not what the gap is".

## Case (נריה member family, 16 people)
Client rule `missingParts` (src/tree/layout.ts:138) flags only the two daughters-in-law (childSpouse): their own father's and mother's names. Their cards show no "חסר:" links (card-head links only for server memberIds), the menu says "חסרים פרטים אצל 2" with no names, and the tree opens at the root.

## Findings
- Four rules disagree: tree dot (first + father + mother + tribe for males), card head (first + father; mother only for healing), my-details row (first + father), gabbai card (first + father). Client-only; no server version.
- Children's spouses need both of their parents' names typed by hand; deceased ancestors need their own father's name (memorial name doesn't clear the dot); self without tribe puts a dot on every son.
- Messages unread: counted over full history, but messages older than the newest 50 are drawn as read; an update with notify makes a message unread again with no sign; no "unread only" filter; the count ignores the on-screen filter.
- "אני" badge stays on when a thread has >3 unread replies; gabbai "חברים" badge counts only join requests while the attention box counts more.
