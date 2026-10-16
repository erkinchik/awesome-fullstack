---
status: 🔴 не начал
---
# Dual write и Outbox pattern

> [!core] Одной фразой
> Запись в базу и публикацию в брокер нельзя сделать одной транзакцией. Outbox решает это так: событие пишется в таблицу `outbox` в той же транзакции, что и бизнес-данные, а отдельный процесс потом публикует его в брокер.

## Как работает

**Проблема dual write.** Сервис делает две независимые операции, и между ними может случиться сбой:
- сначала `INSERT`, потом `publish`: заказ сохранён, процесс упал, событие потеряно навсегда;
- сначала `publish`, потом `INSERT`: событие ушло, а commit упал. Платёжный сервис списывает деньги за заказ, которого нет.

**Outbox:**
1. В одной транзакции пишем заказ и строку в `outbox` (тип события и payload).
2. Отдельный процесс (relay) читает неотправленные строки и публикует их в брокер.
3. После публикации отмечает строку `published = true`.

Relay бывает двух видов: polling (запрос к таблице раз в N секунд) и CDC — например, Debezium читает WAL базы и сам публикует новые строки.

## Пример: заказ и событие `order_created`

```ts
// orders.service.ts
async create(dto: CreateOrderDto) {
  return this.dataSource.transaction(async (m) => {
    const order = await m.save(Order, { ...dto, status: 'pending' });
    await m.save(Outbox, {
      event: 'order_created',
      payload: { orderId: order.id },
    });
    return order;
  });
}

// outbox.relay.ts
@Interval(1000)
async publishPending() {
  await this.dataSource.transaction(async (m) => {
    const rows: Outbox[] = await m.query(
      `SELECT * FROM outbox WHERE published = false
     ORDER BY created_at LIMIT 100 FOR UPDATE SKIP LOCKED`,
    );
    for (const row of rows) {
      await lastValueFrom(this.client.emit(row.event, row.payload));
      await m.update(Outbox, row.id, { published: true });
    }
  });
}
```

**Почему так:**
1. Заказ и событие коммитятся вместе. Откатилась транзакция — нет ни заказа, ни события.
2. Relay упал после `emit`, но до commit отметки — событие уйдёт повторно. Это at-least-once, поэтому consumer обязан быть идемпотентным: [[07 Гарантии доставки и идемпотентность|Гарантии доставки]].
3. `FOR UPDATE SKIP LOCKED` позволяет запустить relay на нескольких инстансах: каждый берёт свои строки и не ждёт чужие.
4. Отправленные строки периодически удаляют или переносят в архив, иначе таблица растёт без конца.

> [!interview] На собесе спросят
> - **«Почему не публиковать сразу после commit?»** Процесс может упасть между commit и publish, и событие потеряется. Outbox переносит публикацию в процесс, который повторяет попытки до успеха.
> - **«Polling или CDC?»** Polling проще, но даёт задержку в интервал опроса и нагружает базу. CDC быстрее и не трогает таблицу запросами, но это ещё одна система в эксплуатации.
> - **«Outbox заменяет Saga?»** Нет. Outbox гарантирует, что событие дойдёт до брокера. Saga координирует шаги между сервисами. Они работают вместе.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что такое проблема dual write? Приведи сценарий сбоя.
> - Как Outbox гарантирует, что событие не потеряется?
> - Почему с Outbox consumer всё равно должен быть идемпотентным?
> - Зачем relay читает outbox через `FOR UPDATE SKIP LOCKED`?
>
> Ответы — в [[Надёжность и консистентность — карточки|карточках]] (колода `arch/reliability`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[01 Idempotency key в API\|Idempotency key]] | [[00 Надёжность и консистентность\|Надёжность]] | [[03 Saga и компенсирующие транзакции\|Saga]] |

**Подробно в справочнике:**
- [[architecture#Outbox Pattern|Outbox Pattern]]

**Связанные темы:**
- [[05 Publisher confirms и durability|Publisher confirms]]
- [[00 PostgreSQL|PostgreSQL]]
