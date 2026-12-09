---
topic: Linked family copies (each community keeps its own copy; a link map keeps them the same)
related: [[topics/shared-family-card]] (superseded; §1 field split and §3c matching reused), [[topics/shared-family-card-qa]], [[decisions/architecture]]
status: Architect (Opus) 9.12, revised after QA (§10). Design only, nothing built. Owner review: Q1–Q5.
---
# Linked family copies — design

Owner 9.12: linked copies instead of one shared card. Every community keeps its own `K#<k> | F#<familyId>` exactly as today; nothing on the read path changes. A small link item records which copies are the same family and which figures are the same person. On save the server copies the personal fields and the structure to the other copies; community fields are never copied. A nightly job repairs a copy that missed an update. Replaces the name stop-gap (`repo_members.propagate_names` / `copy_name` / `set_figure_name`). Scale (dev 9.12): 5 of 31 accounts with a family have it in 2+ communities.

## 0. Decisions

| # | Decision | Why |
|---|---|---|
| L1 | One link item per family group: `LINK#<groupId> \| GROUP` with `copies {k: familyId}`, `persons {plid: {at {k: pid}, f {field: [atMs, k]}}}`, `accounts`, `version`, timestamps. | The key-value map the owner asked for; one item = one read. |
| L2 | Pointer: each linked `F#` gets `linkGroup`. **Figures get no new key**; the person map lives only in the group item, keyed by each copy's own pid. | A figure key would have to be carried through carry_server_fields, split, merge, validation and every whole-figure output: new leak surface for no gain. (Differs from the owner's sketch "each figure carries its personLinkId", for this reason.) |
| L3 | No GSI. Account → copies via `list_memberships` → `M#.familyId` → `F#.linkGroup`. | gsi1 already answers which communities an account is in. |
| L4 | Nothing changes on the read path; ids are never rewritten; pids stay local per copy. | Why most QA blockers disappear (§7). |
| L5 | Fan-out is synchronous after the save, best-effort, idempotent and diff-based; each target written with its own version check (3 tries); never fails the request, never fans out again. | N = 2–4; no Streams machinery; the change shows at once. |
| L6 | Last write wins per field, using stamps in the group item (`f[field] = [epochMs, k]`); a fan-out writes a field only while its stamp is the newest; the nightly job settles races from the stamps. | The owner's rule, cheaply. |
| L7 | Only families with an account are ever linked. | Gabbai-only cards never travel. |
| L8 | A copy stays linked only while it shares a live adult account with another copy; otherwise it is detached (pointer removed, pids leave the map, ordinary copy of that community). | One rule for leaving, removal, account deletion, divorce. |
| L9 | Kill switch in the DB: `SYS#LINKS \| STATE {fanout: on\|off}`, cached ≤ 30 s. Off = saves as today; nightly job read-only. | Stop fan-out without a deploy. No freeze: linking is one transaction per group. |
| L10 | The stop-gap is replaced: `propagate_names`/`copy_name` run only for unlinked families until all duplicates are linked, then are deleted with `unify_names`. `sync_member_names` and `set_profile_names` move into the fan-out. | One mechanism. |

## 1. Field split

**Copied (personal):** `hebrewFirst`, `nickname`, `surname`, `fatherName`, `motherName`, `tribe`, `title`, `birth`, `deceased`, `death`, `ashkavaName`, `noKaddish`, `barMitzvah` {date, parasha, manual, label}, `barMitzvahPassed`, `figure` (avatar), `phone`. `gender` only on create or when empty.

**Structure (copied as operations, ids mapped per copy):** a person exists or not, `relation`, `of`.

**Never copied (community):** `phoneToKehila`, the `gabbai` block (classification, tagIds, aliyahName, active, eligibleFrom, sheet), `importKey`, `pid`/`pidAliases`, in-tree `id`, `userId` (a copy holds only its own community's members' userIds). On the family item: `contact`, `consent`, `directory*`, `gabbaiEdit*`, `gabbaiEditedAt`, `importKey`, `adults`, `parentFamily`/`parentPid`, `version`. All of `M#`.

**`ill`: recommend community, not copied (Q1).** It is set/cleared only by Mi Sheberach (`core/tree.set_ill`) and tied to a name on this community's list; copying it would give B a heart with no name, B's hook would drop it, and B's gabbai would learn of A's prayer list.

One constant `tree_rules.LINKED_FIELDS`; a table test fails when a `PERSON_KEYS` key has no owner.

## 2. Data model

| Item | pk | sk | Attributes |
|---|---|---|---|
| Group | `LINK#<groupId>` | `GROUP` | `groupId`, `copies {k: familyId}` (one per community), `accounts`, `persons {plid: {at {k: pid}, f {field: [atMs, k]}, gone?}}`, `version`, timestamps |
| Copy pointer | `K#<k>` | `F#<familyId>` (existing) | + `linkGroup` |
| Pre-link backup | `LINKBAK#<groupId>` | `K#<k>` | `familyId`, `people` before linking, `version` at apply; deleted after 30 days |
| Kill switch | `SYS#LINKS` | `STATE` | `fanout` |

Sizes: 25 people × 3 copies ≈ 20 KB; the largest possible tree (~90 people) < 80 KB. A copy grows ~40 B. Backups are their own items (no 400 KB issue).

| Need | How | Cost |
|---|---|---|
| Other copies, on save | `F#.linkGroup` → GetItem group | +1 GetItem, linked families only |
| An account's copies, on join | memberships → `M#.familyId` → `F#.linkGroup` | as today |
| Nightly | scan prefix `LINK#` (dev ≤ 5), BatchGet copies | small |

**Atomicity:** linking a group (tool, clone, invite settlement) is one TransactWriteItems: Put group (`attribute_not_exists`), Update each copy (`SET linkGroup` + filled fields, `version = :v`), backup Puts. ≤ 9 items. Fan-out writes are separate version-checked updates.

## 3. When copies become linked

### 3a. An account joins a second community
All paths go through `repo_families._ensure_family`. When it **creates** a family for an account that already has one elsewhere, it **clones** it:
1. Source: the group's most recently updated copy; else the account's one other family; several unlinked copies → first in `kehilotOrder`, the report lists the rest.
2. Clone personal fields + structure only, new in-tree ids and pids; `userId` only on the joiner's figure; no gabbai block, `phoneToKehila`, `ill`.
3. One transaction (extends today's 2): Put new F# with `linkGroup`, Update `M#.familyId`, Put/Update group, and for a new group the source F# (`SET linkGroup`, version-checked). On failure: today's empty family, reported.
4. Spouse already in the group: u2's figure found through the group and claimed with `claim_items`; no second family.
5. Mail invite (P153) makes the card from typed names → treated like a gabbai's card (3b).

### 3b. A gabbai's card claimed by an account that has a family elsewhere
Claim as today; then `M#.linkPending = true`. The **member** settles (owner: "the member settles conflicts at invite"):
- `GET …/family/link-proposal` (the account only): matched people with differing fields ("here" / "in your family"), people only here, people only in the family; opaque tokens + versions; **no community ids, familyIds or names**.
- `POST …/family/link {choices, versions}`: writes each copy (409 on stale → reload), puts/updates the group, clears `linkPending`; B's gabbai blocks stay; idempotent.
- Never settled → stays unlinked, the stop-gap name sync still runs, the report lists it.

### 3c. Linking today's duplicates (5 accounts on dev)
1. **Report** `kehila_admin.py link-report --env dev` (read-only). Groups = copies sharing a live adult account **and** agreeing self/spouse figures; same-community pairs, chains, disagreements → report, not grouped. Matching: certain (same userId), high (same relation + matched anchor + normalized name + gender + births agree), medium (high but birth missing one side; linked and listed), none (not linked). Fields: equal → nothing; one side empty → **filled**, listed per (k, pid, field); fills of `deceased`/`death`/`noKaddish` = high impact, explicit approval; two different values → **conflict**. Output ids, counts, field names only.
2. **Owner approval:** a decisions file covers each conflict and high-impact fill; unresolved groups are not applied.
3. **Proof:** `tools/link_check.py` prints IDENTICAL apart from approved fills.
4. **Apply:** `link-apply --apply`, one group per transaction; reruns skip linked copies; no freeze.
5. **Undo:** `link-unlink <groupId> [--restore]` (backup restored for copies untouched since; others listed).

Recommendation (Q3): link **matched people only**; don't complete thin copies.

## 4. Write path

**Where:** one call `links.after_save(k, before, saved, origin)` where `propagate_names` sits today: `repo_families.update_people`, `update_children`, `repo_family_admin._edit_family`. `origin` ∈ family / gabbai / fanout / reconcile; fanout/reconcile never fan out again. Gabbai-layer edits and `set_ill` give an empty diff.

**Steps** (only when `linkGroup` is set and fan-out on):
1. Pure diff (`links.py`): field changes, adds, removes, relation/`of` changes.
2. Group update (version-checked, 3 tries): stamp `[nowMs, k]`; adds get a new plid; removes get a `gone` tombstone.
3. Each other copy: `update_people(k2, …, origin='fanout')`, pids mapped through `at`, a field applied only while its stamp is the newest; `validate_people`; a failing structure part is skipped and reported, fields still applied.
4. In k2 after the write: `sync_member_names`, `run_tree_saved_hook`, `date_reminders.sync_family`; `set_profile_names` when an account's own names changed. Not in k2: `gabbaiEditedAt`, notices, pushes.
5. Errors: logged with ids only, metric `link_fanout_failed`; nightly repairs; the request already succeeded.
Cost ≈ +40–80 ms, on linked saves only.

**Structure:**

| Op in source | In each other copy |
|---|---|
| Add person | Match before create (an unlinked "high" match under the mapped anchor is linked and filled); else create with new id/pid, `of` mapped. Anchor not linked there → skipped, reported. |
| Remove person | Removed, **unless** the target figure has a `userId`, community data (tags, sheet, aliyahName) or others hanging from it → stays, unlinked there, reported. Another community's data is never destroyed. |
| relation / `of` change | Applied if the target validates; else skipped, reported. |

**What the user sees:** different fields saved at once → both changes everywhere. Same field → the later one wins in every copy within seconds (worst case next night); no dialog. An editor open on another copy → its next save gets today's 409 and reload flow.

**Gabbai with consent (Q2):** recommend personal fields fan out (consent screen adds "שינויים יופיעו בכל הקהילות של המשפחה"); structure changes by a gabbai stay local.

| Event | Effect |
|---|---|
| Gabbai deletes/merges families | Only accountless families (never linked) → none |
| Family leaves A (last adult account) | `_leave_unregistered` as today, then detach A (L8); < 2 copies → group deleted |
| One spouse leaves A | A stays linked if it still shares a live account; else detached |
| Account deletion | `drop_adult` everywhere → detach → group goes. No fork. |
| Married son split in A | Not copied; moved figures leave the group in A; in B he stays in his father's copy; his own family links later via 3a/3b |
| Spouses link two one-adult families in A | Moved family's copy detached first; report suggests a new link |

## 5. Permissions and leaks
- No response holds `linkGroup`, a groupId, the person map, another community's id/familyId/pid, or a backup. Contract test over the whole route suite fails on `linkGroup`, `LINK#`, `plid`, `LINKBAK`.
- Figures carry no new key (L2), so whole-figure outputs stay safe.
- Fan-out writes are audited in B as actor `link`; logs carry ids only; `gabbaiEditedAt` never stamped by fan-out.
- The link proposal answers only the account itself, with no community ids or names.
- Phone is personal (Q4): gabbaim of every community see the number; members only per each community's own switches.
- 9 leak tests (gabbai of A, family also in B): GET family, admin tree, list, directory, `member_tree`, 409 body, aliyot report, export, audit view.

## 6. Reconcile and tools
**`jobs.links_reconcile`**, nightly 03:00 Israel, jobs Lambda (same schedule map as misheberach). Repairs: differing field (value from the stamped copy), missed add, missed remove (same guards), detach rule, dangling pointer/entry. Reports only: difference with no stamp, validation failure, two copies in one community, a pid in two person links. Counts and ids only; alarm when report-only findings > 0 two nights running; `--dry-run` via `kehila_admin.py link-reconcile`; read-only while the switch is off.

**Tools:** `link-report`, `link-apply`, `link-unlink`, `link-reconcile` (dry-run by default; ids, counts, field names). **`link_check.py`** (the `left_tag_check` pattern): read-only snapshot once; moto copies with a fixed clock; before = stored data, after = `link-apply` on the copy. Per community: aliyot report (next 4 Shabbatot × dorB × simcha + coming cards), community list rows, members list/counts/`member_ids`, directory, Mi Sheberach owners and hearts, date reminders → IDENTICAL or each difference attributed to an approved fill; else FAIL. `--fanout` mode: a scripted save in one copy reaches every other copy and nothing outside `LINKED_FIELDS` changes. 01M6P is never written.

## 7. QA's blockers under linked copies

| # | Status | How |
|---|---|---|
| B1 alias cap | Gone | No merge, no aliases |
| B2 raw pid/familyId consumers | Gone | No id changes (L4); guarded removes |
| B3 pid uniqueness | Reduced | pids local, mapped by (k, pid); no fork; split leaves the group; job reports duplicates |
| B4 old clients | Mostly gone | API unchanged; more 409s on an open editor = today's flow; one old-client test |
| B5 flag/freeze | Gone | No cut-over; one transaction per group; DB kill switch |
| B6 rollback | Reduced | Unlink = pointers only; `--restore` for untouched copies; backup in its own item |
| B7 leak to a gabbai | Applies, smaller | No figure key; contract test; actor `link`; proposal only to the account; 9 leak tests; phone → Q4 |

Still apply: S1 (prevented, map keyed by k), S2 (grouping rule), S6 (hooks run twice in tests), S10 (cap-breaking fan-out skipped and reported), S11 (+80 ms p95 budget on linked saves).

## 8. Open questions for the owner

| # | Question | Recommendation |
|---|---|---|
| Q1 | Is "ill" (the heart) copied to the other communities? | **No.** It belongs to this community's Mi Sheberach list. |
| Q2 | A gabbai with the family's consent edits it: does it reach the other communities? | **Personal fields yes** (consent screen says so); **adding/removing people only locally.** |
| Q3 | Existing duplicates: link matched people only, or also add missing people to a thin copy? | **Matched only**, fill empty fields (listed; deceased/death/no-kaddish approved one by one). |
| Q4 | Phone number copies, so gabbaim of every community see it (members per each community's switch). OK? | **Yes.** |

## 9. Effort

| Phase | Content | Days |
|---|---|---|
| 0 | Owner review, Q1–Q4 | 0.5 |
| 1 | `links.py` (fields, diff, ops, matching) + `link-report` | 2 |
| 2 | Group repo, `after_save` in 3 write paths, stamps, kill switch, target hooks, leak contract test, tests | 3.5 |
| 3 | Join clone, spouse claim via group, detach on leave/drop/split/link, account deletion | 2 |
| 4 | Invite settlement: proposal + link endpoints (1), client screen + copy (1.5) | 2.5 |
| 5 | `link-apply`/`unlink`/backup, `link_check.py`, nightly job, infra schedule + alarm | 2.5 |
| 6 | Dev rollout (report → owner → check → apply), QA, delete the stop-gap | 1.5 |
| | **Total** | **≈ 14** (≈ 12 without the client screen) |

Main risks: guarded removes and match-before-create on adds (a wrong match is seen only by the family; high matches only, report reviewed first, `link_check --fanout`); a same-field race persisting until the night (accepted).

Critical files: server/cloud/repo_families.py (`update_people`, `update_children`, `_ensure_family`, `_drop_from`/`_leave_unregistered`, `split_items`, `link`), repo_members.py (stop-gap, `sync_member_names`, `accept_family_invite`), repo_family_admin.py (`_edit_family`, `put_family_people`), tree_rules.py (`LINKED_FIELDS`, matching, `validate_people`), tools/left_tag_check.py, tools/kehila_admin.py; new server/cloud/links.py, repo_links.py; routes_invites.py, routes_admin.py, routes_tree.py, jobs.py, infra/modules/jobs/main.tf.

---

## 10. Changes after QA review (9.12)

QA review: [[topics/linked-family-copies-qa]] (5 blockers K1–K5, 12 should, 6 nits; 240 automated tests planned). Guiding rule at 5 families: **exclude a case or report it rather than repair it automatically.** Biggest simplification: **the nightly job repairs fields only**; structure differences are report-only.

| Finding | Change | Effort |
|---|---|---|
| K1 no per-copy state → nightly resurrects/deletes people | `persons[plid].at[k]` = pid, `'local'` (this copy only, never fans out) or `'absent'` (left this copy). Unmatched at link, guarded remove and split write local/absent. Nightly no longer repairs structure (report-only; operator replays with `link-reconcile --structure <groupId>`). `_drop_from`, `_leave_unregistered`, `split_items` call `links.mark_absent`. | +0.5 d |
| K2 fan-out add not idempotent | Target pid and in-tree id derived from `ids.derived(plid, k2)`, set before the write; add = "pid exists → update, else create"; `at[k2]` written by the same fan-out. Match-before-create only at link time and in settlement. | +0.5 d |
| K3 kill switch / lost stamp → reverts newer edits | Every save of a linked copy sets `linkEditAt` in the same update. The job repairs a field only when the stamped copy's `linkEditAt` is newest and the stamp is newer than `offSince`; else report-only. After re-enable the first run is a dry run; off-period differences settled by hand. | +0.5 d |
| K4 other writers bypass the hook | Writer table (below): each writer is excluded, detaches or marks state; only the 3 tree saves fan out. One `links.check_detach(k, family)`. A grep test fails on any unlisted `people` writer. | +1 d |
| K5 same-field race | Target write = TransactWriteItems: Update F# (version) + ConditionCheck on the group stamp per field; on failure re-read, drop lost fields, retry ×3. Ties: higher k. Fake-clock tests incl. skew. | +0.5 d |
| S1 stamps | Per-field nested SETs, no version check; adds conditional on `attribute_not_exists`. | 0 |
| S2 high-impact fills | Matching is 1:1; `deceased`, `death`, `noKaddish`, `barMitzvah` fills always need approval. | 0 |
| S3 phone | A fanned phone change resets k2's `phoneToKehila` and `phoneBy`, as today's rule. | +0.25 d |
| S4 linkPending leak | Moved to `U#<user> \| LINKPENDING#<k>`; all link keys forbidden in the contract test. | 0 |
| S5 proposal endpoint | Stored server-side `U#<user> \| LINKPROP#<k>` with versions, 1-day expiry; GET only for an adult of the copy with a pending item; POST by row index; 409 `proposal_stale`; tests P-1…P-10. | +0.5 d |
| S6 clone races | Look up the group first (claim via the map if a copy exists); source pointer conditional `attribute_not_exists`, no version bump; failure → empty family + report, `link-apply --join`. | +0.25 d |
| S7 detach rule | Live = `live_adults` of this copy; two copies of one group in a community = detach. Cases D-1…D-12. | 0 |
| S8 409s | Measure in the dev week; > 3 % → field merge as a follow-up. | 0 |
| S9 latency | Targets in parallel; budget +150 ms p95; if missed, k2 reminders sync moves to the nightly job. | +0.25 d |
| S10 alarm/growth | Alarm on any report-only finding and group > 250 KB; prune old entries and stamps > 60 days; `LINKBAK#` uses the table TTL `expiresAt`. | +0.25 d |
| S11 link_check coverage | Invariant stage (non-linked bytes equal); adds mazal tov, forms, invitations, AL refs, print, `member_tree`, export; modes `--reconcile`, `--detach`. | +0.5 d |
| S12 gabbai whole-tree PUT | Gabbai origin: field changes only; adds become local, removes unlink locally. Tests G-1…G-5. | 0 |

**Writers of `people`/`adults`:**

| Writer | Fan-out | Links action |
|---|---|---|
| `update_people`, `update_children`, `_edit_family` (incl. `put_family_people`, `set_ill`) | yes (gabbai: fields only; `ill` not copied) | stamp + `linkEditAt` |
| `claim_items` | no (community fields) | `check_detach` |
| `own_card`, `attach_figure` | excluded | new figure = local |
| `split_items` | excluded | moved figures = absent |
| `_drop_from`, `_leave_unregistered`, `prune_family`, `unregister_orphans` | excluded | `mark_absent`, `check_detach` |
| `unlink` (divorce) | excluded | detach both families in k; manual re-link via report |
| `link` (couple merges families) | excluded | detach the moved family inside the merge transaction |
| `merge_families`, `restore_merged_families`, `delete_family_as_gabbai` | excluded (accountless only) | refuse if `linkGroup` present |
| stop-gap `set_figure_name`/`copy_name` | skips linked families | deleted once all linked |

**Decision rows updated:** L1 (at[k] = pid/local/absent; per-field stamps), L5 (conditional target transaction; derived ids; parallel; +150 ms; gabbai fields only), L6 (settled by the conditional write; `linkEditAt` fallback; never revert newer), L8 (live = live_adults; `check_detach` everywhere), L9 (`offSince`; dry run after re-enable), **L11 new: nightly repairs fields only; every writer outside the 3 tree saves is excluded, detaches or marks state.**

**Q4 corrected:** the phone number is personal, so it is copied to every community of the family. Who sees it is each community's own choice (the family's "show to the community" switch per community). When the number changes, that switch goes back to off in every community, as today. Gabbaim see figure numbers, as today. Recommendation: yes.

**Effort:** ≈ **18 dev-days** (≈ 16.5 with the settlement screen deferred). Architect's further cut if the target must hold: **fields only, no structure fan-out** (people added/removed stay in their copy and are listed in the report), saves ~3 days (K1, K2 and most of the writer table fall away) at the cost of "adding a person creates him everywhere".

## 11. Owner decisions 9.12 (override §8/§10 where they differ)
- **Q1 ill: copied.** One Mi Sheberach request appears in every community of the family that runs Mi Sheberach. B's tree-saved hook must not clear an `ill` that came from another copy; the name list per community follows the person.
- **Q2 + Q5: a gabbai acts for the family.** With consent, a gabbai's save fans out exactly like the family's, people added/removed included (S12 "fields only for gabbai" dropped). People-sync is in: ≈18 days.
- **Q3: existing duplicates → superset** of all copies (people missing in a thin copy are added). Real conflicts go to the owner.
- **Q4: one phone per person system-wide**, asked once and used everywhere; the per-community "show on the list" switch stays per community. Separate audit of onboarding phone prompts.
