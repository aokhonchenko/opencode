# Критерии завершения: Этап 5 — Тестирование

## Функциональные критерии

| # | Критерий | Как проверить |
|---|----------|---------------|
| 1 | Все unit тесты проходят (mvn test) | Запустить mvn test |
| 2 | Покрытие тестами >= 80% для новых методов | Запустить mvn test с coverage plugin |
| 3 | Postman тесты для API endpoint возвращают ожидаемые коды (201/204/400) | Manual test через Postman |
| 4 | Логика блокировки работает в running Confluence instance | Manual test в браузере |

## Нефункциональные критерии

| # | Критерий | Как проверить |
|---|----------|---------------|
| 1 | Тесты используют моки (Mockito) для ConfluenceService | Код ревью тестов |
| 2 | Тесты покрывают все сценарии (успех ошибка альтернативные потоки) | Проверить список тестов |

## Проходной порог

Минимальные критерии для перехода к следующему этапу:

- [ ] All unit tests passing (mvn test)
- [ ] Critical unit tests covered (extractContentIdFromDocumentNumber determineContentResultFor* create API)
- [ ] Manual API tests passing (Postman)

> Если критерии не выполнены — этап нужно доработать.
