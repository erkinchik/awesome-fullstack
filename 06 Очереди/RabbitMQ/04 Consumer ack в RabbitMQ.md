---
status: 🔴 не начал
---
# Consumer ack: подтверждение обработки

> [!core] Одной фразой
> Consumer говорит брокеру «готово» (ack) только после того, как обработал сообщение. Если он упал раньше, RabbitMQ отдаст сообщение заново.

## Как работает

| Режим | Что происходит | Риск |
|---|---|---|
| **Auto-ack** (`noAck: true`) | сообщение считается подтверждённым сразу после отправки consumer'у | consumer упал — **сообщение потеряно** |
| **Manual ack** (`noAck: false`) | consumer сам вызывает `ack` после обработки | безопасно, но возможны повторы |

Что может ответить consumer:
- `ack` — обработано, брокер удаляет сообщение;
- `nack` / `reject` с `requeue: true` — вернуть в очередь, его получит кто-то ещё;
- `nack` / `reject` с `requeue: false` — сообщение удаляется или уходит в DLX, если он настроен.

Если канал или соединение закрылись, все неподтверждённые сообщения **автоматически возвращаются в очередь**. При повторной доставке у них стоит флаг `redelivered: true`.

## Пример: ручной ack в NestJS

```ts
// main.ts: options.noAck = false, otherwise NestJS acks automatically
@EventPattern('order_created')
async handle(@Payload() data: OrderCreated, @Ctx() ctx: RmqContext) {
  const channel = ctx.getChannelRef();
  const msg = ctx.getMessage();
  try {
    await this.billing.charge(data.orderId);
    channel.ack(msg);                       // ack AFTER the work succeeded
  } catch (err) {
    this.logger.error(`charge failed for order ${data.orderId}`, err);
    channel.nack(msg, false, false);        // no requeue → goes to DLX
  }
}
```

**Почему так:**
1. В NestJS `noAck` по умолчанию `true`. Без `noAck: false` ручной ack не работает, а сообщения теряются при падении.
2. `ack` стоит после `charge`. Если процесс упадёт посередине, ack не дойдёт, и RabbitMQ отдаст сообщение другому consumer'у.
3. При ошибке — `nack` без возврата в очередь. Иначе сообщение, которое всегда падает, будет крутиться по кругу бесконечно (см. [[08 Dead letter exchange и retry|DLX и retry]]).

> [!interview] На собесе спросят
> - **«Consumer упал посреди обработки — что будет?»** С manual ack сообщение вернётся в очередь и придёт снова. С auto-ack оно потеряно.
> - **«Можно делать ack сразу при получении, а потом обрабатывать?»** Это тот же auto-ack, только длиннее: при падении сообщение потеряется.
> - **«Чем `nack` отличается от `reject`?»** `nack` — расширение RabbitMQ, умеет отклонить сразу несколько сообщений (`multiple`). `reject` — только одно.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем auto-ack отличается от manual ack?
> - Когда нужно вызывать `ack` и почему?
> - Что происходит с неподтверждёнными сообщениями, если consumer отключился?
> - Какая ловушка с ack в NestJS RMQ transport?
>
> Ответы — в [[RabbitMQ — карточки|карточках]] (колода `rabbitmq`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[03 Типы exchange\|Типы exchange]] | [[00 RabbitMQ\|RabbitMQ]] | [[05 Publisher confirms и durability\|Publisher confirms]] |

**Подробно в справочнике:**
- [[rabbitmq#Consumer Acknowledgements|Consumer Acknowledgements]]
- [[rabbitmq#Quick Code — NestJS Producer & Consumer|Quick Code — NestJS Producer & Consumer]]
