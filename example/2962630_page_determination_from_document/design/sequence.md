# Sequence Diagram

## Участники

| Участник | Тип | Описание |
|----------|-----|----------|
| Client | Actor | Внешняя система, создающая блокировку |
| Resource | System | FileRecordResource (REST endpoint) |
| Service | System | FileRecordService (бизнес-логика) |
| ConfluenceService | System | ConfluenceService (поиск контента) |
| ConfluenceAPI | System | Confluence Content API |
| DB | Database | ActiveObjects (FILE_RECORDS, SETTINGS) |
| KaitenService | System | KaitenService (создание задач) |

## Основной сценарий: Создание записи блокировки (НЕ-HTML формат)

### Пошаговое описание

1. Клиент отправляет POST запрос с документом
2. Resource валидирует documentNumber
3. Resource вызывает Service.create(dto)
4. Service парсит documentNumber → извлекает confluenceId
5. Service определяет формат файла (НЕ-HTML)
6. Service вызывает ConfluenceService.getParentPageFromAttachment(confluenceId)
7. ConfluenceService запрашивает ConfluenceAPI
8. ConfluenceAPI возвращает вложение с родительской страницей
9. Service создаёт запись в DB с полями pageId, contentId, isPage
10. Service создаёт задачу в Kaiten
11. Resource возвращает 201 Created

### Диаграмма

```mermaid
sequenceDiagram
    actor Client
    participant Resource as FileRecordResource
    participant Service as FileRecordService
    participant ConfluenceService as ConfluenceService
    participant ConfluenceAPI as Confluence API
    participant DB as Database
    participant KaitenService as KaitenService

    Client->>Resource: POST /file-records<br/>{"documentNumber":"265.85.270225", "fileType":"pdf"}
    Resource->>Resource: validate(dto)
    Resource->>Service: create(dto)
    Service->>Service: isHtmlFormat(dto) → false
    Service->>Service: extractContentIdFromDocumentNumber("265.85.270225")
    Service->>Service: Определяет NOT HTML format
    Service->>ConfluenceService: getParentPageFromAttachment(270225)
    ConfluenceService->>ConfluenceAPI: GET /content/270225?expand=container
    ConfluenceAPI-->>ConfluenceService: Content {type:ATTACHMENT, container:{pageId:1933315}}
    ConfluenceService-->>Service: 1933315 (родительская страница)
    Service->>Service: ContentResult(pageId=1933315, contentId=270225, isPage=false)
    Service->>DB: ao.create(FileRecord.class,<br/>..., pageId=1933315, contentId=270225, isPage=false)
    DB-->>Service: record создан
    Service->>KaitenService: createBlockingTask(dto)
    KaitenService-->>Service: задача создана
    Service-->>Resource: record
    Resource-->>Client: 201 Created<br/>{"id":1, "pageId":1933315, "contentId":270225, "isPage":false}
```

## Альтернативный поток: HTML формат (страница найдена)

```mermaid
sequenceDiagram
    actor Client
    participant Resource as FileRecordResource
    participant Service as FileRecordService
    participant ConfluenceService as ConfluenceService
    participant ConfluenceAPI as Confluence API

    Client->>Resource: POST /file-records<br/>{"documentNumber":"265.85.1933315", "fileType":"html"}
    Resource->>Service: create(dto)
    Service->>Service: isHtmlFormat(dto) → true
    Service->>Service: extractContentIdFromDocumentNumber("265.85.1933315") → 1933315
    Service->>Service: Определяет HTML format
    Service->>ConfluenceService: getSpaceKeyForContentId(1933315)
    ConfluenceService->>ConfluenceAPI: GET /content/1933315?expand=space
    ConfluenceAPI-->>ConfluenceService: Content {type:PAGE, space:{key:"SP"}}
    ConfluenceService-->>Service: "SP" (страница найдена)
    Service->>Service: ContentResult(pageId=1933315, contentId=1933315, isPage=true)
    Service-->>Resource: record
    Resource-->>Client: 201 Created<br/>{"id":2, "pageId":1933315, "contentId":1933315, "isPage":true}
```

## Альтернативный поток: Контент не найден

```mermaid
sequenceDiagram
    actor Client
    participant Resource as FileRecordResource
    participant Service as FileRecordService
    participant ConfluenceService as ConfluenceService
    participant ConfluenceAPI as Confluence API

    Client->>Resource: POST /file-records<br/>{"documentNumber":"265.85.999999"}
    Resource->>Service: create(dto)
    Service->>Service: extractContentIdFromDocumentNumber("265.85.999999") → 999999

    alt HTML формат
        Service->>ConfluenceService: getSpaceKeyForContentId(999999)
        ConfluenceService->>ConfluenceAPI: GET /content/999999
        ConfluenceAPI-->>ConfluenceService: null
        ConfluenceService-->>Service: null
        Service->>Service: Попытка как вложение...
        Service->>ConfluenceService: getParentPageFromAttachment(999999)
        ConfluenceService->>ConfluenceAPI: GET /content/999999?expand=container
        ConfluenceAPI-->>ConfluenceService: null
    else НЕ-HTML формат
        Service->>ConfluenceService: getParentPageFromAttachment(999999)
        ConfluenceService-->>Service: null
        Service->>Service: Попытка как страница...
        Service->>ConfluenceService: getSpaceKeyForContentId(999999)
        ConfluenceService-->>Service: null
    end

    Service-->>Resource: null (контент не найден)
    Resource-->>Client: 204 No Content
```

## Альтернативный поток: Ошибка валидации

```mermaid
sequenceDiagram
    actor Client
    participant Resource as FileRecordResource

    Client->>Resource: POST /file-records<br/>{"documentNumber":null}
    Resource->>Resource: validate(dto)
    Resource-->>Client: 400 Bad Request<br/>{"error":"documentNumber обязателен"}
```

## Сценарий: Проверка доступа к вложению

```mermaid
sequenceDiagram
    actor User
    participant Filter as AttachmentBlacklistFilter
    participant DB as Database

    User->>Filter: GET /download/attachments/1933315/document.pdf
    Filter->>Filter: extractPageId(1933315)
    Filter->>Filter: extractAttachmentId(...) → 270225
    Filter->>DB: SELECT * FROM FILE_RECORDS WHERE CONTENT_ID = 270225 AND IS_PAGE = false
    alt Вложение заблокировано
        DB-->>Filter: FileRecord {blocked:true}
        Filter-->>User: 403 Forbidden
    else Вложение не заблокировано
        DB-->>Filter: null или blocked:false
        Filter->>DB: SELECT * FROM FILE_RECORDS WHERE PAGE_ID = 1933315 AND IS_PAGE = true
        alt Страница заблокирована
            DB-->>Filter: FileRecord {blocked:true}
            Filter-->>User: 403 Forbidden
        else Страница не заблокирована
            DB-->>Filter: null или blocked:false
            Filter->>Filter: chain.doFilter()
            Filter-->>User: 200 OK (файл)
        end
    end
```

## Сценарий: Просмотр страницы с заблокированными вложениями

```mermaid
sequenceDiagram
    actor User
    participant Filter as ConfidenceServletListener
    participant DB as Database

    User->>Filter: GET /pages/viewpage.action?pageId=1933315
    Filter->>Filter: extractPageId(1933315)
    Filter->>DB: SELECT * FROM FILE_RECORDS WHERE PAGE_ID = 1933315 AND IS_PAGE = true
    alt Страница заблокирована
        DB-->>Filter: FileRecord {blocked:true, isPage:true}
        Filter->>DB: SELECT * FROM SETTINGS
        DB-->>Filter: blockedPageBanner template
        Filter->>Filter: renderBanner(template)
        Filter-->>User: 200 OK (HTML с баннером вместо контента)
    else Страница не заблокирована
        DB-->>Filter: null или blocked:false
        Filter->>DB: SELECT * FROM FILE_RECORDS WHERE PAGE_ID = 1933315 AND IS_PAGE = false AND BLOCKED = true
        alt Есть заблокированные вложения
            DB-->>Filter: [FileRecord, FileRecord, ...]
            Filter->>DB: SELECT * FROM SETTINGS
            DB-->>Filter: blockedAttachmentBanner template
            Filter->>Filter: prependBannerToContent(content, template)
            Filter-->>User: 200 OK (HTML с баннером сверху)
        else Нет заблокированных вложений
            DB-->>Filter: []
            Filter->>Filter: chain.doFilter()
            Filter-->>User: 200 OK (оригинальный HTML)
        end
    end
```

## Важно

- Для HTML: сначала проверяем как pageId, затем как вложение
- Для НЕ-HTML: сначала проверяем как вложение, затем как pageId
- Если контент не найден → возвращаем null → HTTP 204
- Если страница заблокирована → баннер вместо всего контента
- Если вложение заблокировано → 403 на скачивание, баннер на родительской странице
