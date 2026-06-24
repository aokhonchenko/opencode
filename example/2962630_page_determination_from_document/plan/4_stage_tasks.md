# Задачи этапа: Обновление фильтров

## P0 — Критичные (блокеры этапа)

| # | Задача | Файлы | Результат |
|---|--------|-------|-----------|
| 1 | Обновить AttachmentBlacklistFilter.doFilter() для учёта contentId/isPage при блокировке | `AttachmentBlacklistFilter.java` | Фильтр проверяет contentId/isPage для блокировки |
| 2 | Реализовать findBlockedRecordsForPage() для поиска заблокированных записей | `ConfidenceServletListener.java` | Метод возвращает тип блокировки (страница или вложения) |
| 3 | Реализовать replacePageContentWithBanner() — заменить контент на баннер | `ConfidenceServletListener.java` | Модификация HTML для заблокированной страницы |
| 4 | Реализовать prependBannerToContent() — добавить баннер сверху | `ConfidenceServletListener.java` | Модификация HTML для страницы с заблокированными вложениями |

## P1 — Основные

| # | Задача | Файлы | Результат |
|---|--------|-------|-----------|
| 5 | Реализовать методы извлечения pageId/attachmentId в AttachmentBlacklistFilter | `AttachmentBlacklistFilter.java` | Определение ID из URL запроса |
| 6 | Реализовать BlockedPagesInfo inner class | `ConfidenceServletListener.java` | Структура данных для результата поиска |
| 7 | Реализовать AttachmentInfo inner class | `ConfidenceServletListener.java` | Структура данных для информации о вложении |
| 8 | Настроить чтение баннеров из Settings через getSettings() | `ConfidenceServletListener.java` | Velocity-шаблоны баннеров |
| 9 | Реализовать renderBanner() для замены переменных в шаблоне | `ConfidenceServletListener.java` | Подстановка $fileName, $documentNumber |

## P2 — Дополнительные

| # | Задача | Файлы | Результат |
|---|--------|-------|-----------|
| 10 | Добавить CSS стили для баннеров (warning/error классы) | `ConfidenceServletListener.java` | Улучшенное визуальное оформление |
| 11 | Добавить логирование для фильтров (debug/warning) | Оба фильтра | Улучшенная наблюдаемость |

## Общее количество задач

Total: 11 (P0: 4, P1: 5, P2: 2)
