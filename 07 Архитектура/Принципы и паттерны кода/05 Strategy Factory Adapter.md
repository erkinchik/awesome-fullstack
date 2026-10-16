---
status: 🔴 не начал
---
# Паттерны Strategy, Factory и Adapter

> [!core] Одной фразой
> Strategy — взаимозаменяемые алгоритмы за одним интерфейсом. Factory — одно место, где решают, какой объект создать. Adapter — обёртка, которая приводит чужой интерфейс к нужному.

## Как работает

**Strategy.** Варианты поведения (расчёт доставки, способ оплаты) — отдельные классы с общим интерфейсом. Нужный выбирают во время работы программы. Заменяет растущий `switch` и даёт OCP.

**Factory.** Логику «какой класс создать» прячут в одну функцию или класс. Клиент просит «уведомление для email» и не знает про конкретные классы.

**Adapter.** Сторонняя библиотека говорит на своём языке. Адаптер реализует твой интерфейс и внутри вызывает библиотеку. Сменить библиотеку — значит написать новый адаптер.

Эти три паттерна часто работают вместе: фабрика выбирает стратегию, а стратегия — это адаптер к внешнему сервису.

## Пример: доставка

```ts
interface ShippingStrategy {
  cost(order: Order): number;
}

class CourierShipping implements ShippingStrategy {
  cost(order: Order) {
    return 500 + order.weightKg * 50;
  }
}

// Adapter: third-party SDK has its own API
class CdekShipping implements ShippingStrategy {
  constructor(private readonly sdk: CdekSdk) {}
  cost(order: Order) {
    return this.sdk.calculateTariff({ weight: order.weightKg * 1000 })
      .price;
  }
}

// Factory: the only place that knows concrete classes
function createShipping(
  type: 'courier' | 'cdek',
  sdk: CdekSdk,
): ShippingStrategy {
  const map: Record<typeof type, () => ShippingStrategy> = {
    courier: () => new CourierShipping(),
    cdek: () => new CdekShipping(sdk),
  };
  return map[type]();
}

const total =
  order.sum + createShipping(order.shippingType, sdk).cost(order);
```

**Почему так:**
1. Код оформления заказа знает только `ShippingStrategy`. Новый способ доставки — новый класс и строка в фабрике.
2. `CdekShipping` — адаптер: переводит килограммы в граммы и формат SDK в наш интерфейс. Детали SDK не расползаются по коду.
3. `Record<typeof type, ...>` заставляет компилятор проверить, что для каждого типа есть реализация.

> [!interview] На собесе спросят
> - **«Strategy против `if/else`?»** Пока вариантов два и они простые, `if` нормален. Strategy окупается, когда варианты растут и у каждого своя логика и тесты.
> - **«Adapter, Decorator, Facade — в чём разница?»** Adapter меняет интерфейс. Decorator сохраняет интерфейс и добавляет поведение. Facade даёт один простой вход в сложную подсистему.
> - **«Где Strategy в NestJS?»** Passport-стратегии (`JwtStrategy`, `LocalStrategy`) и подмена провайдера через `useClass`.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Какую проблему решает Strategy?
> - Зачем нужна Factory, если можно написать `new`?
> - Чем Adapter отличается от Decorator и Facade?
> - Когда Strategy — лишнее усложнение?
>
> Ответы — в [[Принципы и паттерны кода — карточки|карточках]] (колода `arch/principles`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[04 Паттерн Repository\|Repository]] | [[00 Принципы и паттерны кода\|Принципы и паттерны]] | [[06 Decorator Observer Singleton\|Decorator, Observer, Singleton]] |

**Подробно в справочнике:**
- [[architecture#Strategy Pattern|Strategy Pattern]]
- [[architecture#Factory Pattern|Factory Pattern]]
- [[architecture#Adapter Pattern|Adapter Pattern]]
