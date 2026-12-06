# 2ESDS — отдельный реестр findings итогового аудита Stage 1–7

**Статус:** TEMPLATE — аудит по этому заданию ещё не выполнен.  
**Задание:** [Stage 7 residual closure + Stage 1–7 final audit](../STAGE_7/24_STAGE_7_FINAL_RECURSIVE_CLOSURE_AND_STAGES_1_7_AUDIT.md).  
**Кодовый репозиторий:** https://github.com/MyFajr/2esds  
**Документация:** https://github.com/MyFajr/TZ

> Этот файл предназначен для конкретных проверяемых дефектов. Не заполнять его предположениями. Не считать наличие шаблона доказательством выполнения аудита.

## Правила ведения

- Один дефект — одна запись с уникальным ID: AUD-001, AUD-002 и далее.
- Вносить findings по всем Stage 1–7.
- Для каждого finding указать severity, stage/sub-stage, критерий, expected vs actual, воспроизводимые шаги, source path/symbol/Action ID, доказательство, влияние, предлагаемое исправление/блокер и статус.
- Stage 7 findings исправлять в рамках разрешённой Stage 7 работы и связывать с commit/test/CI.
- Stage 1–6 findings фиксировать, но код не менять в рамках текущего задания.
- Runtime/device/performance факты без прямого измерения отмечать NOT VERIFIED / NOT MEASURED.
- Исторические findings повторно проверить на текущем HEAD; не переносить старые статусы как актуальные.
- Не удалять закрытые записи: обновлять статус и добавлять evidence trail.

## Severity

- **P0** — потеря/повреждение данных, security breach, невозможность восстановления.
- **P1** — критический основной сценарий или нарушение обязательного архитектурного/продуктового контракта.
- **P2** — существенный функциональный дефект, некорректный результат или деградация пользовательского сценария.
- **P3** — minor defect, accessibility/documentation/usability issue без P0–P2 impact.

## Finding template

### AUD-XXX — краткое название

- **Stage / sub-stage:**
- **Severity:**
- **Status:** OPEN / FIXED-IN-STAGE-7 / BLOCKED / HOST-ONLY / NOT VERIFIED / ACCEPTED RISK (только с подтверждённым owner decision)
- **Requirement / specification reference:**
- **Expected behavior:**
- **Actual behavior:**
- **Reproduction steps:**
- **Source location:** file, symbol/function/type, Action ID, relevant commit
- **Evidence:** exact test, CI run, log, screenshot, readback; либо явно NOT AVAILABLE
- **Impact:**
- **Suggested fix / owner decision:**
- **Dependencies / blocker:**
- **Fix commit / regression test / exact CI:** (после исправления)

---

## Findings

_На момент создания — пусто. Это означает только, что аудит ещё не выполнен; это не означает отсутствие ошибок._

