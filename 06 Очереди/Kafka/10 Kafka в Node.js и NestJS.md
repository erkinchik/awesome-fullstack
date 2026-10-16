---
status: 🔴 не начал
---
# Kafka в Node.js и NestJS, outbox → Kafka

> [!core] Одной фразой
> В NestJS Kafka подключается как транспорт `@nestjs/microservices` поверх библиотеки `kafkajs`. События из базы в Kafka надёжно доставляют через outbox: сначала запись в таблицу в той же транзакции, потом публикация.

## Как работает

**Клиенты для Node.js:**
- **`kafkajs`** — чистый JavaScript, его использует транспорт NestJS. Последний релиз (2.2.4) вышел в феврале 2023 года, проект развивается медленно.
- **`@confluentinc/kafka-javascript`** — клиент от Confluent поверх librdkafka, с коммерческой поддержкой и API, похожим на KafkaJS. Его выбирают для новых проектов без NestJS-транспорта.

**NestJS-транспорт:**
- `Transport.KAFKA` + `consumer.groupId` — сервис становится consumer'ом группы;
- `@EventPattern('topic')` — обработчик событий topic'а, `KafkaContext` даёт партицию, offset и consumer;
- необработанное исключение в event handler'е считается повторяемым: событие прочитают снова;
- `ClientKafka.emit(topic, { key, value })` — отправка с ключом.

**Outbox → Kafka.** Сервис пишет заказ и событие в таблицу `outbox` одной транзакцией. Relay (cron или отдельный процесс) читает `outbox` и публикует в Kafka с `key = aggregateId`. Вместо опроса таблицы можно читать WAL базы через CDC (Debezium) — это меньше нагружает базу. Подробно — [[02 Dual write и Outbox pattern|Outbox]].

## Пример

```ts
// main.ts
app.connectMicroservice<MicroserviceOptions>({
  transport: Transport.KAFKA,
  options: {
    client: { brokers: ['kafka:9092'] },
    consumer: { groupId: 'billing' },
    run: { autoCommit: false },
  },
});

// billing.controller.ts
@EventPattern('order-events')
async onOrderEvent(@Payload() event: OrderEvent, @Ctx() ctx: KafkaContext) {
  await this.billing.applyOnce(event); // dedup by event.id
  const { offset } = ctx.getMessage();
  await ctx.getConsumer().commitOffsets([
    { topic: ctx.getTopic(), partition: ctx.getPartition(), offset: (BigInt(offset) + 1n).toString() },
  ]);
}
```

**Почему так:**
1. `autoCommit: false` и commit после `applyOnce` — at-least-once без потери событий.
2. `applyOnce` дедуплицирует по `event.id`: relay outbox и rebalance дают дубли, это нормально.
3. Если `applyOnce` бросит исключение, offset не закоммитится, и событие придёт снова. Для «ядовитых» событий нужен retry/DLQ.

> [!interview] На собесе спросят
> - **«Как надёжно отправить событие после записи в базу?»** Outbox: событие в той же транзакции, публикация отдельным процессом. Возможны дубли, поэтому consumer идемпотентный.
> - **«Polling outbox или CDC?»** Polling проще, но нагружает базу и добавляет задержку. CDC (Debezium читает WAL) быстрее, но это ещё одна система в инфраструктуре.
> - **«Почему в NestJS-обработчике важен `await`?»** Без него обработчик завершится раньше работы, offset закоммитится, и при падении событие потеряется.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Какие клиенты Kafka есть для Node.js и какой использует NestJS?
> - Как в NestJS отключить auto commit и закоммитить offset вручную?
> - Как outbox доставляет события из базы в Kafka?
> - Чем CDC лучше и хуже опроса таблицы outbox?
>
> Ответы — в [[Kafka — карточки|карточках]] (колода `kafka`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[09 Retry и DLQ топики в Kafka\|Retry и DLQ]] | [[00 Kafka\|Kafka]] | — |

**Подробно в справочнике:**
- [[architecture#Outbox Pattern|Outbox Pattern]]
- [[architecture#Message Queues — RabbitMQ vs Kafka|Message Queues — RabbitMQ vs Kafka]]

**Подробно в документации:**
- [NestJS — Kafka](https://docs.nestjs.com/microservices/kafka)
- [confluent-kafka-javascript](https://github.com/confluentinc/confluent-kafka-javascript)
