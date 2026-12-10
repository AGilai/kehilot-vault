---
topic: עדכונים דרך הדומיין שלנו (OTA own domain)
group: Platform & deploy
decisions: "[[decisions/android-beta]]"
related: [[android-credential-manager]], [[P164-mobile-ota]], [[deploys]]
---
# OTA updates through our own domain (plan + branch, 10.12)

**Why (owner 10.12 ~17:00, decisions/android-beta):** 2 of 14 Android beta phones never get OTA updates. They stay on the built-in 0.1.135 (build 100041, runtime 5), even after a reinstall. Cause: filtered internet (NetFree, Rimon and the like) that blocks Expo's update hosts. Plan: one new Play package = the current version built in + OTA from our own domain + Android password save (Credential Manager).

**Branch:** `feat/ota-own-domain` (worktree `~/work/kehilot-wt-ota`), on main cc700a90 + the Credential Manager commit (cherry-picked cleanly from 86a66b3d). Pushed, not merged. Nothing applied, built, uploaded or published.

## 1. Facts checked (10.12)

- `expo-updates` 57.0.28 (Expo SDK 57). Read in `node_modules/expo-updates/android/.../loader/FileDownloader.kt` and `manifest/UpdateFactory.kt`:
  - The phone sends `Expo-Platform`, `Expo-Runtime-Version`, `Expo-Protocol-Version: 1`, `Accept: multipart/mixed,application/expo+json,application/json`, plus the config's `expo-channel-name`.
  - A plain JSON answer is accepted (multipart is optional). The answer **must** carry the header `expo-protocol-version` 0 or 1; without it: "Legacy manifests are no longer supported".
  - Each file (bundle and assets) is fetched from the absolute `url` in the manifest and checked against `hash` (base64url SHA-256). The stored file name is `key + fileExtension`.
  - The client keeps only updates whose `runtimeVersion` equals its own, and takes a manifest only if it is newer (`createdAt`) than what it runs.
- **Code signing is not configured** (no `codeSigningCertificate` in app.config.ts), so a manifest may be written or rewritten by us.
- An Expo (EAS) manifest's asset URLs are **absolute, on Expo's asset CDN** (assets.eas.dev and similar). A filter that blocks u.expo.dev usually blocks those too.
- The app's own traffic today: the API is on `*.execute-api.il-central-1.amazonaws.com`, sign-in on Cognito. **It does not touch kehilot.meyodea.com** (only invite/app links, /beta and the site do). So "our domain gets through" is likely but **not proven** for these phones: see step 0 of the phone round.
- A real Android export of this branch (on the runner): bundle 13.3 MB (Hermes), 29 assets, 15.5 MB in all.

## 2. Design chosen: option b, self-hosted static updates on kehilot.meyodea.com

| | a. CloudFront proxy to u.expo.dev | **b. Self-host (chosen)** |
|---|---|---|
| Manifest | Expo's multipart answer, its asset URLs absolute on Expo's CDN: the body must be rewritten. CloudFront Functions and Lambda@Edge cannot rewrite a response body, so a Lambda origin is needed | A static JSON file per channel/platform/runtime, written at promote time |
| Assets | A second proxy behaviour to Expo's CDN, with Expo's hosts and headers | Our own S3 files, content-addressed |
| Dependencies | Expo's API format at run time; any EAS change can break it; still Expo's servers on every check | None at run time. Expo is only the build tool |
| Code | Lambda + rewrite + two behaviours | A small CloudFront Function (headers → file name) + two behaviours + a publish script |

Why b: promote-beta **already exports the exact bytes** it sends to EAS (`expo export` then `eas update --skip-bundler`). Uploading the same bytes to our bucket is one more step, with no runtime logic. It can be tested fully off-device, and nothing on the phone's path talks to Expo.

### How it works
- The Play build (play-beta.yml sets `KEHILOT_OTA_OWN=1`) has `updates.url = https://kehilot.meyodea.com/ota/manifest` (app.config.ts; only with APP_VARIANT=beta and Android runtime 7, else the config refuses to load). The channel header stays `beta`.
- CloudFront (the existing web distribution, `infra/modules/web`):
  - `/ota/manifest`: `ota.js` (viewer request) maps the headers to `/ota/<channel>/<platform>/<runtime>/manifest.json`. Each value must be a short safe segment, otherwise 400. Cache: disabled. A response headers policy adds `expo-protocol-version: 0`, `expo-sfv-version: 0`, `cache-control: private, max-age=0`.
  - `/ota/*`: the files, cached (`ota/files/<sha256><ext>`, immutable).
  - Not the SPA router. A runtime with no manifest gets 404 (= no update).
- Files live in the **web bucket under `ota/`**. `tools/deploy_web.sh` prunes every key outside its release list; it now skips `ota/` (this was a real trap: the next web deploy would have wiped the updates).
- `tools/ota_publish.mjs build`: from the export folder writes the files, the manifest (id = new UUID, createdAt = now, runtime, launchAsset + assets with hash/key/url, `extra.expoClient` = the public config, so the push token still finds the projectId) and a history copy. `upload-plan.json` gives the order: files first, the manifest last.
- `tools/ota_publish.mjs check`: what the phone does, in node. It fetches the manifest with the phone's headers, then every file. It fails if any URL is on another host or an Expo host, a hash differs, the protocol header is missing, the runtime differs, or the projectId is missing.
- Upload credentials: **GitHub OIDC**, no stored key. `infra/modules/ota_publisher`: the account's GitHub OIDC provider (none existed) and the role `kehilot/kehilot-dev-ota-publisher` (boundary as usual). It may only Put/Get `web-bucket/ota/*`, only for repo AGilai/kehilot on `refs/tags/dev-deployed` or `refs/heads/main`.

### promote-beta after this change (Android matrix leg, mode ref)
| Installed build | Where it asks | promote-beta publishes |
|---|---|---|
| Play 100041 (runtime 5) — all 14 testers today | u.expo.dev | EAS, runtime 5 (as now) |
| runtime-6 builds (test APKs on channel test; any r6 store build) | u.expo.dev | EAS, runtime 6 (from the credman commit) |
| **New Play package (runtime 7)** | **kehilot.meyodea.com/ota/manifest** | **own domain**: build → upload (OIDC) → check; the run goes red if the check fails |
| iPhone TestFlight (runtimes 4, 3) | u.expo.dev | EAS, unchanged |

Android runtime 7 is no longer published to Expo's beta channel (no one would ask there). Rollback for runtime 7: run promote-beta with an older `ref` (the `group` mode is Expo only, and needs a ref that already has `tools/ota_publish.mjs`).

### iOS
Stays on Expo. No filtered iPhone has been reported, TestFlight is Noam's lane, and moving it needs an iOS runtime bump and a new TestFlight build. The path is ready if needed: `ota.js` accepts `ios`, `ota_publish.mjs --platform ios`, and the build flag. `eas.json` pins `KEHILOT_OTA_OWN=0` for TestFlight.

## 3. The new Play package

- Content: main at merge time (the current dev version becomes the built-in bundle) + Credential Manager (modules/kehilot-credentials, save sheet after a typed sign-in) + the own-domain URL; App Links and the silent removal push as before (play-beta flags).
- Android runtime **7** (from the credman commit; `tests/nativeRuntime.json` 3 / 7 / `432fcfc92394895e`, still valid on today's main: checked on the runner). Runtime-5 phones get only the Play update. They keep getting Expo OTAs on runtime 5 until they install it, but the two filtered ones get nothing until then.
- Credman state: one commit on a 6.12 main (171 behind). Cherry-pick onto today's main had no conflicts. **The Kotlin compile is still unchecked**: run `android-compile` (by hand, ~20 billed min) on `feat/ota-own-domain` before play-beta.
- Merge side effect (from the credman note): android-test then builds a runtime-7 test APK. The owner's runtime-6 test APK stops getting channel-test OTAs until he installs the new one.

## 4. Verification

**Off-device (done 10.12, runner):**
- `tests/otaOwnDomain.test.ts`: the header → file mapping and every bad header (400); the manifest builder (hashes, keys, our host only, no Expo host anywhere in the manifest, upload order); an end-to-end run against a local stand-in for CloudFront. A phone that can reach only our host gets the whole update. A changed file, a leftover `assets.eas.dev` URL and a missing protocol header are each caught. Also the config switch and the workflow rules.
- A real `expo export --platform android` of this branch → build → local server with ota.js → check: **ok, 30 files, 15.5 MB, all from the one host**.
- Runner, branch 91354659: typecheck clean; npm suite 5,003 tests, 0 failing (1 skipped); server suite 5,154 tests OK.
- `terraform plan` (dev, no apply): **5 to add, 2 to change, 0 to destroy**: OIDC provider, role, role policy, CloudFront function, response headers policy; distribution (+2 behaviours) and bucket policy (same document re-read). No Lambda changes. Text: `~/work/kehilot-drafts/ota-own-domain-tfplan-20261210.txt`.

**After the apply, before any Play build (CTO, 10 min):** publish once (promote-beta by hand, or the next ship), then from this box: `node tools/ota_publish.mjs check --url https://kehilot.meyodea.com/ota/manifest --platform android --runtime 7 --channel beta`.

**Emulator with Expo blocked:** not on our 8-CPU runner (EC2 c7a.2xlarge, no /dev/kvm). It is possible on GitHub's ubuntu runners (KVM): an x86_64 release build of the beta variant, `/etc/hosts` in a `-writable-system` emulator sending `u.expo.dev`, `assets.eas.dev`, `*.expo.dev` to 0.0.0.0, install, launch twice, read `Updates.updateId` from logcat. Not built: ~30–40 metered minutes per run, and the check above already proves the network side. Worth it only if the phone round fails in a way we cannot explain.

**Owner's phone round (short):**
0. **Before any build** (needs only the apply): on the filtered phone (Yossi's), on the filtered network, open `https://kehilot.meyodea.com/privacy/` in Chrome. If it opens, go on. If it is blocked, stop: we need the fallback (below) before the Play package.
1. Play Console: roll the new release out to internal, then closed testing.
2. Filtered phone: Play Store → Kehilot → Update (not a reinstall). Open the app → אני: "גרסה N · build <new> · runtime 7 · מוטמע".
3. CTO ships one small version to dev (promote-beta runs). Within a minute or two the app shows the update prompt (PR35) → עדכון → אני shows the new version and "עדכון <id>".
4. Same on the owner's own phone (unfiltered), and on an iPhone (unchanged, from Expo).
5. Sign out → sign in by typing: Android's save-password sheet appears once (Credential Manager; the per-manager checks are in topics/android-credential-manager).

## 5. Order of work and what is left
1. Review + merge `feat/ota-own-domain` (CTO), android-compile on the branch first.
2. `terraform apply` dev (ship_dev --apply-infra), about 15 min with CloudFront.
3. Owner: GitHub repository variables `OTA_ROLE_ARN`, `OTA_BUCKET` (from the terraform outputs; not secrets). Must be set **before** the first promote after the merge, or the Android leg goes red at its last step (the Expo steps still run).
4. Phone round step 0 (domain probe).
5. Ship to dev → promote-beta publishes runtime 7 to our domain → `check` from this box.
6. play-beta from dev-deployed → .aab → Play internal → closed (Google review: hours to a day or two).
7. Phone round steps 1–5.

Estimate: about 0.5 day of CTO work (review, apply, ship, CI watch) + owner ~30 min (variables, Play Console, phone) + Google's review wait.

## 6. Risks
- **kehilot.meyodea.com may itself be filtered** on those phones (the app never used it). Step 0 checks this before any build. Fallback: serve `/ota/*` through the API host (execute-api, known to pass) with an HTTP-proxy route to the distribution. But the 13.3 MB bundle is over HTTP API's 10 MB limit, so it would need gzip-stored files. About 0.5–1 day, and the URL is native, so it must be decided before play-beta.
- A filter may also block or delay large downloads or `application/javascript` from a new path. Only the phone round shows this.
- Each update is a full 13 MB download: CloudFront does not compress over 10 MB, and there are no EAS patches. That is fine for 14 phones. Follow-up: store the bundle gzip-encoded.
- The OIDC provider is account-wide (shared with Flows): Flows must reuse it, not create a second one.
- Anyone with push to main/dev-deployed can ship JS to the phones. That is the same trust as `EXPO_TOKEN` today, and there is no code signing in either case.
- **Side finding, not in scope:** push registration on the phone calls `exp.host` (getExpoPushTokenAsync), which the same filters probably block. The two filtered phones may have **no push token** at all. Check their device registrations on dev. A fix (FCM device token + server send via FCM) is a separate native change.
