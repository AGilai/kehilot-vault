# P189 דף השיעור, שינויים לשבוע אחד, שיעור חד־פעמי, עלון
Source: owner 13.12 (after member reports 01M9R03M). Frame: design/mockups/frames/P189-shiur-page.html · artifact https://claude.ai/artifact/Qf7Fwjyh6AkotBD7yEHjY5
## Draft 1 (13.12)
- Pressing a shiur anywhere opens the brochure if one is linked, otherwise the existing ShiurDetail sheet with a "השבוע" line, "עלון השיעור" and "השיעורים לכל השבוע" at the bottom. The brochure viewer has a "פרטי השיעור" strip.
- One-week changes: another time, another day ("השבוע: ביום רביעי, לא ביום ראשון"; Home "היום! במקום יום ראשון"), a note, cancel ("בוטל השבוע", struck through). The gabbai's "שינוי לשבוע אחד" sheet replaces "שינוי שעה · השבוע בלבד".
- One-off shiur: "קבוע | חד־פעמי"; a Hebrew date instead of days; Home "היום! חד־פעמי · …".
- Brochure = a link to an existing message with a file; "צירוף קובץ חדש" goes through the normal compose.
- Model: ShiurChange {date, at?, moveTo?, note?, off?, reason?}; Shiur.date? (one-off); Shiur.brochure? {messageId}.
- Status: built, reviewed (9 fixes), copy-edited; merged to main 14.12 (ad97fd40) for 0.1.201
