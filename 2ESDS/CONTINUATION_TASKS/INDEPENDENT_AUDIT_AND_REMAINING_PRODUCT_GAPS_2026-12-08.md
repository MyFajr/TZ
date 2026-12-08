# 2ESDS — Independent Product Audit, False-Closure Correction & Final Architecture Decisions

**Created:** 2026-12-08  
**Repository:** \`MyFajr/2esds\`  
**Branch under audit:** \`feature/android-gallery-ux\`  
**Audited HEAD:** \`3e67a6a18ed4b6b0a0f64c7ca97bf7eb6cc83c75\`  
**CI run:** \`47982886961\` — SUCCESS for the exact audited SHA  
**Previous execution report:** \`MyFajr/TZ/2ESDS/EXECUTION_REPORTS/STAGE_1_7_FULL_GAP_CLOSURE_FINAL_2026-12-08.md\`  
**Previous task:** \`STAGE_1_7_AND_ORIGINAL_PRODUCT_FULL_GAP_CLOSURE_2026-12-08.md\`  
**Purpose:** independently verify Grok's latest “available Stage 1–7 code closed” claim against the original owner-approved product requirements and actual source. Correct remaining implementation, schema, security, testing, release and documentation gaps.  
**Execution:** autonomous iterative closure; do not stop at an audit or plan.

---

## 0. Critical correction to the previous completion claim

The latest commit and CI are real, but the statement “available code Stage 1–7 closed / READY queue empty” is not supported by the evidence currently in the repository.

Verified baseline:
- HEAD is \`3e67a6a18ed4b6b0a0f64c7ca97bf7eb6cc83c75\`.
- GitHub Actions run \`47982886961\` succeeded for that exact SHA.
- The CI job ran dependency installation, Typecheck, Lint, Format check, Test and Build. It did **not** run \`npm run validate\`, \`npm run check:full\`, \`npm audit\` or \`npm audit --omit=dev\`.
- Commit message reports 587 tests; this is the automated test count, not a physical Obsidian/Android acceptance result.
- Feature branch is 19 commits ahead and 0 behind \`delivery/android-installable\`.
- GitHub returned no open PR for this feature branch at the time of this audit. The report correctly lists PR creation as a blocker; do not claim a PR exists.
- Manifest/package/versions currently say plugin version \`0.1.2\`, minAppVersion \`1.5.0\`, \`isDesktopOnly:false\`.
- The last commit modifies shipped \`dist/2esds/main.js\` and ZIP but leaves plugin version at \`0.1.2\`. The project’s own Android master task says to bump the patch version when shipped code changes and not reuse a version for a different shipped build. Resolve this before issuing a new installable artifact.
- The final report lists a ZIP SHA-256, but its provenance must be independently recomputed from the exact archive bytes and compared to the file manifest. Do not copy a hash from an earlier report.
- Android device and Desktop Obsidian runtime tests are explicitly not verified. The original owner product contract calls Android compatibility mandatory. A device test can remain a release gate or an explicitly accepted owner-deferred gate, but cannot be called PASS.

**Important:** a green CI result proves only the checks actually run by that workflow. It does not prove complete Callout v1.2, complete Palette Schema consumption, visual fidelity, Obsidian host integration, Android compatibility, or package identity.

---

## 1. Normative source files — read before editing

Use the following owner-provided documents in the current conversation and current repository documents. Preserve their terminology and section numbering.

1. \`2ESDS_ТЗ_семантические_классы_и_визуальная_система.txt\`, version 1.1, 2026-12-02:
   - §§0–6: product boundaries and exactly 30 semantic classes;
   - §§7–14: structural visual contract (H1–H6, inline/block code, syntax highlighting, Mermaid, body typography, standard Callouts, tables, lists, links, formulas, images, footnotes);
   - §§15–18: independent palette design system, minimum token groups, CSS scope, theme invariance, accessibility, Android and effects;
   - §§19–20: exclusions and prohibitions;
   - §§21–26: stage boundaries, test levels, acceptance matrix, autonomous execution and report requirements.
2. \`2ESDSCallout_специф_согласов_v1.2(1).md\`: approved standard Obsidian Callout contract, exactly 12 visual families, aliases, palette tokens, geometry, surfaces, header/content, icons, spacing, effects, state/nesting, RTL, reduced motion, accessibility, schema and acceptance.
3. Current accepted repository ADRs, including:
   - \`docs/architecture/decisions/001-modular-monolith-and-toolchain.md\`
   - \`docs/architecture/decisions/002-semantic-markup-format.md\`
   - \`docs/architecture/decisions/003-durable-undo-redo-and-object-versions.md\`
   - \`docs/architecture/decisions/004-semantic-inline-scope.md\`
   - \`AGENTS.md\`, accepted Stage 5–7 UX/UI product spec, current schema docs and worklogs.
4. Existing Android installable master task and the prior full-gap closure task.
5. Current source, tests, package scripts, exact GitHub Actions run and release artifacts.

**Precedence:** owner-approved requirements and accepted ADRs are normative. Source code is not proof of conformance merely because it exists. Historical worklogs are evidence of history, not current product truth. Where an actual conflict exists, document it and choose the least destructive contract-preserving resolution. Do not invent JSON field names.

---

## 2. P0 — Palette validation is currently lossy and incomplete

### 2.1 Confirmed loss of accepted semantic-role properties

File: \`src/core/palette/validate.ts\`.

The validator currently normalizes a semantic role using only:

\`\`\`ts
normalizedRoles[classId] = { color };
\`\`\`

But \`PaletteColorRole\` declares optional \`weight\`, \`size\`, \`surface\` and \`accent\`. The validator discards all of these even if supplied by an imported palette. The RenderPlan builder then cannot recover them. This is a real data-flow loss, not merely missing CSS.

Required:
1. Validate each supported field with its correct type/range.
2. Preserve accepted fields in the normalized result.
3. Carry them through RenderPlan and the renderer where the product contract says they are visual.
4. Add round-trip tests proving validation → normalized model → RenderPlan → CSS preserves each field.
5. Reject invalid values with a path-specific diagnostic; do not silently drop them.

### 2.2 Confirmed paletteEffects loss

The Palette type declares \`paletteEffects\`, but \`validatePaletteV2()\` does not copy it into the normalized result. The latest evidence ledger calls \`paletteEffects\` metadata-only, but the actual validator currently drops the field. A field cannot be “documented metadata” if it disappears during validation.

Required:
- Decide from the accepted schema whether it is supported visual data, metadata-only, or deferred.
- If metadata-only, preserve it as metadata and explicitly document that it does not affect rendering.
- If visual, validate and implement it end-to-end.
- If unsupported/deferred, reject or warn explicitly and preserve source data only where schema compatibility permits.
- Add import/export/migration tests.

### 2.3 Arbitrary token bags are not adequately validated

The current validator checks the main semantic role color but accepts optional bags such as \`typography\`, \`surfaces\`, \`borders\`, \`spacing\`, \`structural\`, \`code\`, \`mermaid\` and \`callouts\` largely by checking only that they are objects. The structural renderer then passes some strings directly into generated CSS variables.

This creates two problems:
- malformed values may be accepted and silently ignored;
- CSS-bound values may contain unsafe fragments such as semicolons, braces, \`url()\`, raw declarations or other CSS syntax.

Required:
1. Define typed schemas and strict per-token validators for every field that reaches CSS.
2. Restrict CSS values to safe canonical forms: validated colours, bounded numeric dimensions, enumerated border/blend modes, approved font-family values, approved icon IDs and explicit structured gradients/effects.
3. Do not allow arbitrary CSS strings, URLs, HTML, SVG or script payloads in palette files.
4. Add hostile input tests for semicolon injection, braces, \`url()\`, \`expression()\`, malformed functions, NaN/infinity, negative/out-of-range dimensions and unknown fields.
5. Make the validator return actionable diagnostics with exact JSON paths.
6. Ensure failed import does not partially mutate the library.

### 2.4 Accessibility data is not connected to enforcement

A contrast helper exists in \`src/core/palette/contrast.ts\`, and the Palette schema declares accessibility settings. The current validator does not call the contrast helper. The ledger reports accessibility as metadata, but the original visual contract requires contrast and readability.

Required:
- Define which background/surface each text role is compared against.
- For normal text, enforce or diagnose WCAG AA 4.5:1; for large text 3:1; for relevant non-text controls/icons/borders use 3:1 where applicable.
- For gradients and multi-layer backgrounds, calculate worst-case contrast over the rendered text region or provide a conservative diagnostic/fallback; an average colour is not acceptable.
- Do not silently auto-change the owner's colour choices. Provide diagnostics and an explicit safe fallback policy.
- Ensure alpha is composited over the actual fixed background before calculating contrast.
- Add fixtures for dark saturated, bright saturated, gradient and translucent surfaces.
- If a particular surface cannot be analysed exactly, mark contrast as unknown and explain why.

---

## 3. P0 — semantic styling is too limited for the accepted role model

Files:
- \`src/core/palette/engine.ts\`
- \`src/core/visualization/build-render-plan.ts\`
- \`src/core/visualization/types.ts\`
- \`src/core/palette/structural.ts\`
- semantic CSS rules and adapter stylesheet.

Current source maps semantic roles mainly to \`color\`, optional \`weight\` and \`size\`. \`surface\` and \`accent\` are not carried into the plan or CSS. The current class rule is essentially a foreground colour. The original product spec requires palettes to be complete visual systems, not merely 30 text colours.

Required:
1. Create a schema-to-render traceability matrix for all 30 roles and all supported role properties.
2. Implement accepted role surface/accent properties using namespaced CSS variables and scoped rules.
3. Keep each role's meaning stable; never add or rename an ID to obtain a visual effect.
4. Ensure the palette remains self-contained: it must not rely on active Obsidian theme variables for its fixed colours.
5. Preserve the exactly 30 approved IDs and their order/groups: 6 + 8 + 4 + 5 + 7.
6. Verify \`st-fo\` (foreign-language text) and \`st-lt\` (letter/grapheme including a single character) are supported in all relevant render modes.
7. Test unknown IDs and unsupported class combinations without mutating source text.
8. Add end-to-end fixtures with visibly different role surface/accent values and assert actual generated styles.

---

## 4. P0 — Callout v1.2 is not implemented by the current CSS builder

This is the most significant remaining product-contract gap.

Files:
- \`src/core/visualization/callout-styles.ts\`
- \`src/core/palette/types.ts\`
- \`src/core/palette/validate.ts\`
- \`src/core/visualization/types.ts\`
- \`src/core/visualization/build-render-plan.ts\`
- \`src/core/visualization/stylesheet.ts\`
- \`tests/unit/visualization/callout-styles.test.ts\`.

Current \`callout-styles.ts\` resolves essentially one RGB accent colour per family, then hardcodes shared CSS choices:
- border: \`1px solid rgba(...,0.45)\`;
- radius: \`0.5rem\`;
- background: \`rgba(...,0.08)\`;
- title weight: \`600\`;
- body inherits text colour.

It does not consume the full Callout v1.2 contract. The tests verify 12 families, aliases and palette-derived RGB only; they do not prove independent per-family surfaces, body/title/icon/border colours, shape, spacing, effects, RTL, nested states or contrast.

### Required Callout contract

Implement only the 12 approved visual families:
\`note\`, \`info\`, \`tip\`, \`warning\`, \`danger\`, \`success\`, \`question\`, \`example\`, \`quote\`, \`abstract\`, \`bug\`, \`todo\`.

Preserve approved alias mappings. In particular \`failure\`, \`fail\`, \`missing\` use the \`danger\` family without changing Markdown. Unknown and third-party types must remain untouched.

Support the approved data model and visual roles:
- independent base/accent, surface/background, body text, title text, border, icon and link/control contrast where required;
- shared defaults plus partial per-family overrides;
- border presence, sides, width, opacity, style and logical RTL-aware sides;
- per-corner radius where supported;
- solid, transparent, gradient and separated header/body surfaces with safe fallback;
- shadows, glow and approved effects with reduced-motion safety;
- title/body padding, typography, alignment and spacing;
- native icon preservation by default, optional approved built-in Lucide IDs only;
- compact/standard/spacious sizing without fixed widths that break Android;
- open/collapsed, title-only, nested and interactive focus states;
- predictable scope and cleanup when palette changes or is removed.

### Critical schema rule

The Callout v1.2 document explicitly says its conceptual groups are not approved JSON field names. The exact JSON Schema must be designed and recorded in an ADR before implementation. Do not invent property names or pretend a loose \`Record<string, unknown>\` is a complete schema.

Required sequence:
1. Extract the normative fields and acceptance points from Callout v1.2.
2. Propose a versioned typed schema with defaults, optional fields, per-family overrides and validation.
3. Add an ADR and schema document with compatibility/migration policy.
4. Verify that every supported field reaches the RenderPlan and generated scoped CSS.
5. Add a test fixture for all 12 families with deliberately distinct colours/surfaces/geometry; assert all expected output values.
6. Add tests for aliases, unknown custom types, nested blocks, user-defined titles, collapse, RTL, theme switching, contrast and cleanup.
7. Verify actual Obsidian DOM/API behaviour on the minimum supported Obsidian version and a current version before relying on internal classes or CSS variables.

Do not create the 32 decorative Callouts, new Callout Markdown types, new semantic IDs, custom block delimiters, \`:::\` syntax, or note rewrites.

---

## 5. P0 — Structural visual system remains only partially implemented

Current \`structural.ts\` adds heading sizes, code background/colour/font family, Mermaid container background/colour, table borders, lists, blockquotes, links and horizontal rules. This is progress, but it does not close the original visual contract.

Create a field-by-field implementation status for:

### Headings H1–H6
- independent text colour, size, weight, line height, top/bottom spacing;
- optional background, border, underline or decorative accent when accepted;
- nested semantic spans must not break heading metrics;
- responsive long-heading wrapping.

Current implementation mainly sets sizes and a shared weight. It does not establish independent colour/line-height/spacing for each heading.

### Code
- separate inline code and block code;
- separate inline surface, text, font, weight, padding and radius;
- block surface, text, font, size, line-height, padding, border/accent, radius/shadow;
- long lines must not expand the note; preserve safe horizontal scrolling within the block;
- support unlabelled and indented code blocks;
- syntax token colours for the supported Prism/CodeMirror token groups and languages;
- unknown languages degrade to readable plain monospace;
- do not create a custom programming-language parser or duplicate Obsidian's highlighter.

Current implementation sets common \`code\` and \`pre\` variables/rules only. The previous report explicitly admits token-level syntax highlighting is not implemented. This is not a closed requirement in the original spec.

### Mermaid
- do not replace or re-register Obsidian's native Mermaid renderer;
- distinguish raw Mermaid source in editor from rendered diagram in Reading View;
- support only the surrounding host/container chrome if native diagram internals cannot be safely themed;
- document that limitation accurately;
- test rendered SVG sizing, overflow and contrast on supported Obsidian versions.

Current code only sets a \`.mermaid\` host background/foreground. It does not prove Mermaid diagram internals follow the palette.

### Body typography and other structures
Audit and implement the accepted slots for:
- body text and paragraph rhythm;
- table headers and text-only role differentiation by column;
- lists, nested lists and task states;
- blockquotes;
- links, visited/hover/focus states;
- formulas;
- images/media/embeds;
- footnotes;
- separators and other native Markdown structures.

**Table prohibition:** never set independent background fills for table cells, rows or columns. Differentiate foreign word, pronunciation/IPA, translation and example columns using text colour/typography only.

---

## 6. P1 — Background and category covers: honest degradation is not full feature closure

### Background preview

File: \`src/features/navigation/background-preview.ts\`.

The latest fix correctly stopped inventing gradient stops and angles for simplified legacy records. It now renders their stored base colour as a solid fallback. This is honest degradation, but it does not reconstruct the original appearance.

Required:
- preserve the explicit \`legacy-solid\` degraded state and explain it in Details/preview UI;
- never show a synthetic gradient as though it were the original;
- verify all modern Background payload effect types use the exact same production RenderPlan as note rendering;
- test order, blend mode, opacity, fallback, missing provider, unsupported effects and malformed payload;
- verify preview does not mutate source records or note assignments;
- ensure switching preview never leaves old CSS variables behind.

### Category cover

File: \`src/features/navigation/category-cover.ts\`.

The current \`resolveCoverItemId()\` returns any non-empty explicit \`coverItemId\` without checking whether the item exists, belongs to the current category and kind, or is trashed. The current tests do not cover stale, cross-category or trashed references.

Required:
- validate explicit cover ID against the actual repository record, correct kind, category membership and non-trashed state;
- deterministic fallback when a cover becomes stale after move/trash/delete/restore/import;
- test persistence after reload and concurrent revisions;
- ensure the UI has a real, reachable cover selection workflow if manual cover selection is supported by the accepted UI spec; otherwise do not expose misleading controls;
- Background covers must use canonical Background preview;
- Palette cover must show a meaningful palette preview (including the palette's fixed note surface/background, primary text and representative semantic/callout roles) rather than only 12 colour cells. Keep it bounded and lightweight;
- test all cover states using a real DOM implementation or sufficiently faithful DOM assertions, not a stub that only checks a returned string.

---

## 7. P1 — CI quality gate must match the claimed quality gate

Current \`.github/workflows/ci.yml\` runs Typecheck, Lint, Format, Test and Build. It does not run \`npm run validate\` or \`npm run check:full\`. It also uses an annotation wrapper around ESLint with \`|| true\`; verify that the wrapper reliably fails the job on all ESLint errors and does not mask a process failure.

Required:
1. Add the package validator to CI after production build.
2. Add full dependency audit and production-only audit as a separate scheduled/PR gate or explain and implement an equivalent risk-based policy. Do not make a network-flaky audit silently non-blocking.
3. Ensure Lint cannot report success when ESLint itself failed or the report file is malformed.
4. Keep clear per-step logs.
5. Add workflow coverage for pushes and pull requests to the intended integration/delivery branches.
6. Re-run all gates on the exact final commit and record step-level results.

Mandatory commands on final HEAD:
- \`npm ci\`
- \`npm run typecheck\`
- \`npm run lint\`
- \`npm run format:check\`
- \`npm run test\`
- \`npm run build\`
- \`npm run validate\`
- \`npm run check:full\`
- \`npm audit\`
- \`npm audit --omit=dev\`

Do not claim all commands ran unless logs prove it.

---

## 8. P1 — versioning, archive provenance and release integrity

The current shipped source changed at commit \`3e67a6a\`, but manifest/package/versions still identify the artifact as \`0.1.2\`. The previous master task requires a patch version bump when shipped code changes. Resolve this by preparing a new patch release candidate (expected next version \`0.1.3\`, unless repository history reveals it is already used).

Required:
1. Check all version history and choose the next unused version.
2. Update \`package.json\`, \`manifest.json\`, \`versions.json\`, install guide and ZIP name consistently.
3. Build from a clean checkout of exact final HEAD.
4. Ensure \`dist/2esds/main.js\`, manifest, styles and versions are generated from that exact source, not manually edited.
5. Check the ZIP structure matches the install guide and the intended Obsidian plugin folder.
6. Extract the archive and verify the four plugin files.
7. Recompute SHA-256 for each packaged file and the entire ZIP archive.
8. Verify the SHA256 manifest matches the extracted files.
9. Record ZIP byte size, file inventory, archive hash and source SHA.
10. Ensure no \`data.json\`, notes, vault content, secrets, source maps, tests or unrelated files are included.
11. Add an automated package provenance check so the ZIP cannot drift from the exact source build.
12. Do not publish a Git tag/GitHub Release unless the accepted delivery task explicitly authorises it.

The report's previously stated archive SHA-256 must be recomputed, not copied. A Git blob SHA-1 is not the archive SHA-256.

---

## 9. P1 — real Obsidian host compatibility

The original product specification states Android compatibility is mandatory. The latest report marks Android device and Desktop host as blockers. These statuses must remain NOT VERIFIED until real tests are performed.

Use official Obsidian extension points:
- Reading View: Markdown post processor.
- Live Preview: CodeMirror 6 editor extension.
- Source mode: source Markdown remains editable and unchanged.
- Obsidian mobile has no Node/Electron APIs; runtime bundle must not depend on them.

Official references:
- Editor extensions: https://docs.obsidian.md/Plugins/Editor/Editor%20extensions
- Markdown post processing: https://docs.obsidian.md/Plugins/Editor/Markdown%20post%20processing
- Mobile development and Android WebView inspection: https://docs.obsidian.md/Plugins/Getting%20started/Mobile%20development
- CodeMirror 6 guide: https://codemirror.net/docs/guide/

Required host test matrix:
- actual Obsidian Desktop current stable;
- actual Obsidian Android current stable;
- minimum supported version where practical;
- Reading View, Live Preview, Source mode;
- all 30 semantic IDs, combination rules and malformed syntax;
- all 12 Callout families and aliases;
- theme switch without palette appearance changing;
- multiple notes/leaves/popouts and cleanup;
- apply/remove Palette and Background independently;
- restart/reload persistence;
- ZIP import/export and failure recovery;
- narrow mobile viewport, keyboard, touch and accessibility.

For Android, use an actual device/WebView. Desktop mobile emulation is supplemental only. Record app version, device, Android/WebView version, plugin SHA, ZIP SHA and evidence. If no host/device is available, finish every other task and leave this item NOT VERIFIED with the exact next owner action.

---

## 10. Architecture decisions — selected approach

Keep the current feature-oriented modular monolith with typed ports/adapters. It is the best fit for a small Obsidian plugin and can be extended without introducing framework weight.

### Keep
- TypeScript strict types and pure core engines;
- one canonical Palette schema and one canonical Background schema, kept independent;
- RenderPlan as the normalized boundary between validated data and platform rendering;
- Vanilla TypeScript/native DOM for the library UI;
- Obsidian's native Markdown post processor for Reading View;
- CodeMirror 6 ViewPlugin/decorations for Live Preview;
- current persistence repository and plugin-data adapter;
- CSS variables under \`--esds-*\`, scoped to ESDS-owned roots;
- existing action dispatcher and feature modules.

### Change
- replace loose \`Record<string, unknown>\` bags for visual tokens with versioned typed schemas and validators;
- make RenderPlan field-complete and traceable to schema;
- make every unsupported/deferred token explicit instead of silently dropped;
- separate palette design tokens from universal core behavior;
- use one canonical renderer for note, preview, Details and category-cover representations;
- extract large UI renderer responsibilities incrementally where it materially improves testability; do not rewrite the entire UI.

### Do not add
- React/Vue or another UI framework;
- a second persistence system;
- a new Markdown parser for all of Obsidian;
- new semantic IDs;
- decorative Callouts;
- a runtime dependency without a measured need;
- a new ZIP library just because it is newer.

### ZIP decision from current research

Keep the current ZIP adapter/interface and custom implementation for now. Do not replace it without measured evidence.

If host compatibility, streaming or memory testing shows a real limitation:
1. Evaluate \`@zip.js/zip.js\` first for streaming readers/writers, incremental writing and Zip64. Its current npm listing reports 2.25.1, BSD-3-Clause and no direct dependencies.
2. Evaluate \`fflate\` as a smaller pure-JS alternative; its current npm listing reports 0.8.4 and streaming ZIP support.
3. Compare actual Android WebView support, bundle size, peak memory, cancellation, archive limits, malformed ZIP behaviour and maintenance.
4. Keep the chosen engine behind the existing ZIP port so it can be replaced without changing UI or persistence.
5. Preserve strict zip-slip, entry count, nesting, per-entry and total uncompressed-size, compression-ratio and decompression-bomb limits. A library does not automatically make untrusted archives safe.

References:
- zip.js: https://www.npmjs.com/package/@zip.js/zip.js
- fflate: https://www.npmjs.com/package/fflate

The package README itself warns that declared uncompressed sizes must be checked before extraction and that decompression can expand substantially. Retain the project's own bounds and never trust ZIP metadata alone.

---

## 11. P1 — semantic contract and stale docs

The current semantic registry still contains comments that say scope remains “undecided until ADR-002 is accepted”, while ADR-004 is ACCEPTED and defines the 30 inline IDs. Update stale comments/worklogs without deleting history.

Required:
- make comments reflect ADR-004's accepted scope;
- preserve all 30 IDs, order, five groups, definitions and combination matrix;
- verify no class is silently styled in an unsupported combination;
- preserve code/link/image/Markdown exclusions;
- retain source Markdown unchanged;
- update obsolete Stage 4/6/7 docs as superseded, with links to current evidence;
- keep one current requirement traceability ledger bound to exact HEAD.

---

## 12. Required test evidence

Create a full matrix with columns:
\`Requirement | Owner source section | Implementation files | Status | Test type | Test name | Exact SHA/run | Evidence URL | Remaining limitation\`.

Test types must be distinct:
- unit;
- host-independent integration;
- simulated DOM;
- Obsidian Desktop host;
- physical Android;
- physical accessibility/manual.

At minimum add tests for:
- semantic role field preservation and safe validation;
- all palette schema token groups;
- CSS injection and malformed tokens;
- contrast on fixed surfaces and gradients;
- all 30 semantic IDs;
- full Callout v1.2 schema and all 12 families;
- alias and unknown-type safety;
- background payload and legacy degraded fallback;
- stale category covers and category ownership;
- cover preview output content;
- independent Palette/Background apply/unapply and reload;
- note assignments migration/backup/restore;
- ZIP roundtrip, checksum, traversal, bombs, cancellation and rollback;
- package version consistency and reproducible artifact.

Do not inflate test counts by counting the same fixture in multiple suites. Report exact test suite totals and command output.

---

## 13. Autonomous iterative execution protocol

The owner has explicitly authorised the agent to continue through logical tasks without waiting for another message.

After every coherent work unit:
1. inspect the exact diff and source;
2. add meaningful regression tests;
3. run focused tests;
4. repair failures;
5. run relevant complete checks;
6. update the traceability ledger;
7. commit and push to the feature branch;
8. verify GitHub Actions on the exact SHA;
9. immediately continue with the next unblocked task.

Do not stop after the audit, first commit, green CI, or a progress report if more safe independent work remains. Do not invent microtasks. Do not claim background work after the execution session ends.

Only stop when:
- all code, tests, schemas, docs, CI and package tasks feasible in the current environment are complete; and
- remaining tasks require a real Obsidian host/device, permission, or a genuinely owner-only decision.

If no physical host is available, finish all independent work and report exact blockers. Do not ask the owner to repeat decisions already in the documents.

---

## 14. GitHub reporting contract

Publish to the TZ repository:
\`2ESDS/EXECUTION_REPORTS/INDEPENDENT_AUDIT_AND_REMAINING_PRODUCT_GAPS_<YYYY-MM-DD>.md\`

Publish/update in the 2esds repository:
- versioned schema and Callout ADR;
- current full evidence ledger;
- CI/package provenance workflow;
- implementation commits and verified package.

The report must include:
- exact start/end SHA;
- feature/delivery branch comparison;
- all defects and fixes;
- Palette schema field traceability;
- Callout v1.2 field coverage;
- structural styles coverage;
- contrast and hostile CSS input tests;
- background/category cover evidence;
- CI exact step list;
- npm audit results;
- package version, inventory, component hashes and whole ZIP hash;
- PR actual state;
- Desktop/Android host results or NOT VERIFIED blockers;
- all remaining work.

**Owner chat preference:** do not paste report details or code in chat. Reply only with GitHub links: report, final commit, PR/compare, CI and verified install ZIP. Include a copy-link button for the report. Never fabricate links.

---

## 15. Final acceptance policy

The previous “READY queue empty” verdict must be replaced until evidence supports it.

The project cannot be marked fully complete while:
- Palette validator drops accepted role properties or paletteEffects;
- CSS-bound token bags are not safely validated;
- accessibility/contrast requirements are not enforced or explicitly diagnosed;
- semantic role surface/accent slots are silently ignored;
- Callout v1.2 only implements one accent colour plus hardcoded geometry;
- H1–H6, code syntax token colours, Mermaid behaviour and other structural requirements remain unimplemented or unverified;
- stale cover references are not validated;
- CI does not run package validation;
- package version is reused for changed shipped code;
- ZIP archive provenance/checksum is not independently verified;
- current evidence ledger does not map every original requirement;
- Android/Desktop host verification is claimed without real evidence.

A truthful intermediate verdict may be:
\`CODE/CI PARTIALLY VERIFIED — PRODUCT CONTRACT NOT YET CLOSED — ANDROID/DESKTOP HOST NOT VERIFIED\`.

**Definition of done:** every original requirement is mapped to a current implementation and evidence-backed status; supported schema fields are validated and consumed; Callout v1.2 is either fully implemented or explicitly scoped with an owner-approved deferral; no unsafe CSS values are accepted; CI and package validation pass on exact final SHA; package version and hashes match; host/device status is honest; all reports are current; and no completion claim exceeds its evidence.
