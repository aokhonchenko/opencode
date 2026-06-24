# План тестирования: Этап 2 — Реализация логики определения контента

## Unit тесты

| # | Тестируемая функция/класс | Задачи | Сценарий |
|---|-------------------------|--------|----------|
| 1 | extractContentIdFromDocumentNumber() | #1 | "265.85.270225" → 270225 (корректный формат) |
| 2 | extractContentIdFromDocumentNumber() | #1 | "123" → null (меньше 3 частей) |
| 3 | extractContentIdFromDocumentNumber() | #1 | "abc.def.123abc" → NumberFormatException → null |
| 4 | isHtmlFormat() | #2 | "html" → true "htm" → true "xhtml" → true |
| 5 | isHtmlFormat() | #2 | "pdf" → false "doc" → false null → false |
| 6 | isHtmlFormat() | #2 | ".html" → true ".HTML" → true (нормализация) |
| 7 | determineContentResultForHtml() | #3 & #4 | Page found → ContentResult(pageId=123 contentId=123 isPage=true) |
| 8 | determineContentResultForHtml() | #3 & #4 | Page not found attachment found → ContentResult(pageId=100 contentId=123 isPage=false) |
| 9 | determineContentResultForHtml() | #3 & #4 | Nothing found → null |
| 10 | determineContentResultForNonHtml() | #5 & #4 | Attachment found → ContentResult(pageId=100 contentId=123 isPage=false) |
| 11 | determineContentResultForNonHtml() | #5 & #4 | Attachment not found page found → ContentResult(pageId=123 contentId=123 isPage=true) |
| 12 | determineContentResultForNonHtml() | #5 & #4 | Nothing found → null |
| 13 | create() — HTML format | #6 | Page found → запись создана с isPage=true |
| 14 | create() — HTML format | #6 | Nothing found → null (HTTP 204) |
| 15 | create() — Non-HTML format | #6 | Attachment found → запись создана с isPage=false |
| 16 | create() — Non-HTML format | #6 | Nothing found → log.warn + null |
| 17 | getByContentId() | #7 | Record found → возвращает массив с записью |
| 18 | getByContentId() | #7 | No records found → возвращает пустой массив |
| 19 | getByPageId() | #9 | Record found → возвращает массив с записью |
| 20 | getByPageId() | #9 | No records found → возвращает пустой массив |

## Integration тесты

| # | Сценарий | Задачи | Что проверяем |
|---|----------|--------|---------------|
| 1 | Создание записи в БД с новыми полями | #6 | Record содержит pageId contentId isPage |
| 2 | Поиск записей по contentId | #7 | Возвращает правильные записи |
| 3 | Поиск записей по pageId | #9 | Возвращает правильные записи |

## E2E тесты (если применимо)

| # | Сценарий | Задачи | Шаги |
|---|----------|--------|------|
| - | - | - | - |

## Покрытие

| Задачи | Covered | Uncovered |
|--------|---------|-----------|
| 1-9 (P0) | 9 | 0 |
| 10-12 (P0) | 3 | 0 |
| 13-16 (P0) | 4 | 0 |
| 17-19 (P1) | 3 | 0 |
| 20 (P1) | 1 | 0 |
| 11-12 (P2) | 2 | 0 |
| Всего | 22 | 0 |

## Стратегия запуска

- Unit тесты: mvn test -Dtest=FileRecordServiceTest
- Integration тесты: mvn test с ActiveObjects test runner
- Запуск перед следующими этапами: mvn test (all tests)
