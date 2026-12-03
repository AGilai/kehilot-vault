---
topic: Invites service (הזמנות — שירות נפרד)
group: Community & people
related: [[P169-invites-flow]], [[P130-invites]], [[P153-community-members]]
---
# Invites service — functions first (3.12 night)

Decisions: [[decisions/P169-invites-flow]] (row 3.12 ~21:10 "restart from A to Z") · earlier: [[decisions/P130-invites]]
**What:** member management's invitation system as its own server module (`server/cloud/modules/invitations/`) + a typed web
client (`src/invitations/`), no screens. The designer draws the two views (create, status) on top of it.
**Status:** built 3.12 night on branch `feat/invites-service` (worktree `~/work/kehilot-wt-invsvc`), tests green on the runner; not merged, not deployed. Client: `src/invitations/` (model, api, fixture; not a UI module, so outside src/modules). API.md section "Invites service".

## Domain
An **Invitation** is a ledger row the service owns (`K#<k> | IVS#I#<id>`), over a **carrier**: today's `INV#<code>` record. The
carrier is what the app's links, short codes, previews and accept already use, so every invite the service makes works with
the live app, old links and the install gap (each carrier has a 6-character short code, shared links too).

| field | meaning |
|---|---|
| `id`, `code`, `inviteCode` | ledger id; the carrier's 10-char code; its 6-char short code (always) |
| `kind` | `family_card` (an adult on an existing card) · `family_new` (a card made now, then its adults invited) · `individual` (one person: phone or email) · `shared` (one link for many) |
| `role` | `member` · `listener` · `tech` (gabbai never: appointment only) |
| `classification` | **always sent, never a default**: `א` / `קבוע` / `אורח` for a member; `''` only for a listener or tech, and only when sent |
| `approval` | `shared` only: `gabbai` (each person asks; a gabbai approves) or `direct` |
| `target` | `{familyId?, pid?}`; an individual also keeps the typed `name` on the row — no contact (see privacy) |
| `label` | shared links only: the gabbai's own name for it (≤40) |
| `channel` | last send: `whatsapp` · `email` · `sms` · `copy` |
| `createdBy`, `createdAt`, `expiresAt`, `uses`, `usesLeft` | as today's carrier (one use for a person, 1–50 for shared) |
| `groupId` | `family_new`: the adults' invites made with one card share it (the card's `familyId`) |
| events | `created → sent → opened → registered → joined \| requested → approved \| declined`, plus `revoked`, `expired` |

`status` = the furthest event reached; `revoked` and `expired` win unless the person already joined. Shared links count their
people instead: `{opened, registered, joined, requested, approved, declined}` (one row per person under the invite).

What each kind writes (all through today's primitives, nothing parallel):
- **family_card** `{familyId, pid}` → a personal link to that adult (P130/P145 carrier, `familyId`+`pid`, one use, 30 days).
- **family_new** `{family: {surname, his?, her?, tribe?, phones?, consent: true}, invite: ['his','her']}` → the card is made first
  (`families.create_unregistered`, as "הוספת משפחה"), then one personal link per named adult. More people later = `family_card`.
- **individual**, member: phone → a one-person card (name, gender, the phone on the card as the gabbai's add-family stores it) + its
  personal link; email → a P153 email invite (`mail: {first, surname, email}`; the family is made at accept). Listener/tech: a plain one-use link; the
  contact is not stored.
- **shared** `{approval, uses, days}` → `gabbai`: a P130 request link; `direct`: an ordinary general link (tech: 1 use, ≤7 days, as today).

Classification at accept (fixes the 3.12 "son joined unclassified" case): a personal link's carrier now keeps the classification and the
claim applies it as an approval does (`א` on the figure, קבוע/אורח → the membership's built-in tag, `_folded_class`). A request link's
classification is copied onto the request and is the approval's default when the gabbai sends none.

## API (management = gabbai or tech of k; everything else 403/404 as today)
| route | what |
|---|---|
| `POST /v1/kehilot/{k}/admin/invitations` | create, body per kind (above) + `role`, `classification`; 201 `{invitation}` (family_new: `{familyId, invitations[]}`) |
| `GET  …/admin/invitations?status=&kind=&classification=&createdBy=me\|<userId>` | `{items, counts: {status, kind, classification, createdBy}}`, newest first; includes live invites made by the old screens (`legacy: true`) |
| `GET  …/admin/invitations/{id}` | one row with its events (and a shared link's people) |
| `POST …/admin/invitations/{id}/sent {channel}` | records a send (the client opened WhatsApp/mail/copied) |
| `POST …/admin/invitations/{id}/resend {channel}` | same code again (never a second code); 409 `invite_not_live` when used/gone |
| `POST …/admin/invitations/{id}/extend {days}` | new expiry 1–30 days from now (carrier, marker and short code together) |
| `DELETE …/admin/invitations/{id}` | revoke (carrier + short code + P145 in-app invite); a legacy code works too |
| `PUT …/admin/invitations/{id} {classification?, label?}` | change while live; the same code (the carrier changes with it) |
| `POST …/admin/invitations/check` | dry run before a new card: `possibleDuplicates [{familyId, surname, adults}]` (same phone, or same surname + same adult first name; a surname alone is none). Also returned by `family_new` and a phone individual. Never blocks |

List extras for P170: `?familyId=&pid=` filters, `?q=` (name, code, short code, label), `?expiring=<days>`, `?limit=&cursor=` (`total`, `next`);
the answer also has `creators {userId: name}` and `persons {familyId: {pid: {id, status, code, inviteCode, expiresAt, classification, channel?}}}`
(each card person's newest invitation, for the members list's state column). A shared link's detail lists its people
`responses [{userId, requestId, state, at, hasCard, name?}]`; every list row of a shared link has its `people` counters.

**Sending (P170 Q7): the server sends nothing** — no email, SMS or WhatsApp. P153 email invites never sent mail either (the gabbai's
mail app does). `sent`/`resend` only record that the client opened WhatsApp/mail/SMS or copied the message. A server-sent email would
need SES wiring (Terraform) and an owner decision.

Public side — **unchanged routes, so no Terraform and no app change**: resolve = `GET /v1/invite-codes/{short}` / `GET /v1/invites/{code}`;
accept = `POST /v1/invites/{code}/accept`; sign-up = `POST /v1/auth/code-signup`. They now call lenient module hooks
(`invite_opened`, `invite_registered`, `invite_accepted`, `join_request_answered` from approve/reject) that write the ledger events.
"Opened" = one of the two resolve routes answered a live code: at most one event per invite per 10 minutes, no IP, no user agent, no
name (the existing code-lookup rate limits still apply first).

## Mapping onto today
| today | becomes |
|---|---|
| `POST /v1/kehilot/{k}/invites` (general, request, mail) and `…/admin/community/families/{id}/link` | still work; the new create covers them all with an explicit classification |
| `GET …/invites` (P139 table) | still works; the new list also shows those rows (`legacy`) |
| `repo_members.create_invite / accept_invite / accept_family_invite / accept_mail_invite / accept_request_invite` | reused as the carrier; family claim + request now carry `classification` |
| JoinRequests approve/reject | unchanged API; the approval defaults to the request's classification; the hook marks the ledger |
| P145 in-app invite (`app_invites.offer`) | offered for every personal link the service makes, as the community screen does |

## Privacy
Management only. Logs carry kehila id, kind and counts — never a name, phone, email or code. Phone and email are normalised as today
(`phones.normalize_phone`, `mail_invites.email_of`) and stored only where today's invites store them (the card's contact; the P153 carrier).
The ledger keeps `target.name` only for listener/tech individuals (as the P153 carrier keeps names). Rows go with the TTL of the carrier + 90 days.

## Open questions (safest default taken)
1. Individual by **email** as member: P153 email invite (family made at accept, address-locked) — or a card up front like phone? *Default: P153.*
2. Listener/tech invites: classification forced to `''` (sent explicitly). Should a listener be invitable as קבוע/אורח? *Default: no.*
3. `family_card` invites the card's adults one by one (no "whole family" link). *Default: personal only; the old family link stays in the community screen.*
4. A suspected duplicate on `family_new`/phone individual: the service never blocks or hides; it returns the list for the screen. Should it also land in the gabbai's "to check" task (P130 owner 20:47)? *Default: the screen shows it; no task yet.*
5. The community screen's link list doesn't show service links (module boundary); the new status view does. Retire the old list when the screens land?
6. Should the server send the email itself (SES)? *Default: no; the client opens the gabbai's mail app.*
7. Shared/listener links have a short code that resolves (`GET /v1/invite-codes`), but code sign-up (`/v1/auth/code-signup`) still takes only personal and email invites: someone on a shared link signs up the ordinary way, then accepts. *Default: as today.*

## Next (not built tonight)
- P170 (9) one "waiting for you" counter = join requests + accounts without a card + possible duplicates + unclassified families: it reads the
  community module's data (duplicates, classes), which this module may not import; needs a core read or a hook. Next.
- A server-sent email (Q6), and the old screens moved onto these routes (then retire `GET …/invites`).

## Design note (no decisions here)
The service is a module (imports core only); core gained thin facades (`core.invites`) for the carrier, card, normaliser and accept
pieces, the same way `core.invites` already reaches `app_invites`. The landing page needs nothing new: the preview it already reads
names the community, the person (personal link / email) or `request: true`. Status is read, not pushed: a list call reads the ledger
rows and the carriers in two batched reads, so a used/expired/revoked carrier shows correctly even if a hook was missed.
