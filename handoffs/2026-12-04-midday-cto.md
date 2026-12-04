# Handoff — CTO, 4.12 midday
- Deployed 0.1.167 (PR28 Noam: spaces in saved-template details). QA 27/27.
- Deploy 0.1.168 running at shutdown time (main e58c9fb9): P163 steps 2–3 (ONE editor on web — templates + sheet box; roster-source option restored on web), family adults of a member family read as חבר/ת קהילה (owner 4.12), "זה גם השם העברי?" prompt (owner 4.12), community drag lock in Me sheet (report 01M9071P, device-unverified).
- If 0.1.168 failed: rerun tools/ship_dev.sh (plan stop → terraform apply, rerun).
- Lipschitz family data: wife must fill Hebrew names (or enable gabbai edit); not written by us. Owner may ask to copy everyday→Hebrew for 5 people.
- Open: unread-marking design, designed box for all (P168), two Save buttons on phone editor, P170/invites next week.
- **0.1.168 outcome (12:10):** build IS on dev (main e58c9fb9), QA 24/26; ship_dev stopped at qa-dev, so dev-deployed tag + DEPLOYS.md NOT moved (automatic iOS/Android release may not have fired). Two fails are QA-sheet staleness, not product: #12 "P84 editor save disabled" looks for the old editor's save (P163 save is an icon button; screenshot shows the P163 editor fine), #9 at נריה 390 click timeout after an item "left out this week by a gabbai". Next session: update the QA sheet checks 9/12 for P163, rerun qa, move the tag (or rerun ship_dev).
