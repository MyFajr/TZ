# Task 29 — Evidence Matrix

**Baseline reference:** code `d39d63c28180f55db01036149f628d77f9d40486`; docs `0dbdba49e7ea2149de699d9f72a72623c7c2b6a8`. Re-verify live before use.

| Area | Finding / action | Observed gap to re-check | Required evidence | Initial status |
|---|---|---|---|---|
| Filter UI | AUD-007 / `action.filter.open` | `filterPanelOpen` not consumed by main view | view render + interaction test; visible open/close | RECHECK |
| Filter behavior | AUD-007 / `action.filter.set` | catalog filtering exists; controls/panel integration unproven | UI-level filtering/reset tests | PARTIAL / RECHECK |
| Validation details | AUD-007 / `action.editor.validation.toggle-details` | state field not consumed by main view | editor view render tests | RECHECK |
| Preview scale | AUD-007 / `action.preview.scale.set` | state field not consumed by main view | actual preview sizing tests | RECHECK |
| Diagnostics copy | AUD-007 / `action.diagnostics.copy-report` | verify sanitization and clipboard rejection | clipboard success/failure tests | RECHECK |
| Activity screen | AUD-008 / `action.library.open.activity-log` | handler returns count toast; route/view absent in inspected code | durable Activity History screen and navigation tests | RECHECK |
| Activity filters | AUD-008 / `action.activity-log.filter` | handler returns count only | filter state + visible event list tests | RECHECK |
| Event details | AUD-008 / `action.activity-log.event.open` | handler returns toast summary | event detail view tests | RECHECK |
| Clear / rotate | AUD-008 | verify persistence host readback, not in-memory-only read | recreate session/repository from persisted host | RECHECK |
| Export cancel | AUD-006 / `action.export.cancel` | always warns; no cancellation test | actual cancel scenario or unavailable proof | RECHECK |
| Background import | AUD-006 / `action.import.background` | delegates to import.palette | kind-specific import fixture | RECHECK |
| Bundle import | AUD-006 / `action.import.bundle` | delegates to import.palette | mixed bundle fixture and manifest checks | RECHECK |
| Version list | AUD-006/AUD-009 / `action.object.versions.open` | toast summary, no list UI | selectable version list and restore path | RECHECK |
| Operation report | AUD-006 / `action.operation.report.open` | toast summary, no report view | report detail UI test | RECHECK |
| Undo/Redo category | AUD-009 / `moveToCategory` | ADR-003 says capture bypassed | undo/redo + restart + CAS tests | RECHECK |
| Undo/Redo tags | AUD-009 / `updateTags` | ADR-003 says capture bypassed | tags add/remove undo/redo tests | RECHECK |
| Scroll virtualization | Stage 6 residual | NOT VERIFIED in Task 28 report | contract review + DOM/window measurements | OPEN |
| Device QA | host-only | Desktop/Android NOT VERIFIED | real host test record only | NOT VERIFIED |
| Performance | host/device | NOT MEASURED | reproducible CPU/heap/large-library measurements | NOT MEASURED |
| Test counts | Task 28 report consistency | Activity History test count reported as both 8 and 9 | actual test output + corrected docs | RECHECK |

## Final evidence columns to populate

For each row, append:
- exact approved contract reference;
- actual code path / symbols;
- UI and repository behavior;
- test file and scenario names;
- command, EXIT code and exact counts;
- code commit SHA;
- matching CI run URL + SHA;
- status: CLOSED / PARTIAL / OPEN / NOT VERIFIED / NOT MEASURED;
- residual and next step.

Do not change an initial status to CLOSED without evidence.
