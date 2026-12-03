---
topic: City search (daily times, minyan finder)
---
# City search — decisions

| Date | Decision | Notes |
|---|---|---|
| 1.12 | Small Israeli places found in Hebrew via a bundled GeoNames table (פדואל) | fix/city-search-small-places 2b805483 |
| 3.12 | Gap: GeoNames lacks some places (שילה); 231 of 1,317 CBS localities not found. **Complete the bundled table from the CBS list (names) + OpenStreetMap (coordinates)**, with a test that every CBS locality (except tribes) is found; times from the row's coordinates. Google Places rejected (cost, key, sends users' searches to Google). | owner asked 3.12 ~12:20; bug-fix autonomy; fix/il-places-complete |
| 3.12 | **Extensive search approved (design approved by the owner):** a fixed last row "לא מצאתם? חיפוש מורחב" at ≥3 letters, automatic when nothing is found → Amazon Location (Storage index, localities only, per-user daily limit); the picked locality is **saved as a shared learned place**, so later searches find it locally | owner ~12:40 |
| 3.12 | **Both languages:** table rows get English names (CBS English name, OSM name:en, GeoNames ascii); English queries search the table too (today they don't: "Shilo" fails in English as well) | owner asked; CTO |
| 3.12 | Built (fix/il-places-complete, merged): 1,285 of 1,292 CBS localities found (Hebrew + English); 7 new ones have no open position (אתגר, נזר שומרון, לח"י, כנפי שחר, עין ייט"ב, סחלב, שירה) → left to the extensive search; Wikidata (CC0, by CBS code) added as a check source (fixed 14 wrong matches) — CTO; real Amazon call verified for שילה/Shilo | for tonight's deploy |
| 3.12 | Wording: the place search says **"יישוב"** everywhere (not "עיר"); abroad wording decided by the copy editor | owner ~13:30 |
