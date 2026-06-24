# C4 Context Diagram

## Описание

Система представляет собой Confluence плагин для блокировки доступа к контенту. Внешняя система создаёт записи о блокировке через REST API, плагин автоматически определяет страницу или вложение по номеру документа и сохраняет информацию в базе. При попытке доступа пользователя к заблокированному контенту плагин возвращает 403 или показывает баннер.

## Внешние акторы

| Актор | Описание | Роль |
|-------|----------|------|
| External System | Внешняя система (например, система управления документами) | Отправляет запросы на создание блокировок |
| Confluence API | Confluence Content API | Предоставляет информацию о страницах и вложениях |
| User | Пользователь Confluence | Просматривает страницы и скачивает вложения |
| Kaiten API | Система для создания задач | Принимает карточки для работы с блокировками |

## Взаимодействия

| Откуда | Куда | Описание |
|--------|------|----------|
| External System | Content Blocking Plugin | Отправляет POST /file-records с данными о документе |
| Content Blocking Plugin | Confluence API | Запрашивает информацию о странице/вложении по ID |
| Content Blocking Plugin | Kaiten API | Создаёт задачу при блокировке |
| User | Content Blocking Plugin | Запрашивает страницу или скачивает вложение |
| Content Blocking Plugin | User | Возвращает страницу с баннером или 403 для заблокированного контента |

## Диаграмма

```mermaid
C4Context
    title Content Blocking Plugin Context

    Person(user, "User", "Пользователь Confluence")
    System_Ext(external_system, "External System", "Система управления документами")
    System_Ext(confluence_api, "Confluence API", "Content API для поиска страниц и вложений")
    System_Ext(kaiten_api, "Kaiten API", "Система для создания задач")

    System(plugin, "Content Blocking Plugin", "Confluence плагин для блокировки контента")

    Rel(external_system, plugin, "POST /file-records", "JSON с documentNumber")
    Rel(plugin, confluence_api, "GET /content/{id}", "Поиск страницы/вложения")
    Rel(plugin, kaiten_api, "POST /cards", "Создание задачи")
    Rel(user, plugin, "GET /pages/{pageId}", "Просмотр страницы")
    Rel(user, plugin, "GET /download/attachments/{id}", "Скачивание вложения")
    Rel(plugin, user, "200 OK / 403 Forbidden / Баннер", "Результат")
```

## Изменения

В текущем контексте нет изменений — система работает с теми же внешними акторами, но изменилась внутренняя логика определения контента.
