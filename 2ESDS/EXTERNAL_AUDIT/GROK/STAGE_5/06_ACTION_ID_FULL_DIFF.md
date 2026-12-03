# 06 — Action ID Full Diff
**Date:** 2026-12-03
**Method:** regex parse of first-column Action ID cells in markdown tables.
**SPEC slice:** `#### 25.1.3` through before `#### 25.1.4`.
**Records/Components:** lines matching `^\| action\.` table rows.

## Counts

| Source | Rows parsed | Unique |
|---|---:|---:|
| SPEC §25.1.3 | 121 | 121 |
| 06_ACTION_RECORDS.md | 121 | 121 |
| 06_COMPONENTS_COMMANDS.md (action rows) | 121 | 121 |

## Set equality

- SPEC Δ Records: ∅ (identical)
- SPEC Δ Components: ∅ (identical)
- Records Δ Components: ∅ (identical)

## Duplicates within a source

- SPEC: none
- Records: none
- Components: none

## Note on first-audit extraction error

An initial backtick-only parse of SPEC under-counted (108) because some narrative lines repeat IDs and not all rows were captured consistently. **Pipe-first-column parse yields 121/121 unique and matches Stage 5 tables exactly.**

## Full sorted ID list (121)

  1. `action.activity-log.clear`
  2. `action.activity-log.event.open`
  3. `action.activity-log.filter`
  4. `action.activity-log.rotate`
  5. `action.background.apply`
  6. `action.background.unapply`
  7. `action.backup.cancel`
  8. `action.backup.create`
  9. `action.backup.restore.commit`
 10. `action.backup.restore.inspect`
 11. `action.category.cover.remove`
 12. `action.category.cover.set`
 13. `action.category.create.background`
 14. `action.category.create.palette`
 15. `action.category.export`
 16. `action.category.hide`
 17. `action.category.merge`
 18. `action.category.move-items`
 19. `action.category.open`
 20. `action.category.pin`
 21. `action.category.rename`
 22. `action.category.reorder`
 23. `action.category.show`
 24. `action.category.sort`
 25. `action.category.trash`
 26. `action.category.update-metadata`
 27. `action.command.availability.explain`
 28. `action.diagnostics.copy-report`
 29. `action.editor.discard`
 30. `action.editor.exit`
 31. `action.editor.preview`
 32. `action.editor.redo`
 33. `action.editor.reset`
 34. `action.editor.reset-field`
 35. `action.editor.save`
 36. `action.editor.save-copy`
 37. `action.editor.undo`
 38. `action.editor.validate`
 39. `action.editor.validation.toggle-details`
 40. `action.export.cancel`
 41. `action.filter.open`
 42. `action.filter.reset`
 43. `action.filter.set`
 44. `action.import.background`
 45. `action.import.bundle`
 46. `action.import.cancel`
 47. `action.import.choose-entries`
 48. `action.import.commit`
 49. `action.import.inspect`
 50. `action.import.palette`
 51. `action.import.resolve-conflict`
 52. `action.library.export`
 53. `action.library.open.activity-log`
 54. `action.library.open.background`
 55. `action.library.open.categories`
 56. `action.library.open.favorites`
 57. `action.library.open.help`
 58. `action.library.open.palette`
 59. `action.library.open.recents`
 60. `action.library.open.settings`
 61. `action.library.open.trash`
 62. `action.library.refresh`
 63. `action.migration.run`
 64. `action.object.copy-id`
 65. `action.object.create`
 66. `action.object.create-from`
 67. `action.object.duplicate`
 68. `action.object.edit`
 69. `action.object.export`
 70. `action.object.favorite.add`
 71. `action.object.favorite.remove`
 72. `action.object.inspect-json`
 73. `action.object.move-category`
 74. `action.object.open`
 75. `action.object.open-details`
 76. `action.object.preview`
 77. `action.object.rename`
 78. `action.object.trash`
 79. `action.object.update-metadata`
 80. `action.object.version.restore`
 81. `action.object.versions.open`
 82. `action.operation.redo`
 83. `action.operation.report.copy`
 84. `action.operation.report.open`
 85. `action.operation.undo`
 86. `action.palette.apply`
 87. `action.palette.unapply`
 88. `action.preview.example.set`
 89. `action.preview.next`
 90. `action.preview.previous`
 91. `action.preview.scale.set`
 92. `action.search.clear`
 93. `action.search.history.clear`
 94. `action.search.open`
 95. `action.search.query`
 96. `action.selection.clear`
 97. `action.selection.duplicate`
 98. `action.selection.enter`
 99. `action.selection.exit`
100. `action.selection.export`
101. `action.selection.favorite.add`
102. `action.selection.favorite.remove`
103. `action.selection.invert`
104. `action.selection.move-category`
105. `action.selection.select-all-results`
106. `action.selection.tags.add`
107. `action.selection.tags.remove`
108. `action.selection.toggle-item`
109. `action.selection.trash`
110. `action.settings.hotkey.configure`
111. `action.settings.preference.set`
112. `action.settings.reset`
113. `action.sort.set`
114. `action.trash.delete-permanently`
115. `action.trash.empty`
116. `action.trash.open`
117. `action.trash.restore`
118. `action.view.set-density`
119. `action.view.set-grid`
120. `action.view.set-list`
121. `action.view.toggle-metadata`

## Verdict

**VERIFIED:** At this commit snapshot, the three normative/projection tables expose the **same 121 Action IDs**. Residual risk is future drift if SPEC changes without regenerating 06_* — process control still recommended (P1 process, not current data defect).
