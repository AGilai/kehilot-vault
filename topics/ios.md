---
topic: אייפון ו-TestFlight
group: Platform & deploy
---
# אייפון ו-TestFlight

Decisions: [[ios]] (decisions/ios)
**What:** iPhone beta through TestFlight; the iOS lane is Noam's (Apple developer account is his).
**Status:** Apple approved native TestFlight **0.1.0 (4)**, built from dev release **177** at `ef48b430`. Runtime 4 receives newer OTA releases on `beta`. See [[handoffs/2026-12-09-ios-testflight-baseline]] for the comparison baseline and release checks.
**Links:** doc `docs/IOS-TESTFLIGHT.md` · doc `docs/IOS-UPDATES.md` · doc `docs/IOS-PHOTO-PICKER.md` · doc `docs/IOS-COMPOSE-RESIZE.md`
**Related:** [[android-beta]] · [[deploys]]

## Website association · 3.12.2026

Merged [PR #25](https://github.com/AGilai/kehilot/pull/25) at `c6b80a50` adds website Password AutoFill and universal links for community pages and invite codes. The store build uses iOS runtime 4. Runtime 3 OTA delivery continues for existing TestFlight testers during the transition.

Cloud verification and review come first, followed by the deployed website association, a signed TestFlight build from the tested dev source, and checks on an iPhone. The 0.1.161 iOS OTA was published for runtime 3 and predates this draft. See [[handoffs/2026-12-03-noam-template-and-ios]] and [the TestFlight plan](https://github.com/AGilai/kehilot/blob/noam/ios-associated-domains/docs/IOS-TESTFLIGHT.md).

**0.1.162 update** — The change is on dev and iOS OTA bundles were published for runtimes 3 and 4. The new native TestFlight build has not been published. Mount the community link router on iOS and finish the association follow-ups before queuing it. [Release run](https://github.com/AGilai/kehilot/actions/runs/47071892972)

## Replacement beta preparation · 5.12.2026

[PR29](https://github.com/AGilai/kehilot/pull/29), `noam/ios-native-review-ready` at `d91e8676`, completes PR25's native router mount, AASA reserved/static/print exclusions, password-associated email username hints and both-runtime rollback follow-ups. Based on main `887e000a`, preserving current invitation/header/compose work. Cloud typecheck/full client/config/export and peer review requested; physical links/AutoFill acceptance remains pending.

The owner reports 0.1.0 (2) waiting for review and found Remove from Review. Keep that submission and tester groups intact while a replacement is prepared. EAS already uses a remote, automatically incremented Apple build number; no Xcode counter edit is needed. No native build or upload has been queued for this replacement. After cloud checks, approval, merge and tested dev release, Noam's lane queues EAS, records exact source/build UUID, then submits that exact finished build. Only after Apple processing should the owner withdraw the old beta submission and submit the replacement. No claim that restarting review accelerates Apple.

Details and remaining gates: [[handoffs/2026-12-05-ios-native-review-ready]]. Runtime 4 native entitlements and legacy-runtime 3 OTA delivery remain separate; background removal push is unchanged.

## Xcode 27 requirement · 5.12.2026

Owner explicitly requires Xcode 27+ for the replacement binary to eliminate ITMS-90725 before April 2027. PR29 head is now `5c727128`, superseding `d91e8676`: pin `macos-tahoe-26.6-xcode-27.2`, reject unset/different image in preflight and require the already-enabled SDK57 UIKit scene support. The native feature flags and runtimes are unchanged. Final head sent to the peer for cloud checks/review; native compilation, signed archive SDK/scene/launch inspection, Apple processing and physical acceptance are still pending. See [[decisions/ios]] and [[handoffs/2026-12-05-ios-native-review-ready]].

## Review receipt / test correction · 5.12.2026

Peer verified PR29 at `5c727128`: TypeScript clean,54/54 targeted checks, runtime4/3 iOS exports and actual public beta config/scene support pass. Full suite:4,782 total,4,780 pass,1 skip,1 stale CodeSignup assertion failure. Corrected that assertion in `3794544e` (current PR29 head), requiring username autocomplete/textContentType and preserving the email keyboard. Final full-suite rerun and review requested. Product source/Xcode27.2 pin unchanged. Peer plans approved merge/dev after its next integration release and will provide the exact dev-tested source/build go-ahead. No native build/upload yet; latest EAS TestFlight binary/counter remain0.1.0(2).

## Replacement beta · 6.12.2026

PR #29 is merged. The peer approved release 0.1.177 (`ef48b430`), which is on dev and published OTA for iOS runtimes 4 and 3. Expo regenerated the App Store profile after Associated Domains was enabled and built 0.1.0 (4) with Xcode 27.2 and the iOS 27.2 SDK. Signed runtime 4, launch configuration, and domain entitlement verified. See [[handoffs/2026-12-06-ios-testflight-release-177]] for the release and Apple receipts.

## Approved TestFlight baseline · 9.12.2026

The build uploaded Sunday, 6 December, is **0.1.0 (4)**. App Store Connect confirmed **Approved** and **In Beta Testing** on 9 December. Use its full source commit and runtime in [[handoffs/2026-12-09-ios-testflight-baseline]] when evaluating the next binary. Beta OTA release 190 was published for iOS runtimes 4 and 3 on 9 December. [Apple status receipt](https://github.com/AGilai/kehilot/actions/runs/48269875052) · [OTA receipt](https://github.com/AGilai/kehilot/actions/runs/48265657776)
