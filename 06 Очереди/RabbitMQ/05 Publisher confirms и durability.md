---
status: 🔴 не начал
---
# Publisher confirms и durability

> [!core] Одной фразой
> Publisher confirm — это ack в обратную сторону: брокер сообщает producer'у, что принял сообщение на хранение. Durability — это настройки, при которых сообщение переживает рестарт брокера.

## Как работает

**Publisher confirms.** Без них `publish()` работает по принципу «отправил и забыл»: если соединение оборвалось, producer даже не узнает, что сообщение потеряно. С confirms брокер отвечает `ack`, когда взял ответственность за сообщение:
- для persistent-сообщения в durable-очереди — после записи на диск;
- для quorum-очереди — после того, как сообщение сохранило большинство узлов.

Нет `ack` (или пришёл `nack`) — producer отправляет сообщение повторно. AMQP-транзакции дают то же самое, но намного медленнее, поэтому используют confirms.

**Durability.** Чтобы сообщение пережило рестарт брокера, нужны **все три условия**:

```
durable exchange  +  durable queue  +  persistent message (deliveryMode 2)
```

## Пример: надёжная публикация в amqplib

```ts
const ch = await conn.createConfirmChannel();
await ch.assertExchange('orders', 'direct', { durable: true });
await ch.assertQueue('billing', { durable: true });
await ch.bindQueue('billing', 'orders', 'order.created');

ch.publish(
  'orders',
  'order.created',
  Buffer.from(JSON.stringify(event)),
  {
    persistent: true, // deliveryMode 2: written to disk
    messageId: event.id, // lets consumers deduplicate
  },
);
await ch.waitForConfirms(); // rejects if the broker nacked a message
```

**Почему так:**
1. `createConfirmChannel` включает confirms на канале.
2. Durable exchange и очередь переживут рестарт, а `persistent: true` сохранит и само сообщение.
3. `waitForConfirms` дожидается ответа брокера. Только после этого можно считать событие отправленным, например отметить запись в outbox как опубликованную.
4. Если confirm не пришёл и сообщение отправили повторно, consumer может получить дубль. Поэтому задаём `messageId`.

> [!interview] На собесе спросят
> - **«Очередь durable, а после рестарта она пустая. Почему?»** Сообщения были не persistent. Durable-очередь сохраняет только себя, а сообщения сохраняются, только если они persistent.
> - **«Persistence защищает от потери сервера?»** Нет, только от рестарта. От потери узла защищает репликация — quorum-очереди (см. [[09 Типы очередей RabbitMQ|Типы очередей]]).
> - **«Сообщение подтверждено, но не попало ни в одну очередь — так бывает?»** Да: брокер подтверждает и unroutable-сообщение. С флагом `mandatory` он сначала вернёт его producer'у (`basic.return`), потом пришлёт `ack`.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Зачем нужны publisher confirms?
> - Какие три условия нужны, чтобы сообщение пережило рестарт брокера?
> - Почему durable-очередь может оказаться пустой после рестарта?
> - Защищает ли persistence от потери узла?
>
> Ответы — в [[RabbitMQ — карточки|карточках]] (колода `rabbitmq`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[04 Consumer ack в RabbitMQ\|Consumer ack]] | [[00 RabbitMQ\|RabbitMQ]] | [[06 Prefetch и порядок сообщений\|Prefetch и порядок]] |

**Подробно в справочнике:**
- [[rabbitmq#Publisher Confirms & Durability|Publisher Confirms & Durability]]
