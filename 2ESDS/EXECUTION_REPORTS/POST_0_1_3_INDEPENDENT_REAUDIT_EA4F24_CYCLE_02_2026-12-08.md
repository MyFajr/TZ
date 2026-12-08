# 2ESDS — независимая повторная проверка ea4f24f — cycle 02

Дата: 2026-12-08  
Product HEAD: ea4f24f09720556b09476474d9f96cf5e22e6235  
Branch: feature/android-gallery-ux  
PR: https://github.com/MyFajr/2esds/pull/28  
Task: https://github.com/MyFajr/TZ/blob/main/2ESDS/CONTINUATION_TASKS/POST_0_1_3_GAP_CLOSURE_AFTER_EA4F24_AUTONOMOUS_TASK_2026-12-08.md

## 1. Точный CI/package результат

- CI run 48031610181: SUCCESS, exact HEAD ea4f24f.
- Quality job 147357761591: all steps PASS.
- Raw Vitest log: 77 test files passed; 594 tests passed.
- Package run 48031622260: SUCCESS, exact HEAD ea4f24f.
- Package job 147357802307: rebuild, exact SHA quality gate, manifest/version, dist inventory, reproducibility, SHA-256 and ZIP entry integrity all PASS.
- No separate Actions artifact was returned by artifact listing; the ZIP was verified within the runner, not exposed as a downloadable Actions artifact.
- PR #28 remains OPEN / DRAFT / NOT MERGED. feature/android-gallery-ux is 33 commits ahead / 0 behind delivery/android-installable.

## 2. Критические выводы по коду

1. Grok's "only Android/Desktop host QA remains" is not correct. Several Stage 1–7 product-contract gaps remain; physical host QA is owner-waived and non-blocking.
2. src/core/visualization/callout-styles.ts: all 12 family keys and most alias mappings exist, but styling is partial (one role fallback, shared hardcoded geometry/surface, limited state rules). Matching helper is case-sensitive; color parser discards alpha and accepts out-of-range triplet channels; tests are largely CSS-string assertions, not behavior. Callout v1.2 is not complete.
3. Current --callout-color emission uses legacy comma-separated RGB triplets. Manifest minAppVersion is 1.5.0. Obsidian 1.13.0 changed this variable to require a valid CSS color value. Official apiVersion is publicly declared in official obsidian.d.ts; use a compatibility serializer with strict semver. Raise minAppVersion only if that path cannot be proven.
4. src/core/palette/validate.ts: required metadata and 30 semantic IDs are checked; nested token sections mostly receive only shallow object checks. paletteEffects/accessibility are preserved as metadata with warning, but RenderPlan does not carry them to rendering. This is not end-to-end field consumption.
5. src/core/palette/contrast.ts: alpha ignored; current builder checks each semantic color against one surface and uses hardcoded #1a1a1a fallback. No real compositing, per-role surface resolution, token resolution or gradient worst-case.
6. src/core/palette/structural.ts: some raw strings from generic bags become CSS variables without full property-specific validation. A typed, allowlisted CSS emitter is required.
7. src/features/navigation/category-cover.ts: palette category cover samples at most 12 semantic role swatches, not a representative design preview. background-preview.ts renders the production plan when complete payload exists; simplified legacy records honestly degrade to solid baseColor.
8. README.md reports version 0.1.3 but still describes Desktop/Android host smoke tests as the next owner validation step, conflicting with the explicit owner waiver.
9. docs/stage-6/STAGE_1_7_EVIDENCE_LEDGER_2026-12-08.md still says 591 tests and requests re-verification of HEAD; it is stale relative to 594 tests on ea4f24f and must be rebound to exact SHA.
10. ci.yml still uses || true in the ESLint command. The annotation script catches ordinary lint errors, but process/config/report failures must propagate explicitly.
11. Potential stylesheet cleanup inconsistency: emitter passes structural/code/Mermaid bags, while owned-variable enumeration appears to omit some of them. Confirm all call sites before calling this a defect; fix if it affects cleanup.
12. Earlier Gallery/Persistence findings G01–G23 must be rechecked against current HEAD, not assumed resolved because controls or action handlers exist.

## 3. Современный выбранный архитектурный путь

- Retain TypeScript modular monolith, pure core, immutable RenderPlan and Obsidian adapters.
- Keep Palette/Background independent.
- Use one JSON Schema Draft 2020-12 for nested Palette/Callout contracts.
- Prefer build-time Ajv standalone code, then bundle a self-contained validator; runtime Ajv compilation/eval/new Function is prohibited. Measure bundle delta; retain a typed static validator if benchmark makes standalone unsuitable.
- Use canonical sRGB/RGBA color model and one palette-local token resolver.
- CSS emitter must accept only typed validated tokens; never imported raw CSS.
- Use official public apiVersion for legacy/current callout color serialization; raise minAppVersion only if public compatibility cannot be guaranteed.
- Keep existing ZIP engine and narrow codec port until measured interoperability/performance evidence justifies replacement.
- Keep Reading View post-processor and Live Preview CM6 adapters distinct.

## 4. Product QA boundary

- Android physical runtime: NOT VERIFIED — OWNER WAIVED / NON-BLOCKING.
- Manual Desktop host QA: not requested and not a stopping condition.
- Continue automatic checks: static compatibility/dependency graph, build/package, DOM/CM6 fixtures, CSS isolation, lifecycle cleanup, bounds/memory, responsive/overflow rules.
- No merge, release or tag.

## 5. Next executable task

Use the linked autonomous continuation task. Priority starts with version-adaptive --callout-color, then full Callout v1.2 and typed schema/CSS/contrast pipeline. Reconcile all older Gallery G01–G23 against current HEAD. Do not stop after the next green CI.
