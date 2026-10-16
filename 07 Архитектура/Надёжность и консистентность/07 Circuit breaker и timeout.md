---
status: 🔴 не начал
---
# Circuit breaker, timeout и retry

> [!core] Одной фразой
> Circuit breaker следит за ошибками при вызове другого сервиса и, если их слишком много, временно перестаёт его вызывать: запросы сразу получают ошибку или запасной ответ, а упавший сервис получает время подняться.

## Как работает

**Каскадный отказ:** payment-service начал отвечать за 30 секунд. order-service ждёт его на каждом запросе, держит сокеты и соединения с базой, пул заканчивается — и вот уже лежит order-service, а за ним gateway.

**Три состояния:**
- **CLOSED** — запросы идут как обычно, ошибки считаются.
- **OPEN** — порог ошибок превышен. Вызова нет, ответ сразу ошибка или fallback. Через заданное время переход в HALF-OPEN.
- **HALF-OPEN** — пропускаем пробный запрос. Успех → CLOSED, ошибка → снова OPEN.

**Соседние паттерны устойчивости:**
- **Timeout** — не ждать вечно, у каждого внешнего вызова есть предел.
- **Retry с exponential backoff и jitter** — паузы 100 мс, 200, 400… со случайным разбросом, чтобы тысячи клиентов не ударили одновременно.
- **Bulkhead** — отдельный пул ресурсов на каждую зависимость: медленная не съест все соединения.

## Пример: opossum в NestJS

```ts
import CircuitBreaker from 'opossum';

@Injectable()
export class PaymentsClient {
  private readonly breaker: CircuitBreaker<[PayDto], PayResult>;

  constructor(private readonly http: HttpService) {
    this.breaker = new CircuitBreaker(
      (dto: PayDto) => this.callPayments(dto),
      {
        timeout: 3000, // a call slower than 3s counts as a failure
        errorThresholdPercentage: 50, // open when half of recent calls fail
        resetTimeout: 30_000, // after 30s let one probe call through
      },
    );
    this.breaker.fallback(() => ({ status: 'pending' }));
  }

  pay(dto: PayDto) {
    return this.breaker.fire(dto);
  }
}
```

**Почему так:**
1. Пока payment-service лежит, ответ приходит за миллисекунды, а не за 30 секунд. Ресурсы order-service не заканчиваются.
2. Fallback `pending` честно говорит «оплата ещё обрабатывается». Для денег нельзя выдумывать успех.
3. Через 30 секунд один пробный запрос проверяет, поднялся ли сервис, вместо того чтобы сразу обрушить на него весь трафик.

> [!interview] На собесе спросят
> - **«Чем circuit breaker отличается от retry?»** Retry повторяет вызов, breaker перестаёт вызывать. Retry без backoff и без breaker добивает сервис, который пытается подняться.
> - **«Что вернуть в fallback?»** Кэш, значение по умолчанию или постановку задачи в очередь. Для платежей — честную ошибку или статус «в обработке».
> - **«Circuit breaker и rate limiting — одно и то же?»** Нет. Rate limiting защищает сервис от слишком частых входящих запросов. Breaker защищает от упавших зависимостей при исходящих вызовах. См. [[09 Rate limiting|Rate limiting]].

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Как падение одного сервиса может уронить соседние?
> - Опиши три состояния circuit breaker и переходы между ними.
> - Зачем retry нужны exponential backoff и jitter?
> - Чем circuit breaker отличается от rate limiting?
>
> Ответы — в [[Надёжность и консистентность — карточки|карточках]] (колода `arch/reliability`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[06 Списание денег без гонок\|Списание без гонок]] | [[00 Надёжность и консистентность\|Надёжность]] | [[08 Подпись webhook через HMAC\|Подпись webhook]] |

**Подробно в справочнике:**
- [[architecture#Circuit Breaker Pattern|Circuit Breaker Pattern]]
- [[architecture#Rate Limiting Algorithms|Rate Limiting Algorithms]]
