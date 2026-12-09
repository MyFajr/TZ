# Cycle 04 checkpoint — test and installable package recovery

**Date:** 2026-12-09  
**Product repository:** https://github.com/MyFajr/2esds  
**Working branch:** `feature/android-gallery-ux`  
**Exact verified HEAD:** [`46f4092494af7c935e4cd667354ea79a0a4733b2`](https://github.com/MyFajr/2esds/commit/46f4092494af7c935e4cd667354ea79a0a4733b2)  
**PR:** [#28](https://github.com/MyFajr/2esds/pull/28) — OPEN / NOT MERGED, base `delivery/android-installable`  
**Branch comparison:** 266 commits ahead / 0 behind `delivery/android-installable` at this checkpoint; count is historical integration depth, not a merge-safety criterion.

## 1. Final exact-SHA gates

| Gate | Run | Exact SHA | Result |
|---|---|---|---|
| CI quality gate | [48276095442](https://github.com/MyFajr/2esds/actions/runs/48276095442) | `46f4092494af7c935e4cd667354ea79a0a4733b2` | SUCCESS |
| Package rebuild and verification | [48276103300](https://github.com/MyFajr/2esds/actions/runs/48276103300) | `46f4092494af7c935e4cd667354ea79a0a4733b2` | SUCCESS |

CI job `148206181777` completed Typecheck, Lint, Format check, Test, Build and Validate package successfully. Raw Vitest summary: **96/96 test files passed; 909/909 tests passed**.

Package job `148206220663` completed every step successfully:
- fresh production bundle rebuild;
- exact-SHA quality gate;
- manifest/version consistency;
- exact four-file install inventory;
- committed build reproducibility against source build;
- SHA-256 verification;
- ZIP extraction, six-entry inventory and entry-by-entry integrity comparisons.

The package workflow ended with: `Package verified: inventory, SHA-256 and ZIP structure OK`.

## 2. Test recovery

The checkpoint at `79c89f5` had six failing tests across five files. Investigation separated behavior guarantees from stale or incomplete test harness expectations.

Changes made on the feature branch:
- `tests/integration/stage7-package-actions.test.ts`: assert the restore operation is retained in the journal with `rolled_back` status and that no incomplete operation remains. The test no longer assumes the journal should be empty after a rollback.
- `tests/integration/stage7-persistence-faults.test.ts`: exercise the fail-closed case where both the write and authoritative readback fail; assert the actual typed feedback that the session remains blocked pending reload. The durable rollback/reconciliation implementation was not weakened.
- `tests/helpers/ui-harness.ts`: support `childElementCount` and attribute selectors needed by the renderer tests.
- `tests/unit/gallery/albums-and-selection.test.ts`: reacquire the sort control after event-driven redraw rather than interacting with a detached element.
- `tests/unit/catalog-query-seam.test.ts`: locate a removable filter chip by its accessible `aria-label`; await the asynchronous redraw after Reset and verify that the search query remains unchanged.
- `tests/unit/visualization/callout-v12-contract.test.ts`: assert the intended logical `padding-inline` / `padding-block` CSS output and responsive constraints instead of requiring a physical shorthand declaration.

The exact final CI log confirms all 909 tests pass. Intermediate failing/cancelled runs are historical and are not used as final evidence.

## 3. Installable 0.1.3 package refresh

The Package failure at `bee52f6` was traced to a stale generated `dist/2esds/main.js`: the production build succeeded, but the committed dist bundle differed from a fresh build. The generated root `main.js` is ignored and is produced by esbuild; it must not be hand-edited.

A temporary, one-shot GitHub Actions workflow rebuilt the bundle from source, copied the resulting production bundle and matching stylesheet into `dist`, regenerated SHA-256 sums, assembled the Android ZIP, and ran `scripts/validate-package.mjs`. Its workflow was then removed from the branch. Generated artifacts were published through the connected GitHub App as Git blobs and read back from GitHub by exact blob SHA.

Current artifacts:
- Android ZIP: [`dist/2ESDS-Android-install-0.1.3.zip`](https://github.com/MyFajr/2esds/raw/feature/android-gallery-ux/dist/2ESDS-Android-install-0.1.3.zip)
- ZIP Git blob SHA: `02fa3fcd327fa0d6f74dab909a5b1c0893da2102`
- `dist/2esds/main.js` Git blob SHA: `72f2e17c9e9ea40312e0f4fbc9ece5b02d99176f`
- `dist/2esds/styles.css` Git blob SHA: `77a4e5ae5091ed51b3e1f4391f2444704cda5c04`
- `dist/SHA256SUMS.txt` Git blob SHA: `9c5ba15c9ae64dac15bbda3aa348cb9f0eae6853`

The SHA-256 manifest contents on the verified branch:
```
099a48df4b8f351602f9de9666308ec5bd50d3b970a34d4d92f69ae2ac34696c  2esds/main.js
a2f404f662d61f802bc394ffda1e183f0d32a45562e84a6c38e0feb4d1a4c189  2esds/manifest.json
524d99f2eb41ef6a728b833fae5f3dbc5e7b15059987779dc9b15f811761501a  2esds/styles.css
6574632dbe3c70dcd2a43d28ff0ecfde731806f931e5acf5882029481aad4108  2esds/versions.json
1ce9f29fcaf5b671822eb449638e0630acbd5065f66df76e310eb336b48e1ea0  INSTALL-ANDROID.txt
```

All four published artifacts (main.js, styles.css, SHA256SUMS.txt, ZIP) were read back from GitHub and their blob SHAs matched the create-blob responses. The Package workflow independently rechecked the internal archive entries and checksums on the final exact HEAD.

## 4. PR status

PR #28 description was updated to this checkpoint and the precise residual list. Live GitHub metadata after the update:
- state: OPEN;
- merged: false;
- head: `46f4092494af7c935e4cd667354ea79a0a4733b2`;
- base: `ea672539fa6c3fe5b19bf9bac6d89c7493fc35ca`;
- mergeable metadata: true / `clean`.

This does not authorize or imply merge. No merge, release, tag or default-branch update was performed.

## 5. Remaining findings — honest boundary

### F06 — schema conformance remains PARTIAL

Separate canonical Draft 2020-12 documents exist for Palette v2, Background v1 and Callout v1.2. The current `tests/unit/schema-documents.test.ts` checks the declared dialect and identifiers, known structural contracts, required semantic IDs and local reference resolution. It does **not** yet validate each schema against the actual Draft 2020-12 meta-schema or run a shared valid/invalid conformance corpus against the runtime validators. ADR-014 also records this exact boundary. Do not claim full JSON Schema/runtime-validator conformance until that evidence exists.

### Full Stage 1–7 atomic audit/matrix remains NOT COMPLETE

The existing Cycle 04 matrix contains verified checkpoint rows, earlier sample rows and a pointer to the 121-action trace, but it is not yet a complete row-per-requirement matrix for every source paragraph, bullet, table row, action, sub-stage and acceptance criterion across Stage 1–7. This checkpoint adds verified evidence for the recovery cases, final quality gate and package integrity; it does not close the whole matrix.

Continue F01–F13 source-to-code-to-test reconciliation, including exact action and capability behavior, Callout v1.2 end-to-end conformance, Gallery/Preview parity, schema conformance, Stage4 adapters, Stage7 failure/fault behavior and documentation drift. Keep each residual linked to its primary source, implementation symbol, exact test and evidence.

### Host QA

Android physical-device and manual Desktop Obsidian QA remain **NOT VERIFIED / OWNER-WAIVED / NON-BLOCKING**. Automated CI is not host runtime evidence.

## 6. Next READY work

1. Complete F06 with true Draft 2020-12 meta-schema validation and a shared valid/invalid schema/runtime corpus, without adding any runtime validator or dynamic compilation to the Android bundle.
2. Expand the atomic Stage 1–7 traceability matrix from primary sources; do not promote sampled rows into full coverage.
3. Reconcile remaining F01–F13 findings and supersede stale ADR/worklog/evidence claims with append-only records.
4. Re-run CI and Package on one exact SHA after every further code/package change.
5. Keep PR #28 OPEN / NOT MERGED until the task completion gate is actually met.

**Checkpoint status:** CI PASS; Package PASS; 96 files / 909 tests PASS; installable 0.1.3 ZIP verified on exact HEAD; atomic Stage 1–7 audit NOT COMPLETE; F06 PARTIAL; PR OPEN / NOT MERGED; no release/tag.
