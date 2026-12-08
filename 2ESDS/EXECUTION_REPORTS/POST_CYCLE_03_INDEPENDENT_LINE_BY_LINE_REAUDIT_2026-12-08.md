# 2ESDS — независимая перепроверка cycle 03 и полного соответствия Stage 1–7

Дата: 2026-12-08  
Product repo: MyFajr/2esds  
Branch: feature/android-gallery-ux  
Exact HEAD: 4bba290d89071a6fc574afa738be357c0ef9d259  
PR #28: OPEN / DRAFT / NOT MERGED  
Task: https://github.com/MyFajr/TZ/blob/main/2ESDS/CONTINUATION_TASKS/POST_CYCLE_03_FULL_STAGE_1_7_SPEC_CONFORMANCE_AND_PR_COMPLETION_2026-12-08.md

## 1. Проверенные результаты cycle 03

- CI run 48075850698: SUCCESS на exact HEAD 4bba290.
- Quality job 147510513626: typecheck, lint, format, test, build, validate all PASS.
- Raw Vitest log: 89 test files / 807 tests passed.
- Package run 48075860841: SUCCESS на exact HEAD; job 147510548940, все шаги completed/success: fresh build, quality gate, manifest/version, dist inventory, reproducibility, SHA-256, ZIP integrity.
- PR #28 exists, OPEN/DRAFT/NOT MERGED, base delivery/android-installable, head 4bba290, mergeable=true.
- Compare: 50 commits ahead, 0 behind.
- Package ZIP проверен внутри workflow runner; отдельный downloadable Actions artifact не найден.
- Android physical runtime and manual Desktop host QA: NOT VERIFIED — OWNER WAIVED / NON-BLOCKING.

## 2. Почему утверждение cycle 03 “all P0/P1 closed” не подтверждается полностью

### F01 Callout v1.2 incomplete

Primary owner file has exact mandatory geometry in §§4–8. Current ADR-013/typed model do not include all:
- top/bottom and independent per-side border controls;
- title alignment;
- body line-height;
- separate heading/body padding and external margins;
- compact/standard/spacious padding, max-width/alignment;
- complete role-specific contrast for header/content/link/icon/border/focus and continuous gradient worst case.

Current ADR-013 is also based on the statement that the owner's specification was not found. The primary file is available in this conversation and its SHA-256 is recorded in the continuation task. ADR-011 is exclusively token-level syntax highlighting and cannot justify deferring Callout geometry. Therefore P0-A/DONE and the ledger's Callout deferral by ADR-011 are not source-faithful.

### F02 Stage5 P0 sort/filter omitted incorrectly

Stage5 §9 lists nine item sorting choices; §10 lists category, favorites, global-only object kind, modification date filters, optional source and validity filters; §29.1 explicitly sets Core-03 “basic sorting and filtering” to P0 and says all §9 sortings plus basic filters. Current main-view-renderer exposes three sorts (name, updatedAt, lastOpenedAt) and two filter fields (favoritesOnly/recentsOnly). LibraryViewPreferences.itemSort has five values, not the nine options. ADR-018's G05/G06 decision that broader filter/sort choices are outside the Gallery contract contradicts the canonical Stage5 source and cannot be accepted as a final disposition.

### F03 Visible commands remain non-functional

Source review of current register-actions.ts confirms:
- action.object.update-metadata returns warning without changing description/tags;
- action.category.update-metadata returns warning because fields are absent;
- action.search.history.clear is an explicit no-op warning;
- action.library.refresh reports “Library refreshed (in-memory)”.

Some may be hidden/disabled where not supported by schema, but they must not be displayed as enabled working actions. Object metadata update is a canonical command and must be implemented or honestly unavailable.

### F04 Icon metadata is not consumed by UI button

ButtonProps includes iconKey; createButton in components.ts does not render iconKey. main-view-renderer passes iconKey from action visual metadata, but the component emits only text and accessible name. Therefore G-07 “icon key” data is not proven to be visually applied. 121 visual records have stage5-proposal origin; their real host icon availability and rendering need an evidence-based review.

### F05 Canonical schema artifact absent

ADR-014 explicitly chooses a handwritten validator implementing the Draft 2020-12 subset “by behavior, not by a schema document”. There is no canonical Palette JSON Schema Draft 2020-12 file in the repo tree. This weakens schema evolution and conformance between import, editor, validator, test fixtures and downstream tooling. The current decision should be re-evaluated. Preferred path: canonical JSON Schema 2020-12 + build-time Ajv2020 standalone generated validator; no runtime Ajv compilation/eval. A handwritten runtime validator may remain if it is tested against that canonical schema and the standalone bundle measurement justifies it.

### F06 Stale and contradictory documentation

- ADR-013 says the primary Callout owner spec was unavailable; update the decision context with the actual source hash and field mapping.
- Evidence ledger says the full Callout geometry/icon matrix is deferred via ADR-011; that ADR only defers token-level syntax highlighting.
- ADR-018 excludes G05/G06 despite Stage5 P0 Core-03 sort/filter requirements.
- Stage2 WORKLOG still says ADR-002 PROPOSED and scopes undecided; inspect current ADR-002/ADR-004 and code, then add a dated supersession.
- Stage4 acceptance report and contract-traceability still describe Callout tokens and Reading View/Live Preview as partial/old; rebind with dated current evidence.
- Stage1–7 audits are historical and must receive current-SHA addenda, not be overwritten.

## 3. Verified safe architecture that should be preserved

- TypeScript modular monolith, pure core, immutable RenderPlan and distinct Obsidian adapters.
- Palette and Background remain independent.
- LibrarySession/registered action wrapper centrally awaits flushPending and performs snapshot rollback on persistence failure. Source inspection confirms the wrapper around registered actions; do not incorrectly classify every internal void session.afterMutation() as a persistence failure. Preserve and test this centralized transaction boundary and ensure every mutating action is in its persistent-write set.
- Callout --callout-color version adapter uses public API version; keep the version-adaptive behavior and tests.
- ZIP engine and security limits are retained; do not swap a codec without evidence.
- PageSize=50/cursor continuation and Gallery category quick-chip fixes exist; verify the exact behavior against Stage6 6.3.
- Activity Log durable path and undo/version API surfaces exist in current code; re-audit behavior rather than carrying forward old AUD-008/009 unchanged.

## 4. Primary source audit baseline

Read in this audit:
- owner main 2ESDS visual-system source (SHA a387f318…5513);
- owner Callout v1.2 source (SHA 18579362…a8fc);
- Stage5_7 UX/UI master specification, including sections 9–12, 25.1.3, 29.1, 30 (5.1–5.8);
- Stage6 sub-specs 6.1–6.7;
- Stage7 master 7.1–7.7;
- Stage1–7 detailed audits, current PR and cycle03 report;
- ADR-011, ADR-013, ADR-014, ADR-018;
- current source paths for callout contract/contrast, main renderer, shared-ui components, action registration, library session and persistence types.

This is not yet a full one-row-per-paragraph source matrix; the new continuation task requires the next executor to generate that exhaustive matrix before marking all stages complete.

## 5. External technical research

- Obsidian's official Callout help explains native Callouts, aliases, nested Markdown and custom CSS. --callout-color needs correct host format. Official Obsidian 1.13.0 changelog documents the CSS color format transition.
- Official Obsidian docs distinguish Reading View Markdown post processors from Live Preview CodeMirror 6 editor extensions; separate adapters remain correct.
- Ajv docs state Draft 2020-12 is not backward-compatible in the same Ajv instance with earlier drafts and is configured through Ajv2020. Standalone generation creates validators that run without initializing Ajv at runtime and avoids Function-based runtime compilation.
- WCAG 2.2 SC 1.4.3: ordinary text contrast 4.5:1 and large text 3:1. SC 1.4.11: meaningful UI component and graphical-object contrast 3:1 against adjacent colors.

Sources:
https://help.obsidian.md/Editing+and+formatting/Callouts
https://obsidian.md/changelog/2026-05-28-desktop-v1.13.0/
https://docs.obsidian.md/Plugins/Editor/Markdown%20post%20processing
https://docs.obsidian.md/Plugins/Editor/Editor%20extensions
https://ajv.js.org/json-schema
https://ajv.js.org/standalone.html
https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html
https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html

## 6. Conclusion and next work

CI/package success is real on exact SHA 4bba290. It does not mean all Stage5 Core P0 and Callout v1.2 source clauses are complete. PR #28 exists but remains Draft; its current body overstates completion and links Callout geometry deferral to the wrong ADR.

Next executor must use the linked autonomous task: close the confirmed P0 gaps, compare each atomic requirement in Stages 1–7, update evidence and docs, update PR body, and mark PR Ready for Review only after acceptance evidence is honest and exact-SHA checks are green. No merge/release/tag is authorized by this task.

