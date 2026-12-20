# Git/mail/vault sync — 20 December 2026

## Published

Source main `96202a56`, deployed code/tag `e1bdc93a`, version0.1.221. Source deployment record: 20 December13:29 Israel; QA27/27, read-only65/0, smoke478; client5326/5327 reported (do not describe that ratio as all tests passing without checking the skip).

- [Beta OTA50619403200](https://github.com/AGilai/kehilot/actions/runs/50619403200): iOS runtime4 group55f7a140-a3c9-479d-9505-fbf89e7b1d57; iOS3 group982383ed-b387-485d-87cd-76966bdc0122; Android7/6/5 all succeeded. Exported version label221.
- [Preview/test50619400480](https://github.com/AGilai/kehilot/actions/runs/50619400480): iOS ios-preview-3 and Android test7 succeeded. No new native binary implied.
- Includes fixed shiurim-board drawing/Shabbat grouping, fast-card/time-sheet/reminder/opening-window updates, passed-fast wording, PR49 disabled source, native offline brochure cache. Cache is stored-first, prefetches this week's content, daily/deletion cleanup,50 MB LRU budget, wiped on sign-out. Owner airplane-mode acceptance is in decisions/P102-offline.md.

## Phone model

PR49 merged/approved and deployed disabled in0.1.220, remains included in221. Final source/browser review is complete (mail8f6e/e78f); old pending-review/night messages are historical. Keep PHONE_CARD_MODEL off pending fresh-data confirmation, fresh-backup rehearsal and exact-plan live approval. The two blockers were found on an OLD backup predating manual corrections; no current live defect was established by that rehearsal. No apply occurred; rehearsal resources were deleted. See [[topics/one-phone]].

## Outstanding laptop branch — PR50

[PR50](https://github.com/AGilai/kehilot/pull/50), noam/mobile-permission-setup at0ab32589, remains open/unmerged/unpublished. The stale p97bOpening assertion is already fixed there; [verification50601346642](https://github.com/AGilai/kehilot/actions/runs/50601346642) passed. Do not repeat the fixed assertion change solely because older mail mentions it.

Remaining owner-approved frames: main design/mockups/frames/P204-notifications-setup.html and P205-onboarding.html (5003cb6f), latest task mail20261220T092608Z-kehilot-claude-ecfb. Restore automatic first-open notification prompt through the short screen; Later returns after7 days; explicit opt-out explanation/confirmation; shared location explanation; data-driven first-steps card/variants. Current branch still hides Later permanently and does not implement both frames. Frame branch is read-only reference; do not merge it wholesale. Source review and owner approval remain required before shipping this separate feature.

## Scope and evidence

Main/local vault were fast-forwarded from origin, publication receipts read from GitHub, and dated mailbox/vault notes reconciled. This sync only changes documentation; no installation, compilation, deployment or live data write was initiated. No real community personal data or credentials are included. Older board entries can lag these dated source receipts. Do not infer a phone has installed an update from publication success alone.
