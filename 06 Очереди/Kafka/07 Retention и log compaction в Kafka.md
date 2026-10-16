---
status: 🔴 не начал
---
# Retention и log compaction

> [!core] Одной фразой
> Kafka очищает журнал одним из двух способов: retention удаляет старые события по времени или размеру, а log compaction оставляет для каждого ключа только последнее значение.

## Как работает

Способ задаёт `cleanup.policy` у topic.

**`delete` (по умолчанию) — retention:**
- партиция хранится на диске кусками — **сегментами** (по умолчанию до 1 ГБ, `segment.bytes`);
- целый сегмент удаляется, когда все его события старше `retention.ms` (по умолчанию 7 дней) или партиция превысила `retention.bytes`;
- последний, активный сегмент не удаляется, поэтому события могут жить дольше `retention.ms`.

**`compact` — log compaction:**
- фоновый процесс (log cleaner) проходит по закрытым сегментам и оставляет для каждого ключа только последнюю запись;
- запись с ключом и `value = null` — **tombstone**: она удаляет ключ. Сам tombstone хранится ещё `delete.retention.ms` (по умолчанию сутки), чтобы consumers успели его увидеть;
- порядок и offsets сохраняются, просто в журнале появляются «дырки».

Можно совместить: `cleanup.policy=delete,compact` — компактить и удалять слишком старое.

## Пример: topic с текущими адресами пользователей

```
before:  [k=u1 addr=A] [k=u2 addr=X] [k=u1 addr=B] [k=u2 null] [k=u1 addr=C]
after:                                                          [k=u1 addr=C]
```

```bash
kafka-topics.sh --create --topic user-addresses --partitions 6 \
  --config cleanup.policy=compact --bootstrap-server localhost:9092
```

**Почему так:**
1. Для `u1` важен только последний адрес, старые `A` и `B` удаляются.
2. `u2` удалён tombstone'ом, после `delete.retention.ms` исчезнет и сам tombstone.
3. Новый сервис читает topic с начала и получает актуальное состояние всех пользователей, а не всю историю изменений.
4. Так же устроен служебный `__consumer_offsets`: для каждой пары «группа + партиция» важен только последний offset.

> [!interview] На собесе спросят
> - **«Retention или compaction?»** События, история и аналитика — retention. Текущее состояние по ключу (справочники, профили, снапшоты, changelog для Kafka Streams) — compaction.
> - **«После compaction каждый ключ встречается ровно один раз?»** Нет. Активный и ещё не очищенные сегменты содержат старые значения, consumer должен уметь их перезаписывать.
> - **«Можно хранить данные вечно?»** Да: `retention.ms=-1` или compaction. Для больших объёмов есть tiered storage — старые сегменты уходят в S3-подобное хранилище.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем retention отличается от log compaction?
> - Почему события могут храниться дольше `retention.ms`?
> - Что такое tombstone и зачем он нужен?
> - Для каких данных подходит compacted topic?
>
> Ответы — в [[Kafka — карточки|карточках]] (колода `kafka`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[06 Репликация и ISR в Kafka\|Репликация и ISR]] | [[00 Kafka\|Kafka]] | [[08 Порядок событий и число партиций в Kafka\|Порядок и партиции]] |

**Подробно в документации:**
- [Topic Configs (`cleanup.policy`, `retention.ms`)](https://kafka.apache.org/43/configuration/topic-configs/)
- [Log Compaction (Confluent)](https://docs.confluent.io/kafka/design/log_compaction.html)
