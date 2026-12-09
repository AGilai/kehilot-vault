---
topic: בטא באנדרואיד
related: [[deploys]], [[ios]]
---
# בטא באנדרואיד — decisions
Design: [[designs/android-beta]]

| Date | Decision (owner) | Notes |
|---|---|---|
| 24.11 | Personal Play account: closed test 12 x 14 days; beta = dev backend; minimum age stays 13+ | no separate prod for now |
| 24.11 | Silent-push native step deferred to the next native build |  |
| 24.11 night | Beta join page /beta decorated with screenshots and avatars; publish only when both join links are ready | P126 |
| 27.11 | Do not suggest home-screen shortcuts for the group link |  |
| 2.12 | **Updates apply without waiting for a cold start**: stay on Expo's delivery; our code checks when the app comes back to the screen (checkForUpdateAsync / fetchUpdateAsync) and switches (reloadAsync) at a safe moment — back after >1 min in the background → reload at once; mid-task → a small "גרסה חדשה מוכנה · רענון" line, never interrupting typing. No native change | owner 22:53 "OK"; for 3.12, design first |
| 2.12 | Phones report their native runtime version too (to tell "stuck on an old build" from "not opened") | proposed with the above; for 3.12 |
| 2.12 | Tali (G36XG2) is on an old build stuck at 0.1.134 → reinstall from Play (as Eilon did 1.12) | owner to tell her |
| 3.12 | Password managers: the site's assetlinks grants get_login_creds (1Password on Android didn't offer the saved login in the app) | report via owner 08:45; fix/password-manager-links 2597662d, midday deploy |
| 3.12 | **iOS: both app↔site links from day one** — password autofill (webcredentials) and universal links — Noam's Codex owns it | owner 08:50; mail 07a8 |
| 3.12 | **P164 approved with changes**: "stuck" gets its own colour; **no "גרסה חדשה מוכנה" line** — an update applies only via the background: when the app comes back after >1 min away (only the opening screen shows), never while in use; with unsaved text on screen it waits for the next time | owner 09:00; frame https://claude.ai/artifact/Ei2WUom7eGaJzjeVAzPqE8 (to revise) |
| 9.12 | On iPhone and Android, offer a new OTA update inside the app as soon as it is detected. Accepting it downloads and applies the release in one step. | Noam revises the mobile portion of the 3.12 P164 decision. The prompt appears after launch or foreground detection, with periodic checks while open. Unsaved edits delay the prompt and restart. [[topics/P164-mobile-ota]] |
