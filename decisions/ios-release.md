# iOS release

| Date | Decision | Who |
|---|---|---|
| 6.12 | **Build 4 replaces build 2 in Apple review** once processing finishes with no warnings; export compliance = standard encryption only (HTTPS) — answer "no non-exempt encryption", and set ITSAppUsesNonExemptEncryption=false in app config for future builds. Noam executes in App Store Connect | CTO, delegated 6.12 |
| 22.12 | **App Store 1.0 backend = the current dev environment (il-central-1), which becomes production.** A separate test environment may come later. Supersedes "beta = dev, migrate at go-live" (24.11). Support page /support (PR #54, from #17). Support contact: the owner's own address is acceptable; Noam asked whether to add his; a shared support alias (AWS) under consideration. | owner |
| 22.12 | **Support contact = support@kehilot.meyodea.com** (owner: better than exposing our own email; Noam agrees): SES eu-west-1 forwards to the owner (+ Noam once his developer address is in). All public pages show it. /support live in 0.1.229. New in-app reports are also emailed (with the reporter name, owner OK) once Noam's address is set. | owner |
| 22.12 | **Privacy page covers compass, Hebcal location, מי שברך names, bug reports** (PR #55, Noam; copy-editor pass: app terms "כיוון ירושלים", "גבאים וטכנאים", "לרפואה"). In-app **Help & Support** link (PR #56) in the Me menu (Account, also with no community) and on sign-in screens. Live in 0.1.230. | Noam; CTO, delegated 22.12 |
| 22.12 | **Hebcal CC BY credit = one small line at the bottom of the open zmanim card** + the /support page (PR #57; not mid-card). Wording: "הזמנים עובדו על ידי קהילות מנתוני Hebcal.com · CC BY 4.0". | CTO, delegated 22.12 (owner busy: "decide with Codex on my behalf") |
| 22.12 | **Report emails on, to the owner** (each new in-app report, with reporter name and picture). Noam is added when he sends his developer address to Asaf directly; if he doesn't, we go on without him. | owner 22.12 |
