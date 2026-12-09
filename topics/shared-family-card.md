---
topic: Shared family card (one card per family, shared by all its communities)
related: [[decisions/architecture]], [[decisions/tree-names]], [[decisions/P153-community-members]], [[decisions/P170-members-invites-web]], [[decisions/P107-tree-life-status]]
status: SUPERSEDED 9.12 by linked copies (topics/linked-family-copies.md). Kept for reference.  Review page: https://claude.ai/artifact/EHCQum8e88ains8YvQaWA7. Nothing built. Architect (Opus) + QA 7.12; QA plan: [[topics/shared-family-card-qa]]
---
# Shared family card — design

Owner, 7.12: *"A family card belongs to its account(s) and is SHARED by all the communities the family belongs to. One card, no copies, no conflicts."*
Today every community stores its own copy of the family (`K#<k> | F#<familyId>`). The copies share no person ids: the owner's own family has 22 / 21 / 5 figures in 3 communities and 0 shared pids. Only the names of account holders are synced, as a stop-gap (`repo_members.propagate_names` / `copy_name` / `set_figure_name`).

---

## 0. Decisions in this design (read this first)

| # | Decision | Why |
|---|---|---|
| D1 | **The card is one item, `FAM#<cardId> \| CARD`**: the family's `people` (personal fields only), `adults`, `version`. | A tree is already one bounded attribute (≤ 300 KB, `MAX_TREE_BYTES`), versioned as a whole. Splitting it into an item per person would turn every save into a multi-item transaction and every read into a Query. |
| D2 | **The community keeps its existing item `K#<k> \| F#<familyId>` and it becomes the *link***: `cardId` plus the community's own data (the gabbai block for each pid, contact, consent, directory, gabbaiEdit, importKeys). The local `familyId` does **not** change. | Seats, `M#.familyId`, Mi Sheberach refs (`<familyId>#<id>`), invitations and messages keep resolving without a rewrite. |
| D3 | **Personal data is never copied into a link, and community data never onto the card.** No per-community summary or projection. | With no duplicated data there is nothing to copy outwards when the card changes: no Streams, no fan-out of summaries, so the "no conflicts" promise holds. |
| D4 | **Reads join the card and the link in the repo layer.** `list_families(k)`, `get_family(k, id)` and `family_of(k, user)` return today's shape: figures with their `gabbai` block merged back in, `contact`, `directory`, `gabbaiEdit`, `version`. | About 17 callers, `people_view`, aliyot, the directory and the clients stay as they are. The change sits in one place. |
| D5 | **Every family has a card, accountless families too.** A card with no adults has `ownerKehila = <k>` and is linked only from that community. | One code path. It also covers "an unregistered family stays in one community until an account claims it". |
| D6 | **Writes are synchronous.** The card is written with its own `version` check. When the card and a link must change together (claim, join, split, a gabbai's edit of the tree), one `TransactWriteItems` does it. The few side effects in other communities (the member's `displayName`, the tree-saved hooks) run right after the save, best-effort, and a nightly `reconcile-cards` job repairs any that failed. | N (the communities of a card) is 1–3. Streams would add a Lambda, IAM, a DLQ and replay logic for something that is synchronous today. |
| D7 | **No new GSI.** The link item sets `gsi1pk = FAM#<cardId>`, `gsi1sk = K#<k>`, which answers "which communities use this card". The account points to its card through `U#<userId> \| FAMCARD`. | gsi1 is already generic (exact pk lookups only) and projects ALL. |
| D8 | **Migration: cut-over per environment** (dev, then beta/live), not dual-write. A short freeze on family writes, the apply, then the feature flag on. The old `people` stay on the F# item as a frozen backup (`legacyPeople`) for 30 days. **Rollback** = flag off, then rebuild every F# copy from the card and its link. | A dual-write phase would itself need the cross-community fan-out this design removes. The rebuild is a pure function of what is stored, so rollback is exact. |
| D9 | **Old references keep resolving through aliases:** the card figure keeps one primary `pid`; the pids of the other copies join its `pidAliases` (as `tree_rules._merge_server_fields` already does). In-tree `id`s are mapped per community through the link's `idMap`. | ULID pids are unique worldwide, so the aliases can sit on the card. In-tree ids are made by the client and can collide between copies, so they are mapped per community. |

---

## 1. Ownership split: every field today

### 1a. Fields on a figure (`tree_rules.PERSON_KEYS` + `SERVER_KEYS` + `GABBAI_KEYS`)

| Field | Today | New owner | Note |
|---|---|---|---|
| `id` (in-tree), `relation`, `of`, `gender` | figure | **card** | the tree's structure |
| `hebrewFirst`, `nickname`, `surname` | figure | **card** | owner 7.12: two names, one per person |
| `fatherName`, `motherName` | figure | **card** | |
| `tribe`, `title` (rav) | figure | **card** | |
| `birth`, `deceased`, `death` | figure | **card** | |
| `ashkavaName`, `noKaddish` | figure | **card** | the family's own wording and wish (P112) |
| `barMitzvah` {date, parasha, manual, label}, `barMitzvahPassed` | figure | **card** | family facts (owner 3.11) |
| `figure` (avatar) | figure | **card** | |
| `phone` | figure | **card** | the number is personal; *who sees it* is the community's |
| `phoneToKehila` (a child's phone on the list) | figure | **link** (`phoneToKehila: {pid: bool}`) | ⚠ a visibility choice; recommend per community; the migration copies each community's value; a newly linked community starts at off |
| `ill` | figure | **card** | ⚠ **Q2**: a health fact set by the family; gabbaim of every community of the card would see it (members never do) |
| `userId` | figure | **card** | |
| `pid`, `pidAliases` | figure | **card** | aliases also carry the merged copies' pids (D9) |
| `importKey` | figure | **link** (`importKeys: {pid: key}`) | a list import belongs to one community |
| `gabbai.classification` | figure | **link** `gabbai[pid]` | |
| `gabbai.tagIds` (incl. built-in קבוע/אורח/עזב) | figure (or `M#.tagIds` once claimed) | **link** `gabbai[pid]` / `M#` (unchanged) | |
| `gabbai.aliyahName`, `active`, `eligibleFrom` | figure | **link** | ⚠ `aliyahName` is a name but, since 6.12, only a fallback when the figure has no Hebrew name; kept in the community |
| `gabbai.sheet` {barMitzvahShabbat, chatanShabbat, yahrzeits, notes} | figure | **link** | |

### 1b. Fields on the family item (`F#`)

| Field | New owner | Note |
|---|---|---|
| `familyId` | **link** (unchanged, local) | the card has its own `cardId`; a family created after the switch gets `familyId == cardId` |
| `adults` | **card** | the accounts that own the card; per community, "live adults" = `card.adults` ∩ live `M#` in k whose `familyId` is this link |
| `people` | **card** (personal) + **link** (`gabbai`, `phoneToKehila`, `importKeys`) | |
| `children` (legacy) | **card**, converted to `people` at migration | |
| `version` | **card.version** (tree) + **link.version** (community layer) | the API exposes `version` (the card's) and `layerVersion` |
| `createdAt`, `updatedAt` | both | |
| `parentFamily`, `parentPid` | **card** (`parentCard`, `parentPid`) | mapped from local family id to card id |
| `contact` {surname, firstNames, phones, emails, note, showPhones} | **link** | |
| `consent` {source: gabbai, at, by} | **link** | the gabbai vouches, per community |
| `directory`, `directoryBy`, `directoryAt` | **link** | visibility, per community |
| `gabbaiEdit` {value, at, by}, `gabbaiEditedAt` | **link** | ⚠ **Q1** |
| `importKey` | **link** | |
| `registered`, `liveAdultIds` | derived per community at read time | |

### 1c. Already outside the family (unchanged)
`M#<user>` (role, classification, tagIds, showPhone, displayName, familyId, canBroadcast, notify, seat settings), aliyot `AL#…` records, seats, messages, mazal tov, Mi Sheberach, date reminders, event forms: all community data under `K#<k>`. `U#<user> | PROFILE` is personal.

---

## 2. DynamoDB model

```mermaid
flowchart LR
  subgraph KA["pk K#A (community A)"]
    MA["M#u1  familyId=f1"]
    LA["F#f1  (link)<br>cardId=c9<br>gabbai{pid:…} contact consent<br>directory gabbaiEdit idMap<br>gsi1pk=FAM#c9 gsi1sk=K#A"]
  end
  subgraph KB["pk K#B (community B)"]
    MB["M#u1  familyId=f7"]
    LB["F#f7  (link)<br>cardId=c9<br>gabbai{pid:…} …<br>gsi1pk=FAM#c9 gsi1sk=K#B"]
  end
  CARD["FAM#c9 | CARD<br>adults=[u1,u2] people[] version"]
  U["U#u1 | FAMCARD  cardId=c9"]
  MA --> LA --> CARD
  MB --> LB --> CARD
  U --> CARD
```

### 2a. Items

| Item | pk | sk | Attributes |
|---|---|---|---|
| Card | `FAM#<cardId>` | `CARD` | `cardId, adults[], people[] (personal + pid, pidAliases, userId), version, createdAt, updatedAt, ownerKehila? (only while adults = []), parentCard?, parentPid?, review? (migration conflicts, 3c)` |
| Link | `K#<k>` | `F#<familyId>` (unchanged) | `familyId, cardId, version, gabbai{pid: block}, phoneToKehila{pid: bool}, importKeys{pid: key}, contact, consent, directory*, gabbaiEdit, gabbaiEditedAt, importKey, idMap{localId: cardId}, gsi1pk=FAM#<cardId>, gsi1sk=K#<k>`; during migration a frozen `legacyPeople` |
| Account → card | `U#<userId>` | `FAMCARD` | `cardId` (the card stays the account's even after it leaves every community) |

Size: a card is bounded by `MAX_TREE_BYTES` (300 KB) < 400 KB; a 22-figure card is ~10–15 KB; a link ~0.5–3 KB.

### 2b. Read access patterns (N ≈ 165 families)

| Pattern | Today | New | Cost / latency |
|---|---|---|---|
| Community list (רשימה), the gabbai's people base | Query `K#k` `F#` (full families) + Query `M#` | Query `K#k` `F#` (links, small) ‖ Query `M#`, then BatchGet N cards (⌈165/100⌉ = 2 calls, parallel; retry `UnprocessedKeys`) | +1 round trip (~15–30 ms). RRU: today ≈ 100; new ≈ 20 (links) + ~165 → about +30–60%, cents a month |
| Aliyot roster (`with_persons`) | same | same (one join) | same |
| Directory / phone list (`member_phone_rows`) | families + members + profiles BatchGet | + card BatchGet | same + 2 calls |
| `hidden_from_members`, simchas, tags, admin lists, invites service | `list_families` | via the facade | same |
| Push audiences (`visibility.in_audience`) | memberships only | **unchanged** | 0 |
| Event-form audiences (`audience_families`) | families | facade | as the list |
| A member's own tree (`family_of`) | Get M# → Get F# | Get M# → Get link → Get card (or `U#…/FAMCARD` → card, parallel with M#) | +1 GetItem |
| Gabbai's family card (`core.families.get`) | Get F# + BatchGet M# | Get link → Get card ‖ BatchGet M# | +1 GetItem |
| Read-only tree from the directory (`member_tree`) | Get F# + … | Get link → Get card | +1 GetItem |
| Search | client-side over the list | unchanged | 0 |
| Which communities use card X | n/a | Query gsi1 `FAM#<cardId>` | 1 Query |

**Caching:** one join per request (already the pattern). No cross-request cache and no summary: the list needs the people anyway (aliyot needs births, tribes, yahrzeits), so a summary would be nearly the whole card and would bring the copies back. Revisit only if the list's p95 worsens by more than ~100 ms; the first step then is running the 2 BatchGets in parallel threads, not denormalising.

### 2c. Write paths

| Write | Items | How |
|---|---|---|
| Family saves its tree (`update_people`) | card | `Update` with `version = :v`; then, best-effort, for each link (gsi1): `sync_member_names(k)` and `run_tree_saved_hook(k)`. **`propagate_names`, `copy_name`, `set_figure_name` are deleted.** |
| Gabbai edits the tree (gabbaiEdit on) | card + link | Transact(2): card `version` check, link `SET gabbaiEditedAt` |
| Gabbai block / tags / classification (`set_family_gabbai`) | link (+ M#) | link `version` check; the guarded M# write is unchanged |
| Contact, consent, directory, gabbaiEdit | link | as today |
| Create an accountless family (gabbai, import) | card + link | Transact(2): Put card (`ownerKehila=k`), Put link |
| Claim a figure / join / accept an invite | card + link + M# (+ U#FAMCARD) | Transact(≤4) |
| Split (married son claims out) | parent card + new card + one link per community of the parent card + U#FAMCARD | Transact(≤ 3 + N) ≤ 100 items; see Q5 |
| Merge two families (gabbai) | links + cards | directly only when **both cards are accountless** (single community, as today); merging into a card with an account goes through the account (3c review) |
| Delete a family (gabbai) | link | deletes the link; the card only when it has no adults and no other link |
| Account deletion | card(s) + U# | adults pruned, `_forgotten` on pidAliases; a card left with no adults and **more than one link is forked**: each community gets its own accountless card (accountless = one community) |
| Member leaves a community | M# (+ link) | the card is untouched; the link stays as an unregistered family of that community |

Limits: `TransactWriteItems` 100 items / 4 MB; the largest case is a split with N links (N ≤ 3 in practice). Versioning: card `version` for the tree; link `version` for the community layer. Old clients send the family `version`: a tree PUT checks it against the card; gabbai-layer writes check the link's `layerVersion`.

**Why not Streams:** the only effects outside the item are `displayName` (M#) and the tree-saved hooks, in 1–3 communities, done synchronously today. Streams would add a reader Lambda, IAM, a DLQ, ordering and replay, and visible lag. The nightly `reconcile-cards` (read-only by default, `--apply`) repairs a missed side effect. Switch to Streams only if side effects outgrow the request time.

---

## 3. Identity and linking

### 3a. Who owns a card
- **The card's `adults`** (accounts) own it and edit everything on it, from any community.
- **An accountless card** is owned by its `ownerKehila`: only that community's gabbaim edit it; it is never linked elsewhere.
- **Claiming** a figure on an accountless card: the account enters `adults`, `ownerKehila` is removed, `U#…/FAMCARD` is written.

### 3b. Sharing a card with a second community
1. **The account joins community B** (request or group link): on approval, if `U#<user>/FAMCARD` exists, B's link points to **that card**. No new card. B's gabbai starts with an empty community layer.
2. **B's gabbai invites an existing account:** the same; the gabbai never sees the card before the invitee accepts.
3. **B's gabbai created a card first (P170 "new family") and then invites:** on accept, if the account already has a card, **B's card is merged into it** with the 3c review (owner 7.12: "a conflict can only arise at invite time, and the member governs"). B's link is re-pointed, B's pids become aliases, the accountless card is deleted.
4. **An accountless family** stays in its one community until an account claims it.

### 3c. Merging the existing duplicates (migration, and step 3 above)

**Grouping:** union-find over all F# items, keyed by the **adult accounts** only, never by another figure's `userId`. A group whose self/spouse figures disagree is **not merged** and goes to the report.

**Matching figures between copies:**

| Level | Rule | Action |
|---|---|---|
| certain | same `userId` | merge |
| high | same position relative to matched anchors (`relation` + `of`) **and** `normalize_name(hebrewFirst)` + `gender` + `_births_agree` | merge |
| medium | name + gender + position equal, birth missing on one side | merge, **listed in the report** |
| low / none | anything else | kept as separate figures, listed in the report |

**When copies differ, per field:**
1. Non-empty beats empty (owner 7.12; never "most recent wins").
2. Dates: the more complete wins. `deceased`/`ill`/`noKaddish`: true wins, but a differing `deceased` is **always** reported.
3. Two different non-empty values: the copy **last edited by the family itself** wins; otherwise the copy in the account's earliest community. The losing value is kept under `review: [{pid, field, values}]` and the app asks the member **once**. Never silently final.
4. Gabbai blocks are not merged between communities: each moves into its own community's link.

**References that must resolve after the move:** aliyot calls `personId`, `AL#DON#…#<pid>`, `AL#DONTO {pid: to}` (through `roster.alias`); tags (gabbai block / M#); seats (unchanged by D2); Mi Sheberach `ownerPersonId` and heart refs `<familyId>#<id>` (rewritten through `idMap`); mazal tov targets, date reminders, event forms, contact phone `pid`.

---

## 4. Consent and permissions

| Who | Personal fields (card) | Community layer (link) |
|---|---|---|
| An adult of the card | edit, from any community | sets `directory`, `gabbaiEdit`, `phoneToKehila`, `showPhone` **per community** |
| Gabbai of A, card has an account, A's `gabbaiEdit` on | edit (shows everywhere; the consent screen says "שינויים יופיעו בכל הקהילות של המשפחה") | edit A's layer |
| Gabbai of A, `gabbaiEdit` off | read only | edit A's layer |
| Gabbai of A, accountless card owned by A | edit | edit |
| Gabbai of A, about B's layer | **never visible**: the API returns only A's link; `review`, `ownerKehila` and the list of linked communities are never sent to a gabbai | none |
| Member of A | `member_view` as today | directory rules as today |

---

## 5. Migration plan

1. **Report (read-only), `tools/card_merge_report.py --env dev|beta`:** groups, matches by confidence, field conflicts, references that would not resolve. Ids and counts only. Reviewed with the owner.
2. **Code behind `FEATURE_SHARED_CARDS`:** the facade (D4) and new write paths; the old path untouched while off.
3. **Proof on an in-memory copy, `tools/card_check.py`** (the `left_tag_check` pattern): before (current code, stored data) vs after (new code, data after `migrate_cards --apply` on the copy). Compare community list rows; the **aliyot report** (next 4 Shabbatot × dorB × simcha + coming cards, pids mapped through aliases) **IDENTICAL**, or each difference traced to one merged field (Q4); the directory, the members list, `member_ids` and member counts; Mi Sheberach owners; `hidden_from_members`; 0 dangling references.
4. **Apply in dev:** freeze family writes (503 `try_again`, reads stay up), `migrate_cards --apply`, flag on, `card_check` live against the before-snapshot, unfreeze. Minutes.
5. **QA in dev** ([[topics/shared-family-card-qa]]); a week of use.
6. **Beta/live:** the same, `card_check` just before the apply.
7. **After 30 days:** remove `legacyPeople`.

Idempotent (deterministic card ids, conditional puts, linked families skipped); dry-run by default; **rollback** = flag off + `migrate_cards --rollback` rebuilds each `F#.people` from card + link and checks it equals `legacyPeople` for untouched families; PITR as last resort. Never `db:install --force`.

---

## 6. Open questions for the owner

| # | Question | Recommendation |
|---|---|---|
| Q1 | Is the family's permission for gabbaim to edit (gabbaiEdit) per community, or one for all? | **Per community.** An allowed gabbai changes the shared card; the consent screen says so. |
| Q2 | Is "ill" (the heart) on the shared card, seen by the gabbaim of every community of the family? | **On the card.** Members never see it. Say so beside the heart. |
| Q3 | When old copies hold two different values, pick by the rules and ask the member once, or ask before anything? | **Pick by the rules, mark it, ask once.** Nothing silently final. |
| Q4 | Merging fills empty fields from other copies, so a community's aliyot can change. Approve differences traced to one filled field, or require identical? | **Approve traced differences**; the rest IDENTICAL. |
| Q5 | A married son who splits out: does his new card stay in every community of his father's card (as דור ב׳ · עזב)? | **Yes**, so no roster loses him. |
| Q6 | Who may change a shared card's structure (add/remove people, relations)? | **Only the card's accounts.** Gabbaim with consent edit details; merging only for accountless families. |

Other risks: a wrong low-confidence match (never merged automatically; report reviewed first); the 20-alias limit (report flags > 15).

---

## 7. Effort

| Phase | Content | Dev-days |
|---|---|---|
| 0 | Owner review | 0.5 |
| 1 | `card_merge_report` | 2–3 |
| 2 | Card/link items, facade, write paths, name sync rewritten, tests | 7–9 |
| 3 | `migrate_cards`, `card_check`, `reconcile-cards` | 4–5 |
| 4 | Client: join with an existing card, merge review at invite, `review` prompt, consent copy | 4–6 |
| 5 | Dev cut-over + QA | 2–3 |
| 6 | Beta/live cut-over, remove `legacyPeople` | 1–2 |
| | **Total** | **~22–30** |

Main schedule risk: matching figures across copies. Run the read-only report first to measure it.

Critical files: server/cloud/repo_families.py, repo_family_admin.py, repo_members.py, core/families.py, tree_rules.py, people_view.py, modules/aliyot/roster.py; tools/left_tag_check.py (pattern).

---

## 8. Design changes after QA review (7.12)

QA review: [[topics/shared-family-card-qa]] (7 blockers, 11 should, 6 nits). Architect's answers below. **The key change is to D9:** ids stay local to each community. The card has its own ids; each community's link maps them (`pidMap`, `idMap`), and the facade translates on every read and write. Every consumer keeps seeing today's ids, so no stored reference is rewritten. This resolves most of B1, B2, B3 and B7.

### 8a. Blockers

| Finding | Change | Effort |
|---|---|---|
| B1 alias cap (20) drops pids | Aliases move off the card to the link: `pidMap {cardPid: localPid}` + `pidAliases {localPid: [...]}`, no cap, nothing dropped. Test: every referenced pid remains in the link maps after any merge; `card_check` counts dangling refs per kind = 0. | +0.5 d |
| B2 consumers read raw pid/familyId | No consumer changes: the facade (`core/cards.py`) returns local `pid`, in-tree `id` and `familyId`. New figures after cut-over get local = card ids. The consumer list becomes a test inventory (0 dangling before and after, per consumer). | net 0 |
| B3 pids not unique after split/fork | A pid is unique within a community and resolved only through that community's link, never globally. Fork copies the card; split moves the map entries so the son's local pid doesn't change. Reconcile/card_check: no duplicate local pid in a community. | +0.5 d |
| B4 old clients | (a) one integer `version = card.version + link.version`; mismatch → 409; new clients may send both parts. (b) `cards.split_payload` on every tree PUT/import: community fields go to the caller's link only if a gabbai, never to the card; colliding client ids get new card ids. (c) 409 body = the family as the caller's community sees it. Old-shape payload tested for every write path. | +2 d |
| B5 flag + freeze not atomic | One stored switch `SYS#CARDS \| STATE` (off/freeze/on), consistent read, ≤ 5 s cache, one guard `repo._family_write_guard()` for API, workers, hooks, importer, tools and the migration. Sequence: freeze → wait 10 s → quiet 60 s → snapshot → apply → card_check → on. | +1 d |
| B6 rollback exactness / 400 KB | Backup in a sibling item `K#k \| LEGACY#F#<id>` (split above 380 KB; never `F#` prefix). Rollback writes F# from what the facade served (defined for new families too). `--rollback --verify` classes: untouched = byte-equal; merge fill-ins = listed by (pid, field); edited after apply = listed against the edit audit. Tested right after apply and after a day of scripted writes. | +1.5 d |
| B7 facade leaks other communities | New D11: one output whitelist per audience (`cards.view_for`). Never sent: cardId, maps, other communities' aliases, review/ownerKehila (review only to the card's adults), legacy*, updatedBy, foreign parentCard, userId of adults not live in k. Contract test fails on any extra key; 9 leak tests. The integer version can show *that* something changed, not what (accepted). | +1.5 d |

### 8b. "Should" items that change the design

| Finding | Change |
|---|---|
| S1 two F# of one community in a group | Never merged by the migration; at most one link per (card, community), enforced at write time; goes to the report. |
| S2 chains in grouping | Group only by the same adult pair, or one adult whose self figure matches; longer chains go to the report. |
| S3 card id | New ULID per group on first apply, stored on links; reruns skip linked families. |
| S4 family leaves community A | A's link becomes read-only for A's gabbai (except A's layer) while the card has an account elsewhere. |
| S5 split vs "gabbai sees a card only after invite" | Explicit exception: B sees only what it showed of the father's figure (names, relation, gender, birth, דור ב׳ · עזב); no phone, no ill. Owner decides under Q5. |
| S6 side effects idempotent | Every post-save hook listed and made idempotent (conditional puts by pid), tested twice; nightly reconcile in `infra/modules/jobs` with an alarm. |
| S7–S10 | Missing card: skip + log; delete vs join race: conditional delete, reconcile collects orphans; orphan gabbai blocks ignored then pruned; caps: a merge over a cap is refused and reported. |
| S11 performance | List ≤ 2 batch reads, p95 ≤ +60 ms; own tree ≤ 3 GetItems. |
| N3/N4 | Differing `noKaddish`/`ill` always reported; `phoneToKehila` kept per community, never OR-ed. |

### 8c. Decision rows, updated
- **D2:** link unchanged; pre-migration copy in sibling `LEGACY#F#<id>`, never on the link.
- **D4:** the facade joins, translates ids both ways, splits write payloads, returns only the audience's whitelist.
- **D6:** synchronous, idempotent hooks, nightly reconcile with an alarm.
- **D8:** one stored switch read by every writer; apply only in freeze after a quiet period; rollback in three exactness classes.
- **D9 (replaced):** ids are local to each community; the card holds only card ids, no aliases; consumers unchanged.
- **D10 (new):** one integer version for old clients; split versions optional; 409 = the family as the caller's community sees it.
- **D11 (new):** per-audience output whitelist with a contract test.

### 8d. Effort, updated
Report 3–4 · card/link code 11–14 · migration tools 6–7 · client 4–6 · dev cut-over + QA 3–4 · beta/live 2–3 · review 0.5. **Total ≈ 30–39 dev-days** (was 22–30).
