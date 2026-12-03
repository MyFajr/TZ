# 2ESDS — CURRENT_CONTEXT

**Версия формата:** 1.0  
**Обновлено:** 3 декабря 2026  
**Последняя проверка GitHub:** 3 декабря 2026  
**Назначение:** единственная краткая точка входа для нового чата по проекту 2ESDS.  
**Подробная спецификация автосохранения:** [ТЗ_АВТОСОХРАНЕНИЕ_КОНТЕКСТА_ИИ.md](./ТЗ_АВТОСОХРАНЕНИЕ_КОНТЕКСТА_ИИ.md)

> Этот файл — рабочая карта, а не замена первичных ТЗ и ADR. Факты ниже разделены по статусам. Старые сводки использовать как историю, а не как гарантию текущего состояния.

## 1. Краткое состояние

2ESDS — Obsidian-плагин English Study Design Studio. Stage 4 HEAD: `ebe4123ec8003caf8aea5d7c176b6c1a9c9bd8ec` (formatting-only поверх merge Stage 2 `ca156a79…`). CI #106/#107 SUCCESS (включая Format check). Автоматические quality gates зелёные; **80/80** unit tests PASS. Stage 4 **не принята**: Runtime QA (Reading View / Live Preview / Android) **NOT VERIFIED**. ADR-002 остаётся **PROPOSED**. PR #10 и #14 открыты; #14 — Draft.

## 2. Репозитории

- Код: https://github.com/MyFajr/2esds
- ТЗ/контекст: https://github.com/MyFajr/TZ

## 3. Ветки, PR, CI (VERIFIED)

| Поток | Ветка / PR | HEAD | PR | CI |
|---|---|---|---|---|
| Stage 2 | feature/phase-2-semantic-classes / #10 | b3692a2… | OPEN | #97 SUCCESS |
| Stage 4 | feature/phase-4-rendering-engine / #14 | **ebe4123…** | OPEN DRAFT | **#106/#107 SUCCESS** |

CI: https://github.com/MyFajr/2esds/actions/runs/47042065304

## 4. Stage 2 → Stage 4 sync

**DONE.** Merge `ca156a79…`. Backup: `backup/phase-4-before-stage-2-sync-2026-12-03`. ADR-002 PROPOSED, production parser не создавался.

## 5. Stage 2

30 IDs, 5 групп; matrix 32/12/39/352; UNDECIDED ≠ ALLOWED. PR #10 не слит.

## 6. Stage 4 readiness matrix

| Подсистема | Реализация | Автотесты | Runtime QA | Статус |
|---|---|---|---|---|
| Palette Validator | Да | Да (palette-validate) | n/a | **VERIFIED** |
| Background Validator | Да | Да (background-validate) | n/a | **VERIFIED** |
| Render Plan Builder | Да | Да (render-plan) | n/a | **VERIFIED** |
| Palette Engine | Да | Да (engines-and-session) | n/a | **VERIFIED** |
| Background Engine | Да | Да (gradients, opacity) | n/a | **VERIFIED** |
| Effect Runtime / budget | Да | Да | device perf | **VERIFIED** (logic) / NOT VERIFIED (device) |
| Style Session | Да | Да (create/replace) | n/a | **VERIFIED** |
| StylingController | Да | Да (activate/deactivate/fail) | Desktop activate | **VERIFIED** (unit) / NOT VERIFIED (Desktop) |
| Reading View adapter | Да (post-processor, no parser) | Частично (injector unit) | Desktop | **REPORTED** code / **NOT VERIFIED** runtime |
| Live Preview adapter | Scaffold: root apply + empty CM6 extensions | Минимально | — | **PARTIAL** / NOT VERIFIED runtime |
| Lifecycle / Cleanup | onload/onunload, clearAllEsdsRoots | Unit injector clear | Vault reload | **VERIFIED** unit / NOT VERIFIED vault |
| Scoped CSS / no table fills | Да | Да (contrast-structural) | visual | **VERIFIED** unit |
| Quality gate (check/CI) | — | format/typecheck/lint/test/build | — | **VERIFIED** |

### 6.1 Fixtures vs validators (VERIFIED 3 Dec 2026)

- `valid-palette-v2-stage2-ids.json` → validatePaletteV2 **ok**, 30 roles  
- `valid-palette-v2-minimal.json` → **ok**, 30 roles  
- `valid-background-multi-layer.json` → validateBackgroundV1 **ok**, 4 layers  
- `invalid-raw-css.json` → **rejected** (`BG_LAYER_FORBIDDEN_PAYLOAD`)  
- `createStyleSession(stage2 palette + multi-layer bg)` → **ok**; CSS length 4675; `.esds-root` scope; **no** global `h1{}`; table rule border-only, **no** td/th background  

### 6.2 API активации (факт кода)

```
app.plugins.plugins["2esds"].getStylingController().activate(paletteJson, backgroundJson): boolean
```

Нет UI; post-processor применяет session при следующем Reading View render. `deactivate()` + `clearAllEsdsRoots` на unload.

### 6.3 Ограничения

- ADR-002 PROPOSED → нет production parser, нет semantic CM6 decorations (`createLivePreviewExtensions` → `[]`).
- Нет Stage 5 UI/storage.
- 2 eslint warnings `prefer-instanceof` (не блокируют CI).

## 7. Runtime QA

**Статус: NOT STARTED** (ждёт владельца и Obsidian Desktop).

Подготовлена инструкция: установка `main.js`+`manifest.json`, activate через DevTools, критерии T1–T11 (load, activate, DOM marks, background, no leak, tables, deactivate, unload).

## 8. Жёсткие ограничения

30 IDs / 5 групп; не смешивать Palette/Background; без Light/Dark; без table cell fills; без 32 callouts; без `:::` как ESDS; без parser до ADR-002 ACCEPT; без merge PR без решения; без Stage 5–7.

## 9. Следующий шаг

1. **Владелец:** Desktop Reading View Runtime QA по инструкции (T1–T11) на сборке `ebe4123`.  
2. По результатам — решение по приёмке Stage 4 / ADR-002.  
3. Опционально: lint warnings отдельным согласованием.

**Правило для нового чата:** читать этот файл → сверить GitHub → не начинать проект заново.
