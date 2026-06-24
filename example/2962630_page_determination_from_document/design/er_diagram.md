# ER Diagram

## Сущности

### FileRecord
Запись о блокировке документа (страницы или вложения).

### Settings
Настройки плагина (баннеры и другие параметры).

## Атрибуты сущности FileRecord

| Атрибут | Тип | Обязателен | Дефолт | Описание |
|---------|-----|------------|--------|----------|
| ID | Long | Да | auto | Первичный ключ |
| recordNumber | Long | Да | — | Номер записи |
| recordDateTime | String | Да | — | Дата-время записи |
| domain | String | Да | — | Домен (больше не используется для определения страницы) |
| fileName | String | Да | — | Имя файла |
| documentNumber | String | Да | — | Номер документа (265.85.270225) |
| fileType | String | Нет | null | Тип файла (html, pdf, doc) |
| fileSize | String | Нет | null | Размер файла |
| blocked | Boolean | Нет | true | Заблокирован ли |
| createdAt | Long | Да | — | Время создания (timestamp) |
| updatedAt | Long | Да | — | Время обновления (timestamp) |
| pageId | Long | Нет | -1 | ИЗМЕНЕНО: ID страницы (для вложения = родительская страница) |
| contentId | Long | Нет | -1 | ИЗМЕНЕНО: ID контента в Confluence (pageId или attachmentId) |
| isPage | Boolean | Нет | false | ИЗМЕНЕНО: Флаг типа контента (true=страница, false=вложение) |

## Атрибуты сущности Settings

| Атрибут | Тип | Обязателен | Дефолт | Описание |
|---------|-----|------------|--------|----------|
| ID | Long | Да | auto | Первичный ключ |
| exemptGroup | String | Нет | null | Группа исключения (не блокирует) |
| banner | String | Нет | null | Общий баннер |
| blockedAttachmentBanner | String | Нет | null | ИЗМЕНЕНО: Velocity-шаблон баннера для заблокированного вложения |
| blockedPageBanner | String | Нет | null | ИЗМЕНЕНО: Velocity-шаблон баннера для заблокированной страницы |

## Связи

- Нет внешних ключей (denormalized design)
- Settings — singleton (одна запись)

## Диаграмма

```mermaid
erDiagram
    FILE_RECORDS {
        bigint PK id
        bigint recordNumber
        string recordDateTime
        string domain
        string fileName
        string documentNumber
        string fileType
        string fileSize
        boolean blocked
        bigint createdAt
        bigint updatedAt
        bigint pageId "NEW, -1"
        bigint contentId "NEW, -1"
        boolean isPage "NEW, false"
    }

    SETTINGS {
        bigint PK id
        string exemptGroup
        string banner
        string blockedAttachmentBanner "NEW"
        string blockedPageBanner "NEW"
    }

    %% Связи отсутствуют (denormalized design)
```

## Примеры данных

### FileRecord: Заблокированная страница
```json
{
  "id": 1,
  "recordNumber": 100,
  "recordDateTime": "2026-03-05",
  "domain": "x5.ru",
  "fileName": "page.html",
  "documentNumber": "265.85.1933315",
  "fileType": "html",
  "blocked": true,
  "createdAt": 1709654400000,
  "updatedAt": 1709654400000,
  "pageId": 1933315,
  "contentId": 1933315,
  "isPage": true
}
```

### FileRecord: Заблокированное вложение
```json
{
  "id": 2,
  "recordNumber": 101,
  "recordDateTime": "2026-03-05",
  "domain": "x5.ru",
  "fileName": "document.pdf",
  "documentNumber": "265.85.270225",
  "fileType": "pdf",
  "blocked": true,
  "createdAt": 1709654400000,
  "updatedAt": 1709654400000,
  "pageId": 1933315,
  "contentId": 270225,
  "isPage": false
}
```

### Settings: Баннеры
```json
{
  "id": 1,
  "exemptGroup": "confluence-administrators",
  "banner": "Общий баннер",
  "blockedAttachmentBanner": "<div class='warning'>Файл $fileName заблокирован (документ №$documentNumber)</div>",
  "blockedPageBanner": "<div class='error'>Эта страница заблокирована. Свяжитесь с администратором (документ №$documentNumber)</div>"
}
```

## Миграция

ActiveObjects автоматически создаст новые поля:
- `PAGE_ID` BIGINT DEFAULT -1
- `CONTENT_ID` BIGINT DEFAULT -1
- `IS_PAGE` BOOLEAN DEFAULT false

Существующие записи получат дефолтные значения:
- `pageId = -1`
- `contentId = -1`
- `isPage = false`

Эти записи будут проигнорированы при проверке блокировки (фильтры ищут `contentId > 0`).

## Индексы (рекомендуемые)

```sql
-- Для быстрого поиска при проверке доступа
CREATE INDEX idx_content_id ON FILE_RECORDS(CONTENT_ID);
CREATE INDEX idx_page_id ON FILE_RECORDS(PAGE_ID);
CREATE INDEX idx_document_number ON FILE_RECORDS(DOCUMENT_NUMBER);
CREATE INDEX idx_blocked_is_page ON FILE_RECORDS(BLOCKED, IS_PAGE);
```
