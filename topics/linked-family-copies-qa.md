---
topic: Linked family copies, QA review and test plan
related: [[topics/linked-family-copies]], [[topics/shared-family-card-qa]] (fixtures, manual sheet, device checks reused)
status: QA lead 9.12 (Sonnet). Review of the 9.12 design. Nothing built, no code run, no data touched. Code facts from grep and reading `server/cloud/repo_families.py`, `repo_members.py`, `repo_family_admin.py`, `tree_rules.py`, `core/tree.py`, `tools/left_tag_check.py`.
---
# Linked family copies: QA review and test plan

Severity: **blocker** = fix the design before the owner approves a build; **should** = fix before the dev rollout; **nit** = wording or later. The old blockers B1-B7 are fairly retired by L4 (no id changes), as the design says in §7. The new design has **5 blockers**, all in the fan-out and reconcile logic, none in the read path.

---

## 0. Exit criteria (short form; full list in §4)

Dev rollout: blockers K1-K5 closed in the design; 0 failures in the automated suite on the runner (counts in §2); the 9 leak tests + contract test green; `link_check` IDENTICAL or every difference attributed to an approved fill; `--fanout` and `--reconcile` modes clean; +80 ms p95 measured on dev with 3 copies; kill-switch drill passed; manual sheet L1-L22 passes in 01M5Y.
Live: a clean dev week with nightly reconcile at 0 unrepaired and 0 report-only findings, a fresh `link_check` on the live snapshot (read-only), owner approval of every conflict and every high-impact fill.

## 1. Design review findings

### Blockers (5)

| # | Finding (checked against the code) | Why it matters | Fix |
|---|---|---|---|
| **K1** | **No per-person, per-copy state, so the nightly job resurrects people.** The map has only `at {k: pid}` and a whole-person `gone` tombstone. Three cases leave a person in one copy and not in another **on purpose**: (a) §3c "matched only": people only in A have `at {A}` and must never go to B; (b) a guarded remove: "stays, unlinked there" in B; (c) a split or leave: `_drop_from` (repo_families.py:492) runs `split_people` and **writes `people` directly, not via `update_people`**, so no hook fires and the figures vanish from A only; `split_items` does the same. The reconcile rule "missed add" cannot tell these from a failed fan-out, so it re-creates the person in A (the split son appears twice: in the father's tree and in his own family) or in B (the thin copy is completed against Q3). The opposite rule "missed remove" deletes in B what A lost by a split. | Silent duplicates and silent deletions, every night, in the one job nobody watches. | Give every `persons[plid].at[k]` a state: `pid` (linked), `'local'` (link-time unmatched, never fans out), `'kept'` (remove skipped, never re-added or re-removed), `'absent'` (left this copy by split/leave/drop: never re-added). A person added **after** the link is `pending` until all copies have it. Reconcile repairs only `pending` and `linked` states. The three direct writers (`_drop_from`, `split_items`, `_leave_unregistered`) call `links.mark_absent(k, pids)` in the same transaction or right after. Tests: T-state-1..5 (§2). |
| **K2** | **A fan-out add is not idempotent: the new person's pid in the target is unknown when the group is written.** Step 2 writes the group (new plid, `at {k}`), step 3 creates the person in k2 and `update_people` assigns the pid inside the write (`with_pids`, tree_rules.py:495, `new_id()`). Nothing in the step list writes `at[k2]` back. A crash or a lost group write after step 3 leaves a person in k2 with no map entry; the retry (nightly) falls to match-before-create, which is weak for twins, a placeholder name or missing births (`_births_agree` is true when either birth is missing, tree_rules.py:637) and creates a **duplicate**. | Duplicated children, the exact thing the owner's duplicates complaint was about. | Make the target pid deterministic: `pid = uuid5(plid, k2)`-style id in ULID shape (`ids.ID_RE`), set on the figure before the write (`with_pids` keeps an existing pid). Then an add is "pid already in k2 → update, else create"; no group write needed to be idempotent; `at[k2]` is filled by the same fan-out as a bonus. Test: add fan-out run twice, and run after killing it between the two writes: 1 person. |
| **K3** | **Kill switch "off" loses edits when it is turned back on.** Off = "saves as today", i.e. no stamps are written. When the switch returns, an edit made in A during the off period has no stamp, while an older B edit has one; the nightly "value from the stamped copy" **reverts A's newer edit** to B's older value. The unstamped-difference case is "report only", so edits with no stamp are never repaired either. The same happens whenever the stamp write fails after its 3 tries (L5 says the request still succeeds). | Data loss on the two paths the design calls safe: the emergency stop and the best-effort write. | Stamp on the F# itself in the **same** `update_item` as the save (`SET linkEditAt = :nowMs` when the origin is family/gabbai and `linkGroup` is set): one write, no extra call, no retries, works with the switch off. Reconcile uses it as the stamp fallback and never reverts a copy whose `linkEditAt` is newer than the group stamp or newer than `SYS#LINKS.offSince`. Kill switch stores `offSince`; on turn-on the first reconcile run is dry-run only and reports. Tests: K-sw-1..6. |
| **K4** | **Non-`update_people` writers change the people of a linked copy without the hook, and one family write path is not covered at all.** The design says 3 write points. Grep of `F#` writers shows more writers of `people`: `claim_items` (userId, pidAliases, gabbai tags move, phone switches), `split_items`, `_drop_from`, `_leave_unregistered`, `prune_family` (strips `userId`, **lazy, runs on reads**), `unlink` (divorce, repo_families.py:~700: the leaver gets a **copy of the people with the same pids**), `link` (couple merge, repo_families.py:562), `attach_figure`, `own_card` (adds a spouse figure via `claim_items`, a structure **add that is never fanned**), `merge_families`/`restore_merged_families`, `set_figure_name` (stop-gap), `core/tree.set_ill` (through `update_people`, empty diff). Effects: `own_card` adds a spouse in A, B never gets him (nightly adds him: ok only if K1 is fixed); `unlink` leaves B's two-adult copy linked to the **old** A family, so the ex-spouse's later edits in A-old flow into the copy the leaver also reads in B, and the leaver's new A family (same pids) is a same-community duplicate of a group member; `prune_family` is a read-path writer, so the L8 detach has to run on reads too. | Divorce and "spouse leaves" are the real-life cases and are exactly the ones not designed; the L8 detach trigger is incomplete. | Add a table to the design: writer, fan-out (yes/no/state mark), detach check (yes/no). Rules: `own_card`/`attach_figure` call `links.after_save` with a synthetic diff (add); `unlink` detaches **both** resulting A families and puts the pair in the link-report for a manual re-link; `link` detaches the moved family **inside** the merge transaction, not before; `prune_family`, `_drop_from`, `_leave_unregistered`, `unregister_orphans` all call `links.check_detach(k, family)` (one place, idempotent). A grep-based test fails when a new `SET people`/`'people':` appears outside an allowed list (see T-grep). |
| **K5** | **A same-field race can overwrite the winner's own saved value in the winner's copy for hours** (not just "worst case the next night" for the loser). Sequence: A saves X (stamp tA), B saves Y (tB > tA, B's F# already written), A's step 3 runs last and writes X into B (it read the group in step 2, before B's stamp existed). B's fan-out then writes Y into A. Result A=Y, B=X: the person who saved last sees his own value replaced. The design checks the stamp "while newest" but on a snapshot taken before the target write, with no condition on the target write. | The "last write wins" promise breaks in the most visible place: your own screen. | The target write must be conditional on the group still saying "this stamp is the newest" (re-read the group in the retry loop of `update_people` for k2, or `TransactWriteItems` with a `ConditionCheck` on `persons.<plid>.f.<field>`). One extra GetItem per target. Tests: T-race-1..6 (interleavings driven by a fake clock and a hook between steps). |

### Should (12)

| # | Finding | Fix |
|---|---|---|
| S1 | **Group stamps are written read-modify-write with 3 tries on a whole-group `version`.** Two saves in two copies of one family conflict often; a lost one loses its stamps (see K3). | Per-field nested `SET persons.#p.f.#field = :s` without a version check (stamps are monotonic per writer), conditional `attribute_not_exists(persons.#p)` only on adds. Keep the version for structure ops (detach, copies map). |
| S2 | **Match-before-create fills high-impact fields with no approval.** Link time requires explicit approval for `deceased`/`death`/`noKaddish` fills (§3c), but the live fan-out "links an unlinked high match and fills it". A wrong match (same name, gender, anchor; births missing) could mark a living person deceased in B or silence a yahrzeit. | In fan-out match-before-create fill only low-impact empty fields; `deceased`, `death`, `noKaddish`, `barMitzvah` of a matched person go to the report. Matching needs a **1:1 assignment** and "ambiguous (2 candidates) = none, reported", written into §3c. |
| S3 | **Phone fans out and bypasses the "a number that changed starts off" rule.** `put_family_people` and routes_tree.py:28/88 reset `phoneToKehila` when the phone changes. A fanned `phone` leaves B's `phoneToKehila: true` standing, so B's Kehila now sees a number the family switched on for the old one. Q4 text ("gabbaim of every community see the number") also contradicts `phoneToKehila` being the family's per-community choice for a registered family (people_view.py:289, community/views.py:93). | Apply the same reset in the fan-out when the phone changes in k2; Q4 wording: "the number is copied; who sees it is each community's own switch". Leak test L9b. |
| S4 | **Per-membership `linkPending` can leak.** `M#.linkPending` says "this account has another family elsewhere". If any members list, directory row or gabbai view returns the whole `M#`, it leaks the existence of another community. | Add `linkPending` to the contract-test forbidden keys and to the member-view whitelist test; keep it off every output (it is read by the account's own `link-proposal` only). |
| S5 | **Link proposal endpoint.** `GET …/family/link-proposal` and `POST …/family/link`: (a) must authorise "caller is an adult of the family *and* has `linkPending`" server-side, (b) tokens must be bound to (userId, version) and fail for any other account (a replayed token from a different account is 403, not applied), (c) a body that names pids/plids outside the caller's own two copies is 400, (d) "people only in your family" shows the caller **their own** other family only, never a third copy, (e) a pending proposal must go stale when either copy's version changes (409, reload), (f) response timing/size must not depend on how many communities the family is in. | Tests P-1..P-10 (§2). |
| S6 | **Clone in `_ensure_family` is lazy and runs on GET paths** (`routes_tree.py:41`, `routes_families.py:58`, importer, gabbai community creation `core/kehilot.py:83`). (a) Two concurrent first touches in B and C of an account whose source A copy is **not yet linked** each create a group id: one source `SET linkGroup` loses the version check and falls back to "today's empty family, reported". The member then sees an **empty family**, permanent because the membership now has a familyId and nothing clones again. (b) The source `SET linkGroup` must not bump the source `version` (an open editor in A would 409 for nothing) or must be justified. (c) When the spouse joined B first (B copy exists, adults `[u2]`, in the group), the later join of u1 must claim, not clone: needs the group lookup before the create. (d) The fallback to an empty family should be "retry once from the group", and the nightly job should attach a **one-adult empty** family of a linked account to its group (a report, not silent). | Tests C-1..C-10. |
| S7 | **Detach rule L8 needs the exact definition and a trigger list.** "Shares a live adult account with another copy": live = membership still adult **and** `familyId` equals this copy (`live_adults`). Case not covered: two copies share u2, but u2's membership in B was demoted to listener. Detach triggers must include every row of K4. Two copies in one community (unlink, link) must be a detach, not a report. | Table of 12 detach cases in §2 (D-1..D-12). |
| S8 | **Fan-out into a family that holds a stale editor.** A target write bumps k2's `version`; the open editor in k2 gets 409 on its next save (design accepts). With a **debounced mobile editor or offline queue** (device check D5 from the old plan) a user in B who types a name for a minute gets a 409 every time A's household edits something unrelated. | Measure on the real client: count 409 per 100 saves in a 3-copy family in the dev week; if > 3 %, make the client auto-merge the 409 by field (the diff is already pure) or skip bumping `version` for a fan-out of fields the editor does not hold. |
| S9 | **Latency estimate omits the hooks.** +40-80 ms assumes the writes; step 4 per target is `sync_member_names` (1 GetItem + 1 Update per account figure), `run_tree_saved_hook` (misheberach and community hooks), `date_reminders.sync_family` (`live_adults` batch + `sync` per adult who used the board). With 2 targets this is easily 150-300 ms serial in the request. | Gate: +80 ms p95 measured on dev with 3 copies and a reminders user; if not met, run targets in a thread pool and move step 4 hooks after the response (best effort, as today's `tree_saved`). Perf tests PF-1..6. |
| S10 | **Reconcile alarm and growth.** Report-only findings alarm only after "two nights running": a corrupt family is visible two days. `persons` never forgets tombstones and stamps (an item that only grows; the 90-person tree x 3 copies x 16 stamps is already ~60-80 KB). | Alarm on any repair count > N and on item size > 250 KB; prune tombstones and stamps older than 60 days when the nightly run converged. Backup items need a TTL attribute (`expiresAt`) because DynamoDB TTL is the only thing that will delete `LINKBAK#` after 30 days; say which attribute the table's TTL uses. |
| S11 | **`link_check` coverage is incomplete.** Missing from the compared list: mazal tov targets, event-form audiences, invitations/`IVS#F#..#pid` targets, donation/AL references by pid, Shabbat/week print data, `member_tree` view, export. It also compares *outputs*, but the main risk is **non-linked bytes changing**. | Add an invariant stage: for each figure, every key outside `LINKED_FIELDS` is byte-equal before/after (gabbai block, userId, pid, importKey, phoneToKehila, ill, pidAliases); F# other attributes equal except `linkGroup`, `version`, `updatedAt`; `M#` equal. Add `--reconcile` mode (reconcile twice: second run 0 writes) and `--detach` mode (unlink then compare to before = IDENTICAL). |
| S12 | **Gabbai-with-consent write (Q2) path through `put_family_people`**: `update_people` is inside it, so `after_save` fires there with origin gabbai; the `stamp_gabbai_edit` after it writes `gabbaiEditedAt` to the source only (correct). But a gabbai's tree PUT is a **whole-tree replace**: the pure diff must treat "same value" as no-op, and personal-fields-only means a gabbai's structure add/remove in A never reaches B while his **relation/of change** (structure) also stays local. Define which diff parts a gabbai origin keeps and test the combination (name + new child in one PUT). | Tests G-1..G-5. |

### Nits (6)
- N1: L2 deviates from the owner's sketch (no `personLinkId` on figures). Fine, but note it for the owner in one line: "the person map lives in the group item; figures carry no key". Also means a `pid` alone no longer says "same person elsewhere"; all tooling must go through the group.
- N2: `LINKED_FIELDS` table test: also fail when a key is in two classes (copied and community).
- N3: `ill` (Q1) agree: not copied. Add: **clearing** `ill` when the person is copied as `deceased` happens in B through B's own hook; test it.
- N4: Actor `link` in B's audit view: confirm the audit screen shows "שינוי מקהילה אחרת" with no community name (else it leaks which community).
- N5: Group id and `copies` map must never be derived from a visible id; use a random ULID (fine as written), and the `link-report` output must print the groups with the same opaque numbering across runs (stable, for the decisions file).
- N6: "Never published to gabbai but the figure `figure` (avatar)" is copied: size. Check the avatar JSON size cap so a 4 KB avatar x 90 people x 3 copies stays inside the 300 KB tree cap in every copy (fan-out skip must report, S10 of the old plan).

### Answers to the lead's checklist (one line each)
- **Fan-out hook idempotence:** field writes are idempotent; adds are not (K2); removes are idempotent only with states (K1); the k2 hooks (`tree_saved`, `date_reminders.sync_family`) must each be run twice in a test (old S6).
- **Match-before-create and guarded removes:** matching needs 1:1 assignment, ambiguity = none, fills limited (S2); guard list must add `importKey`, `pidAliases` set by a claim, `ill`, descendants; references in other records (AL donations, seats are family level, reminders, MS) behave as today's own remove via the hook (parity test).
- **Stamp rule under races:** K5 and S1; Lambda clocks skew by tens of ms, so ties and "stamp newer by < 1 s" need a rule (higher `k` wins, then nightly settles) and a test with a skewed clock.
- **Clone in `_ensure_family`:** S6.
- **Link proposal endpoint:** S5, S4.
- **Detach rule cases:** S7, K4, §2 D-1..D-12.
- **Kill switch:** K3 (data loss on re-enable); also the 30 s cache means each warm Lambda flips up to 30 s apart (test: both states observed in one burst, no crash, no half fan-out).
- **link_check coverage:** S11.
- **3 write points covering every path:** no, K4 lists the other writers.

---

## 2. Test plan by layer

Style: unittest classes under `server/tests/cloud/links/` (moto via `helpers.make_table`, like `test_family_claim.py`, `test_member_name_sync.py`, `test_tree_pids.py`), tool tests like `test_community_migrate_tool.py` and the `left_tag_check` pattern. **Heavy runs only on the runner**: `bash tools/server_tests_remote.sh <out>` and `bash tools/npm_tests_remote.sh <out>`; locally only the single new module. Every agent brief states this. All fixtures synthetic (§3).

### 2.1 Unit, `links.py` (pure, no DB): 56
| Group | Tests |
|---|---|
| Field split table: every key of `PERSON_KEYS`, `SERVER_KEYS`, `GABBAI_KEYS`, `FAMILY` attributes has exactly one owner (a new key without owner fails); `ill` and `phoneToKehila` never copied; `gender` only when empty; deceased/noKaddish classed high-impact | 5 |
| Diff: single field, many fields, add, remove, relation/`of` change, no-op, same-value PUT (whole-tree replace), clear-to-empty, nested `barMitzvah`, order independence | 10 |
| Ops apply: add with mapped anchor, anchor not linked (skipped, reported), match-before-create, guarded remove x5 (userId, gabbai block, importKey, descendants, `ill`), validation failure drops structure but keeps fields, `check_names` guard, deterministic pid (K2), apply twice = once | 10 |
| Matching levels: certain, high, medium, none, ambiguous (2 candidates), 1:1 assignment, niqqud/geresh, nickname only, partial birth, gender mismatch, anchor mismatch, renamed one side | 12 |
| Stamps: newer wins, equal ms tie-break, older loses, stale snapshot, per-field independence, `linkEditAt` fallback (K3), skewed clock, pruning | 8 |
| Person states: linked, local, kept, absent, pending, transitions, reconcile action per state (K1) | 5 |
| Grouping (`link-report` rules): adult accounts only, chain, same-community pair, disagreeing self/spouse, spouse on another account, stable group id | 6 |

### 2.2 Server integration, moto: 125
One test per write path of §4 plus K4, then events, races, permissions.

| Area | Tests |
|---|---|
| `update_people` (family save): field reaches 2 copies, stamps, hooks run in k2, `sync_member_names`, `set_profile_names`, no `gabbaiEditedAt` in k2, origin fanout/reconcile never re-fans | 6 |
| `update_children`, picsug avatar, `add_invited_figure` | 4 |
| `_edit_family` (contact, consent, directory, gabbai layer): empty diff, B untouched, `set_ill` empty diff, `set_family_gabbai` empty diff, tags unchanged in B | 5 |
| Gabbai with consent (Q2): personal fields fan out, structure stays local, name + new child in one PUT, consent off = 409, `gabbaiEditedAt` source only | 5 |
| Other writers (K4): `own_card` add, `attach_figure`, `claim_items` (no fan-out, claim into a cloned figure), `split_items` (marks absent), `_drop_from`, `_leave_unregistered`, `prune_family` on read, `unlink` (divorce), `link` (couple merge), `merge_families`, delete by gabbai, account deletion | 18 |
| Detach table D-1..D-12: last adult leaves A; one spouse leaves A; both leave; demoted to listener; account deleted; family unlink; couple link; split of son; gabbai delete; group falls below 2; re-join after detach (new clone); two copies in one community | 12 |
| Clone in `_ensure_family` C-1..C-10: first join, third community, two concurrent joins (S6a), spouse joined first (claim, not clone), several unlinked sources (kehilotOrder, report), txn failure fallback + retry, gabbai creates a community, GET-triggered, P153 mail invite card, source `version` not bumped | 10 |
| Link proposal/settle P-1..P-10: only the account, token replay by another account, foreign pid in body, stale version 409, idempotent POST, `linkPending` cleared, B gabbai blocks stay, never settled = stop-gap names, no community id/name in the body, linkPending in no list | 10 |
| Idempotence: add twice, add after kill between the two writes (K2), remove twice, kept stays kept, hook twice, nightly twice = 0 writes, `pending` repaired once | 6 |
| Races T-race-1..6: same field two copies (K5), different fields, add + edit, remove + edit, stale editor 409, stamp write lost (K3) | 6 |
| Guards and parity: each guard reason, removal parity with an own removal (reminder, MS heart, donation record, invitation target behave as today) | 5 |
| Kill switch K-sw-1..6: off = no fan-out, stamps kept (K3), on again + reconcile dry-run, cache 30 s two states in one burst, off = nightly read-only, `offSince` honoured | 6 |
| Leak: 9 tests (gabbai of A, family also in B: GET family, admin tree, list, directory, `member_tree`, 409 body, aliyot report, export, audit view) | 9 |
| Leak contract over the whole route suite: no `linkGroup`, `LINK#`, `plid`, `LINKBAK`, `linkPending`, `linkEditAt`, `groupId`, foreign k/familyId | 1 |
| Leak extras: phone switch reset on fanned phone (S3), B's gabbai sees phone only per B's switch | 2 |
| Reconcile repairs and reports: differing field per stamp, unstamped (fallback), missed add, missed remove, per state (K1), detach, dangling pointer, dangling entry, report-only cases x4 (two in one community, pid in two plids, validation failure, no stamp), dry-run writes nothing, off = read-only, counts/ids-only logs | 14 |
| Old client: today's PUT shape with `version` only, 409 recovery, invite accept | 3 |
| Grep guard T-grep: no `SET people`/`'people':` writer outside the allowed list | 1 |

Whole-suite gate (not counted): the existing server suites (`test_families`, `test_family_claim`, `test_member_name_sync`, `test_name_unify`, `test_tree*`, aliyot, community, misheberach, invitations) pass once with `links` code present and the switch **on**, and once **off**. The old stop-gap tests stay until `propagate_names` is removed.

### 2.3 Tool tests: 39
| Tool | Tests |
|---|---|
| `link-report` (read-only): byte-equal DB before/after, groups/conflicts/fills/high-impact lists, chains and same-community pairs reported not grouped, stable numbering across runs, output has ids/counts/field names only (grep for Hebrew letters, phones, emails), medium listed | 8 |
| `link-apply`: dry-run default, one group per transaction, rerun skips linked, only approved conflicts applied, high-impact fill without approval refused, crash in the middle then rerun converges, backup written with TTL, 01M6P refused unless `--allow-live` | 10 |
| `link-unlink`: pointers only, `--restore` for untouched copies, touched copies listed, idempotent, group deleted, backup kept, restore twice | 7 |
| `link-reconcile` CLI: dry-run default, `--apply`, same code as the job, honours kill switch | 4 |
| Output hygiene (all four tools): ids and counts only | 2 |
| `link_check.py` itself: IDENTICAL case, one attributed difference, one unattributed difference, dangling ref, non-linked byte change, `--fanout` pass/fail, `--reconcile` idempotence, ids-only output | 8 |

### 2.4 `tools/link_check.py` (before/after proof, `left_tag_check` pattern)
Read-only snapshot **once** of every `K#` partition in the groups, the group items, the memberships and profiles; each worker runs on an in-memory moto copy with a fixed clock. Modes: `before` (stored data), `after` (copy after `link-apply`), `--fanout` (a scripted save of every linked field and every structure op in each copy; every other copy equals the source on `LINKED_FIELDS`, nothing else changed), `--reconcile` (run twice, second 0 writes), `--detach` (apply then unlink = before). Compared per community, must be IDENTICAL unless attributed to an approved fill: aliyot report (next 4 Shabbatot x dorB x simcha + coming cards), community list rows, members list/counts/`member_ids`, directory/phone list, Mi Sheberach owners and hearts, date reminders, **plus** mazal tov targets, event-form audiences, invitation targets, AL/donation refs, Shabbat/week print data, `member_tree`, export. **Invariant stage** (S11): non-linked keys byte-equal. Prints IDENTICAL or ids and counts only. 01M6P never written (copy only). Run on dev data (both נריה communities) and on a fresh snapshot before live.

### 2.5 Performance: 6
| # | Budget |
|---|---|
| PF-1 | Unlinked save: 0 extra calls (counter on the boto client) |
| PF-2 | Linked save, 3 copies: calls counted (≤ 1 group Get + stamps + per target ≤ 4 calls before hooks), p95 **≤ today + 80 ms** on dev, 20 runs before/after, with a reminders user (S9) |
| PF-3 | Read paths unchanged: list, aliyot report, `family_of`, `member_tree` call counts identical to main |
| PF-4 | Nightly reconcile at 165 families / 40 groups under 2 minutes, bounded memory, within the jobs Lambda timeout |
| PF-5 | Group item size: 90 people x 3 copies with all stamps < 120 KB; after pruning stays flat over 100 simulated nightly runs |
| PF-6 | Fan-out of a cap-breaking add (`MAX_CHILDREN`, 300 KB) skipped and reported, copy not corrupted |

### 2.6 Client and web: 14
`npm_tests_remote.sh` for unit, Playwright on the dev web build via `~/tools/qa-browser` for screens.
- Link proposal screen (the only new UI): list of differing people ("כאן"/"במשפחה שלך"), choice per conflict, "only here / only there" rows, save, stale 409 reload, empty state, RTL, no community name anywhere, long names wrap: 7
- Types/contract: join and claim responses with `linkPending`, proposal and settle bodies, old client ignores unknown keys: 3
- Hebrew copy of the proposal screen reviewed by the copy-editor; consent screen line "שינויים יופיעו בכל הקהילות של המשפחה" (Q2): 2
- Web (PC) layout of the proposal as its own design (not a stretched phone screen), no console errors: 2

### 2.7 Manual QA sheet on dev (both communities, standing checklist after each deploy)
Dev: **01M5Y נריה טסט** (writes ok) and **01M6P נריה** (live: **read-only**: open and look, no saves, no gabbai writes, no pushes). Every change made in 01M5Y is re-opened in 01M6P as a read check only. Test accounts and families are the fixtures of §3 built in 01M5Y plus a second test community; real members' data is never printed or copied into notes.

| # | Check | Pass |
|---|---|---|
| L1 | Member in two communities: edit a birth date in A; B shows it within seconds; reload both | |
| L2 | Two accounts of one family edit **different** fields at once in A and B: both changes in both | |
| L3 | Same field in A then B: the later value everywhere; each person sees his own last value on his own screen | |
| L4 | Add a child in A: appears in B and C with the right parent; add the same child again by hand in B first: no duplicate | |
| L5 | Remove a child in A: gone in B; remove a child that B's gabbai tagged: stays in B, no error in A | |
| L6 | Change `directory`, contact, consent, tags in A only: B unchanged | |
| L7 | Gabbai of A (consent on) edits a name: member and B see it; adds a child: B does not | |
| L8 | Gabbai of A opens a linked family: no sign of B in screen, export, error toast, audit view | |
| L9 | Join a second community with an existing account: family is cloned (no empty family), no gabbai fields copied | |
| L10 | Spouse joins B after the first spouse: no second family, his figure claimed | |
| L11 | Claim a gabbai card with an existing family elsewhere: proposal screen, conflicts, save; B gabbai blocks stay; leave it unsettled and check nothing is linked | |
| L12 | Spouse leaves A (still in B): A keeps the family, link rule per the detach table; edits in A still reach B only if a shared adult remains | |
| L13 | Delete account of a member in 2 communities: each community keeps its family, no fork, link gone | |
| L14 | Married son splits out in A: not copied; B unchanged; no duplicate son after the next nightly run | |
| L15 | Divorce (unlink) in A: both A families detached; B copy unchanged; edits no longer cross | |
| L16 | Aliyot next Shabbat, a recorded donation, yahrzeit appears once; Mi Sheberach heart; mazal tov; date reminder; seats; event-form audience: for a linked family | |
| L17 | Phone: change a number in A where B's switch was on: B's switch is off now | |
| L18 | Type a name with a composing keyboard (owner's exact steps) in A, read in B; no 409 loop on an open editor in B | |
| L19 | Kill switch off in dev: save in A does not reach B; on again: nightly dry-run reports, does not revert | |
| L20 | Print (Shabbat sheet, week print) of a linked family | |
| L21 | Old app build opens, edits and saves a linked family | |
| L22 | Nightly reconcile run on dev: counts only, 0 repairs, 0 reports after the sheet above | |

Devices (owner's Samsung Android beta, iOS TestFlight via Noam's lane, desktop web): D1 list and card open; D2 edit and save a figure, see it in the second community; D3 join a second community (clone, no empty family); D4 link proposal screen end to end; D5 offline then reconnect (queued save meets a fan-out `version` bump: 409 handled, counted per S8); D6 old app version after the deploy; D7 print/screenshot path unchanged. Each on Android beta and web; iOS only D1, D2, D6.

---

## 3. Fixtures (invented names only; `server/tests/cloud/links/fixtures.py`, also loaded into moto for `link_check`)

Invented first names (אברהם, רחל, דוד, מיכל, יוסף, שרה), surnames נבון, אלון, ברק; phones from a reserved fake range; no real member data; `link_check` snapshots of real dev data stay in memory/`/tmp`, never committed, ids and counts only.

| # | Fixture | Covers |
|---|---|---|
| X1 | **Owner-like family "נבון"**: couple (accounts uA, uB) in K1, K2, K3 with **22 / 21 / 5** figures; K3 is thin (couple + 3 kids); in-tree ids collide across copies | matching high/medium, fills, thin copy not completed (Q3), group of 3 |
| X2 | **Spouse on another account**: husband uA in K1+K2, wife uC with her own F# in K1 and K2 (two households, one marriage) | grouping rule, disagreeing self/spouse, spouse-joined-first claim (C-3) |
| X3 | **Married son split**: parent copies in K1+K2; son claimed out in K1 with wife and 2 kids; one kid exists in K2's copy only | `split_items`, `absent` state (K1), no resurrection |
| X4 | **Thin copy**: K3 has the couple and 2 of 6 children; one of those two is a placeholder with no birth | matched-only, `local` state, ambiguous match |
| X5 | **Conflicting values**: father's tribe differs, 2 children's births differ, nickname differs; one `surname` empty on one side | report conflicts, decisions file, no silent winner |
| X6 | **Deceased fill**: father alive in K1, `deceased` in K2 and K3; `noKaddish` true in one | high-impact fills need explicit approval; match-before-create refuses to fill (S2) |
| X7 | **Same-community duplicate**: two F# in K1 with the same adults | reported, not grouped; `two copies in one community` |
| X8 | **Chain**: u1 in X, u1+u2 in Y, u2 in Z | not grouped |
| X9 | **Guarded removes**: child with a gabbai tag in K2, child holding a `userId` in K2 (grown-up child account), child with `importKey`, child with descendants | each guard reason |
| X10 | **Twins**: two same-name, same-gender kids with no births | ambiguous match = none |
| X11 | **Divorce**: couple in K1+K2, `unlink` in K1 | K4 `unlink`, both families detached |
| X12 | **Phone switch**: child phone with `phoneToKehila` true in K1, off in K2; a changed phone | S3 |
| X13 | **Large family**: 20 x 20 with long notes near 300 KB in K1, 90 people | PF-5/6, cap-breaking add skipped |
| X14 | **Chain in time**: join B, then C, spouse joins B later, A's source later edited | clone order, group growth (C-1..C-10) |
| X15 | **References**: AL service, donation `DON#..#pid`, reminder, mazal tov, form target, invitation personId, MS heart on a person that fan-out removes or fills | removal parity, link_check dangling refs |
| X16 | **Old-shape payloads**: tree PUT as today's client sends it | old-client tests |
| X17 | **Pending claim**: gabbai card in B (unregistered, tags, importKey) claimed by an account with a family in A | proposal/settle, `linkPending` |
| X18 | **Dangling**: group with a copy whose F# was deleted; group of 1; pointer to a missing group | reconcile repairs |

---

## 4. Exit criteria

### Dev rollout (gate before `link-apply` on dev and before the fan-out switch is on for dev)
1. K1-K5 closed in the design (owner sees the person-state table and the writers table); S1-S12 closed or consciously accepted by the owner with a line in the decisions file.
2. Owner answered Q1-Q4; this QA's opinion: Q1 agree (not copied), Q2 agree (personal only, consent text), Q3 agree (matched only), Q4 **amend wording** (S3).
3. Automated suite (§2: 56 unit + 125 server + 39 tool + 6 perf + 14 client = 240) 100 % green on the runner, and the existing server suites pass twice (switch on and off).
4. Leak tests (9 + contract + 2 extras): 0 failures.
5. `link-report` reviewed with the owner: every conflict and every high-impact fill has a decision; unresolved groups not applied; medium matches listed.
6. `link_check` on dev data (both נריה communities, 01M6P as copy): IDENTICAL or every difference attributed to an approved fill; invariant stage 0 non-linked changes; `--fanout`, `--reconcile`, `--detach` pass.
7. Performance: PF-1..PF-6 within budget on the runner and one measured dev run (+80 ms p95).
8. Kill-switch drill on dev: off, edit, on, nightly dry-run: no reverted edit.
9. Old-client smoke test passes.
10. Manual sheet L1-L22 and devices D1-D7 pass in 01M5Y, with 01M6P checked read-only.

### Live (after a clean dev week)
1. 0 open critical or major bugs from the dev week; nightly reconcile ran every night with **0 repairs, 0 report-only findings** for the last 3 nights; `link_fanout_failed` at 0 on dev.
2. 409 rate on linked editors measured (S8) and acceptable.
3. Fresh `link-report` and `link_check` on a live snapshot (read-only), reviewed with the owner; 5 accounts today, so each group is looked at by name with the owner (his own screen, not in notes).
4. PITR confirmed on; `LINKBAK#` TTL attribute confirmed; unlink + restore rehearsed on a **copy** of live.
5. Fan-out switch **off** at the apply, applied one group at a time, switch on after the first group is checked on screen; alarm wired (repairs, item size, `link_fanout_failed`).
6. Window outside Shabbat; owner present or delegated in writing; 01M6P written only by the real `link-apply --apply` after the owner's yes.
7. The stop-gap (`propagate_names`, `copy_name`, `set_figure_name`, `unify_names`) is removed only after all duplicates are linked or reported and a week of clean nights.

---

## 5. Top 5 risks

1. **Nightly reconcile resurrecting or deleting people (K1).** The job is the safety net and also the biggest writer; one wrong rule duplicates children or removes them every night for every linked family. Mitigation: person states, `--reconcile` idempotence in `link_check`, dry-run first, alarm on repair counts.
2. **Non-idempotent adds and lost stamps causing duplicates and reverted edits (K2, K3, S1).** Visible to the family, not to counts.
3. **Divorce, leave and split not designed (K4, S7).** The real-life cases the owner will meet first, and they cross the L8 detach rule in ways a unit test of the rule alone will not.
4. **Cross-community leak (S4, S5, S3).** Fewer surfaces than the shared card, but the phone switch, `linkPending`, the proposal endpoint and the audit actor are each one forgotten key from showing a gabbai another community.
5. **Wrong matches and latency (S2, S9).** A wrong "high" match is seen only by the family; synchronous fan-out with hooks may cost much more than the +80 ms budget and be felt on every save of a linked family.

## Test count summary
Unit 56; server integration 125 (incl. 9 leak + contract); tool tests 39 (incl. 8 for `link_check` itself); performance 6; client/web 14. **Automated total: 240.** Manual L1-L22, devices D1-D7. Fixtures X1-X18. Not run: nothing was built or executed for this review.
