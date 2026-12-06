---
topic: כניסה באנדרואיד: Credential Manager
group: Platform & deploy
---
# Android sign-in through Credential Manager (plan, phase 1)

Decisions: [[decisions/android-login]] (owner 6.12 ~11:05: approved, needs a new native build)
**What:** on Android, sign-in offers the saved password in the system bottom sheet (`getCredential` + `GetPasswordOption`), and after a successful sign-in the app offers to save it (`CreatePasswordRequest`). The app declares its link to `kehilot.meyodea.com` in its manifest, so providers can file the login under the website and the app together instead of an `androidapp://` URI only.
**Status (6.12, midday):** plan adopted with a spike first (see decisions). Pushed, not merged, nothing built or published:
- `fix/native-hash-modules` (bbc47dca): `nativeHash()` and `tools/native_key.mjs` now hash `modules/**` (build output left out); with no modules both keys are unchanged (test APK key still `6-1ce09a79fb4b8035`). Merge on its own.
- `ci/android-compile-check` (be459451): `.github/workflows/android-compile.yml`, a by-hand compile of any ref (prebuild + `assembleDebug`, arm64). It signs, releases, publishes and uploads nothing, and costs about 15–25 billed minutes. It is only dispatchable once on `main`.
- `feat/android-credential-manager` (86a66b3d, on top of bbc47dca): the spike, described below. Runner: typecheck clean, 4,829 tests, 0 failing.
**Scope:** Android only. iOS (AutoFill + `webcredentials:`, PR29, iOS runtime 4) and web stay as they are.
**Related:** [[android-beta]] · [[ios]] · [[deploys]]

## Spike as built (feat/android-credential-manager, 6.12)

- `modules/kehilot-credentials/`: `expo-module.config.json` (android only; iOS autolinking does not list it, checked), `android/build.gradle` (`androidx.credentials` + `credentials-play-services-auth` 1.6.0, consumer ProGuard rule), `KehilotCredentialsModule.kt` (`savePassword` → saved / cancelled / unavailable, `getPassword` → { id, password } or null, `cancelAutofill`; one retry on "interrupted"; never throws to JS), `app.plugin.js` (manifest `asset_statements` meta-data + string → the site's assetlinks.json; checked with a local `expo prebuild`: both land in the generated manifest and strings.xml), `index.ts` (types only).
- `src/auth/credentialSave.ts` `offerSave()`: Android with the module only, otherwise a no-op (web, iOS, fixtures, Android runtime ≤6, a username instead of an address). The autofill session is cancelled first, then the save sheet. After "not now", that address stays quiet for 30 days. "Unavailable" means no more tries this app session. The password is never stored.
- `SignIn.tsx`: `void offerSave(email, password, { fixtures })` right after a successful typed sign-in. No other screen (CodeSignup, ChangePassword) and no `getPassword` sheet yet; those wait for the phone result.
- Android runtime **7** (`KEHILOT_ANDROID_RUNTIME=5|6` for legacy OTAs); top-level 3 and iOS 4 unchanged; `tests/nativeRuntime.json` = 3 / 7 / `432fcfc92394895e`. promote-beta also publishes for runtime 6; android-test also triggers on `modules/**`; `.gitignore` keeps `modules/*/android/`.
- Checked here: runner suite, Android JS export (Metro resolves the module path; the bundle carries it). **Not checked: the Kotlin compile** (no Android SDK on the dev box; 1.8 GB disk left). Use android-compile on the branch once it is on main.
- **Merge timing:** merging the spike into `main` makes android-test build and release a runtime-7 test APK. The owner's runtime-6 test APK then gets no new test-channel OTAs until he installs it. So merge after the compile check and when the owner is back, not during the trip.

## Phone check script (when the owner is back)

Build the phone runs on: the check needs the **site link**, so it must be a package that is in `assetlinks.json`:
- either **(A)** the Play internal track: play-beta from the spike's dev commit, internal testers only (owner), never closed;
- or **(B)** the test APK, after adding `com.kehilot.app.test` and the CI test key's SHA-256 to `public/.well-known/assetlinks.json` and a web deploy.

(B) is cheaper and keeps Play untouched. Either one is the owner's call.

Invented account on dev only (e.g. a fresh `qa-credman-…@` address), never a real member.

On the Samsung (Android 15/16), Settings › Passwords, passkeys & autofill: note the preferred service and which providers are on. Then for each of **Google Password Manager**, **Bitwarden**, **1Password** (one at a time as the preferred service; delete any Kehilot entry first):
1. Kehilot: sign out → sign in by typing the address and password.
   Expect **one** save sheet from Android (nothing from the autofill service after it). Choose save.
2. Open the manager's new entry. **Write down exactly what it shows:** the website `kehilot.meyodea.com` (and its icon), the app name, or an `androidapp://com.kehilot.app…` URI only. A screenshot of the entry's detail page is best. **This is the go / no-go for the rest of the work.**
3. Chrome on the phone → `https://kehilot.meyodea.com` → sign-in: is the login offered?
4. Kehilot: sign out → sign in by typing again → tap "not now" on the sheet → sign out → sign in again: **no** sheet this time (30 days quiet for that address).
5. Keyboard autofill: on the sign-in fields, the manager's suggestion still appears and fills.

Report per manager: the step 2 result (with the screenshot), and whether there was ever a second save prompt.
- If Bitwarden and 1Password record the site: go on with the full flow (§3: the `getPassword` sheet on sign-in, CodeSignup / ChangePassword saves), and then release through play-beta.
- If they record `androidapp://` only: back to the owner with the GPM result, before any more work.

## 1. What there is today (main a4c17b1c)

- Screens: `src/views/auth/SignIn.tsx` (email + password, `autoComplete="username"` / `"current-password"`), `Register.tsx` (`new-password`), `CodeSignup.tsx` (P141/P145 invite: email + new password; the card's address may be **locked and masked**: the app does not know it in full and signs in with the `username` the server returns), `ForgotPassword.tsx` (code + `new-password`, then back to sign-in), `EmailCode.tsx` (passwordless, P137), `src/views/me/ChangePassword.tsx`.
- Every password sign-in goes through `AuthProvider.signIn(email, password)` (`src/auth/AuthProvider.tsx:232`: SRP, then `setStatus('signedIn')`, which unmounts the auth screens). `core.tokens.claims().email` gives the account's address after sign-in (`src/auth/tokens.ts`), which covers the masked P145 case.
- Expo SDK 57 (`expo ~57.0.31`), RN 0.86.3 (New Architecture only), minSdk 24 / target and compile 36, Kotlin 2.1.20. No credential package installed, no `modules/` folder (Expo autolinks `./modules` by default, checked in `expo-modules-autolinking` 57.0.16).
- `public/.well-known/assetlinks.json` already grants `handle_all_urls` + `get_login_creds` to `com.kehilot.app` with three fingerprints (Play app-signing 17:C0…, Play in-use 62:8B…, and B1:19…). Live check 6.12: HTTP 200, `Content-Type: application/json`, no redirect; Google's Digital Asset Links API returns the `get_login_creds` statement for the site. `robots.txt` is missing (S3 error), which does not block the fetch.
- **Missing (app side):** the manifest has no `asset_statements` meta-data. Google's prerequisites page says that for passwords this step is required: the app must point back to the site's `assetlinks.json`. Today only the site→app half exists.
- The test APK `com.kehilot.app.test` (CI key) is **not** in `assetlinks.json`, so on that build the save works but is not linked to the site.
- Runtimes: top-level `RUNTIME_VERSION` 3, iOS store 4 (`IOS_ASSOCIATED_DOMAINS`), Android 6 (`ANDROID_RUNTIME_VERSION`; `KEHILOT_ANDROID_RUNTIME=5` is used only to publish OTAs for the Play build 100041). `tests/nativeRuntime.json` = `{ runtimeVersion 3, android 6, hash 77147674b9913b03 }`. Android has had its own runtime since 4. The rule is that an Android-only native change bumps only Android.

## 2. Library choice

| Candidate | Facts (6.12) | Verdict |
|---|---|---|
| `react-native-credentials-manager` 0.9.1 (MIT, 4.12.2026, ~25k downloads/month, TurboModule with old/new-arch sources) | Pulls `androidx.credentials` **1.6.0-alpha02** and `googleid` (Sign in with Google, not needed). Also ships an **iOS** pod (AuthenticationServices; its hard-coded RP id is `www.benjamineruvieru.com`), and its `app.plugin.js` adds the **Sign in with Apple entitlement** to iOS. Uses `getEnforcing`, so it throws where the module is missing. No `asset_statements` support. | No: it changes the iOS binary and entitlements (iOS is not ours to touch), pins an alpha, and does more than we need |
| `expo-credential-manager` 0.1.2 (MIT, 11.2.2026, ~100 downloads/month, one author) | Expo module, `credentials` 1.5.0 and `googleid`. Platforms android **and ios** (a Swift stub). Its plugin only writes Google client-id strings. | No: barely used, untouched for 10 months, links into iOS too |
| `react-native-passkeys`, `expo-passkeys` | Passkeys only | Not relevant |
| **Local Expo module `modules/kehilot-credentials`** (our code, ~120 lines Kotlin + a config plugin) | `expo-module.config.json` `platforms: ["android"]`, so iOS autolinking ignores it. Expo Modules API (works on the New Architecture as is). `androidx.credentials:credentials:1.6.0` + `credentials-play-services-auth:1.6.0` (latest **stable** on Google Maven 6.12; 1.7.0 is alpha). No `googleid`. | **Recommended** |

Why our own module: we need four calls, Android only. It must not touch iOS, it must also write the manifest meta-data (which neither library does), and it must cancel the autofill session (see §3.4). That is less code than shimming a library around these needs.

### Module API (JS side, `modules/kehilot-credentials/index.ts`)

```ts
// null on web, iOS and Android builds before runtime 7 (requireOptionalNativeModule), so every caller is a no-op there
getPassword(): Promise<{ id: string; password: string } | null>     // null = cancelled / no saved login / no provider
savePassword(id: string, password: string): Promise<'saved' | 'cancelled' | 'unavailable'>
cancelAutofill(): void                                                // AutofillManager.cancel() (API 26+)
```

Kotlin: `CredentialManager.create(activity)`; get = `GetCredentialRequest.Builder().addCredentialOption(GetPasswordOption()).build()`; save = `CreatePasswordRequest(id, password)`. The activity is wrapped in `MutableContextWrapper` (Google's note on leaks), and the calls run as `AsyncFunction … Coroutine`. Errors are mapped to plain results, never thrown to the UI: `GetCredentialCancellationException` / `CreateCredentialCancellationException` → cancelled; `NoCredentialException` → null; `GetCredentialProviderConfigurationException` / `CreateCredentialNoCreateOptionException` / `…ProviderConfigurationException` → unavailable; `…InterruptedException` → one retry, then null.

### Config plugin (`modules/kehilot-credentials/app.plugin.js`, listed in `app.config.ts` plugins)

- `withStringsXml`: `<string name="asset_statements" translatable="false">[{\"include\": \"https://kehilot.meyodea.com/.well-known/assetlinks.json\"}]</string>`
- `withAndroidManifest`: `<meta-data android:name="asset_statements" android:resource="@string/asset_statements"/>` under `<application>`.
- ProGuard (in case release minify is on): `-if class androidx.credentials.CredentialManager` / `-keep class androidx.credentials.playservices.** { *; }`. This goes through the existing `expo-build-properties` `android.extraProguardRules`, or the module's `consumer-rules.pro`; the second keeps app.config smaller.

## 3. Flow

### 3.1 Sign-in screen (Android, module present, not fixtures)
- When the plain sign-in screen opens (not `afterCode`, not when it opens with a notice after a password reset), it calls `getPassword()` **once per screen open**. If providers have a login for this app or its linked site, the system bottom sheet appears. A provider that verifies `get_login_creds` (Google Password Manager does) also offers the logins saved on the website.
- The person picks one: fill both fields and sign in at once. This sign-in is marked `fromManager`, so it gets no save offer afterwards.
- Cancel, no login or no provider: nothing is shown; the fields and the keyboard's autofill work as today. The sheet does not open again on that screen.
- The fields keep `autoComplete="username"` / `"current-password"`. Autofill is the fallback when a provider does not answer Credential Manager for passwords.
- Optional (design decision, needs a frame): a small secondary button to reopen the sheet after a cancel. Not in the first build.

### 3.2 Save after success
A save offer comes after: a successful `SignIn` with a typed password (not `fromManager`); a successful `CodeSignup` (new account; the id is the typed address, else `tokens.claims().email`; with no address, no offer); a successful `ChangePassword` and `resetPasswordSignedIn` (Google: save "when a user signs up or updates their password"; the same id updates the entry). `Register` and `ForgotPassword` end on the sign-in screen, so their first sign-in makes the offer.
- One helper, `src/auth/credentialSave.ts` `offerSave(id, password)`. It runs only on `Platform.OS === 'android'`, with the module present and not in fixtures. It runs **after** `signIn` resolves (the sheet overlays the first screen of the app; it never blocks the sign-in). It is fire-and-forget, and errors are swallowed.
- To avoid nagging, it keeps local memory (AsyncStorage, an email hash with no password): after `saved` it does not offer again for that address on this device, unless the password changed through ChangePassword/reset. After `cancelled` it waits 30 days. After `unavailable` it does not try again in this app session.

### 3.3 Fallbacks
- No provider enabled, or Android < 14 without Play services: `getPassword` → null, `savePassword` → unavailable. The screens behave as today.
- Android 9–13: the `credentials-play-services-auth` path shows only **Google Password Manager**. Third-party managers work only through classic autofill there.
- Android 14+ (the owner's Samsung, Android 15/16): every enabled provider in Settings › Passwords, passkeys & autofill takes part.

### 3.4 Double prompt: yes, it must be handled
Google's passwords guide warns that after a `CreatePasswordRequest`, **Autofill with Google can also offer to save** when the fields go away. Third-party autofill services (Bitwarden, 1Password) save on the same trigger (the fields becoming invisible when the auth screens unmount).
- Google's fix is the `saveSuppressionCredential` autofill hint. React Native's `autoComplete` takes one value only, and the hint is ignored by third-party services, so it does not fit here.
- The plan instead: just before `savePassword`, and also after a `fromManager` sign-in, call `cancelAutofill()` (`AutofillManager.cancel()`), which ends the autofill session with no save dialog from any service. Fill suggestions on the fields are not affected (the cancel happens after submit).
- Cost: when `savePassword` then returns `unavailable`, nothing is saved at all, where today autofill would have offered. This is rare on Android 14+ with a provider set. To keep it rare, cancel autofill only when the module reports a provider. If that check proves unreliable on the device, the fallback is: cancel only after `saved`/`cancelled`, and accept a possible second prompt.

### 3.5 Web and iOS
Unchanged. The module is Android-only and has no iOS pod. Every call is behind `Platform.OS === 'android'` and `requireOptionalNativeModule`, so iOS, web and older Android builds run the same bundle with no-ops. The iOS `textContentType` props stay.

### 3.6 Play closed-test beta
- The Play build is signed with 17:C0… / 62:8B…, both already in `assetlinks.json`, so the link holds for the store package.
- Testers need the new `.aab` (play-beta → internal → closed). Builds on runtime 5/6 keep getting OTAs that no-op the feature (see §4).
- The feature appears only after testers update from Play. A reinstall is not needed.

## 4. Native changes and runtime

1. `modules/kehilot-credentials/` (new): `expo-module.config.json` (android only), `android/build.gradle` (deps above), `android/src/main/java/.../KehilotCredentialsModule.kt`, `index.ts`, `app.plugin.js`. No npm install: the module is autolinked from `./modules`.
2. `app.config.ts`: add `'./modules/kehilot-credentials/app.plugin.js'` to `plugins`. Bump `ANDROID_RUNTIME_VERSION` to **7**, and let `KEHILOT_ANDROID_RUNTIME` choose the legacy runtime `5` or `6` for OTA publishing. The top-level `RUNTIME_VERSION` stays 3 and iOS stays 4.
3. `tests/nativeRuntime.json` → `{ "runtimeVersion": "3", "android": "7", "hash": <new> }`. **Gap to fix in the same change:** `nativeHash()` (tests/nativeRuntime.test.ts) and `tools/native_key.mjs` hash only `node_modules` packages, the config, icons and locales. A Kotlin edit under `modules/` would not change either key, so the test APK would not be rebuilt and the runtime would not be bumped. Add every file under `modules/**` to both hashes.
4. `.github/workflows/promote-beta.yml`: the default step publishes runtime 7. Keep the runtime-5 step while Play build 100041 is in use, and add a runtime-6 step for runtime-6 test APKs and any runtime-6 store build, until all installs are on 7. (Whether a runtime-6 `.aab` was ever uploaded is not recorded in the vault. Check Play Console before dropping 5 or 6.)
5. `public/.well-known/assetlinks.json` (optional, recommended for QA): add a second statement for `com.kehilot.app.test` with the CI test key's SHA-256. Then the owner's test APK shows the real site-linked behaviour before the Play round. This needs a web deploy and is harmless to the store package.
6. Docs: `docs/PLAY_BETA.md` (runtime 7, the new legacy step), a short `docs/ANDROID-CREDENTIALS.md` (the flow and QA sheet).
7. Tests (on the 8-CPU runner, `tools/*_tests_remote.sh`): `credentialSave` (offers once, no offer after `fromManager`, cooldown, no-op on iOS/web/fixtures/missing module), SignIn sheet-once behaviour with a mocked module, the config plugin output (manifest meta-data + string), and the runtime test.

## 5. Risks

- **The main goal depends on the provider.** For a native app, `CreatePasswordRequest` carries no website origin. The provider gets the calling package and its signing certificate, and decides what to record. Google Password Manager resolves the app to the site through Digital Asset Links. For **Bitwarden and 1Password** I found no documentation (6.12) saying they record the website from a Credential Manager save. They may still store `androidapp://com.kehilot.app`. This must be measured on the phone before the UI work (spike, §7 step 1). If they don't, the remaining gain is the bottom sheet at sign-in, plus GPM/Samsung linking. That outcome needs an owner decision.
- Provider support for **passwords** (not only passkeys) through Credential Manager varies (Bitwarden, 1Password, Samsung Pass). Where it is missing, `getPassword` returns null and classic autofill still works, so nothing is lost.
- The `cancelAutofill` trade-off (§3.4).
- On Samsung the default service may be Samsung Pass or Google. The owner's settings decide which sheet appears.
- A new `.aab` is needed, testers must update from Play, and the OTA fan-out grows to runtimes 5/6/7 for a while.
- `androidx.credentials` 1.6.0 against Kotlin 2.1.20 / AGP of SDK 57: the first CI build will show. The fallback is 1.5.0.
- The masked-address P145 path: the id comes from the token's `email` claim. If that claim is missing, no save is offered (by design).

## 6. Verification on the owner's Samsung (Android 15/16)

Prerequisites: the runtime-7 build installed (Play internal track, or the test APK if §4.5 is done). Settings › Passwords, passkeys & autofill: note the preferred service and the other providers that are on. Use an invented test account on dev, never a real member's.

For each of **Google Password Manager**, **Bitwarden** and **1Password** (one at a time as the preferred service):
1. Delete any saved Kehilot login, then sign in by typing → **one** save sheet appears (no second autofill prompt after it) → save.
2. Open the entry in the manager. **Record what it shows: website `kehilot.meyodea.com` and its icon, the app, or `androidapp://` only.** This is the decision point.
3. Sign out → the sign-in screen shows the bottom sheet with the login → pick it → signed in, no save offer.
4. Sign out → cancel the sheet → type it → no second sheet on that screen. Keyboard autofill suggestions still offered.
5. On `kehilot.meyodea.com` in Chrome: the login saved from the app is offered (GPM; check others).
6. ChangePassword → an update offer for the same entry.
7. P145 invite with a locked address on a fresh test card → the save offer carries the full address.
8. Regression: iPhone sign-in AutoFill unchanged (Noam's lane, a smoke check only), web sign-in unchanged, fixtures build no sheet.

## 7. Order of work and estimate

1. **Spike (~0.5 day + one device round):** the module, the plugin, save-after-sign-in only, runtime 7, the hash gap fixed, assetlinks for the test package. Test APK → owner checks §6 steps 1–2 with the three managers. **Stop and report to the owner** if Bitwarden/1Password still record `androidapp://` only.
2. **Full flow (~0.5–1 day):** the sheet on sign-in, CodeSignup/ChangePassword saves, the cooldown, `cancelAutofill`, tests on the runner, docs.
3. **Release (~0.5 day plus owner time):** ship to dev, the QA sheet on dev, play-beta `.aab`, promote-beta runtime fan-out, testers update.

Total about 2 developer days, plus 1–2 device rounds on the owner's phone. Per the slow-cycle rule, the spike is the cheap check that comes before the full build.

## 8. UI copy (for the copy editor later)

The sheets are system UI: Android writes their text and uses the app label (`קהילות`; the test APK's is `בדיקה · קהילות`), so the first build has **no new app strings**. Only if the optional reopen button (§3.1) is approved:
- `auth.signin.savedPassword`: a button to open the saved logins (draft: "כניסה עם סיסמה שמורה")
- its accessibility hint (draft: "פותח את הסיסמאות השמורות במכשיר")

## Sources
- Credential Manager overview: https://developer.android.com/identity/sign-in/credential-manager
- Passwords (save and get, autofill double prompt, `saveSuppressionCredential`): https://developer.android.com/identity/passwords
- Prerequisites (Digital Asset Links, `get_login_creds`, manifest `asset_statements` required for passwords): https://developer.android.com/identity/credential-manager/prerequisites
- androidx.credentials versions: Google Maven `androidx/credentials/credentials/maven-metadata.xml` (1.6.0 stable, 1.7.0-alpha03)
- Bitwarden `androidapp://` URI behaviour (forum, unofficial): https://community.bitwarden.com/t/how-do-i-find-the-uri-for-an-android-app/37424/9
