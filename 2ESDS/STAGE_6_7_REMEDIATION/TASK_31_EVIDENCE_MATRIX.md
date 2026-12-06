# Task 31 — Evidence Matrix

**Статус:** NOT STARTED — критерии ожидают исполнения.  
**Правило:** не менять статус без ссылки на конкретное доказательство.

| ID | Область | Критерий | Статус | Evidence |
|---|---|---|---|---|
| T31-01 | Baseline | Live branches, HEADs, ancestry, CI и product contracts проверены | NOT VERIFIED | |
| T31-02 | Query seam | Типизированный query path используется production-каталогом | NOT VERIFIED | |
| T31-03 | Categories | Категории не создают DOM всех карточек и загружаются по требованию | NOT VERIFIED | |
| T31-04 | Data | Запрашивается только необходимая выборка/страница; full export не урезан | NOT VERIFIED | |
| T31-05 | Pagination | Option A сохранён, pageSize=12, 10k fixture корректен | NOT VERIFIED | |
| T31-06 | Isolation | Palette и Background query/cache/actions изолированы | NOT VERIFIED | |
| T31-07 | Cache | CRUD/import/bulk/category changes корректно инвалидируют кеш | NOT VERIFIED | |
| T31-08 | Search | Debounce, immediate clear и latest-request-wins работают | NOT VERIFIED | |
| T31-09 | Lifecycle | Pending timers/requests/subscriptions очищаются | NOT VERIFIED | |
| T31-10 | Cleanup | computeLazyWindow удалён или доказано его production usage | NOT VERIFIED | |
| T31-11 | Stage 6 | Навигация, поиск, фильтры, импорт/экспорт и действия проходят регрессию | NOT VERIFIED | |
| T31-12 | Stage 7 | Activity History, capture, retention, bulk и fault injection проходят регрессию | NOT VERIFIED | |
| T31-13 | Safety | Запрещённые контракты/данные/ветки не затронуты | NOT VERIFIED | |
| T31-14 | Tests | Новые тесты покрывают production paths, race conditions и 10k catalog | NOT VERIFIED | |
| T31-15 | Quality gate | Полный штатный gate EXIT=0 на final code SHA | NOT VERIFIED | |
| T31-16 | CI | CI SUCCESS на exact final code SHA | NOT VERIFIED | |
| T31-17 | Docs | Execution Log, Matrix, Final Report и CURRENT_CONTEXT опубликованы и readback-проверены | NOT VERIFIED | |

## Не является DoD Task 31

Проверка на пользовательском устройстве/компьютере, Desktop/Android host QA и измерения скорости/heap/performance явно исключены из критериев Task 31.
