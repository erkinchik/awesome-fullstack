---
status: 🔴 не начал
---
# Exactly-once и транзакции в Kafka

> [!core] Одной фразой
> Транзакции Kafka атомарно записывают результат в выходные topics и коммитят offset входного topic. Это даёт exactly-once только для цепочки «прочитал из Kafka → записал в Kafka», а не для базы, писем или HTTP-вызовов.

## Как работает

Сценарий consume → process → produce: прочитать из `orders`, посчитать, записать в `invoices`.

1. Producer получает `transactionalId`. По нему брокер узнаёт producer после рестарта и отменяет его незавершённую транзакцию.
2. Внутри транзакции producer пишет события в выходные topics **и** offsets входного topic (`sendOffsets`).
3. `commit` — всё становится видимым разом. `abort` — ничего не применяется, offset не сдвигается.
4. Consumer с `isolation.level=read_committed` не видит записи из отменённых и ещё открытых транзакций. В Java-клиенте по умолчанию `read_uncommitted`, в KafkaJS — read committed.

## Пример

```ts
const producer = kafka.producer({
  transactionalId: 'invoicer-1',
  idempotent: true,
  maxInFlightRequests: 1,
});

const tx = await producer.transaction();
try {
  await tx.send({
    topic: 'invoices',
    messages: [{ key: order.id, value: invoice }],
  });
  await tx.sendOffsets({
    consumerGroupId: 'invoicer',
    topics: [
      {
        topic: 'orders',
        partitions: [{ partition, offset: nextOffset }],
      },
    ],
  });
  await tx.commit();
} catch (err) {
  await tx.abort();
  throw err;
}
```

**Почему так:**
1. Запись `invoices` и сдвиг offset `orders` — одна атомарная операция. Не бывает ситуации «счёт записан, offset нет», значит нет и дубля счёта.
2. Если сервис упал посередине, транзакция отменится, и событие из `orders` прочитают снова. Отменённые записи `read_committed` consumer не увидит.
3. Если бы в обработке был `INSERT` в Postgres или письмо клиенту, транзакция Kafka их не откатила бы. Для таких побочных эффектов по-прежнему нужен идемпотентный consumer.

> [!interview] На собесе спросят
> - **«Kafka поддерживает exactly-once?»** Да, но только внутри Kafka: чтение, обработка и запись в Kafka-topics (Kafka Streams, транзакционный producer + `read_committed`). Для внешних систем нужна их поддержка или идемпотентность.
> - **«Exactly-once delivery вообще возможна?»** Доставка по сети — нет, повторы неизбежны. Возможна exactly-once **обработка**: повторы есть, но эффект применяется один раз.
> - **«Чем транзакции платят?»** Задержкой: `read_committed` consumer ждёт, пока транзакция закроется. Плюс дополнительные запросы к брокеру на каждый commit.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что именно делает атомарным транзакция Kafka?
> - Почему транзакции Kafka не дают exactly-once для записи в базу?
> - Зачем consumer'у `isolation.level=read_committed`?
> - Чем exactly-once доставка отличается от exactly-once обработки?
>
> Ответы — в [[Kafka — карточки|карточках]] (колода `kafka`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[04 Коммит offset в Kafka\|Коммит offset]] | [[00 Kafka\|Kafka]] | [[06 Репликация и ISR в Kafka\|Репликация и ISR]] |

**Подробно в документации:**
- [Kafka Design — Message Delivery Semantics](https://kafka.apache.org/43/design/design/)
- [KafkaJS — Transactions](https://kafka.js.org/docs/transactions)
