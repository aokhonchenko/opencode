# C4 Container Diagram

## Контейнеры

| Контейнер | Технология | Назначение | Изменяется |
|-----------|------------|------------|------------|
| REST Resource | JAX-RS (Jersey) | Приём HTTP запросов, валидация | Да (валидация documentNumber, обработка 204) |
| Service Layer | CDI Beans (FileRecordService, ConfluenceService) | Бизнес-логика создания и поиска записей | Да (новые методы, новая логика) |
| Database | ActiveObjects (H2) | Хранение FileRecord и Settings | Да (новые поля в сущностях) |
| Servlet Filters | Servlet API (AttachmentBlacklistFilter, ConfidenceServletListener) | Проверка доступа и модификация контента | Да (учёт новых полей) |
| Kaiten Integration | HTTP Client | Создание задач в Kaiten | Нет |
| Email Notification | JavaMail | Отправка уведомлений | Нет |

## Взаимодействия

| Откуда | Куда | Протокол | Описание | Изменяется |
|--------|------|----------|----------|------------|
| External System | REST Resource | POST /file-records | Создание записи блокировки | Нет |
| REST Resource | Service Layer | Method Call | Создание записи с documentNumber | Да (валидация, обработка null) |
| Service Layer | Confluence API | REST API | Поиск страницы по ID | Нет |
| Service Layer | Confluence API | REST API | Поиск вложения по ID | Нет |
| Service Layer | Database | JDBC/Hibernate | Создание/чтение FileRecord | Да (новые поля) |
| Service Layer | Database | JDBC/Hibernate | Чтение Settings | Да (новые поля) |
| Service Layer | Kaiten Integration | REST API | Создание задачи | Нет |
| Service Layer | Email Notification | SMTP | Отправка уведомления | Нет |
| User | AttachmentBlacklistFilter | GET /download/attachments/* | Скачивание вложения | Да (новая логика проверки) |
| AttachmentBlacklistFilter | Database | JDBC/Hibernate | Поиск по contentId/pageId | Да (новые запросы) |
| User | ConfidenceServletListener | GET /pages/* | Просмотр страницы | Да (новая логика баннеров) |
| ConfidenceServletListener | Database | JDBC/Hibernate | Поиск по pageId | Да (новые запросы) |
| ConfidenceServletListener | Database | JDBC/Hibernate | Чтение баннеров из Settings | Да (баннеры) |

## Диаграмма

```mermaid
C4Container
    title Content Blocking Plugin Containers

    Person(user, "User")

    System_Boundary(plugin_boundary, "Content Blocking Plugin") {

        Container(rest_resource, "REST Resource", "JAX-RS", "FileRecordResource.createFileRecord()")
        Container(service_layer, "Service Layer", "CDI Beans", "FileRecordService, ConfluenceService")
        ContainerDb(database, "Database", "ActiveObjects (H2)", "FileRecord, Settings")
        Container(attachment_filter, "Attachment Blocking Filter", "Servlet Filter", "AttachmentBlacklistFilter")
        Container(page_filter, "Page Content Filter", "Servlet Filter", "ConfidenceServletListener")
        Container(kaiten_client, "Kaiten Integration", "HTTP Client", "KaitenService")
        Container(email_client, "Email Notification", "JavaMail", "EmailNotificationService")

    }

    System_Ext(external_system, "External System", "Система управления документами")
    System_Ext(confluence_api, "Confluence API", "Content API для поиска контента")

    Rel(external_system, rest_resource, "POST /file-records (JSON)", "documentNumber, fileName, fileType")
    Rel(rest_resource, service_layer, "create(dto)")
    Rel(service_layer, confluence_api, "GET /content/{id}", "Поиск страницы")
    Rel(service_layer, confluence_api, "GET /content/{id}?expand=container", "Поиск вложения")
    Rel(service_layer, database, "CREATE/READ", "FileRecord, Settings")
    Rel(service_layer, kaiten_client, "POST /cards", "Создание задачи")
    Rel(service_layer, email_client, "SMTP", "Email уведомление")

    Rel(user, attachment_filter, "GET /download/attachments/*", "Скачивание вложения")
    Rel(attachment_filter, database, "READ FILE_RECORD", "Поиск по contentId/pageId")
    Rel(attachment_filter, user, "403 или пропускает", "Блокировка или разрешение")

    Rel(user, page_filter, "GET /pages/*", "Просмотр страницы")
    Rel(page_filter, database, "READ FILE_RECORD, SETTINGS", "Поиск блокировок и баннеров")
    Rel(page_filter, user, "200 с баннером или без", "Модифицированный HTML")
```

## Слой базы данных

### Таблица FILE_RECORDS
```sql
TABLE FILE_RECORDS
├─ ID (PK)
├─ RECORD_NUMBER (NOT NULL)
├─ RECORD_DATE_TIME (NOT NULL)
├─ DOMAIN (NOT NULL)
├─ FILE_NAME (NOT NULL)
├─ DOCUMENT_NUMBER (NOT NULL)
├─ FILE_TYPE
├─ FILE_SIZE
├─ BLOCKED
├─ CREATED_AT (NOT NULL)
├─ UPDATED_AT (NOT NULL)
├─ PAGE_ID (NEW, Default=-1)          ← NEW
├─ CONTENT_ID (NEW, Default=-1)       ← NEW
└─ IS_PAGE (NEW, Default=false)       ← NEW
```

### Таблица SETTINGS
```sql
TABLE SETTINGS
├─ ID (PK)
├─ EXEMPT_GROUP
├─ BANNER
├─ BLOCKED_ATTACHMENT_BANNER (NEW)    ← NEW
└─ BLOCKED_PAGE_BANNER (NEW)          ← NEW
```

## Важно

ActiveObjects автоматически создаст новые поля в БД при следующем запуске плагина (атрибуты @Default задают значения для существующих записей).
