# MCP-сервер KVITOK

## 1. Назначение

MCP-сервер (Model Context Protocol) позволяет AI-ассистенту работать с системой KVITOK: искать рейсы, смотреть схему мест, оформлять и оплачивать заказы, рассчитывать и оформлять возврат, проверять QR-билеты. Сервер повторяет логику REST API проекта (см. [API проекта KVITOK](API-проекта-KVITOK)), но предоставляет её в виде инструментов, ресурсов и шаблонов промптов для LLM.

Реализован MVP на Python с использованием официального MCP Python SDK (FastMCP). В качестве mock-базы данных используется SQLite, которая создаётся и заполняется тестовыми данными при первом запуске. Данные учебные и не являются реальными предложениями перевозчиков.

## 2. Сущности системы

| Сущность | Таблица | Описание |
|---|---|---|
| Пользователь | users | Учётная запись с ролью: passenger, admin, controller |
| Станция | stations | Город и автовокзал |
| Рейс | trips | Маршрут, время отправления, перевозчик, цена, статус |
| Место | seats | Место на рейсе: free, reserved, sold |
| Заказ | orders | Заказ пассажира: created, paid |
| Билет | tickets | Электронный билет с QR-кодом: valid, used, refunded |
| Возврат | refunds | Сумма и время возврата |
| Журнал действий | audit_log | Запись каждого действия агента: время, актор, действие, аргументы, результат |

## 3. MCP Tools (действия агента)

| Tool | Соответствует API | Параметры | Валидация и ошибки |
|---|---|---|---|
| search_trips | GET /trips | from_city, to_city, date (YYYY-MM-DD), max_price, carrier | Обязательны from, to, date |
| get_seat_map | GET /trips/{id}/seats | trip_id | Рейс должен существовать |
| create_order | POST /orders | user_id, trip_id, seat_id | 409 — место занято; 400 — рейс уже отправился; 404 — рейс или место не найдены |
| pay_order | POST /orders/{id}/payment | order_id, user_id | 409 — заказ уже обработан; оплата в моке всегда успешна, выдаётся QR |
| get_refund_quote | GET /tickets/{id}/refund | ticket_id | 409 — билет использован или уже возвращён, либо рейс ушёл |
| request_refund | POST /tickets/{id}/refund | ticket_id, user_id, confirmed | Требует confirmed=true после показа суммы пользователю |
| validate_ticket | POST /tickets/validate | qr, controller_id | 403 — нужна роль controller; 409 — билет недействителен |

### Примеры JSON-схем

```json
{
  "name": "create_order",
  "description": "Создать заказ с выбранным местом",
  "inputSchema": {
    "type": "object",
    "required": ["user_id", "trip_id", "seat_id"],
    "properties": {
      "user_id": {"type": "integer"},
      "trip_id": {"type": "integer"},
      "seat_id": {"type": "integer"}
    }
  }
}
```

```json
{
  "name": "search_trips",
  "inputSchema": {
    "type": "object",
    "required": ["from_city", "to_city", "date"],
    "properties": {
      "from_city": {"type": "string"},
      "to_city": {"type": "string"},
      "date": {"type": "string", "format": "date"},
      "max_price": {"type": "number"},
      "carrier": {"type": "string"}
    }
  }
}
```

```json
{
  "name": "request_refund",
  "inputSchema": {
    "type": "object",
    "required": ["ticket_id", "user_id", "confirmed"],
    "properties": {
      "ticket_id": {"type": "integer"},
      "user_id": {"type": "integer"},
      "confirmed": {"type": "boolean"}
    }
  }
}
```

Остальные схемы генерируются SDK автоматически из аннотаций типов в `server.py`.

## 4. MCP Resources (данные для чтения)

| URI | Содержимое |
|---|---|
| stations://list | Список станций |
| trips://{trip_id} | Данные рейса |
| orders://user/{user_id}/recent | Последние заказы пользователя |
| tickets://user/{user_id} | Билеты пользователя |
| refund-policy://rules | Правила возврата |

Ресурс `orders://user/{id}/recent` позволяет ассистенту ответить на вопрос о статусе заказа, а идентификаторы для tools агент берёт из прочитанных данных.

## 5. MCP Prompts (шаблоны сценариев)

- **refund_calculation(ticket_id)**: ассистент читает `refund-policy://rules`, вызывает `get_refund_quote`, объясняет сумму и процент, спрашивает подтверждение и только после явного «да» вызывает `request_refund` с `confirmed=true`.
- **book_trip(from_city, to_city, date)**: ассистент ищет рейсы, показывает лучшие варианты по цене и времени, выводит свободные места, создаёт заказ и оплачивает его только после подтверждения.

## 6. Особенности и безопасность

- Валидация на стороне сервера: занятое место (409), возврат использованного билета, возврат после отправления рейса.
- Проверка QR доступна только роли controller.
- Возврат невозможен без явного подтверждения пользователя (`confirmed=true`).
- Каждое действие агента записывается в таблицу `audit_log`.
- Данные банковских карт агенту не передаются.
- Правила возврата (100% за 24 ч и более, 50% от 3 до 24 ч, 0% менее 3 ч) и тестовые пользователи — учебный мок.

## 7. Запуск

```bash
cd mcp-server
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
pytest                           # тесты бизнес-логики
mcp dev server.py                # MCP Inspector
```

Подключение к Claude Desktop или Cursor:

```json
{
  "mcpServers": {
    "kvitok": {
      "command": "python",
      "args": ["/абсолютный/путь/mcp-server/server.py"]
    }
  }
}
```

## 8. Примеры запросов пользователя

| Запрос | Что делает ассистент |
|---|---|
| «Найди рейсы Минск — Брест на завтра дешевле 30 BYN» | search_trips |
| «Покажи свободные места на рейсе 1 и забронируй 3-е» | get_seat_map, create_order |
| «Оплати заказ 1» | pay_order |
| «Верни билет 1» | prompt refund_calculation: правила, расчёт суммы, подтверждение, request_refund |
| «Какие у меня последние заказы?» | ресурс orders://user/1/recent |
| «Проверь билет QR-ABC123» (контролёр) | validate_ticket |

## 9. Тестирование

Автотесты (`pytest`) проверяют полный сценарий «заказ — оплата — возврат», конфликт мест (409), проверку роли контролёра (403), повторную проверку билета (409) и запрет возврата использованного билета.
Ручная проверка выполняется через MCP Inspector (`mcp dev server.py`).

Скриншоты: _вставьте скриншоты Inspector с вызовами инструментов и чтением ресурсов._

## 10. Ссылки

- Репозиторий: https://github.com/fpmi-hci-2026/hci-10-backend-api-group-2 (папка `mcp-server/`)
- [API проекта KVITOK](API-проекта-KVITOK)
- [OpenAPI-спецификация и mock-сервер KVITOK](OpenAPI‐спецификация-и-mock‐сервер-KVITOK)