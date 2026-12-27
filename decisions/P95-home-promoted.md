---
topic: P95 מה חדש בקהילה
related: [[P106-home-wide]], [[P119-message-detail]]
---
# P95 מה חדש בקהילה — decisions
Design: [[designs/P95-home-promoted]]

| Date | Decision (owner) | Notes |
|---|---|---|
| 19.11 | "מה חדש" on PC: slow continuous bottom-to-top loop when it overflows, stops on hover; show messages opened while rotating | P106c approved |
| 19.11 | Phone "מה חדש" shows each message opened like the PC, collapsible (צמצום) |  |
| 21.12 | **PR #52 (Noam) + extension (owner):** Home promotions only for the channel's recipients (not readers such as gabbaim outside it). Owner: a gabbai outside e.g. the women's channel can't follow its traffic to promote → an appointed channel manager may promote (and stop) in their own channel; management still everywhere. Codex extends PR #52; we review, then deploy with owner OK. | owner |
| 27.12 | Owner: gabbai menu for Home-pinned messages is too hidden (only via the title). P210: visible ⋮ on pinned Home items + in the picture reader, management only, opens the same CardActions sheet. Owner delegated the frame approval to the CTO (small change) | designer working |
| 27.12 | P210 frame approved by CTO (owner delegation): ⋮ replaces the chevron on collapsed rows (management only); long press = second way in; in viewers the sheet renders inside the viewer modal (no modal-over-modal on iOS). Frame design/mockups/frames/P210-home-pinned-menu.html | approved, to build |
