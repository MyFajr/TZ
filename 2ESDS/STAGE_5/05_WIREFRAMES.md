# 5.5 — Wireframes и UI-макеты

**Статус:** COMPLETED — описаны все 21 обязательный экран/состояние и созданы статические responsive макеты  
**Важно:** SVG являются статическими проектными артефактами с вымышленными демонстрационными объектами. Это не работающий UI и не runtime evidence.

## 1. 21 обязательный экран/состояние

| # | Screen | Primary layout | Required content | Important states |
|---:|---|---|---|---|
| 1 | Palette Library | card grid | title, search, overflow, category quick strip, preview cards | loading/empty/error/selected/applied |
| 2 | Background Library | card grid | true background preview, type label, category, modified date | loading/empty/error |
| 3 | Category Index | list/grid | explicit Palette/Background scope, count, pin/hide | empty, reordered, filtered |
| 4 | Category Screen | typed catalog | name, count, cards, sort/filter | empty, stale, error |
| 5 | Palette Details | full screen / detail pane | preview, roles, dates, status, apply/edit/favorite | applied, not applied, unavailable |
| 6 | Background Details | full screen / detail pane | layer preview, fallback, dates, apply/edit | applied, not applied |
| 7 | Favorites | typed union list | object type badge, favorite action, source return | empty, partial load |
| 8 | Recents | event list | opened/applied event, timestamp, type | no events |
| 9 | Search Results | current-scope results | query, clear, relevance, active filters | no results, error |
| 10 | Sort / Filter | sheet/popover | sort fields that exist, filters, reset/apply | dirty selection, no fields |
| 11 | Selection Mode | stable card grid/list | count, check indicator, exit | none/selected/all current query |
| 12 | Bulk Menu | contextual toolbar/sheet | compatible actions only, selected count | unavailable, processing |
| 13 | Palette Editor | 2/3 pane | fixed 30 role list/group, color control, preview | invalid, dirty, saving |
| 14 | Background Editor | 2/3 pane | baseColor, layers, supported effects, preview | unsupported provider, layer issue |
| 15 | Preview | full screen/pane | neutral sample note, prev/next, apply, close | no adjacent object, preview error |
| 16 | Category Create/Rename | dialog/full pane | name, type, duplicate name validation | invalid, conflict |
| 17 | Delete Confirmation | dialog/sheet | exact object/category, count, disposition options | cancel, commit, blocked |
| 18 | Import/Conflicts | Stage 7 future wizard | inspect tree, manifest status, dry-run, per-object strategies | invalid archive, partial result |
| 19 | Export | Stage 7 future wizard | scope/type, target file, progress, result | cancel, size limit, failure |
| 20 | Backup/Restore | Stage 7 future wizard | backup state, verification, restore plan, confirm | integrity error, recovery |
| 21 | Empty/Error | inline and screen-level | cause, recovery action, stale/empty distinction | empty, failed, unavailable, unknown |

## 1A. Атлас всех 21 экранов

Статический контактный лист: [screen-atlas.svg](wireframes/screen-atlas.svg). Он визуально показывает все 21 экран/состояние; детальные размеры и правила для ключевых layouts показаны в responsive SVG ниже.

## 2. Общие шаблоны

- App shell: navigation, title/toolbar, scrollable content, optional bottom action region.
- Library template: search/overflow, category quick strip, filters, sort/density and virtualized content.
- Details template: content header, visual preview, metadata, primary typed action, secondary actions.
- Editor template: header and dirty-state; field/layer rail; controls; preview pane; bottom save/discard.
- Operation wizard (Stage 7): inspect → plan → resolve → commit → report. This is specification only.
- Destructive confirmation: consequence statement, exact affected count, safe cancel button, no destructive default focus.
- Dialogs adapt as bottom sheet on compact, anchored dialog/popover medium, centered or side panel expanded. Don't simply shrink desktop dialog to phone.

## 3. Compact (Android) — 390 × 844 dp reference frame

Static file: [compact.svg](wireframes/compact.svg)

Layout:
- 16 dp screen gutter.
- App title + search + overflow.
- Scrollable quick category strip.
- Two cards only if each card maintains readable width; otherwise one column.
- Bottom nav five destinations.
- Important actions stay at least 48 dp touch hit area.
- On editor, keyboard and safe-area insets reduce available height; save bar must remain reachable.

## 4. Medium — 800 × 960 dp reference frame

Static file: [medium.svg](wireframes/medium.svg)

Layout:
- leading navigation rail;
- catalogue and selected details pane only if both maintain usable width;
- 2–3 columns based on card min width;
- sheets can become anchored overlays;
- category strip stays in library content area rather than spanning the full host workspace.

## 5. Expanded / Desktop — 1440 × 1000 dp reference frame

Static file: [expanded.svg](wireframes/expanded.svg)

Layout:
- persistent left navigation rail;
- center library pane with bounded width and responsive grid;
- right details pane for selected object;
- keyboard actions and context menus parallel to touch actions;
- don't stretch card preview or text to fill entire workspace.

## 6. Editor/Preview/Operation supplemental visual

Static file: [editor-preview.svg](wireframes/editor-preview.svg). It shows the two separate editor regions, preview as neutral sample, and the general confirmation/operation model. Import/Export/Backup shown there are future Stage 7 examples, not enabled UI.

## 7. Состояния и переходы

| Component | State | Expected representation |
|---|---|---|
| Card | default | outline + preview + title + date |
| Card | selected | strong outline + check; text label remains |
| Card | applied | separate «Применена» indicator |
| Card | loading | stable skeleton size, no layout jump |
| Card | unavailable | no active affordance; reason in details |
| Search | typing | progress subtle, old stale results not presented as current |
| Search | no results | query + clear + reset |
| Editor | dirty | explicit «Есть несохранённые изменения» |
| Editor | invalid | field-level issue and summary |
| Editor | saving | action locked against duplicate submit |
| Editor | unknown outcome | recovery/reconcile state, not generic failure |
| Bulk action | partial | aggregate counts + per-object result |
| Import | preflight | no write before explicit commit |
| Restore | commit | explicit critical progress + recoverable status |

## 8. Размещение основных действий

- Catalog: Create visible primary; Search and More in top bar.
- Card: open by card tap; quick Favorite if useful; less frequent actions in overflow.
- Details: Apply primary; Preview/Edit/Favorite secondary; duplicate/rename/move/export/delete overflow.
- Editor: Save primary; Preview secondary; discard/exit in safe menu; no hidden automatic save.
- Selection: count + exit in top bar; compatible bulk operations in action bar/sheet.
- Category delete: explicit item disposition in confirm flow.
- Stage 7: import/export/backup commands remain hidden or disabled with reason until implementation; mockups are future flow only.

## 9. Screen-by-screen layout contracts

S01/S02 Library: title identifies type; search current-scope; overflow sort/filter/view/select/manage category; category strip; cards with true type-specific preview.  
S03 Category Index: segmented type selection, list rows with count/order/pin/hide; actions do not cross types.  
S04 Category Screen: category header and typed items; empty state has create in current type.  
S05/S06 Details: one domain type at a time; status dates are separate and only shown where data exists.  
S07 Favorites: every row has visible type badge; apply action is typed.  
S08 Recents: event name/time labels differ for opened and applied.  
S09 Search: exact/title/category/tag ranking; stable tie-break; typed results.  
S10 Sort/Filter: only valid fields; active chips; reset semantics clear.  
S11/S12 Selection: selection doesn't alter grid geometry; selection query snapshot covers all matching records.  
S13 Palette Editor: fixed IDs and groups; no raw CSS, no role create/delete/reorder.  
S14 Background Editor: schema-supported fields only; no Palette controls.  
S15 Preview: neutral sandbox note, no user note mutation.  
S16 Category Editor: category type visible and immutable once creation flow begins.  
S17 Delete: shows affected objects and their intended disposition.  
S18 Import: archive preflight/manifest separate from payload; conflict resolution, partial outcomes.  
S19 Export: prepare and verify whole temporary package; no partial file exposed as success.  
S20 Backup/Restore: prepare/validate new generation and atomically switch; clear recovery language.  
S21 Empty/Error: distinguish genuine empty from load failure, stale and unsupported.

## 10. Visual acceptance checklist

- [ ] 21 required screens/states have an explicit design.
- [ ] Compact, Medium and Expanded rules exist; main library layouts illustrated at all three widths.
- [ ] Palette and Background preview types visually distinct.
- [ ] No table cell/row/column backgrounds.
- [ ] No Light/Dark variants.
- [ ] No 32 decorative Callouts.
- [ ] No ::: syntax.
- [ ] No Stage7 action appears active.
- [ ] Editor doesn't expose Semantic IDs or group definitions for editing.
- [ ] Focus doesn't rely on neon gradient alone.
- [ ] Labels, touch targets and text remain accessible.
- [ ] Static visuals do not imply runtime completion.
