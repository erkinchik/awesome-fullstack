---
status: 🔴 не начал
---
# Graceful shutdown

> [!core] Одной фразой
> При остановке сервис перестаёт принимать новые запросы, дожидается текущих, закрывает соединения с базой и очередями и только потом выходит.

## Как работает

Docker, Kubernetes и PM2 останавливают процесс сигналом **SIGTERM**. Если процесс не завершился за отведённое время (в Kubernetes по умолчанию 30 секунд), приходит **SIGKILL**, который перехватить нельзя.

Порядок действий на SIGTERM:
1. Перестать принимать новые соединения: `server.close()`. В Kubernetes перед этим readiness-проба начинает отвечать ошибкой, чтобы балансировщик убрал под.
2. Дождаться текущих запросов. `server.close(cb)` вызовет `cb`, когда закроется последнее соединение.
3. Закрыть idle keep-alive соединения: `server.closeIdleConnections()`. Иначе они держат сервер открытым (см. [[04 TCP handshake и keep-alive|keep-alive]]).
4. Остановить воркеры очередей, закрыть пул базы, Redis, брокер.
5. Выйти: `process.exit(0)`.
6. Страховка: таймер, который через N секунд завершит процесс принудительно с кодом 1. У таймера вызывают `unref()`, чтобы он сам не держал процесс.

**Ловушка в Docker:** если в `CMD` стоит `npm start` или shell-форма, сигнал получает `npm` или `sh`, а не Node. Нужна exec-форма `CMD ["node", "dist/main.js"]` или init-процесс (`tini`, `--init`).

## Пример

```js
const server = http.createServer((_req, res) => {
  setTimeout(() => res.end('ok'), 500); // slow request
});
server.listen(3000);

let shuttingDown = false;
async function shutdown(signal) {
  if (shuttingDown) return;
  shuttingDown = true;
  console.log(`${signal} received, closing server`);
  const force = setTimeout(() => process.exit(1), 10_000).unref();
  server.close(async () => {
    console.log('in-flight requests finished');
    await db.end();
    clearTimeout(force);
    process.exit(0);
  });
  server.closeIdleConnections();
}
process.on('SIGTERM', shutdown);
process.on('SIGINT', shutdown);
// SIGTERM received, closing server
// (client still gets "ok")
// in-flight requests finished
```

**Почему так:**
1. SIGTERM пришёл, пока запрос ещё обрабатывался (500 мс).
2. `server.close` не обрывает его: клиент получает `ok`, и только потом вызывается callback.
3. Флаг `shuttingDown` защищает от повторного сигнала, а таймер — от зависшего соединения.

> [!interview] На собесе спросят
> - **«Что будет без graceful shutdown?»** При каждом деплое запросы обрываются на середине, транзакции и задачи из очереди прерываются.
> - **«Почему процесс в Docker не реагирует на `docker stop` и умирает через 10 секунд?»** Node запущен через `npm` или shell и не получает SIGTERM. Либо обработчик SIGTERM не закрыл соединения, и процесс не может выйти.
> - **«Чем SIGTERM отличается от SIGKILL?»** SIGTERM можно перехватить и корректно завершиться. SIGKILL убивает процесс сразу, обработать его нельзя.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Какие шаги нужны для graceful shutdown?
> - Чем SIGTERM отличается от SIGKILL?
> - Зачем принудительный таймер при остановке?
> - Почему Node в Docker может не получить SIGTERM?
>
> Ответы — в [[Node.js — карточки|карточках]] (колода `nodejs`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[12 EventEmitter и событие error\|EventEmitter]] | [[00 Node.js\|Node.js]] | [[14 Утечки памяти в Node.js\|Утечки памяти]] |

**Подробно в справочнике:**
- [[nodejs#Async Error Handling|Async Error Handling]]
- [[nodejs#PM2 — Keeping Applications Alive|PM2 — Keeping Applications Alive]]
