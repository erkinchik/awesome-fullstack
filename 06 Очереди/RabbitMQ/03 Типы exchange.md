---
status: 🔴 не начал
---
# Типы exchange: direct, fanout, topic, headers

> [!core] Одной фразой
> Тип exchange определяет правило маршрутизации: точное совпадение ключа, рассылка всем, совпадение по шаблону или по заголовкам.

## Как работает

| Тип | Как выбирает очереди | Когда использовать |
|---|---|---|
| **direct** | routing key **точно равен** binding key | отправить в конкретную очередь по ключу |
| **fanout** | ключ игнорирует, копия **во все** привязанные очереди | широковещательная рассылка, pub/sub |
| **topic** | ключ из слов через точку совпадает **с шаблоном** | маршрутизация по категориям |
| **headers** | сравнивает **заголовки** сообщения, ключ игнорирует | маршрутизация по нескольким атрибутам |

Отдельно есть **default exchange** (`""`): каждая очередь автоматически привязана к нему по своему имени. Поэтому в простых примерах кажется, что сообщение отправляют прямо в очередь.

**Шаблоны topic (запомни точно):**
- `*` — **ровно одно** слово: `order.*.eu` подходит под `order.created.eu`, но не под `order.eu`;
- `#` — **ноль или больше** слов: `order.#` подходит под `order`, `order.created` и `order.created.eu`.

## Пример: события заказов в topic exchange

```ts
await ch.assertExchange('orders', 'topic', { durable: true });

await ch.bindQueue('billing', 'orders', 'order.created.*'); // every region
await ch.bindQueue('eu-audit', 'orders', 'order.*.eu');     // every event in EU
await ch.bindQueue('analytics', 'orders', 'order.#');       // everything about orders

ch.publish('orders', 'order.created.eu', payload);
// delivered to: billing, eu-audit, analytics (one copy each)
ch.publish('orders', 'order.cancelled.us', payload);
// delivered to: analytics only
```

**Почему так:**
1. `order.created.eu` подходит под все три шаблона, поэтому каждая очередь получает свою копию.
2. `order.cancelled.us` не подходит под `order.created.*` (второе слово другое) и под `order.*.eu` (третье слово другое). Остаётся только `order.#`.
3. Producer ничего не знает о получателях. Новый сервис добавляет свой binding, и код producer менять не нужно.

> [!interview] На собесе спросят
> - **«Чем `*` отличается от `#`?»** `*` — ровно одно слово, `#` — ноль или больше слов.
> - **«Как сделать pub/sub, чтобы событие получил каждый сервис?»** Fanout (или topic) exchange, и у **каждого** сервиса своя очередь. Если сервисы читают из одной очереди, каждое сообщение получит только один из них.
> - **«Topic с ключом `#` — это что?»** То же, что fanout: подходит любой ключ.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Назови четыре типа exchange и как каждый выбирает очереди.
> - Чем в topic exchange `*` отличается от `#`?
> - Как сделать так, чтобы одно событие получили три разных сервиса?
> - Что такое default exchange?
>
> Ответы — в [[RabbitMQ — карточки|карточках]] (колода `rabbitmq`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[02 Путь сообщения в RabbitMQ\|Путь сообщения]] | [[00 RabbitMQ\|RabbitMQ]] | [[04 Consumer ack в RabbitMQ\|Consumer ack]] |

**Подробно в справочнике:**
- [[rabbitmq#Exchange Types|Exchange Types]]

**Связанные темы:**
- [[10 Pub-Sub и Streams|Redis Pub/Sub и Streams]]
