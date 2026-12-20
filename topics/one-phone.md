---
topic: One phone per person (owner 9.12)
related: [[decisions/architecture]], [[topics/linked-family-copies]]
status: PR49 merged and shipped disabled in 0.1.220; included in 0.1.221; live migration pending
---
# One phone per person

Owner 9.12: "per person there is only one phone in the system; we ask for it once and populate it everywhere." The owner saw it asked several times during onboarding.

## Current status — 20 December 2026

The 19 December owner decision supersedes the profile-as-source fix below: the person's card owns the number; the account keeps a locator; linked community figures keep references. Shared family contacts contain non-person/shared numbers. API phone fields remain derived compatibility projections, and existing PIDs/privacy switches survive.

- PR49 approved, merged as `1b45041e` and deployed disabled in0.1.220; included in published0.1.221 (`e1bdc93a`, main log `96202a56`). Deployment records retain `PHONE_CARD_MODEL=0`; no live migration/enablement receipt was found.
- Final peer review: no source merge blocker; 5,331 server tests, 47 synthetic Chromium/WebKit browser checks passed; no WhatsApp sends. Admin MemberCard was inaccessible in fixture mode. Codex cloud receipts also cover 4,609 server tests, 615 overlapping focused tests, 5,300 client tests, typecheck/platform exports and Terraform validation.
- Old-backup rehearsal stopped safely on two families (unmatched label; conflicting personal values); no apply, temporary resources deleted. The backup predates owner phone corrections, so do not treat these as proven remaining live defects. Confirm fresh data, rehearse a fresh backup, then obtain owner approval of a fresh private GLOBAL live plan before apply/postcheck/flag switch. PITR is enabled.
- Nonblocking source follow-up: assess duplicate management rows for the same number with PID-linked and unlinked entries, without breaking intentional same-number relatives.
- Authoritative source/operator details: [phone handoff](https://github.com/AGilai/kehilot/blob/main/docs/PHONE-MODEL-REVIEW-HANDOFF.md), [implementation](https://github.com/AGilai/kehilot/blob/main/docs/ONE-PERSON-PHONE.md), [PR49](https://github.com/AGilai/kehilot/pull/49). Latest shared sync note: [[handoffs/2026-12-20-release-sync]].

## Findings (9 December historical code audit)
- **Stores:** A = profile `U#|PROFILE.phone` (account holders); B = per-community switch `M#.showPhone/phoneAsked`; C = figure `people[].phone` (+ `phoneToKehila`, `gabbai.phoneBy`); D = family `contact.phones[{e164,pid?}]`; plus new-community request and seat holder. **Nothing copies a number between A, C and D.**
- **Core gap:** no claim path (claim_items, split_items, _approve_into, accept_mail_invite, attach_figure, own_card) copies the number the gabbai or spouse typed (C or D) into the person's profile. The figure number goes hidden ("מנוהל בחשבון") and the person is asked again. `put_phone` never writes the figure.
- **Join Check without a number:** JoinFamily and the listener request card turn the "show in the phone list" switch on even when no number exists, and then never ask for one.
- **Prompt counts by flow:** (a) gabbai invite by phone: 2 prompts + a retype; (b) request link: 1 after approval, listener card: switch on with no number; (c) spouse joining a registered family: up to 3; (d) second community: 1–2, and the card's number is ignored.
- Invite by phone (service.py:285) stores the number without the figure's `pid`.

## Historical fix (CTO, delegated 6.12; source model superseded 19.12)
- Source of truth for an account holder = profile phone; the figure phone of a figure with a userId is a server-owned mirror in every community (clients can't overwrite it).
- On every claim: if the profile is empty, seed it from the claimed figure's phone, else from a contact entry with that figure's pid (consume the entry); if the profile is set, mirror it onto the figure.
- `put_phone` mirrors to the account's figures in every community.
- **Switch rule:** a change by the person keeps their per-community "show" switches; a change by someone else (gabbai, spouse on a child) resets that figure's `phoneToKehila`/`phoneBy`.
- One shared "phone step" in every join path: with a known number, no field (only this community's switch, number masked); else one field pre-filled from the card; the switch is disabled while the field is empty. JoinMail sends the switch, so the Home card doesn't ask again. The Home "phoneAsk" also fires when the switch is on but no number exists. The new-community form pre-fills from the profile.
