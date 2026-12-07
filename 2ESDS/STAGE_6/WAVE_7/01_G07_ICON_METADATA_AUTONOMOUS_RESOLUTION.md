# Stage 6.2–6.6 — G-07 icon metadata autonomous resolution

**Date:** 2026-12-04  
**Owner authorization:** The owner explicitly delegates technical resolution of G-07 to Grok. Do not ask the owner to choose individual icons, approve routine mappings, or provide intermediate instructions. This continues the existing authorization for code-level work on `MyFajr/2esds` branch `feature/stage-6-2-to-6-6`; it does not authorize Stage 6.7, Stage 7, PR/merge, user-data access, or any excluded work.

## 1. Inputs and verified baseline

- Functional-depth report: https://github.com/MyFajr/TZ/blob/main/2ESDS/STAGE_6/EXTERNAL_AUDIT/GROK_STAGE_6_2_TO_6_6_FUNCTIONAL_DEPTH_REPORT.md
- Supplied TZ documentation commit: `bf8fac047c6ee7e277b712218c131fd06604014f` (documentation commit, not plugin code HEAD).
- Report readback blob: `422dd3e16965ddc86861f6a709f04c599b78d2d2`.
- Canonical context: https://github.com/MyFajr/TZ/blob/main/2ESDS/CURRENT_CONTEXT.md
- Existing recursive gap-closure task: https://github.com/MyFajr/TZ/blob/main/2ESDS/STAGE_6/WAVE_6/01_STAGE_6_2_TO_6_6_RECURSIVE_GAP_CLOSURE.md
- Implementation repository/branch: `MyFajr/2esds` / `feature/stage-6-2-to-6-6`.
- Last reported implementation HEAD: `4b91762ae8823f7dc13772834b78633a96403405`. Re-read the live branch first; preserve any newer work and never reset/discard it.
- Last report: CI #143 SUCCESS; reported local `npm run check` PASS / 118 tests. These are historical report claims, not fresh evidence for this task.
- The current plugin `package.json` declares `obsidian: 1.14.4` as a development dependency and does not declare a separate Lucide dependency. Verify the current manifest/lockfile and installed package state yourself before relying on this snapshot. Do not add a dependency merely to obtain icons.

## 2. Normative contract — G-07

Read the latest versions of these sources before changing code:

1. `2ESDS/STAGE_6/SPECIFICATION/00_SCOPE_AND_GOVERNANCE.md`, especially G-07.
2. `2ESDS/STAGE_6/SPECIFICATION/06_4_ACTIONS_PREVIEW_FEEDBACK.md`, especially §3 and the registry/dispatcher/availability/feedback sections.
3. `2ESDS/STAGE_5/06_ACTION_RECORDS.md` (Stage 5.6A — all 121 visual records).
4. `2ESDS/STAGE_5/06_COMPONENTS_COMMANDS.md`, `2ESDS/STAGE_5/07_INTERACTION_DATA_CONTRACTS.md`, and the accepted product specification §§25.1.3, 29.1, 29.2 and 36.
5. The live code, action registry, UI components, tests, package manifests, lockfile, and the actual icon API/package available to the plugin.

G-07 requires an evidence-backed audit of all **121 per-action visual records**, including:
- label and accessible name;
- icon key and proof that the icon exists in the actual installed/host icon set;
- placement(s) and priority;
- destructive flag;
- availability/capability state;
- feedback profile and message keys;
- confirmation, undo, retry and cancel rules.

Preserve exactly 121 canonical Action IDs and 13 feedback profiles. Do not mint, rename, delete, derive, or repurpose Action IDs. The Stage 5.6A icon names are proposed mappings, not proof of runtime availability. The Stage 6.4 contract expressly forbids invented icon IDs and emoji substitutes. G-07 cannot be marked closed merely because a registry has 121 rows or TypeScript accepts a string.

## 3. Research findings and implementation direction

Use the installed Obsidian icon system as the primary source of truth; do not assume that the full current Lucide website catalog is bundled by the installed Obsidian host.

Relevant current technical references:
- Obsidian API reference index documents `getIconIds()`, `getIcon(iconId)`, `setIcon(parent, iconId)`, and `addIcon(iconId, svgContent)`: https://obsidian-developer-docs.pages.dev/Reference/TypeScript-API/
- Obsidian `getIcon` returns an SVG element or `null` for an unregistered icon: https://marcusolsson.github.io/obsidian-plugin-docs/reference/typescript/functions/getIcon
- Obsidian icon foundation describes its Lucide-based icon set: https://obsidian-developer-docs.pages.dev/Reference/CSS-variables/Foundations/Icons
- Lucide Vanilla JS documentation recommends explicit, tree-shakeable imports rather than bundling the entire icon catalog: https://lucide.dev/guide/lucide
- Lucide's icon catalog and design principles emphasize consistent, recognizable icons: https://lucide.dev/guide/
- Icon-only controls need an accessible action label; tooltips supplement rather than replace that label. Toggle buttons expose their state. References: https://designsystem.utah.gov/library/components/buttonsTags/iconButton and https://design-system.agriculture.gov.au/components/button/accessibility

Apply these principles:
1. Inspect the exact Obsidian API types and package version in the live branch, then determine what is available in the actual runtime. Use the actual host registry/API (for example `getIconIds()` to enumerate and `getIcon()` to verify/render) where supported. Do not infer availability from lucide.dev or from a type-only declaration.
2. Check the original Stage 5.6A proposed icon name first. Match the exact identifier format accepted by the installed host; do not blindly add/remove a `lucide-` prefix.
3. If an icon is absent, select the closest semantically accurate icon that is demonstrably present in the installed set. Use the action's canonical ID, Russian label, target type, placement and interaction as context. Record the original proposal, resolved icon, evidence, and reason for every substitution.
4. If no specific icon is a safe semantic match, use a neutral, existing generic icon as a fallback while retaining the complete accessible action name. Never use emoji, invented IDs, remote assets, or silently blank icons.
5. Keep icon resolution separate from command identity and command behavior. Prefer a small typed, deterministic visual-metadata map/resolver over scattering raw icon strings through components. Avoid loading the entire Lucide catalog; do not add packages or runtime dependencies without a proven requirement and separate authorization.
6. If the installed host exposes a supported way to verify registered IDs, use it. If host execution is unavailable in the current environment, build and run the strongest deterministic checks possible, explicitly report the missing host evidence, and do not claim runtime verification or full G-07 closure without it. Do not ask the owner to perform manual icon selection; produce a precise, self-contained host verification procedure or automated probe and continue all other READY work.

## 4. Required work

### 4.1 Complete 121-row audit

Create a machine-checkable crosswalk from all 121 canonical action records to the Stage 5.6A records. For every action, establish:
- exact canonical Action ID;
- canonical label and accessible name;
- proposed icon name;
- resolved installed icon ID;
- icon availability evidence (registry membership and/or successful host SVG resolution);
- placement and priority from normative sources;
- destructive and availability/capability state;
- feedback profile and applicable message keys/outcomes;
- confirmation/undo/retry/cancel rules;
- whether the action is icon-only, text+icon, toggle, or decorative icon use;
- source references and any fallback rationale.

Do not fabricate missing source metadata. Trace fields to the exact normative record. Where the source does not define a field, record that fact and apply the existing contract; do not silently create a new product rule.

### 4.2 Implement robust icon resolution

- Preserve all existing action IDs and their semantics.
- Resolve every Stage 6-visible action to a valid icon from the installed set.
- Keep Stage 7 actions hidden at the existing stage ceiling; do not expose them just because their visual metadata is complete.
- Ensure missing/unavailable icons degrade safely to a known registered fallback and never throw or render a broken/empty icon.
- Keep accessibility names independent of icon choice. Icon-only controls must expose their accessible name; tooltip is supplemental. Where visible text already names the action, mark the icon decorative for assistive technology to avoid duplicate announcements. Toggle controls must expose their pressed/current state using the existing component conventions.
- Reuse the same Action ID/handler for every placement. Do not clone commands for different surfaces.
- Preserve the existing Vanilla TypeScript + native Obsidian API baseline and dependency boundaries.

### 4.3 Automated verification

Add focused tests for:
- exactly 121 unique canonical IDs and exact parity with the Stage 5.6A table;
- every record has a non-empty label/accessibility name, placement, icon key, priority and valid feedback profile wherever required by the canonical contract;
- every resolved icon belongs to the verified icon set;
- every missing proposal resolves deterministically to an existing fallback and emits a traceable diagnostic;
- no invented icon IDs, emoji icons, or silently missing SVGs;
- accessible names remain stable regardless of icon substitution;
- toggle state semantics and decorative-icon hiding;
- Stage 7 visibility remains gated;
- one UI entry point still dispatches one canonical action/handler.

Run the repository's complete quality gate (`npm run check`) and verify the corresponding GitHub Actions run. Report exact commands, exit codes, test counts and CI URL. Do not copy historical PASS claims.

### 4.4 Runtime evidence

If a real Obsidian host is available to Grok, verify all resolved IDs using the host's actual icon registry and render representative/all icon SVGs. Include the Obsidian version and platform. If the host is not available, mark host runtime rendering NOT VERIFIED, provide a small reproducible host probe/test procedure, and keep the status distinction explicit. Do not claim Android/Desktop verification without actual execution.

## 5. Autonomous recursive execution — mandatory

Do not stop after writing an audit or discovering the first missing icon.

After every meaningful result:
1. update the task/evidence ledger and record exact source/test/commit evidence;
2. re-evaluate dependencies and classify each remaining item READY, BLOCKED, or NOT APPLICABLE;
3. immediately execute every newly READY, feasible, logical, unambiguous and already authorized item without waiting for another owner message;
4. fix in-scope defects, add regression tests, rerun affected checks, and repeat the loop;
5. when one item is blocked, continue independent READY items;
6. revisit earlier items if a later result changes their assumptions, and re-run impacted checks.

Continue recursively until no logically useful, feasible and authorized READY work remains, or until a concrete external blocker, environment/session limit, or owner-only gate prevents further progress. A blocked item does not justify stopping independent work. Do not manufacture work merely to keep the loop running.

After G-07 is technically resolved as far as the available evidence permits, return to the existing Wave 6 task and continue any still-READY, in-scope Stage 6.2–6.6 gap-closure work. Do not restart completed work unnecessarily; use the live branch and latest evidence.

## 6. Strict exclusions and safety boundaries

- **Stage 6.7 is NOT authorized and must not start.**
- **Stage 7 is NOT authorized and must not start.**
- No PR creation, merge, default-branch changes, or branch changes outside the existing authorized implementation branch.
- No durable persistence or production writes; no Stage 7 behavior exposure.
- No changes to user vault files, `data.json`, user plugin folders, Obsidian settings, or personal data.
- No dependency additions, package/lockfile/build configuration changes unless a separate owner authorization is obtained.
- No changes to canonical Action IDs, Semantic IDs, their definitions or groups.
- Do not mix Palette and Background.
- Do not introduce Light/Dark variants.
- Do not set table cell/row/column backgrounds.
- Do not implement the 32 decorative Callouts.
- Do not use `:::` as 2ESDS syntax.
- Do not create a production parser or CM6 semantic decorations before ADR-002 acceptance.
- Preserve the existing 13 feedback profiles and all other owner constraints.
- Do not claim G-07 CLOSED, runtime VERIFIED, tests PASS, or performance MEASURED without exact reproducible evidence.

## 7. Required GitHub deliverables

Publish a consolidated report to:

`2ESDS/STAGE_6/EXTERNAL_AUDIT/GROK_STAGE_6_G07_ICON_METADATA_CLOSEOUT_REPORT.md`

The report must include:
- start and final implementation HEADs, branch and changed paths;
- a 121-row icon/metadata crosswalk or a linked machine-readable artifact;
- original icon proposal, resolved installed icon, evidence and fallback rationale;
- exact source traceability for every required metadata field;
- unresolved exceptions and why they cannot be resolved within the current authorization;
- automated test commands/results, counts, CI URL and runtime evidence;
- G-07 disposition using the canonical statuses (VERIFIED / PARTIAL / BLOCKED / NOT VERIFIED), with no inflated claims;
- remaining Stage 6.2–6.6 READY/BLOCKED items and why recursion stopped;
- explicit statement that Stage 6.7 and Stage 7 were not started.

Read the published report back from GitHub and verify its content. Then append an evidence-backed entry to `2ESDS/CURRENT_CONTEXT.md` and `2ESDS/CONTEXT_CHANGELOG.md`, read both back, and record their exact commit/blob SHAs. Do not overwrite or erase historical entries.

## 8. Grok chat response contract

The Grok response in chat must contain **only**:
1. the GitHub URL of the consolidated closeout report;
2. the full documentation commit SHA for that report;
3. the GitHub URL of the updated CURRENT_CONTEXT.

No report details, explanations, or copied task text in chat.
