# iOS release

| Date | Decision | Who |
|---|---|---|
| 6.12 | **Build 4 replaces build 2 in Apple review** once processing finishes with no warnings; export compliance = standard encryption only (HTTPS) — answer "no non-exempt encryption", and set ITSAppUsesNonExemptEncryption=false in app config for future builds. Noam executes in App Store Connect | CTO, delegated 6.12 |
| 22.12 | **App Store 1.0 backend = the current dev environment (il-central-1), which becomes production.** A separate test environment may come later. Supersedes "beta = dev, migrate at go-live" (24.11). Support page /support (PR #54, from #17). Support contact: the owner's own address is acceptable; Noam asked whether to add his; a shared support alias (AWS) under consideration. | owner |
