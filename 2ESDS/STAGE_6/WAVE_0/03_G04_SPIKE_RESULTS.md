# G-04 — Vanilla TypeScript + Obsidian API spike

**Decision status:** OWNER ACCEPTED WITH CONDITIONS — Vanilla TypeScript + native Obsidian API baseline  
**Date:** 2026-12-03

## Question

Can Stage 6 use Vanilla TypeScript and the native Obsidian API for its view/navigation layer without introducing a UI framework or extra runtime dependency?

## Baseline and isolation

- Repository: MyFajr/2esds
- Source branch: feature/phase-4-rendering-engine
- Verified Stage 4 HEAD from PR #14: ebe4123ec8003caf8aea5d7c176b6c1a9c9bd8ec
- Temporary experiment branch: feature/experiment-g04-vanilla-obsidian-ui-spike
- Latest branch commit after README-only evidence note: 29c7bfde796046efcf3b9c339585bc5206189a13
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
- workspace leaf setViewState;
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
| TypeScript typecheck | PASS | CI run #116 on commit 6499acb2cf647f6dd97faafb48db7ba63766602b |
| ESLint | PASS | CI run #116 on commit 6499acb2cf647f6dd97faafb48db7ba63766602b |
| Prettier | PASS | CI run #116 on commit 6499acb2cf647f6dd97faafb48db7ba63766602b |
| Unit tests | PASS | CI run #116 on commit 6499acb2cf647f6dd97faafb48db7ba63766602b; includes tests/spikes/g04/counter-model.test.ts |
| Existing production build | PASS | CI run #116 on commit 6499acb2cf647f6dd97faafb48db7ba63766602b; the spike is deliberately not imported into the production entry or bundle |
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
- The initial CI runs #113 and #114 exposed two spike-source issues (TS1361 import kind; then lint findings for promise handling and revealLeaf compatibility with minAppVersion 1.5.0). They were corrected in commits 3fad5d5 and 6a688f9. CI run #116 then completed SUCCESS on commit 6499acb, passing typecheck, lint, formatting, unit tests and build. The branch subsequently received a README-only evidence note in commit 29c7bfde796046efcf3b9c339585bc5206189a13; the tested source/test blobs are unchanged.
- No actual Obsidian view was opened; layout, focus, keyboard navigation, screen-reader output, close/reopen behavior and workspace restoration are not proven.
- The current spike demonstrates a small ItemView and command, not the full responsive Stage 6 shell, catalog rendering or editor complexity.
- Android/Desktop runtime QA and performance remain deferred / not measured.
- G-07 icon review remains open; the spike icon is a temporary view icon, not approval of the product-wide action icon catalog.

## Recommendation

**OWNER ACCEPTED WITH CONDITIONS: Vanilla TypeScript + native Obsidian API is the G-04 baseline.**

Reason: the inspected Stage 4 codebase and project toolchain already align with this option; the small experiment uses only native host APIs and pure TypeScript, with no demonstrated need for a framework or additional dependency. No competing framework has a measured advantage in the current evidence.

Conditions before closing G-04:
1. Owner accepted this G-04 recommendation on 2026-12-03. Wave 1 still requires a separate explicit authorization.
2. Keep the four-file spike isolated; do not wire it into the production entry without separate authorization.
3. Keep Android/Desktop runtime, accessibility and performance statuses explicitly NOT VERIFIED / NOT MEASURED until actual checks are authorized and performed.
4. Reconsider a framework only if a measured Stage 6 requirement cannot be met with native Obsidian APIs and Vanilla TypeScript.

This acceptance selects the UI technology baseline only. It does not by itself authorize Wave 1, production UI implementation, dependency changes, package/build configuration changes, PR creation/merge, or Stage 7 work.
