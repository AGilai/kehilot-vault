---
topic: Shared family card, QA review and test plan
related: [[topics/shared-family-card]], [[decisions/architecture]]
status: QA lead 7.12 (Sonnet), review of the 8.12 design. Nothing built, no code run, no data touched.
---
# Shared family card: QA review and test plan

Design under review: [[topics/shared-family-card]]. Severity: **blocker** = fix the design before the owner approves a build; **should** = fix before the dev cut-over; **nit** = wording or later.
Code facts checked in `~/work/kehilot` (grep, no runs): `tree_rules._aliases` keeps the **newest 20** aliases and silently drops the oldest; `pidAliases` is read only in `people_view`, `aliyot/hooks`, `misheberach/owners`, `community/{routes,importing}`, `core/tree`, `repo_family_admin`; the aliyot **roster** builds the `alias` map, but `date_reminders`, `aliyot/donation|calls|kaddish|simcha`, `invitations/*`, `mail_invites`, `app_invites` use a raw `pid` or `familyId`.

---

## 1. Design review findings

### Blockers (7)

| # | Finding | Why it matters | Suggested fix |
|---|---|---|---|
| **B1** | **Alias cap drops references silently.** The merged figure takes the aliases of up to 3 copies plus their older aliases; `_aliases` keeps the newest 20 and discards the rest. The design only "flags > 15" in the report. A dropped alias leaves `AL#DON#..#<pid>`, `AL#DONTO`, service `personId`, reminders and forms pointing at a pid nobody resolves. | Silent loss of aliyot history and donations, not caught by a list comparison. | The migration **refuses** (puts in the report as blocking) any figure whose merged alias set > 20, and the report lists them first. Better: rewrite the references at migration (below, B2) so the alias is not needed for old records, and raise the card's cap with a test that the cap never drops a pid that any reference uses. |
| **B2** | **Reference inventory is not backed by a consumer list.** The design says refs resolve "through aliases", but the alias map exists only in the aliyot roster. Date reminders, mazal tov targets, event-form audiences/targets, invitations (`personId`), simcha, kaddish, mail/app invites read `pid`/`familyId` directly. After a merge the figure has ONE primary pid; the other copies' pids exist only as aliases. | Any consumer that looks a pid up in `people` by equality loses the person (reminder not sent, form target missing, invite not matched). | Add to the design a table: consumer, field, resolves through (alias map / idMap / rewritten at migration). Decide per consumer: **rewrite at migration** (preferred for small record sets: reminders, forms, invites) or add `resolve_pid(k, pid)` to the facade and use it everywhere. `card_check` must count dangling refs per kind (section 2.5). |
| **B3** | **The pid-uniqueness assumption (D9) is broken by the account-deletion fork and by split.** Fork gives each community "its own accountless card" copied from one card: the same pids now live on 2+ cards. Split moves figures to a new card. | Alias resolution, `AL#` records and the nightly reconcile cannot tell which card a pid belongs to; a gsi lookup by pid does not exist. | State the rule: **a pid is unique within a community, resolved only through that community's link**. Forked cards keep the pids (each community's records stay valid); `card_check`/`reconcile-cards` verify "no pid appears twice in one community". Never resolve a pid globally. |
| **B4** | **Old clients, tree PUT and gabbai writes during the cut-over are undefined.** (a) A client sends the family `version` with the tree; the facade exposes the card's version, but a gabbai's block edit is checked against the link's `layerVersion`, which old clients do not send. What is checked for them? (b) A gabbai-edit tree PUT from an old client carries figures **with** the `gabbai` block merged in (the facade shape). Does the server split the payload by the ownership table, or write it whole to the card (copying community A's gabbai data onto the shared card, which breaks D3)? (c) After the flag is on, a family saving in community B bumps the card version, so the old client in A gets a 409 with a family it cannot merge. | Data of one community leaks onto the card; or old clients get stuck or overwrite. | Specify the **write splitter**: on every tree PUT, strip `gabbai`, `phoneToKehila`, `importKey` from the payload and apply them to the link only if the caller may; old clients that send only `version` get it checked against the card for the tree and nothing for the layer (last write wins, as the flat directory flags today). Test an old-shape payload for every write in table 2c. Define the 409 body (today's shape, current family) and test that the shipped client recovers. |
| **B5** | **Flag and freeze are not one atomic switch.** "FEATURE_SHARED_CARDS" and "503 family writes" are not said to be stored in the DB. If either is a Lambda env var or an in-process flag, warm instances flip at different moments; the web server (:3000/dev) and Lambdas differ. Writers that do not go through the API are not frozen: SQS/push workers, aliyot hooks, nightly jobs, `kehila_admin` and import tools, reconcile. | A write lands on the old items after the snapshot the migration read, and is lost; or a half-migrated read path serves a mix. | One **DB-stored state** (`SETTINGS#cards = off / freeze / on`, strongly consistent read per request, or at most 5 s cache) that every writer, including tools and workers, checks through one repo function. Migration reads `freeze`, verifies a **quiet period** (no family write for N seconds, counted from `updatedAt`), then runs. Test: write attempts in each state from API, worker and tool. |
| **B6** | **Rollback is "exact" only for untouched families, and the proof compares the wrong thing.** After `on`, new families have `familyId == cardId` and no `legacyPeople`; figures added on a shared card have no local id in the other communities' `idMap`; merge fill-ins (non-empty beats empty) are pushed to every copy on rollback, so the rebuilt F# differs from the pre-migration F# by design. `legacyPeople` also adds up to 300 KB to an item that can hold a 300 KB tree: the 400 KB item limit is exceeded for large families. | A rollback claimed exact that is not; a migration that fails on the biggest families only. | (1) Define exactness in two classes: **untouched since the apply**: the rebuilt F# `people` is byte-equal to `legacyPeople`; **touched**: rebuilt F# equals `legacyPeople` + the traced edits (a diff tool lists them). (2) Put `legacyPeople` in a sibling item `K#k \| F#<id>#LEGACY` (or when the family is large), never on the link; the migration checks size first. (3) Rollback rule for post-cut-over families and new figures: generate local ids, write idMap. (4) Test rollback right after apply, and after a day of writes. |
| **B7** | **Another community's data can reach a gabbai through the facade.** Section 4 says the API returns "only A's link", but the facade joins the **whole card**: `pidAliases` (pids of copies in B), `userId` of adults who may be members only of B, `review`, `ownerKehila`, the card's `version` (changes when B edits: a side channel), `updatedAt`, `idMap`, `legacyPeople`, `parentCard`, and 409 bodies. Also `phone` on the card is shown to A's gabbai while `phoneToKehila` is per community. | A gabbai learns that a family is also in community B, who edits it, or sees a phone the family chose to show only to B. | Whitelist the facade's output per audience (gabbai, member, directory) in one function; a contract test fails on any key not on the list (`review`, `ownerKehila`, `cardId` of a shared card, `idMap`, other communities' ids, `legacyPeople`). Phones follow A's link `phoneToKehila` and `showPhone`. Add to 2.3 "two-community leak" tests. |

### Should (11)

| # | Finding | Suggested fix |
|---|---|---|
| S1 | **Two F# in the same community can fall into one group** (existing duplicates, `community/dupes.py`; a couple whose spouses each have an F#). Two links of one community to one card breaks gsi1 (`K#k` twice), `idMap`, and "the family" of a member. | Migration never merges two F# of the same community into one card; it reports them for the existing merge tool. Or define link-per-(card,community) uniqueness and test it. |
| S2 | **Chained union-find.** u1 in X, u1+u2 in Y, u2 in Z (u2 re-married, Z is another household). One chain becomes one card. | Group only when the **same adult pair or same adult with a matching self figure**; chains longer than 2 steps, or any group where self/spouse figures disagree, go to the report unmerged (the design says the second; add the first). Fixture F6. |
| S3 | **Deterministic card id is not defined.** From what? If from the smallest familyId of the group, a rerun after a new join changes the id; "apply twice = once" fails. | Derive from the sorted set of a group's `(k, familyId)` of the *first* migration and store it on every link; a rerun finds `cardId` on the links and skips. Test with a group that grows between two runs. |
| S4 | **Member leaves community A: edit rights flip.** The link stays "an unregistered family of A" but the card has an adult account. By section 4, A's gabbai then needs the `gabbaiEdit` consent, which no longer exists for a family that left. | State: a family that left A is **read-only for A's gabbai** (or the gabbai keeps the old accountless rights only if the card has no live account anywhere). Test. |
| S5 | **Q5 (split son stays in every community of the father)** contradicts 3b2 ("a gabbai never sees a card before the invitee accepts"). A community where the son never joined gets a family about him. Same for `ill`. | Owner decision, but write it in the design as an exception with the reason; test that B's gabbai sees the son as "דור ב׳ · עזב" only with the fields the father's family already showed. |
| S6 | **Side effects after the card save are best effort** (`sync_member_names`, `run_tree_saved_hook`). If the hook is not idempotent (it creates aliyot cards, reminders, mazal tov), the nightly reconcile repairing it would double-create. | List what each hook writes; require idempotence; test each hook run twice; reconcile logs which it repaired (ids only). |
| S7 | **A link whose card is missing** (fork or delete race, failed Transact is impossible but a manual delete is not). The list facade would 500 for the whole community. | Facade skips and logs a link with no card (metric `card_missing`), the list stays up; reconcile reports it. Test. |
| S8 | **Delete family races a join**: "card only when no adults and no other link" is a read-then-delete. | Conditional delete (`attribute_not_exists(adults) OR size(adults)=0`) in a Transact with a check on the other links, or accept an orphan card and let reconcile collect it. Test the orphan is harmless and collected. |
| S9 | **Gabbai block orphans.** A family deletes a figure on the card; A's `gabbai[pid]`, `importKeys[pid]`, `phoneToKehila[pid]` stay on the link (and tags, seats, aliyot history reference it). | Read tolerates orphans (ignored in the facade), reconcile prunes only after 30 days; aliyot history keeps showing the person through the stored name where it does today. Test. |
| S10 | **Cap on card items**: the 22/21/5 family becomes 22 or more figures; merged cards can exceed `MAX_CHILDREN/GRANDCHILDREN` (20 each) or 300 KB where each copy was under it. | Report flags any merged card above 80 % of any cap; migration refuses to exceed (kept separate, in report). Test at the limit. |
| S11 | **Performance budget is only a guess** ("+30-60 % RRU", "+15-30 ms"). | Set budgets (2.6) and enforce them in a test on 165 families in moto + a measured dev run. |

### Nits (6)
- N1: Q4 "traced to one filled field" needs a mechanical definition: the diff tool attributes each aliyot difference to a `(pid, field)` pair that the merge **filled** (non-empty beat empty). Anything else is a failure.
- N2: `layerVersion` name and who consumes it; state in the API contract and in the client types.
- N3: Section 3c rule 2 "true wins" for `deceased`, `ill`, `noKaddish`: for `noKaddish` a "true" from one copy silences a yahrzeit in all communities; always reported too, not only `deceased`.
- N4: `phoneToKehila` "newly linked community starts at off": confirm for **migration** too (each community's own value is copied, never OR-ed).
- N5: D6 says "no Streams" but the flag/freeze (B5) and reconcile need a runner: say where `reconcile-cards` runs and its alarm.
- N6: Section 7 effort has no line for QA of the card_check on **beta data**; add 1 day to phase 6.

Check list the owner asked for, answered in one line each:
- **aliyot records, donations, tags, seats, Mi Sheberach, mazal tov, reminders, event forms, push targets**: aliyot/Mi Sheberach already alias-aware (B1, B2 for the rest); tags and seats safe by D2 (familyId unchanged) but tags in `gabbai.tagIds` are per link (S9); push targets safe (memberships only) and a test pins that.
- **Card/link version conflicts**: B4.
- **Old clients**: B4.
- **Account deletion fork**: B3, S6.
- **Gabbai seeing another community's data**: B7.
- **Freeze window**: B5.
- **Rollback exactness**: B6.

---

## 2. Test plan by layer

Style: unittest classes under `server/tests/cloud/cards/` (moto via `helpers.make_table`, like `test_family_claim.py`, `test_tree_pids.py`). **Heavy runs only on the 8-CPU runner**: `bash tools/server_tests_remote.sh <out>` and `bash tools/npm_tests_remote.sh <out>`; locally only the single new module. All fixtures are synthetic (section 3).

### 2.1 Unit (pure functions, no DB): 34 tests
| Group | Tests |
|---|---|
| Matching levels (`match_figures`): certain (userId), high, medium (birth missing), low/none, gender mismatch, `normalize_name` with niqqud/geresh/spelling, `_births_agree` partial dates, same position different name | 9 |
| Field merge rules: non-empty beats empty; dates more complete; booleans true wins and `deceased` reported; two non-empty values: family-edited wins, earliest community wins, loser kept in `review`; never "most recent" | 8 |
| Ownership split: every field in table 1a/1b goes to card or link, **table-driven from `PERSON_KEYS + SERVER_KEYS + GABBAI_KEYS`** (a new key without an owner fails the test) | 4 |
| Facade shape: `join(card, link)` == the legacy shape for all keys; key order and types; `gabbai` back in the figures; `version` = card, `layerVersion` = link; whitelist per audience | 6 |
| Union-find grouping: adult accounts only, chains (S2), disagreeing self/spouse, same-community duplicates (S1), deterministic id (S3) | 5 |
| Alias set: merge of 3 copies, cap 20, **refuse above 20** (B1), `own` removed | 2 |

### 2.2 Server integration in moto: 86 tests
One test per write path of table 2c, success + the failure that matters, then the permissions table.

| Write path (2c) | Tests |
|---|---|
| Family saves tree: card version check, 409 body, best-effort hooks run for each linked community, hook failure leaves the save, name sync replaces `propagate_names`/`copy_name`/`set_figure_name` (and those are gone) | 6 |
| Gabbai edits the tree (gabbaiEdit on): Transact(2), version conflict rolls both back, `gabbaiEdit` off = 403, payload splitter strips gabbai/phoneToKehila/importKey (B4) | 6 |
| `set_family_gabbai` (block, tags, classification) + guarded M# write unchanged; link version conflict; independent of a concurrent card save; orphan pid (S9) | 5 |
| Contact, consent, directory, gabbaiEdit on the link only; B's value untouched | 4 |
| Accountless create (gabbai, import): Transact(2), `ownerKehila` set, never linked elsewhere | 3 |
| Claim figure / join / accept invite: Transact(<=4), `U#FAMCARD` written, `ownerKehila` removed, the second community links to the existing card, B's gabbai sees nothing before accept | 6 |
| Invite when B created an accountless card first: merge with review (3b3), pids become aliases, accountless card deleted, old client invite link still works | 4 |
| Split: parent card + new card + N links in one Transact (N=1,3), item count <=100, rollback on one failed condition, new card linked to every parent community (Q5/S5) | 5 |
| Merge two families: both accountless ok; into a card with an account refused (goes to review) | 3 |
| Delete family (link only, card kept when adults/other link; card deleted when none; race S8) | 4 |
| Account deletion: adults pruned, `_forgotten` on aliases, **fork** with 2 and 3 links, pids kept per community (B3), `U#` removed, no one else's data touched | 5 |
| Member leaves community: M# changes only, link stays, edit rights per S4 | 2 |
| Permissions table section 4, one test per row: adult edits from any community; gabbai edit on/off; accountless owned by A; **gabbai of A about B** (7 leak assertions from B7); member view; directory rules | 12 |
| Facade robustness: link with missing card (S7); card with 0 links; stale aliases; **pid unique within community** (B3) | 4 |
| Reads: the 17 callers of `list_families/get_family/family_of` return today's shape (run the existing suites `test_families`, `test_core_families`, `test_people_view`, `test_family_claim`, `test_tree*`, aliyot, community, misheberach, invitations **with the flag on** as a second pass of the whole suite) | counted as 1 gate, not as tests |
| Reference consumers (B2), one per consumer after merge: aliyot call/donation/DONTO, tags, seats, Mi Sheberach owner and heart ref, mazal tov target, date reminder, event-form audience and target, push audience unchanged, contact phone `pid` | 8 |
| Flag/freeze states (B5): off/freeze/on from API, worker, tool; reads stay up during freeze | 4 |
| Old-shape clients (B4): every write sent as today's client sends it, with and without `layerVersion` | 5 |

**Total 2.2: 86** (rows above sum to 86; the whole-suite second pass is a gate).

### 2.3 Cross-community leak tests (part of 2.2, listed because they gate the owner's trust): 9 of the 12 permission tests
Gabbai of A with the card also in B: GET family, list, directory, `member_tree`, 409 body, aliyot report, export, search, error messages. Assert no key or value of B's link, no `review`, no `ownerKehila`, no foreign community id, no B-only phone, no `userId` of an account that is not a member of A.

### 2.4 Migration tests (`migrate_cards`): 24 tests
| Group | Tests |
|---|---|
| Dry-run writes nothing (item count and every item byte-equal), prints ids and counts only (grep output for names/phones/emails) | 2 |
| Apply twice = once (second run: 0 writes, same card ids); a group that grows between runs (S3); crash in the middle then rerun converges | 4 |
| Matching levels end to end: certain/high merged, medium merged + reported, low kept separate + reported | 3 |
| Conflicts become `review`, no silent loser; `deceased` conflict always reported | 3 |
| Colliding in-tree ids across copies: `idMap` per community, `of`/`relation` remapped, Mi Sheberach `<familyId>#<id>` refs rewritten | 3 |
| Same family in 3 communities with 22/21/5 figures; gabbai blocks stay in their own link | 2 |
| Skips and refusals: same-community duplicates (S1), chain (S2), alias set > 20 (B1), card > 80 % of a cap (S10), disagreeing self/spouse | 4 |
| Rollback: untouched = byte-equal `legacyPeople`; touched = `legacyPeople` + traced edits; post-cut-over families (new ids); `legacyPeople` in a sibling item, large family fits (B6) | 4 |
| Legacy `children` converted; accountless families get cards | 1 |

### 2.5 `tools/card_check.py` (before/after proof, `left_tag_check` pattern)
Loads `K#k` for each community of the groups **plus the cards' groups across communities** and members' profiles once (reads only), runs workers on in-memory copies at a fixed clock: `before` (current code, stored data), `after` (new code, data after `migrate_cards --apply` on the copy), and `rollback` (after, then `--rollback`). Unit-tested with 6 tests on a synthetic snapshot (tool itself: identical case, one traced diff, one untraced diff, dangling ref, ids-only output, rollback).

| Compared | Must be IDENTICAL | May differ, and how it is traced |
|---|---|---|
| Community list rows (ids, counts, order) | family count, member count, `member_ids`, `registered`, live adults, classification, tags, `hidden_from_members` | `people` of a merged family: a field **filled** from another copy; listed as `(pid, field, source community)` |
| Aliyot report: next 4 Shabbatot x dorB x simcha + coming cards (n=4), pids mapped through aliases | who is suggested, section, order, hidden lists, input men | a man appears/disappears, or moves, **only** if one filled field (birth, tribe, deceased, kaddish, bar mitzvah) explains it; the tool prints the field. Anything else = fail |
| Directory, phone list, members list | rows and visibility per community | a filled phone only if A's `phoneToKehila`/`showPhone` allow it |
| Mi Sheberach owners and hearts | owner list, heart refs | none |
| Seats, mazal tov, reminders, event-form audiences | targets resolved to the same person/family | none |
| **Dangling references** | 0 in each kind: `AL#` call personId, `AL#DON#..#pid`, `AL#DONTO`, tags, seats, MS, mazal tov, reminders, forms, invites, contact phone `pid` | none |
| Pid uniqueness | no pid twice in one community; alias sets <= 20 | none |
| `rollback` run vs `before` | untouched families byte-equal; touched: only traced edits | |
| Output | prints "IDENTICAL" or ids/counts only, never name, phone or email (a test greps for Hebrew letters and digits patterns) | |

Run on: dev data (both נריה communities, **01M6P read-only**: copy, never write) and, at live cut-over, on a fresh snapshot just before the apply.

### 2.6 Performance (moto + one measured dev run): 6 tests
Budget (165 families, 3 communities, avg 12 figures): request counts and wall time are asserted from a call counter on the boto client.
| Path | Budget |
|---|---|
| Community list | <= 2 Queries (links, M#) + 2 BatchGet (cards), BatchGet parallel; `UnprocessedKeys` retry test with a forced partial response; no per-family GetItem |
| Aliyot roster / report | same join once per request; no more reads than list + 0 |
| `family_of`, gabbai card, `member_tree` | <= 1 extra GetItem each vs today |
| Latency | list p95 on dev <= today's p95 + 100 ms (the design's own revisit trigger); measured 20 runs each, before and after |
| Item sizes | a 22-figure card < 20 KB; a 300 KB card + link < 400 KB; Transact of a split with N=3 <= 10 items |
| RRU | recorded, not gated: today ~100, expected ~215 per list |

### 2.7 Client and web scripted checks: 18 checks
(`npm_tests_remote.sh` for unit; Playwright on the dev web build via `~/tools/qa-browser` for screens.)
- Types/contract: `version`, `layerVersion`, `review`, join response with existing card: 3
- Old client against the new server: save, gabbai edit, 409 recovery, invite accept: 4
- New screens: join with an existing card (no duplicate family appears), merge review at invite, one-time `review` question (answer saves once, never reappears), consent copy "שינויים יופיעו בכל הקהילות של המשפחה" (Hebrew copy editor reviews), heart note (Q2): 6
- Web (PC) layout of the list and the card, RTL, no console errors; the list loads with the new request count: 3
- 409 and "try_again" 503 during freeze show the existing friendly error, not a raw message: 2

### 2.8 Manual QA sheet on dev (both communities, standing checklist)
Dev: **01M5Y נריה טסט** (writes ok) and **01M6P נריה** (live: **read-only**, look but do not save, no gabbai writes, no pushes). Every change in 01M5Y is repeated in the second only as a read check.

| # | Check | Pass |
|---|---|---|
| M1 | Member of both communities: edit a birth date in one; open the other: same value; no "copy" left | |
| M2 | Same member, change `directory` in A only: B unchanged | |
| M3 | Gabbai of A (gabbaiEdit on) edits a name: member and B's gabbai see it; consent screen text shown | |
| M4 | Gabbai of A with gabbaiEdit off: details read-only, gabbai layer (tags, classification) editable | |
| M5 | Gabbai of A opens the card of a family also in B: no sign of B anywhere (screen, export, error toast) | |
| M6 | Join a second community with an existing account: no new family, the card is shared | |
| M7 | Invite an existing account when the gabbai had made an accountless family: review shown to the member, one question, then gone | |
| M8 | Married son splits out: appears in the roster of every community of his father as דור ב׳ · עזב | |
| M9 | Delete account of an account in 2 communities: each community keeps its family (accountless), aliyot history intact | |
| M10 | Leave community A: family stays in A, A's gabbai rights per S4 | |
| M11 | Aliyot: next Shabbat suggestions and a recorded donation of a merged person resolve; yahrzeit appears once | |
| M12 | Mi Sheberach with a heart on a merged person; mazal tov and date reminder for a merged person | |
| M13 | Seats of a merged family; a seat claim | |
| M14 | Event form: the audience includes the merged family once | |
| M15 | Directory and phone list: phone shown only where that community allows | |
| M16 | Print (Shabbat sheet, week print) of a merged family | |
| M17 | Type a name with a composing keyboard (owner's exact steps) in the card; save in A, read in B | |
| M18 | Freeze: during `freeze`, a save shows "נסו שוב", reads work; after unfreeze the save works | |
| M19 | Old client build (previous store version) opens the list, edits a figure, saves | |
| M20 | Rollback rehearsal on a **copy** (not dev itself): flag off + rollback, compare with before | |

Devices (owner's Samsung Android beta, iOS TestFlight via Noam's lane, desktop web): D1 list loads and opens a card; D2 edit and save a figure and see it in the second community; D3 join a second community; D4 review prompt; D5 offline then reconnect (queued save gets a 409, handled); D6 old app version after the deploy; D7 screenshot/print path unchanged. Each on Android beta and web; iOS only for D1, D2, D6.

---

## 3. Fixtures (all invented; build in `server/tests/cloud/cards/fixtures.py`, also loaded into moto for `card_check`)

| # | Fixture | Covers |
|---|---|---|
| F1 | **"משפחת נבון"**: one couple (accounts uA, uB) in communities K1, K2, K3 with 22 / 21 / 5 figures, 0 shared pids, K3's copy is a thin 5 (couple + 3 kids) | the owner's real shape; matching high/medium; fill-ins; 3-community card; aliases 4 to ~12 |
| F2 | **Colliding in-tree ids**: `id` 3 and 7 mean different people in K1 and K2 | `idMap`, `of` remap, Mi Sheberach heart refs |
| F3 | **Spouse on a different account**: husband uA in K1, wife uC has her own F# in K1 and K2 (two households, one marriage) | S1, S2, adult-account grouping, disagreeing spouse figures |
| F4 | **Married son split**: parent card in K1+K2, son claimed out with his wife and 2 kids; one of the kids in K2's copy only | split Transact(3+N), Q5, parentCard mapping |
| F5 | **Accountless family** in K1 only, with children, gabbai blocks and an import key; plus one accountless family with the *same names* in K2 | D5, never merged automatically, low-match report |
| F6 | **Chain**: u1 in X, u1+u2 in Y, u2 in Z | S2 |
| F7 | **Differing deceased**: the father alive in K1, `deceased` in K2 and K3; `noKaddish` true in one copy | always reported; kaddish/yahrzeit tracing |
| F8 | **Aliases near the limit**: a figure with 14 aliases from past merges in K1 plus 8 in K2; a second with exactly 20 | B1 refuse, report flag > 15 |
| F9 | **Large card**: 20 children x 20 grandchildren with long notes near 300 KB | S10, B6 item size |
| F10 | **Account-deletion fork**: the card of F1 with only uB left; uA deletes the account | B3, fork into 3 accountless cards |
| F11 | **Same-community duplicate**: two F# in K1 with the same adults | S1 |
| F12 | **Old-shape payloads**: a tree PUT from today's client incl. `gabbai` blocks, `version` only | B4 |
| F13 | **Phone visibility**: a child phone with `phoneToKehila` on in K1, off in K2 | B7, N4 |
| F14 | **References**: AL service with a K2-copy pid, donation `DON#..#<pid>`, `DONTO`, reminder, mazal tov, form target, invitation personId, seat, Mi Sheberach owner, all on pids of the *losing* copy | B2 |
| F15 | **Missing card**: a link whose card was deleted | S7 |

Invented first names only (e.g. אברהם, רחל, דוד, מיכל, יוסף, שרה) with surnames like נבון, אלון, ברק; phones from a reserved range (e.g. 050-000-0xxx); no real member data; `card_check` snapshots of real dev data stay in memory and in `/tmp`, are never committed, and print ids and counts only.

---

## 4. Exit criteria

### Dev cut-over (gate before the apply on dev)
1. All blockers B1-B7 resolved in the design and the owner has approved the frames and Q1-Q6.
2. `card_merge_report` reviewed with the owner; every medium match and conflict has a decision; 0 refused groups unexplained.
3. Unit + integration + migration tests: 100 % pass on the runner, **and the whole existing server suite passes a second time with the flag on**.
4. Cross-community leak tests (2.3): 0 failures.
5. `card_check` on dev data: aliyot report and list **IDENTICAL**, or every difference traced to one filled field and approved by the owner (Q4); **0 dangling references**; rollback leaves untouched families byte-equal.
6. Performance (2.6): within budget on the runner and one measured dev run.
7. Rehearsal: freeze, apply, flag on, unfreeze on a **copy of dev** in under 10 minutes; rollback rehearsal passes.
8. Old client (previous release) smoke test passes.

### Dev stays on for a week, then live (gate before the live apply)
1. Zero open critical or major bugs from the dev week; QA sheet M1-M20 and device list D1-D7 all pass, both נריה communities.
2. `reconcile-cards` ran nightly in dev: 0 unrepaired differences and 0 `card_missing`.
3. A fresh `card_check` on the live snapshot just before the apply (read-only; 01M6P) meets criteria 5 above; the report on live data has no unreviewed medium/low group.
4. Freeze duration measured on live size; a rollback rehearsal on a live copy passes; PITR confirmed on; a snapshot taken.
5. Old store versions still in use are counted; if any are not compatible (B4), they are told to update before the apply, or the apply is held.
6. Deploy window chosen outside Shabbat and the harvesters' hours (Flow-Mapper, :3000 is a separate system; check the shared CLAUDE.md), the owner present or delegated in writing.
7. `legacyPeople` removed only after 30 days with 0 rollbacks and a final `card_check`.

---

## 5. Top 5 risks (QA view)

1. **Dangling references after the merge** (B1, B2): the aliyot side is covered, the other eight consumers are not; silent, shows weeks later as a missing reminder or donation.
2. **Cut-over atomicity** (B5): freeze and flag are not one DB-backed switch; non-API writers and warm Lambdas can write to the old shape.
3. **Rollback that is not exact** (B6): post-cut-over data, fill-ins and the 400 KB item limit.
4. **Cross-community leak** (B7): the facade joins a whole card; one forgotten key shows a gabbai another community.
5. **Wrong merges and field choices** (matching, S1, S2, Q3/Q4): a wrong merge looks fine in counts and is only seen by the family; the report review with the owner is the real control, `card_check` cannot prove a match is right, only that nothing else moved.

## Test count summary
Unit 34; server integration 86 (incl. 9 leak tests); migration 24; card_check tool 6; performance 6; client/web scripted 18; manual M1-M20 + devices D1-D7. **Automated total: 174.** Fixtures F1-F15.
