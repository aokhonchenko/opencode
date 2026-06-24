# План тестирования: Этап 4 — Обновление фильтров

## Unit тесты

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

## Integration тесты

| # | Сценарий | Задачи | Что проверяем |
|---|----------|--------|---------------|
| 1 | Download blocked attachment | #1 | Response: 403 Forbidden |
| 2 | Download attachment on blocked page | #1 | Response: 403 Forbidden |
| 3 | Download non-blocked attachment | #1 | Response: 200 OK (file content) |
| 4 | View blocked page | #2 #3 | Response: HTML with banner instead of content |
| 5 | View page with blocked attachments | #2 #4 | Response: HTML with banner at top |
| 6 | View non-blocked page | #2 | Response: Original HTML (no banner) |

## E2E тесты (если применимо)

| # | Сценарий | Задачи | Шаги |
|---|----------|--------|------|
| 1 | Full blocking flow (attachment) | #1 | Create record (attachment) download verify 403 |
| 2 | Full blocking flow (page) | #2 | Create record (page) verify view blocked |
| 3 | Banner rendering | #3-4 | View page verify banner content styling |

## Покрытие

| Задачи | Covered | Uncovered |
|--------|---------|-----------|
| 1-4 (P0) | 4 | 0 |
| 5-9 (P1) | 5 | 0 |
| 10-11 (P2) | 2 | 0 |

## Стратегия запуска

- Unit тесты: mvn test -Dtest=AttachmentBlacklistFilterTest ConfidenceServletListenerTest
- Integration тесты: mvn test с servlet test runner
- Manual E2E: atlas-run + browser test (localhost:1990/confluence)
- Запуск перед следующими этапами: mvn test (all tests)
