# Android login / passwords

| Date | Decision | Who |
|---|---|---|
| 6.12 | **Credential Manager approved (owner ~11:05):** sign-in on Android uses Android Credential Manager so a saved password belongs to kehilot.meyodea.com (password managers record the site and its icon); needs a new native build | owner |

Plan: [[topics/android-credential-manager]] (6.12, phase 1 research; recommends a local Android-only Expo module, Android runtime 7)
| 6.12 | **Plan adopted with a spike first (CTO, delegated 6.12):** a local Android-only Expo module (modules/kehilot-credentials, androidx.credentials 1.6.0) plus the manifest asset_statements; first build only the save step and check on the owner's Samsung what Bitwarden/1Password record. The phone round waits for the owner's return from the trip; no new .aab to testers before it. The runtime-hash gap (modules/** not hashed by nativeHash / native_key.mjs) is fixed now, on its own | CTO, delegated 6.12 |
