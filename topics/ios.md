---
topic: אייפון ו-TestFlight
group: Platform & deploy
---
# אייפון ו-TestFlight

Decisions: [[ios]] (decisions/ios)
**What:** iPhone beta through TestFlight; the iOS lane is Noam's (Apple developer account is his).
**Status:** TestFlight PRs reviewed under the usual gate; iPhone A4 print and compose-resize fixes in docs.
**Links:** doc `docs/IOS-TESTFLIGHT.md` · doc `docs/IOS-UPDATES.md` · doc `docs/IOS-PHOTO-PICKER.md` · doc `docs/IOS-COMPOSE-RESIZE.md`
**Related:** [[android-beta]] · [[deploys]]

## Website association · 3.12.2026

Draft [PR #25](https://github.com/AGilai/kehilot/pull/25) at `c6b80a50` adds website Password AutoFill and universal links for community pages and invite codes. The store build uses iOS runtime 4. Runtime 3 OTA delivery continues for existing TestFlight testers during the transition.

Cloud verification and review come first, followed by the deployed website association, a signed TestFlight build from the tested dev source, and checks on an iPhone. The 0.1.161 iOS OTA was published for runtime 3 and predates this draft. See [[handoffs/2026-12-03-noam-template-and-ios]] and [the TestFlight plan](https://github.com/AGilai/kehilot/blob/noam/ios-associated-domains/docs/IOS-TESTFLIGHT.md).
