---
status: 🔴 не начал
---
# Очереди в System Design

> [!core] Одной фразой
> Очередь отделяет медленную работу от запроса: сервер кладёт задачу в очередь и сразу отвечает, а обработчик (worker) выполняет её в фоне.

## Как работает

```
Client → API ──► queue "resize-image" ──► worker 1..N ──► S3
           └──► 202 Accepted { jobId }
```

Что дают очереди:
- **Быстрый ответ.** Пользователь не ждёт, пока выполнится долгая операция.
- **Сглаживание пиков.** При всплеске трафика задачи копятся в очереди, а workers разбирают их в своём темпе. База не получает весь пик разом.
- **Слабая связанность.** Если сервис отправки писем недоступен, задачи подождут в очереди, а не потеряются.
- **Масштабирование.** Не успевают — добавляешь workers.

**Обратная сторона:**
- большинство очередей доставляют сообщение **хотя бы один раз** (at-least-once), значит, обработчик должен быть идемпотентным;
- задачу, которая падает снова и снова, переносят в **dead letter queue**, чтобы она не блокировала остальные;
- результат приходит не сразу: клиенту нужен способ узнать статус (опрос, WebSocket, webhook).

## Пример: ресайз картинки через BullMQ

```ts
const resizeQueue = new Queue('resize-image', { connection });

// API: enqueue and return immediately
await resizeQueue.add(
  'resize',
  { imageId },
  {
    attempts: 3,
    backoff: { type: 'exponential', delay: 1000 },
  },
);
return { status: 202, jobId };

// Worker: a separate process
new Worker(
  'resize-image',
  async (job) => {
    await resizeAndUpload(job.data.imageId); // must be idempotent
  },
  { connection },
);
```

**Почему так:**
1. Ресайз занимает секунды, а API отвечает за миллисекунды: задача только записывается в очередь.
2. `attempts: 3` и экспоненциальная пауза повторяют задачу при временной ошибке, не перегружая сервис.
3. Задачу могут выполнить дважды (worker упал после ресайза, но до подтверждения). Поэтому повторный ресайз той же картинки не должен ничего ломать.

> [!interview] На собесе спросят
> - **«Что будет, если сообщение обработают дважды?»** При at-least-once это нормально. Защита — идемпотентность: ключ идемпотентности или проверка «уже сделано».
> - **«Как понять, что workers не справляются?»** Растёт время от постановки задачи до её выполнения. Сама длина очереди без этого мало что говорит.
> - **«RabbitMQ или Kafka?»** RabbitMQ — очередь задач с маршрутизацией. Kafka — журнал событий, который читают многие потребители и можно перечитать.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Какие проблемы решает очередь между API и долгой работой?
> - Почему обработчик сообщений должен быть идемпотентным?
> - Зачем нужна dead letter queue?
> - Как понять, что workers не успевают обрабатывать очередь?
>
> Ответы — в [[System Design — карточки|карточках]] (колода `system-design`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[07 CDN\|CDN]] | [[00 Основы System Design\|Основы]] | [[09 Rate limiting\|Rate limiting]] |

**Подробно в справочнике:**
- [[System Design Fundamentals#CDN, queues, and rate limiting|CDN, queues, and rate limiting]]
- [[rabbitmq#Why Use a Message Queue|Why Use a Message Queue]]
- [[rabbitmq#Delivery Guarantees & Idempotency|Delivery Guarantees & Idempotency]]

**Связанные темы:**
- [[architecture#Queue Health Metric — Task Lifetime, Not Depth|Queue Health Metric]]
- [[rabbitmq#RabbitMQ vs Kafka|RabbitMQ vs Kafka]]
