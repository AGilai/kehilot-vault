---
topic: P106 הבית במסך רחב
group: Home & schedule
---
# P106 הבית במסך רחב

Decisions: [[P106-home-wide]] (decisions/P106-home-wide)
**What:** Home on a wide screen: Kehilot banner, quick share link, viewer chooses which tiles to show, fit-to-screen scaling, one print menu, now-line between time rows.
**Status:** On dev (v57-v69). Brochure image size not reserved on wide (owner: do not invest now).
**Links:** frame `design/mockups/frames/P106-home-wide.html` · frame `design/mockups/frames/P106c-whatsnew-rotate.html` · frame `design/mockups/frames/P106d-now-line.html`
**Related:** [[P108-one-print]] · [[P95-home-promoted]]

## ״מה חדש בקהילה״ on desktop

Checked on 3.12.2026. When messages overflow, the automatic ticker loops through the promoted list. Hover pauses the automatic movement, while the mouse wheel moves through the same list and wraps in both directions. The repeated messages are part of the loop. This was a behavior check, with no code change. [Ticker source](https://github.com/AGilai/kehilot/blob/main/src/views/WhatsNewTicker.tsx)
