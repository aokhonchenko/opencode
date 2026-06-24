# Data Flow Diagram

## Элементы DFD

### Процессы

| ID | Процесс | Описание |
|----|---------|----------|
| P1 | REST Resource.validate | Валидация входящих данных |
| P2 | FileRecordService.create | Создание записи блокировки |
| P3 | Extract Content Id | Извлечение ID из documentNumber |
| P4 | Determine Content Strategy | Выбор стратегии поиска (HTML/НЕ-HTML) |
| P5 | Search Page | Поиск страницы в Confluence по ID |
| P6 | Search Attachment | Поиск вложения в Confluence по ID |
| P7 | Save Record | Сохранение записи в БД |
| P8 | Create Kaiten Task | Создание задачи в Kaiten |
| P9 | Send Email | Отправка email-уведомления |
| P10 | AttachmentFilter.check | Проверка доступа к вложению |
| P11 | PageFilter.check | Проверка доступа к странице |

### Хранилища данных

| ID | Хранилище | Тип |
|----|-----------|-----|
| D1 | File Record DB | ActiveObjects (FILE_RECORDS) |
| D2 | Settings DB | ActiveObjects (SETTINGS) |
| D3 | Confluence API | REST API |

### Внешние сущности

| ID | Сущность | Описание |
|----|----------|----------|
| E1 | External System | Внешняя система, создающая блокировки |
| E2 | User | Пользователь Confluence |
| E3 | Kaiten API | Система для создания задач |

## Потоки данных

### Поток создания записи (НЕ-HTML формат)

| Поток | Источник | Назначение | Данные |
|-------|----------|------------|--------|
| F1 | E1 | P1 | documentNumber, fileName, fileType |
| F2 | P1 | P2 | валидированный DTO |
| F3 | P2 | P3 | documentNumber |
| F4 | P3 | P2 | confluenceId (Long) |
| F5 | P2 | P4 | confluenceId, fileType |
| F6 | P4 | P6 | confluenceId (для НЕ-HTML) |
| F7 | P6 | D3 | GET /content/{id}?expand=container |
| F8 | D3 | P6 | attachment с container.pageId |
| F9 | P6 | P2 | pageId (родительская) |
| F10 | P2 | D1 | INSERT с pageId, contentId, isPage=false |
| F11 | P2 | P8 | task данные |
| F12 | P8 | E3 | POST /cards |
| F13 | P2 | P9 | email данные |
| F14 | P9 | E2 | SMTP |

### Поток создания записи (HTML формат)

| Поток | Источник | Назначение | Данные |
|-------|----------|------------|--------|
| F15 | P4 | P5 | confluenceId (для HTML) |
| F16 | P5 | D3 | GET /content/{id}?expand=space |
| F17 | D3 | P5 | page с spaceKey |
| F18 | P5 | P2 | pageId |

### Поток проверки доступа к вложению

| Поток | Источник | Назначение | Данные |
|-------|----------|------------|--------|
| F20 | E2 | P10 | GET /download/attachments/{pageId}/{filename} |
| F21 | P10 | D1 | SELECT BY contentId AND isPage=false |
| F22 | P10 | D1 | SELECT BY pageId AND isPage=true |
| F23 | D1 | P10 | FileRecord с blocked=true/false |
| F24 | P10 | E2 | 403 или пропускает |

### Поток просмотра страницы

| Поток | Источник | Назначение | Данные |
|-------|----------|------------|--------|
| F30 | E2 | P11 | GET /pages/viewpage.action?pageId={pageId} |
| F31 | P11 | D1 | SELECT BY pageId |
| F32 | P11 | D2 | SELECT SETTINGS (баннеры) |
| F33 | D1 | P11 | FileRecord (isPage, blocked) |
| F34 | D2 | P11 | banerTemplate |
| F35 | P11 | E2 | HTML с баннером или оригинальный HTML |

## Диаграмма: Создание записи блокировки

```mermaid
flowchart TD
    E1[External System] -->|F1: документ для блокировки| P1{{REST Resource.validate}}
    P1 -->|F2| P2{{FileRecordService.create}}
    P2 -->|F3: documentNumber| P3{{Extract Content Id}}
    P3 -->|F4: confluenceId| P2
    P2 -->|F5| P4{{Determine Content Strategy}}

    P4 -->|F6: НЕ-HTML| P6{{Search Attachment}}
    P6 -->|F7| D3[(Confluence API)]
    D3 -->|F8: вложение| P6
    P6 -->|F9: родительская страница| P2

    P4 -->|F15: HTML| P5{{Search Page}}
    P5 -->|F16| D3
    D3 -->|F17: страница| P5
    P5 -->|F18: pageId| P2

    P2 -->|F10| D1[(File Record DB)]
    D1 -->|result| P2
    P2 -->|F11| P8{{Create Kaiten Task}}
    P8 -->|F12| E3[Kaiten API]
    P2 -->|F13| P9{{Send Email}}
    P9 -->|F14| E2[User - Email]

    style P6 fill:#ffe6e6
    style P5 fill:#e6f7ff
```

## Диаграмма: Проверка доступа

```mermaid
flowchart TD
    E2[User] -->|F20: скачивание| P10{{Attachment Filter}}
    E2 -->|F30: просмотр| P11{{Page Filter}}

    P10 -->|F21, F22| D1[(File Record DB)]
    D1 -->|F23| P10
    P10 -->|F24: 403 или allow| E2

    P11 -->|F31| D1
    P11 -->|F32| D2[(Settings DB)]
    D1 -->|F33| P11
    D2 -->|F34| P11
    P11 -->|F35: модифицированный HTML| E2

    style P10 fill:#fff0e6
    style P11 fill:#e6ffe6
```

## Важно

- Для HTML форматов порядок поиска: СТРАНИЦА → ВЛОЖЕНИЕ
- Для НЕ-HTML форматов порядок поиска: ВЛОЖЕНИЕ → СТРАНИЦА
- Если контент не найден → запись не создаётся, возвращается 204 No Content
- Блокировка страницы (isPage=true) → баннер вместо всего контента
- Блокировка вложения (isPage=false) → 403 на скачивание, баннер сверху страницы
