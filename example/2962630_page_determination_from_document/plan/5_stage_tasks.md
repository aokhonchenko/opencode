# Задачи этапа: Тестирование

## P0 — Критичные (блокеры этапа)

| # | Задача | Файлы | Результат |
|---|--------|-------|-----------|
| 1 | testExtractContentIdFromDocumentNumber() — парсинг корректных и некорректных значений | `FileRecordServiceTest.java` | Проверка извлечения ID из documentNumber |
| 2 | testIsHtmlFormat() — проверка определений форматов | `FileRecordServiceTest.java` | Проверка распознавания HTML форматов |
| 3 | testDetermineContentResultForHtml_pageFound() — найдена страница | `FileRecordServiceTest.java` | Мок ConfluenceService возвращает страницу |
| 4 | testDetermineContentResultForHtml_attachmentFallback() — найдено вложение | `FileRecordServiceTest.java` | Мок ConfluenceService возвращает вложение |
| 5 | testDetermineContentResultForHtml_notFound() — ничего не найдено | `FileRecordServiceTest.java` | Мок ConfluenceService возвращает null |
| 6 | testDetermineContentResultForNonHtml_attachmentFound() — найдено вложение | `FileRecordServiceTest.java` | Мок ConfluenceService возвращает вложение |
| 7 | testDetermineContentResultForNonHtml_pageFallback() — найдена страница | `FileRecordServiceTest.java` | Мок ConfluenceService возвращает страницу |
| 8 | testDetermineContentResultForNonHtml_notFound() — ничего не найдено | `FileRecordServiceTest.java` | Мок ConfluenceService возвращает null |
| 9 | testDoFilter_whenAttachmentBlocked_returns403() | `AttachmentBlacklistFilterTest.java` | Фильтр блокирует скачивание вложения |
| 10 | testDoFilter_whenPageBlocked_returns403() | `AttachmentBlacklistFilterTest.java` | Фильтр блокирует вложения на странице |

## P1 — Основные

| # | Задача | Файлы | Результат |
|---|--------|-------|-----------|
| 11 | testCreateHtml_pageFound_createsRecord() — создание записи для страницы | `FileRecordServiceTest.java` | Service создает запись с правильными полями |
| 12 | testCreateNonHtml_createsRecordWithIsPageFlag() — создание записи для вложения | `FileRecordServiceTest.java` | Service создает запись с isPage=false |
| 13 | testGetByContentId_returnsRecords() — поиск по contentId | `FileRecordServiceTest.java` | Service возвращает записи по contentId |
| 14 | testGetByPageId_returnsRecords() — поиск по pageId | `FileRecordServiceTest.java` | Service возвращает записи по pageId |
| 15 | testDoFilter_whenNotBlocked_allowsAccess() | `AttachmentBlacklistFilterTest.java` | Фильтр разрешает скачивание |
| 16 | testValidateDocumentNumber_required() — валидация documentNumber | `FileRecordResourceTest.java` | Контроллер возвращает 400 если documentNumber пустой |
| 17 | testCreateRecord_serviceReturnsNull_returns204() — обработка null | `FileRecordResourceTest.java` | Контроллер возвращает 204 когда контент не найден |

## P2 — Дополнительные

| # | Задача | Файлы | Результат |
|---|--------|-------|-----------|
| 18 | Протестировать логику показа баннеров (ConfidenceServletListener) | `ConfidenceServletListenerTest.java` | Unit тесты для показа баннеров |
| 19 | Ручное тестирование через Postman (API endpoint) | Postman | Проверка HTTP 201/204/400 |
| 20 | Ручное тестирование в running Confluence instance | Live test | Проверка блокировки и баннеров в браузере |

## Общее количество задач

Total: 20 (P0: 10, P1: 7, P2: 3)
