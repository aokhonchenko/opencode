# Задачи этапа: Реализация логики определения контента

## P0 — Критичные (блокеры этапа)

| # | Задача | Файлы | Результат |
|---|--------|-------|-----------|
| 1 | Реализовать extractContentIdFromDocumentNumber() для парсинга формата "265.85.270225" | `FileRecordService.java` | Метод возвращает Long из последней группы цифр |
| 2 | Реализовать isHtmlFormat() для проверки расширений (html, htm, xhtml) | `FileRecordService.java` | Метод возвращает boolean |
| 3 | Реализовать ContentResult inner class с полями pageId, contentId, isPage | `FileRecordService.java` | Вспомогательный класс для результата поиска |
| 4 | Реализовать determineContentResultForHtml() — сначала pageId, затем вложение | `FileRecordService.java` | Метод возвращает ContentResult или null |
| 5 | Реализовать determineContentResultForNonHtml() — сначала вложение, затем pageId | `FileRecordService.java` | Метод возвращает ContentResult или null |
| 6 | Обновить метод create() в FileRecordService для использования новой логики | `FileRecordService.java` | Метод сохраняет новые поля и возвращает null если контент не найден |
| 7 | Реализовать getByContentId(Long contentId) для поиска по contentId | `FileRecordService.java` | Метод возвращает массив FileRecord |

## P1 — Основные

| # | Задача | Файлы | Результат |
|---|--------|-------|-----------|
| 8 | Реализовать HTML_FORMATS константу (static final Set&lt;String&gt;) | `FileRecordService.java` | Захардкоженный список html, htm, xhtml |
| 9 | Реализовать getByPageId(Long pageId) для поиска по pageId | `FileRecordService.java` | Метод возвращает массив FileRecord |
| 10 | Обновить логику работы с KaitenService для использования contentId | `FileRecordService.java` | KaitenService получает корректный contentId |

## P2 — Дополнительные

| # | Задача | Файлы | Результат |
|---|--------|-------|-----------|
| 11 | Добавить логирование (debug для успешных, warning для ошибок) | `FileRecordService.java` | Улучшенная наблюдаемость |
| 12 | Добавить inline комментарии для сложной логики | `FileRecordService.java` | Улучшенная читаемость |

## Общее количество задач

Total: 12 (P0: 7, P1: 3, P2: 2)
