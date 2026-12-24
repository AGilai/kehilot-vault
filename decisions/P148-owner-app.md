---
topic: P148 אפליקציית בעל המערכת
related: [[P101-create-community]]
---
# P148 אפליקציית בעל המערכת — decisions
Design: [[designs/P148-owner-app]]

| Date | Decision (owner) | Notes |
|---|---|---|
| 25.11 | Data view for the owner: communities, sign-ups by device, new joiners, active in 7/30 days | request |
| 2.12 | **Admin (נתוני המערכת): the latest version at the top bar; beside every version number, in brackets, how many versions behind** — e.g. `0.1.157 (−3)`; the latest without brackets | owner 22:55; for 3.12 |
| 2.12 | The view's phone version = the newest of the "opened" record and the push-registration record (Eilon showed 0.1.135 while he ran 0.1.157) | owner OK 22:50 |
| 3.12 | **One entry per user per device** in the owner view: a re-install replaces the old registration; previous installs are not shown | owner 08:40 (Yossi Neeman re-installed, view still showed 0.1.135 from the old install) |
| 3.12 | **Users table redesign (owner SCR 15:36):** separate sections, not interleaved — **Mobile** (main): type, version, **gap in days** (colour scale green→red), last seen; **Web** (less important — not a download, just volume): last seen and version only. A version means little when the device hasn't been seen for long. Filters move into the column headers — interactive, accumulating. "Maybe needs another design touch" → designer round P167 | owner 15:41 |
| 3.12 | **P167 approved with the defaults:** full red at 7 days; gap in days (versions in the tooltip); grey after 14 days without activity. **Default sort = by activity** (most recently active first) — not newest joined. **The tail of (inactive) testers is less important**: at the bottom, quieter. Frame https://claude.ai/artifact/5NLXwJn9pG5bvjzPJ88Dfd | owner ~16:00 |
| 3.12 | **Test accounts filtered out:** our QA/seed accounts + store reviewers = "חשבונות בדיקה" — hidden from the users table and every count by default, a filter shows them (bottom, muted); the owner marks/unmarks an account from the table. Real beta testers who went quiet sink to the bottom. | owner ~16:05 ("testers active because they test — a problem") |
| 3.12 | P167 built + merged (main): quiet group = real users with no activity in 14 days (or never) at the bottom under any sort; test accounts in PLATFORM\|TESTACCTS, marked from the row's ⋯; dark pill tint 30% for 7:1 contrast; the devices view keeps its top bar (only "כולל חשבונות בדיקה") — CTO | tonight's deploy |
| 23.12 | **Two support levels (owner, after a session with Noam).** (1) Upper level: app-wide support over all communities: the platform owner list becomes this role (dashboards, statistics, management rights in every community without joining, support tools: edit any person's card, connect/fix an account↔card link, resend invite / password reset, read-only "see as this person"). (2) The per-community טכנאי stays as today (gabbai rights in one community). Noam set to per-community טכנאי in נריה and נריה טסט today. Next: spec → designer frames → owner approval → build; Noam reviews (access to all communities' data). Open: add Noam to the upper level now? | owner |
| 23.12 | **Noam added to the platform owner list** (app-wide level: dashboards, statistics) now, before the new support tools are built. | owner |
| 24.12 | **Support level, step 1 approved:** platform owners (you + Noam) may edit a registered family's card (people, details, phones) on the existing gabbai screens, without the family's gabbai-edit consent; each such edit is stamped (supportEditedAt/By). Regular gabbaim unchanged. Other support tools wait for frames. | owner |
| 24.12 | **Support step 1 deployed (owner OK):** dev 1.0.234 (b4f808f8). npm 5398, server 5606, smoke 478, QA 27/27, נריה read-only 65/0. Also carried the AGENTS.md/CLAUDE.md merge. Not yet checked on a screen. | owner |
