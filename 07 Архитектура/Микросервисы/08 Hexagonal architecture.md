---
status: 🔴 не начал
---
# Hexagonal architecture (ports and adapters)

> [!core] Одной фразой
> Бизнес-логика в центре не знает ни про HTTP, ни про базу, ни про брокер. С внешним миром она общается через интерфейсы (порты), а конкретные технологии подключаются к ним адаптерами.

## Как работает

```
HTTP controller ─┐                           ┌─▶ Postgres repository
RMQ consumer    ─┼─▶ port ─▶ domain ─▶ port ─┼─▶ Stripe client
CLI             ─┘                           └─▶ in-memory (tests)
```

- **Port** — интерфейс, который объявляет ядро: «мне нужно сохранить заказ», «мне нужно списать деньги».
- **Driving (primary) adapter** — запускает действие в ядре: HTTP-контроллер, consumer очереди, CLI.
- **Driven (secondary) adapter** — то, что вызывает ядро: репозиторий на Postgres, клиент Stripe, отправка email.

**Зависимости направлены внутрь.** Ядро не импортирует TypeORM или axios, а инфраструктура импортирует интерфейсы ядра. Clean Architecture и Onion Architecture — та же идея под другими названиями.

## Пример: порт, адаптеры и use case в NestJS

```ts
// core: port declared by the domain
export interface OrderRepository {
  findById(id: string): Promise<Order | null>;
  save(order: Order): Promise<void>;
}
export const ORDER_REPOSITORY = Symbol('ORDER_REPOSITORY');

// core: use case depends only on the port
@Injectable()
export class PlaceOrder {
  constructor(
    @Inject(ORDER_REPOSITORY)
    private readonly orders: OrderRepository,
  ) {}
  async execute(id: string) {
    const order = await this.orders.findById(id);
    if (!order) throw new NotFoundException();
    order.place();
    await this.orders.save(order);
  }
}
// infrastructure: driven adapter
@Injectable()
export class TypeOrmOrderRepository implements OrderRepository {
  /* TypeORM code */
}

// orders.module.ts
providers: [
  PlaceOrder,
  { provide: ORDER_REPOSITORY, useClass: TypeOrmOrderRepository },
];
```

**Почему так:**
1. `PlaceOrder` знает только интерфейс. Переезд с TypeORM на Prisma меняет один адаптер и одну строку в модуле.
2. В unit-тесте вместо базы подставляют `InMemoryOrderRepository`, и правила проверяются за миллисекунды.
3. Тот же use case можно вызвать из HTTP-контроллера и из consumer'а очереди: это просто разные driving adapters.

> [!interview] На собесе спросят
> - **«Hexagonal, Clean, Onion — в чём разница?»** В деталях слоёв и названиях. Суть одна: зависимости направлены к домену, инфраструктура на краю.
> - **«Не перебор ли для простого CRUD?»** Перебор. Порт с единственной реализацией и без тестов на домен — лишний слой. Подход окупается, когда бизнес-логики много.
> - **«Как это связано с SOLID?»** Это Dependency Inversion на уровне архитектуры: высокоуровневый код зависит от абстракции, а не от базы.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что такое port и adapter?
> - Чем driving adapter отличается от driven?
> - Куда направлены зависимости и почему?
> - Что даёт hexagonal architecture в тестах?
>
> Ответы — в [[Микросервисы — карточки|карточках]] (колода `arch/microservices`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[07 Aggregate entity value object\|Aggregate]] | [[00 Микросервисы\|Микросервисы]] | [[09 CQRS\|CQRS]] |

**Подробно в справочнике:**
- [[architecture#Hexagonal Architecture|Hexagonal Architecture]]

**Связанные темы:**
- [[03 DIP и Dependency Injection|DIP и Dependency Injection]]
