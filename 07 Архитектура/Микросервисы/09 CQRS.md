---
status: 🔴 не начал
---
# CQRS: раздельные модели записи и чтения

> [!core] Одной фразой
> CQRS разделяет код, который меняет данные (commands), и код, который их читает (queries). У чтения появляется своя модель, а часто и своя база, заточенная под нужные запросы.

## Как работает

- **Command** меняет состояние и почти ничего не возвращает: `CreateOrder`, `CancelOrder`. Работает с нормализованной моделью и проверяет бизнес-правила.
- **Query** только читает: `GetOrderSummary`, `ListOrders`. Читает денормализованную модель, где всё уже собрано под экран.

**Уровни:**
1. Разные классы и модели, одна база. Дёшево и уже полезно.
2. Отдельная база для чтения (Elasticsearch, MongoDB, Redis). Она обновляется событиями из стороны записи с задержкой — eventual consistency.

**Когда нужен:** чтений намного больше, чем записей; сложный поиск и агрегаты; чтение и запись масштабируются по-разному; используется Event Sourcing.

**Когда не нужен:** простой CRUD. Две модели и синхронизация между ними окупаются не всегда.

## Пример: сводка заказа

```ts
// command side: rich model, rules, one aggregate per transaction
async handle(cmd: CreateOrderCommand) {
  const order = Order.create(cmd);
  await this.dataSource.transaction(async (m) => {
    await m.save(order);
    await m.save(Outbox, {
      event: 'order_created',
      payload: order.toEvent(),
    });
  });
}

// projection: keeps the flat read table up to date
@EventPattern('order_created')
async project(@Payload() e: OrderCreatedEvent) {
  await this.readDb.query(
    `INSERT INTO order_summaries (id, customer_name, total, items_count, status)
   VALUES ($1, $2, $3, $4, 'pending') ON CONFLICT (id) DO NOTHING`,
    [e.orderId, e.customerName, e.total, e.items.length],
  );
}

// query side: one flat SELECT, no joins
getSummary(id: string) {
  return this.readDb.query(
    'SELECT * FROM order_summaries WHERE id = $1',
    [id],
  );
}
```

**Почему так:**
1. Запись проверяет правила на полной модели, а чтение берёт готовую строку без JOIN'ов.
2. Событие уходит через outbox, поэтому read model не пропустит заказ.
3. `ON CONFLICT DO NOTHING` делает проекцию идемпотентной при повторной доставке.
4. Между commit и обновлением `order_summaries` проходит время. Только что созданный заказ может не сразу появиться в списке.

> [!interview] На собесе спросят
> - **«Пользователь создал заказ, а в списке его нет. Что делать?»** Вернуть созданные данные прямо из command и показать их на клиенте, или читать этого пользователя из модели записи, пока проекция не догонит.
> - **«CQRS обязательно с Event Sourcing?»** Нет. Они часто идут вместе, но CQRS работает и с обычной базой.
> - **«Как перестроить read model?»** Очистить и заново прогнать события через проекцию. Поэтому проекции делают идемпотентными.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что такое CQRS и чем command отличается от query?
> - Когда CQRS оправдан, а когда лишний?
> - Как обновляется read model и какая задержка при этом появляется?
> - Как быть, если пользователь не видит только что созданный заказ?
>
> Ответы — в [[Микросервисы — карточки|карточках]] (колода `arch/microservices`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[08 Hexagonal architecture\|Hexagonal]] | [[00 Микросервисы\|Микросервисы]] | [[10 Event Sourcing\|Event Sourcing]] |

**Подробно в справочнике:**
- [[architecture#CQRS|CQRS]]
