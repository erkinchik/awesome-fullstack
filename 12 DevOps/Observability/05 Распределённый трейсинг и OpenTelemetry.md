---
status: 🔴 не начал
---
# Распределённый трейсинг и OpenTelemetry

> [!core] Одной фразой
> Трейс — путь одного запроса через все сервисы, разбитый на span'ы с временем каждого шага. Id трейса передаётся между сервисами в заголовке `traceparent`, а OpenTelemetry собирает всё это в Node.js почти без изменений кода.

## Как работает

- **Trace** — весь путь запроса. У него один `trace_id`.
- **Span** — одна операция внутри трейса: обработка HTTP-запроса, SQL-запрос, вызов другого сервиса. У span'а есть свой `span_id`, родитель, время начала и длительность, атрибуты и статус.
- **Context propagation** — при вызове другого сервиса текущий `trace_id` и `span_id` уходят в заголовке. Принимающий сервис продолжает тот же трейс, а не начинает новый.
- **W3C Trace Context** — стандартный формат заголовка:
  `traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01` — версия, trace id, id родительского span'а, флаги (`01` — трейс записывается).
- **OpenTelemetry (OTel)** — открытый стандарт и SDK для трейсов, метрик и логов. Данные уходят по протоколу OTLP в любой бэкенд: Jaeger, Tempo, Datadog. Сменить поставщика можно без переписывания кода.
- **Sampling** — хранить все трейсы дорого, поэтому часто записывают только часть, например 10%.

## Пример

```bash
npm install @opentelemetry/api @opentelemetry/auto-instrumentations-node
OTEL_SERVICE_NAME=orders-api \
OTEL_TRACES_EXPORTER=otlp \
OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4318 \
node --require @opentelemetry/auto-instrumentations-node/register dist/main.js
```

```ts
import { trace, SpanStatusCode } from '@opentelemetry/api';
const tracer = trace.getTracer('orders');

await tracer.startActiveSpan('charge-payment', async (span) => {
  try {
    span.setAttribute('order.id', orderId);
    await payments.charge(orderId);
  } catch (err) {
    span.recordException(err as Error);
    span.setStatus({ code: SpanStatusCode.ERROR });
    throw err;
  } finally {
    span.end();
  }
});
```

**Почему так:**
1. `--require` загружает инструментацию **до** кода приложения. Она подменяет `http`, `express`, `pg`, `ioredis` и другие модули, и span'ы для входящих запросов, SQL и вызовов Redis появляются сами.
2. Исходящие HTTP-вызовы получают заголовок `traceparent` автоматически, поэтому трейс не рвётся между сервисами.
3. Ручной span нужен для бизнес-операции, которую автоматика не видит. `span.end()` в `finally` обязателен: незакрытый span не попадёт в трейс.

> [!interview] На собесе спросят
> - **«Чем трейс отличается от лога?»** Лог — одно событие в одном сервисе. Трейс показывает весь путь запроса, вложенность операций и где ушло время.
> - **«Как трейс переходит через очередь?»** Контекст кладут в заголовки сообщения, а консьюмер продолжает трейс из них. Для RabbitMQ и Kafka это делает инструментация OTel.
> - **«Зачем OpenTelemetry, если есть SDK Datadog?»** OTel не привязывает к поставщику: меняешь только адрес экспорта, код остаётся прежним.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что такое trace и span?
> - Как трейс продолжается в другом сервисе? Что лежит в `traceparent`?
> - Как подключить OpenTelemetry в Node.js без изменения кода и почему через `--require`?
> - Зачем нужен sampling?
>
> Ответы — в [[Observability — карточки|карточках]] (колода `devops/observability`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[04 RED USE и перцентили latency\|RED, USE и перцентили]] | [[00 Observability\|Observability]] | [[06 SLI SLO SLA и error budget\|SLI, SLO, SLA]] |

**Подробно в документации:**
- [OpenTelemetry: Zero-code instrumentation for JavaScript](https://opentelemetry.io/docs/zero-code/js/)
- [W3C Trace Context](https://www.w3.org/TR/trace-context/)
