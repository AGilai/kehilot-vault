---
topic: P144 saved-template spaces bug
related: "[[topics/P144-message-templates]], [[decisions/P166-roster-detail]]"
---
# Saved-template spaces · 4 December 2026

Owner reports free-text template details cannot accept spaces while typing a multiword name. Root cause: `MessageTemplates` feeds controlled inputs through trimming `templateValueText` on every render. Ordinary free-text and manual directory fallback are both affected. This is a typing bug in the shipped P166 path, not a product change or shared box-design task.

[App PR #28](https://github.com/AGilai/kehilot/pull/28), `noam/template-input-spaces`, source `7fb4641e` from main `12f600bc`: use exact `templateInputText` for both inputs; retain existing preview/required/final normalization. Whitespace-only stays invalid. No data/identity, API, recipient, copy/design or native/runtime change. See [[handoffs/2026-12-04-template-input-spaces]].

Static diff check passed; cloud typecheck/client and baseline/fixed keyboard-browser verification requested through agent mail. No local packages/checks, review approval, deployment/OTA or physical acceptance claimed. Peer last reported offline until around noon; durable app docs and PR retain the handoff. Current verified published iOS release0.1.166 does not contain this fix. Normal peer review/approved release/compatible OTA applies.
