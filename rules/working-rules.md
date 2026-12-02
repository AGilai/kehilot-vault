---
topic: Working rules (owner feedback to the team)
---
# Working rules

Standing rules from the owner, one line each. Date in front when known. Back to [[index]].

## Design and approval
- Every UI design goes through the Opus designer, for one look and feel.
- Every design goes to the owner for approval (frame screenshots) after the copy editor and before any dev build.
- Frames use the app's real figures and must match the quality of the earlier frames (P56 / P59b) before they are sent.
- 2.12: UI iterations go through a local :8100 build as the approval bed: quick rounds, one platform, no full tests until approved.
- 2.12: design before build; then a test of the owner's exact steps that fails on the current build; then the fix; send each round the moment it passes.
- 2.12: every frame goes into this vault too (designs/<topic>.md: preview, link, source path).
- 2.12: product rules of a feature are kept as one readable page in rules/ (e.g. [[rules/P163-card-editor-rules]]), updated with each decision.
- Simple fixed-format tools from known data, not general guess-everything wizards; sanity-check with real counts.
- 23.11: every screen that edits a designed box reuses the one shared box control, no parallel copy of its logic.
- 24.11: a message is either designed (box only) or text, with an explicit switch; never guess.

## Hebrew copy
- All Hebrew copy is reviewed by the copy-editor agent; settings need a sub-line / ⓘ.
- 13.11: write ב״ה as initials, never ברוך השם in full.
- 24.11: spell מנין (one yod), never מניין.
- 24.11: never write דמות / דמויות on screen; tree people and the avatar get other words.

## Testing and QA
- Every deploy gets the full standing QA checklist on dev, in both Neria communities, before reporting.
- Before saying "ready", open dev with real data and compare to the owner's settled decisions.
- 2.12: a UI test checks what the owner SEES (on screen, tappable at its place), not only that an element exists (the font list existed below the screen).
- Text fields: test with a composing keyboard (IME) and the owner's exact steps; expo in a worktree needs --clear.
- Dry runs on real data feed the app's real API shape, not a hand-made one.
- 30.11: all heavy test runs go to the 8-CPU runner (tools/*_tests_remote.sh); state it in every agent brief.
- Every dev data/config change goes to both Neria communities (24.11: 01M6P = נריה live, 01M5Y = נריה טסט).

## Shipping
- 25.11: ship each finished feature when it merges (two deploys a day, midday and late night); criticals any time.
- 25.11: report versions as 0.1.<deploy>; RELEASE bumps by hand (1.0 at go-live).
- Watch CI myself after every push; never ask the owner for CI screenshots.
- Dev data is real people's data now: no resets or destructive seeds without care; test data clearly invented.

## Bugs and reviews
- 23.11: standing approval to fix real bugs from reports and ship; change requests go to the board list "בקשות שינוי ממתינות לאסף"; every report is split into bug and change parts.
- 2.12: Noam's PRs get a code and design review; approve unless critical; always report all issues to the owner.
- After one failed round of about an hour on a device, get an independent Fable review; prefer designs verifiable off-device.
- For one-off imports: measure on the real file, fix the top mismatches directly, no endless rules.

## Sessions and process
- 2.12: keep a per-topic decisions log in this vault and quote past decisions when a topic reopens.
- The general session owns its side tasks end to end; the main session only merges / opens PRs.
- Owner's task stops are usually accidental: resume; never force-remove a stopped worktree with uncommitted work.
- 15.11: Flow-Mapper AWS work belongs to the General-actions session; engage only when it touches Kehilot deploys.
- When the owner goes to sleep: finish the overnight work, remove the idle-shutdown override, run the night procedure.
- The owner's pasted screenshots land as clip-*.png in the project directory.
