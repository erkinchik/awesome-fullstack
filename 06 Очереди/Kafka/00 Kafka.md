---
tags: [карта-бэкенда]
---
# Kafka

> **Одной фразой:** Kafka — это распределённый журнал событий: producers дописывают события в партиции topic, Kafka хранит их заданное время, а каждая группа consumers читает их со своей позиции.

Для чего используют: обмен событиями между микросервисами, потоки данных для аналитики, журнал аудита, CDC из базы, повторное чтение истории, много независимых читателей одних и тех же событий.

## Читай по порядку

1. [[01 Журнал, партиции и offset в Kafka|Журнал, партиции и offset]]
2. [[02 Producer, ключи и acks в Kafka|Producer — ключи, acks, idempotent producer]]
3. [[03 Consumer groups в Kafka|Consumer groups, rebalancing и lag]]
4. [[04 Коммит offset в Kafka|Коммит offset — at-least-once и at-most-once]]
5. [[05 Exactly-once и транзакции в Kafka|Exactly-once и транзакции]]
6. [[06 Репликация и ISR в Kafka|Репликация, ISR и KRaft]]
7. [[07 Retention и log compaction в Kafka|Retention и log compaction]]
8. [[08 Порядок событий и число партиций в Kafka|Порядок событий и число партиций]]
9. [[09 Retry и DLQ топики в Kafka|Retry topics и DLQ]]
10. [[10 Kafka в Node.js и NestJS|Kafka в Node.js и NestJS, outbox]]

## Прогресс

```dataview
TABLE WITHOUT ID status AS "Статус", length(rows) AS "Тем"
FROM "06 Очереди/Kafka"
WHERE status
GROUP BY status
```

```dataview
TABLE WITHOUT ID file.link AS "Тема", status AS "Статус"
FROM "06 Очереди/Kafka"
WHERE status
SORT file.name ASC
```

Статус меняешь в свойствах страницы (поле `status` вверху): `🔴 не начал` → `🟡 повторить` → `🟢 знаю`.

## Самое важное, если времени нет
Страницы **1, 3, 4 и 8** — по ним спрашивают почти всегда.

## Проверка
В конце каждой страницы — вопросы, на которые нужно ответить вслух. Ответы спрятаны в [[Kafka — карточки|карточках]]: `Cmd+P` → «Spaced Repetition: Review flashcards from all notes» → колода `kafka`.

## Материалы
Проверенные ссылки из [awesome-backend](https://github.com/zhashkevych/awesome-backend):
- [Message Queues and Kafka Crash Course](https://youtu.be/5-Rq4-PZlew)
- [Apache Kafka Crash Course](https://youtu.be/R873BlNVUB4)
- [Change Data Capture (CDC): What it is and how it works](https://www.confluent.io/learn/change-data-capture/)

## Связи на карте
**Опирается на:** [[00 RabbitMQ|RabbitMQ]] · [[00 Распределённые системы|Распределённые системы]]

---
**Подробно в справочнике:**
- [[architecture#Message Queues — RabbitMQ vs Kafka|Message Queues — RabbitMQ vs Kafka]]
- [[rabbitmq#RabbitMQ vs Kafka|RabbitMQ vs Kafka]]

**Связанные темы:**
- [[00 RabbitMQ|RabbitMQ]] и [[10 RabbitMQ vs Kafka|RabbitMQ vs Kafka]]
- [[02 Dual write и Outbox pattern|Outbox]]
- [[01 Idempotency key в API|Idempotency]]

**Назад:** [[00 Старт|Старт]]
