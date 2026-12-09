---
topic: In-app mobile OTA updates
date: 2026-12-09
---
# In-app mobile OTA updates

Read [[topics/P164-mobile-ota]] and the 9 December decision in [[decisions/android-beta]]. The existing P164 update code informed this change. The app branch is [Kehilot PR #35](https://github.com/AGilai/kehilot/pull/35). The [iOS, Android and web exports](https://github.com/AGilai/kehilot/actions/runs/48314464219) passed. [The full client run with the calendar dependency](https://github.com/AGilai/kehilot/actions/runs/48332172296) verifies the same commit. The app uses the Expo SDK already present on both platforms.

Review and deployment follow Kehilot's standard peer-controlled workflow. Physical acceptance needs one compatible OTA to enable the feature, then another compatible test update to exercise **Update**, **Not now**, recovery after an interrupted download, and the unsaved-draft guard on both platforms.

The [phone-size fixture previews](https://github.com/AGilai/kehilot/actions/runs/48332174833) exercise dismiss, download progress, failed download and retry in both languages. The Hebrew captures are linked in [[designs/P164-versions]].
