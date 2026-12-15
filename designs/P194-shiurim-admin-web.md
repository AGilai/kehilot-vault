---
topic: P194 עריכת שיעור במחשב
related: [[decisions/P159-shiur-in-schedule]]
---
# P194 shiur editor on PC — designs

| Date | Draft | Link | Status |
|---|---|---|---|
| 15.12 | Draft 1 (designer + copy editor): the whole edit/new form on one screen in 3 columns (השיעור / מתי / ניהול), a fixed bottom bar (שמירה, ביטול, לפרסם גם הודעה); the list is a narrow pane at 1440 and folded at 1280; the phone is unchanged | https://claude.ai/artifact/J5qexfwjLS8oZPPqAZvKG7 · repo design/mockups/frames/P194-shiurim-admin-web.html (be8ae37c) | superseded by draft 2 |
| 15.12 | Draft 2: the brochure block "עלון לשיעור" (file card, החלפה / הסרה מהשיעור, empty state), a guided "שינוי לפעם אחת" (באיזה יום? → מה משתנה?), the prayer-time row [דק׳][לפני/אחרי ▾][תפילה ▾], the days as one strip | same artifact, v2 · repo 7d6b1224 | layout approved 15.12 |
| 15.12 | Draft 3: the block title "עלון השיעור" with ⓘ (a popover that explains it, plus an example), empty and attached states | same artifact, v3 · repo 55ac3958 | in build (except the brochure block) |
| 15.12 | Draft 4: brochure block with two rows, קבוע and לשיעור הקרוב (removed after that shiur; the permanent one returns), the "איזה עלון?" choice, and "לצרף כעלון לשיעור הקרוב" in the P191 bar; an all-states section | same artifact, v4 · repo abdf2cfc | approved 15.12, in build |

Open questions (designer recommends): 1. a one-week change is saved with the form's one "שמירה"; 2. switching shiur with unsaved edits asks "לשמור את השינויים?".
