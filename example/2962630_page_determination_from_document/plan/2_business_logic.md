# Этап 2: Реализация логики определения контента

---

## Резюме

Реализация бизнес-логики для определения страницы или вложения по номеру документа. Включает парсинг `documentNumber` (извлечение ID из формата "265.85.270225"), определение формата файла (HTML vs НЕ-HTML), стратегии поиска контента и вспомогательные классы.

---

## Обзор

**Цель:** Создать методы для автоматического определения `pageId`, `contentId` и `isPage` на основе `documentNumber` и `fileType`.

**Тип:** Backend/Service

**Критичность:** P0 — основная бизнес-логика задачи

---

## Зависимости

### Зависит от

- Этап 1 (новые поля в сущностях)

### Зависимые

- Этап 3 (REST API) — вызывает новые методы и обрабатывает null
- Этап 4 (Фильтры) — использует getByContentId/getByPageId
- Этап 5 (Тестирование) — тестирует новую логику

---

## Артефакты дизайна

| Артефакт | Файл | Описание |
|----------|------|----------|
| Data Flow | `data_flow.md` | Потоки P3, P4, P5, P6 |
| Sequence | `sequence.md` | Сценарии создания записей |
| API Contract | `api_contract.md` | Логика обработки |

---

## Задачи

### P0 — Критичные (блокеры этапа)

| # | Задача | Файлы | Результат |
|---|--------|-------|-----------|
| 1 | Реализовать extractContentIdFromDocumentNumber() для парсинга формата "265.85.270225" | `FileRecordService.java` | Метод возвращает Long из последней группы цифр |
| 2 | Реализовать isHtmlFormat() для проверки расширений (html, htm, xhtml) | `FileRecordService.java` | Метод возвращает boolean |
| 3 | Реализовать ContentResult inner class с полями pageId, contentId, isPage | `FileRecordService.java` | Вспомогательный класс для результата поиска |
| 4 | Реализовать determineContentResultForHtml() — сначала pageId, затем вложение | `FileRecordService.java` | Метод возвращает ContentResult или null |
| 5 | Реализовать determineContentResultForNonHtml() — сначала вложение, затем pageId | `FileRecordService.java` | Метод возвращает ContentResult или null |
| 6 | Обновить метод create() в FileRecordService для использования новой логики | `FileRecordService.java` | Метод сохраняет новые поля и возвращает null если контент не найден |
| 7 | Реализовать getByContentId(Long contentId) для поиска по contentId | `FileRecordService.java` | Метод возвращает массив FileRecord |

### P1 — Основные

| # | Задача | Файлы | Результат |
|---|--------|-------|-----------|
| 8 | Реализовать HTML_FORMATS константу (static final Set&lt;String&gt;) | `FileRecordService.java` | Захардкоженный список html, htm, xhtml |
| 9 | Реализовать getByPageId(Long pageId) для поиска по pageId | `FileRecordService.java` | Метод возвращает массив FileRecord |
| 10 | Обновить логику работы с KaitenService для использования contentId | `FileRecordService.java` | KaitenService получает корректный contentId |

### P2 — Дополнительные

| # | Задача | Файлы | Результат |
|---|--------|-------|-----------|
| 11 | Добавить логирование (debug для успешных, warning для ошибок) | `FileRecordService.java` | Улучшенная наблюдаемость |
| 12 | Добавить inline комментарии для сложной логики | `FileRecordService.java` | Улучшенная читаемость |

---

## Критерии завершения

### Функциональные критерии

| # | Критерий | Как проверить |
|---|----------|---------------|
| 1 | extractContentIdFromDocumentNumber() корректно парсит формат "265.85.270225" → 270225 | Unit тест с корректными и некорректными значениями |
| 2 | isHtmlFormat() корректно распознаёт "html"/"htm"/"xhtml" | Unit тест с разными форматами |
| 3 | determineContentResultForHtml() пробует сначала страницу потом вложение | Unit тест с моками ConfluenceService |
| 4 | determineContentResultForNonHtml() пробует сначала вложение потом страницу | Unit тест с моками ConfluenceService |
| 5 | create() сохраняет новую запись с полями pageId contentId isPage | Unit тест проверки сохранения |
| 6 | create() возвращает null если контент не найден | Unit тест с моками возвращающими null |
| 7 | getByContentId() возвращает записи по contentId | Unit тест поиска в БД |
| 8 | getByPageId() возвращает записи по pageId | Unit тест поиска в БД |

### Нефункциональные критерии

| # | Критерий | Как проверить |
|---|----------|---------------|
| 1 | Логирование на уровне debug для успешных случаев и warning для ошибок | Запустить с logging DEBUG и проверить логи |
| 2 | Код соответствует конвенциям AGENTS.md (имена методов логирование комментарии) | Код ревью |

### Проходной порог

Минимальные критерии для перехода к следующему этапу:

- [ ] extractContentIdFromDocumentNumber() работает корректно
- [ ] determineContentResultForHtml() и determineContentResultForNonHtml() реализованы
- [ ] create() сохраняет новые поля и возвращает null если контент не найден
- [ ] getByContentId() и getByPageId() реализованы
- [ ] Unit тесты проходят (mvn test)

> Если критерии не выполнены — этап нужно доработать.

---

## План тестирования

### Unit тесты

| # | Тестируемая функция/класс | Задачи | Сценарий |
|---|-------------------------|--------|----------|
| 1 | extractContentIdFromDocumentNumber() | #1 | "265.85.270225" → 270225 (корректный формат) |
| 2 | extractContentIdFromDocumentNumber() | #1 | "123" → null (меньше 3 частей) |
| 3 | extractContentIdFromDocumentNumber() | #1 | "abc.def.123abc" → NumberFormatException → null |
| 4 | isHtmlFormat() | #2 | "html" → true "htm" → true "xhtml" → true |
| 5 | isHtmlFormat() | #2 | "pdf" → false "doc" → false null → false |
| 6 | isHtmlFormat() | #2 | ".html" → true ".HTML" → true (нормализация) |
| 7 | determineContentResultForHtml() | #3 & #4 | Page found → ContentResult(pageId=123 contentId=123 isPage=true) |
| 8 | determineContentResultForHtml() | #3 & #4 | Page not found attachment found → ContentResult(pageId=100 contentId=123 isPage=false) |
| 9 | determineContentResultForHtml() | #3 & #4 | Nothing found → null |
| 10 | determineContentResultForNonHtml() | #5 & #4 | Attachment found → ContentResult(pageId=100 contentId=123 isPage=false) |
| 11 | determineContentResultForNonHtml() | #5 & #4 | Attachment not found page found → ContentResult(pageId=123 contentId=123 isPage=true) |
| 12 | determineContentResultForNonHtml() | #5 & #4 | Nothing found → null |
| 13 | create() — HTML format | #6 | Page found → запись создана с isPage=true |
| 14 | create() — HTML format | #6 | Nothing found → null (HTTP 204) |
| 15 | create() — Non-HTML format | #6 | Attachment found → запись создана с isPage=false |
| 16 | create() — Non-HTML format | #6 | Nothing found → log.warn + null |
| 17 | getByContentId() | #7 | Record found → возвращает массив с записью |
| 18 | getByContentId() | #7 | No records found → возвращает пустой массив |
| 19 | getByPageId() | #9 | Record found → возвращает массив с записью |
| 20 | getByPageId() | #9 | No records found → возвращает пустой массив |

### Покрытие

| Задачи | Covered | Uncovered |
|--------|---------|-----------|
| 1-9 (P0) | 9 | 0 |
| 10-12 (P0) | 3 | 0 |
| 13-16 (P0) | 4 | 0 |
| 17-19 (P1) | 3 | 0 |
| 20 (P1) | 1 | 0 |
| 11-12 (P2) | 2 | 0 |
| Всего | 22 | 0 |

### Стратегия запуска

- Unit тесты: mvn test -Dtest=FileRecordServiceTest
- Integration тесты: mvn test с ActiveObjects test runner
- Запуск перед следующими этапами: mvn test (all tests)

---

## Чеклист ревью

### Функциональность

| # | Проверка | Критично |
|---|----------|----------|
| 1 | extractContentIdFromDocumentNumber() парсит корректный формат "265.85.270225" | Да |
| 2 | Метод возвращает null для некорректных форматов | Да |
| 3 | isHtmlFormat() распознаёт html/htm/xhtml (с учётом . и регистра) | Да |
| 4 | determineContentResultForHtml() пробует СНАЧАЛА страницу ПОТОМ вложение | Да |
| 5 | determineContentResultForNonHtml() пробует СНАЧАЛА вложение ПОТОМ страницу | Да |
| 6 | create() сохраняет страницу с isPage=true (pageId=contentId) | Да |
| 7 | create() сохраняет вложение с isPage=false (pageId=parentId contentId=attId) | Да |
| 8 | create() возвращает null если контент не найден | Да |
| 9 | getByContentId() и getByPageId() работают корректно | Да |

### Качество кода

| # | Проверка | Критично |
|---|----------|----------|
| 1 | Имена методов следуют конвенциям (camelCase) | Да |
| 2 | Логирование на русском языке (debug для успешных warning для ошибок) | Да |
| 3 | Код следует AGENTS.md (отступы длина строки без комментариев по заданию) | Да |
| 4 | ContentResult inner class правильно определён (final поля конструктор) | Да |

### Безопасность

| # | Проверка | Критично |
|---|----------|----------|
| 1 | Логирование не содержит чувствительных данных | Да |
| 2 | Валидация входных параметров (null empty) | Да |

### Производительность

| # | Проверка | Критично |
|---|----------|----------|
| 1 | Не создаются избыточные запросы к Confluence API | Нет |

### Тесты

| # | Проверка | Критично |
|---|----------|----------|
| 1 | Все unit тесты проходят (extractContentId isHtmlFormat determineContentResult* create getById*) | Да |
| 2 | Тесты используют моки для ConfluenceService | Да |
| 3 | Проверены все сценарии (успех ошибка альтернативные потоки) | Да |

### Критические проверки (must pass)

- [ ] extractContentIdFromDocumentNumber() работает корректно
- [ ] determineContentResultForHtml() и determineContentResultForNonHtml() реализованы с правильным порядком поиска
- [ ] create() сохраняет новые поля и возвращает null если контент не найден
- [ ] getByContentId() и getByPageId() работают
- [ ] Unit тесты проходят

> Если хотя бы одна критическая проверка не пройдена — нельзя мерджить.

---

## Риски

### Технические риски

| Риск | Вероятность | Влияние | Митигация |
|------|-------------|---------|-----------|
| Некорректный формат documentNumber в реальных данных | Medium | High | Логирование warning при неуспешном парсинге возврат null → 204 |
| Список HTML форматов изменится в будущем | Low | Medium | Задокументировать как захардкоженный список: "html" "htm" "xhtml" |
| Изменения в Confluence API нарушат логику поиска | Low | High | Моки в unit тестах для изоляции от реального API |
| Сложность логики определения контента может привести к ошибкам | Medium | High | Комплексное unit тестирование всех сценариев |

### Риски зависимостей

| Риск | Вероятность | Влияние | Митигация |
|------|-------------|---------|-----------|
| ConfluenceService.getParentPageFromAttachment() работает не как ожидается | Low | Medium | Unit тесты с моками ConfluenceService |
| FileRecordService.getSpaceKeyForContentId() возвращает null для валидного ID | Low | Medium | Unit тесты с моками |

### Итоговая оценка риска этапа

**Medium** — Основной риск это сложность новой бизнес-логики и зависимость от формата documentNumber. Митигация через тестирование логирование и fallback поведение.

---

## Оценка

Время: ~6 часов
Сложность: Medium
