# План тестирования: Этап 3 — Обновление REST API

## Unit тесты

| # | Тестируемая функция/класс | Задачи | Сценарий |
|---|-------------------------|--------|----------|
| 1 | FileRecordResource.validate() | #1 | documentNumber=null/null string → HTTP 400 |
| 2 | FileRecordResource.createFileRecord() | #2 | Service returns null → HTTP 204 |
| 3 | FileRecordResource.createFileRecord() | #2 | Service returns record → HTTP 201 |
| 4 | convertToDTO() | #3-4 | DTO содержит новые поля (pageId contentId isPage) |

## Integration тесты

| # | Сценарий | Задачи | Что проверяем |
|---|----------|--------|---------------|
| 1 | POST /file-records (missing documentNumber) | #1 | Response: 400 Bad Request |
| 2 | POST /file-records (content not found) | #2 | Response: 204 No Content |
| 3 | POST /file-records (HTML page found) | #2 | Response: 201 Created with pageId=contentId isPage=true |
| 4 | POST /file-records (PDF attachment found) | #2 | Response: 201 Created with pageId=parent contentId=attId isPage=false |

## E2E тесты (если применимо)

| # | Сценарий | Задачи | Шаги |
|---|----------|--------|------|
| 1 | Complete flow via Postman | #2 | Create record (page) verify response |
| 2 | Complete flow via Postman | #2 | Create record (attachment) verify response |
| 3 | Error handling via Postman | #1 | Send missing documentNumber verify 400 |

## Покрытие

| Задачи | Covered | Uncovered |
|--------|---------|-----------|
| 1-2 (P0) | 2 | 0 |
| 3-5 (P1) | 3 | 0 |

## Стратегия запуска

- Unit тесты: mvn test -Dtest=FileRecordResourceTest
- Integration тесты: mvn test с rest test runner
- Manual E2E: Postman Collection из api_contract.md
- Запуск перед следующими этапами: mvn test (all tests)
