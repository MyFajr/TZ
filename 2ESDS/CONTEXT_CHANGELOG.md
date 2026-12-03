# 2ESDS — Context changelog

## 2026-12-03 — Stage 5 follow-up audit

**Scope:** documentation-only updates in `MyFajr/TZ`, branch `main`.

- Reconciled the effective ZIP policy with the latest CURRENT_CONTEXT decision: the separate 15 MiB per-Palette/Background-payload cap is removed. Historical record retained and marked superseded. Active limits: 50 MiB per ZIP, 150 MiB total decompressed data, 10,000 file entries, maximum nested-archive depth 3 including the root.
- Added G-09: `action.trash.open` and `action.library.open.trash` have duplicate semantics. Proposed mapping: first ID canonical, second alias/tombstone; no duplicate runtime handler. Owner decision remains pending.
- Added G-10: Stage 6 may use a fixture-backed in-memory repository adapter only in dev/test; production durable writes remain unavailable until Stage 7. No silent fallback to memory and no access to user data/`data.json`.
- Reconciled the Stage 5 command-placement table to include all 121 identifier rows; clarified the Trash alias candidate.
- Corrected the package index from four to five static SVG mockups.
- Repeated the 35-item A1–F5 checklist and 21-screen inventory checks.

**Documentation commits:**
- Root specification: `a59f3a2a29cc831e2d8cedc852fe5e2255a9e957`
- 5.7 contracts: `a9fae2c970343f8267d56e85951a255b72708624`
- 5.6 command placement: `b9f9221de136d51df7af4548d68ba29fa96a787e`
- 5.6A action records: `f0804cce7a71fb9e2ee0ca9df8c15f625d3cd90f`
- 5.8 completeness audit: `f84467ae1bc0f102121a0aec908dde036eda5c79`
- Stage 5 index: `5670affbd49944ad575ba22a945e788449ffc6c9`

**Not performed:** no plugin source changes, development branch changes, PR changes, builds, tests, Obsidian runtime checks, device QA, or writes to user data/`data.json`.

**Stage status:** Stage 5 remains READY FOR OWNER REVIEW — DESIGN PROPOSAL, not accepted. Stage 6/7 remain not started.

### Follow-up checkpoint

- Canonical context updated and read back: [2ESDS/CURRENT_CONTEXT.md](CURRENT_CONTEXT.md)
- CURRENT_CONTEXT commit: `a6411f273535ac85a6432ce07cf36c6fd8d8f288`
- CURRENT_CONTEXT blob SHA: `01b238f85fbb0cb0ca75d8113193a2704a9f8f9f`

## 2026-12-03 — Owner decisions G-01/G-09/G-10

- G-01 accepted: Palette and Background apply/unapply independently; one layer never implicitly applies/removes the other.
- G-09 accepted: `action.trash.open` canonical; `action.library.open.trash` deprecated compatibility alias resolved before dispatch. Single registration/handler; keep both IDs, no rename/delete.
- G-10 accepted: typed repository ports, explicit composition-root adapter selection, shared adapter contract suite; in-memory only dev/test; production write capability gated until Stage 7 acceptance; typed errors and no silent memory fallback. Physical persistence remains Stage 7 ADR.
- No code, development branches, PRs, user files, `data.json`, or Obsidian settings were changed. Stage 5 is not accepted; Stage 6/7 have not started.

### Final checkpoint — G-01/G-09/G-10

- CURRENT_CONTEXT commit: `d40cc65b6b71131835cec87ade7bc6d6ae1662a9`
- CURRENT_CONTEXT blob SHA: `4f330a35da3db4f13c0c89a5280fe22d85e1989d`
- Final contract/audit corrections: 5.7 `455985e5b2e2748958bcf0215f2549fc903d1c25`; 5.8 `0b694933a73d320a0acc8c6ec1a6475c4da930b9`.
- Verified owner decisions are reflected in 5.6, 5.6A, 5.7, 5.8, root specification, README and CURRENT_CONTEXT.
