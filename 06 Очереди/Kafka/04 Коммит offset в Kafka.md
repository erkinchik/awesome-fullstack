---
status: 🔴 не начал
---
# Коммит offset: at-least-once и at-most-once

> [!core] Одной фразой
> Гарантия доставки в Kafka зависит от того, когда consumer коммитит offset: после обработки — возможны дубли (at-least-once), до обработки — возможна потеря (at-most-once). Поэтому consumer делают идемпотентным.

## Как работает

- **Commit** — consumer сохраняет в Kafka (служебный topic `__consumer_offsets`) номер **следующего** события, которое нужно прочитать. После рестарта или rebalance чтение продолжится с этого места.
- **Auto commit** (`enable.auto.commit=true` по умолчанию) — offsets коммитятся в фоне раз в 5 секунд (`auto.commit.interval.ms`).
- **Manual commit** — сервис сам коммитит offset, когда считает событие обработанным.

| Порядок действий | Гарантия | Что при падении |
|---|---|---|
| commit → обработка | at-most-once | событие потеряно |
| обработка → commit | at-least-once | событие обработают ещё раз |

**Почему дубли неизбежны:** между «обработал» и «закоммитил» всегда есть момент, когда сервис может упасть. С auto commit это окно — до 5 секунд событий, с ручным commit — одно событие или батч. Ещё один источник дублей — rebalance: партицию забрали до commit'а, и новый consumer прочитает её с последнего закоммиченного offset.

## Пример: ручной commit после обработки

```ts
await consumer.run({
  autoCommit: false,
  eachMessage: async ({ topic, partition, message }) => {
    await payments.apply(parseEvent(message.value)); // idempotent by eventId
    await consumer.commitOffsets([
      {
        topic,
        partition,
        offset: (BigInt(message.offset) + 1n).toString(),
      },
    ]);
  },
});
```

**Почему так:**
1. Commit после обработки → at-least-once: событие не потеряется, но может прийти повторно.
2. Коммитим `offset + 1`, потому что committed offset — это позиция следующего чтения, а не последнего прочитанного.
3. `payments.apply` идемпотентен: перед списанием проверяет `eventId` в таблице обработанных событий (unique constraint) в той же транзакции. Повтор ничего не изменит. Подробнее — [[01 Idempotency key в API|Idempotency]] и [[07 Гарантии доставки и идемпотентность|Гарантии доставки]].

> [!interview] На собесе спросят
> - **«Какую гарантию даёт Kafka по умолчанию?»** At-least-once. Exactly-once для внешних систем Kafka сама не обеспечивает, нужен идемпотентный consumer.
> - **«Auto commit опасен?»** Он даёт дубли после падения. Если обработка асинхронная и не дожидается результата, offset могут закоммитить раньше обработки, и тогда событие потеряется.
> - **«Как сделать consumer идемпотентным?»** Уникальный `eventId` в событии и таблица обработанных ID с unique constraint, либо upsert по естественному ключу.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что именно сохраняет commit offset?
> - Чем отличается at-most-once от at-least-once с точки зрения commit'а?
> - Откуда берутся дубли при at-least-once?
> - Как сделать consumer идемпотентным?
>
> Ответы — в [[Kafka — карточки|карточках]] (колода `kafka`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[03 Consumer groups в Kafka\|Consumer groups]] | [[00 Kafka\|Kafka]] | [[05 Exactly-once и транзакции в Kafka\|Exactly-once]] |

**Подробно в справочнике:**
- [[architecture#Idempotency & Idempotency Keys|Idempotency & Idempotency Keys]]
- [[rabbitmq#Delivery Guarantees & Idempotency|Delivery Guarantees & Idempotency]]

**Подробно в документации:**
- [Message Delivery Semantics (Confluent)](https://docs.confluent.io/kafka/design/delivery-semantics.html)
