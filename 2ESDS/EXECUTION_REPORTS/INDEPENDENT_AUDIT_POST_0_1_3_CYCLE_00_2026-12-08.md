# Independent audit — 2ESDS post-0.1.3, cycle 00

Date: 2026-12-08  
Repository: MyFajr/2esds  
Audited branch: feature/android-gallery-ux  
Audited HEAD: d8d9ad7ef5ec3f98fbc241c3cc7e2d3937ba7826  
Target branch: delivery/android-installable  
Draft PR: https://github.com/MyFajr/2esds/pull/28  
Task: https://github.com/MyFajr/TZ/blob/main/2ESDS/CONTINUATION_TASKS/POST_0_1_3_DEEP_AUDIT_AND_PRODUCT_GAP_CLOSURE_2026-12-08.md

## 1. Verified evidence

- Branch comparison at audit time: 26 commits ahead, 0 behind.
- Existing PR search before creation returned no open PR for this route.
- GitHub Actions Quality gate run 47985958652 completed SUCCESS for the exact audited HEAD.
- Job steps passed: install, typecheck, lint, format check, tests, production build, package validation.
- Test output: 76 test files, 591 tests passed.
- Package validation log: 2esds@0.1.3, minApp 1.5.0, main.js 453.7 KiB, styles.css 13.7 KiB.
- package.json, manifest.json and versions.json were found aligned to 0.1.3 on the audited branch.
- isDesktopOnly is false.
- The installable package workflow was triggered by PR #28 at run 48015846457. At the time of this report it was IN_PROGRESS: rebuild started; subsequent quality, dist inventory, reproducibility, checksum and ZIP steps were still pending.
- Physical Android runtime was not tested and is explicitly waived by the owner; it is non-blocking and must not be requested.

## 2. Source files / code paths inspected

- src/core/palette/validate.ts
- src/core/palette/types.ts
- src/core/palette/engine.ts
- src/core/palette/contrast.ts
- src/core/palette/structural.ts
- src/core/visualization/types.ts
- src/core/visualization/build-render-plan.ts
- src/core/visualization/stylesheet.ts
- src/core/visualization/callout-styles.ts
- src/core/semantic-classes/ids.ts
- src/core/semantic-classes/registry.ts
- src/core/semantic-classes/types.ts
- src/features/navigation/category-cover.ts
- src/features/persistence/zip-container.ts
- scripts/eslint-annotations.mjs
- scripts/validate-package.mjs
- docs/phase-2/WORKLOG.md
- docs/phase-4/WORKLOG.md
- docs/phase-4/acceptance-report.md
- docs/architecture/decisions/004-semantic-inline-scope.md
- README.md
- AGENTS.md
- docs/stage-6/STAGE_1_7_EVIDENCE_LEDGER_2026-12-08.md
- .github workflow definitions and package checks.

## 3. Confirmed findings

### P0 — standard Callout contract incomplete

12 core families and several aliases exist. Current emitter still primarily applies a family accent, fixed border/radius/background alpha and title weight. It does not implement the complete independent color roles, full geometry, surfaces, nested/state/RTL/reduced-motion behavior, contrast diagnostics and previews required by Callout v1.2. Alias normalization is currently case-sensitive. RGB conversion does not uniformly cover every allowed color representation.

### P0 — Obsidian Callout variable compatibility

The manifest declares minAppVersion 1.5.0. Current emitter serializes --callout-color as an RGB triplet. Obsidian 1.13.0 changed this contract to a valid CSS color value. The supported minimum or serialization strategy must be corrected and tested. Official release note: https://obsidian.md/changelog/2026-05-28-desktop-v1.13.0/

### P0 — Palette validator has shallow nested validation and a dropped field

Root and semantic-role validation exists. Several nested palette bags are only checked as plain objects. paletteEffects is declared in PaletteV2 but is not copied into the normalized object in validate.ts. RenderPlan does not carry paletteEffects/accessibility end-to-end. $token.path is admitted by the color grammar, but complete resolution before CSS emission is not demonstrated. Nested CSS-bound values need strict typed validation.

### P0 — contrast audit is too narrow and disconnected

contrast.ts checks mainly opaque HEX against one solid background. Alpha compositing, token resolution, pairing with actual surfaces, worst-case gradient contrast and integration into import/apply diagnostics are missing. Unknown contrast must never be treated as pass.

### P1 — structural visual contract incomplete

Current structural.css supports a useful base: headings, code chrome, Mermaid host, table borders, lists, quote, links, paragraphs, separators, images and embeds. Full per-heading slots, complete body typography, separate inline/block code models, syntax token categories, Mermaid internal roles where stable, formulas, footnotes and expanded state/embedding coverage remain incomplete. The no-table-cell-background rule is implemented and must remain protected by regression tests.

### P1 — role token usage needs traceability

Palette engine emits an accent variable but semantic class rules do not currently consume it. Every accepted field needs a proven path to rendering or an explicit unsupported/deprecated diagnostic.

### P1 — stale docs and semantic scope comments

README reports version 0.1.1 while current package metadata is 0.1.3. The current evidence ledger still records 587 tests and ZIP 0.1.2. Stage 2/4 worklogs and registry comments retain pre-ADR-004 statuses. ADR-004 accepted inline scope for all 30 IDs on 2026-12-07; registry/types still mark scopes undecided. Update with dated amendments, preserving history.

### P1 — ZIP engine should not be replaced without evidence

The custom ZIP engine already contains useful controls: bounded archive/entry/total sizes, nesting depth and nested size budgets, safe path checks, duplicate-path rejection, symlink/special-file rejection, STORE/DEFLATE handling, CRC/SHA integrity and local/central directory consistency. Priority is real ZIP interoperability fixtures, fuzz/property tests and memory/CPU measurements. Keep a ZIP codec port; do not migrate libraries without a demonstrated defect.

### P1 — gallery category cover validation and preview

Confirm explicit cover IDs exist, match kind/category and are not trashed. Add predictable fallback. The palette preview needs to show the design system and not only unrelated swatches; keep lazy loading and bounded DOM.

### CI note

The ESLint workflow wrapper uses an eslint command with || true and later checks emitted JSON diagnostics. This currently allows reported severity-2 findings to fail, but it can mask ESLint process/config/runtime exit failures. Preserve diagnostics while propagating tool failures.

## 4. Architecture recommendations

- Keep the existing modular TypeScript architecture, pure core, RenderPlan and Obsidian adapters.
- Preserve Palette Schema v2.0; formalize nested sections in one JSON Schema Draft 2020-12.
- Run a bounded Ajv 2020 standalone-validator spike. Use build-time generated validation only if bundle delta and maintainability are acceptable; no schema compilation, eval or dynamic Function in plugin runtime.
- Keep a strict typed CSS emitter; no raw CSS strings from imported data.
- Use typed/versioned Callout schema and adapters, without adding Callout Markdown types.
- Use composition-aware contrast with alpha, real surfaces, token resolution and gradient worst cases.
- Keep the custom ZIP codec until interoperability/performance evidence justifies a swap.
- Maintain Reading View through Obsidian Markdown post processors and Live Preview through CM6 editor extensions.
- Keep Android physical runtime explicitly waived; automated compatibility checks remain required.

## 5. Documentation discrepancies

README version needs updating. Evidence ledger needs the correct 0.1.3 / 591 tests / exact CI SHA. Phase worklogs and old acceptance reports need dated status amendments to reflect ADR-004 and the current adapters. Do not rewrite history or claim host/device tests that have not occurred.

## 6. PR and package status

Draft PR #28 created by the connected GitHub session:
https://github.com/MyFajr/2esds/pull/28

Base: delivery/android-installable  
Head: feature/android-gallery-ux  
Head SHA at creation: d8d9ad7ef5ec3f98fbc241c3cc7e2d3937ba7826  
PR was explicitly created as Draft because P0 product gaps remain.

Package workflow triggered by the PR:
https://github.com/MyFajr/2esds/actions/runs/48015846457

Status at report creation: IN_PROGRESS. Do not treat package checks as passed until a completed successful run is verified.

## 7. Not verified

- Actual ZIP bytes/checksum independently downloaded and recomputed in this audit: NOT VERIFIED.
- Desktop host runtime: NOT VERIFIED in this audit.
- Android physical runtime: NOT VERIFIED — OWNER WAIVED / NON-BLOCKING.
- Final package workflow for PR #28: IN_PROGRESS when this report was written.

## 8. Next autonomous steps

The executor should continue with P0 Callout schema/emitter/version compatibility, strict palette schema and field traceability, contrast integration, and then the P1 items. After each coherent change: inspect diff, run focused tests and full check, commit/push, wait for the exact SHA CI, inspect logs/artifact, update evidence, and immediately continue to the next unblocked item. Never wait for another owner prompt.
