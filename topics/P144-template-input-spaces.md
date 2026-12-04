---
topic: P144 saved-template spaces bug
related: "[[topics/P144-message-templates]], [[decisions/P166-roster-detail]]"
---
# Saved-template spaces · 4 December 2026

Owner reports free-text template details cannot accept spaces while typing a multiword name. Root cause: `MessageTemplates` feeds controlled inputs through trimming `templateValueText` on every render. Ordinary free-text and manual directory fallback are both affected. This is a typing bug in the shipped P166 path, not a product change or shared box-design task.

[App PR #28](https://github.com/AGilai/kehilot/pull/28), `noam/template-input-spaces`, source `7fb4641e` from main `12f600bc`: use exact `templateInputText` for both inputs; retain existing preview/required/final normalization. Whitespace-only stays invalid. No data/identity, API, recipient, copy/design or native/runtime change. See [[handoffs/2026-12-04-template-input-spaces]].

**Merged** as `4ecc7919`; browser entry correction `f45ebd6a` is also on main. Peer review receipt `20261204T091903Z-kehilot-claude-7061`: TypeScript exit0; 4,705 client passes, zero failures, one skip. The original browser entry no longer had a template button after P163; switching the fixture to `compose-cards-cond-free` reproduced failure on main at the first Space and passed all8 fixed cases (he/en ×390/1280 ×ordinary/manual). The correction is committed.

Dev0.1.167 is deploying; iOS OTA is not yet confirmed. Current verified published iOS166 does not contain the fix. No local packages/executable checks or physical acceptance claimed. Normal approved release/compatible OTA applies.
