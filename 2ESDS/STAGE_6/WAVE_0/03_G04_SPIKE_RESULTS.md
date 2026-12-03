# G-04 — Vanilla TypeScript + Obsidian API spike

**Decision status:** OPEN — provisional recommendation only  
**Date:** 2026-12-03

## Question

Can Stage 6 use Vanilla TypeScript and the native Obsidian API for its view/navigation layer without introducing a UI framework or extra runtime dependency?

## Baseline and isolation

- Repository: MyFajr/2esds
- Source branch: feature/phase-4-rendering-engine
- Verified Stage 4 HEAD from PR #14: ebe4123ec8003caf8aea5d7c176b6c1a9c9bd8ec
- Temporary experiment branch: feature/experiment-g04-vanilla-obsidian-ui-spike
- The temporary branch was created directly from the exact Stage 4 commit SHA.
- Before adding spike files, src/main.ts was fetched from the new branch and its blob SHA matched the Stage 4 base file exactly.
- The spike is not imported by src/main.ts and is not wired into the production ESDSPlugin.

## Experimental files

Only these paths were added/edited on the temporary branch:

- src/spikes/g04/README.md
- src/spikes/g04/counter-model.ts
- src/spikes/g04/vanilla-item-view.ts
- tests/spikes/g04/counter-model.test.ts

The implementation uses:
- native Obsidian ItemView;
- Plugin.registerView and Plugin.addCommand;
- workspace leaf setViewState / revealLeaf;
- native DOM creation methods;
- view-owned registerDomEvent listeners;
- a pure TypeScript interaction reducer with unit tests.

## Actual verification

| Check | Result | Evidence |
|---|---|---|
| Branch created from exact Stage 4 SHA | VERIFIED | GitHub create-branch action succeeded using ebe4123ec8003caf8aea5d7c176b6c1a9c9bd8ec |
| Branch starts with unchanged production entry | VERIFIED | src/main.ts blob SHA on the spike branch equals the Stage 4 base blob SHA 38c63549bf5b8b7526b40c2f9a81591305dd8a80 |
| Spike paths written and read back | VERIFIED | GitHub file creation/update returned commit/blob SHAs; files are isolated under spike/test directories |
| Existing production modules unchanged by this work | VERIFIED WITHIN CHANGE SCOPE | No production path was written; no package/build/manifest/lockfile path was written |
| TypeScript typecheck | PASS on run #114 | Typecheck passed on commit 3fad5d515d2a6dc2866ac2bca4a819de7dec6586. [Run #114](https://github.com/MyFajr/2esds/actions/runs/47165106758) |
| ESLint | FAILED on run #114; correction committed, rerun pending | Lint reported no-floating-promises and Workspace.revealLeaf requiring Obsidian 1.7.2 while minAppVersion is 1.5.0. The spike removed revealLeaf and normalized UI sentence case in commit 6a688f9d563f6840fbdf39d5c467f5abbf3a758a. No post-correction run is available. |
| Prettier | NOT RUN | Run #114 stopped at lint; later steps were skipped |
| Unit tests | NOT RUN | Run #114 stopped at lint; later steps were skipped |
| Production build | NOT RUN | Run #114 stopped at lint; later steps were skipped |
| Obsidian runtime UI | NOT RUN | Explicitly excluded by owner instruction for Android/Desktop runtime QA; no disposable host installation was performed |
| Accessibility runtime | NOT VERIFIED | No device/runtime session |
| Performance | NOT MEASURED | No runtime benchmark |

A local git clone attempt was made only to execute checks, but the environment could not resolve github.com; it failed before obtaining a working tree. This is an environment limitation, not a test failure or a passing result.

## Technical assessment

**Positive evidence**
- The existing Stage 4 project already has strict TypeScript, the Obsidian API package and an established build/test toolchain. The spike requires no additional package to express the view and command contracts.
- Native ItemView, workspace commands and Component-owned DOM events fit the existing modular-monolith direction.
- The experiment keeps UI code outside core and does not change the production entry point.
- The interaction reducer is pure and can be unit tested without loading Obsidian runtime modules.
- The proposed approach does not require React/Vue/Svelte, a state library, DI container or service locator for this small host integration.

**Limitations / unproven points**
- The first CI run #113 exposed a spike-source import-kind error (TS1361), corrected in commit 3fad5d5. Run #114 then passed typecheck but failed lint on an unsupported revealLeaf API and a promise rule. The API call was removed in commit 6a688f9; the subsequent README-only commit is 6499acb. No post-correction CI run is available, so lint/format/tests/build are not yet verified.
- No actual Obsidian view was opened; layout, focus, keyboard navigation, screen-reader output, close/reopen behavior and workspace restoration are not proven.
- The current spike demonstrates a small ItemView and command, not the full responsive Stage 6 shell, catalog rendering or editor complexity.
- Android/Desktop runtime QA and performance remain deferred / not measured.
- G-07 icon review remains open; the spike icon is a temporary view icon, not approval of the product-wide action icon catalog.

## Recommendation

**PROVISIONALLY FAVOR Vanilla TypeScript + native Obsidian API as the G-04 baseline. Do not mark G-04 closed yet.**

Reason: the inspected Stage 4 codebase and project toolchain already align with this option; the small experiment uses only native host APIs and pure TypeScript, with no demonstrated need for a framework or additional dependency. No competing framework has a measured advantage in the current evidence.

Conditions before closing G-04:
1. Obtain a post-lint-fix CI run covering typecheck, lint, formatting, tests and build; record actual evidence.
2. Review the spike diff to confirm only the four isolated paths changed.
3. If owner continues to defer device QA, record the runtime/accessibility limitation explicitly and do not claim device compatibility or runtime PASS.
4. Owner accepts the G-04 decision record before Wave 1 starts.

No production UI implementation, dependency change, package/build configuration change, PR creation, merge, or Stage 7 work is authorized by this result.
