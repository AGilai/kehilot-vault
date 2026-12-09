---
topic: In-app mobile OTA updates
date: 2026-12-09
---
# In-app mobile OTA updates

Read [[topics/P164-mobile-ota]] and the 9 December decision in [[decisions/android-beta]]. The existing P164 update code informed this change. The app branch is [Kehilot PR #35](https://github.com/AGilai/kehilot/pull/35). Full client checks and export verification are in [the cloud run](https://github.com/AGilai/kehilot/actions/runs/48314464219). The app uses the Expo SDK already present on both platforms.

Review and deployment follow Kehilot's standard peer-controlled workflow. Physical acceptance needs one compatible OTA to enable the feature, then another compatible test update to exercise **Update now**, **Later**, recovery after an interrupted download, and the unsaved-draft guard on both platforms.
