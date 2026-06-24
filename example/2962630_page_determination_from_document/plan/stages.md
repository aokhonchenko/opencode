# Этапы реализации

## Этап 1: Расширение модели данных

Тип: Backend/Migration

Обзор: Добавление новых полей в сущности ActiveObjects (FileRecord, Settings) и соответствующие изменения в DTO. Это фундаментальный этап — без новых полей невозможно реализовать новую бизнес-логику.

Задачи:
- [ ] Добавить поля pageId, contentId, isPage в FileRecord entity
- [ ] Добавить поля blockedAttachmentBanner, blockedPageBanner в Settings entity
- [ ] Добавить новые поля в FileRecordDTO (для API ответов)
- [ ] Создать DBParam константы для новых полей
- [ ] Проверить миграцию ActiveObjects при запуске

Зависимости: (от чего зависит этап)
- Нет существенных зависимостей

Последователи: (кто зависит от этого этапа)
- Этап 2 (Service layer) — использует новые поля для сохранения записей
- Этап 3 (REST API) — возвращает новые поля в ответах
- Этап 4 (Фильтры) — использует новые поля для проверки блокировки

Артефакты дизайна:
- er_diagram.md (атрибуты сущностей)
- c4_container.md (схема базы данных)

---

## Этап 2: Реализация логики определения контента

Тип: Backend/Service

Обзор: Реализация бизнес-логики для определения страницы или вложения по номеру документа. Включает парсинг documentNumber, определение формата файла, стратегии поиска контента и вспомогательные классы.

Задачи:
- [ ] Реализовать extractContentIdFromDocumentNumber()
- [ ] Реализовать isHtmlFormat()
- [ ] Реализовать HTML_FORMATS константу
- [ ] Реализовать ContentResult inner class
- [ ] Реализовать determineContentResultForHtml()
- [ ] Реализовать determineContentResultForNonHtml()
- [ ] Обновить метод create() в FileRecordService
- [ ] Реализовать getByContentId()
- [ ] Реализовать getByPageId()
- [ ] Обновить логику работы с KaitenService (использовать contentId)

Зависимости:
- Этап 1 (новые поля в сущностях)

Последователи:
- Этап 3 (REST API) — вызывает новые методы и обрабатывает null
- Этап 4 (Фильтры) — использует getByContentId/getByPageId
- Этап 5 (Тестирование) — тестирует новую логику

Артефакты дизайна:
- data_flow.md (потоки P3, P4, P5, P6)
- sequence.md (сценарии создания записей)
- api_contract.md (логика обработки)

---

## Этап 3: Обновление REST API

Тип: Backend/REST

Обзор: Обновление REST endpoint POST /file-records для валидации documentNumber и обработки null от service layer (HTTP 204).

Задачи:
- [ ] Добавить валидацию documentNumber в FileRecordResource
- [ ] Добавить обработку null от service (HTTP 204)
- [ ] Добавить новые поля в FileRecordDTO (api response)
- [ ] Обновить convertToDTO() для включения новых полей
- [ ] Тест API endpoint (через Postman или curl)

Зависимости:
- Этап 1 (новые поля в DTO)
- Этап 2 (новые методы в service)

Последователи:
- Этап 5 (Тестирование) — тестирование API endpoint

Артефакты дизайна:
- api_contract.md (спецификация endpoint)
- c4_container.md (REST Resource container)

---

## Этап 4: Обновление фильтров

Тип: Backend/Servlet Filter

Обзор: Обновление логики проверки доступа в AttachmentBlacklistFilter и показа баннеров в ConfidenceServletListener для учёта новых полей (pageId, contentId, isPage).

Задачи:
- [ ] Обновить AttachmentBlacklistFilter.doFilter() для учёта contentId и isPage
- [ ] Реализовать методы извлечения pageId/attachmentId в фильтре
- [ ] Обновить ConfidenceServletListener.doFilter() для определения типа блокировки
- [ ] Реализовать findBlockedRecordsForPage()
- [ ] Реализовать replacePageContentWithBanner() (заблокированная страница)
- [ ] Реализовать prependBannerToContent() (заблокированное вложение)
- [ ] Реализовать BlockedPagesInfo inner class
- [ ] Реализовать AttachmentInfo inner class
- [ ] Настроить чтение баннеров из Settings

Зависимости:
- Этап 1 (новые поля в Settings)
- Этап 2 (getByContentId, getByPageId)

Последователи:
- Этап 5 (Тестирование) — тестирование фильтров

Артефакты дизайна:
- sequence.md (сценарии проверки доступа)
- data_flow.md (потоки P10, P11)
- c4_container.md (Servlet Filters containers)

---

## Этап 5: Тестирование

Тип: Testing

Обзор: Написание unit тестов и интеграционных тестов для проверки новой функциональности включая парсинг documentNumber, стратегии поиска контента, API endpoint и логику фильтров.

Задачи:
- [ ] Написать FileRecordService unit тесты (10+ тестов)
- [ ] Написать AttachmentBlacklistFilterTest (3+ тестов)
- [ ] Написать FileRecordResourceTest (валидация, 204)
- [ ] Написать ConfidenceServletListenerTest (баннеры)
- [ ] Протестировать API через Postman/curl
- [ ] Протестировать логику блокировки в running Confluence instance
- [ ] Проверить миграцию БД

Зависимости:
- Этап 2 (новые методы в service)
- Этап 3 (REST API)
- Этап 4 (Фильтры)

Последователи: (нет)

Артефакты дизайна:
- index.md (секция "Тестирование")
- sequence.md (альтернативные потоки)

---

## Этап 6: Документация и подготовка к деплою

Тип: Documentation/Deployment

Обзор: Обновление документации, подготовка к деплою, проверка всех критериев качества.

Задачи:
- [ ] Обновить README/CHANGELOG
- [ ] Проверить все lint/type checks
- [ ] Запустить mvn package -s settings.xml
- [ ] Проверить валидацию зависимостей (confluence validate-banned-dependencies)
- [] Создать миграционную заметку (если необходима)

Зависимости:
- Все предыдущие этапы

Последователи: (нет)

Артефакты дизайна:
- Нет (этап по качеству)
