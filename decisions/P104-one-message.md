---
topic: P104 הודעה אחת, עיצוב אחד
related: [[P103-mazaltov-compose]], [[P84-marking]], [[P163-card-editor]]
---
# P104 הודעה אחת, עיצוב אחד — decisions
Design: [[designs/P104-one-message]]

| Date | Decision (owner) | Notes |
|---|---|---|
| 18.11 | Fable review GO-WITH-CHANGES, must-changes 1-6 accepted | CTO |
| 18.11 | Editing: box field drawn plain while focused, formats when not focused (IME ruling) |  |
| 18.11 | Icon must not force the first line to wrap: beside at full size, shrink to 75%, then above centred | owner round 1 |
| 18.11 | A designed message defaults to Home = designed box and sheet on; plain message keeps "שורה רגילה" | replaces the earlier default |
| 18.11 | Designed box on Home has a chevron; the row opens the plain message in הודעות where members reply |  |
| 18.11 | Any viewer can collapse the designed box to the plain row; in-memory per app run |  |
| 24.11 | A message is either designed (box only) or text; never guess | feedback-designed-or-text |
