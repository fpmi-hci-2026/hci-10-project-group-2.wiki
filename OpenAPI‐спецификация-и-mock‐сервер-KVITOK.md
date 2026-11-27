

## 1. Ссылки

| Ресурс | Ссылка |
|---|---|
| OpenAPI-документация (Swagger Studio) | [kvitok-api 1.0.0](https://app.swaggerhub.com/apis/bsu-2fd/kvitok-api/1.0.0#/) |
| Mock-сервер | [https://virtserver.swaggerhub.com/bsu-2fd/kvitok-api/1.0.0](https://virtserver.swaggerhub.com/bsu-2fd/kvitok-api/1.0.0) |
| Файл спецификации | [kvitok-openapi.yaml](https://github.com/ORG/REPO/blob/main/docs/kvitok-openapi.yaml) |
| Страница API-маршрутов (задание 3) | [API-проекта](API-проекта) |

## 2. Описание спецификации

- Формат: OpenAPI 3.0, 24 операции, схемы запросов и ответов, примеры.
- Для POST и PUT описаны тела запросов (`requestBody`) с примерами.
- Для каждой операции перечислены HTTP-статусы: `200`, `201`, `400`, `401`, `403`, `404`, `409` (например, место уже занято), `500`.
- Спецификация загружена в Swagger Studio, к ней подключена интеграция **API Auto Mocking**.

## 3. Mock-сервер

Mock создаётся автоматически по примерам из спецификации и обновляется при каждом её сохранении. Он возвращает ответ с наименьшим кодом из описанных у операции, поэтому ошибочные статусы (`400`, `401`, `409`) на нём не воспроизводятся и документируются в спецификации. Бизнес-логику mock не выполняет.

Пример запроса:

```bash
curl -X GET "[https://virtserver.swaggerhub.com/bsu-2fd/kvitok-api/1.0.0/trips](https://virtserver.swaggerhub.com/bsu-2fd/kvitok-api/1.0.0/trips)"
```

## 4. Тестирование

Запросы выполнены через **Try it out** в Swagger Studio на адрес mock-сервера.

| № | Запрос | Описание | Статус | Результат |
|---|---|---|---|---|
| 1 | `GET /trips` | Поиск рейсов | 200 | Вернулся список рейсов |
| 2 | `GET /trips/{id}/seats` | Схема мест | 200 | Вернулась схема мест |
| 3 | `POST /orders` | Создание заказа | 201 | Заказ создан |
| 4 | `POST /orders/{id}/payment` | Оплата заказа | 200 | Оплата принята |
| 5 | `GET /tickets/{id}/refund` | Условия возврата | 200 | Вернулись условия возврата |
| 6 | `POST /tickets/validate` | Проверка билета | 200 | Билет проверен |

### 4.1 `GET /trips`
![GET /trips](https://github.com/fpmi-hci-2026/hci-10-project-group-2/blob/main/img/get_trip.png?raw=true)

### 4.2 `GET /trips/{id}/seats`
![GET /trips/{id}/seats](https://github.com/fpmi-hci-2026/hci-10-project-group-2/blob/main/img/get_tid_seats.png?raw=true)

### 4.3 `POST /orders`
![POST /orders](https://github.com/fpmi-hci-2026/hci-10-project-group-2/blob/main/img/post_orders.png?raw=true)

### 4.4 `POST /orders/{id}/payment`
![POST /orders/{id}/payment](https://github.com/fpmi-hci-2026/hci-10-project-group-2/blob/main/img/post_orders_id.png?raw=true)

### 4.5 `GET /tickets/{id}/refund`
![GET /tickets/{id}/refund](https://github.com/fpmi-hci-2026/hci-10-project-group-2/blob/main/img/get_tickets_refund.png?raw=true)

### 4.6 `POST /tickets/validate`
![POST /tickets/validate](https://github.com/fpmi-hci-2026/hci-10-project-group-2/blob/main/img/post_tickets_validate.png?raw=true)


## 5. Вывод

Спецификация KVITOK описана в OpenAPI, подключён mock-сервер, шесть ключевых запросов выполнены успешно.