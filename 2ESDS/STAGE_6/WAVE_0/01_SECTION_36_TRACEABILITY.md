# Stage 5 §36 — Stage 6 acceptance traceability

**Source of truth:** 2ESDS/STAGE_5_7_UX_UI_PRODUCT_SPEC.md, §36.  
**Priority source:** the same document, §29.1 only.  
**Rule:** this matrix maps requirements; it does not mark unimplemented Stage 6 features as passed.

| ID | Exact §36 acceptance intent | Stage 6 design source | Planned implementation area | Required evidence | Current status |
|---|---|---|---|---|---|
| C36-01 | Main navigation works on Android and Desktop | 06_1 UI Foundation; 06_2 Navigation; 06_7 QA | ItemView/workspace navigation and responsive layout | Navigation integration tests; final device/runtime checks | SPECIFIED; device runtime DEFERRED / NOT VERIFIED |
| C36-02 | Palettes and backgrounds are displayed separately | 00 Scope; 02 Shared Contracts; 06_3 Catalogs | Separate Palette and Background catalog roots and typed routes | Type/contract tests; UI integration test proving no cross-type leakage | SPECIFIED; NOT IMPLEMENTED |
| C36-03 | Categories open and filter the correct object type | 06_3 Catalogs | Typed category scope and category navigation | Query/contract tests for both object types | SPECIFIED; NOT IMPLEMENTED |
| C36-04 | Cards show correct preview and dates | 02 Shared Contracts; 06_3 Catalogs | Typed card view models and preview presentation | Fixture-backed mapping tests; unknown dates remain unknown | SPECIFIED; NOT IMPLEMENTED |
| C36-05 | Search, filters and sorting work | 06_3 Catalogs | Query state, ranking, filter and deterministic sort pipeline | Unit/contract tests for exact-vs-partial search, filters and sort | SPECIFIED; NOT IMPLEMENTED |
| C36-06 | Favorites and Recents do not mix object types | 02 Shared Contracts; 06_3 Catalogs | Typed object references and separate mutation scopes | Type/contract tests and mixed-list integration tests | SPECIFIED; NOT IMPLEMENTED |
| C36-07 | Applying Palette does not change Background and vice versa | 02 Shared Contracts; 06_4 Actions, Preview and Feedback | Separate apply/unapply use cases | G-01 conformance tests for independent state transitions | SPECIFIED; Stage 4 core exists; Stage 6 UI NOT IMPLEMENTED |
| C36-08 | The two editors are independent and call the correct validators | 06_5 Editors | Separate Palette and Background editor flows | Editor unit/integration tests; validator dispatch tests | SPECIFIED; NOT IMPLEMENTED |
| C36-09 | Preview does not modify the real note without user action | 02 Shared Contracts; 06_4 Actions, Preview and Feedback | Neutral preview sandbox | Isolation test proving no Vault/Markdown/YAML/frontmatter mutation | SPECIFIED; NOT IMPLEMENTED |
| C36-10 | Bulk selection, move and delete work with confirmation | 06_6 Selection and Bulk; 06_4 Actions | Typed selection and safe bulk command flow | Bulk contract/integration tests; confirmation and partial-result tests | SPECIFIED; NOT IMPLEMENTED; bulk scope is P1 in §29.1 |
| C36-11 | Every visible button performs an action or is correctly unavailable | 06_4 Actions, Preview and Feedback; 02 Shared Contracts | Action Registry, one dispatcher, Capability Map | Action coverage test: every visible action resolves to a handler or disabled reason | SPECIFIED; NOT IMPLEMENTED |
| C36-12 | No empty buttons or placeholders presented as finished features | 06_4 Actions, Preview and Feedback; 06_7 QA | Action availability and release-gate checks | UI/action inventory test and acceptance review | SPECIFIED; NOT IMPLEMENTED |
| C36-13 | Large libraries do not load the entire DOM at once | 06_3 Catalogs; 06_7 QA | Pagination, bounded rendering and query revision protection | Large-fixture DOM-count and responsiveness measurements | SPECIFIED; NOT IMPLEMENTED; performance NOT MEASURED |
| C36-14 | Closing views/modals cleans up listeners | 06_2 Navigation; 06_7 QA | Obsidian lifecycle ownership and disposal | Lifecycle integration tests with repeated open/close/unload | SPECIFIED; NOT IMPLEMENTED |

## Priority cross-reference — §29.1

The matrix above does not redefine priorities. The only priority source is §29.1:

- **P0 / Stage 6:** Core-01 through Core-09 and Core-14, plus D6. These include separate catalogs, search, basic sorting/filters, Grid/List, object/category interaction surfaces, preview/apply, editors, favorites/recents, Trash/restore UI contracts, action registry and basic UI states. Any durable write remains gated by Stage 7.
- **P1 / Stage 6:** D3–D5, D8, B15 bulk select/actions/category operations/tags/activity log/saved filters/version snapshots/shortcuts, and D7 Desktop drag-and-drop.
- **P2 / Stage 6:** D7 Android long-press drag, D9 user category cover, and advanced B15 tools.
- **Stage 7, not Stage 6:** Core-10 through Core-13 durable import/export, conflict resolution, partial import/recovery, backup/restore and migrations. The §29.1 B15/C multi-item/category export is P0 for Stage 7, not a reason to implement storage in Stage 6.

## Acceptance interpretation

1. SPECIFIED means the design requirement and evidence type are mapped; it is not implementation completion.
2. Stage 6 acceptance requires actual implementation and evidence for the applicable rows.
3. Android/Desktop runtime checks are deferred by owner instruction and remain NOT VERIFIED. This does not turn C36-01 into PASS.
4. Performance remains NOT MEASURED until real measurements exist.
5. The Stage 4 G-01 core behavior is existing evidence; the Stage 6 UI integration still needs its own tests.
6. No parser, CM6 semantic decorations, new markup syntax, Light/Dark variants, table cell backgrounds, or decorative Callout system is introduced by this matrix.
