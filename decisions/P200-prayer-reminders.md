# P200 – prayer reminders (תזכורת לפני תפילה)

| Date | Decision | By |
|---|---|---|
| 17.12 | Tap a prayer row → remind me 10/15/30 min before; repeat options; phone only, scheduled locally on the device (no server). Repeating reminders follow the community's actual time per date. | Owner |
| 17.12 | Sound intensity configurable per reminder (e.g. Shabbat: a short soft sound, never nudging for hours). Local notifications sound once; custom chime needs a store build. | Owner |
| 17.12 | Design frame first (designer), owner approval before build. iOS lane = Noam (inform via Codex after approval). | Owner |
| 17.12 | Alarm-style ring (device ringtone, volume, length, snooze) = stage 2, native; goes into the next store build (versionCode 100061) only after Play approves the current one (100051). Stage 1 (notification reminders) ships by OTA. | Owner |
| 17.12 | Frame review: 'how long before' is a slider (5–60 min, step 5, default 10), not fixed chips. Repeat has two options only: 'רק היום' / 'קבוע' (every day the row appears; a weekday row → weekdays, a Shabbat row → each Shabbat). | Owner |
| 17.12 | Stage 1 adds an Android-only sound 'חזק': plays through the alarm volume (channel audio usage ALARM), once, default sound; test on the owner's Samsung before release. iPhone: רגיל / שקט only. | Owner |
| 17.12 | Stage 1: 'כמה פעמים' 1/2/3/5 (default 1), every 2 min, a 'הבנתי' action or opening stops the rest; swipe-away doesn't stop (stated limit). | Owner |
| 17.12 | Shabbat has no special default sound (a beep or a few beeps is the person's choice). Shiurim use the same reminder sheet. Stage 2 (alarm) discussed later; owner leaning: on Shabbat no snooze, ring length limited up to 10 min. | Owner |
| 17.12 | Notifications off for the app → the reminder sheet is disabled with one line to turn notifications on + settings button (not configurable while off). | Owner |
| 17.12 | New P201: in-app "what's new" note when an update with new features lands (e.g. reminders), shown once; frame first. | Owner |
| 17.12 | Owner approved P200 frame (stage 1) and P201 frame with CTO suggestions: notes written with each feature change, copy editor reviews, owner approves with the release; card on web only for features that exist on web; fresh installs see no card for older features. | Owner |
| 17.12 | Web too: reminders work in the browser while the Kehilot tab is open (background tab OK): browser notification + a short sound; accuracy about a minute (background-tab timer throttling); nothing when the tab is closed. | Owner |
| 17.12 | Tapping a sound chip plays a sample (חזק rings at alarm volume); no sub-line under חזק. The repeat-count row is named 'נודניק' (בלי / 2 / 3 / 5, every 2 min until 'הבנתי'). | Owner |
| 17.12 | נודניק counts repetitions after the first ring: 0 / 1 / 2 / 3 with the word 'חזרות' after the chips (default 0 = rings once). Replaces 'בלי / 2 / 3 / 5'. | Owner |
| 17.12 | נודניק interval is part of the row ('… חזרות · כל 1/2/5 דק׳', default 2), no sub-line. The ring has two buttons: 'הבנתי' (stop the rest) and 'הזכירו שוב' (keep nudging). | Owner |
| 17.12 | Button wording (owner): 'הפסק לתזכר' (stop) and 'הזכר שוב' (keep nudging). | Owner |
| 17.12 | Deployed 0.1.212 (weekdays by dates) and 0.1.213 (P200 stage 1 + P201). | CTO |
| 17.12 | Deployed 0.1.214: Friday-morning weekday rows count for reminders (Shacharit had skipped to Sunday); the sheet computes its dates once per open (took ~2 s). | CTO |
| 20.12 | **Notifications are the core of the app (owner, on Noam's PR #50):** keep the automatic system prompt on first opening and nudge; "לא עכשיו" brings the card back later; a person who refuses/dismisses notifications is told he will miss the community's updates, and may still refuse (an explicit confirm). PR #50's removal of the automatic prompt is rejected. The card + decline step go through the designer and an owner-approved frame. | owner |
| 20.12 | Owner: the first time a person opens a community on a phone (after joining / first sign-in on that phone), a short screen with one button ('הפעילו התראות') opens the system prompt right away — context first, so the iPhone's one-time prompt isn't wasted. | owner |
| 20.12 | **P204 (notifications setup) and P205 (onboarding "צעדים ראשונים בקהילה", 3 steps: notifications · family details · shiurim) approved (owner).** Designer recommendations accepted: "לא עכשיו" → card back after 7 days; explicit refusal → card doesn't return, a quiet "כבויות" row under אני; "בחרו אילו התראות לקבל" before refusing; onboarding card at the top of Home for 14 days then below "זמני היום"; one shared location sheet (compass + המיקום שלי); web without the notifications step. | owner |
| 23.12 | **P204+P205 build plan approved** (Noam's agent): new PR replaces #50; onboarding state on the profile (GET /v1/me, PUT /v1/me/onboarding, validated, dropped on leave); opening the shiurim list counts; the short screen waits for the opening/switcher. | CTO, delegated 22.12 |
| 23.12 | **P204+P205 merged and deployed: 1.0.233** (dev 52d68d09). Owner approved merge + deploy. PR #50 to be closed by Noam (token here cannot). | owner |
| 02.01 | Next store build (Android 100061, iPhone through Noam) carries: fresh code + first-launch update (wait for the latest OTA on the very first open) + P200 stage 2 alarm-style ring. Owner: "if it a store build we can add the reminder on that move as well". | owner |
| 02.01 | **Owner: no store build now ("no adventures").** Go live on the current store versions (Play 100051 runtime 7, App Store); first-launch gate + stage 2 ring parked for a later store build (plan in the 02.01 session; P213 frame stopped before it was finished). | owner |
