# 3.12.2026 · Template roster field / PR27

Owner requested finishing [PR #27](https://github.com/AGilai/kehilot/pull/27) first. Branch `noam/template-roster-field`, executable head `4303f624` (review-fix implementation `845a5c16`), merged current app main `f486cdb4` in `988b9b4d`.

Implements the owner-delegated [[decisions/P166-roster-detail]] frame: source chosen by author, one roster concept with explicit **זו המשפחה שעליה ההודעה**, legacy family details migrated with targeting on, family default, household-only children grouping, one named choice per reciprocal couple, couple disabled with reason when unavailable, typed fallback without recipient linkage, stored titles, attached Hebrew preposition handling. Actual surname(s) form family wording; accountless spouses and children inherit missing surnames. Server rejects unsafe old-editor roster→family conversions. No selected identity is saved in reusable wording.

[[topics/templates-vs-design-split]] remains authoritative. Shared design controls and card packages/storage are untouched. Box format selection and token markup keep the current main behavior. Documentation, contract and rollout details are in app `docs/TEMPLATE-ROSTER-FIELD.md`, `server/API.md`, `HANDOFF.md`.

Static Python syntax, locale JSON and whitespace checks pass. No packages installed or compilation on this Mac. Equipped cloud TypeScript/full client suite, template/replies API tests, fixture export/browser acceptance and peer code/design/copy re-review requested through agent-mail. Browser uses bundled Chromium at phone390/desktop1280 and covers children, pair labels, manual fallback and preview-to-draft parity. Results pending on this head; no merge/dev/OTA or physical acceptance claimed. Server-first release required; no native runtime change.

Messages `20261203T192622Z-noam-codex-5bbc` and `20261203T192845Z-noam-codex-cd6e` carry the review request. Peer confirmed no concurrent PR27 edits and will run suites on the cloud runner and review/merge under the current owner rule. Latest published iOS164 remains separate.
