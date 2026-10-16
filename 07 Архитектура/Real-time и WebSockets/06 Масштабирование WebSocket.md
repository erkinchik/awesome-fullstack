---
status: 🔴 не начал
---
# Масштабирование WebSocket

> [!core] Одной фразой
> Каждый клиент подключён к одному конкретному серверу, поэтому при нескольких серверах событие нужно доставить туда, где сидит адресат. Обычно для этого серверы обмениваются событиями через [[10 Pub-Sub и Streams|Redis Pub/Sub]].

## Как работает

Две отдельные проблемы:

1. **Рассылка между серверами.** Пользователь A подключён к серверу 1, пользователь B — к серверу 2. Сервер 1 не знает про сокет B. Решение — общая шина: каждый сервер публикует событие в Redis и подписан на него, а потом рассылает его своим локальным сокетам.
2. **Sticky sessions.** Long polling — это много отдельных HTTP-запросов одной сессии. Если балансировщик отправит их на разные серверы, второй сервер не знает сессию и вернёт `400`. Поэтому для Socket.IO с polling нужна привязка клиента к серверу: `ip_hash`, cookie или хэш по session ID.

Если разрешить только транспорт `websocket`, соединение одно и долгое, и sticky sessions не нужны. Но тогда нет fallback на long polling.

Ещё один момент: соединения держат память и файловые дескрипторы. Ограничение — число одновременных соединений на сервер, а не RPS.

## Пример: Redis adapter в NestJS

```ts
export class RedisIoAdapter extends IoAdapter {
  private adapterConstructor: ReturnType<typeof createAdapter>;

  async connectToRedis(): Promise<void> {
    const pubClient = createClient({ url: process.env.REDIS_URL });
    const subClient = pubClient.duplicate();
    await Promise.all([pubClient.connect(), subClient.connect()]);
    this.adapterConstructor = createAdapter(pubClient, subClient);
  }

  createIOServer(port: number, options?: ServerOptions): Server {
    const server: Server = super.createIOServer(port, options);
    server.adapter(this.adapterConstructor);
    return server;
  }
}
// main.ts: await adapter.connectToRedis(); app.useWebSocketAdapter(adapter);
```

**Почему так:**
1. Нужны два клиента Redis: соединение в режиме подписки не может выполнять другие команды.
2. `io.to('room:1').emit(...)` отправляет событие локальным сокетам и публикует его в Redis. Остальные серверы получают его и рассылают своим клиентам из этой комнаты.
3. Код gateway не меняется: тот же `this.server.to(room).emit()` теперь работает на весь кластер.
4. Redis Pub/Sub не хранит сообщения. Если сервер на секунду отключился от Redis, его клиенты пропустят события. Для важных событий нужна отдельная гарантия доставки.

> [!interview] На собесе спросят
> - **«Зачем sticky sessions, если есть Redis adapter?»** Это разные задачи. Adapter передаёт события между серверами. Sticky sessions отправляют все HTTP-запросы одной polling-сессии на один сервер.
> - **«Как масштабировать без Socket.IO?»** Тот же паттерн вручную: каждый узел подписан на Redis-канал и рассылает событие своим сокетам. Или брокер (NATS, Kafka) вместо Redis.
> - **«Как переживать деплой?»** При рестарте все клиенты сервера переподключаются разом. Нужны случайная задержка (jitter) на клиенте и плавный rolling deploy.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Почему WebSocket нельзя просто поставить за балансировщик на несколько серверов?
> - Как работает Redis adapter Socket.IO?
> - Зачем sticky sessions, если есть Redis adapter?
> - Когда sticky sessions не нужны?
>
> Ответы — в [[Real-time и WebSockets — карточки|карточках]] (колода `arch/realtime`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[05 Аутентификация WebSocket\|Аутентификация]] | [[00 Real-time и WebSockets\|Real-time]] | [[07 Надёжность WebSocket-соединения\|Надёжность соединения]] |

**Подробно в справочнике:**
- [[rest-api#Load Balancing Strategies|Load Balancing Strategies]]

**Подробно в документации:**
- [Socket.IO — Using multiple nodes](https://socket.io/docs/v4/using-multiple-nodes/)
- [Socket.IO — Redis adapter](https://socket.io/docs/v4/redis-adapter/)

**Связанные темы:**
- [[04 Балансировка нагрузки|Балансировка нагрузки]]
- [[10 Pub-Sub и Streams|Redis Pub/Sub и Streams]]
