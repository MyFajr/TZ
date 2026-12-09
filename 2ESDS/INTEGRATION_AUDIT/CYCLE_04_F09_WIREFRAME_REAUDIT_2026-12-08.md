# Cycle 04 — F09 Stage5 wireframe re-audit

**Code HEAD at audit:** `1a036a3` (`feature/android-gallery-ux`)  
**Method:** source-first against `main-view-renderer.ts`, `navigation/types.ts`, `i18n-ru.ts`, catalog query surface.

## Navigation destinations (Stage 6 IA)

| Destination | Present | Notes |
|-------------|---------|-------|
| library-home | YES | Entry with kind switch |
| palette-library | YES | Catalog + chips + sort/filter |
| background-library | YES | Same chrome |
| category | YES | Category-scoped catalog |
| favorites | YES | Destination + filterFavoritesOnly |
| recents | YES | Destination + filterRecentsOnly |
| search-results | YES | Query-driven |
| details-preview | YES | Large preview surface |
| palette-editor | YES | Stage7-gated fields |
| background-editor | YES | Stage7-gated fields |
| selection-mode | YES | Bulk bar + multi-select |
| settings-help | YES | Session diagnostics |
| activity-history | YES | Event list + filters |

Trash **screen** is not a NavigationDestination (Stage7 product actions only) — intentional.

## Library chrome vs Stage5 expectations

| Wireframe element | Status | Evidence |
|-------------------|--------|----------|
| Bottom/top primary nav tabs | YES | palettes / backgrounds / favorites / recents / menu |
| Search field + focus action | YES | action.search.open / query / clear |
| Sort control (9 choices) | YES | CatalogSortKey + RU labels |
| Filter panel favorites/recents | YES | filter panel + data-esds-filter-state |
| Modified-within date filter | YES | 1 / 7 / 30 days |
| Category chip strip | YES | esds-category-strip; 48px targets @ 81cccee |
| Grid / list layout toggle | YES | action.view.set-grid/list |
| Density large/comfortable/compact | YES | data-esds-density + card min-heights |
| Album/category cards with cover | YES | category-cover + album card |
| Selection mode + bulk actions | YES | selection-mode destination |
| Apply / favorite / preview CTAs | YES | item card actions |
| Activity history | YES | dedicated destination |
| Settings/help | YES | diagnostics copy |

## Gaps / PARTIAL (not false-closed)

| Item | Status | Residual |
|------|--------|----------|
| Custom absolute date-range filter | MISSING | only relative 1/7/30 |
| Dedicated trash IA screen | NOT APPLICABLE / Stage7 | listTrash via actions only |
| Full visual parity with owner mockups | NOT MEASURED | host OWNER-WAIVED |
| Chip horizontal scroll affordance | PARTIAL | overflow-x auto; no scroll buttons |
| Empty-state illustrations | PARTIAL | text empty states only |

## Verdict

Stage5 structural wireframe **mostly VERIFIED** in code for navigation IA, library chrome, sort/filter, density, selection, editors entry points. Remaining residuals are date-range custom filter, host visual QA, and Stage7 trash screen.

No merge/release/tag. Host QA OWNER-WAIVED.

## Addendum — 2026-12-08 (checkpoint e9d63d4)

Both PARTIAL residuals above are closed on `feature/android-gallery-ux`:

- **Chip horizontal scroll affordance → CLOSED.** `esds-category-strip-wrap` with dedicated back/forward buttons (48px minimum targets, RU `aria-label`s, 80%-page `scrollBy`, overflow-aware disabled state updated on scroll). Evidence: `tests/unit/gallery/chip-scroll-and-empty-state.test.ts` (4 tests), commit [`e9d63d4`](https://github.com/MyFajr/2esds/commit/e9d63d4).
- **Empty-state illustrations → CLOSED.** Structured-CSS swatch composition (`esds-empty-state` / `esds-empty-illustration`, `aria-hidden` decorative swatches, hint text) rendered for empty catalog pages instead of a bare text message. Same test file, same commit.

CI + Package SUCCESS at [`5a44d99`](https://github.com/MyFajr/2esds/commit/5a44d99) — [CI run](https://github.com/MyFajr/2esds/actions/runs/48155954295) · [Package run](https://github.com/MyFajr/2esds/actions/runs/48155971199). Full visual parity re-audit of the remaining wireframe flows still requires host evidence (OWNER-WAIVED).


## Cycle 04 source re-audit — 2026-12-09

The earlier `Custom absolute date-range filter | MISSING` row is superseded by
the current feature-branch implementation. The filter panel now exposes custom
From/To date inputs, validates calendar dates, converts the inclusive end date
to an end-of-day timestamp, persists both bounds in navigation state, and
passes them to the catalog query. The active range is represented by a
removable filter chip. Relative 1/7/30-day shortcuts remain available.

| Item | Current status | Evidence / limit |
|---|---|---|
| Custom absolute date range | CLOSED at source level | `main-view-renderer.ts` date input parsing and active-chip rendering; `navigation/types.ts` state; catalog query `modifiedFromMs/modifiedToMs` bounds |
| Chip horizontal scroll | CLOSED at source level | Dedicated back/forward controls, overflow-aware disabled state and scroll listener; existing unit coverage |
| Empty-state illustrations | CLOSED at source level | Structured CSS swatch illustration and hint text; existing unit coverage |
| Sort and filter chrome | IMPLEMENTED | Nine canonical sort keys, relative shortcuts, custom range and removable active chips |
| Full owner-wireframe visual parity | NOT MEASURED | No authorized Obsidian host screenshot/session |
| Android/Desktop focus, enlarged text and screen-reader behavior | NOT VERIFIED | Owner-waived host QA remains separate from automated tests |
| Large-library performance | NOT MEASURED | No device frame-time/heap benchmark |

The earlier report's "custom date range missing" is therefore no longer a
current code gap. The visual parity and runtime rows remain open; source-level
closure does not claim host acceptance.
