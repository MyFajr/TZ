# Stage 6.2–6.6 — Wave 8: G-07 metadata completeness and recursive code-level closeout

**Date:** 2026-12-04  
**Owner authorization:** The owner supplied the G-07 closeout report and directs Grok to continue autonomously. This task continues the existing authorization for code-level work on `MyFajr/2esds`, branch `feature/stage-6-2-to-6-6`. Do not ask the owner to choose routine metadata values, icons, mappings, or intermediate implementation steps. Do not wait for another owner prompt when the next action is clear, feasible, logical, and already authorized.

## 1. Latest evidence and baseline

- Latest G-07 report: https://github.com/MyFajr/TZ/blob/main/2ESDS/STAGE_6/EXTERNAL_AUDIT/GROK_STAGE_6_G07_ICON_METADATA_CLOSEOUT_REPORT.md
- Owner-supplied documentation commit: `2d0e3395323322618892929a781f8af78fa54d38` (documentation commit, not plugin implementation HEAD).
- Latest canonical context: https://github.com/MyFajr/TZ/blob/main/2ESDS/CURRENT_CONTEXT.md
- Latest G-07 implementation report states:
  - implementation branch `feature/stage-6-2-to-6-6`;
  - start HEAD `579437f2362338639e91b8eb97f3a974cf33f080`;
  - final HEAD `53dc408686d93fefd2515d6598d8e49a5710128d`;
  - CI #146 SUCCESS: https://github.com/MyFajr/2esds/actions/runs/47281295178;
  - local `npm run check` PASS, 124 tests;
  - 121/121 action visual rows and 56 unique icon keys;
  - runtime icon rendering in Obsidian Desktop/Android NOT VERIFIED.
- Fresh GitHub readback of `src/features/actions/action-visual-metadata.ts` at the reported final branch tip shows the current `ActionVisualMetadata` interface has only:
  `id, label, accessibleName, iconKey, iconSource, placement, feedbackProfile`.
- Fresh readback of `tests/unit/action-visual-metadata.test.ts` shows coverage for 121 IDs, non-empty icon/name/label, and distinct Palette/Background library icons. It does not by itself prove the full G-07 field contract or runtime icon availability.
- Fresh readback of Stage 5.6A `2ESDS/STAGE_5/06_ACTION_RECORDS.md` says:
  - iconName is a proposed Lucide/Obsidian icon; installed availability and Android rendering require actual UI-spike verification;
  - accessibleName appends current target name/type when context-dependent;
  - availability derives from canonical stage designation and runtime prerequisites;
  - message keys follow `ui.message.<action-id-without-action-prefix>.<outcome>`, with only profile-applicable outcomes required.
- Canonical Stage 6.4 specification `2ESDS/STAGE_6/SPECIFICATION/06_4_ACTIONS_PREVIEW_FEEDBACK.md` §3 requires the 121 records to cover label, accessible name, icon key, placements, priority, destructive, availability, feedback profile, message keys, and confirmation/undo/retry/cancel rules.
- Canonical Stage 6.4 §5–7 also defines hidden/disabled/enabled/loading capability states, 13 feedback profiles, required outcomes, idempotency, cancellation, outcome-unknown, retry and undo semantics.
- Previous recursive Stage 6.2–6.6 report: https://github.com/MyFajr/TZ/blob/main/2ESDS/STAGE_6/EXTERNAL_AUDIT/GROK_STAGE_6_2_TO_6_6_RECURSIVE_CLOSEOUT_REPORT.md
- Existing Wave 6 task: https://github.com/MyFajr/TZ/blob/main/2ESDS/STAGE_6/WAVE_6/01_STAGE_6_2_TO_6_6_RECURSIVE_GAP_CLOSURE.md
- Previous G-07 task: https://github.com/MyFajr/TZ/blob/main/2ESDS/STAGE_6/WAVE_7/01_G07_ICON_METADATA_AUTONOMOUS_RESOLUTION.md

**Important:** verify the live branch tip before writing. It may have advanced since the report. Preserve newer commits and work; never reset, force-push, rewrite history, or discard changes. Re-run checks on the exact final tested SHA; historical CI/test claims are not fresh evidence.

## 2. Research-backed icon API guidance

The research supports using Obsidian's native Lucide icon API rather than adding an icon package:
- Obsidian TypeScript API index documents `getIcon(iconId)` and `getIconIds()`; `getIcon` returns SVG or null for an unregistered identifier: https://obsidian-developer-docs.pages.dev/Reference/TypeScript-API/
- API detail: https://marcusolsson.github.io/obsidian-plugin-docs/reference/typescript/functions/getIcon
- Obsidian icon-based UI examples use `setIcon` with identifiers from the built-in Lucide library: https://obsidian-developer-docs.pages.dev/Reference/TypeScript-API/ExtraButtonComponent/setIcon
- Obsidian developer docs show the built-in icon naming convention (for example `lucide-rotate-ccw` in the ExtraButton example): https://github.com/obsidianmd/obsidian-developer-docs/blob/main/en/Plugins/User%20interface/Settings.md
- Lucide recommends using the relevant icon package/API rather than shipping an unnecessarily large icon catalog: https://lucide.dev/guide/lucide
- Accessible icon-only controls need an accessible action name; tooltips are supplementary. Toggle state must be programmatically exposed: https://designsystem.utah.gov/library/components/buttonsTags/iconButton and https://design-system.agriculture.gov.au/components/button/accessibility

Do not blindly assume the public Lucide catalog equals the exact icon set in every Obsidian version. Verify identifier format and host support against the actual pinned `obsidian` API types and, when possible, the real host. No dependency/package change is authorized.

## 3. Primary objective A — complete the G-07 contract audit

Do not treat 121 rows plus six metadata fields as full G-07 closure.

Build a complete, machine-checkable **121-row traceability matrix** against:
- Stage 5.6A `06_ACTION_RECORDS.md`;
- canonical Stage 5 command registry / product specification §25.1.3;
- Stage 5 components and interaction/data contracts;
- Stage 6.4 §§2–7;
- actual dispatcher, handlers, capability map and feedback implementation.

For each of the 121 canonical IDs, account for every applicable field:

1. canonical Action ID (exact; no changes);
2. canonical label;
3. accessible name, including target/type context when required;
4. proposed icon key and resolved icon key;
5. evidence for icon identifier support (type/API evidence and actual runtime registry/render evidence where available);
6. all normative placement(s);
7. priority, traced to the exact source (do not infer or raise priority);
8. destructive flag, traced to the exact source;
9. availability/capability state and reason (hidden / disabled / enabled / loading as applicable);
10. canonical feedback profile (preserve exactly 13);
11. applicable message keys/outcomes, following the Stage 5.6A deterministic key rule and profile outcome requirements;
12. confirmation requirements;
13. undo eligibility and required checkpoint/revision evidence;
14. retry eligibility and safe/retryable condition;
15. cancellation behavior and safe boundary;
16. idempotency/duplicate-activation rule where mutation is possible;
17. whether the control is icon-only, text+icon, toggle, or decorative icon use, and its accessibility behavior;
18. source references and test/evidence references.

Do not fabricate values for fields that are not explicitly defined. Use a typed representation such as `not-applicable`, `not-defined-in-source`, or a documented derivation only where the canonical contract permits it. Distinguish:
- source-defined static metadata;
- runtime-derived capability/availability;
- UI presentation behavior;
- operation-specific feedback behavior.

If a field is derived at runtime, model the derivation against the canonical capability/dispatcher contract rather than copying one static value into every action row. If source documents conflict, create a conflict record and do not silently rewrite the spec.

## 4. Primary objective B — close the implementation/test gap

- Extend the visual metadata contract or introduce a narrowly scoped typed action-presentation contract so that every normative G-07 field is represented or traceably derived.
- Avoid duplicating runtime behavior into a static metadata file. Keep static visual identity separate from dynamic capability and operation state where that matches the architecture.
- Keep one canonical Action ID and one handler per semantic action; no cloned commands per placement.
- Ensure all 121 rows map exactly once to the canonical registry and Stage 5.6A.
- Verify every applicable message key and feedback outcome against the 13 canonical profiles.
- Verify destructive confirmation requirements and safe undo/retry/cancel behavior against the real dispatcher/use-case implementation. Metadata must not claim undo/retry/cancel when the underlying operation cannot safely provide it.
- Ensure icon-only controls have stable accessible names; visible text+icon controls do not announce the same icon twice; toggle controls expose their current/pressed state using existing component conventions.
- Keep Stage 7 actions hidden. Keep Stage 6 save-like commands disabled when durable capability is absent.
- Do not claim that a registered handler is functional if it is only a scaffold/no-op.
- Add focused regression tests for exact 121-row parity, required/derived field completeness, message-key correctness, profile compatibility, capability state, destructive/undo/retry/cancel invariants, accessibility metadata and stage visibility.
- Keep tests deterministic and avoid relying on public Lucide web catalog membership as proof of the installed host set.

## 5. Primary objective C — verify icon claims honestly

The latest report says the 56 icon keys are Lucide names consumed via Obsidian `setIcon`, but does not provide Desktop/Android rendering evidence.

1. Inspect the live `obsidian` dependency version, type declarations, lockfile and relevant API signatures.
2. Confirm exact naming convention and whether plain Lucide names or `lucide-`-prefixed identifiers are expected by the pinned API/runtime.
3. Where the real Obsidian host is available, enumerate/check identifiers using the supported host API and attempt SVG rendering for all unique icon keys (56 per report), recording missing IDs and actual Obsidian version/platform.
4. If only unit tests/host mocks are available, state exactly what they prove and do not present them as real runtime registry verification.
5. If the real host is unavailable, keep Desktop/Android render status NOT VERIFIED and provide a minimal reproducible probe for a later authorized runtime QA. Do not start Stage 6.7 to obtain that evidence.
6. If a key is absent in a supported host, choose a semantically sound, actually registered alternative only when the evidence supports it. Record every substitution. No emoji, invented IDs, remote icon downloads, or new dependency.

## 6. Primary objective D — recursive continuation across authorized code-level gaps

After G-07 audit/fixes, return to the live Wave 6 scope and independently inspect all remaining Stage 6.2–6.6 gaps. Continue every READY item that is:
- within the existing Stage 6.2–6.6 authorization;
- fully specified by accepted contracts;
- feasible in the current repository/session;
- logically useful and testable without crossing a prohibited gate.

In particular, reassess:
- 6.2 navigation/view lifecycle, multiple leaves, cleanup, cancellation, context preservation, focus and responsive behavior;
- 6.3 typed catalog separation, search ranking/tie-breaks, stale response protection, cursor paging, lazy/bounded DOM, bounded thumbnail work, state/error recovery and cache invalidation;
- 6.4 true per-action functional behavior, dispatcher correctness, capability states, feedback outcomes, idempotency, G-01/G-09/G-10/G-11;
- 6.5 every accepted Palette/Background schema field, separate validators, field paths, draft preservation, revision conflicts, preview isolation and no production writes;
- 6.6 query-snapshot selection, unloaded-result semantics, scope changes, typed selection, partial results and safe cancellation.

Do not manufacture work. The previous recursive closeout report says some remaining items are externally gated; revalidate rather than repeating that conclusion mechanically. If a deterministic in-scope code gap is found, fix it, test it, and continue. If an item requires runtime/device access, virtualization measurement, a new product decision, ADR-002, Stage 6.7 or Stage 7, record it as BLOCKED/NOT VERIFIED and continue independent READY work.

### Mandatory recursive loop

After every meaningful result:
1. update the evidence ledger with requirement, source, status, dependency, changed paths and exact tested commit;
2. recompute READY / BLOCKED / NOT APPLICABLE for all remaining items;
3. immediately execute all newly READY, authorized tasks without waiting for another owner message;
4. add regression tests and rerun focused checks after each fix;
5. continue independent workstreams when one item is blocked;
6. revisit earlier checks if later changes affect their assumptions;
7. run the full `npm run check` and verify CI on the exact final tested commit;
8. stop only when no logically useful, feasible and authorized READY item remains, or a concrete environment/session/owner gate prevents further work.

This is recursive execution within the current session, not a promise of background execution after the session ends. Do not create speculative refactors or endless cosmetic polish.

## 7. Strict boundaries

- Work only on `MyFajr/2esds:feature/stage-6-2-to-6-6`; verify current tip and preserve newer work.
- No PR, merge, force-push, rebase of shared history, branch deletion, default-branch change or unrelated branch work.
- No package/dependency/lockfile/build configuration changes without separate owner authorization.
- No edits to normative Stage 5 specifications or ADRs to manufacture compliance.
- No user vault files, user plugin installation folder, `data.json`, Obsidian settings or personal data.
- Do not change the 30 approved Semantic IDs, definitions or five groups.
- Do not mix Palette and Background; no Light/Dark variants; no table cell/row/column backgrounds.
- Do not implement the 32 decorative Callouts.
- Do not use `:::` as 2ESDS syntax.
- No production parser or CM6 semantic decorations before ADR-002 acceptance.
- No durable persistence or production writes.
- **Stage 6.7 is NOT authorized and must not start.**
- **Stage 7 is NOT authorized and must not start.**
- Do not mark runtime/device QA VERIFIED or performance MEASURED without real evidence.
- Do not claim G-07 CLOSED unless every required field has a source-backed disposition and every required verification has actual evidence. If only code-level contract coverage is complete, report that precise status and retain runtime verification as NOT VERIFIED.
- Owner acceptance remains separate from CI success or code-level completion.

## 8. Required GitHub deliverables

Publish the final report at:

`2ESDS/STAGE_6/EXTERNAL_AUDIT/GROK_STAGE_6_2_TO_6_6_WAVE_8_G07_AND_CODELEVEL_CLOSEOUT_REPORT.md`

The report must include:
- start/final implementation HEAD and branch;
- changed paths and commit list;
- complete 121-row G-07 traceability matrix (in report or linked machine-readable artifact);
- all field dispositions and exact canonical source references;
- message-key/profile validation results;
- icon-key/API/runtime verification distinction and any substitutions;
- 121 Action ID / 13 feedback-profile parity;
- 6.2–6.6 requirement-by-requirement READY/CLOSED/BLOCKED/NOT VERIFIED matrix;
- tests, exact commands, exit codes, test counts, tested SHAs and CI URL;
- runtime/device and performance evidence or explicit NOT VERIFIED / NOT MEASURED;
- residual blockers and why recursion stopped;
- explicit statement that Stage 6.7 and Stage 7 were not started;
- owner acceptance not assumed.

Read the published report back from GitHub and verify it. Append a factual, non-duplicated entry to `2ESDS/CURRENT_CONTEXT.md` and `2ESDS/CONTEXT_CHANGELOG.md`, read both back, and record exact commit/blob SHAs. Preserve prior reports and history.

## 9. Grok chat response contract

Grok's chat response must contain only:
1. the GitHub URL of the final report;
2. the full MyFajr/TZ documentation commit SHA for the report/context update;
3. the GitHub URL of the updated CURRENT_CONTEXT.

No task text, report details, explanations, logs, test output, or summary in chat.

**Begin immediately:** verify the latest implementation branch tip and read all canonical sources before making changes. Continue recursively until no logically useful, feasible, authorized READY work remains.
