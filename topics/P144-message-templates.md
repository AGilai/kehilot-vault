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

The approved [[decisions/P166-roster-detail]] direction is implemented on `noam/template-roster-field` at `a0530dca`, including the three peer review fixes (missing surnames, unsafe old-client editing and actual family surnames). Author picks typing/directory; directory mode fills one person, a recorded couple or family wording. The explicit announcement-family checkbox unifies legacy celebration family details; other fields do not change recipients. Household children are grouped separately; no partner leaves couple disabled; typed fallback stays unlinked. Shared design/card ownership is unchanged.

Current main `f486cdb4` is merged. Critical manual-fallback stale recipient fix and all initial review mediums are included; checked targets stay legacy-compatible `kind: family`, preserve main target eligibility and load directory people only where eligible. The initial client suite passed; two server test setup failures were corrected. Final cloud TypeScript/client/server/browser checks and peer code/design/copy re-review requested; not merged or deployed yet. See [[handoffs/2026-12-03-template-roster-field]]. [PR #27](https://github.com/AGilai/kehilot/pull/27)

Final client follow-up `a0530dca` preserves unflagged legacy family fields’ bare-surname defaults and metadata through editing/save-as, avoiding duplicate family wording. New explicit targets retain the approved full-family label. Server source/tests remain `cc625e79`; final client/server/browser verification and peer merge result are still pending.
