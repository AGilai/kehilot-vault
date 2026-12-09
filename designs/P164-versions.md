---
topic: P164 גרסאות (כמה אחורה, עדכון מהרקע)
decisions: "[[decisions/P148-owner-app]], [[decisions/android-beta]]"
---
# P164 גרסאות: כמה אחורה, ועדכון רק מהרקע — designs

Decisions: [[decisions/P148-owner-app]] (row 2.12: latest version in the top bar, `(−n)` beside each version) · [[decisions/android-beta]] (rows 2.12 + 3.12: updates only via the background, no in-app line)

## P164-versions
- Date: 2026-12-03 09:20 (Israel time) · v2 after owner approval 3.12 09:00
- Artifact: https://claude.ai/artifact/Ei2WUom7eGaJzjeVAzPqE8
- Source: `~/work/kehilot-drafts/versions/P164-versions.html`
- Status: approved 3.12 with changes, applied: "stuck" chip in pomegranate (own colour, bold day kept); no "גרסה חדשה מוכנה" line on any platform; update reloads only on return after >1 min away (web: same on tab visibility, replaces the P147 web strip)

![[designs/img/P164-versions.jpg]]

## In-app mobile OTA prompt (proposed 9 December)

Noam requested an explicit **עדכון עכשיו** action for both mobile apps. This preview uses the app's actual sheet component with simulated Expo state. Pending designer, copy, and Asaf review. See [[topics/P164-mobile-ota]] and [Kehilot PR #35](https://github.com/AGilai/kehilot/pull/35).

![[designs/img/P164-mobile-ota-he.png]]
