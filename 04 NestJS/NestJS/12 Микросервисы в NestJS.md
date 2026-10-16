---
status: 🔴 не начал
---
# Микросервисы в NestJS: transports, RabbitMQ, gRPC

> [!core] Одной фразой
> `@nestjs/microservices` позволяет обрабатывать сообщения из TCP, RabbitMQ, Kafka, Redis, NATS или gRPC теми же controllers, guards и pipes, что и HTTP. Меняется только transport.

## Как работает

- **Сервер:** `NestFactory.createMicroservice(AppModule, { transport, options })` или `app.connectMicroservice()` для гибридного приложения (HTTP + очередь в одном процессе).
- **Handlers:** `@MessagePattern('pattern')` — запрос-ответ, handler возвращает результат. `@EventPattern('event')` — событие без ответа, на одно событие можно повесить несколько handlers.
- **Клиент:** `ClientsModule.register([{ name: 'ORDERS', transport, options }])`, затем `@Inject('ORDERS') client: ClientProxy`.
- **`client.send()`** возвращает «холодный» `Observable`: сообщение уйдёт только после подписки. В `async`-коде — `await firstValueFrom(client.send(...))`.
- **`client.emit()`** — «горячий» `Observable`: событие отправляется сразу.
- **gRPC** — контракт в `.proto`, handler помечают `@GrpcMethod('Service', 'Method')`. Строгие типы и быстрый бинарный формат, подходит для синхронных вызовов между сервисами.

## Пример: consumer RabbitMQ с ручным ack

```ts
app.connectMicroservice<MicroserviceOptions>({
  transport: Transport.RMQ,
  options: {
    urls: [process.env.RABBITMQ_URL],
    queue: 'orders',
    queueOptions: { durable: true },
    noAck: false,     // default is true: Nest would ack before processing
    prefetchCount: 10,
  },
});

@EventPattern('order.created')
async handle(@Payload() dto: OrderCreatedDto, @Ctx() ctx: RmqContext) {
  await this.orders.process(dto);
  ctx.getChannelRef().ack(ctx.getMessage()); // ack only after success
}
```

**Почему так:**
1. По умолчанию `noAck: true`: если consumer упадёт посреди обработки, сообщение потеряется. Подробно — [[04 Consumer ack в RabbitMQ|Consumer ack]].
2. С `noAck: false` подтверждаем вручную через `RmqContext` и только после успешной обработки.
3. `durable: true` — очередь переживёт перезапуск брокера.
4. `prefetchCount: 10` — consumer берёт не больше 10 неподтверждённых сообщений и не перегружается.

> [!interview] На собесе спросят
> - **«`send` vs `emit`?»** `send` + `@MessagePattern` — запрос-ответ, ждём результат. `emit` + `@EventPattern` — событие без ответа.
> - **«Почему `client.send()` ничего не отправил?»** Это холодный `Observable`: нужна подписка или `firstValueFrom`. Ещё нужен `timeout()`, иначе ожидание бесконечное.
> - **«gRPC или RabbitMQ?»** gRPC — синхронный вызов, когда ответ нужен сразу. RabbitMQ — асинхронные события и фоновые задачи, когда получатель может быть временно недоступен.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем `@MessagePattern` отличается от `@EventPattern`?
> - Почему `client.send()` может ничего не отправить?
> - Какая ловушка с `noAck` в RMQ transport NestJS?
> - Когда выбрать gRPC, а когда RabbitMQ?
>
> Ответы — в [[NestJS — карточки|карточках]] (колода `nestjs`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[11 Lifecycle hooks в NestJS\|Lifecycle hooks]] | [[00 NestJS\|NestJS]] | [[13 Тестирование в NestJS\|Тестирование]] |

**Подробно в справочнике:**
- [[rabbitmq#Quick Code — NestJS Producer & Consumer|Quick Code — NestJS Producer & Consumer]]
- [[architecture#gRPC|gRPC]]
- [[nestjs#17. RxJS Observables & HttpService 🔴|RxJS Observables & HttpService]]

**Связанные темы:**
- [[00 RabbitMQ|RabbitMQ]]
