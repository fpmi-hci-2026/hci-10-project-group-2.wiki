# Инфраструктура и CI/CD

## 1. Репозитории и ветки

| Репозиторий | Назначение |
|---|---|
| [hci-10-backend-api-group-2](https://github.com/fpmi-hci-2026/hci-10-backend-api-group-2) | Backend API (FastAPI), MCP-сервер, CI/CD |
| [hci-10-frontend-group-2](https://github.com/fpmi-hci-2026/hci-10-frontend-group-2) | Веб-интерфейс (React / Next.js) |
| [hci-10-mobile-group-2](https://github.com/fpmi-hci-2026/hci-10-mobile-group-2) | Мобильное приложение |

Ветки в каждом репозитории:
- `production` — релизная версия, из неё выполняется деплой;
- `development` — тестовая версия, куда вливаются изменения.

Правила работы:
1. Прямой push в `production` запрещён.
2. Новая функциональность создаётся в отдельной ветке от `development` и вливается через Pull Request.
3. Pull Request проверяет другой участник команды (review).
4. В `production` изменения попадают только из `development` после успешного прохождения CI.

## 2. Управление проектом

Используется GitHub Projects (колонки To do, In progress, To check, Done). Каждая задача оформлена как issue. Готовая задача переходит в To check, её проверяет другой участник, затем она переносится в Done. Для коммуникации используется Telegram.

### План работ

| № | Задача | Исполнитель |
|---|---|---|
| 1 | Создать ветки development/production в трёх репозиториях | Даниил Жерносек |
| 2 | Каркас backend на FastAPI, эндпоинт /health, тесты | Даниил Пальчик |
| 3 | Физическая схема PostgreSQL (.sql) | Лена Чиж |
| 4 | Dockerfile и docker-compose (backend, db) | Даниил Пальчик |
| 5 | GitHub Actions: тесты, Swagger, сборка Docker | Даниил Жерносек |
| 6 | SonarCloud и Quality Gate | Лена Чиж |
| 7 | Деплой backend на Render | Даниил Пальчик |
| 8 | MCP-сервер, тесты, README | Даниил Жерносек |
| 9 | Hello World для веба и мобильного приложения | Лена Чиж |
| 10 | Wiki, GitHub Pages, диаграммы PlantUML | Лена Чиж |
| 11 | Отчёт о вкладе участников | все |

## 3. Архитектура контейнеров

```plantuml
@startuml
title KVITOK - Docker-инфраструктура
actor Dev
node "GitHub" {
  component "backend repo" as BR
  component "frontend repo" as FR
  component "mobile repo" as MR
  component "GitHub Actions" as GA
}
cloud "SonarCloud" as SC
cloud "Render" as RN
node "docker-compose (local)" {
  component "backend (FastAPI)" as API
  component "web (Next.js)" as WEB
  database "PostgreSQL" as DB
  component "mcp-server" as MCP
  component "SonarQube (local)" as SQ
}
Dev --> BR : push
BR --> GA
GA --> SC : analysis
GA --> RN : deploy hook
WEB --> API : REST
API --> DB
MCP --> API : tools
Dev --> WEB
@enduml
```

![Описание](https://github.com/fpmi-hci-2026/hci-10-project-group-2/blob/main/img/infra_diagram.png?raw=true)

| Контейнер | Образ / сборка | Порт | Назначение |
|---|---|---|---|
| db | postgres:16 | 5432 | База данных PostgreSQL |
| backend | ./backend (Dockerfile) | 8000 | REST API на FastAPI |
| mcp | ./mcp-server (Dockerfile) | stdio | MCP-сервер |
| sonarqube | sonarqube:community | 9000 | Локальная проверка качества (профиль `quality`) |

## 4. Локальный запуск

```bash
git clone [https://github.com/fpmi-hci-2026/hci-10-backend-api-group-2.git](https://github.com/fpmi-hci-2026/hci-10-backend-api-group-2.git)
cd hci-10-backend-api-group-2
docker compose up --build
# проверка:
curl http://localhost:8000/health
# {"status":"ok","message":"Hello, KVITOK!"}

# локальный SonarQube:
docker compose --profile quality up sonarqube
```

Hello World для каждого окружения:
- backend: `GET /health` возвращает `{"status":"ok","message":"Hello, KVITOK!"}`;
- веб: главная страница Next.js (`/`) с заголовком «Hello, KVITOK!» и кнопкой проверки `GET /health` у backend;
- мобильное приложение: стартовый экран `MainActivity` (Kotlin, Jetpack Compose) с текстом «Hello, KVITOK!».ан_.

## 5. CI/CD (GitHub Actions)

Файл: `.github/workflows/ci.yml`. Запускается при push в `development` и `production` и на Pull Request.

| Этап | Что выполняется |
|---|---|
| test | Установка зависимостей, `pytest` с покрытием |
| swagger | Генерация `openapi.json` из приложения, сохранение как артефакт |
| sonar | Анализ SonarCloud и проверка Quality Gate |
| docker | Сборка Docker-образа (только после успешного test) |
| deploy | Вызов Deploy Hook Render (только для ветки `production`) |

Сборка и деплой выполняются только после прохождения тестов и проверки качества кода.

Секреты репозитория: `SONAR_TOKEN`, `RENDER_DEPLOY_HOOK_URL`.

Скриншоты: _вставьте успешный запуск Actions._

## 6. Проверка качества кода

- Облачная версия: SonarCloud, подключена в CI как обязательный этап с Quality Gate.
- Локальная версия: SonarQube в Docker (`docker compose --profile quality up`).

Скриншоты: _вставьте отчёты SonarCloud и локального SonarQube._

## 7. Развёртывание на Render

Backend развёрнут на Render как Web Service из Dockerfile (сервис `kvitok-api`, ветка `production`, автодеплой после успешного CI). Порт задаётся переменной окружения `PORT`, которую Render передаёт контейнеру; `Dockerfile` её учитывает.

- Адрес сервиса: https://kvitok-api.onrender.com
- Проверка: https://kvitok-api.onrender.com/health, документация Swagger: https://kvitok-api.onrender.com/docs

Бесплатный тариф Render «засыпает» после простоя, поэтому первый запрос может занять около минуты.

Веб-приложение запускается локально (`docker compose up`, порт 3000).

## 8. Связанные страницы

- [MCP-сервер KVITOK](MCP-сервер-KVITOK)
- [API проекта KVITOK](API-проекта-KVITOK)
- [Архитектура и данные](Архитектура-и-данные)