# Android login / passwords

Plan and status: [[topics/android-credential-manager]]

| Date | Decision | Who |
|---|---|---|
| 6.12 | **Credential Manager approved (owner ~11:05):** sign-in on Android uses Android Credential Manager so a saved password belongs to kehilot.meyodea.com (password managers record the site and its icon); needs a new native build | owner |

| 6.12 | **Plan adopted with a spike first (CTO, delegated 6.12):** a local Android-only Expo module (modules/kehilot-credentials, androidx.credentials 1.6.0) plus the manifest asset_statements; first build only the save step and check on the owner's Samsung what Bitwarden/1Password record. The phone round waits for the owner's return from the trip; no new .aab to testers before it. The runtime-hash gap (modules/** not hashed by nativeHash / native_key.mjs) is fixed now, on its own | CTO, delegated 6.12 |
| 6.12 | **Spike built, not merged (CTO, delegated 6.12):** feat/android-credential-manager (86a66b3d, Android runtime 7). Merged to main only the safe parts: the native-hash fix, the root touch icon, and the manual android-compile workflow. Running android-compile needs Actions: write; our token is read-only, so the owner (or Noam) dispatches it with ref=feat/android-credential-manager after the trip. Merging the spike releases a runtime-7 test APK, so it waits for the owner and the phone round | CTO, delegated 6.12 |
