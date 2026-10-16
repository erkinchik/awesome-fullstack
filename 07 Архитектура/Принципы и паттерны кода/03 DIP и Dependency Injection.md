---
status: 🔴 не начал
---
# DIP и Dependency Injection

> [!core] Одной фразой
> DIP: бизнес-логика зависит от интерфейсов, а не от конкретных классов. Dependency Injection — способ это сделать: зависимости передают снаружи, а не создают внутри.

## Как работает

Три похожих термина, которые часто путают:
- **DIP (Dependency Inversion Principle)** — принцип. Модули верхнего уровня (`OrderService`) не зависят от нижнего (`PostgresDatabase`). Оба зависят от абстракции (`OrderRepository`).
- **DI (Dependency Injection)** — техника. Объект получает зависимости через конструктор, а не делает `new` внутри.
- **IoC-контейнер** — инструмент. Сам создаёт объекты и собирает дерево зависимостей. В NestJS это делает модульная система, подробнее — в [[00 NestJS|NestJS]].

Главная выгода — тесты: вместо реальной базы и почты подставляют фейки.

## Пример

```ts
// ❌ hard dependencies: can't test without real Postgres and Stripe
class OrderService {
  private db = new PostgresDatabase();
  private payments = new StripeClient();
}

// ✅ depends on abstractions, receives them from outside
interface OrderRepository {
  save(order: Order): Promise<void>;
}
interface PaymentGateway {
  charge(amount: number): Promise<void>;
}

class OrderService {
  constructor(
    private readonly orders: OrderRepository,
    private readonly payments: PaymentGateway,
  ) {}

  async place(order: Order) {
    await this.payments.charge(order.total);
    await this.orders.save(order);
  }
}

// test: no database, no network
const service = new OrderService(
  new InMemoryOrderRepository(),
  new FakePaymentGateway(),
);
```

**Почему так:**
1. «Инверсия» в том, что интерфейс `OrderRepository` принадлежит бизнес-слою. Инфраструктура подстраивается под него, а не наоборот.
2. Замена Stripe на другого провайдера — новый класс и одна строка в конфигурации DI. `OrderService` не меняется, это и есть OCP.
3. Создание объектов вынесено в одно место, поэтому зависимости видны в сигнатуре конструктора, а не спрятаны внутри.

> [!interview] На собесе спросят
> - **«DI и DIP — одно и то же?»** Нет. DIP — принцип о направлении зависимостей, DI — техника передачи зависимостей. DI без интерфейсов DIP не даёт.
> - **«Зачем DI, если можно замокать модуль через `jest.mock`?»** `jest.mock` подменяет импорт глобально и привязывает тест к структуре файлов. С DI зависимость видна в конструкторе и подменяется явно.
> - **«Что такое Service Locator и чем он хуже?»** Класс сам достаёт зависимости из глобального реестра. Зависимости не видны в сигнатуре, это скрытая связность.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем отличаются DIP, DI и IoC-контейнер?
> - Что именно «инвертируется» в Dependency Inversion?
> - Как DI помогает в unit-тестах?
> - Чем Service Locator хуже внедрения через конструктор?
>
> Ответы — в [[Принципы и паттерны кода — карточки|карточках]] (колода `arch/principles`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[02 SOLID — LSP и ISP\|LSP и ISP]] | [[00 Принципы и паттерны кода\|Принципы и паттерны]] | [[04 Паттерн Repository\|Repository]] |

**Подробно в справочнике:**
- [[architecture#D — Dependency Inversion Principle|D — Dependency Inversion Principle]]
- [[architecture#Dependency Injection|Dependency Injection]]

**Связанные темы:**
- [[00 NestJS|DI в NestJS]]
