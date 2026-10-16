---
status: 🔴 не начал
---
# Dead letter exchange, retry и poison message

> [!core] Одной фразой
> Сообщения, которые не удалось обработать, уходят не в никуда, а в dead letter exchange (DLX) и оттуда в отдельную очередь, где их можно разобрать, повторить или проанализировать.

## Как работает

Очереди задают аргумент `x-dead-letter-exchange`. Сообщение попадает туда («dead-lettered»), если:
1. consumer сделал `reject` / `nack` с `requeue: false`;
2. истёк **TTL** сообщения;
3. очередь достигла **max-length** и вытеснила старое сообщение;
4. в quorum-очереди превышен **delivery-limit**.

```
[orders] ──nack(requeue=false)──▶ (DLX) ──▶ [orders.dlq] ──▶ разбор / алерт / повтор
```

**Poison message** — сообщение, которое падает всегда (битый JSON, несуществующий заказ). Если возвращать его в очередь через `requeue: true`, оно будет приходить снова и снова и бесконечно нагружать CPU. Поэтому число попыток ограничивают.

**Retry с задержкой** через TTL + DLX: сообщение кладут в очередь без consumers с TTL. Когда TTL истекает, оно через DLX возвращается в рабочую очередь.

## Пример: три попытки с паузой 10 секунд

```ts
await ch.assertQueue('orders', { durable: true,
  arguments: { 'x-dead-letter-exchange': 'orders.dlx' } });   // final failures
await ch.assertQueue('orders.retry', { durable: true, arguments: {
  'x-message-ttl': 10_000,                                    // wait 10 s
  'x-dead-letter-exchange': '',                               // then back via default exchange
  'x-dead-letter-routing-key': 'orders',
} });

// in the consumer, on error:
const attempt = Number(msg.properties.headers?.['x-attempt'] ?? 0);
if (attempt < 3) {
  ch.sendToQueue('orders.retry', msg.content,
    { persistent: true, headers: { 'x-attempt': attempt + 1 } });
  ch.ack(msg);                       // original is replaced by the retry copy
} else {
  ch.nack(msg, false, false);        // give up → orders.dlx → orders.dlq
}
```

**Почему так:**
1. `orders.retry` никто не читает. Сообщение лежит 10 секунд, затем по истечении TTL через default exchange возвращается в `orders`.
2. Счётчик попыток хранится в заголовке. После третьей попытки сообщение уходит в DLQ и больше не нагружает систему.
3. Пауза нужна, чтобы временный сбой (недоступный внешний API) успел пройти, а не повторялся сразу же.

> [!interview] На собесе спросят
> - **«Когда сообщение попадает в DLX?»** Reject/nack без requeue, истёк TTL, переполнена очередь (max-length), превышен delivery-limit в quorum-очереди.
> - **«Как не дать poison message крутиться вечно?»** Ограничить число попыток: счётчик в заголовке или `delivery-limit` quorum-очереди (в RabbitMQ 4.0 по умолчанию 20), после чего сообщение уходит в DLQ.
> - **«Как отложить сообщение на минуту?»** TTL + DLX: очередь без consumers с TTL 60 секунд, которая по истечении отправляет сообщение дальше через DLX.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - В каких случаях сообщение попадает в dead letter exchange?
> - Что такое poison message и чем опасен `requeue: true`?
> - Как сделать retry с задержкой средствами RabbitMQ?
>
> Ответы — в [[RabbitMQ — карточки|карточках]] (колода `rabbitmq`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[07 Гарантии доставки и идемпотентность\|Гарантии доставки]] | [[00 RabbitMQ\|RabbitMQ]] | [[09 Типы очередей RabbitMQ\|Типы очередей]] |

**Подробно в справочнике:**
- [[rabbitmq#Dead Letter Exchange & Retry|Dead Letter Exchange & Retry]]
- [[rabbitmq#Priority, Delayed Messages & vhosts|Priority, Delayed Messages & vhosts]]
