# P173 — דף יומי in זמני היום

| Date | Decision | Who |
|---|---|---|
| 5.12 | **Daf yomi to the designer (owner ~22:30):** the day's daf ("דף יומי: <מסכת> <דף>") goes somewhere in **זמני היום**, as *external info* that isn't the community's (not a community time, not a shiur). Frame first, owner approves before any build | owner |
| 5.12 | **Later idea, not approved yet:** let each user reorder the home screen's parts for themselves (whoever wants the zmanim card scrolls a lot today). On the board as a CR | owner |
| 5.12 | Frame P173 draft 1 sent: options A (band at the card foot, also when closed; rec.) / B (summary + first row); on for everyone (rec.) vs picker. Awaiting approval. [[designs/P173-daf-yomi]] | designer |
| 5.12 | **Frame approved (owner ~22:00):** option A (a band at the foot of the זמני היום card, shown when the card is closed too), for everyone (no switch), the daf changes at midnight, not in the print nor on followed pages. Source: computed in the app from a fixed table of the 40 tractates (the standard Bavli cycle, anchor 5.1.2020 = ברכות ב׳), tested against hebcal.com values; no network, no new dependency (@hebcal/learning needs a @hebcal/core upgrade that would touch the zmanim) | owner + CTO |
