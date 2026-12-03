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
