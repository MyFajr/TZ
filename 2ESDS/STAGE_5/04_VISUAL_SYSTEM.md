# 5.4 — Визуальная система

**Статус:** COMPLETED — visual rules and static token review  
**Статус числовых значений:** исходные tokens из канонической спецификации — proposed starting values; отклонения ниже являются рекомендациями, а не решением владельца.

## 1. Визуальная концепция и ограничения

UI shell 2ESDS: fixed AMOLED black, clean gallery-like library, rounded cards, selective neon gradient outline, short navigation, visible previews. Интерфейс не следует теме Obsidian/ОС. Здесь нет Light/Dark selector или переключаемых theme variants.

UI shell — отдельный набор --esds-ui-* tokens под plugin-owned UI root. Он не должен переопределять tokens Palette/Background для заметок (--esds-*) и не должен влиять на обычные заметки.

## 2. Иерархия токенов

1. **Foundation tokens:** base surfaces, text, spacing, radius, typography.
2. **Component tokens:** card surface/border, navigation state, chip, buttons, inputs, dialog.
3. **State tokens:** focus, selected, disabled, warning, error, success, loading.
4. **Feature tokens:** Palette card preview, Background preview, editor controls.
5. **Responsive tokens:** gutters, min card width, rail width, modal/sheet width.

Приоритет: semantic intent → component role → raw color. Не разбрасывать HEX по каждой компоненте. CSS variables namespaced and scoped, no global body, html, .workspace, .modal overrides.

## 3. Surface, text, border, accent, status tokens

Начальные значения из спецификации:

| Token | HEX | Use |
|---|---|---|
| ui-bg | #000000 | основной фон |
| ui-surface-1 | #09090D | карточки/панели |
| ui-surface-2 | #121218 | dialog/menu |
| ui-surface-3 | #1B1B23 | selected/pressed |
| ui-text | #F5F5F7 | основной текст |
| ui-text-secondary | #A7A7B0 | вспомогательный |
| ui-text-muted | #777782 | исходный muted |
| ui-outline | #303039 | декоративная граница |
| ui-outline-strong | #555563 | усиленная граница |

### 3.1. Расчёт контраста (WCAG relative luminance formula)

Контраст рассчитан математически для предложенных HEX относительно поверхностей. Это не измерение на устройстве и не оценка итоговых состояний после opacity/gradient.

| Text | #000000 | #09090D | #121218 | #1B1B23 | Вывод |
|---|---:|---:|---:|---:|---|
| #F5F5F7 | 19.29:1 | 18.26:1 | 17.14:1 | 15.71:1 | PASS text 4.5:1 |
| #A7A7B0 | 8.80:1 | 8.33:1 | 7.82:1 | 7.17:1 | PASS |
| #777782 | 4.75:1 | 4.49:1 | 4.22:1 | 3.87:1 | FAIL for normal text on 3 surfaces |

**Рекомендация:** использовать #8A8A94 как новый muted text candidate. Он расчётно проходит 4.5:1 на всех четырёх исходных поверхностях. #777782 оставить только для purely decorative or non-informational details, либо заменить в тексте.

Контурная пара:
- #303039 against surfaces: 1.61 / 1.52 / 1.43 / 1.31 — недостаточен как единственная граница интерактивного компонента.
- #555563: 2.87 / 2.71 / 2.55 / 2.33 — тоже недостаточен как единственный boundary.
- Candidate #7A7A86: 4.96 / 4.69 / 4.40 / 4.04 — проходит 3:1 для non-text UI boundary на этих поверхностях.

**Решение по focus:** видимый solid focus ring (например, #F5F5F7 или другой прошедший 3:1 цвет) отдельным периметром; neon gradient — вторичный брендовый акцент, а не единственный индикатор фокуса. Исходный gradient stop #8657FF на #1B1B23 имеет около 3.93:1, но другие градиентные участки дают иной локальный контраст; не считать весь градиент гарантированно доступным focus treatment.

## 4. AMOLED Neon Gradient Outline

Стопы исходного кандидата: #36D9F2 → #438DFF → #8657FF → #D94BD8 → #F05AAE.

Правила:
- градиент используется выборочно — активная категория, выделенная важная карточка, primary action accent;
- не делать каждую границу радужной;
- не использовать градиент для длинного текста;
- не размывать контур большим glow;
- focus/selected/error не должны отличаться только цветом;
- использовать checkmark/label/outline and focus ring separately;
- проверять local contrast across the entire gradient, not only endpoints.

## 5. Типографика, spacing, radii, elevation

Начальные проектные диапазоны, проверяемые на макетах:
- screen title: 22–26 px;
- card title: 15–17 px;
- body/secondary: 13–15 px;
- metadata: 12–13 px, not below readable min;
- screen gutter Compact: 16–20 px;
- card gap: 12–16 px;
- card radius: 20–26 px;
- list row radius: 12–16 px;
- input/button radius: 12–18 px / pill only for chips;
- visual control hit area: 48×48 dp Android target;
- focus indicator: 2 CSS px solid perimeter or equivalent visible area.

Не подключать custom font unless real need demonstrated. Text scales with host preferences and wraps/ellipsizes without hidden critical metadata.

## 6. Иконки и визуальная семантика

- Use one consistent Lucide/Obsidian icon set supported by Obsidian.
- Icon-only commands require accessible name; desktop tooltip supplements but does not replace accessible name.
- Never rely on emoji in command UI.
- Destructive commands visually distinct and spatially separated from Apply/Save.
- Stage7 actions hidden until implemented.
- Selected state = icon/shape + text/checkbox/ring; not color alone.

## 7. Cards and previews

**Palette card:** tiny educational sample note; show 4–6 distinct approved semantic roles and neutral preview canvas; no more than enough to distinguish palette. Palette's note-level background remains a separate Background concern; card preview must not invent a combined theme identity.

**Background card:** actual composited background layers/gradient sample from Background contract; do not use palette color as a surrogate.

Common metadata row: title, type scope, category, modified date, favorite marker and applied state. A date shown as Modified comes from update metadata only; unknown stays unknown.

## 8. Navigation and responsive layout

- Compact: bottom navigation 5 destinations.
- Medium: navigation rail, optionally details side panel if width allows.
- Expanded: rail/drawer + library and detail panes.
- Adapt to available width of Obsidian view, not OS/device name.
- Use fluid grid/minmax; card min-width drives column count. Never force 2 columns when card content becomes unreadable.
- Keep primary controls reachable when keyboard opens; dialogs/sheets reflow on short landscape height.
- Density is per library: Large / Medium / Compact / List.

## 9. Accessibility

- Body text contrast target at least 4.5:1; large text 3:1; non-text boundaries/focus changes at least 3:1.
- Touch target target at least 48 dp on Android.
- Keyboard users get visible focus, logical tab order, Enter/Space activation, Escape only where safe.
- Screen reader labels state object type and operation (e.g. «Палитра: Ocean Ink, избранное»).
- Field validation connects message to input; error icon + text, not color alone.
- Dynamic progress/state announcement should avoid repeated chatter; aggregate bulk results once.
- Reduced-motion preference: disable nonessential transition/glow animations; no flashing/pulsing status.
- Text zoom and narrow panes must not clip action labels or validation content.

## 10. Motion and feedback

- Use restrained 120–200ms transitions for navigation/selection if they aid orientation.
- Do not animate large lists item-by-item after sort/filter.
- Long operations use progress state with current stage and counters; one final report.
- Respect prefers-reduced-motion where available; transitions never carry essential meaning.

## 11. Performance and rendering constraints

- Only visible/near-visible card previews are mounted; virtual list/grid keeps selection model independent of rendered DOM.
- Search debounce is UX optimization, not correctness: stale responses are ignored via query revision/request token.
- Preview changes update only preview pane; avoid rebuilding unrelated library card tree.
- Avoid full DOM rebuild on a single favorite/change; use keyed view updates.
- Event handlers/subscriptions tied to Obsidian Component lifecycle and disposed on view close.
- Don't perform expensive full import/backup work in onload; future long work yields/progresses and can cancel safely.
- Do not select a UI framework until a minimal spike verifies bundle size, mobile runtime, accessibility, lifecycle integration and styling isolation.

## 12. Проверки и вопросы владельца

| Check | Result |
|---|---|
| HEX math | completed for base surfaces and initial text/borders |
| High contrast after translucency/composite gradients | NOT VERIFIED |
| Real Obsidian host theme interference | NOT VERIFIED |
| Android OLED and brightness/contrast perception | NOT VERIFIED |
| Text scaling, screen readers, keyboard, touch | NOT VERIFIED |
| Desktop narrow side pane and split window | NOT VERIFIED |
| Owner approval of token palette | PENDING |

### Внешняя техническая опора
- Android adaptive layout: use current app window size classes and pane width, not device labels. https://developer.android.com/develop/ui/views/layout/use-window-size-classes
- Responsive navigation patterns: bottom navigation on compact, rail/drawer on larger windows. https://developer.android.com/develop/ui/views/layout/build-responsive-navigation
- Adaptive guidance recommends pane layouts and avoiding stretched content. https://developer.android.com/develop/adaptive-apps/guides/adaptive-dos-and-donts
- WCAG 2.2 contrast minimum: https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html
- WCAG focus appearance: https://www.w3.org/WAI/WCAG22/Understanding/focus-appearance
- WCAG target size minimum: https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum
