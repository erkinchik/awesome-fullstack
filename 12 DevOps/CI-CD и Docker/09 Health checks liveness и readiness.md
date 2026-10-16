---
status: 🔴 не начал
---
# Health checks: liveness и readiness

> [!core] Одной фразой
> Health check — эндпоинт, по которому оркестратор или балансировщик понимает, жив ли сервис и можно ли слать ему трафик. Liveness отвечает «процесс не завис», readiness — «готов принимать запросы».

## Как работает

- **Liveness** — проверка «жив ли процесс». Провалилась несколько раз подряд — Kubernetes **перезапускает** контейнер.
- **Readiness** — проверка «готов ли принимать трафик». Провалилась — экземпляр **убирают из балансировки**, но не перезапускают. Вернулась в норму — трафик идёт снова.
- **Startup** — для медленного старта: пока она не прошла, liveness и readiness не проверяются.

Кто ещё смотрит на health checks:
- target group балансировщика AWS ALB — не шлёт трафик нездоровым экземплярам;
- Docker — инструкция `HEALTHCHECK` и `healthcheck` в Compose;
- rolling и blue-green деплой — не переключают трафик на версию, которая не прошла проверку.

## Пример

```ts
let shuttingDown = false;
process.on('SIGTERM', () => {
  shuttingDown = true; /* then graceful shutdown */
});

// liveness: the event loop responds, nothing else
app.get('/health/live', (_req, res) => res.json({ status: 'ok' }));

// readiness: dependencies are reachable and we are not shutting down
app.get('/health/ready', async (_req, res) => {
  if (shuttingDown)
    return res.status(503).json({ status: 'shutting down' });
  const dbOk = await db.ping().then(
    () => true,
    () => false,
  );
  res.status(dbOk ? 200 : 503).json({ db: dbOk });
});
```

**Почему так:**
1. Liveness не проверяет базу. Иначе при сбое базы Kubernetes начнёт перезапускать **все** экземпляры сервиса, хотя они ни в чём не виноваты, и восстановление станет только хуже.
2. Readiness проверяет базу: если она недоступна, экземпляр всё равно не сможет ответить, и трафик лучше направить на другие.
3. На SIGTERM readiness сразу отвечает 503, балансировщик убирает экземпляр, и текущие запросы спокойно завершаются (см. [[13 Graceful shutdown|Graceful shutdown]]).

> [!interview] На собесе спросят
> - **«Чем liveness отличается от readiness?»** Liveness провалилась — контейнер перезапускают. Readiness провалилась — экземпляр убирают из балансировки, но не трогают.
> - **«Почему liveness не должна проверять базу?»** Сбой базы — внешняя проблема. Перезапуск всех экземпляров её не решит, а вызовет каскадный отказ.
> - **«Что будет без readiness при деплое?»** Трафик пойдёт в экземпляр, который ещё прогревается или не подключился к базе, и пользователи получат ошибки.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем liveness отличается от readiness?
> - Почему liveness-проба не должна проверять базу данных?
> - Зачем readiness отвечать 503 после получения SIGTERM?
> - Кто, кроме Kubernetes, использует health checks?
>
> Ответы — в [[CI-CD и Docker — карточки|карточках]] (колода `devops/cicd`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[08 Переменные окружения и секреты\|Env и секреты]] | [[00 CI-CD и Docker\|CI/CD и Docker]] | — |

**Подробно в справочнике:**
- [[cicd#Monitoring and Alerting Basics|Monitoring and Alerting Basics]]

**Связанные темы:**
- [[13 Graceful shutdown|Graceful shutdown]]
