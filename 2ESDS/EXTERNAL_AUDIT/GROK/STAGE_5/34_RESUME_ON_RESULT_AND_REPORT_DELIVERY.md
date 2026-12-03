# 34 — Resume-on-result instruction and GitHub report delivery

**Date:** 2026-12-03  
**Repository:** `MyFajr/TZ`  
**Branch:** `audit/grok-stage-5-deep-verification`  
**Related standing protocol:** [31_AUTONOMOUS_CONTINUATION_PROTOCOL.md](31_AUTONOMOUS_CONTINUATION_PROTOCOL.md)  
**Latest owner packet:** [32_OWNER_DECISION_PACKET.md](32_OWNER_DECISION_PACKET.md)  
**Latest checkpoint:** [33_PROTOCOL31_CHECKPOINT.md](33_PROTOCOL31_CHECKPOINT.md)

## 1. This is an execution clarification, not a new project authorization

Continue to follow protocol #31. This task makes the resume trigger and the required user-facing report delivery explicit.

Do not wait for the owner to send another numbered task. Do not ask the owner to restate a next task when a result, decision, permission, correction, or evidence has already arrived.

## 2. Trigger: any new relevant owner input

Whenever the owner sends any of the following in the current interaction or supplies it through a linked report/file:

- D1 Stage 5 decision: ACCEPT / ACCEPT WITH CONDITIONS / REJECT / DEFER;
- D2 G-11 decision;
- D3 patch A–D choices and/or explicit document-edit permission;
- Stage 6 start authorization with a defined scope;
- ADR-002 decision;
- Desktop or Android device access, test evidence, or QA result;
- a correction, new commit, report, or other relevant project result;

immediately:
1. Read the exact owner wording/source and the newest relevant GitHub content.
2. Determine which gates have actually opened. Never infer permission beyond the exact wording.
3. Execute every useful next step already authorized by the owner and protocol #31.
4. If one step creates a new result, continue to the next independent useful step in the same active work cycle.
5. Publish each meaningful result as a new sequential Markdown report in `2ESDS/EXTERNAL_AUDIT/GROK/STAGE_5/` on this audit branch, unless the owner explicitly authorizes a different target.
6. Read each report back from GitHub and verify its content and commit.
7. In the response to the owner, provide the result and report link; then continue if useful authorized work remains.

## 3. Exact treatment of D1 / D2 / D3

Use the response template from report #32, but accept equivalent unambiguous natural-language decisions.

- **D1:** Record only the decision explicitly stated. Stage 5 acceptance does not itself authorize Stage 6, Stage 7, code edits, PR merges, or runtime PASS.
- **D2:** Apply the selected G-11 choice only to the scope explicitly permitted. A decision alone does not grant permission to edit canonical files or source code.
- **D3:** A yes/no choice for a patch is not sufficient permission to edit `main` unless the owner explicitly authorizes that target and scope. Apply only authorized documentation patches. Do not modify code.
- **Stage 6:** Start only when Stage 5 is explicitly accepted, required dependencies/gates are resolved as specified, and the owner separately authorizes a concrete Stage 6 scope.
- **Runtime QA:** Record VERIFIED/PASS only from actual device execution and adequate evidence. Keep untested surfaces NOT VERIFIED.

## 4. Every response must include a GitHub-published report when work was performed

For every meaningful action or batch of actions:
- publish a complete Markdown report to GitHub;
- fetch it back and verify the exact file;
- include in the user-facing response:
  1. what was done;
  2. what was actually checked;
  3. what remains blocked / not verified;
  4. the direct report URL;
  5. the full commit SHA;
  6. the next autonomous step.

Provide the direct URL as ordinary copyable text as well as a clickable link. Do not claim that a report was published until GitHub readback succeeds.

If no work can be done without a missing owner/device/permission input, publish one concise checkpoint only when the blocker state materially changes. Do not create repeated empty reports.

## 5. Recursive continuation rule

After reporting a result, immediately inspect whether another distinct, useful, authorized step remains. If yes, perform it without waiting for another owner task. Repeat:

**new input → verify → classify gates → act → publish report → read back → respond with URL + SHA → continue.**

Pause only under protocol #31 §6. No fabricated background execution: this loop runs when Grok is actively invoked or receives new material; it is not an always-on background process.

## 6. Unchanged hard boundaries

All constraints in protocol #31 §4 remain in force. In particular:
- no autonomous source-code, development-branch, PR, merge, user-file, `data.json`, or Obsidian-settings changes;
- no canonical `main` edits without exact owner permission;
- no changes to approved Semantic IDs or groups;
- keep Palette and Background independent;
- no Light/Dark variants, table cell/row/column backgrounds, 32 decorative Callouts, or `:::` syntax;
- no production parser before ADR-002 acceptance;
- no Stage 6/7 before their respective explicit gates and authorization;
- preserve Stage 4 as **OWNER ACCEPTED / TECHNICAL RUNTIME QA NOT VERIFIED** until evidence changes the latter status;
- preserve Stage 5 as **OWNER ACCEPTED: NO** until the owner explicitly accepts it.

**This task is not Stage 5 acceptance, not G-11 selection, not patch permission, and not Stage 6/7 authorization.**
