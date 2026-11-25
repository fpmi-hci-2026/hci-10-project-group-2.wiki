На основе объектной модели (Диаграммы классов, разработанной в Лабораторной работе №3), спроектируем логическую и физическую модели базы данных. В качестве СУБД для проекта выбрана **PostgreSQL**.

---

## 1. Логическая модель данных

Логическая модель описывает сущности предметной области, их атрибуты, типы данных и связи между ними (в формате, аналогичном Рисунку 2).

| Сущность (Класс) | Таблица БД | Поле | С| Тип данных |
| :--- | :--- | :--- | :--- | :--- |
| **Пользователь** (и его наследники) | `users` | id | Уникальный идентификатор (PK) | UUID / SERIAL |
| | | имя | Имя пользователя (ФИО) | VARCHAR(255) |
| | | телефон | Номер телефона | VARCHAR(20) |
| | | email | Электронная почта | VARCHAR(255) |
| | | роль | Роль (passenger, admin, operator) | VARCHAR(50) |
| **Маршрут** | `routes` | id | Уникальный идентификатор (PK) | UUID / SERIAL |
| | | пунктОтправления | Город отправления | VARCHAR(255) |
| | | пунктНазначения | Город назначения | VARCHAR(255) |
| | | расстояние | Расстояние (км) | NUMERIC(10,2) |
| **Автобус** | `buses` | id | Уникальный идентификатор (PK) | UUID / SERIAL |
| | | номер | Гос. номер | VARCHAR(20) |
| | | модель | Модель автобуса | VARCHAR(100) |
| | | количествоМест | Общее число мест | INTEGER |
| **Место** | `seats` | id | Уникальный идентификатор (PK) | UUID / SERIAL |
| | | bus_id | Ссылка на автобус (FK) | UUID / INTEGER |
| | | номер | Номер места в салоне | INTEGER |
| | | тип | Тип места (окно и т.д.) | VARCHAR(50) |
| | | свободно | Статус (свободно/занято) | BOOLEAN |
| **Рейс** | `trips` | id | Уникальный идентификатор (PK) | UUID / SERIAL |
| | | route_id | Ссылка на маршрут (FK) | UUID / INTEGER |
| | | bus_id | Ссылка на автобус (FK) | UUID / INTEGER |
| | | датаВремяОтправления | Время отправления | TIMESTAMP |
| | | датаВремяПрибытия | Время прибытия | TIMESTAMP |
| | | статус | Статус рейса (Enum) | VARCHAR(50) |
| | | цена | Цена билета | NUMERIC(10,2) |
| **Заказ** | `orders` | id | Уникальный идентификатор (PK) | UUID / SERIAL |
| | | user_id | Ссылка на пользователя (FK) | UUID / INTEGER |
| | | датаСоздания | Дата заказа | TIMESTAMP |
| | | сумма | Общая сумма | NUMERIC(10,2) |
| | | статус | Статус заказа (Enum) | VARCHAR(50) |
| **Билет** | `tickets` | id | Уникальный идентификатор (PK) | UUID / SERIAL |
| | | order_id | Ссылка на заказ (FK) | UUID / INTEGER |
| | | trip_id | Ссылка на рейс (FK) | UUID / INTEGER |
| | | seat_id | Ссылка на место (FK) | UUID / INTEGER |
| | | qrКод | Уникальный QR-код | VARCHAR(255) |
| | | статус | Статус билета (Enum) | VARCHAR(50) |
| **Платёж** | `payments` | id | Уникальный идентификатор (PK) | UUID / SERIAL |
| | | order_id | Ссылка на заказ (FK) | UUID / INTEGER |
| | | сумма | Сумма платежа | NUMERIC(10,2) |
| | | метод | Метод оплаты (Enum) | VARCHAR(50) |
| | | статус | Статус платежа (Enum) | VARCHAR(50) |
| **Возврат** | `refunds` | id | Уникальный идентификатор (PK) | UUID / SERIAL |
| | | payment_id | Ссылка на платёж (FK) | UUID / INTEGER |
| | | сумма | Сумма возврата | NUMERIC(10,2) |
| | | комиссия | Комиссия | NUMERIC(10,2) |
| | | статус | Статус возврата (Enum) | VARCHAR(50) |
| **Уведомление** | `notifications` | id | Уникальный идентификатор (PK) | UUID / SERIAL |
| | | user_id | Ссылка на получателя (FK) | UUID / INTEGER |
| | | trip_id | Ссылка на рейс (FK) | UUID / INTEGER |
| | | тип | Тип уведомления | VARCHAR(50) |
| | | текст | Текст сообщения | TEXT |
| | | датаОтправки | Дата отправки | TIMESTAMP |

---

## 2. Физическая модель данных (ER-диаграмма)

[Ссылка на диаграмму mermaid](https://mermaid.live/edit#pako:eNqlVtFOGkEU_ZXJPNkECYsgsG9WMSGmaBAf2pCQkR1l0p2d7eys0YIJalMf-uCvGKOWVMVfuPNHzbIsCowWUh4gM3fPveeee3KXDm4Jh2IbU7nByKEkvCEbHkII7e2Wa7uo211eFh20XduITjZqYBjoHzDQPXiEB30Fd_ocLVl29UMDG5HV7Xpls7K-Vq9sV0cJnmEAD_pCX8K1CV7b3quXx_h6rbIT4_QZPMAd3OqLISpKMw39uLdrQsKN_hVXhaeYsj7TVwie4PrdDLvltfq49gBu4U734B76s5yT35FOCYPK-lZ5zgyvkN0u2ln7_KlcrSeKwzM8wLW-hD7cxKING1iybOtVijFoWL6LauXNverGKEcfnqCvf0If-ro3knDJsjPptGXoI9bO0AYM9Dk8wUCfRU3EMv6Z7iXWzYT-DdcRD3g0j36irNk5ugcDuIfb2QST9uskx-jDPIWYg3a2Xl8eEdlqE4k8wqnp3m8LzxignDDXFJDCHQNOp-w8Px8h2SHzmr5gnjLFHRoo5hHFhOGhA1cQhRwWKOK1ZsnE9l5Am5DvU2mKcOFQdzqPEoq4zYASFcyUjk3x79LR5X4YNJmDNmcCUerm26SGYXXiT4xtXwiXEg-xoEmOCHPJvmFKsfPmYydFqKiZn5G4YpwGinAfOdQnUoWSNqM78zNESnZE3Jknxj0qosLgdcShLcaJi3zJDCMfLZb5WgsDKt9roCUpUdRpEmUiEI-fcBGanTtJ_UX70YaYj6KQjonj0H6S-e_4ZiaS8Pomm9FbcAHK41X7X5wT3d5WjFPVFs4CxJKdPx8vn5xw6qlFmCWRluCcBQET3gLsJlf6_1jy7XEnFKbXgKLHavhldnYQ6fBi6xFlnMKHkjnYVjKkKcyp5CQ64k4UbWDVppw2cPRyktQJj5cdIr8ut4QrZAM3vFOcwj7xvgjBkxRShIdtbB8QN6ApHPoOUXT0z2t8K6nnULkeSY9tK5cbJsF2Bx9ju5RPZ3LF4spqzipZ-Uwmn8In2M5l0vl8qZgrZVdWrUKhlMmdpvD3YVkrnS1ks_lMIVvIrOaLWat0-hfbnknR)

---

## 3. SQL-скрипт для создания физической модели (PostgreSQL)

[Скачать sql-скрипт](https://github.com/fpmi-hci-2026/hci-10-project-group-2/tree/main/database/schema.sql)