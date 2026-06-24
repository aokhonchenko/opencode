# API Contract

## Endpoints

### POST /file-records

**Метод**: POST

**Путь**: `/file-records`

**Описание**: Создаёт запись о блокировке документа. Плагин автоматически определяет страницу или вложение по номеру документа и сохраняет информацию в базе данных.

**Content-Type**: `application/json`

---

## Запрос

### Headers
```
Content-Type: application/json
```

### Body

```json
{
  "recordNumber": 123,
  "recordDateTime": "2026-03-05",
  "domain": "x5.ru",
  "fileName": "document.pdf",
  "documentNumber": "265.85.270225",
  "fileType": "pdf",
  "fileSize": "1024",
  "blocked": true
}
```

### Поля запроса

| Поле | Тип | Обязателен | Описание |
|------|-----|------------|----------|
| recordNumber | Long | Да | Номер записи |
| recordDateTime | String | Да | Дата-время записи |
| domain | String | Да | Домен (больше не используется для определения страницы) |
| fileName | String | Да | Имя файла |
| documentNumber | String | **Да** | Номер документа (265.85.270225) — **обязателен** |
| fileType | String | Нет | Тип файла (html, pdf, doc) — определяет стратегию поиска |
| fileSize | String | Нет | Размер файла |
| blocked | Boolean | Нет | Заблокирован ли (по умолчанию true) |

---

## Ответы

### 201 Created

Запись создана успешно.

```json
{
  "id": 1,
  "recordNumber": 123,
  "recordDateTime": "2026-03-05",
  "domain": "x5.ru",
  "fileName": "document.pdf",
  "documentNumber": "265.85.270225",
  "fileType": "pdf",
  "fileSize": "1024",
  "blocked": true,
  "pageId": 1933315,
  "contentId": 270225,
  "isPage": false,
  "createdAt": 1709654400000,
  "updatedAt": 1709654400000
}
```

### Поля ответа

| Поле | Тип | Описание |
|------|-----|----------|
| id | Long | ID созданной записи |
| pageId | Long | **НОВОЕ**: ID страницы (для вложения = родительская страница) |
| contentId | Long | **НОВОЕ**: ID контента в Confluence (pageId или attachmentId) |
| isPage | boolean | **НОВОЕ**: Флаг типа контента (true=страница, false=вложение) |
| createdAt | Long | Время создания (timestamp) |
| updatedAt | Long | Время обновления (timestamp) |

### Коды ответов

| Код | Описание | Тело ответа |
|-----|----------|-------------|
| 201 | Created | FileRecordDTO |
| 204 | No Content | Пусто — контент не найден по documentNumber |
| 400 | Bad Request | Ошибка валидации |
| 500 | Internal Server Error | Ошибка сервера |

---

## Ошибки

### 400 Bad Request — Не указан documentNumber

Запрос:
```json
{
  "fileName": "document.pdf"
}
```

Ответ:
```json
{
  "error": "documentNumber обязателен"
}
```

### 204 No Content — Контент не найден

Запрос:
```json
{
  "documentNumber": "265.85.999999",
  "fileName": "unknown.pdf",
  "fileType": "pdf"
}
```

Ответ:
```
(пустое тело)
```

Описание: Контент не найден в Confluence — запись не создана.

---

## Пример: Создание блокировки для страницы (HTML)


Запрос:
```json
{
  "documentNumber": "265.85.1933315",
  "fileName": "page.html",
  "fileType": "html"
}
```

Ответ (201 Created):
```json
{
  "id": 2,
  "documentNumber": "265.85.1933315",
  "fileName": "page.html",
  "fileType": "html",
  "pageId": 1933315,
  "contentId": 1933315,
  "isPage": true,
  "blocked": true,
  "createdAt": 1709654400000,
  "updatedAt": 1709654400000
}
```

## Пример: Создание блокировки для вложения (НЕ-HTML)

Запрос:
```json
{
  "documentNumber": "265.85.270225",
  "fileName": "document.pdf",
  "fileType": "pdf"
}
```

Ответ (201 Created):
```json
{
  "id": 1,
  "documentNumber": "265.85.270225",
  "fileName": "document.pdf",
  "fileType": "pdf",
  "pageId": 1933315,
  "contentId": 270225,
  "isPage": false,
  "blocked": true,
  "createdAt": 1709654400000,
  "updatedAt": 1709654400000
}
```

---

## Логика обработки

### Стратегии поиска контента

#### HTML форматы (html, htm, xhtml)
1. Сначала проверяем как **pageId** напрямую
   - Если найдено → `isPage = true`, `pageId = contentId = 1933315`
2. Если не найдено → проверяем как **вложение**
   - Если найдено → `isPage = false`, `pageId = родительская страница`, `contentId = ID вложения`
3. Если ничего не найдено → вернуть null → HTTP 204

#### НЕ-HTML форматы (pdf, doc, etc.)
1. Сначала проверяем как **вложение**
   - Если найдено → `isPage = false`, `pageId = родительская страница`, `contentId = ID вложения`
2. Если не найдено → проверяем как **pageId** напрямую
   - Если найдено → `isPage = true`, `pageId = contentId = 1933315`
3. Если ничего не найдено → логировать warning, вернуть null → HTTP 204

### Парсинг documentNumber

Формат: `265.85.270225`

Алгоритм:
1. Разбить по точке: `["265", "85", "270225"]`
2. Последний элемент: `270225`
3. Это `confluenceId` — ID страницы или вложения

### Обработка результатов

| Результат поиска | Ответ | Логирование |
|------------------|-------|-------------|
| Контент найден | 201 Created | log.debug |
| Контент не найден (HTML) | 204 No Content | log.debug |
| Контент не найден (НЕ-HTML) | 204 No Content | log.warn |

---

## Postman Collection

```json
{
  "info": {
    "name": "Content Blocking Plugin API",
    "schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
  },
  "item": [
    {
      "name": "Create File Record (Page)",
      "request": {
        "method": "POST",
        "header": [
          {
            "key": "Content-Type",
            "value": "application/json"
          }
        ],
        "url": "{{baseUrl}}/file-records",
        "body": {
          "mode": "raw",
          "raw": "{\n  \"documentNumber\": \"265.85.1933315\",\n  \"fileName\": \"page.html\",\n  \"fileType\": \"html\"\n}"
        }
      }
    },
    {
      "name": "Create File Record (Attachment)",
      "request": {
        "method": "POST",
        "header": [
          {
            "key": "Content-Type",
            "value": "application/json"
          }
        ],
        "url": "{{baseUrl}}/file-records",
        "body": {
          "mode": "raw",
          "raw": "{\n  \"documentNumber\": \"265.85.270225\",\n  \"fileName\": \"document.pdf\",\n  \"fileType\": \"pdf\"\n}"
        }
      }
    }
  ]
}
```

---

## Важно

- Поле `documentNumber` теперь **обязательно** (HTTP 400 если не указан)
- Если контент не найден → запись не создаётся, возвращается **HTTP 204**
- Поля `pageId`, `contentId`, `isPage` заполняются автоматически
- Стратегия поиска зависит от `fileType` (HTML vs НЕ-HTML)
