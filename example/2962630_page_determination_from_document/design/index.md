# Дизайн: Определение страницы по номеру документа из FileRecordDto

---

## Метаданные

```yaml
research_key: "2962630_page_determination_from_document"
design_key: "2962630_page_determination_from_document"
created_at: "2026-03-05"
```

---

## Обзор

Дизайн-решение для задачи автоматического определения страницы или вложения по номеру документа при создании записи о блокировке файла.

**Ключевые изменения:**
1. Плагин теперь использует `documentNumber` для определения `contentId` Confluence вместо поля `domain`
2. Добавлена логика определения контента с разными стратегиями для HTML и НЕ-HTML форматов
3. Сущность `FileRecord` расширена полями `pageId`, `contentId` и `isPage`
4. Добавлены velocity-шаблоны баннеров в `Settings`
5. Обновлены фильтры для учёта новых полей при проверке доступа и показе баннеров

---

## Артефакты

| Артефакт | Файл | Описание |
|----------|------|----------|
| C4 Context | `c4_context.md` | Система в контексте окружения (внешние акторы и взаимодействия) |
| C4 Container | `c4_container.md` | Контейнеры плагина и их взаимодействия |
| DFD | `data_flow.md` | Потоки данных между компонентами |
| Sequence | `sequence.md` | Sequence diagram для создания записи и проверки доступа |
| ER Diagram | `er_diagram.md` | Изменения в схеме базы данных |
| API Contract | `api_contract.md` | Спецификация REST API endpoint |

---

## Необходимые изменения

### Изменения в коде

| Класс | Изменения |
|-------|-----------|
| `FileRecord.java` | Добавить поля: `pageId` (Long, @Default="-1"), `contentId` (Long, @Default="-1"), `isPage` (boolean, @Default="false") |
| `Settings.java` | Добавить поля: `blockedAttachmentBanner`, `blockedPageBanner` (velocity-шаблоны) |
| `FileRecordService.java` | Новые методы: `extractContentIdFromDocumentNumber()`, `isHtmlFormat()`, `determineContentResultForHtml()`, `determineContentResultForNonHtml()`, `getByContentId()`, `getByPageId()`, `ContentResult` (inner class) |
| `FileRecordResource.java` | Валидация `documentNumber`, обработка null от service → HTTP 204 |
| `AttachmentBlacklistFilter.java` | Обновить логику проверки для учёта `contentId` и `isPage` |
| `ConfidenceServletListener.java` | Добавить методы: `findBlockedRecordsForPage()`, `replacePageContentWithBanner()`, `prependBannerToContent()`, `BlockedPagesInfo`, `AttachmentInfo` (inner classes) |

### Изменения в базе данных

Активируются автоматически при запуске плагина:
- Добавление колонки `PAGE_ID` (BIGINT, DEFAULT -1)
- Добавление колонки `CONTENT_ID` (BIGINT, DEFAULT -1)
- Добавление колонки `IS_PAGE` (BOOLEAN, DEFAULT false)
- Добавление колонки `BLOCKED_ATTACHMENT_BANNER` (VARCHAR)
- Добавление колонки `BLOCKED_PAGE_BANNER` (VARCHAR)

### Рекомендуемые индексы

```sql
CREATE INDEX idx_content_id ON FILE_RECORDS(CONTENT_ID);
CREATE INDEX idx_page_id ON FILE_RECORDS(PAGE_ID);
CREATE INDEX idx_document_number ON FILE_RECORDS(DOCUMENT_NUMBER);
CREATE INDEX idx_blocked_is_page ON FILE_RECORDS(BLOCKED, IS_PAGE);
```

---

## Стратегии поиска контента

### HTML форматы (html, htm, xhtml)
1. Сначала проверяем как **pageId** → `getSpaceKeyForContentId()`
2. Если не найдено → проверяем как **вложение** → `getParentPageFromAttachment()`
3. Если ничего не найдено → вернуть null (HTTP 204)

### НЕ-HTML форматы (pdf, doc, etc.)
1. Сначала проверяем как **вложение** → `getParentPageFromAttachment()`
2. Если не найдено → проверяем как **pageId** → `getSpaceKeyForContentId()`
3. Если ничего не найдено → log.warn, вернуть null (HTTP 204)

---

## Логика блокировки

| Тип контента | isPage | pageId | contentId | Действие |
|--------------|--------|--------|-----------|----------|
| Страница | true | ID страницы | ID страницы | Баннер вместо всего контента страницы |
| Вложение | false | Родительская страница | ID вложения | 403 на скачивание, баннер на родительской странице |

---

## Тестирование

### Unit тесты (FileRecordServiceTest)
- `testExtractContentIdFromDocumentNumber()`
- `testIsHtmlFormat()`
- `testDetermineContentResultForHtml_pageFound()`
- `testDetermineContentResultForHtml_attachmentFallback()`
- `testDetermineContentResultForHtml_notFound()`
- `testDetermineContentResultForNonHtml_attachmentFound()`
- `testDetermineContentResultForNonHtml_pageFallback()`
- `testDetermineContentResultForNonHtml_notFound()`
- `testGetByContentId_returnsRecords()`
- `testGetByPageId_returnsRecords()`

### Unit тесты (AttachmentBlacklistFilterTest)
- `testDoFilter_whenAttachmentBlocked_returns403()`
- `testDoFilter_whenPageBlocked_returns403()`
- `testDoFilter_whenNotBlocked_allowsAccess()`

---

## Зависимости для реализации

Все требуемые методы уже существуют в кодовой базе:
- `ConfluenceService.getParentPageFromAttachment()` — существует
- `FileRecordService.getSpaceKeyForContentId()` — существует
- `FileRecordDTO.getDocumentNumber()` — существует
- `FileRecordDTO.getFileType()` — существует

---

## Риски

1. **Некорректный формат documentNumber** в реальных данных
   - Митигация: логирование warning при неуспешном парсинге, возврат null → 204

2. **Список HTML форматов** может измениться
   - Митигация: задокументировать как захардкоженный список: `"html"`, `"htm"`, `"xhtml"`

3. **Миграция базы данных**
   - Митигация: ActiveObjects автоматически создаст поля с дефолтными значениями

---

## Рекомендации

1. Использовать Mockito для моков `ContentService` и `ConfluenceService` в unit тестах
2. Убедиться, что логирование происходит на уровне debug для успешных случаев и warning для ошибок
3. При разработке фильтров учитывать оба сценария блокировки (страница и вложение)
