---
status: 🔴 не начал
---
# Паттерны Decorator, Observer и Singleton

> [!core] Одной фразой
> Decorator оборачивает объект и добавляет поведение, не меняя интерфейс. Observer рассылает событие всем подписчикам. Singleton гарантирует один экземпляр, но превращается в глобальное состояние.

## Как работает

**Decorator.** Обёртка реализует тот же интерфейс, что и оригинал, и добавляет что-то до или после вызова: логирование, кэш, retry. Обёртки можно вкладывать друг в друга.

**Observer.** Источник события хранит список подписчиков и вызывает их при изменении. Источник не знает, кто подписан и что они делают. Так устроены `EventEmitter`, DOM-события, RxJS.

**Singleton.** Приватный конструктор и статический `getInstance()`. Его считают анти-паттерном: это глобальное состояние, зависимость скрыта от конструктора, а в тестах его сложно подменить, и состояние переходит из теста в тест.

Нужен один экземпляр — пусть его создаёт DI-контейнер. В NestJS провайдеры по умолчанию и так одиночки в рамках приложения.

## Пример: Decorator и Observer

```ts
// Decorator: same interface, adds caching
class CachedRates implements RatesProvider {
  constructor(
    private readonly inner: RatesProvider,
    private readonly cache: Cache,
  ) {}
  async getRate(currency: string) {
    const hit = await this.cache.get(currency);
    if (hit) return Number(hit);
    const rate = await this.inner.getRate(currency);
    await this.cache.set(currency, String(rate), 60);
    return rate;
  }
}
const rates = new CachedRates(new CbrRatesProvider(), cache);
// Observer: OrderService doesn't know who listens
@Injectable()
export class OrderService {
  constructor(private readonly events: EventEmitter2) {}
  async place(order: Order) {
    /* save order */
    this.events.emit('order.placed', order);
  }
}
@Injectable()
export class EmailListener {
  @OnEvent('order.placed')
  sendReceipt(order: Order) {
    /* ... */
  }
}
```

**Почему так:**
1. `CachedRates` можно подставить везде, где ждут `RatesProvider`. Кэш добавлен без правки `CbrRatesProvider`.
2. Новая реакция на заказ (бонусы, аналитика) — новый слушатель. `OrderService` не меняется.

> [!interview] На собесе спросят
> - **«TypeScript-декоратор `@Get()` — это паттерн Decorator?»** Не совсем. `@Get()` — метапрограммирование: он записывает метаданные. Ближе к GoF Decorator interceptors в NestJS: они оборачивают вызов обработчика.
> - **«Observer и Pub/Sub — одно и то же?»** В Observer источник сам вызывает подписчиков. В Pub/Sub между ними брокер (Redis, Kafka), и стороны не знают друг о друге.
> - **«Почему Singleton — анти-паттерн?»** Глобальное состояние, скрытые зависимости, сложные тесты. Один экземпляр лучше получать через DI-контейнер.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Как Decorator добавляет поведение, не меняя класс?
> - Чем Observer отличается от Pub/Sub?
> - Почему Singleton считают анти-паттерном и что использовать вместо него?
> - Является ли TypeScript-декоратор `@Get()` паттерном Decorator?
>
> Ответы — в [[Принципы и паттерны кода — карточки|карточках]] (колода `arch/principles`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[05 Strategy Factory Adapter\|Strategy, Factory, Adapter]] | [[00 Принципы и паттерны кода\|Принципы и паттерны]] | [[07 Result-паттерн и типизированные ошибки\|Result-паттерн]] |

**Подробно в справочнике:**
- [[architecture#Decorator Pattern|Decorator Pattern]]
- [[architecture#Observer Pattern|Observer Pattern]]
- [[architecture#Singleton Pattern|Singleton Pattern]]

**Связанные темы:**
- [[10 Pub-Sub и Streams|Pub/Sub в Redis]]
