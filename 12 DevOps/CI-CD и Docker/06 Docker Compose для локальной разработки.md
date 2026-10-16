---
status: 🔴 не начал
---
# Docker Compose для локальной разработки

> [!core] Одной фразой
> Docker Compose описывает в одном YAML-файле несколько контейнеров — API, базу, Redis — и поднимает их одной командой в общей сети. Это стандартный способ локальной разработки и интеграционных тестов.

## Как работает

- Каждый **service** — один контейнер: либо готовый образ (`image:`), либо сборка из Dockerfile (`build:`).
- Compose создаёт общую сеть, и сервисы находят друг друга **по имени сервиса**: из `api` база доступна как `db:5432`.
- **Named volumes** хранят данные между перезапусками.
- `depends_on` задаёт порядок запуска. По умолчанию он ждёт только **старта** контейнера, а не готовности. Чтобы ждать готовности, нужен `healthcheck` и `condition: service_healthy`.
- Поле `version:` в начале файла устарело, современный Compose его игнорирует.

## Пример

```yaml
# compose.yaml
services:
  api:
    build: .
    ports: ['3000:3000']
    environment:
      # "db" is the service name
      DATABASE_URL: postgresql://app:app@db:5432/app
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: app
      POSTGRES_DB: app
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ['CMD', 'pg_isready', '-U', 'app']
      interval: 5s
      retries: 5

volumes:
  pgdata:
```

```bash
docker compose up -d        # start everything in the background
docker compose logs -f api
docker compose down         # stop and remove containers, data stays
docker compose down -v      # also remove volumes: the database is gone
```

**Почему так:**
1. `api` обращается к базе по адресу `db`, а не `localhost`: внутри контейнера `localhost` — это сам контейнер.
2. Без `condition: service_healthy` API может стартовать раньше, чем Postgres начнёт принимать соединения, и упасть на первом запросе.
3. Данные базы лежат в volume `pgdata`, поэтому `down` их не удаляет. `down -v` удаляет.

> [!interview] На собесе спросят
> - **«`depends_on` гарантирует, что база готова?»** Нет, только что контейнер запущен. Готовность — через `healthcheck` и `condition: service_healthy`, а в коде — повторные попытки подключения.
> - **«Почему из контейнера не работает `localhost:5432`?»** У каждого контейнера свой сетевой namespace. Обращаться нужно по имени сервиса.
> - **«Compose подходит для production?»** Для одного сервера и простого проекта — да. Для нескольких машин, автомасштабирования и rolling-обновлений нужен оркестратор: Kubernetes, ECS.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Для чего нужен Docker Compose?
> - Как сервисы в Compose находят друг друга?
> - Гарантирует ли `depends_on`, что база готова принимать соединения?
> - Чем `docker compose down` отличается от `down -v`?
>
> Ответы — в [[CI-CD и Docker — карточки|карточках]] (колода `devops/cicd`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[05 Multi-stage сборка Docker\|Multi-stage]] | [[00 CI-CD и Docker\|CI/CD и Docker]] | [[07 Стратегии деплоя rolling blue-green canary\|Стратегии деплоя]] |

**Подробно в справочнике:**
- [[cicd#Docker Compose|Docker Compose]]
