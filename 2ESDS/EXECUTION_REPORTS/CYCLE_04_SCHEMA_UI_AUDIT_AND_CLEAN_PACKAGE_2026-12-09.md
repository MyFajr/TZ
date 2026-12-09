# Cycle 04 — schema conformance, action/UI re-audit and clean package checkpoint

**Date:** 2026-12-09  
**Product repository:** https://github.com/MyFajr/2esds  
**Branch:** `feature/android-gallery-ux`  
**Exact final verified HEAD:** [`eb0984b16a613715fbd8eb718aafdc4d96bc9721`](https://github.com/MyFajr/2esds/commit/eb0984b16a613715fbd8eb718aafdc4d96bc9721)  
**PR:** [#28](https://github.com/MyFajr/2esds/pull/28) — OPEN / NOT MERGED, base `delivery/android-installable` @ `ea672539fa6c3fe5b19bf9bac6d89c7493fc35ca`.

## 1. Exact-SHA CI and Package

| Gate | Exact run | Job | Result |
|---|---|---|---|
| CI | [48279451714](https://github.com/MyFajr/2esds/actions/runs/48279451714) | `148217782036` | SUCCESS |
| Package | [48279465769](https://github.com/MyFajr/2esds/actions/runs/48279465769) | `148217835783` | SUCCESS |

CI completed Typecheck, Lint, Format, Test, Build and Validate package. Raw Vitest log: **96/96 test files passed; 914/914 tests passed**.

Package independently completed:
- clean production rebuild;
- exact-SHA quality gate;
- manifest/version consistency;
- exact four-file install inventory;
- fresh-source reproducibility comparison;
- SHA-256 verification;
- six-entry Android ZIP inventory and entry-by-entry integrity.

Final Package log: `Package verified: inventory, SHA-256 and ZIP structure OK`.

## 2. Schema conformance — verified slice and remaining scope

Ajv **8.20.0** is an exact-version devDependency only. It is not in runtime `dependencies`, is not imported by the plugin entrypoint, and is absent from the production bundle. The locked version is pinned in `package-lock.json`.

`tests/unit/schema-documents.test.ts` now validates the canonical Palette v2, Background v1 and Callout v1.2 schemas with Ajv's actual Draft 2020-12 meta-schema, compiles all three schemas, registers the Callout schema before compiling Palette's external Callout reference, and compares schema/runtime results on selected valid/invalid fixtures:
- Palette: valid v2 fixture and unsupported major-version fixture;
- Background: valid multi-layer fixture and required-fallback omission;
- Callout: valid geometry and invalid alignment/color;
- Palette with nested Callout: external schema reference and runtime parser acceptance.

The Palette font-family regex was corrected to ECMAScript-compatible syntax matching the runtime grammar:
`^[A-Za-z0-9 _,'"-]{1,80}$`.

The test configuration retains Ajv strict mode and sets `strictRequired: false` for the intentional forbidden-field guard expressed by `not/required`. The Draft 2020-12 meta-schema validations themselves remain active and passed.

**F06 global status remains PARTIAL.** The three visual payload schemas have verified meta-schema and selected schema/runtime fixture conformance, but a full source-to-schema mapping for package manifests and library-storage envelopes, plus exhaustive conformance corpora for every accepted/invalid field, is not yet demonstrated. Domain checks such as token resolution, color canonicalization, effect budgets and provider policy remain typed runtime validation and are not represented as full JSON Schema equivalence.

ADR-014 has a dated addendum with this evidence and the exact boundary.

## 3. Targeted findings rechecked at the final HEAD

### F03 — catalog sort/filter

- The catalog exposes all nine specified sort values: default; name ascending/descending; modified recent/old; created recent/old; used recent/old.
- “Used” uses `lastUsedAt`, not `lastOpenedAt`; null last-used timestamps remain unknown and are ordered deterministically.
- Sort preference persistence stores the exact current key; test covers redraw and rehydration.
- Category scope, favorites, recents and modified date presets/custom range are wired in the query path; cursor continuation tests cover 50-item pages and gap/duplicate behavior.
- Full Stage5 source-atom-to-code/test traceability remains incomplete; the feature rows in the matrix are not a substitute for the full acceptance matrix.

### F04 — previously reported action stubs

- `action.library.refresh` now calls `LibrarySession.reloadFromHost()`, rejects unavailable/unsafe persistence and confirms the refreshed catalog state.
- `action.object.update-metadata` has typed description/tags input, revision check, validation, persistent update and a UI editor flow.
- `action.category.update-metadata` is hidden by the capability registry because category description/icon fields are not supported by the current model; category covers use the separate supported cover action.
- `action.search.history.clear` is hidden because search history is not persisted.
- These two unavailable actions do not appear as enabled no-ops.

This verifies the four previously named F04 paths; it does not claim that every one of the 121 handlers has received a full end-to-end source-to-persistence audit.

### F05 — action icons

- Shared `createButton` / `createIconButton` render an icon span and delegate actual host rendering through `UiLifecycleOwner.renderIcon`.
- Obsidian view adapter uses the host `setIcon` API.
- Visible labels and accessible names remain present; icon failure does not remove text.
- DOM tests cover icon span, host adapter delegation, label/accessibility and icon-absent fallback.
- Full icon-to-minimum-host-version compatibility matrix remains a residual; do not claim every icon is verified across all supported Obsidian releases.

The stale shared-UI comment claiming `iconKey` was metadata-only was corrected on the final commit.

## 4. Installable 0.1.3 artifact

The final Package workflow verified the existing installable artifact on exact HEAD:
- ZIP: [`dist/2ESDS-Android-install-0.1.3.zip`](https://github.com/MyFajr/2esds/raw/feature/android-gallery-ux/dist/2ESDS-Android-install-0.1.3.zip)
- ZIP Git blob: `02fa3fcd327fa0d6f74dab909a5b1c0893da2102`
- `dist/2esds/main.js` blob: `72f2e17c9e9ea40312e0f4fbc9ece5b02d99176f` (544,162 characters; no Ajv reference)
- `dist/2esds/styles.css` blob: `77a4e5ae5091ed51b3e1f4391f2444704cda5c04`
- `dist/SHA256SUMS.txt` blob: `9c5ba15c9ae64dac15bbda3aa348cb9f0eae6853`

SHA-256 manifest:
```
099a48df4b8f351602f9de9666308ec5bd50d3b970a34d4d92f69ae2ac34696c  2esds/main.js
a2f404f662d61f802bc394ffda1e183f0d32a45562e84a6c38e0feb4d1a4c189  2esds/manifest.json
524d99f2eb41ef6a728b833fae5f3dbc5e7b15059987779dc9b15f811761501a  2esds/styles.css
6574632dbe3c70dcd2a43d28ff0ecfde731806f931e5acf5882029481aad4108  2esds/versions.json
1ce9f29fcaf5b671822eb449638e0630acbd5065f66df76e310eb336b48e1ea0  INSTALL-ANDROID.txt
```

All temporary one-shot formatter/package/schema workflows were removed from the product branch. No merge, release or tag occurred.

## 5. Matrix and remaining work

The updated matrix is a partial checkpoint and explicitly **NOT COMPLETE**. It does not yet contain a row for every paragraph, nested bullet, table row, action, command, decision and acceptance criterion across Stage 1–7.

Remaining work:
1. Complete full atomic source intake and row-level traceability across Stage 1–7; link each row to exact implementation symbol, UI entrypoint, schema/model, behavioral test, exact SHA and CI/package evidence.
2. Finish the exhaustive F01/F02 Callout contract-to-schema/parser/renderer/contrast mapping, including every owner v1.2 property and every family/alias/fallback state.
3. Finish F05 icon compatibility matrix against the declared minimum supported Obsidian API/version.
4. Continue F07 full 121-action / 13-profile per-action trace, with actual UI placements, capability state, use case, persistence, outcome and feedback—not only registry presence.
5. Continue F08/F09 shared UI/accessibility/lifecycle and complete Gallery/Preview/category/selection/bulk parity re-audit against the Stage5 wireframes and Stage6 contracts.
6. Continue F10 Palette/Background conformance corpus and complete field round-trip/unknown-field policy.
7. Continue F11 separate Reading View and Live Preview adapter source-to-code-to-test audit.
8. Continue F12 persistence/backup/restore/ZIP security, fault-injection and external interoperability coverage.
9. Reconcile documentation/ADR/worklog/evidence drift (F13) append-only; do not rewrite historical snapshots.
10. Keep the PR OPEN / NOT MERGED until the task completion gate is met.

Android physical runtime and manual Desktop Obsidian QA remain **NOT VERIFIED / OWNER-WAIVED / NON-BLOCKING**. Automated CI is not host-runtime evidence.

**Checkpoint status:** exact HEAD `eb0984b`; CI PASS; Package PASS; 96 files / 914 tests PASS; three visual JSON Schemas meta-validated and compiled with selected schema/runtime parity tests; F06 global PARTIAL; atomic Stage 1–7 matrix NOT COMPLETE; PR #28 OPEN / NOT MERGED; no merge/release/tag.
