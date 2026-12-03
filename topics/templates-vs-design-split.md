---
topic: Templates (Noam) vs design and designed cards (kehilot-main) — the split
related: [[P162-cards-in-app]], [[P165-designed-cards]], [[P163-card-editor]]
---
# Templates vs design — who owns what (owner 3.12)

Owner 3.12 (delegated the analysis to me): templates are only composing the message → go with what Noam/Codex built; Noam also touched design, which complicates things; it's fine that a template brings a design configuration with it.

## Noam (Codex) owns — message templates (P144 + follow-ups)
- The library, categories, personal/community scope, quotas, permissions.
- The wording and the fill-in details (incl. P166 roster detail / PR27), the fill flow (FillNav), save-as-template, use-template.
- Server: routes_message_templates.py, template validation.

## kehilot-main owns — design
- The box look and the one box control: BoxEdit / useBoxControl / useBoxMarks / boxState / BoxTools / pageModel (P163), word marking and formatting.
- Designed cards: packages/cards, card sets, P165 art, Message.card (P162).
- The template editor's design part moves onto the shared box control (P163 phase 2) — ours. Noam doesn't build design UI; when a template needs a design change he asks us.

## The meeting point — a template may carry a design configuration
- Today: a designed template stores a snapshot of the box style (as now; kept valid when old looks retire).
- When cards land (P162 T7): a template may store a **card configuration** {set, rev, variant, orientation} + its lines (never the art); validated by the one card loader; "save as template" from a card message stores it; using the template restores the card. A template is either text, box or card — never two (explicit switch).
- Supersedes the 3.12 morning proposal "templates never store cards / hide save-as-template".
