---
topic: In-app mobile OTA updates
decisions: "[[decisions/android-beta]]"
---
# In-app mobile OTA updates

P164 brought Expo downloads and app reloads into the mobile foreground-return flow. Noam's 9 December change asks for an explicit **Update** choice in the iPhone and Android apps. Asaf confirmed the explicit prompt on 9 December. It offers a compatible release as soon as Expo reports it. It checks on launch, on coming back to the app, and periodically while in use. **Not now** dismisses that release's prompt for the current session.

The shared unsaved-changes registry delays the prompt and is checked again immediately before restart. Downloads and errors can be retried. The existing Update from Store and web visibility behavior are separate. All Expo channels, native runtimes, and tenant permissions are inherited from the installed app.

The implementation is on [Kehilot PR #35](https://github.com/AGilai/kehilot/pull/35). A compatible release containing the feature reaches existing installations through their current OTA path. After that, updates can be installed from the prompt. See [[handoffs/2026-12-09-in-app-mobile-ota]] for verification and rollout status.
