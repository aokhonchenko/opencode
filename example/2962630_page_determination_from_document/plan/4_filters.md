# Этап 4: Обновление фильтров

---

## Резюме

Обновление логики проверки доступа в `AttachmentBlacklistFilter` и показа баннеров в `ConfidenceServletListener` для учёта новых полей (pageId, contentId, isPage). Реализация разных типов блокировок: запрещение загрузки приложения, замена всего контента страницы или добавление баннера сверху страницы.

---

## Обзор

**Цель:** Обеспечить корректную блокировку доступа к заблокированным страницам и вложениям на основе новых полей.

**Тип:** Backend/Servlet Filter

**Критичность:** P1 — важная функциональность для показа пользователю статуса блокированного контента

---

## Зависимости

### Зависит от

- Этап 1 (новые поля в Settings)
- Этап 2 (getByContentId, getByPageId)

### Зависимые

- Этап 5 (Тестирование) — тестирование фильтров

---

## Артефакты дизайна

| Артефакт | Файл | Описание |
|----------|------|----------|
| Sequence | `sequence.md` | Сценарии проверки доступа |
| Data Flow | `data_flow.md` | Потоки P10, P11 |
| C4 Container | `c4_container.md` | Servlet Filters containers |

---

## Задачи

### P0 — Критичные (блокеры этапа)

| # | Задача | Файлы | Результат |
|---|--------|-------|-----------|
| 1 | Обновить AttachmentBlacklistFilter.doFilter() для учёта contentId/isPage при блокировке | `AttachmentBlacklistFilter.java` | Фильтр проверяет contentId/isPage для блокировки |
| 2 | Реализовать findBlockedRecordsForPage() для поиска заблокированных записей | `ConfidenceServletListener.java` | Метод возвращает тип блокировки (страница или вложения) |
| 3 | Реализовать replacePageContentWithBanner() — заменить контент на баннер | `ConfidenceServletListener.java` | Модификация HTML для заблокированной страницы |
| 4 | Реализовать prependBannerToContent() — добавить баннер сверху | `ConfidenceServletListener.java` | Модификация HTML для страницы с заблокированными вложениями |

### P1 — Основные

| # | Задача | Файлы | Результат |
|---|--------|-------|-----------|
| 5 | Реализовать методы извлечения pageId/attachmentId в AttachmentBlacklistFilter | `AttachmentBlacklistFilter.java` | Определение ID из URL запроса |
| 6 | Реализовать BlockedPagesInfo inner class | `ConfidenceServletListener.java` | Структура данных для результата поиска |
| 7 | Реализовать AttachmentInfo inner class | `ConfidenceServletListener.java` | Структура данных для информации о вложении |
| 8 | Настроить чтение баннеров из Settings через getSettings() | `ConfidenceServletListener.java` | Velocity-шаблоны баннеров |
| 9 | Реализовать renderBanner() для замены переменных в шаблоне | `ConfidenceServletListener.java` | Подстановка $fileName, $documentNumber |

### P2 — Дополнительные

| # | Задача | Файлы | Результат |
|---|--------|-------|-----------|
| 10 | Добавить CSS стили для баннеров (warning/error классы) | `ConfidenceServletListener.java` | Улучшенное визуальное оформление |
| 11 | Добавить логирование для фильтров (debug/warning) | Оба фильтра | Улучшенная наблюдаемость |

---

## Критерии завершения

### Функциональные критерии

| # | Критерий | Как проверить |
|---|----------|---------------|
| 1 | AttachmentBlacklistFilter возвращет 403 если вложение заблокировано напрямую (contentId isPage=false) | Test с заблокированным вложением |
| 2 | Filter возвращет 403 если родительская страница заблокирована (pageId isPage=true) | Test с заблокированной страницей |
| 3 | Filter разрешает скачивание если контент не заблокирован | Test с незаблокированным контентом |
| 4 | ConfidenceServletListener заменяет контент на баннер если страница заблокирована (isPage=true) | Test с заблокированной страницей |
| 5 | Listener добавляет баннер сверху если на странице есть заблокированные вложения (isPage=false) | Test с заблокированными вложениями |
| 6 | Listener показывает оригинальный контент если нет блокировок | Test без блокировок |

### Нефункциональные критерии

| # | Критерий | Как проверить |
|---|----------|---------------|
| 1 | Баннеры читаются из Settings | Проверить что используются velocity-шаблоны |
| 2 | Модификация HTML корректна (структура не ломается) | Проверить результат filter chain |
| 3 | Код соответствует конвенциям AGENTS.md (фильтры логирование) | Код ревью |

### Проходной порог

Минимальные критерии для перехода к следующему этапу:

- [ ] AttachmentBlacklistFilter проверяет contentId/isPage
- [ ] ConfidenceServletListener показывает баннеры (страница или вложения)
- [ ] Логика последовательности верна (страница → весь контент заменён вложения → баннер сверху)
- [ ] Unit тесты проходят (mvn test)

> Если критерии не выполнены — этап нужно доработать.

---

## План тестирования

### Unit тесты

| # | Тестируемая функция/класс | Задачи | Сценарий |
|---|-------------------------|--------|----------|
| 1 | AttachmentBlacklistFilter.doFilter() | #1 | Attachment blocked directly (contentId isPage=false) → 403 |
| 2 | AttachmentBlacklistFilter.doFilter() | #1 | Parent page blocked (pageId isPage=true) → 403 |
| 3 | AttachmentBlacklistFilter.doFilter() | #1 | Not blocked → pass through (chain.doFilter) |
| 4 | findBlockedRecordsForPage() | #2 | Page blocked → isPageBlocked=true |
| 5 | findBlockedRecordsForPage() | #2 | Has blocked attachments → blockedAttachments list not empty |
| 6 | findBlockedRecordsForPage() | #2 | No blockings → empty result |
| 7 | replacePageContentWithBanner() | #3 | HTML content replaced with banner HTML |
| 8 | prependBannerToContent() | #4 | Banner prepended to HTML body |

### Integration тесты

| # | Сценарий | Задачи | Что проверяем |
|---|----------|--------|---------------|
| 1 | Download blocked attachment | #1 | Response: 403 Forbidden |
| 2 | Download attachment on blocked page | #1 | Response: 403 Forbidden |
| 3 | Download non-blocked attachment | #1 | Response: 200 OK (file content) |
| 4 | View blocked page | #2 #3 | Response: HTML with banner instead of content |
| 5 | View page with blocked attachments | #2 #4 | Response: HTML with banner at top |
| 6 | View non-blocked page | #2 | Response: Original HTML (no banner) |

### E2E тесты

| # | Сценарий | Задачи | Шаги |
|---|----------|--------|------|
| 1 | Full blocking flow (attachment) | #1 | Create record (attachment) download verify 403 |
| 2 | Full blocking flow (page) | #2 | Create record (page) verify view blocked |
| 3 | Banner rendering | #3-4 | View page verify banner content styling |

### Покрытие

| Задачи | Covered | Uncovered |
|--------|---------|-----------|
| 1-4 (P0) | 4 | 0 |
| 5-9 (P1) | 5 | 0 |
| 10-11 (P2) | 2 | 0 |

### Стратегия запуска

- Unit тесты: mvn test -Dtest=AttachmentBlacklistFilterTest ConfidenceServletListenerTest
- Integration тесты: mvn test с servlet test runner
- Manual E2E: atlas-run + browser test (localhost:1990/confluence)
- Запуск перед следующими этапами: mvn test (all tests)

---

## Чеклист ревью

### Функциональность

| # | Проверка | Критично |
|---|----------|----------|
| 1 | AttachmentBlacklistFilter проверяет contentId/isPage для блокировки | Да |
| 2 | Filter возвращает 403 если вложение заблокировано напрямую | Да |
| 3 | Filter возвращает 403 если страница заблокирована (блокируются все вложения) | Да |
| 4 | Filter разрешает скачивание если нет блокировок | Да |
| 5 | ConfidenceServletListener заменяет контент на баннер если страница заблокирована | Да |
| 6 | Listener добавляет баннер сверху если есть заблокированные вложения | Да |
| 7 | Listener показывает оригинальный контент если нет блокировок | Да |
| 8 | Баннеры читаются из Settings (@Key аннотации) | Да |

### Качество кода

| # | Проверка | Критично |
|---|----------|----------|
| 1 | Код следует AGENTS.md (фильтры логирование стиль) | Да |
| 2 | Логирование на русском языке | Да |
| 3 | Модификация HTML не ломает структуру страницы | Да |
| 4 | inner классы (BlockedPagesInfo AttachmentInfo) корректно определены | Да |
| 5 | Методы findBlockedRecordsForPage()/replacePageContentWithBanner()/prependBannerToContent() работают | Да |

### Безопасность

| # | Проверка | Критично |
|---|----------|----------|
| 1 | Блокировка (403) возвращается корректно | Да |
| 2 | HTML инъекции невозможно (баннеры не содержат user input) | Нет |
| 3 | Velocity-шаблоны безопасны (substitution ограничена) | Нет |

### Производительность

| # | Проверка | Критично |
|---|----------|----------|
| 1 | Не создаются избыточные запросы к БД в фильтре | Да |
| 2 | Модификация HTML не слишком тяжёлая | Нет |

### Тесты

| # | Проверка | Критично |
|---|----------|----------|
| 1 | Unit тесты для AttachmentBlacklistFilter (403/allow) | Да |
| 2 | Unit тесты для ConfidenceServletListener (баннеры) | Да |
| 3 | Manual test в запущенном Confluence (atlas-run) | Да |

### Критические проверки (must pass)

- [ ] AttachmentBlacklistFilter проверяет contentId/isPage и возвращает 403 корректно
- [ ] ConfidenceServletListener показывает баннеры (страница/вложения)
- [ ] Логика последовательности верна (страница → весь контент заменён вложения → баннер сверху)
- [ ] Unit тесты проходят
- [ ] Manual test в running Confluence работает

> Если хотя бы одна критическая проверка не пройдена — нельзя мерджить.

---

## Риски

### Технические риски

| Риск | Вероятность | Влияние | Митигация |
|------|-------------|---------|-----------|
| Логика блокировки слишком сложная и может иметь ошибки | Medium | High | Комплексное unit тестирование и manual test в running Confluence |
| Модификация HTML может ломать страницу (некорректный regex/SOUP) | Medium | Medium | Тестирование с различными HTML страницами |
| Извлечение pageId/attachmentId из URL может быть неточным | Low | Medium | Тестирование с реальными URL Confluence |
| Velocity-шаблоны могут работать неверно (HTML injection) | Low | Medium | Проверить что substitution ограничена (без user input) |
| Фильтры могут влиять на производительность (запросы к БД на каждый запрос) | Low | Medium | Проверить что запросы не избыточны (индексы на contentId/pageId) |

### Риски зависимостей

| Риск | Вероятность | Влияние | Митигация |
|------|-------------|---------|-----------|
| Изменения в структуре HTML Confluence могут сломать фильтры | Low | Medium | Manual тест для разных типов страниц |
| ConfidenceServletListener может не перехватывать некоторые запросы | Low | Medium | Проверить URL patterns для фильтра |

### Итоговая оценка риска этапа

**Medium** — Основной риск в сложности логики фильтров и зависимости от структуры HTML Confluence. Митигация через тестирование и осторожную модификацию HTML.

---

## Оценка

Время: ~4 часа
Сложность: Medium
