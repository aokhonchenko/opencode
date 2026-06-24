# Задачи этапа: Расширение модели данных

## P0 — Критичные (блокеры этапа)

| # | Задача | Файлы | Результат |
|---|--------|-------|-----------|
| 1 | Добавить поля pageId, contentId, isPage в FileRecord entity с @Default | `src/main/java/.../model/FileRecord.java` | Entity расширена новыми полями с дефолтными значениями |
| 2 | Добавить поля blockedAttachmentBanner, blockedPageBanner в Settings entity | `src/main/java/.../model/Settings.java` | Entity расширена полями для баннеров |

## P1 — Основные

| # | Задача | Файлы | Результат |
|---|--------|-------|-----------|
| 3 | Добавить новые поля в FileRecordDTO (api response) | `src/main/java/.../model/dto/FileRecordDTO.java` | DTO включает новые поля для ответов API |
| 4 | Создать DBParam константы query для новых полей (опционально) | `src/main/java/.../service/FileRecordService.java` | Если используются для запросов к БД |

## P2 — Дополнительные

| # | Задача | Файлы | Результат |
|---|--------|-------|-----------|
|-|-|-|-|

## Общее количество задач

Total: 3 (P0: 2, P1: 1, P2: 0)
