# План тестирования: Этап 5 — Тестирование (общий)

## Unit тесты

(Подробно описаны в планах тестирования этапов 1-4)

### FileRecordServiceTest (этапи 2)
- testExtractContentIdFromDocumentNumber_correctFormat()
- testExtractContentIdFromDocumentNumber_incorrectFormat()
- testIsHtmlFormat()
- testDetermineContentResultForHtml_pageFound()
- testDetermineContentResultForHtml_attachmentFallback()
- testDetermineContentResultForHtml_notFound()
- testDetermineContentResultForNonHtml_attachmentFound()
- testDetermineContentResultForNonHtml_pageFallback()
- testDetermineContentResultForNonHtml_notFound()
- testCreateHtml_pageFound_createsRecord()
- testCreateHtml_notFound_returnsNull()
- testCreateNonHtml_createsRecordWithIsPageFlag()
- testGetByContentId_returnsRecords()
- testGetByPageId_returnsRecords()

### AttachmentBlacklistFilterTest (этап 4)
- testDoFilter_whenAttachmentBlocked_returns403()
- testDoFilter_whenPageBlocked_returns403()
- testDoFilter_whenNotBlocked_allowsAccess()

### FileRecordResourceTest (этап 3)
- testValidateDocumentNumber_required()
- testCreateRecord_serviceReturnsNull_returns204()
- testCreateRecord_createsRecordWithNewFields()

### ConfidenceServletListenerTest (этап 4)
- testFindBlockedRecordsForPage_pageBlocked()
- testFindBlockedRecordsForPage_hasBlockedAttachments()
- testFindBlockedRecordsForPage_noBlockings()
- testRenderBanner_substitutesVariables()
- testReplacePageContentWithBanner()
- testPrependBannerToContent()

## Integration тесты

| # | Сценарий | Задачи | Что проверяем |
|---|----------|--------|---------------|
| 1 | End-to-end: create record (page) + view | Этапи 2-4 | Page blocked banner shown |
| 2 | End-to-end: create record (attachment) + download | Этапи 2-4 | Attachment blocked 403 |
| 3 | End-to-end: invalid documentNumber | Этапы 2-3 | HTTP 400 |
| 4 | End-to-end: content not found | Этапы 2-3 | HTTP 204 |

## E2E тесты (если применимо)

| # | Сценарий | Задачи | Шаги |
|---|----------|--------|------|
| 1 | Complete user flow (HTML page) | Все | Create record → view page → verify banner |
| 2 | Complete user flow (PDF attachment) | Все | Create record → download → verify 403 |
| 3 | Postman API collection | Этап 3 | Test all scenarios from api_contract.md |

## Покрытие

| Задачи | Covered | Uncovered |
|--------|---------|-----------|
| Этап 1 (3 tasks) | 3 | 0 |
| Этап 2 (12 tasks) | 12 | 0 |
| Этап 3 (5 tasks) | 5 | 0 |
| Этап 4 (11 tasks) | 11 | 0 |
| Всего | 31 | 0 |

## Стратегия запуска

- Unit тесты: mvn test
- Integration тесты: mvn test с соответствующими test runners
- Manual E2E:
  - atlas-run (http://localhost:1990/confluence)
  - Postman Collection
- Coverage проверка: mvn test jacoco:report (если настроен)
- Финальная проверка: mvn package -s settings.xml
