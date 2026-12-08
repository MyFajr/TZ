# 2ESDS — Full Gap Audit and Product-Contract Closure (Stages 1–7 + Original Visual System)

**Date:** 2026-12-08  
**Repository:** \`MyFajr/2esds\`  
**Working branch:** \`feature/android-gallery-ux\`  
**Verified starting HEAD:** \`28924f5428ed946899a7fe3ea07dbb23a222c00e\`  
**Delivery comparison branch:** \`delivery/android-installable\`  
**Starting compare:** 17 commits ahead / 0 behind  
**Related Grok checkpoint:** \`MyFajr/TZ/2ESDS/EXECUTION_REPORTS/STAGE_1_7_RESIDUAL_CLOSURE_CHECKPOINT_2026-12-08.md\`  
**Priority:** P0 data/render correctness; P1 product-contract closure and real platform validation; P2 maintainability and release hardening.  
**Execution mode:** autonomous, iterative, evidence-based. Do not stop after the audit or first commit. Continue through all independent and safe tasks until only genuine environment/permission/owner blockers remain.

---

## 0. Authoritative sources and precedence

This task continues the existing implementation. It does not replace the original requirements or authorise an uncontrolled redesign.

Read and reconcile the following sources before changing code:

1. Original product specification uploaded by the owner:
   - \`2ESDS_ТЗ_семантические_классы_и_визуальная_система.txt\`, version 1.1, 2026-12-02.
   - Pay special attention to §§0–2, 3–6, 7–18, 19–21, 22–26 and the final checklist.
2. Approved Stage 3 standard Callout specification uploaded by the owner:
   - \`2ESDSCallout_специф_согласов_v1.2(1).md\`.
   - This is the contract for the 12 standard Obsidian Callout families; it does not authorise the 32 decorative user Callouts.
3. Current repository contracts and decisions:
   - \`AGENTS.md\`
   - \`docs/architecture/decisions/002-semantic-markup-format.md\`
   - \`docs/architecture/decisions/004-semantic-inline-scope.md\`
   - \`docs/architecture/decisions/003-durable-undo-redo-and-object-versions.md\`
   - current approved schemas/ADRs and the relevant Stage 2–7 worklogs/acceptance documents.
4. Previous implementation task:
   - \`MyFajr/TZ/2ESDS/CONTINUATION_TASKS/STAGE_1_7_RESIDUAL_CLOSURE_AND_ANDROID_RELEASE_VERIFICATION_2026-12-08.md\`.
5. Current source, tests, build output and GitHub Actions for the exact target HEAD.

**Precedence rule:** owner-approved product contracts and accepted ADRs are normative. Current source code is evidence of implementation, not a substitute for the requirements. Old worklogs/checkpoints are historical evidence and must be corrected when they contradict the current accepted ADRs. Never silently resolve a genuine contradiction by inventing a schema or changing a semantic ID.

---

## 1. Independently verified starting state

Re-fetch branch and CI state before work. The following facts were independently checked for the checkpoint above:

- \`feature/android-gallery-ux\` HEAD was \`28924f5428ed946899a7fe3ea07dbb23a222c00e\`.
- Compare with \`delivery/android-installable\`: 17 commits ahead, 0 behind.
- GitHub Actions run \`47979964216\` completed SUCCESS for that exact SHA. Install dependencies, Typecheck, Lint, Format check, Test and Build all passed.
- The report claims 581 tests PASS. Treat this as the CI test result only after re-reading the exact run and logs.
- The workflow does **not** run \`npm run validate\` or \`npm run check:full\`; package validation is therefore not included in the observed CI gate.
- No open PR was returned by GitHub for the feature branch at the time of this audit. The checkpoint's statement “PR open” was inaccurate. Re-check live state; do not repeat it without a real PR URL and current state.
- The delivery branch still points to an earlier commit than the current feature branch.
- Manifest values are mutually consistent in the inspected source: plugin ID \`2esds\`, version \`0.1.2\`, minAppVersion \`1.5.0\`, \`isDesktopOnly: false\`, with \`versions.json\` containing the same minimum version.
- The ZIP's central directory was inspected. It contains an outer \`2ESDS-Android-install/\` folder, an inner \`2esds/\` folder with the four Obsidian plugin files, plus install instructions and checksums. The nesting is intentional because the install instructions tell the owner to copy the inner \`2esds\` folder into the vault plugins directory. Do not misdiagnose this layout as an extra-root error.
- The physical Android runtime test is not performed. The install guide itself records device acceptance as NOT VERIFIED.
- A full SHA-256 of the entire ZIP archive was not independently verified. Existing \`SHA256SUMS.txt\` lists hashes of the four plugin files; this is not the archive's own checksum.

These are a baseline to verify, not a completion certificate.

---

## 2. P0 — fix confirmed data and rendering correctness defects

### 2.1 Background preview must not invent a composition

Files:
- \`src/features/navigation/background-preview.ts\`
- \`src/core/background/engine.ts\`
- \`src/core/background/types.ts\`
- \`src/features/persistence/types.ts\`
- \`tests/unit/navigation/background-preview.test.ts\`

**Confirmed defect:** when a Background record has no full \`payload\`, \`simplifiedLayersToDescriptors()\` fabricates rendering inputs for legacy \`layers\`: it assigns a fixed angle of 145 degrees, creates a fixed purple colour stop, sets blend mode to normal and derives other details not stored in the legacy record. \`BackgroundRecord.layers\` currently retains only identifiers/type/opacity/order, not actual gradient stops, geometry, blend mode or effect parameters.

This means the preview for a payload-less record can be visually plausible but cannot be faithful to the source record. A test that only checks that a plan contains layers or CSS variables does not prove correctness.

**Required resolution:**
1. Trace every Background schema version and every persistence migration path. Establish which historical fields can be reconstructed without guessing.
2. For records with complete validated payloads, use the same normalized production RenderPlan/engine as the note renderer.
3. For older records, implement an explicit, versioned migration/normalizer only where source data is sufficient to reconstruct the original appearance.
4. If exact reconstruction is impossible, show a truthful fallback based only on known stored data and expose a non-destructive diagnostic such as “legacy background: detailed composition unavailable”. Never silently invent gradient stops, angles, positions, blend modes or colours.
5. Ensure editor preview, Details preview, category cover and note rendering use the same canonical composition path. Avoid maintaining multiple renderers with subtly different output.
6. Preview must not mutate the source record, note Markdown, note assignments or storage.
7. Add tests asserting the actual generated CSS variables/gradient values for each supported effect, not merely that the output is non-empty.

Acceptance matrix:
- actual payload with solid, linear, repeating-linear, radial, repeating-radial, conic and repeating-conic layers;
- multi-layer order, priority and blend modes;
- exact stops, positions, opacity and fallback;
- unsupported provider/effect and malformed values;
- empty layer set;
- legacy payload absent but simple base colour available;
- legacy payload absent where exact composition cannot be reconstructed;
- preview stability across repeated redraws;
- no data mutation after opening/closing preview.

Until all supported cases use real data or a documented truthful fallback, status remains PARTIAL, not CLOSED.

### 2.2 Category cover references and user interaction

Files:
- \`src/features/navigation/category-cover.ts\`
- \`src/features/navigation/main-view-renderer.ts\`
- \`src/features/navigation/register-actions.ts\`
- \`src/features/persistence/library-repository.ts\`
- \`src/features/persistence/types.ts\`
- \`tests/unit/navigation/category-cover.test.ts\`

**Confirmed issues:**
- \`resolveCoverItemId()\` returns any non-empty explicit \`coverItemId\` without checking that the item still exists in the candidate list, belongs to the same category and kind, or is not in Trash.
- Existing category-cover tests are shallow: the palette test stubs DOM/style operations and checks only the returned type. It does not assert rendered cells/colours. There is no equivalent meaningful Background cover test.
- The repository contains \`setCategoryCover()\` plus registered \`action.category.cover.set/remove\` actions, but the inspected category renderer has no visible control that lets the user choose a specific item as the cover. Do not confuse an action registered in the dispatcher with a usable user workflow.

**Required resolution:**
1. Validate explicit cover ID against the current category owner kind, actual record, category membership and non-trashed state before using it.
2. Define a deterministic safe fallback when the custom cover goes stale after moving/trashing/deleting/restoring/importing an item. Respect the stored \`coverMode\` if it is in the accepted contract.
3. If manual cover selection is a supported product feature, add a clear mobile-friendly user flow using the existing actions and concurrency/revision checks. If it is intentionally deferred, document that exact limitation and do not expose misleading controls.
4. Verify category rename, move, item move, delete/trash, restore, import/duplicate, and category deletion cannot leave broken references.
5. Palette cover must use validated palette colours in canonical role order and a deterministic fallback for missing roles.
6. Background cover must use the corrected canonical Background preview from §2.1.
7. Keep cover generation bounded; do not materialize or render the entire library to create one cover.

Required tests include: valid custom cover, deleted cover, trashed cover, wrong kind, wrong category, item moved to another category, empty category, partial palette role map, complete 30-role palette, full Background composition, corrupted imported reference, restore, and selected cover persistence after a fresh repository/session reload.

### 2.3 Remove hard-coded palette-specific Callout colours from the universal core

Files:
- \`src/core/visualization/callout-styles.ts\`
- \`src/core/visualization/stylesheet.ts\`
- \`src/core/visualization/types.ts\`
- \`src/core/palette/types.ts\`
- \`src/core/palette/validate.ts\`
- \`src/core/palette/structural.ts\`
- \`tests/unit/visualization/callout-styles.test.ts\`

**Confirmed defect:** \`callout-styles.ts\` contains a fixed \`FAMILY_RGB\` map and injects those fixed colours whenever a palette is active. The stylesheet builder calls \`buildCalloutStyles(scopeSelector)\` without passing palette Callout tokens. Thus the Callout appearance is not controlled by the active palette. The current unit test explicitly asserts fixed RGB triplets; that assertion protects the wrong architecture.

This conflicts with the original rule that each palette is an independent design system and the universal core must not own the colours of individual palettes. It also falls far short of the uploaded Callout v1.2 contract.

**Callout v1.2 contract requirements to trace:**
- exactly 12 visual families: \`note\`, \`info\`, \`tip\`, \`warning\`, \`danger\`, \`success\`, \`question\`, \`example\`, \`quote\`, \`abstract\`, \`bug\`, \`todo\`;
- \`failure\`, \`fail\`, \`missing\` map to \`danger\`, with the other aliases defined by the approved mapping;
- all families are independently configurable from palette tokens, including accent/base, surface/background, body text, title text, border, icon and link/control contrast where the contract requires them;
- title/body surface options, border sides/width/style/radius, gradients/opacity, shadows/effects, title and body typography/padding/alignment, icon display/size/approved icon IDs, spacing, RTL/responsive layouts, hover/focus-visible, collapsed/expanded and nested behaviour;
- WCAG AA text contrast (4.5:1 normal text, 3:1 large text); sufficient non-text contrast for relevant controls/icons/borders;
- appearance must remain fixed when Obsidian/system light/dark theme changes;
- unknown third-party/custom Callout types must remain untouched;
- styles must be isolated under the ESDS-owned root and must preserve native Obsidian Callout structure/behaviour.

**Required resolution:**
1. Trace the accepted Stage 3 schema and determine which exact Callout token paths are normative. Do not invent field names.
2. Feed validated Callout tokens through the Palette model → RenderPlan → CSS-variable/style adapter. Every declared supported field must either be consumed or explicitly rejected/warned; never silently accepted and ignored.
3. Separate alias recognition from visual-family tokens so aliases share the canonical family style without rewriting note Markdown.
4. Keep unknown/custom Callouts untouched.
5. Do not introduce the 32 decorative user Callouts, new Callout Markdown types, custom block delimiters or \`:::\` syntax.
6. Replace tests that merely assert a hard-coded RGB lookup with contract-driven tests proving two different palettes produce two different configured Callout appearances and the same palette stays unchanged across host theme changes.
7. Where the accepted Stage 3 contract does not authorise implementation in this branch, remove/disable the incorrect hard-coded injection safely, document the Stage 3 follow-up and do not claim the feature is complete. Do not turn a scope ambiguity into an invented schema.

### 2.4 Stop silently dropping accepted Palette fields

Files:
- \`src/core/palette/types.ts\`
- \`src/core/palette/validate.ts\`
- \`src/core/visualization/types.ts\`
- \`src/core/visualization/build-render-plan.ts\`
- \`src/core/palette/engine.ts\`
- \`src/core/palette/structural.ts\`
- \`src/core/visualization/stylesheet.ts\`

**Confirmed integration gap:** the Palette model accepts a wider set of fields than the RenderPlan and renderer consume. Examples include role-level \`surface\`/\`accent\`, Palette \`structural\`, \`code\`, \`mermaid\`, \`callouts\`, \`paletteEffects\` and \`accessibility\`. The current render plan chiefly carries role colour/weight/size plus typography/surfaces/borders/spacing. Some accepted values therefore do not influence output.

**Required resolution:**
1. Build a field-by-field traceability table from the accepted Palette Schema v2 to validator, normalized model, RenderPlan, CSS variable engine, adapter and preview.
2. For each schema field, prove one of:
   - consumed and rendered;
   - intentionally metadata-only;
   - deprecated with an explicit compatibility path;
   - rejected with a clear validation diagnostic.
3. Do not silently accept and ignore a visual field.
4. Preserve unknown metadata only where the schema explicitly allows it; never convert arbitrary values to CSS.
5. Validate every CSS-bound value and keep CSS variables inside the approved \`--esds-*\` namespace.
6. Add fixtures where known input values are asserted all the way through to the final RenderPlan/CSS output.
7. Confirm that import/export retains all accepted fields, migration preserves them, and preview output matches applied note output.

### 2.5 Structural visual-system gap audit

Compare the implementation with original product specification §§7–18 and the accepted Palette Schema.

At minimum, produce a per-item status for:
- independent H1–H6 controls (size, colour, weight, line height, spacing/decoration where accepted by schema);
- body typography and readable scale;
- separate inline-code and fenced/indented code appearance;
- token-level syntax highlighting for supported language constructs;
- Mermaid/native Obsidian diagram rendering and palette-safe surrounding styles;
- table headers and text-only role differentiation for foreign word, pronunciation/IPA, translation and example columns;
- strict prohibition of table cell/row/column background fills;
- lists, nested lists, task checkboxes, checked/unchecked states and blockquotes;
- links, hover/focus, formulas, images, media, embeds, footnotes and separators;
- all 30 semantic classes with correct canonical IDs and palette-controlled rendering;
- contrast, theme invariance and scope isolation.

The current structural engine appears to support only a subset (for example shared code/pre colours and basic structural tokens). Do not mark the entire structural system complete merely because CSS rules exist. Implement the accepted missing capabilities that belong to Stages 1–7; record any feature whose schema or owner decision belongs to a later stage as a clearly bounded follow-up.

**Table rule is non-negotiable:** use text/typography distinctions only; no individual cell, row or column background fills.

---

## 3. P1 — close Stage 6 gallery/category behaviour with real workflows

Audit every visible control and dispatcher action. A registered action is not complete unless the user can reach it through a usable UI flow or the product explicitly documents it as a command-only action.

Verify:
- palette and background libraries remain independent;
- categories can be created, renamed, pinned/unpinned, reordered, hidden/shown, searched/filtered where specified, selected and safely deleted/trash-restored;
- bulk selection uses immutable query snapshots and cannot silently retarget after search/filter/page changes;
- pagination is stable at 50 displayed objects per page and the DOM stays bounded for a 10,000-record catalogue;
- categories show real palette/background-derived covers and safe empty/stale states;
- user-defined cover selection, if supported, is actually reachable from the UI;
- Details preview uses the same canonical engine as the real note;
- Apply, Edit, Favorite, Trash, Undo/Restore, import/export and activity history report truthful outcomes;
- all asynchronous operations show pending/success/failure states and do not announce success before persistence completes;
- five bottom navigation tabs work with touch, keyboard and accessibility labels;
- search debounce cancels on view close and does not leave timers/listeners behind.

The existing \`main-view-renderer.ts\` has accumulated a large amount of presentation logic. Do not rewrite the UI wholesale, but consider incremental extraction into focused view modules (category list/cover, catalogue grid, Details preview, editor shell, activity/report views) while preserving the injected Document, lifecycle ownership, action dispatcher, navigation and existing contracts.

---

## 4. P1 — persistence correctness and interaction evidence

There are already meaningful host-independent Stage 7 tests, including storage fault injection and generation conflict coverage. Do not inaccurately report that no integration tests exist. However, these tests use fake PluginDataHost/storage and do not prove behaviour in a real Obsidian host or on Android.

Extend tests to cover actual durable state across fresh service/session reconstruction:
1. apply a saved Palette to a note, then recreate the service and restore it;
2. apply a Background independently and together with Palette;
3. remove one style branch without affecting the other;
4. preview a draft and cancel without saving assignments;
5. save an editor draft and commit the pending assignment to the correct record;
6. rename/delete a note and preserve/remove assignment paths correctly;
7. record missing Palette/Background references and recover without breaking other assignments;
8. favorite/unfavorite and trash/restore through actual dispatcher paths;
9. category cover set/remove/restore and reference validation;
10. import/export round-trip for IDs, categories, cover references, preferences, trash, recents and activity;
11. collision modes: skip, replace, duplicate/copy, invalid dependency and rollback;
12. write failure, readback mismatch, stale generation, external writer and interrupted persistence;
13. repeat import and operation replay deterministically;
14. verify no false success messages or partially committed state.

Use the real repository, action dispatcher, LibrarySession and adapter implementations in integration tests wherever possible. Distinguish:
- unit tests;
- host-independent integration tests with fake storage;
- Obsidian-host tests;
- physical Android/Desktop acceptance tests.

Never label the first two as device end-to-end testing.

---

## 5. P1 — semantic markup and editor integration: verify contract, not just file presence

Relevant files:
- \`src/core/semantic-markup/parser.ts\`
- \`src/platform/obsidian/reading-view/reading-view-adapter.ts\`
- \`src/platform/obsidian/reading-view/semantic-dom.ts\`
- \`src/platform/obsidian/live-preview/live-preview-adapter.ts\`
- \`src/platform/obsidian/live-preview/semantic-decoration.ts\`
- ADR-002 and ADR-004.

**Important correction:** parser and CM6 integration are present in the current branch. Do not repeat older Stage 4 worklog claims that the parser is missing or that Live Preview returns an empty extension list.

Verify implementation against the accepted ADR-004:
- only the exact inline bracketed-span grammar is interpreted;
- all 30 canonical IDs are supported and no unregistered ID is silently styled;
- combinations obey the approved matrix: DISALLOWED is not styled; CONTEXTUAL needs its context rule; UNDECIDED is not auto-styled;
- links/images/plain brackets/code spans/fenced code are not accidentally interpreted;
- malformed markup remains literal and emits diagnostics;
- no arbitrary HTML, \`style\`, \`id\`, URL or custom attributes are accepted;
- inline Markdown is preserved;
- source note Markdown remains unchanged;
- Reading View DOM decoration is idempotent and scope-safe;
- Live Preview decorations are viewport-bounded, use CM6 syntax-tree code exclusions and never modify document text;
- cleanup occurs on view/leaf/plugin lifecycle changes.

Add or extend tests for edge cases: escaped delimiters, adjacent spans, multi-class combinations, unknown/duplicate IDs, code fences, nested brackets, link syntax, images, lists, tables, callout titles, malformed braces, large notes and viewport changes.

Do not replace CM6 with a new editor framework. Obsidian's documented model is Markdown post-processing for Reading View and CodeMirror 6 extensions for Live Preview.

---

## 6. P1 — update stale documentation and produce one authoritative evidence map

Current documents requiring review include:
- \`docs/phase-4/WORKLOG.md\`
- \`docs/phase-4/acceptance-report.md\`
- \`docs/phase-4/contract-traceability.md\`
- \`docs/phase-4/testing.md\`
- \`docs/stage-6/STAGE_6_7_EVIDENCE_LEDGER.md\`
- \`docs/stage-7/ZIP_DEPENDENCY_RESEARCH.md\`
- \`docs/architecture/decisions/002-semantic-markup-format.md\`
- \`docs/architecture/decisions/004-semantic-inline-scope.md\`.

**Confirmed documentation inconsistency:** old Stage 4 documents still describe ADR-002 as PROPOSED and the parser/CM6 integration as deferred, while the current ADR addendum and ADR-004 are ACCEPTED and parser/Reading View/Live Preview source files exist. The Stage 6.7 evidence ledger also names a different branch and older no-host state.

Required:
1. Reconcile old documents with current accepted ADR status and actual code.
2. Do not erase history; mark old entries as superseded and link to the current evidence.
3. Create one current Stage 1–7 + product-contract traceability ledger that names the exact branch and HEAD SHA.
4. For every original requirement, record source section, status (PASS/PARTIAL/FAIL/NOT VERIFIED/BLOCKED/DEFERRED BY ACCEPTED DECISION), implementing files, tests, manual procedure and evidence URL.
5. Separate code-complete, CI-verified, Obsidian-host-verified, Android-verified and owner-accepted states.
6. Every status change must be supported by evidence; no blanket “all stages complete” claim.

---

## 7. P1 — CI and release package validation

### 7.1 Extend the quality gate
Current \`.github/workflows/ci.yml\` runs install, typecheck, lint, formatting, tests and build, but not the repository's \`validate\` / \`check:full\` script.

- Add the package validation step after build (or run \`npm run check:full\` if it preserves clear logs and does not duplicate work wastefully).
- Make sure validation runs on pull requests and pushes to the intended branches.
- Verify that every required quality step executes on a failing commit and that failures are not swallowed by \`|| true\` without a later gate.
- Do not weaken existing lint, type, format, test or build checks.
- Re-run the workflow on the exact final commit and record step-level results.

The feature and delivery branches were not protected when last inspected. If repository permissions allow, recommend/enable required CI status checks for the release/delivery branch. If you cannot change branch protection, document that limitation; do not silently claim branch protection exists.

### 7.2 Verify the actual distributable ZIP
For the exact final HEAD:
1. Build in a clean checkout/worktree.
2. Inspect the archive file table and compressed/uncompressed sizes.
3. Verify expected install layout and ensure instructions correspond to it.
4. Extract and verify the four plugin files.
5. Verify manifest ID/version/minAppVersion/isDesktopOnly and versions.json.
6. Recompute the SHA-256 hashes of each packaged file.
7. Compute and publish the SHA-256 of the complete ZIP itself. The Git Blob SHA-1 is not an archive SHA-256.
8. Verify the archive corresponds byte-for-byte to the final source build or document deterministic-build differences.
9. Preserve the current delivery branch until the owner approves a tested release candidate.
10. Publish a GitHub Release or signed/tagged release artifact only after package validation and relevant acceptance gates pass. Do not claim a release exists when only a raw branch ZIP is present.

### 7.3 ZIP implementation decision — keep it replaceable and evidence-led
Current implementation uses a custom ZIP parser/writer, STORE/DEFLATE, browser Compression/Decompression Streams, integrity checks and bounded budgets. The current research document explicitly notes that the entire archive/file workflow is not fully streaming and that actual Android WebView/memory verification is still outstanding.

Do not add a dependency merely to appear modern. Keep the public ZIP import/export boundary behind the current adapter/interface.

Recommended decision path:
- First verify exact runtime support for \`CompressionStream("deflate-raw")\` and \`DecompressionStream("deflate-raw")\` on the actual Obsidian Android WebView and Desktop hosts. Feature-detect the constructor and the exact format. STORE must remain a compatible export fallback; unsupported DEFLATE import must fail clearly and safely.
- Measure small, medium and near-limit ZIP memory/time, including a hostile archive with a very high declared uncompressed size.
- If the current engine passes compatibility, safety and memory tests, keep it; do not replace working code without evidence.
- If a maintained library is justified by real host or memory failures, evaluate \`@zip.js/zip.js\` first as the stronger candidate for incremental writing, Web Streams, Zip64 and pluggable compression engines. Its current npm listing reports version 2.25.1, BSD-3-Clause and zero direct dependencies. Compare actual bundle-size, memory, compatibility and maintenance costs before adopting.
- Also compare \`fflate\` 0.8.4 where a smaller pure-JS implementation is more valuable, but verify whether its streaming ZIP read/write APIs meet the plugin's actual bounded-memory requirements; do not rely on generic “streaming support” marketing alone.
- Whichever engine is selected must retain archive entry-count, path-traversal, nesting-depth, compressed/uncompressed byte, per-entry and decompression-bomb limits, plus CRC/hash validation. A streaming library does not automatically make hostile ZIPs safe.

Useful current references:
- Obsidian mobile debugging: https://docs.obsidian.md/plugins/mobile
- Obsidian Editor Extensions: https://docs.obsidian.md/Plugins/Editor/Editor%20extensions
- Obsidian Markdown post-processing: https://docs.obsidian.md/Plugins/Editor/Markdown%20post%20processing
- MDN CompressionStream compatibility data: https://github.com/mdn/browser-compat-data/blob/main/api/CompressionStream.json
- MDN DecompressionStream compatibility data: https://github.com/mdn/browser-compat-data/blob/main/api/DecompressionStream.json
- MDN DecompressionStream constructor and supported formats: https://developer.mozilla.org/en-US/docs/Web/API/DecompressionStream/DecompressionStream
- zip.js: https://www.npmjs.com/package/@zip.js/zip.js
- fflate: https://www.npmjs.com/package/fflate

The compatibility datasets indicate that \`deflate-raw\` support is tied to browser-engine versions; do not assume the embedded Obsidian WebView version solely from Android OS version. Test the actual host.

---

## 8. P1 — mandatory real Obsidian Desktop and Android acceptance

The original product specification requires Android and Desktop support. A simulated DOM, Node test, desktop mobile-emulation mode or GitHub CI run is not proof of an actual Android install.

### 8.1 Android test procedure
Use a real Android device with Obsidian installed. The official Obsidian developer guide documents inspecting the Android WebView by enabling Android USB Debugging, connecting the phone/tablet to a computer and opening \`chrome://inspect/\` in a Chromium-based desktop browser.

Record:
- device model;
- Android version;
- Obsidian version;
- WebView/Chromium version;
- app/plugin build SHA and ZIP SHA-256;
- exact date/time and results;
- screenshots/logs for each blocker or failure.

Test:
1. install from the exact final ZIP using the documented folder path;
2. enable plugin and reload Obsidian;
3. open gallery through ribbon/command;
4. navigate all five tabs;
5. browse Palette and Background categories, 10,000-record test fixture, page size 50, filters, search and selection;
6. open Details and editor, preview and save;
7. apply Palette only, Background only, then both; switch notes and reopen;
8. inspect Reading View, Live Preview and Source mode semantic markup;
9. inspect all standard Callout families and aliases;
10. import/export ZIP in STORE and DEFLATE modes, including a ZIP created by another standard tool;
11. test favorite, trash, restore, category actions and category covers;
12. reload plugin, restart app and reopen vault;
13. change Obsidian/system theme and confirm selected palette/background appearance remains fixed;
14. confirm no note Markdown, frontmatter or foreign plugin data is modified;
15. check narrow screens, safe areas, scroll, keyboard, touch targets, TalkBack labels/focus and modal interactions;
16. check startup/disable/unload cleanup and absence of console errors.

### 8.2 Desktop test procedure
Run the same critical workflows in the actual Obsidian Desktop host. Include Reading View, Live Preview and Source mode. Record OS, app version and evidence.

### 8.3 Honest blocker policy
If no physical Android/Desktop environment is available in this execution session:
- finish all independent implementation, CI, tests, documentation and ZIP work;
- mark each unperformed host test NOT VERIFIED / BLOCKED;
- state the exact device/host action needed (connect real Android device, enable USB debugging, install candidate ZIP, inspect WebView);
- do not convert the blocker into PASS, accepted deferral or “code complete”.

---

## 9. P2 — sustainable architecture and performance

Keep the repository's current modular-monolith direction:
- pure core contracts/validation/engines;
- feature modules for navigation, catalogues, editing, persistence and styling;
- Obsidian-specific adapters in \`src/platform/obsidian\`;
- DOM UI remains framework-free and lifecycle-owned;
- CodeMirror 6 remains the Live Preview extension mechanism.

Do not add React/Vue or a second framework merely for fashion. Do not import Node/Electron/file-system APIs into runtime code that must work on Android.

Refactor \`main-view-renderer.ts\` incrementally only where it materially reduces coupling or makes testing easier. Preserve actions, navigation semantics, UI lifecycle ownership and stable contracts.

Measure:
- 10,000 catalogue records with a maximum of 50 visible item cards;
- category rendering does not load all underlying objects;
- search debounce and timer cancellation;
- preview rebuild cost and caching;
- no orphaned DOM listeners or plugin events;
- bounded ZIP memory for small/medium/large archives;
- narrow viewport layout and touch target sizes;
- contrast and screen-reader labels.

Report numbers only when the measurement was actually run, with environment and method. Otherwise use NOT MEASURED.

---

## 10. Required final verification commands and exact evidence

Run on the final candidate HEAD, not on an earlier commit:
- \`npm ci\`
- \`npm run typecheck\`
- \`npm run lint\`
- \`npm run format:check\`
- \`npm run test\`
- \`npm run build\`
- \`npm run validate\`
- \`npm run check:full\`

After the final source change:
- run focused tests for each changed area;
- run the complete local gate;
- push the exact candidate;
- verify GitHub Actions has completed SUCCESS for that exact SHA and every required step ran;
- verify final package and checksums from that exact SHA.

Distinguish test types and counts:
- unit;
- host-independent integration with simulated storage/DOM;
- Obsidian-host integration;
- physical Android;
- physical Desktop.

Do not write a report saying “581 tests PASS” unless it identifies which exact SHA/run and which tests actually ran.

---

## 11. Pull request and delivery branch

The previous checkpoint said “PR open”, but the open-PR query returned no open PR for this feature branch at that time. Re-check GitHub live.

- If no PR exists, create a PR from \`feature/android-gallery-ux\` to the intended integration/release target after inspecting repository conventions. The feature branch is currently 17 commits ahead of \`delivery/android-installable\`; confirm whether that delivery branch is the correct PR base before opening it.
- Do not merge automatically.
- Do not replace \`delivery/android-installable\` before the package and required host checks are verified and the owner has reviewed the release candidate.
- Report the actual PR URL and current open/closed/merged state. If permissions prevent PR creation, provide the exact reason and comparison link.
- Do not claim “PR open” based only on a compare URL.

---

## 12. Autonomous recursive execution protocol — mandatory

The owner expressly requests that the agent not wait for another prompt between logical work units.

After each coherent work unit:
1. inspect actual changed source and diff;
2. write/update focused regression tests;
3. run focused tests;
4. fix failures;
5. update the traceability ledger and execution report;
6. commit and push to the same feature branch unless there is a concrete reason not to;
7. check the new commit and CI state;
8. immediately select the next logically connected, unblocked task and continue.

Continue the loop until:
- all code/test/documentation/package items that can be completed in this environment are done; and
- the only remaining items genuinely require the owner's physical device, unavailable host, access permission or a non-reversible decision.

Do not stop after writing an audit, an implementation plan, a checkpoint, one commit or a green CI result if another independent task can be performed. Do not generate artificial microtasks. Do not wait for the owner to send more assignments between iterations. Never claim background work after the current execution session has ended.

If an approved contract is ambiguous, inspect the normative source and history. If a truly owner-only decision remains, isolate the ambiguity and finish every independent task first. Do not ask unnecessary questions.

---

## 13. Reporting to the owner — GitHub only

Publish:
1. a current full traceability/evidence ledger in the 2esds repository;
2. a full execution report in the TZ repository under:
   \`2ESDS/EXECUTION_REPORTS/FULL_PRODUCT_GAP_CLOSURE_REPORT_<YYYY-MM-DD>.md\`;
3. an updated report after each meaningful checkpoint, with prior reports retained;
4. commit, CI, PR/compare and verified installation package links.

The execution report must include:
- exact starting and final SHA;
- branch/base and ahead/behind comparison;
- changed files and commit links;
- every command actually run, result and test counts;
- corrected background preview evidence;
- category cover functional and stale-reference evidence;
- complete Palette-field traceability;
- Callout v1.2 token coverage and unknown-type safety;
- original structural requirement matrix;
- semantic parser/Reading View/Live Preview evidence;
- persistence/recovery test evidence;
- CI step-level status, including package validation;
- ZIP contents, component hashes, complete ZIP SHA-256 and provenance;
- actual Android/Desktop results or precise blockers;
- open PR state and correct base branch;
- all remaining items and next action.

**User-facing response format:** do not paste implementation details or report bodies into chat. Reply only with the GitHub report link, final commit/PR link, CI link, verified install package link, and a concise status. Include one copy-link control for the report. The owner does not want Grok's long textual explanations in chat.

---

## 14. Final acceptance policy

Do not report the project as fully complete while any of these remain unresolved:
- known false rendering from synthetic Background preview values;
- stale category cover references or an incomplete cover workflow;
- palette visual fields silently accepted but ignored;
- hard-coded Callout colours overriding per-palette design;
- required original palette/structural roles not implemented or explicitly scoped to a later accepted stage;
- required package validation missing from CI;
- stale acceptance/evidence documents;
- ZIP not validated against the final source/checksums;
- physical Android/Desktop support claimed without real host evidence.

A green CI run is necessary but not sufficient. A successful unit suite, generated ZIP, or code commit does not alone equal product acceptance.

**Definition of done:** every original requirement is mapped to a current source/contract and an evidence-backed status; all feasible P0/P1 defects are repaired; CI and package validation pass on final HEAD; the actual installation package is verified; Android/Desktop checks are completed or explicitly left NOT VERIFIED with the exact owner action required; documentation accurately reflects the implementation; and no false completion claims remain.
