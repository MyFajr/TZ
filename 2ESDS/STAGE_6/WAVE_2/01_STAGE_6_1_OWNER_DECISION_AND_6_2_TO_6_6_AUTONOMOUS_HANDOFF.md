# Stage 6 — owner decision packet and autonomous execution handoff for 6.2–6.6

**Date:** 2026-12-04  
**Repository:** `MyFajr/TZ`  
**Scope:** documentation/readiness work now; implementation only after the explicit owner gates below  
**Primary input:** [Stage 6.1 independent acceptance audit](../EXTERNAL_AUDIT/GROK_STAGE_6_1_ACCEPTANCE_AUDIT.md)  
**Canonical context:** [CURRENT_CONTEXT.md](../../CURRENT_CONTEXT.md)

## 1. Mission

Continue from the verified Stage 6.1 audit. Do not restart earlier work and do not repeat checks whose evidence is still current.

The owner wants the following execution model:

1. Keep **6.1 UI Foundation** as a separately reviewed and accepted foundation.
2. Once the owner has explicitly accepted 6.1 and authorized implementation, execute **6.2 → 6.6 as one autonomous master assignment**.
3. Preserve the formal boundaries, deliverables, dependencies and acceptance criteria of each substage. One assignment does not mean one mixed implementation.
4. Work through all newly unblocked and authorized tasks recursively without waiting for the owner to send another prompt after each substage.
5. Verify each substage locally with its relevant tests and evidence, but do not stop merely to request permission to begin the next already-authorized dependent substage.
6. After 6.2–6.6 are complete, publish a consolidated report with separate evidence sections for every substage. Stage 6.7 remains a distinct final integration/QA/acceptance phase and must not be silently folded into 6.2–6.6.

This task does **not** itself constitute owner acceptance of 6.1 or authorization to begin 6.2 implementation.

## 2. First: independently refresh the actual state

Read and verify, from GitHub, the latest versions of:

- `2ESDS/CURRENT_CONTEXT.md`;
- `2ESDS/CONTEXT_CHANGELOG.md`;
- `STAGE_6/EXTERNAL_AUDIT/GROK_STAGE_6_1_ACCEPTANCE_AUDIT.md`;
- `STAGE_6/SPECIFICATION/README.md`;
- `STAGE_6/SPECIFICATION/00_SCOPE_AND_GOVERNANCE.md`;
- `STAGE_6/SPECIFICATION/01_ARCHITECTURE_AND_BOUNDARIES.md`;
- `STAGE_6/SPECIFICATION/02_SHARED_CONTRACTS_AND_CAPABILITIES.md`;
- `STAGE_6/SPECIFICATION/06_1_UI_FOUNDATION.md` through `06_7_INTEGRATION_QA_ACCEPTANCE.md`;
- `STAGE_6/SPECIFICATION/09_AI_EXECUTION_PROTOCOL.md`;
- the current dependency-aware task ledger and relevant Stage 5 §29.1 / §36 sources.

Verify the supplied audit publication commit `81d6e06c19ac86eeb173b98f36fe0d32a7c68372` and distinguish:
- the TZ documentation commit;
- the implementation branch HEAD;
- the commits actually covered by CI;
- the current blob SHAs of the reports and context files.

Do not rely on a SHA copied from chat or an old context snapshot without checking it.

## 3. Stage 6.1 — owner decision packet, not self-acceptance

The current audit verdict is **CODE-COMPLETE — OWNER ACCEPTANCE REQUIRED**. It is not owner acceptance.

Prepare a concise, evidence-backed owner decision record that answers:

- What exact code-level acceptance criteria for 6.1 are VERIFIED, and where is the evidence?
- What remains NOT VERIFIED or NOT MEASURED?
- Does the specification require Desktop/Android runtime QA before code-level acceptance, or can the owner accept 6.1 with those checks explicitly deferred to the final QA gate? Quote/reference the normative source rather than guessing.
- What is the precise scope and impact of open G-07? Establish from the specification whether it blocks 6.1 acceptance, a later icon/action work package, or only the affected item. Do not invent icon keys or mark G-07 closed without evidence.
- Are there any actual code defects or only owner/device decisions and deferred evidence?

Give a clear recommendation (ACCEPT, ACCEPT WITH CONDITIONS, or REJECT) with exact conditions and residual gates. Do not make the decision on the owner's behalf.

If the owner decision is still absent, mark it **OWNER DECISION REQUIRED** and stop before production 6.2 code. Do not reinterpret the owner's request to prepare this task as acceptance of 6.1.

## 4. Prepare one master execution package for 6.2–6.6

Create a single, self-contained but source-linked execution package for the owner to authorize as one batch. It must preserve the official substage specifications and must not replace them.

Include:

- **6.2 Navigation:** Obsidian view, navigation state, lifecycle ownership, routing, focus/draft safety and the exact gate from the 6.2 specification.
- **6.3 Catalogs:** distinct typed Palette and Background catalogs, query/paging, bounded rendering and their separate contracts.
- **6.4 Actions, Preview and Feedback:** dispatcher, capabilities, stable Action IDs, feedback profiles, preview isolation and Apply/Unapply boundaries.
- **6.5 Editors:** separate Palette and Background editor models, type-specific validation, draft lifecycle and preview; no production durable writes.
- **6.6 Selection & Bulk:** query-snapshot selection, correct behavior beyond rendered DOM, safe typed bulk UX and outcome reporting.

For each substage, include:
1. exact normative source sections;
2. deliverables and in-scope files/modules (confirm against actual repository before implementation);
3. dependencies and prerequisites;
4. independent tasks that can safely run in parallel;
5. tasks that must remain sequential;
6. tests and objective acceptance evidence;
7. owner/device/architecture gates;
8. stop conditions and safe continuation paths;
9. explicit exclusions.

Use Stage 5 §29.1 as the only priority source. Do not create a competing P0/P1/P2 system. Do not silently drop P1/P2 items; retain them in the appropriate backlog.

## 5. Autonomous execution protocol after owner authorization

When a later owner message or canonical context update explicitly records both:
- Stage 6.1 acceptance (including any conditions); and
- authorization to implement Stage 6.2–6.6 as one batch,

resume immediately from the master package. Do not ask the owner to re-send already stated scope or to authorize each substage separately.

Then:

1. Recheck the latest repository state and exact authorized branch/base.
2. Build an internal dependency-aware ledger for 6.2–6.6.
3. Start all READY and authorized tasks. Parallelize only independent work with stable interfaces and disjoint file ownership.
4. Keep Palette and Background ownership, models, validators, repositories and UI surfaces strictly separate.
5. Complete 6.2 before dependent navigation consumers; then proceed through the dependency graph for 6.3–6.6. Follow the actual ledger if it identifies a valid dependency ordering different from a simplistic numeric sequence, while preserving all seven official substage identities.
6. After each substage, run its relevant quality gates and record evidence in the internal ledger. Do not stop just to send an interim chat report.
7. Immediately continue to every newly unblocked, authorized task. If one workstream is blocked, continue independent authorized work.
8. After implementation of all required 6.2–6.6 work, run the consolidated cross-substage checks once, after interfaces stabilize.
9. Reassess the backlog recursively after every meaningful result. Continue until no authorized READY task remains, or a concrete owner/device/architecture/tool blocker prevents further safe progress.
10. Do not claim completion where evidence is absent. Mark each item VERIFIED, NOT VERIFIED, NOT MEASURED, OPEN or BLOCKED with a precise reason.

The recursion applies within the active execution session and available platform limits. It does not imply infinite background execution, automatic wake-up, or continuation after the session/tool invocation ends.

## 6. Mandatory architecture and owner boundaries

- No 6.2–6.6 production implementation before explicit 6.1 acceptance and explicit batch authorization.
- No Stage 6.7 execution in this batch; 6.7 is the distinct final integration, QA and acceptance stage after 6.2–6.6.
- No Stage 7 implementation.
- No production persistence, CRUD writes, import/export, backup/restore or migration work reserved for Stage 7. Fixture-backed in-memory adapters are dev/test only; no silent production fallback.
- Do not change the 30 approved Semantic IDs, their definitions or five groups.
- Do not mix Palette and Background.
- Do not introduce Light/Dark variants.
- Do not set table cell/row/column backgrounds.
- Do not implement the 32 decorative Callouts.
- Do not use `:::` as 2ESDS syntax.
- Do not create a production parser or full CM6 semantic decorations before ADR-002 is accepted.
- Preserve all 121 Action IDs, 13 feedback profiles, G-01/G-09/G-10/G-11 and existing Stage 4 contracts.
- Do not invent icon IDs or action visual records. Resolve G-07 only from the actual installed icon set and normative action records.
- Do not modify user notes/Markdown/YAML/frontmatter, `data.json`, the user's plugin folder, Obsidian settings or user files.
- Do not modify unrelated development branches, existing PRs, the default branch of the code repository, or merge anything without separate permission.
- No new dependencies/frameworks without demonstrated need and explicit approval.
- Never weaken/delete tests to make a check pass; never use fake tests, `any`, lint suppressions or placeholder success.
- Keep every implementation on the explicitly authorized isolated branch(es); inspect branch/base and working tree before writes.

## 7. Reporting and GitHub publication

For the present preparation run, publish:
- the owner decision packet;
- the single master 6.2–6.6 execution package;
- a concise report of what was actually verified and what remains gated.

For the later implementation run, publish one consolidated evidence-backed report with separate subsections for 6.2, 6.3, 6.4, 6.5 and 6.6, including exact implementation HEAD(s), changed-file scope, tests, CI runs, acceptance mapping, residual blockers and next gate.

Use these report destinations unless the repository structure has a verified reason to adjust them:
- Preparation report: `2ESDS/STAGE_6/EXTERNAL_AUDIT/GROK_STAGE_6_2_TO_6_6_READINESS_REPORT.md`
- Implementation report: `2ESDS/STAGE_6/EXTERNAL_AUDIT/GROK_STAGE_6_2_TO_6_6_EXECUTION_REPORT.md`

For every meaningful publication:
1. fetch the current file and blob SHA before replacing an existing file;
2. publish on `MyFajr/TZ` main only;
3. read the published file back from GitHub;
4. verify its key sections and links;
5. record the exact commit SHA and blob SHA;
6. update `CURRENT_CONTEXT.md` and append one concise event to `CONTEXT_CHANGELOG.md`, preserving all unrelated content;
7. read both context files back and verify the publication.

Do not modify the plugin source repository merely to publish these task/report/context documents.

## 8. Grok chat response contract

The owner does not want implementation details or long explanations in the Grok chat.

After the present preparation run, return **only**:
- the GitHub URL of the preparation report;
- the GitHub URL of the master 6.2–6.6 execution package;
- the full documentation commit SHA;
- the CURRENT_CONTEXT URL.

After the later authorized implementation run, return **only**:
- the GitHub URL of the consolidated implementation report;
- the full implementation commit SHA (and separate SHA values if there are multiple authorized branches);
- the CURRENT_CONTEXT URL.

Do not paste report details into chat. Do not claim work is complete unless the linked report and readback prove it.

## 9. Stop conditions

Stop and request the owner only when:
- Stage 6.1 acceptance or batch authorization is still missing;
- a product/architecture choice is not determined by accepted sources;
- a required device/runtime check needs the owner's device or access;
- a real data-integrity, compatibility, stable-ID or Palette/Background boundary defect is found;
- a tool or permission prevents safe continuation;
- the next action would cross an explicit owner boundary.

Do not stop because one substage has finished, because an interim report could be sent, or because independent authorized work remains. Do not stop all work when only one independent workstream is blocked.

## 10. Immediate next action

Execute Sections 2–4 now: refresh evidence, prepare the 6.1 owner decision packet, and publish the single 6.2–6.6 master execution package plus readiness report. Because 6.1 owner acceptance and 6.2–6.6 implementation authorization are not yet recorded, do not modify plugin code or start 6.2 implementation in this preparation run.
