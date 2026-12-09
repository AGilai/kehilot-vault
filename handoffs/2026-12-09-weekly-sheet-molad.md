# Weekly-sheet molad announcement · 9 December 2026

[PR #33](https://github.com/AGilai/kehilot/pull/33) adds the owner's sentence to page one below the Shabbat title. The report is calculated for the selected sheet's Shabbat using the app's installed Hebcal library. Hebcal's `molad=on` REST event independently confirmed Tevet 5787's traditional values. The printed wording is **מולד חודש טבת יהיה ביום רביעי בשעה 11, 11 דקות ו 4 חלקים**. [Hebcal calendar API](https://www.hebcal.com/home/195/jewish-calendar-rest-api)

The shared renderer covers the management preview, mobile preview and PDF, including a saved custom page. The calculation follows Shabbat Mevarchim for the next month, including Adar I and Adar II in leap years. The calendar skips the Shabbat before Tishrei. The change is client-side sheet content and keeps the existing OTA runtime compatible.

Checked exact source `91c0841a4f1569dfa4b5c63bd6bedf756be8bc5c`. TypeScript and all 74 targeted tests passed. Chrome measured the announcement within the header above the candle-lighting band for 34 Shabbat Mevarchim sheets. Peer approval and the normal tested dev release are pending. [Cloud verification](https://github.com/AGilai/kehilot/actions/runs/48293976567)
