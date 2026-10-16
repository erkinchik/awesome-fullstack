---
status: 🔴 не начал
---
# Структурированные логи в Node.js

> [!core] Одной фразой
> Лог пишут в JSON с полями (`level`, `msg`, `reqId`, `userId`), чтобы по нему можно было искать и фильтровать, а не читать глазами. Каждая строка несёт id запроса, и в ней никогда нет паролей и персональных данных.

## Как работает

- **JSON вместо текста.** `"User 42 paid 100"` найти можно только регуляркой. `{"userId":42,"amount":100}` — запросом `userId = 42` в Loki или Kibana.
- **Уровни.** `fatal` → `error` → `warn` → `info` → `debug` → `trace`. В production обычно `info`: `debug` слишком много и дорого хранить.
- **Request id (correlation id).** Берём его из заголовка `x-request-id` или генерируем на входе. Он попадает в каждую строку лога этого запроса и передаётся в другие сервисы.
- **Пишем в stdout.** Приложение не управляет файлами и ротацией: логи собирает Docker или агент (Promtail, Fluent Bit) и отправляет в хранилище.
- **pino** — самый быстрый логгер для Node.js, пишет JSON по умолчанию. В NestJS подключается через `nestjs-pino`.

## Пример

```ts
import pino from 'pino';
import pinoHttp from 'pino-http';
import { randomUUID } from 'node:crypto';

const logger = pino({
  level: process.env.LOG_LEVEL ?? 'info',
  redact: [
    'req.headers.authorization',
    'req.headers.cookie',
    '*.password',
    '*.cardNumber',
  ],
});

app.use(
  pinoHttp({
    logger,
    genReqId: (req, res) => {
      const id =
        (req.headers['x-request-id'] as string) ?? randomUUID();
      res.setHeader('x-request-id', id);
      return id;
    },
  }),
);

app.post('/orders', async (req, res) => {
  req.log.info({ orderId: 'o_17', amount: 100 }, 'order created');
});
// {"level":30,"time":...,"reqId":"9f1c...","orderId":"o_17","amount":100,"msg":"order created"}
```

**Почему так:**
1. `req.log` — дочерний логгер, в нём уже есть `reqId`. По одному id находятся все строки этого запроса.
2. `redact` заменяет токены, cookie и пароли на `[Redacted]` ещё до записи. Логи читают многие люди и хранят долго, поэтому секрету там не место.
3. Уровень берётся из env: при разборе проблемы включаем `debug` без изменения кода.

> [!interview] На собесе спросят
> - **«Почему не `console.log`?»** Нет уровней, структуры и redact. pino к тому же сериализует JSON очень дёшево и рассчитан на высокую нагрузку. Читаемый цветной вывод (`pino-pretty`) включают только локально.
> - **«Что нельзя логировать?»** Пароли, токены, cookie, номера карт, персональные данные (email, телефон, паспорт). Это утечка и нарушение GDPR.
> - **«Как не передавать request id в каждую функцию?»** Хранить его в `AsyncLocalStorage`: он доступен во всей асинхронной цепочке запроса.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Почему логи пишут в JSON, а не обычным текстом?
> - Зачем нужен request id и откуда он берётся?
> - Что нельзя писать в логи и как от этого защититься в pino?
> - Почему приложение пишет логи в stdout, а не в файл?
>
> Ответы — в [[Observability — карточки|карточках]] (колода `devops/observability`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[01 Мониторинг и observability\|Мониторинг и observability]] | [[00 Observability\|Observability]] | [[03 Метрики и Prometheus\|Метрики и Prometheus]] |

**Подробно в справочнике:**
- [[nodejs#Logging with Winston|Logging with Winston]]
- [[cicd#Monitoring and Alerting Basics|Monitoring and Alerting Basics]]
