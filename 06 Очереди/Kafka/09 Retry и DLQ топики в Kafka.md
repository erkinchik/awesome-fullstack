---
status: 🔴 не начал
---
# Retry topics и DLQ

> [!core] Одной фразой
> В Kafka нет встроенного DLQ для consumers: упавшее событие блокирует партицию. Поэтому его перекладывают в отдельные retry topics с задержкой, а после последней попытки — в DLQ topic, и идут дальше.

## Как работает

**Проблема.** Consumer читает партицию по порядку. Если событие падает с ошибкой и offset не коммитится, consumer читает его снова и снова. Одно «ядовитое» событие (poison pill) останавливает всю партицию, lag растёт.

**Решение — цепочка topics:**
1. `orders` — основной topic. Ошибка → копируем событие в `orders.retry.1m`, коммитим offset, читаем дальше.
2. `orders.retry.1m` — отдельный consumer ждёт, пока событию исполнится минута, и пробует снова. Ошибка → `orders.retry.10m`.
3. `orders.dlq` — после всех попыток. Здесь событие ждёт человека: алерт, разбор, повторная отправка после фикса.

**Какие ошибки куда:**
- временные (таймаут, 503 внешнего API) — в retry;
- постоянные (невалидный JSON, нарушение схемы) — сразу в DLQ, повтор не поможет.

## Пример

```ts
const RETRY_TOPICS = ['orders.retry.1m', 'orders.retry.10m'];

eachMessage: async ({ topic, message }) => {
  try {
    await handle(message);
  } catch (err) {
    const attempt =
      Number(message.headers?.attempt?.toString() ?? 0) + 1;
    const retryTopic = RETRY_TOPICS[attempt - 1];
    const target =
      isRetryable(err) && retryTopic ? retryTopic : 'orders.dlq';
    await producer.send({
      topic: target,
      messages: [
        {
          key: message.key,
          value: message.value,
          headers: {
            attempt: String(attempt),
            error: String(err),
            sourceTopic: topic,
          },
        },
      ],
    });
  }
};
```

**Почему так:**
1. Handler не бросает ошибку дальше, поэтому offset коммитится, и партиция не блокируется.
2. Номер попытки, текст ошибки и исходный topic лежат в headers: в DLQ видно, что произошло и куда возвращать.
3. Ключ сохраняется — в retry topic событие попадёт в партицию по тому же ключу.
4. Если `producer.send` в retry упадёт, ошибка уйдёт наверх, offset не закоммитится, и событие прочитают снова. Ничего не теряется.

> [!interview] На собесе спросят
> - **«Чем это хуже DLX в RabbitMQ?»** Всё делается в коде приложения: topics, задержка, счётчик попыток. В RabbitMQ брокер сам перекладывает сообщение по `x-dead-letter-exchange`.
> - **«Как сделать задержку, если Kafka не умеет отложенные сообщения?»** Consumer retry topic сравнивает timestamp события с текущим временем и ставит партицию на паузу (`consumer.pause`), пока не наступит срок.
> - **«Что, если важен порядок?»** Retry topic его ломает. Повторяем на месте с backoff, а при долгом сбое останавливаем партицию или откладываем все следующие события этого ключа.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что такое poison pill и почему оно блокирует партицию?
> - Как устроена цепочка retry topics и DLQ?
> - Какие ошибки отправлять в retry, а какие сразу в DLQ?
> - Как сделать задержку повтора, если в Kafka нет отложенных сообщений?
>
> Ответы — в [[Kafka — карточки|карточках]] (колода `kafka`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[08 Порядок событий и число партиций в Kafka\|Порядок и партиции]] | [[00 Kafka\|Kafka]] | [[10 Kafka в Node.js и NestJS\|Node.js и NestJS]] |

**Подробно в документации:**
- [Error Handling Patterns in Kafka (Confluent)](https://www.confluent.io/blog/error-handling-patterns-in-kafka/)

**Связанные темы:**
- [[08 Dead letter exchange и retry|DLX и retry в RabbitMQ]]
