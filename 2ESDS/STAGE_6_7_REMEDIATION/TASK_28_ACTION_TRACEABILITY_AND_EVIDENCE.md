# Task 28 — Action Traceability and Evidence Matrix

**Статус:** начальный baseline; implementation evidence пока отсутствует.  
**Основное ТЗ:** [Task 28](./TASK_28_AUD_006_009_AUTONOMOUS_IMPLEMENTATION_AND_CLOSEOUT.md)  
**Execution log:** [TASK_28_EXECUTION_LOG.md](./TASK_28_EXECUTION_LOG.md)

## 1. Canonical action matrix — 22 AUD-006 IDs

| Action ID | Initial finding | Expected behavior / source | Handler/use case | Durable? | Regression test | Final status |
|---|---|---|---|---|---|---|
| action.activity-log.event.open | no handler | open selected durable ActivityEvent | TBD | read | TBD | NOT STARTED |
| action.activity-log.rotate | no handler | bounded durable history rotation | TBD | mutation | TBD | NOT STARTED |
| action.category.export | no handler | export category package | TBD | read/export | TBD | NOT STARTED |
| action.export.cancel | no handler | cancel active export safely | TBD | operation state | TBD | NOT STARTED |
| action.import.background | no handler | import Background package | TBD | mutation | TBD | NOT STARTED |
| action.import.bundle | no handler | import supported bundle | TBD | mutation | TBD | NOT STARTED |
| action.import.cancel | no handler | cancel import before durable commit | TBD | operation state | TBD | NOT STARTED |
| action.import.choose-entries | no handler | choose inspected entries | TBD | session state | TBD | NOT STARTED |
| action.import.commit | no handler | commit validated import exactly once | TBD | mutation | TBD | NOT STARTED |
| action.import.inspect | no handler | inspect/preflight without mutation | TBD | read | TBD | NOT STARTED |
| action.import.resolve-conflict | no handler | apply supported conflict resolution | TBD | session state | TBD | NOT STARTED |
| action.library.open.activity-log | no handler | open durable Activity History | TBD | read | TBD | NOT STARTED |
| action.migration.run | no handler | safe, idempotent supported migration | TBD | mutation | TBD | NOT STARTED |
| action.object.export | no handler | export one object | TBD | read/export | TBD | NOT STARTED |
| action.object.version.restore | no handler | restore retained object version as new revision | TBD | mutation | TBD | NOT STARTED |
| action.object.versions.open | no handler | list/open retained object versions | TBD | read | TBD | NOT STARTED |
| action.operation.redo | no handler | redo eligible operation with revision guard | TBD | mutation | TBD | NOT STARTED |
| action.operation.report.copy | no handler | copy operation report safely | TBD | host clipboard | TBD | NOT STARTED |
| action.operation.report.open | no handler | open operation report | TBD | read | TBD | NOT STARTED |
| action.operation.undo | no handler | undo eligible operation with revision guard | TBD | mutation | TBD | NOT STARTED |
| action.selection.export | no handler | export immutable selection snapshot | TBD | read/export | TBD | NOT STARTED |
| action.trash.empty | no handler | permanently delete only eligible Trash records | TBD | mutation | TBD | NOT STARTED |

## 2. Stage 6 placeholder matrix — 5 AUD-007 IDs

| Action ID | Initial behavior | Required result | Regression test | Final status |
|---|---|---|---|---|
| action.filter.open | placeholder warning | open real filter UI/state or unavailable | TBD | NOT STARTED |
| action.filter.set | placeholder warning | validate and apply filter | TBD | NOT STARTED |
| action.editor.validation.toggle-details | placeholder warning | toggle validation details | TBD | NOT STARTED |
| action.preview.scale.set | placeholder warning | validate/apply preview scale | TBD | NOT STARTED |
| action.diagnostics.copy-report | placeholder warning | copy sanitized real diagnostics report or unavailable | TBD | NOT STARTED |

## 3. Finding-to-fix evidence

| Finding | Baseline | Fix commit | Regression evidence | Matching CI | Final status |
|---|---|---|---|---|---|
| AUD-006 | OPEN / 22 actions without handlers | TBD | TBD | TBD | OPEN |
| AUD-007 | OPEN / 5 placeholder handlers | TBD | TBD | TBD | OPEN |
| AUD-008 | OPEN / UI uses volatile diagnostics | TBD | TBD | TBD | OPEN |
| AUD-009 | OPEN / no user undo/version restore | TBD | TBD | TBD | OPEN |

## 4. Evidence rules

For each completed row record:
- exact code path and symbol;
- exact handler and use case;
- exact test file + test name + assertion intent;
- exact command and exit code;
- exact final code commit;
- matching CI run URL and SHA;
- readback result;
- known limitations.

Do not set PASS/CLOSED because a handler was registered or a test file exists. A finding closes only when the actual behavior is implemented, regression evidence passes on the exact final HEAD, and the canonical audit ledger is updated consistently.
