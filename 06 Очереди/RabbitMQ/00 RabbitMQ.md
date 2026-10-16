---
tags: [карта-бэкенда]
---
# RabbitMQ

> **Одной фразой:** RabbitMQ — это брокер сообщений: сервисы отправляют в него сообщения, а он маршрутизирует их по очередям и хранит, пока получатели их не обработают и не подтвердят.

Для чего используют: фоновые задачи (письма, PDF, отчёты), обмен событиями между микросервисами, сглаживание пиков нагрузки, RPC через очереди, отложенные и повторные попытки.

## Читай по порядку

1. [[01 Зачем нужен брокер сообщений|Зачем нужен брокер сообщений]]
2. [[02 Путь сообщения в RabbitMQ|Путь сообщения: exchange, binding, queue]]
3. [[03 Типы exchange|Типы exchange — direct, fanout, topic, headers]]
4. [[04 Consumer ack в RabbitMQ|Consumer ack — подтверждение обработки]]
5. [[05 Publisher confirms и durability|Publisher confirms и durability]]
6. [[06 Prefetch и порядок сообщений|Prefetch, competing consumers и порядок]]
7. [[07 Гарантии доставки и идемпотентность|Гарантии доставки и идемпотентность]]
8. [[08 Dead letter exchange и retry|Dead letter exchange и retry]]
9. [[09 Типы очередей RabbitMQ|Типы очередей — classic, quorum, stream]]
10. [[10 RabbitMQ vs Kafka|RabbitMQ vs Kafka]]
11. [[11 Мониторинг и back-pressure RabbitMQ|Мониторинг и back-pressure]]

## Прогресс

```dataview
TABLE WITHOUT ID status AS "Статус", length(rows) AS "Тем"
FROM "06 Очереди/RabbitMQ"
WHERE status
GROUP BY status
```

```dataview
TABLE WITHOUT ID file.link AS "Тема", status AS "Статус"
FROM "06 Очереди/RabbitMQ"
WHERE status
SORT file.name ASC
```

Статус меняешь в свойствах страницы (поле `status` вверху): `🔴 не начал` → `🟡 повторить` → `🟢 знаю`.

## Самое важное, если времени нет
Страницы **2, 4, 7 и 10** — по ним спрашивают почти всегда.

## Проверка
В конце каждой страницы — вопросы, на которые нужно ответить вслух. Ответы спрятаны в [[RabbitMQ — карточки|карточках]]: `Cmd+P` → «Spaced Repetition: Review flashcards from all notes» → колода `rabbitmq`.

## Материалы
Проверенные ссылки из [awesome-backend](https://github.com/zhashkevych/awesome-backend):
- [Message Queues and Kafka Crash Course](https://youtu.be/5-Rq4-PZlew)
- [Pattern: Transactional Outbox (microservices.io)](https://microservices.io/patterns/data/transactional-outbox.html)
- [Designing robust and predictable APIs with idempotency (Stripe)](https://stripe.com/blog/idempotency)

## Связи на карте
**Опирается на:** [[00 Node.js|Node.js]]

---
**Подробно в справочнике:**
- [[rabbitmq|RabbitMQ — все детали]]

**Связанные темы:**
- [[01 Что такое Redis|Redis]]
- [[architecture#Outbox Pattern|Outbox Pattern]]
- [[architecture#Idempotency & Idempotency Keys|Idempotency]]

**Назад:** [[00 Старт|Старт]]
