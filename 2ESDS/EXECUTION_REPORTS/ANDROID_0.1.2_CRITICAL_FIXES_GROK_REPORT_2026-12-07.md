# 2ESDS — Отчёт об исполнении ANDROID 0.1.2 Critical Fixes

**Дата:** 2026-12-07  
**Исполнитель:** Grok  
**Исходная ветка доставки:** `delivery/android-installable` @ `ea67253`  
**Рабочая ветка:** `fix/android-0.1.2-critical`  
**Итоговый HEAD:** `765fd34a6c5fcc3387250a424d2b0e2c7f161b6a`  
**Предыдущий коммит цикла:** `cbdff5e20aa91501c8ae745e388ae630620b6c9b`

## Ссылки

- Ветка: https://github.com/MyFajr/2esds/tree/fix/android-0.1.2-critical
- Коммит (ZIP/Back/Ribbon/neon): https://github.com/MyFajr/2esds/commit/cbdff5e20aa91501c8ae745e388ae630620b6c9b
- Коммит (Callout v1.2): https://github.com/MyFajr/2esds/commit/765fd34a6c5fcc3387250a424d2b0e2c7f161b6a
- Установочный ZIP (raw): https://github.com/MyFajr/2esds/raw/fix/android-0.1.2-critical/dist/2ESDS-Android-install-0.1.2.zip
- Создание PR: https://github.com/MyFajr/2esds/compare/delivery/android-installable...fix/android-0.1.2-critical

> API-токен не имел права `pull_requests:write`; PR не создан автоматически. Открыть по ссылке compare выше.

## Доказанные причины и исправления

| № | Симптом | Причина | Исправление | Статус |
|---|---|---|---|---|
| 2.1 | SIZE_MISMATCH на Background | `parseLibraryPackage` сверял size/token с пересериализованным JSON; ZIP уже проверил байты. Также silent rebuild при recordErrors. | Hard-fail на ошибки payload/recents; canonicalize manifest после ZIP-проверок | **PASS — automatic** |
| 2.2 | Back → «No return destination» | `goBack()` = false при пустом returnDestination; library open без retainReturn | История + fallback на library-home | **PASS — automatic** |
| 2.3 | Объекты не видны | Следствие отклонения ZIP (2.1) | Закрывается фиксом 2.1 | **PASS — automatic** (decode/prepare/round-trip) |
| 2.4 | Нет Ribbon | Только command API | `addRibbonIcon("palette", …)` | **PASS — code review + typecheck** (runtime Android NOT VERIFIED) |
| 2.5 | UI не neon | AMOLED-серый shell | Neon tokens + glow/gradient rules | **PASS — automatic** (token tests); визуальная QA Android **NOT VERIFIED** |
| Callout | 12 семейств не оформлены | Отсутствовал scoped CSS | `callout-styles.ts`, failure→danger, fixed RGB | **PASS — automatic** |
| Semantic | 30 ID | Уже в коде (`semanticClassIds`) | Подтверждено тестом | **PASS — automatic** |

## Автотесты

- `npm test`: **560 passed**
- `npm run typecheck`: **clean**
- `npm run build` + `validate-package`: **OK**
- 11 ZIP matrix (§4): **PASS**
- Back routes: **PASS**
- Callout matrix (12 + aliases + scope): **PASS**
- 30 semantic IDs: **PASS**

## Android runtime acceptance (§13)

**BLOCKED** — в среде исполнения нет Obsidian Android / эмулятора.

### Чеклист владельцу

1. Установить ZIP из ветки в тестовый vault.
2. Запуск: боковое меню, Command Palette «Open library shell», Ribbon (если виден).
3. Back по маршрутам: Library Home ↔ Palette/Background Library, Activity History.
4. Импорт ZIP: только Palette; только Background; Palette+Background.
5. Объекты видны, выбираются, применяются; после перезапуска сохраняются.
6. Экспорт → импорт round-trip.
7. Повреждённый ZIP отклоняется.
8. Смена темы Obsidian не меняет выбранную палитру.
9. Скриншоты neon-экранов.

## Изменённые файлы (сводка)

- `src/features/persistence/zip-container.ts`
- `src/features/navigation/navigation-controller.ts`
- `src/app/lifecycle/plugin.ts`
- `src/features/shared-ui/tokens.ts`, `stylesheet.ts`, `styles.css`
- `src/core/visualization/callout-styles.ts`, `stylesheet.ts`
- `tests/unit/persistence/zip-mandatory-matrix.test.ts`
- `tests/unit/visualization/callout-styles.test.ts`
- `tests/unit/navigation-controller.test.ts`, `aud007-view-renderer.test.ts`, `shared-ui-tokens.test.ts`
- `dist/2ESDS-Android-install-0.1.2.zip` и содержимое `dist/2esds/`

## Оставшиеся задачи

1. Физическая Android-проверка (§13) — **BLOCKED / владелец**.
2. Открытие PR (нужен scope `pull_requests` или ручное создание) — **частично BLOCKED**.
3. Углублённый neon по всем экранам сверх shell (карточки, empty states) — можно продолжать итеративно.
4. Palette-driven Callout colors из данных палитры (сейчас fixed defaults) — следующий инкремент.

## Следующий шаг

Владелец: установить ZIP и пройти чеклист §13; открыть PR по compare-ссылке при согласии с diff.
