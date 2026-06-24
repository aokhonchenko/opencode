# Gotchas: Sequence-диаграммы

| Ошибка | Решение | Пример |
|--------|---------|--------|
| `-->>:` без участника | `note over [участник]: Текст` | `note over Service: Ошибка` |
| Сообщение «в никуда» | Создать участника | `participant User` |
| Ошибка «Expecting '+', '-', 'ACTOR', got 'TXT'» | Проверить стрелки | `Service-->>User: Message` |
| «Trying to inactivate an inactive participant» | Один `deactivate` на один `activate` | Не дублировать `deactivate` |
| Двойная деактивация | Проверить стек активностей | `activate` → `deactivate` = 1:1 |
| `A->>A` без активности | Не оборачивать в activate/deactivate | `A->>A` уже активен |
| Многострочные данные в сообщении | Использовать `note` | `note right of User: {...}` |
| «Expecting 'SOLID_OPEN_ARROW', ... got 'TXT'» | Убрать переносы строк из стрелки | `Message{data}` в одну строку |

**Кратко:**
- Нельзя: стрелка без участника (`-->>:`)
- Можно: `note over [участник]: Текст`
- Можно: создать участника и направить стрелку ему
- Один `activate` = один `deactivate`
- Не дублировать деактивацию
- `A->>A` уже активен, не нужен activate/deactivate
