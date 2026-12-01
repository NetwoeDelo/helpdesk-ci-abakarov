# Helpdesk CI

Учебный IT-сервис регистрации заявок в техническую поддержку с расчётом срока реакции (SLA) по приоритету (`low` — 480 мин, `medium` — 240 мин, `high` — 60 мин, `critical` — 15 мин).

* **Студент:** Абакаров Магомед Шарапудинович
* **Группа:** 3Р2
* **Репозиторий:** https://github.com/NetwoeDelo/helpdesk-ci-abakarov

## Назначение и пример IT-проблемы
Сервис принимает заявки через REST API (`POST /tickets`), сохраняет их в PostgreSQL и возвращает список заявок (`GET /tickets`), а также проверяет состояние базы (`GET /health`). Пример регистрируемой IT-проблемы: *«Git server unavailable»* с приоритетом `critical` (срок реакции 15 минут).

## Локальные проверки и запуск
```bash
npm ci
npm run lint
npm test
docker compose -f compose.test.yaml up -d --wait
DB_NAME=helpdesk_test DB_PORT=55432 npm run test:integration
docker compose -f compose.test.yaml down

docker compose up -d --build --wait
curl -f http://localhost:3000/health
curl -f -H "Content-Type: application/json" -d '{"title":"Git server unavailable","priority":"critical"}' http://localhost:3000/tickets
curl -f http://localhost:3000/tickets
docker compose down
```

## Архитектура конвейера (CI, Delivery, Deployment)
* **Continuous Integration (CI):** при каждом `push` и `pull_request` в ветки `main` и `develop` запускается ESLint (`lint`), 8 юнит-тестов и 4 интеграционных теста с настоящим контейнером PostgreSQL (`test`).
* **Continuous Delivery (CD):** только после успешного слияния в ветку `main` задача `build-and-push` собирает Docker-образ и публикует его в GitHub Container Registry (`ghcr.io`) с тегами полного SHA коммита и `latest`. В PR и в ветке `develop` публикация пропускается (`skipped`).
* **Continuous Deployment:** автоматический деплой в продакшен не выполняется; доставленный артефакт проверяется вручную запуском скачанного из GHCR образа с флагом `--no-build`.

## Ссылки на PR, запуски Actions и артефакты релиза 1.0.0
* **PR #1 (`feature/pipeline` -> `develop`):** https://github.com/NetwoeDelo/helpdesk-ci-abakarov/pull/1
* **PR #2 (`feature/critical-priority` -> `develop`):** https://github.com/NetwoeDelo/helpdesk-ci-abakarov/pull/2
* **PR #3 (`release/1.0.0` -> `main`):** https://github.com/NetwoeDelo/helpdesk-ci-abakarov/pull/3
* **PR #4 (`release/1.0.0` -> `develop`):** https://github.com/NetwoeDelo/helpdesk-ci-abakarov/pull/4
* **Красный запуск Actions (упавший тест на `critical`):** https://github.com/NetwoeDelo/helpdesk-ci-abakarov/actions/runs/46711869357
* **Зелёный запуск Actions (успешные 8 unit + 4 integration тестов):** https://github.com/NetwoeDelo/helpdesk-ci-abakarov/actions/runs/46712307002
* **Пакет GHCR:** ghcr.io/netwoedelo/helpdesk-ci-abakarov
* **Полный SHA релизного коммита в `main`:** (указан в Git-теге `v1.0.0` и в теге образа GHCR после слияния PR #3)

## Проверка опубликованного образа из GHCR
```bash
export APP_IMAGE="ghcr.io/netwoedelo/helpdesk-ci-abakarov:<ПОЛНЫЙ_SHA>"
docker compose pull app
docker compose up -d --no-build --wait
docker compose images
curl -f http://localhost:3000/health
curl -f -H "Content-Type: application/json" -d '{"title":"Git server unavailable","priority":"critical"}' http://localhost:3000/tickets
curl -f http://localhost:3000/tickets
docker compose down
unset APP_IMAGE
```
