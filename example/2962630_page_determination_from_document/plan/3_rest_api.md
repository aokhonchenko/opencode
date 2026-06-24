# Этап 3: Обновление REST API

---

## Резюме

Обновление REST endpoint `POST /file-records` для валидации обязательного поля `documentNumber` и обработки null от service layer (возврат HTTP 204 No Content когда контент не найден).

---

## Обзор

**Цель:** Обеспечить корректное поведение API при недостающих данных и отсутствующем контенте.

**Тип:** Backend/REST

**Критичность:** P1 — важная часть API но не блокирует дальнейшую разработку

---

## Зависимости

### Зависит от

- Этап 1 (новые поля в DTO)
- Этап 2 (новые методы в service)

### Зависимые

- Этап 5 (Тестирование) — тестирование API endpoint

---

## Артефакты дизайна

| Артефакт | Файл | Описание |
|----------|------|----------|
| API Contract | `api_contract.md` | Спецификация endpoint |
| C4 Container | `c4_container.md` | REST Resource container |

---

## Задачи

### P0 — Критичные (блокеры этапа)

| # | Задача | Файлы | Результат |
|---|--------|-------|-----------|
| 1 | Добавить валидацию documentNumber в FileRecordResource (HTTP 400 если пустой) | `FileRecordResource.java` | Валидация обязательного поля |
| 2 | Добавить обработку null от service (HTTP 204 No Content) | `FileRecordResource.java` | Endpoint возвращает 204 когда контент не найден |

### P1 — Основные

| # | Задача | Файлы | Результат |
|---|--------|-------|-----------|
| 3 | Добавить новые поля (pageId, contentId, isPage) в FileRecordDTO | `FileRecordDTO.java` | DTO включает новые поля для ответов |
| 4 | Обновить convertToDTO() для включения новых полей в ответ | `FileRecordResource.java` | API возвращает обновленную структуру данных |
| 5 | Создать тестовые запросы для Postman (page + attachment) | `Postman Collection` | Готовый набор для ручного тестирования |

### P2 — Дополнительные

| # | Задача | Файлы | Результат |
|---|--------|-------|-----------|
|-|-|-|-|

---

## Критерии завершения

### Функциональные критерии

| # | Критерий | Как проверить |
|---|----------|---------------|
| 1 | Валидация documentNumber возвращает HTTP 400 если поле пустое или null | Test с пустым/отсутствующим documentNumber |
| 2 | Endpoint возвращает HTTP 204 No Content если service возвращает null | Test с несуществующим ID контента |
| 3 | Endpoint возвращает HTTP 201 Created с новыми полями в ответе | Test с корректным request |
| 4 | Ответ содержит поля pageId contentId isPage | Проверить JSON response |

### Нефункциональные критерии

| # | Критерий | Как проверить |
|---|----------|---------------|
| 1 | API соответствует спецификации в api_contract.md | Сравнить response с contract |
| 2 | Код соответствует конвенциям AGENTS.md (error handling logging) | Код ревью |

### Проходной порог

Минимальные критерии для перехода к следующему этапу:

- [ ] Валидация documentNumber работает (HTTP 400)
- [ ] Обработка null работает (HTTP 204)
- [ ] Ответ содержит новые поля pageId contentId isPage
- [ ] Unit тесты проходят (mvn test)

> Если критерии не выполнены — этап нужно доработать.

---

## План тестирования

### Unit тесты

| # | Тестируемая функция/класс | Задачи | Сценарий |
|---|-------------------------|--------|----------|
| 1 | FileRecordResource.validate() | #1 | documentNumber=null/null string → HTTP 400 |
| 2 | FileRecordResource.createFileRecord() | #2 | Service returns null → HTTP 204 |
| 3 | FileRecordResource.createFileRecord() | #2 | Service returns record → HTTP 201 |
| 4 | convertToDTO() | #3-4 | DTO содержит новые поля (pageId contentId isPage) |

### Integration тесты

| # | Сценарий | Задачи | Что проверяем |
|---|----------|--------|---------------|
| 1 | POST /file-records (missing documentNumber) | #1 | Response: 400 Bad Request |
| 2 | POST /file-records (content not found) | #2 | Response: 204 No Content |
| 3 | POST /file-records (HTML page found) | #2 | Response: 201 Created with pageId=contentId isPage=true |
| 4 | POST /file-records (PDF attachment found) | #2 | Response: 201 Created with pageId=parent contentId=attId isPage=false |

### E2E тесты

| # | Сценарий | Задачи | Шаги |
|---|----------|--------|------|
| 1 | Complete flow via Postman | #2 | Create record (page) verify response |
| 2 | Complete flow via Postman | #2 | Create record (attachment) verify response |
| 3 | Error handling via Postman | #1 | Send missing documentNumber verify 400 |

### Покрытие

| Задачи | Covered | Uncovered |
|--------|---------|-----------|
| 1-2 (P0) | 2 | 0 |
| 3-5 (P1) | 3 | 0 |

### Стратегия запуска

- Unit тесты: mvn test -Dtest=FileRecordResourceTest
- Integration тесты: mvn test с rest test runner
- Manual E2E: Postman Collection из api_contract.md
- Запуск перед следующими этапами: mvn test (all tests)

---

## Чеклист ревью

### Функциональность

| # | Проверка | Критично |
|---|----------|----------|
| 1 | Валидация documentNumber работает (HTTP 400 если null/empty) | Да |
| 2 | Обработка null от service (HTTP 204 No Content) | Да |
| 3 | Endpoint возвращает HTTP 201 Created с новыми полями | Да |
| 4 | Ответ содержит pageId contentId isPage | Да |

### Качество кода

| # | Проверка | Критично |
|---|----------|----------|
| 1 | Код следует AGENTS.md (error handling logging style) | Да |
| 2 | Error messages на русском языке | Да |
| 3 | Response objects создаются корректно (Response.status().entity().build()) | Да |
| 4 | convertToDTO() включает новые поля | Нет |

### Безопасность

| # | Проверка | Критично |
|---|----------|----------|
| 1 | Валидация проверяет null/empty | Да |
| 2 | Error messages не содержат чувствительных данных | Да |

### Производительность

| # | Проверка | Критично |
|---|----------|----------|
| 1 | Не создаются избыточные объекты/вызовы | Нет |

### Тесты

| # | Проверка | Критично |
|---|----------|----------|
| 1 | Валидация documentNumber тестируется (null/empty) | Да |
| 2 | Обработка null тестируется (HTTP 204) | Да |
| 3 | Успешное создание записи тестируется (HTTP 201) | Да |
| 4 | Postman collection работает (201/204/400) | Да |

### Критические проверки (must pass)

- [ ] Валидация documentNumber работает (HTTP 400)
- [ ] Обработка null работает (HTTP 204)
- [ ] Ответ содержит новые поля
- [ ] Unit тесты проходят
- [ ] Postman collection работает

> Если хотя бы одна критическая проверка не пройдена — нельзя мерджить.

---

## Риски

### Технические риски

| Риск | Вероятность | Влияние | Митигация |
|------|-------------|---------|-----------|
| Обработка null может быть некорректной (вместо 204 вернёт ошибку) | Low | High | Unit тест для сценария service returns null |
| API не соответствует спецификации в api_contract.md | Low | Medium | Выполнить Postman тесты для проверки контракта |
| Валидация documentNumber не работает (пропускает null/empty) | Low | High | Unit тест для сценария null/empty documentNumber |

### Итоговая оценка риска этапа

**Low** — Изменения минимальны и хорошо изолированы. Основной риск в правильной обработке null который легко тестируется.

---

## Оценка

Время: ~2 часа
Сложность: Low
