---
status: 🔴 не начал
---
# Путь сообщения в RabbitMQ: exchange, binding, queue

> [!core] Одной фразой
> Producer никогда не пишет прямо в очередь: он отправляет сообщение в exchange, а exchange по правилам (bindings) решает, в какие очереди положить копии.

## Как работает

```
Producer ──publish(routing key)──▶ Exchange ──binding──▶ Queue ──▶ Consumer ──ack──▶ (удалено)
```

- **Exchange** — сортировочный пункт. Сам ничего не хранит, только решает, куда отправить.
- **Queue** — буфер, где сообщения лежат, пока их не заберут.
- **Binding** — правило «этот exchange отправляет в эту очередь», часто с **binding key** (шаблоном).
- **Routing key** — метка, которую producer ставит на сообщение. Exchange сравнивает её с binding key.

Если сообщение не подошло ни под один binding, оно **unroutable** и по умолчанию молча удаляется. Поймать такие сообщения помогают флаг `mandatory` (брокер вернёт сообщение отправителю) или alternate exchange.

**Соединение и каналы.** **Connection** — одно долгоживущее TCP-соединение с брокером, его дорого открывать. **Channel** — лёгкое виртуальное соединение внутри него. Публикация, подписка и ack идут через канал.

## Пример: соединение и каналы в amqplib

```ts
import amqp from 'amqplib';

const conn = await amqp.connect('amqp://localhost'); // once per app
const pubCh = await conn.createChannel();               // channel for publishing
const subCh = await conn.createChannel();               // separate channel for consuming

await pubCh.assertExchange('orders', 'direct', { durable: true });
await pubCh.assertQueue('billing', { durable: true });
await pubCh.bindQueue('billing', 'orders', 'order.created');

pubCh.publish('orders', 'order.created', Buffer.from('{"orderId":42}'));
```

**Почему так:**
1. Соединение открывается один раз при старте. Открывать его на каждое сообщение — классическая ошибка: это медленно, а число TCP-соединений ограничено.
2. Для разных задач — разные каналы. Один канал не используют одновременно из нескольких потоков или обработчиков.
3. `assert*` идемпотентны: объявляют exchange, очередь и binding, если их ещё нет. Поэтому их вызывают при каждом старте.
4. Сообщение с ключом `order.created` попадёт в `billing`. С ключом `order.paid` — никуда, оно будет потеряно.

> [!interview] На собесе спросят
> - **«Producer пишет в очередь?»** Нет, всегда в exchange. Даже «прямая» запись в очередь — это публикация в default exchange (`""`), где routing key равен имени очереди.
> - **«Что будет с сообщением, которое никуда не подошло?»** По умолчанию оно удаляется. Чтобы не потерять, используют `mandatory` или alternate exchange.
> - **«Соединение или канал на каждый запрос?»** Одно соединение на приложение и несколько каналов. Канал не делят между потоками.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Как сообщение проходит путь от producer до consumer?
> - Чем routing key отличается от binding key?
> - Что происходит с сообщением, которое не подошло ни под один binding?
> - Чем connection отличается от channel и сколько их открывать?
>
> Ответы — в [[RabbitMQ — карточки|карточках]] (колода `rabbitmq`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[01 Зачем нужен брокер сообщений\|Зачем брокер]] | [[00 RabbitMQ\|RabbitMQ]] | [[03 Типы exchange\|Типы exchange]] |

**Подробно в справочнике:**
- [[rabbitmq#The Message Flow|The Message Flow]]
- [[rabbitmq#Connections vs Channels|Connections vs Channels]]
