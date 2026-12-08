# 2ESDS — Post-0.1.3 audit, package-workflow fix and verification — cycle 01

Date: 2026-12-08  
Repository: MyFajr/2esds  
PR: https://github.com/MyFajr/2esds/pull/28  
Task: https://github.com/MyFajr/TZ/blob/main/2ESDS/CONTINUATION_TASKS/POST_0_1_3_DEEP_AUDIT_AND_PRODUCT_GAP_CLOSURE_2026-12-08.md  
Previous audit: https://github.com/MyFajr/TZ/blob/main/2ESDS/EXECUTION_REPORTS/INDEPENDENT_AUDIT_POST_0_1_3_CYCLE_00_2026-12-08.md

## 1. Workflow defect discovered and fixed

The first PR package run 48015846457 failed only at the SHA-256 step. The log showed that the workflow changed directory to dist/2esds, while SHA256SUMS.txt contains paths relative to dist (2esds/main.js, 2esds/manifest.json, etc.). As a result, sha256sum attempted to read dist/2esds/2esds/... and reported all four files missing. ZIP verification was skipped because of that failure.

Fix committed to feature/android-gallery-ux:
- Commit: db9cc64782aef94bddb060c40fcb1cec9e587c45
- File: .github/workflows/package.yml
- Change: verify checksums from dist root with sha256sum -c SHA256SUMS.txt, so manifest paths resolve correctly.
- No plugin runtime source or user data was changed by this correction.

## 2. Verification on the corrected exact SHA

New HEAD: db9cc64782aef94bddb060c40fcb1cec9e587c45

Quality gate run:
https://github.com/MyFajr/2esds/actions/runs/48016111387

Result: COMPLETED / SUCCESS on exact new HEAD.

Package workflow run:
https://github.com/MyFajr/2esds/actions/runs/48016119252

Result: COMPLETED / SUCCESS on exact new HEAD. Verified steps:
- dependencies installed;
- production bundle rebuilt;
- quality gate on exact source commit passed;
- manifest/version consistency passed;
- dist inventory (four installable files) passed;
- committed build reproducibility passed;
- SHA-256 checksums passed;
- ZIP structure and entry integrity passed.

The initial failing run is retained as evidence of the defect; the corrected run is the release/package verification to use going forward.

## 3. Pull request

PR #28:
https://github.com/MyFajr/2esds/pull/28

Base: delivery/android-installable  
Head: feature/android-gallery-ux  
Head SHA after workflow fix: db9cc64782aef94bddb060c40fcb1cec9e587c45  
Status: OPEN / DRAFT. Do not merge automatically. The package workflow has passed, but the product-contract P0/P1 findings in the independent audit remain assigned for continued work.

## 4. Product contract work remains open

This package workflow success does not close the product-contract findings listed in cycle 00:
- complete Callout v1.2 schema/emitter and Obsidian --callout-color compatibility;
- strict nested Palette Schema validation and end-to-end preservation of every supported field, including paletteEffects/accessibility;
- composition-aware contrast;
- remaining structural visual roles and renderer token mappings;
- semantic scope/docs synchronization with accepted ADR-004;
- category cover/preview behavior;
- effect budget comparison with ADR-009;
- ZIP interoperability/property/fuzz evidence beyond the current package archive validation;
- README/worklog/evidence synchronization and lint process failure propagation.

These must be worked recursively according to the linked continuation task. Do not stop at this successful package run.

## 5. Android / Desktop verification status

- Android physical runtime: NOT VERIFIED — OWNER WAIVED / NON-BLOCKING. Do not request it.
- Android static/automated compatibility: continue to run.
- Desktop host runtime: NOT VERIFIED in this audit unless subsequently supported by a real automated host run.
- Mock/unit/integration tests must not be described as real host/device tests.

## 6. Next action

Continue the P0/P1 backlog under the mandatory autonomous cycle: inspect diff, focused tests, full check, commit/push, verify remote SHA, wait for that SHA's CI, inspect job logs and artifacts, publish a new immutable report, then immediately continue to the next unblocked item. Do not wait for another owner message.
