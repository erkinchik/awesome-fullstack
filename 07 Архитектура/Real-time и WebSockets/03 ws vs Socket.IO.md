---
status: 🔴 не начал
---
# ws vs Socket.IO

> [!core] Одной фразой
> `ws` — тонкая реализация протокола WebSocket для Node.js. Socket.IO — отдельный протокол поверх WebSocket и long polling с комнатами, подтверждениями и автоматическим переподключением.

## Как работает

**`ws`** даёт голые сообщения. Всё остальное пишешь сам: формат сообщений, heartbeat, комнаты, рассылку, переподключение на клиенте. Зато к серверу подключается любой клиент — браузерный `WebSocket`, мобильное приложение, другой язык.

**Socket.IO** добавляет поверх транспорта:
- **события** с именами (`emit('chat:message', data)`) вместо голых строк;
- **acknowledgements** — ответ на конкретное сообщение через callback, можно с таймаутом;
- **rooms** — группы сокетов на сервере, например `order:42`. В комнату добавляет только сервер (`socket.join`);
- **namespaces** — логические каналы (`/admin`, `/chat`) на одном соединении, у каждого свои middleware;
- **fallback** на HTTP long polling, heartbeat, автоматическое переподключение и буфер сообщений на клиенте, пока нет связи.

Главное: **Socket.IO — это не WebSocket.** Каждый пакет содержит служебные данные протокола Socket.IO. Обычный `new WebSocket()` к серверу Socket.IO не подключится, нужен клиент `socket.io-client`.

## Пример: одна и та же рассылка

```ts
// ws: broadcast to a "room" — you track membership yourself
const rooms = new Map<string, Set<WebSocket>>();
for (const client of rooms.get('order:42') ?? []) {
  if (client.readyState === WebSocket.OPEN)
    client.send(JSON.stringify(payload));
}

// Socket.IO: rooms and acks are built in
io.on('connection', (socket) => {
  socket.join(`order:${socket.data.orderId}`);
  socket.on('chat:message', (msg, ack) => {
    io.to(`order:${msg.orderId}`).emit('chat:message', msg);
    ack({ ok: true });
  });
});
// client: await socket.timeout(5000).emitWithAck('chat:message', msg);
```

**Почему так:**
1. В `ws` комнаты — это твоя `Map`. Она живёт в памяти одного процесса, поэтому на нескольких серверах рассылку придётся строить самому.
2. В Socket.IO `io.to(room)` идёт через adapter. С Redis adapter та же строка рассылает сообщение по всем серверам.
3. Ack нужен, чтобы клиент знал, что сервер получил сообщение. Без него «отправлено» не значит «доставлено».

| | `ws` | Socket.IO |
|---|---|---|
| Протокол | чистый WebSocket (RFC 6455) | свой протокол поверх WebSocket / long polling |
| Клиент | любой WebSocket-клиент | только `socket.io-client` |
| Комнаты, acks, reconnect | пишешь сам | встроены |
| Масштабирование | свой pub/sub | adapter (Redis, Postgres) |

> [!interview] На собесе спросят
> - **«Можно подключиться к Socket.IO обычным WebSocket?»** Нет. У Socket.IO свой формат пакетов поверх транспорта, поэтому нужен его клиент.
> - **«Чем rooms отличаются от namespaces?»** Namespace выбирает клиент при подключении, у него свои обработчики и middleware. Room — серверная группа сокетов внутри namespace, клиент про неё не знает.
> - **«Когда брать `ws`, а не Socket.IO?»** Когда нужен стандартный протокол для любых клиентов, минимальные накладные расходы или публичный API.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Почему Socket.IO — это не WebSocket?
> - Чем rooms отличаются от namespaces?
> - Что такое acknowledgement в Socket.IO и зачем он нужен?
> - Когда брать `ws`, а не Socket.IO?
>
> Ответы — в [[Real-time и WebSockets — карточки|карточках]] (колода `arch/realtime`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[02 WebSocket handshake и фреймы\|Handshake и фреймы]] | [[00 Real-time и WebSockets\|Real-time]] | [[04 WebSocket gateways в NestJS\|Gateways в NestJS]] |

**Подробно в справочнике:**
- [[interview-web-protocols#Server implementation (Node.js + ws library)|Server implementation (Node.js + ws library)]]

**Подробно в документации:**
- [Socket.IO — Introduction](https://socket.io/docs/v4/)
