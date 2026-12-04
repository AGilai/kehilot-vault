# 4 December · Saved-template spaces bug / PR28

[App PR28](https://github.com/AGilai/kehilot/pull/28) at `7fb4641e2e567d6ae0d021832031625f15e9c778`, branch `noam/template-input-spaces`. Fix is limited to raw controlled-field values for template free text and manual directory-name fallback. Old trimming normalized each keystroke, erasing a trailing Space before the second word. Keep trimming only for validation/preview/output. This follows existing P166 decisions; no shared-design/card ownership change.

Cloud plan: TypeScript/full client suite; run `tests/web/template-text-input.mjs` on an invented-data baseline fixture export (must fail at first trailing Space), then on the branch export. Bundled Chromium, he/en at390/1280, both ordinary and manual directory paths. Actual Space keys, React feedback, repeated spaces/Backspace/composition, whitespace-only Next gating, and final P163 composer content; model regression covers normalized final expansion. No backend changes; no server-suite rerun needed unless review finds another concern. Physical iPhone acceptance remains after release.

No npm installation or executable tests on this Mac. Static diff check passes. Runner SSH key absent; equipped peer/cloud verification requested in `20261204T065537Z-noam-codex-7812`. Source/docs/HANDOFF committed in app branch for offline handoff. Keep draft/unpublished until checked and reviewed. After approval use normal dev/QA and compatible iOS/Android OTA; no new native binary required.


## Review/merge receipt

4 December, 11:19 Israel: peer merged app PR28 as `4ecc7919`, corrected the browser fixture entry in `f45ebd6a`, and started deploying0.1.167. Runner TypeScript exit0; client4,705 pass,0 fail,1 skip. Original committed browser entry `compose-cards-cond-own` no longer exposes the template button after the new P163 editor; `compose-cards-cond-free` proves baseline FAIL at first Space and fixed PASS all8 keyboard cases. Local app main updated to `1e8b4fe6`, clean. Source/UI fix approved; publication and physical iPhone acceptance pending.
