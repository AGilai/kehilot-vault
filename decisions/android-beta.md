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
| 9.12 | **Owner reverses P164 (3.12) for now:** while we ship many versions with big diffs, testers must be pushed to update — an explicit in-app "גרסה חדשה זמינה · עדכון עכשיו / אחר כך" prompt (Noam PR35) on iPhone and Android. Still through the gate: the prompt look approved by the owner, Hebrew copy edit, code review. | owner |
| 9.12 | Owner: "this is also what I meant back then" — the 3.12 P164 row ("no new-version line, background only") recorded his intent wrongly; the explicit update prompt is the intended behaviour. | owner |
| 9.12 | **PR35 prompt look approved** (idle / working / failed: "גרסה חדשה זמינה", "בסוף העדכון האפליקציה תיפתח מחדש.", "עדכון" / "לא עכשיו"); checks every minute while open; "לא עכשיו" hides until the next version; never over unsaved text or a required store update; web unchanged. Merged and sent to dev. | owner "Approved" |
| 10.12 | **Stuck Android phones = filtered internet (owner agrees: יוסי נאמן has a filter).** Play reinstall always starts on the built-in 0.1.135; OTA from Expo servers is blocked by the filter. Plan: one new Play package = current version built in + OTA updates served via our own domain + Android password save (feat/android-credential-manager). Stuck users update once from Google Play. | owner ~17:00 |
| 10.12 | **No OTA-own-domain for now (owner).** Filtered phones: a new Play package every 2 weeks carries the current version to them. The next package adds Android password save (credential manager) "to make the experience most streamlined". Branch feat/ota-own-domain parked. | owner ~18:10 |
| 10.12 | **Play uploads from this machine (owner: "do it yourself").** The service-account key is stored at ~/.config/kehilot/play-service-account.json (600, never in git/vault); GitHub secret not used for now. Rotate on Sunday 13.12 (key passed through chat). Owner still invites the account in Play Console. | owner ~18:25 |
| 29.12 | **Applied for Play production access** at 21:34. All three closed-test conditions were met (12+ testers, 14 days). Google says the review takes up to ~7 days, with an email to the account owner. Access is not a release: no production rollout until go-live (the beta still uses the dev backend) | owner 29.12 |
| 30.12 | **Play production access granted** (owner). Nothing pressed: the production release waits for go-live + data move (beta still on the dev backend). Optional prep: Production → Countries (Israel) | owner 30.12 |
| 31.12 | **Go-live (owner):** the current "dev" environment becomes production; no data move (the iPhone app is public on the App Store, נריה has real data). Done today: deletion protection on the main table (5f6cce29, targeted apply), PITR confirmed on. Next: verify the store → join route, the Android production release, BETA.active off, then a separate test environment | owner 31.12 |
| 31.12 | **Join-route QA (go-live):** with a link the route works end to end (link → sign-in → request → gabbai approves/rejects → member). Fixed and deployed 1.0.243: white screen tapping a community in search while signed out (853e411a). Open, owner: (1) no "ask to join" from search without a link (only the gabbai shared link, ≤50 uses/30 days); (2) sign-up email via COGNITO_DEFAULT (~50/day) and SES in sandbox (200/day) → SES production access needed before a broadcast; (3) BETA texts (TestFlight/closed test) to flip, per platform; (4) test communities still listed in search; (5) no notice to the person on approval | CTO |
| 31.12 | **Search (owner):** קהילת דמו 1–3 and משפחת גילאי hidden from public search (as the "מופיע בחיפוש" switch does: listing off, minyan index dropped, audit row). נריה טסט stays listed for now (review accounts; Noam asked about the review notes) | owner 31.12 |
| 02.01 | **P212 bulk approve approved (owner):** "אישור מרוכז" on חברי הקהילה › ממתינים (only there), review sheet all checked, phone last 2 digits; dozens of approval pushes at once OK. Plus link limit 300 and an approval notice, for the one-link community onboarding. Frame design/mockups/frames/P212-bulk-approve.html. | owner |
| 02.01 | Owner asked for a join-route trial: new unlisted community "קהילת ניסיון" (01MBBR39EBJ44NP0D75NZ7YS7C), QA gabbai as its gabbai, 3 invented families + the owner's own card (phone from his profile), general link (50 uses, 30 days). Test data, delete after the trial. | CTO |
