---
status: 🔴 не начал
---
# Aggregate, entity и value object

> [!core] Одной фразой
> Это строительные блоки тактического DDD. Entity — объект с идентичностью, value object — неизменяемое значение без идентичности, aggregate — группа объектов, которую меняют только целиком через один корень, чтобы бизнес-правила не нарушались.

## Как работает

- **Entity** — определяется ID. Два заказа с одинаковыми полями, но разными ID — разные заказы.
- **Value object** — определяется значением, неизменяем. `Money(100, 'USD')` равен любому другому `Money(100, 'USD')`.
- **Aggregate** — кластер entity и value objects с одним **aggregate root**. Снаружи обращаются только к корню, а он проверяет правила (инварианты).
- **Repository** — загружает и сохраняет агрегат целиком. Он один на aggregate root, а не на каждую таблицу.
- **Domain event** — факт, который произошёл в домене: `OrderPlaced`, `PaymentFailed`.
- **Domain service** — логика, которая не принадлежит одному объекту, например перевод между двумя счетами.

**Правила агрегатов:**
1. Одна транзакция меняет один агрегат.
2. Другие агрегаты упоминаются по ID, а не объектной ссылкой.
3. Агрегат делают как можно меньше.

## Пример: заказ с инвариантами

```ts
class Money {
  // amount in cents
  constructor(readonly amount: number, readonly currency: string) {}
  add(other: Money): Money {
    if (other.currency !== this.currency)
      throw new Error('Currency mismatch');
    return new Money(this.amount + other.amount, this.currency);
  }
}

class Order {
  // aggregate root
  private items: OrderItem[] = [];
  private status: 'draft' | 'placed' = 'draft';

  // other aggregate by id
  constructor(readonly id: string, readonly customerId: string) {}

  addItem(productId: string, qty: number, price: Money) {
    if (this.status !== 'draft')
      throw new Error('Order is already placed');
    if (qty <= 0) throw new Error('Quantity must be positive');
    this.items.push(new OrderItem(productId, qty, price));
  }

  total(): Money {
    return this.items.reduce(
      (sum, i) => sum.add(i.subtotal()),
      new Money(0, 'USD'),
    );
  }
}
```

**Почему так:**
1. Добавить позицию можно только через `order.addItem`, поэтому правило «оформленный заказ не меняется» нельзя обойти.
2. `Money` неизменяем: `add` возвращает новый объект. Деньги в разных валютах сложить случайно не получится.
3. Клиент хранится как `customerId`. Order не тянет за собой весь агрегат Customer и не меняет его в своей транзакции.

> [!interview] На собесе спросят
> - **«Нужно изменить два агрегата сразу?»** Меняю один, публикую domain event, второй обновляется в своей транзакции. Если всё-таки нужна строгая атомарность, возможно, границы агрегатов выбраны неверно.
> - **«Почему агрегат должен быть маленьким?»** Большой агрегат дольше грузится и чаще ловит конфликты при конкурентных изменениях.
> - **«Repository и DAO — одно и то же?»** Нет. Repository говорит на языке домена и возвращает агрегаты. DAO ближе к базе и возвращает строки.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем entity отличается от value object?
> - Что такое aggregate и aggregate root?
> - Почему в одной транзакции меняют только один aggregate?
> - Для чего нужен repository в DDD и для каких объектов его создают?
>
> Ответы — в [[Микросервисы — карточки|карточках]] (колода `arch/microservices`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[06 Strangler Fig миграция монолита\|Strangler Fig]] | [[00 Микросервисы\|Микросервисы]] | [[08 Hexagonal architecture\|Hexagonal]] |

**Подробно в справочнике:**
- [[architecture#Domain-Driven Design (DDD)|Domain-Driven Design (DDD)]]
- [[architecture#Repository Pattern|Repository Pattern]]
