---
topic: P144 תבניות הודעה
group: Messages & cards
---
# P144 תבניות הודעה

Reusable personal and community message templates. A template can be text or a designed box, and can have named details to fill each time. See [[P104-one-message]], [[P84-marking]] and [[P162-cards-in-app]] for the relationship to messages, shared box controls and designed cards.

- **Live since 0.1.157** — Managers can mark a word or a whole fill-in detail in designed templates and apply bold or a color. The value entered later inherits that formatting. [PR #21](https://github.com/AGilai/kehilot/pull/21)
- **Live since 0.1.158** — The template Icon tab uses the shared icon list. The separate crash-fix PR was closed after the fix shipped from main at `6fc9226d`. [PR #23](https://github.com/AGilai/kehilot/pull/23)
- **Live since 0.1.159** — Authors can choose a category when creating or editing a template. Reclassification keeps the template ID and wording. [PR #24](https://github.com/AGilai/kehilot/pull/24)
- **Live since 0.1.162** — Categories and formatting follow-up, merged as `421979d7`: reuse the shared marking hook and controls, make Back or Close exit marking while keeping the draft, and report radio and checkbox state on web. A member can save an authorized design as a private template in a different category while keeping the protected style and size. A manager's untouched default design follows the new category. Customized looks are kept. The peer verified TypeScript, client, API and both template browser fixtures. [PR #26](https://github.com/AGilai/kehilot/pull/26)

Implementation and verification plans: `docs/MESSAGE-TEMPLATES.md`, `docs/TEMPLATE-WORD-FORMATTING.md` and `docs/TEMPLATE-CATEGORY.md` in the app repo. See [[handoffs/2026-12-03-noam-template-and-ios]] for review and release status.

## Roster details · 3.12.2026

Requested: a fill-in detail from the community directory for an eligible א or קבוע family, with one person, a couple or the household name. Use the stored title, and let a designed template's markup apply to the whole name or just the surname. Selection supplies message wording without changing recipients. The peer passed the first client, API and browser checks. The draft awaits alignment with the P166 frame and review fixes for missing surnames and older clients. See [[handoffs/2026-12-03-template-roster-field]]. [PR #27](https://github.com/AGilai/kehilot/pull/27)
