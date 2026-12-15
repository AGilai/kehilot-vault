---
topic: P196 a richer avatar set
related: [[P124-avatar-gallery]]
---
# P196 richer avatars — decisions

| Date | Decision (owner) | Notes |
|---|---|---|
| 15.12 | Extend the avatar set: thinner faces and more variety so figures don't all look alike; a range of greys (black, dark grey, grey, light grey, white, maybe salt-and-pepper); more baldness options (קרחת). Sent to Fable (owner's ask) as frame P196, including a release plan for old apps. | owner ~19:40 |
| 15.12 | **Main point (owner): the mid-age gap.** At 50 the faces jump from a 20–30 look to an old man. Add mid-age steps (40s, 50s/60s) with believable markers (light lines, greying temples, thinning hair, reading glasses), never elderly. | owner ~19:50 |
| 15.12 | **Draft 1 rejected (owner):** "the avatars differ only by hair colour and a few grey lines; the faces are the same circle; they don't look older over the years. Try harder." Draft 2: redraw the head geometry (jaw, cheekbones, chin), make ageing change the structure (jaw, cheeks, lids, brows, nose/ears, hairline, neck, lips), and prove it with an ordering test (no hair, grayscale) and a gallery of 28 different people. | owner ~20:00 |
| 15.12 | **Draft 3: "much better" (owner).** For the woman there is a 10-year jump: 40 looks like 50, and so on. Draft 4: shift the women's ageing by one stop, with even steps; check the men for the same. | owner ~21:40 |
| 15.12 | **Approved (owner): draft 4, direction A** (today's style pushed: 8 head shapes, structural ageing on 6 stops 20–70, women one stop gentler, 5 expressions, hair mass by age). Also approved, all three recommendations: (1) age from the birth date when none was chosen (a chosen age wins); (2) a fixed neutral feature set by id for people who never chose; (3) a separate beard-colour row. Release: server first (tree_rules accepts the new keys), then one app release behind FIGURE_ART_V3 + FIGURE_GALLERY_V3; old apps draw today's art from the paired keys. | owner ~22:00 |
| 15.12 | **Merge approved (owner):** feat/p196-avatars merged to main (c13c04a8) with FIGURE_ART_V3 and FIGURE_GALLERY_V3 both off; the server part ships in the 16.12 midday deploy. Turning the switches on is a separate later step. | owner ~23:00 |
