# Replacement iOS beta / PR25 follow-ups — 5 December 2026

Source: [PR29](https://github.com/AGilai/kehilot/pull/29), branch `noam/ios-native-review-ready`, executable head `5c727128` (supersedes `d91e8676`), main base `887e000a`.

- Actually mount SmartLinkRouter on iOS within FollowProvider; keep the browser band web-only. Render the real composition with platform/provider stubs and exercise cold/foreground links, delayed initial URL, cleanup and errors.
- AASA excludes shared reserved names (case insensitive), static routes and print query parameters. Apple treats missing query dictionary keys as empty, so a dictionary print wildcard would block normal links; use bounded whole-query patterns, including bare/empty/repeated print keys. See Apple's WWDC19 Universal Links talk. Ordinary community and invitation links stay positive.
- Register, CodeSignup and ForgotPassword email fields use username semantics like SignIn. No Hebrew copy, account/tenant/schema/backend/dependency/native-module changes.
- Document both runtime-4 and runtime-3 rollback plus native/physical acceptance gates.

Verification so far: diff whitespace and static JSON/application-identifier checks pass. No packages installed or Node checks run on the Mac. Peer confirms no overlapping iOS build work and is available for cloud verification/review; request sent through encrypted mailbox with exact head. Requested cloud typecheck, full client tests, resolved iOS runtime4/associated domains and legacy3 config, and iOS export. These checks and physical iPhone acceptance are pending; do not treat this handoff as a passing receipt.

Release sequence: cloud checks/review -> approved merge and tested dev source -> EAS native build with remote counter -> inspect exact signed archive/source/runtime -> exact-build upload -> Apple processing -> owner replaces pending external beta review. Existing 0.1.0 build2 review/groups remain intact. No EAS build queued, Apple review withdrawal, expiration, tester group modification or new upload claimed here. Marketing version remains 0.1.0 for this beta replacement; public store 1.0 is a separate release decision.

Noam owns the iOS lane and credentials; peer owns integration/dev deployment. No duplicate build. Preserve main's current shared invite/header/compose changes and the compatible runtime3 OTA group throughout runtime4 migration.

## Owner follow-up: Xcode 27+

TestFlight now pins stable Expo image `macos-tahoe-26.6-xcode-27.2` (Xcode27.2 / iOS27.2 SDK). Auto SDK57 still selects Xcode26.6, so the preflight refuses missing/different/moving images. The resolved app guard requires the existing `expo-build-properties` UIKit scene support for iOS27 launch; no dependency/native-feature/runtime change. New negative checks cover older/auto/latest/sdk57 images and missing/disabled scene config. README and release docs require generated scene/launch verification and actual signed archive `DTXcode`, `DTXcodeBuild`, `DTSDKName`, `DTPlatformVersion` receipts before submission.

Static EAS JSON/whitespace checks passed. Cloud Node tests/config/prebuild/export, signed native build, iPhone launch and Apple processing without90725 are pending. Peer acknowledged the old-head hold and is awaiting the updated head; `5c727128` has been sent. Earlier vault PR3 is merged. Do not claim a warning-free uploaded binary or change pending review/groups yet.
