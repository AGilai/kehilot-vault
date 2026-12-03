# 3.12.2026 · Template roster field

Draft [PR #27](https://github.com/AGilai/kehilot/pull/27) is on `noam/template-roster-field` at `810ce216`. It implements the request in [[P144-message-templates]]. The proposed layout and Hebrew/English copy are in `docs/TEMPLATE-ROSTER-FIELD.md` in the app branch. The field source is set from the existing detail chip, and the fill step reuses family search and the message preview. Choose one person, a recorded couple or the family name. Whole name and surname-only scope reuse the saved token's bold and color.

Only eligible directory families in the current community and channel are listed. Name details are fetched after a family is selected. The reusable template stores no chosen identity. The field supplies wording and does not select a recipient. Existing template and designed card paths remain separate.

Static checks passed. Design, Hebrew copy and owner review plus TypeScript, client, API and fixture browser checks are pending. Browser acceptance is `tests/web/template-roster.mjs` on a cloud fixture export. After review, deploy the server contract first. No release or physical-device check yet.
