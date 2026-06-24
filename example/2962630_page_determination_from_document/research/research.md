# Исследование: Определение страницы по номеру документа из FileRecordDto

---

## Метаданные исследования

```yaml
research_key: "2962630_page_determination_from_document"
created_at: "2026-03-05"
```

---

## Обзор

Исследована текущая логика определения страницы при создании записи о блокировке файла. Обнаружена проблема:

**Текущая логика:**
- Поле `domain` (URL страницы) используется для извлечения `contentId` через `extractContentIdFromDomain()`
- Формат `domain` — URL Confluence (например: `viewpage.action?pageId=1933315` или `/pages/1933315/`)

**Проблема:**
- Поле `domain` имеет формат домена (например: `example.com`, `x5.ru`) и не подходит для определения страницы
- Номер документа (`documentNumber`) имеет формат `265.85.270225`
  - Последняя группа цифр (например, `270225`) — либо номер вложения, либо номер страницы

**Требуемое решение:**
1. Использовать `documentNumber` для определения `contentId` Confluence
2. Логика поиска контента:
   - **Для HTML форматов:**
     - Сначала проверить является ли ID страницей напрямую
     - Если страница найдена → создаём запись (всё данные есть, контент искать не надо)
     - Если страница не найдена → попытаться найти как вложение
     - Если ничего не найдено → пропустить создание записи (204 No Content)
   - **Для НЕ-HTML форматов:**
     - Сначала по номеру вложения → родительская страница
     - Если не найдено — проверить является ли ID страницей напрямую
     - Если ничего не найдено → запись не создавать, логировать warning, возвратить null (HTTP 204)
3. Сохранять результат поиска в сущность `FileRecord`:
    - **`pageId` (Long)** — ID страницы (для страницы = contentId, для вложения = родительская страница)
    - **`contentId` (Long)** — ID контента из Confluence (обязательно >= 0 для новых записей)
    - **`isPage` (boolean)** — флаг типа контента: `true`=страница, `false`=вложение
4. Логика блокировки:
    - Если заблокирована страница (isPage=true) → показывать баннер **вместо всего контента** страницы
    - Если заблокировано вложение (isPage=false):
        - Запрещать загрузку вложения по contentId → 403
        - На странице (pageId) добавлять баннер **сверху** о блокировке связанного вложения
5. Добавить два velocity-поля в Settings для баннеров:
    - Баннер для заблокированного вложения (сверху страницы)
    - Баннер для заблокированной страницы (вместо всего контента)

---

## Найденные файлы

| Файл | Описание | Релевантность |
|------|----------|---------------|
| `src/main/java/ru/x5/confluence/servlet/filter/model/dto/FileRecordDTO.java:42` | DTO с полями `documentNumber` и `domain` | Высокая |
| `src/main/java/ru/x5/confluence/servlet/filter/model/FileRecord.java:13` | Entity ActiveObjects — добавить поля `pageId`, `contentId`, `isPage` | Высокая |
| `src/main/java/ru/x5/confluence/servlet/filter/model/Settings.java` | Настройки плагина — добавить два velocity-поля для баннеров | Высокая |
| `src/main/java/ru/x5/confluence/servlet/filter/ConfidenceServletListener.java` | Фильтр для показа баннеров на страницах | Высокая |
| `src/main/java/ru/x5/confluence/servlet/filter/service/FileRecordService.java:145` | Метод `create()` — создание записи блокировки | Высокая |
| `src/main/java/ru/x5/confluence/servlet/filter/AttachmentBlacklistFilter.java` | Фильтр проверки блокировки — учесть `contentId` и `isPage` | Высокая |
| `src/main/java/ru/x5/confluence/servlet/filter/rest/FileRecordResource.java:57` | REST endpoint `createFileRecord()` — добавление валидации и обработки null | Высокая |
| `src/main/java/ru/x5/confluence/servlet/filter/service/ConfluenceService.java:28` | Метод `getParentPageFromAttachment()` — поиск страницы по ID вложения | Высокая |
| `src/main/java/ru/x5/confluence/servlet/filter/service/FileRecordService.java:105` | Метод `getSpaceKeyForContentId()` — проверка существования контента | Высокая |
| `src/main/java/ru/x5/confluence/servlet/filter/service/FileRecordService.java:74` | Метод `extractContentIdFromDomain()` — НЕ ИСПОЛЬЗУЕТСЯ (domain содержит домен, не URL) | Низкая |
| `src/main/java/ru/x5/confluence/servlet/filter/service/KaitenService.java:61` | Создание карточки Kaiten при блокировке | Средняя |

---

## Структура

### Текущий поток создания записи блокировки

```
POST /file-records (JSON с FileRecordDTO)
    ↓
FileRecordResource.createFileRecord(dto) [FileRecordResource.java:57-110]
    ↓ (валидация: documentNumber, fileName, domain обязателен)
FileRecordService.create(dto) [FileRecordService.java:145-256]
    ├─ 1. Проверка дубликатов по documentNumber
    ├─ 2. Создание записи через ao.create() с DBParam для @NotNull полей
    ├─ 3. Установка опциональных полей и сохранение
    ├─ 4. extractContentIdFromDomain(dto.getDomain()) [стр. 196] — ИЗВЛЕЧЕНИЕ CONTENT_ID ИЗ URL (НЕРАБОТАЕТ)
    ├─ 5. getSpaceKeyForContentId(contentId) [стр. 198] — ПРОВЕРКА СУЩЕСТВОВАНИЯ
    └─ 6. Создание задачи в Kaiten и email-уведомление
```

### Новый поток создания записи блокировки

```
POST /file-records (JSON с FileRecordDTO)
    ↓
FileRecordResource.createFileRecord(dto) [FileRecordResource.java:57-110]
    ↓ ВАЛИДАЦИЯ: documentNumber обязателен (400 если пустой)
FileRecordService.create(dto) [FileRecordService.java:145-256]
    ├─ 1. Проверка формата: HTML или НЕ-HTML (по fileType: html/htm/xhtml)
    ├─ 2. Извлечь confluenceId из documentNumber (последняя группа цифр)
    ├─ 3. Попытаться найти контент:
    │   ├─ [HTML формат]:
    │   │   ├─ Попытка 1: getSpaceKeyForContentId(confluenceId) → проверка как pageId
    │   │   │   └─ Если найдено → isPage=true, создаем запись (страница найдена, контент искать не надо)
    │   │   ├─ Попытка 2: getParentPageFromAttachment(confluenceId) → родительская страница
    │   │   │   └─ Если найдено → isPage=false, создаем запись
    │   │   └─ Если ничего не найдено → вернуть null (204 No Content)
    │   └─ [НЕ-HTML формат]:
    │       ├─ Попытка 1: getParentPageFromAttachment(confluenceId) → родительская страница
    │       │   └─ Если найдено → isPage=false, pageId=найденный ID, contentId=confluenceId (ID вложения)
    │       ├─ Попытка 2: getSpaceKeyForContentId(confluenceId) → проверка как pageId
    │       │   └─ Если найдено → isPage=true, pageId=confluenceId, contentId=confluenceId
    │       └─ Если ничего не найдено → log.warn, вернуть null (204 No Content)
    ├─ 4. Проверка дубликатов по documentNumber
    ├─ 5. Создание записи через ao.create() с полями: pageId, contentId (>=0), isPage
    ├─ 6. Создание задачи в Kaiten и email-уведомление
    └─ 7. Вернуть созданную запись
```

### Поток проверки блокировки вложения

```
Запрос на скачивание вложения /download/attachments/{pageId}/{filename}
    ↓
AttachmentBlacklistFilter.doFilter()
    ├─ 1. Извлечь pageId из URL
    ├─ 2. Найти attachmentId по pageId и filename (через Confluence API)
    ├─ 3. Поиск записей в FileRecord:
    │   ├─ По contentId + isPage=false (вложение заблокировано напрямую)
    │   └─ По pageId + isPage=true (страница заблокирована → блокируется и вложение на ней)
    ├─ 4. Если запись найдена и blocked=true → вернуть 403
    └─ 5. Иначе → разрешить доступ
```

### Поток показа баннеров на странице

```
Запрос на просмотр страницы /pages/viewpage.action?pageId={pageId}
    ↓
ConfidenceServletListener.doFilter()
    ├─ 1. Извлечь pageId из URL или HTML
    ├─ 2. Поиск заблокированных записей:
    │   ├─ По pageId + isPage=true + blocked=true → страница заблокирована
    │   └─ По pageId (как родительская для вложений) + isPage=false + blocked=true → вложение заблокировано
    ├─ 3. Если страница заблокирована:
    │   └─ Заменить весь контент страницы на баннер "Заблокированная страница"
    ├─ 4. Если на странице есть заблокированные вложения:
    │   └─ Добавить баннер "На странице заблокированы вложения" в начало контента
    ├─ 5. Иначе → вернуть исходный контент
    └─ 6. При наличии баннеров добавить CSS стили
```

### Ключевые методы

#### Метод `extractContentIdFromDomain()` — ТЕКУЩАЯ ЛОГИКА
**Файл:** `FileRecordService.java:74-97`

```java
private Long extractContentIdFromDomain(String domain) {
    // Работает с URL:
    // 1. viewpage.action?pageId=1933315
    // 2. /pages/1933315/
    
    Pattern pattern = Pattern.compile("pageId=(\\d+)");
    Matcher matcher = pattern.matcher(domain);
    if (matcher.find()) {
        return Long.parseLong(matcher.group(1));
    }

    pattern = Pattern.compile("/pages/(\\d+)/");
    matcher = pattern.matcher(domain);
    if (matcher.find()) {
        return Long.parseLong(matcher.group(1));
    }

    return null;
}
```

**Проблема:** `domain` = "x5" — не матч ни один паттерн, возвращает `null`

#### Метод `getParentPageFromAttachment()` — ПОИСК СТРАНИЦЫ ПО ВЛОЖЕНИЮ
**Файл:** `ConfluenceService.java:28`

```java
public Long getParentPageFromAttachment(long attachmentId) {
    Expansion[] expansions = new Expansion[]{
            new Expansion("container")
    };

    Content attachment = contentService.find(expansions)
            .withType(ContentType.ATTACHMENT)
            .withAnyStatus()
            .withId(ContentId.of(attachmentId))
            .fetchOrNull();

    if (attachment == null) {
        return null; // Вложение не существует
    }

    Content container = (Content) attachment.getContainer();
    if (container != null && container.getType() == ContentType.PAGE) {
        return container.getId().asLong(); // Возвращает ID страницы
    }

    return null;
}
```

#### Метод `getSpaceKeyForContentId()` — ПРОВЕРКА СУЩЕСТВОВАНИЯ КОНТЕНТА
**Файл:** `FileRecordService.java:105-136`

```java
private String getSpaceKeyForContentId(Long contentId) {
    // Если контент не найден — вернёт null
    // Если контент существует — вернёт spaceKey
    
    Expansion[] expansions = new Expansion[]{new Expansion("space")};
    
    Content content = contentService.find(expansions)
            .withId(ContentId.of(contentId))
            .fetchOrNull();
    
    if (content == null) {
        log.warn("Контент с contentId {} не найден", contentId);
        return null;
    }
    
    if (content.getSpace() != null) {
        return content.getSpace().getKey();
    }
    
    return null;
}
```

---

## Необходимые изменения

### 0. Расширение сущности FileRecord

**Файл:** `src/main/java/ru/x5/confluence/servlet/filter/model/FileRecord.java`

**Новые поля:**
```java
@Default("-1")
Long getPageId();
void setPageId(Long pageId);

@Default("-1")
Long getContentId();
void setContentId(Long contentId);

@Default("false")
boolean getIsPage();
void setIsPage(boolean isPage);
```

---

### 1. Добавление velocity-полей для баннеров в Settings

**Файл:** `src/main/java/ru/x5/confluence/servlet/filter/model/Settings.java`

**Новые поля:**
```java
@Key("blockedAttachmentBanner")
String getBlockedAttachmentBanner();
void setBlockedAttachmentBanner(String banner);

@Key("blockedPageBanner")
String getBlockedPageBanner();
void setBlockedPageBanner(String banner);
```

**Значения по умолчанию:**
- Баннер для заблокированного вложения (сверху страницы)
- Баннер для заблокированной страницы (вместо всего контента)

---

### 2. Добавление валидации documentNumber в контроллере

**Класс:** `FileRecordResource.java:57`

**Изменения:**
После текущей валидации добавить проверку на то, что `documentNumber` не пустой:

```java
// В методе createFileRecord()
if (dto.getDocumentNumber() == null || dto.getDocumentNumber().trim().isEmpty()) {
    log.warn("documentNumber обязателен");
    return Response.status(Response.Status.BAD_REQUEST)
            .entity(createErrorResponse("documentNumber обязателен"))
            .build();
}
```

---

### 3. Создание метода парсинга `documentNumber`

**Класс:** `FileRecordService.java`

**Задача:** Добавить метод для извлечения ID контента из `documentNumber` формата `265.85.270225`

**Алгоритм:**
```
documentNumber = "265.85.270225"
1. Разбить по точке: ["265", "85", "270225"]
2. Последний элемент = "270225"
3. Преобразовать в Long: 270225
4. Вернуть: 270225
```

**Метод:**
```java
private Long extractContentIdFromDocumentNumber(String documentNumber) {
    if (documentNumber == null || documentNumber.isEmpty()) {
        return null;
    }

    try {
        String[] parts = documentNumber.split("\\.");
        if (parts.length < 3) {
            log.warn("Некорректный формат documentNumber: {}", documentNumber);
            return null;
        }

        String lastPart = parts[parts.length - 1];
        return Long.parseLong(lastPart);
    } catch (NumberFormatException e) {
        log.warn("Не удалось извлечь contentId из documentNumber: {}", documentNumber, e);
        return null;
    }
}
```

---

### 4. Определение списка HTML-форматов (захардкоженный)

**Проблема:** Нужно определить, является ли файл HTML-форматом для принятия решения о стратегии поиска страницы.

**Решение:** Создать захардкоженный список HTML расширений

**Расположение:** `FileRecordService.java` — статическое поле или private-метод

```java
private static final Set<String> HTML_FORMATS = new HashSet<>(Arrays.asList(
    "html", "htm", "xhtml"
));

private boolean isHtmlFormat(FileRecordDTO dto) {
    String fileType = dto.getFileType();
    if (fileType == null || fileType.isEmpty()) {
        return false;
    }

    // fileType может быть ".html" или "html" — нормализуем
    String normalizedType = fileType.toLowerCase().replace(".", "");
    return HTML_FORMATS.contains(normalizedType);
}
```

---

### 6. Логика определения контента (для всех форматов)

**Метод:** Новый метод в `FileRecordService.java`

**Алгоритм:**
```
1. Извлечь contentId из documentNumber (последняя группа цифр)
2. Если contentId == null → ошибка, логировать warning, вернуть null
3. Попытаться найти вложение:
    a. getParentPageFromAttachment(contentId)
    b. Если найден → вернёт ContentResult(foundContentId, isPage=false)
4. Попытаться найти страницу:
    a. getSpaceKeyForContentId(contentId)
    b. Если найден → вернёт ContentResult(contentId, isPage=true)
5. Если ничего не найдено → вернуть null
```

**Вспомогательный класс ContentResult:**
```java
private static class ContentResult {
    final Long pageId;     // ID страницы (всегда)
    final Long contentId;  // ID контента в Confluence (pageId или attachmentId)
    final boolean isPage;  // true = страница, false = вложение

    ContentResult(Long pageId, Long contentId, boolean isPage) {
        this.pageId = pageId;
        this.contentId = contentId;
        this.isPage = isPage;
    }
}
```

**Метод для НЕ-HTML форматов:**
```java
private ContentResult determineContentResultForNonHtml(FileRecordDTO dto) {
    Long confluenceId = extractContentIdFromDocumentNumber(dto.getDocumentNumber());
    if (confluenceId == null) {
        log.warn("Не удалось извлечь contentId из documentNumber: {}", dto.getDocumentNumber());
        return null;
    }

    // Попытка 1: Сначала ищем по вложению → найдём родительскую страницу
    Long foundPageId = confluenceService.getParentPageFromAttachment(confluenceId);
    if (foundPageId != null) {
        log.debug("Страница найдена через вложение: attachmentId={}, pageId={}", confluenceId, foundPageId);
        // Вложение: pageId = родительская страница, contentId = ID вложения
        return new ContentResult(foundPageId, confluenceId, false);
    }

    // Попытка 2: Пробуем как pageId напрямую
    String spaceKey = getSpaceKeyForContentId(confluenceId);
    if (spaceKey != null) {
        log.debug("Страница найдена напрямую: pageId={}, spaceKey={}", confluenceId, spaceKey);
        // Страница: pageId = contentId = ID страницы
        return new ContentResult(confluenceId, confluenceId, true);
    }

    return null;
}
```

**Метод для HTML форматов:**
```java
private ContentResult determineContentResultForHtml(FileRecordDTO dto) {
    Long confluenceId = extractContentIdFromDocumentNumber(dto.getDocumentNumber());
    if (confluenceId == null) {
        log.warn("Не удалось извлечь contentId из documentNumber: {}", dto.getDocumentNumber());
        return null;
    }

    // Попытка 1: Сначала пробуем как pageId напрямую (HTML обычно это страницы)
    String spaceKey = getSpaceKeyForContentId(confluenceId);
    if (spaceKey != null) {
        log.debug("Страница найдена напрямую: pageId={}, spaceKey={}", confluenceId, spaceKey);
        // Страница: pageId = contentId = ID страницы
        return new ContentResult(confluenceId, confluenceId, true);
    }

    // Попытка 2: Пробуем как вложение
    Long foundPageId = confluenceService.getParentPageFromAttachment(confluenceId);
    if (foundPageId != null) {
        log.debug("Страница найдена через вложение: attachmentId={}, pageId={}", confluenceId, foundPageId);
        // Вложение: pageId = родительская страница, contentId = ID вложения
        return new ContentResult(foundPageId, confluenceId, false);
    }

    return null;
}
```

---

### 7. Логика проверки блокировки во фильтре

**Файл:** `src/main/java/ru/x5/confluence/servlet/filter/AttachmentBlacklistFilter.java`

**Метод:** `doFilter(ServletRequest request, ServletResponse response, FilterChain chain)`

**Алгоритм проверки блокировки:**
```java
// 1. Извлечь pageId из URL запроса (/download/attachments/{pageId}/{filename})
Long pageId = extractPageIdFromRequest(request);

// 2. Получить attachmentId через Confluence API (если требуется)
Long attachmentId = getAttachmentIdFromRequest(request);

// 3. Поиск заблокированных записей
boolean isBlocked = false;

// Проверка 1: Вложение заблокировано напрямую
if (attachmentId != null) {
    FileRecord[] attachmentRecords = fileRecordService.getByContentId(attachmentId);
    for (FileRecord record : attachmentRecords) {
        if (record.isBlocked() && !record.getIsPage()) {
            isBlocked = true;
            break;
        }
    }
}

// Проверка 2: Страница заблокирована → блокировать все вложения на ней
if (!isBlocked && pageId != null) {
    FileRecord[] pageRecords = fileRecordService.getByContentId(pageId);
    for (FileRecord record : pageRecords) {
        if (record.isBlocked() && record.getIsPage()) {
            isBlocked = true;
            break;
        }
    }
}

if (isBlocked) {
    log.warn("Доступ запрещен: pageId={}, attachmentId={}", pageId, attachmentId);
    response.sendError(HttpServletResponse.SC_FORBIDDEN, "Файл заблокирован");
    return;
}

chain.doFilter(request, response);
```

**Новые методы в FileRecordService:**
```java
public FileRecord[] getByContentId(Long contentId) {
    if (contentId == null) {
        return new FileRecord[0];
    }

    try {
        FileRecord[] records = ao.find(FileRecord.class,
                Query.select().where("CONTENT_ID = ?", contentId));
        log.debug("Найдено {} записей с contentId {}", records.length, contentId);
        return records;
    } catch (Exception e) {
        log.error("Ошибка при поиске записей по contentId {}: {}", contentId, e, e);
        return new FileRecord[0];
    }
}

public FileRecord[] getByPageId(Long pageId) {
    if (pageId == null) {
        return new FileRecord[0];
    }

    try {
        FileRecord[] records = ao.find(FileRecord.class,
                Query.select().where("PAGE_ID = ?", pageId));
        log.debug("Найдено {} записей с pageId {}", records.length, pageId);
        return records;
    } catch (Exception e) {
        log.error("Ошибка при поиске записей по pageId {}: {}", pageId, e, e);
        return new FileRecord[0];
    }
}
```

---

### 8. Изменение метода `create()` в `FileRecordService.java`

**Текущая логика (строки 145-256):**
```java
public FileRecord create(FileRecordDTO dto) throws Exception {
    // ...
    // 1. Проверка дубликатов
    // 2. Создание записи через ao.create() с DBParam для @NotNull полей
    // 3. Установка опциональных полей и сохранение
    // 4. extractContentIdFromDomain(dto.getDomain())
    // 5. getSpaceKeyForContentId(contentId)
    // ...
}
```

**Новая логика:**
```java
public FileRecord create(FileRecordDTO dto) throws Exception {
    // ...

    // Проверка формата файла
    boolean isHtml = isHtmlFormat(dto);

    // Определение контента по формату файла
    ContentResult contentResult;
    if (isHtml) {
        contentResult = determineContentResultForHtml(dto);
    } else {
        contentResult = determineContentResultForNonHtml(dto);
        if (contentResult == null) {
            log.warn("Контент не найден для документа {}, запись не создана", dto.getDocumentNumber());
        }
    }

    // Если контент не найден
    if (contentResult == null) {
        return null;
    }

    // Проверка на дубликаты
    FileRecord[] existingRecords = getByDocumentNumber(dto.getDocumentNumber());
    if (existingRecords != null && existingRecords.length > 0) {
        log.warn("Запись с documentNumber {} уже существует", dto.getDocumentNumber());
        return null;
    }

    // Создание записи в БД
    var recordNumberDB = new DBParam("RECORD_NUMBER", dto.getRecordNumber());
    var recordDateTimeDB = new DBParam("RECORD_DATE_TIME", dto.getRecordDateTime());
    var domainDB = new DBParam("DOMAIN", dto.getDomain());
    var fileNameDB = new DBParam("FILE_NAME", dto.getFileName());
    var documentNumberDB = new DBParam("DOCUMENT_NUMBER", dto.getDocumentNumber());
    var createdAtDB = new DBParam("CREATED_AT", System.currentTimeMillis());
    var updatedAtDB = new DBParam("UPDATED_AT", System.currentTimeMillis());

    FileRecord record = ao.create(FileRecord.class,
        recordNumberDB, recordDateTimeDB, domainDB, fileNameDB, documentNumberDB, createdAtDB, updatedAtDB
    );

    // Установка опциональных полей
    record.setFileType(dto.getFileType());
    record.setFileSize(dto.getFileSize());
    record.setBlocked(dto.getBlocked() != null ? dto.getBlocked() : true);

    // Установка новых полей
    record.setPageId(contentResult.pageId);
    record.setContentId(contentResult.contentId);
    record.setIsPage(contentResult.isPage);

    record.save();

    // Получение spaceKey через contentId
    String spaceKey = getSpaceKeyForContentId(contentResult.contentId);
    if (spaceKey != null) {
        kaitenService.createBlockingTask(dto, "", spaceKey);
    }

    // Отправка email-уведомления
    // ... (текущая логика)

    return record;
}
```

---

### 9. Логика показа баннеров на странице в ConfidenceServletListener

**Файл:** `src/main/java/ru/x5/confluence/servlet/filter/ConfidenceServletListener.java`

**Методы:**
- `doFilter()` — перехват HTML страницы
- `extractPageId()` — извлечение pageId из URL или HTML
- `findBlockedRecordsForPage()` — поиск заблокированных записей для страницы

**Алгоритм:**
```java
// В doFilter()
// 1. Извлечь pageId из текущего URL
Long pageId = extractPageIdFromRequest(request);

// 2. Найти заблокированные записи для этой страницы
BlockedPagesInfo info = findBlockedRecordsForPage(pageId);

// 3. Если страница заблокирована → заменить весь контент
if (info.isPageBlocked()) {
    String banner = getSettings().getBlockedPageBanner();
    String renderedBanner = renderBanner(banner, pageId, info.getDocumentNumber());

    // Заменить весь body страницы на баннер
    String modifiedContent = replacePageContentWithBanner(content, renderedBanner);

    response.getWriter().write(modifiedContent);
    return;
}

// 4. Если на странице есть заблокированные вложения → добавить баннер сверху
if (info.hasBlockedAttachments()) {
    String banner = getSettings().getBlockedAttachmentBanner();
    String renderedBanner = renderBannerForAttachments(banner, info.getBlockedAttachments());

    // Добавить баннер в начало body
    String modifiedContent = prependBannerToContent(content, renderedBanner);

    response.getWriter().write(modifiedContent);
    return;
}

// 5. Иначе → вернуть исходный контент
```

**Метод findBlockedRecordsForPage():**
```java
// Помощник для поиска заблокированных записей
BlockedPagesInfo findBlockedRecordsForPage(Long pageId) {
    if (pageId == null) {
        return new BlockedPagesInfo();
    }

    // 1. Проверка: страница заблокирована (isPage=true)
    FileRecord[] pageRecords = fileRecordService.getByPageId(pageId);
    for (FileRecord record : pageRecords) {
        if (record.isBlocked() && record.getIsPage()) {
            return new BlockedPagesInfo(true, record.getDocumentNumber());
        }
    }

    // 2. Проверка: на странице есть заблокированные вложения (isPage=false, pageId совпадает)
    List<AttachmentInfo> blockedAttachments = new ArrayList<>();
    FileRecord[] allPageRecords = fileRecordService.getByPageId(pageId);
    for (FileRecord record : allPageRecords) {
        if (record.isBlocked() && !record.getIsPage()) {
            blockedAttachments.add(new AttachmentInfo(
                record.getFileName(),
                record.getDocumentNumber()
            ));
        }
    }

    if (!blockedAttachments.isEmpty()) {
        return new BlockedPagesInfo(false, null, blockedAttachments);
    }

    return new BlockedPagesInfo();
}
```

**Новые вспомогательные классы:**
```java
// Результат поиска заблокированных записей
private static class BlockedPagesInfo {
    private boolean pageBlocked;
    private String documentNumber;
    private List<AttachmentInfo> blockedAttachments;

    // Конструкторы...
}

// Информация о заблокированном вложении
private static class AttachmentInfo {
    private String fileName;
    private String documentNumber;

    // Конструкторы...
}
```

**Класс:** `FileRecordResource.java:57`

**Изменения:**
После вызова `fileRecordService.create(dto)` добавить проверку на null:

```java
FileRecord record = fileRecordService.create(dto);

if (record == null) {
    // Запись не создана (HTML формат или страница не найдена)
    return Response.status(Response.Status.NO_CONTENT)
            .build();
}

return Response.status(Response.Status.CREATED)
        .entity(convertToDTO(record))
        .build();
```


---

## Зависимости

### Зависимость от существующего кода

1. **FileRecordService** — основной класс для создания records
   - Метод `create()` — точка входа для изменений
   - Метод `getSpaceKeyForContentId()` — проверка существования контента

2. **ConfluenceService** — получение родительской страницы по ID вложения
   - Метод `getParentPageFromAttachment()` — поиск страницы через вложение

3. **FileRecordDTO** — содержит поля:
   - `documentNumber` — новый источник для извлечения contentId
   - `fileType` — для определения формата файла
   - `domain` — больше не используется для НЕ-HTML

4. **ContentService** (Atlassian) — API для работы с контентом
   - Уже используется через `getSpaceKeyForContentId()`
   - Требуется для проверки существования pageId

### Неизменные зависимости

- **KaitenService** — создание карточек (использует найденный contentId)
- **EmailNotificationService** — отправка уведомлений
- **ActiveObjects** — создание записи в БД

---

## Открытые вопросы

### 1. Миграция БД для новых полей

**Вопрос:** Нужно ли создавать миграцию для добавления полей `contentId` и `isPage` в таблицу `FILE_RECORDS`?

**Варианты:**
- **A:** ActiveObjects автоматически создаст поля (NULLABLE поля не требуют миграции)
- **B:** Создать явную миграцию для обновления существующих записей

**Решение:** ActiveObjects создаст новые поля автоматически с дефолтными значениями (@Default="-1", @Default="false").

---

### 2. Значения по умолчанию для существующих записей

**Вопрос:** Какие значения должны быть у полей `contentId` и `isPage` для записей, созданных до изменений?

**Значения по умолчанию:**
- `contentId = -1` (через @Default("-1"))
- `isPage = false` (через @Default("false"))

**Решение:** Оставить значения по умолчанию. Новые записи всегда будут иметь актуальные значения (contentId >= 0).
Существующие записи с contentId=-1 и isPage=false будут проигнорированы при проверке блокировки.

---

### 3. Список HTML форматов

**Вопрос:** Какие форматы считать HTML?

**Решение:** Ограничиться только `html`, `htm`, `xhtml`

---

### 4. Парсинг documentNumber

**Вопрос:** Всегда ли последние цифры — ID контента?

**Формат:** `265.85.270225`

**Решение:** Да, последняя группа цифр — либо номер вложения, либо номер страницы. Логика `determineContentResult()` пробует оба варианта.

---

### 5. Тестирование логики

**Вопрос:** Нужно ли добавлять unit тесты для новой логики?

**Затронутые классы:**
- `FileRecordServiceTest.java` — проверить:
  - `testExtractContentIdFromDocumentNumber()`
  - `testIsHtmlFormat()`
  - `testDetermineContentResultForHtml_pageFound()`
  - `testDetermineContentResultForHtml_attachmentFallback()`
  - `testDetermineContentResultForHtml_notFound()`
  - `testDetermineContentResultForNonHtml_attachmentFound()`
  - `testDetermineContentResultForNonHtml_pageFallback()`
  - `testDetermineContentResultForNonHtml_notFound()`
  - `testCreateHtml_pageFound_createsRecord()`
  - `testCreateHtml_notFound_returnsNull()`
  - `testCreateNonHtml_createsRecordWithIsPageFlag()`
  - `testGetByContentId_returnsRecords()`
- `AttachmentBlacklistFilterTest.java` — проверить:
  - `testDoFilter_whenAttachmentBlocked_returns403()`
  - `testDoFilter_whenPageBlocked_returns403()`
  - `testDoFilter_whenNotBlocked_allowsAccess()`

**Решение:** Да, добавить unit тесты, используя Mockito для моков ContentService/ConfluenceService

---

## Сводная таблица изменений

| Место | Текущее поведение | Новое поведение | Тип изменения |
|-------|------------------|-----------------|---------------|
| `FileRecord.java:13` | Нет полей pageId, contentId, isPage | Добавить поля: `pageId` (Long, @Default="-1"), `contentId` (Long, @Default="-1"), `isPage` (boolean, @Default="false") | Добавить поля в entity |
| `Settings.java` | Нет полей для баннеров | Добавить поля: `blockedAttachmentBanner`, `blockedPageBanner` (velocity-шаблоны) | Добавить поля |
| `FileRecordService.java` | — | `getPageId()`, `setPageId()`, `getContentId()`, `setContentId()`, `getIsPage()`, `setIsPage()` | Добавить методы |
| `FileRecordService.java` | — | `getByContentId(Long contentId)`, `getByPageId(Long pageId)` | Новые методы |
| `FileRecordResource.createFileRecord()` | Валидация: documentNumber, fileName, domain | Добавить валидацию: documentNumber обязателен (400 если пустой) | Добавить проверку |
| `FileRecordResource.createFileRecord()` | Возврат CREATED при успехе | Добавить обработку null от service → 204 No Content | Добавить обработка |
| `FileRecordService.create()` [стр. 196] | `extractContentIdFromDomain(dto.getDomain())` | `determineContentResultForHtml()` или `determineContentResultForNonHtml()` | Изменение логики |
| `FileRecordService.create()` | — | При неудаче: HTML → null (204), НЕ-HTML → warning, null (204) | Добавить обработка |
| `FileRecordService.create()` | — | Установка полей: `setPageId()`, `setContentId()`, `setIsPage()` | Добавить логика |
| `FileRecordService.java` | — | `extractContentIdFromDocumentNumber()` | Новый метод |
| `FileRecordService.java` | — | `isHtmlFormat()` | Новый метод |
| `FileRecordService.java` | — | `determineContentResultForHtml()` — ищет страницу потом вложение | Новый метод |
| `FileRecordService.java` | — | `determineContentResultForNonHtml()` — ищет вложение потом страницу | Новый метод |
| `FileRecordService.java` | — | `ContentResult` (inner static class) | Новый класс |
| `FileRecordService.java` | — | `HTML_FORMATS` (static final Set: "html", "htm", "xhtml") | Новое поле |
| `AttachmentBlacklistFilter.java` | Проверка по documentNumber или др. полям | Проверка по `contentId` + `isPage` + `pageId` | Изменение логики |
| `ConfidenceServletListener.java` | Фильтрация HTML контента | Добавить логику показа баннеров для заблокированных страниц/вложений | Изменение логики |
| `ConfidenceServletListener.java` | — | `findBlockedRecordsForPage()`, `renderBanner()`, `replacePageContentWithBanner()` | Новые методы |
| `ConfidenceServletListener.java` | — | `BlockedPagesInfo`, `AttachmentInfo` (inner classes) | Новые классы |
| `FileRecordServiceTest.java` | — | Unit тесты для новых методов | Новые тесты |
| `ConfidenceServletListenerTest.java` | — | Unit тесты для показа баннеров | Новые тесты |

---

## Заключение

**Ключевые изменения:**
1. Расширение сущности `FileRecord`:
   - Добавлено поле `pageId` (Long, @Default="-1") — ID страницы (для вложения = родительская страница)
   - Добавлено поле `contentId` (Long, @Default="-1") — ID контента из Confluence (всегда >= 0 для новых записей)
   - Добавлено поле `isPage` (boolean, @Default="false") — флаг типа контента (true = страница, false = вложение)
2. Добавление velocity-полей в Settings для баннеров:
   - `blockedAttachmentBanner` — баннер для заблокированного вложения (сверху страницы)
   - `blockedPageBanner` — баннер для заблокированной страницы (вместо всего контента)
3. Валидация `documentNumber` в контроллере — обязательное поле (HTTP 400 если пустое)
4. Захардкоженный список HTML форматов: `"html"`, `"htm"`, `"xhtml"`
5. Логика определения контента:
   - **Для HTML:**
     - Сначала пробуем как pageId напрямую (страница → если найдена, всё готово)
     - Если не найдено → пробуем как вложение → родительская страница
   - **Для НЕ-HTML:**
     - Сначала пробуем как вложение → родительская страница
     - Если не найдено → пробуем как pageId напрямую (страница)
6. Сохранение результата поиска в БД: `setPageId()`, `setContentId()`, `setIsPage()`
7. Логика блокировки и показа баннеров:
   - **Страница заблокирована** (isPage=true):
     - Блокировка доступа к странице
     - Показывать баннер **вместо всего контента** страницы
   - **Вложение заблокировано** (isPage=false):
     - Блокировка загрузки вложения (403) по contentId
     - На странице (pageId) добавлять баннер **сверху** о блокировке связанного вложения
8. Новые методы поиска:
   - `getByContentId(Long contentId)` — поиск записей по ID контента
   - `getByPageId(Long pageId)` — поиск записей по ID страницы
9. Обновление ConfidenceServletListener для показа баннеров:
   - `findBlockedRecordsForPage()` — поиск заблокированных записей для страницы
   - `replacePageContentWithBanner()` — замена контента на баннер (заблокированная страница)
   - `prependBannerToContent()` — добавление баннера сверху (заблокированное вложение)
10. Обработка ошибок:
    - HTML формат без контента → log.debug, вернуть null → HTTP 204
    - НЕ-HTML формат без контента → log.warn, вернуть null → HTTP 204
11. Обработка null в контроллере → HTTP 204 No Content
12. Поле `domain` больше не используется для определения страницы (содержит домен вида `example.com`)

**Зависимости для реализации:**
- `ConfluenceService.getParentPageFromAttachment()` — существует
- `FileRecordService.getSpaceKeyForContentId()` — существует
- `FileRecordDTO.getDocumentNumber()` — существует
- `FileRecordDTO.getFileType()` — существует

**Риски:**
- Некорректный формат `documentNumber` в реальных данных → нужен fallback или валидация
- Список HTML форматов может измениться → задокументировать как захардкоженный список: `"html"`, `"htm"`, `"xhtml"`
- Миграция БД для новых полей `pageId`, `contentId` и `isPage` в таблице `FILE_RECORDS`

**Рекомендации:**
1. Добавить unit тесты для всех новых методов
2. Добавить интеграционный тест с реальным Confluence (если возможно)
3. Убедиться, что логирование происходит на уровне debug для успешных случаев и warning для ошибок
4. ActiveObjects автоматически создаст новые поля в БД (по умолчанию: pageId=-1, contentId=-1, isPage=false)
5. Обновить фильтр `AttachmentBlacklistFilter` для учёта `pageId`, `contentId` и `isPage` при проверке блокировки
6. Обновить `ConfidenceServletListener` для показа баннеров на основе полей `pageId` и `isPage`

---

## Ссылки на методы и файлы

- `FileRecord.java:13` — Entity ActiveObjects — добавить поля `pageId`, `contentId`, `isPage`
- `Settings.java` — Настройки плагина — добавить поля `blockedAttachmentBanner`, `blockedPageBanner`
- `FileRecordService.create()` — строка 145 — основной метод создания записи
- `FileRecordService.getByContentId()` — новый метод — поиск записей по contentId
- `FileRecordService.getByPageId()` — новый метод — поиск записей по pageId
- `FileRecordService.determineContentResultForHtml()` — новый метод — определение контента (сначала страницу)
- `FileRecordService.determineContentResultForNonHtml()` — новый метод — определение контента (сначала вложение)
- `FileRecordService.extractContentIdFromDocumentNumber()` — новый метод — парсинг documentNumber
- `FileRecordService.isHtmlFormat()` — новый метод — проверка формата файла
- `FileRecordService.ContentResult` — новый вложенный класс — результат поиска контента
- `FileRecordService.extractContentIdFromDomain()` — строка 74 — НЕ ИСПОЛЬЗУЕТСЯ
- `FileRecordService.getSpaceKeyForContentId()` — строка 105 — проверка существования контента
- `ConfluenceService.getParentPageFromAttachment()` — строка 28 — поиск страницы по вложению
- `AttachmentBlacklistFilter.doFilter()` — фильтр доступа к вложениям — учесть `pageId`, `contentId`, `isPage`
- `ConfidenceServletListener.findBlockedRecordsForPage()` — новый метод — поиск заблокированных записей для страницы
- `ConfidenceServletListener.replacePageContentWithBanner()` — новый метод — замена контента на баннер
- `ConfidenceServletListener.prependBannerToContent()` — новый метод — добавление баннера сверху
- `ConfidenceServletListener.BlockedPagesInfo` — новый вложенный класс — результат поиска блокировок
- `ConfidenceServletListener.AttachmentInfo` — новый вложенный класс — информация о вложении
- `FileRecordResource.createFileRecord()` — строка 57 — REST endpoint
- `FileRecordDTO.getDocumentNumber()` — строка 42 — номер документа
- `FileRecordDTO.getFileType()` — строка 22 — тип файла
