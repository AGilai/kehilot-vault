---
topic: אייפון ו-TestFlight
related: [[android-beta]], [[deploys]]
---
# אייפון ו-TestFlight — decisions
Design: [[designs/ios]]

| Date | Decision (owner) | Notes |
|---|---|---|
| 24.11 evening | Noam's Codex may prepare TestFlight (branch noam/ios-testflight, beta channel); Noam enters Apple credentials himself; CTO reviews the PR |  |
| 5.12 | "We need to make sure that Expo compiles using xCode 27 or later." Remove ITMS-90725 now, before the April 2027 deadline. | [PR29](https://github.com/AGilai/kehilot/pull/29): pin stable Xcode 27.2, retain existing scene support and verify actual signed SDK before upload. |
