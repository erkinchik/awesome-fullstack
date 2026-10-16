---
status: 🔴 не начал
---
# Метрики и Prometheus: counter, gauge, histogram

> [!core] Одной фразой
> Метрика — число с метками во времени. Сервис отдаёт текущие значения на `/metrics`, а Prometheus сам приходит за ними каждые N секунд (pull-модель) и хранит историю.

## Как работает

Три основных типа метрик:

| Тип | Как меняется | Пример | Как читать |
|---|---|---|---|
| **Counter** | только растёт, сбрасывается при рестарте | `http_requests_total` | смотрят скорость: `rate(...[5m])` |
| **Gauge** | растёт и падает | `queue_size`, `db_pool_in_use` | смотрят текущее значение |
| **Histogram** | раскладывает значения по «корзинам» (buckets) | `http_request_duration_seconds` | считают перцентили |

Есть ещё **summary**: перцентили считает сам клиент. Но их нельзя сложить между экземплярами, поэтому обычно берут histogram.

**Pull-модель:** Prometheus по расписанию опрашивает `/metrics` каждого экземпляра (scrape). Плюсы: Prometheus сам видит, что экземпляр не отвечает (`up == 0`), а сервису не нужно знать адрес мониторинга. Для коротких cron-задач, которые не доживают до опроса, есть Pushgateway.

**Метки (labels)** — измерения: `method`, `route`, `status`. Каждая уникальная комбинация меток — отдельный временной ряд.

## Пример

```ts
import client from 'prom-client';

client.collectDefaultMetrics(); // event loop lag, heap, GC, CPU

const httpDuration = new client.Histogram({
  name: 'http_request_duration_seconds',
  help: 'HTTP request duration',
  labelNames: ['method', 'route', 'status'],
  buckets: [0.05, 0.1, 0.25, 0.5, 1, 2.5],
});

app.use((req, res, next) => {
  const end = httpDuration.startTimer();
  res.on('finish', () =>
    end({
      method: req.method,
      route: req.route?.path ?? 'unknown',
      status: res.statusCode,
    }),
  );
  next();
});

app.get('/metrics', async (_req, res) => {
  res.set('Content-Type', client.register.contentType);
  res.send(await client.register.metrics());
});
```

**Почему так:**
1. Одна histogram даёт сразу три метрики: `_count` (сколько запросов), `_sum` (суммарное время) и `_bucket` (для перцентилей).
2. В метку пишем шаблон маршрута `/users/:id`, а не реальный путь `/users/42`. Иначе каждый id создаст новый временной ряд, и Prometheus закончится по памяти — это проблема **high cardinality**.
3. `collectDefaultMetrics` бесплатно даёт метрики Node.js: lag event loop и размер heap помогают заметить [[14 Утечки памяти в Node.js|утечки памяти]].

> [!interview] На собесе спросят
> - **«Counter или gauge для числа запросов?»** Counter, а на графике `rate()`. Само значение counter бессмысленно: оно сбрасывается при рестарте.
> - **«Почему нельзя класть userId в метку?»** Высокая кардинальность: миллион пользователей — миллион рядов. Таким данным место в логах и трейсах.
> - **«Pull или push?»** Prometheus использует pull. Push нужен для короткоживущих задач и сред, куда Prometheus не может достучаться.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем counter отличается от gauge? Приведи пример каждого.
> - Зачем нужна histogram и почему её предпочитают summary?
> - Как работает pull-модель Prometheus и в чём её плюс?
> - Что такое high cardinality и почему `userId` нельзя класть в метку?
>
> Ответы — в [[Observability — карточки|карточках]] (колода `devops/observability`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[02 Структурированные логи в Node.js\|Логи в Node.js]] | [[00 Observability\|Observability]] | [[04 RED USE и перцентили latency\|RED, USE и перцентили]] |

**Подробно в документации:**
- [Prometheus: Metric types](https://prometheus.io/docs/concepts/metric_types/)
- [Prometheus: Histograms and summaries](https://prometheus.io/docs/practices/histograms/)
