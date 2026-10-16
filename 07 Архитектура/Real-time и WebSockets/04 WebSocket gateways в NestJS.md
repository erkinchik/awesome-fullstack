---
status: 🔴 не начал
---
# WebSocket gateways в NestJS

> [!core] Одной фразой
> Gateway — это класс с `@WebSocketGateway()`, в котором методы с `@SubscribeMessage('event')` обрабатывают входящие сообщения. Работают DI, pipes, guards и interceptors, как у контроллеров.

## Как работает

- Пакеты: `@nestjs/websockets` + платформа `@nestjs/platform-socket.io` (по умолчанию) или `@nestjs/platform-ws`.
- Gateway — это provider: без него в `providers` модуля он не создаётся.
- По умолчанию gateway слушает тот же порт, что и HTTP. В опциях задают `namespace`, `cors`, `transports`.
- `@MessageBody()` достаёт данные, `@ConnectedSocket()` — сокет клиента, `@WebSocketServer()` — сам сервер для рассылки.
- Значение, которое вернул обработчик, уходит клиенту как ответ (ack). Объект `{ event, data }` отправляется как отдельное событие.
- Хуки `OnGatewayInit`, `OnGatewayConnection`, `OnGatewayDisconnect` → методы `afterInit`, `handleConnection`, `handleDisconnect`.
- Исключения бросают как `WsException`, а не `HttpException`: HTTP-статусов здесь нет.

## Пример

```ts
@WebSocketGateway({
  namespace: '/chat',
  cors: { origin: ['https://app.example.com'] },
})
export class ChatGateway implements OnGatewayConnection {
  @WebSocketServer() server: Namespace;

  constructor(private readonly chat: ChatService) {}

  handleConnection(client: Socket) {
    client.join(`user:${client.data.userId}`);
  }

  @UseGuards(WsJwtGuard)
  @UsePipes(new ValidationPipe())
  @SubscribeMessage('message')
  async onMessage(
    @MessageBody() dto: SendMessageDto,
    @ConnectedSocket() client: Socket,
  ) {
    const msg = await this.chat.save(client.data.userId, dto);
    this.server.to(`room:${dto.roomId}`).emit('message', msg);
    return { ok: true, id: msg.id };
  }
}
```

**Почему так:**
1. С `namespace` декоратор `@WebSocketServer()` даёт `Namespace`, а не весь `Server`. Рассылка идёт только внутри `/chat`.
2. Guard и pipe работают на каждое сообщение, как на HTTP-запрос. Только контекст другой: `context.switchToWs().getClient()` и `getData()`.
3. `return { ok: true, id }` уходит клиенту как ответ на его `emitWithAck`. Так клиент узнаёт ID сохранённого сообщения.
4. Рассылка через `this.server.to(room)` не проходит через interceptors: они видят только значение, которое вернул обработчик.

> [!interview] На собесе спросят
> - **«Срабатывает ли guard при подключении?»** Нет. Guards работают только на `@SubscribeMessage`-обработчиках. Проверять токен при подключении нужно в `handleConnection` или в middleware адаптера (`server.use`).
> - **«Какое исключение бросать в gateway?»** `WsException`. `HttpException` в WebSocket-контексте не превращается в понятный клиенту ответ.
> - **«Как поменять Socket.IO на `ws`?»** Поставить `@nestjs/platform-ws` и включить `app.useWebSocketAdapter(new WsAdapter(app))`. Rooms и namespaces тогда пропадут.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Из чего состоит gateway в NestJS?
> - Срабатывает ли guard при подключении клиента?
> - Как отправить ответ клиенту и как разослать событие комнате?
> - Какое исключение бросать в gateway?
>
> Ответы — в [[Real-time и WebSockets — карточки|карточках]] (колода `arch/realtime`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[03 ws vs Socket.IO\|ws vs Socket.IO]] | [[00 Real-time и WebSockets\|Real-time]] | [[05 Аутентификация WebSocket\|Аутентификация]] |

**Подробно в справочнике:**
- [[nestjs#ArgumentsHost|ArgumentsHost]]

**Подробно в документации:**
- [NestJS — Gateways](https://docs.nestjs.com/websockets/gateways)

**Связанные темы:**
- [[06 Guards в NestJS|Guards в NestJS]]
- [[11 Lifecycle hooks в NestJS|Lifecycle hooks в NestJS]]
