# Task 31 — Execution Log

**Статус:** READY FOR EXECUTION  
**Code branch:** создаётся исполнителем после live baseline  
**Docs branch:** `work/task-31-stage-6-7-finalization`

## Checkpoint 000 — публикация спецификации

- ТЗ Task 31 опубликовано в docs branch.
- Docs branch создана от Task 30 docs branch `work/task-30-scroll-virtualization-decision`.
- Baseline Task 29 code branch при подготовке документа readback: `a8bd83bc7ac1611bda10aea52366156b9eb23c61`.
- Baseline Task 30 docs branch при подготовке документа readback: `1cc5659a52f2b8a54fea8717687fab0647026ebf`.
- Спецификация требует от исполнителя повторно проверить refs перед изменениями.
- Production code этим документальным commit не менялся.

## Checkpoint template для исполнителя

Для каждого batch добавляй запись:
- дата/время UTC;
- batch и фактически выполненные действия;
- изменённые файлы и причина;
- решения/допущения и основания;
- команды, реальные результаты и EXIT;
- code HEAD и docs HEAD;
- незакрытые пункты и следующий конкретный шаг.

## Обязательные checkpoints

- [ ] 000 — live baseline, ancestry, CI и contract map
- [ ] 001 — query seam / lazy category-data implementation
- [ ] 002 — debounce / latest-request-wins / cleanup
- [ ] 003 — dormant helper cleanup
- [ ] 004 — Stage 6/7 end-to-end regression
- [ ] 005 — full quality gate
- [ ] 006 — matching CI and exact SHA verification
- [ ] 007 — documentation readback and final report

Не отмечай checkpoint завершённым до получения доказательства.
