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

**Merged**, awaiting dev release. [PR #27](https://github.com/AGilai/kehilot/pull/27) merged as `c64ae01d`; final checked client source `d2b436b5`. Peer approved every product review point: 4,699 client tests with zero failures; all 4,843 server tests pass. No deployment/OTA or physical acceptance is claimed yet.

Implements the approved [[decisions/P166-roster-detail]] direction and all review fixes: directory-backed person/couple/family wording, explicit announcement-family checkbox, safe manual fallback, inherited/actual household surnames, household children grouping and partner handling. Target fields preserve normal main eligibility and the old-app family picker; extra people come only from the eligible directory roster. Legacy surname fields retain their bare defaults through editing/save-as. Shared design/card ownership remains unchanged. See [[handoffs/2026-12-03-template-roster-field]] for exact receipts and rollout limits.
