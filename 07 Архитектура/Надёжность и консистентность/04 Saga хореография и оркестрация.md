---
status: 🔴 не начал
---
# Saga: хореография и оркестрация

> [!core] Одной фразой
> В хореографии сервисы реагируют на события друг друга, и общего дирижёра нет. В оркестрации отдельный сервис-оркестратор знает все шаги и сам говорит каждому сервису, что делать.

## Как работает

**Хореография (события):**
1. order-service сохраняет заказ `PENDING` и публикует `order_created`.
2. payment-service ловит событие, списывает деньги и публикует `payment_completed` или `payment_failed`.
3. order-service ловит результат и ставит `CONFIRMED` или `CANCELLED`.

**Оркестрация (команды):** оркестратор по очереди вызывает `create_order`, `process_payment`, затем `confirm_order` или компенсацию `cancel_order`.

| | Хореография | Оркестрация |
|---|---|---|
| NestJS | `emit` + `@EventPattern` | `send` + `@MessagePattern` |
| Где логика | размазана по сервисам | в одном месте |
| Связанность | сервисы не знают друг о друге | сервисы знают оркестратор |
| Отладка | сложно увидеть весь процесс | процесс читается в коде |
| Подходит | 2–3 шага | много шагов и ветвлений |

## Пример: оркестратор, который переживает рестарт

```ts
async runCreateOrderSaga(userId: string, amount: number) {
  const order = await firstValueFrom(
    this.orders.send('create_order', { userId }),
  );
  await this.sagas.save({ id: order.id, step: 'ORDER_CREATED' });

  const payment = await firstValueFrom(
    this.payments.send('process_payment', {
      orderId: order.id,
      amount,
      idempotencyKey: order.id,
    }),
  );
  if (!payment.success) {
    await firstValueFrom(
      this.orders.send('cancel_order', { orderId: order.id }),
    ); // compensation
    await this.sagas.update(order.id, { step: 'CANCELLED' });
    return { orderId: order.id, status: 'cancelled' };
  }
  await firstValueFrom(
    this.orders.send('confirm_order', { orderId: order.id }),
  );
  await this.sagas.update(order.id, { step: 'CONFIRMED' });
  return { orderId: order.id, status: 'confirmed' };
}
```

**Почему так:**
1. Оркестратор записывает шаг в базу. Если он упал после `ORDER_CREATED`, после рестарта он найдёт зависшие saga и продолжит или откатит их. Без этого заказ навсегда останется `PENDING`.
2. Платёж вызывается с `idempotencyKey`. Если ответ не пришёл из-за timeout, неизвестно, списались ли деньги. Повтор с тем же ключом безопасен, а сразу отменять заказ нельзя.
3. Писать такой механизм руками сложно. В проде берут Temporal, AWS Step Functions или Camunda: они сами хранят состояние, делают retry и timeouts.

> [!interview] На собесе спросят
> - **«Что выбрать?»** Для двух-трёх сервисов и простого потока — хореографию. Для длинного процесса с ветвлениями — оркестрацию, в проде на Temporal.
> - **«Оркестратор — точка отказа?»** Да, поэтому он хранит состояние в базе, работает в нескольких экземплярах и продолжает saga после рестарта.
> - **«Чем опасна хореография?»** Циклическими зависимостями событий и тем, что весь процесс нигде не описан целиком. Нужен tracing по correlation id.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем хореография отличается от оркестрации?
> - Когда выбрать хореографию, а когда оркестрацию?
> - Зачем оркестратору хранить состояние saga в базе?
> - Что делать, если вызов платежа завершился по timeout?
>
> Ответы — в [[Надёжность и консистентность — карточки|карточках]] (колода `arch/reliability`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[03 Saga и компенсирующие транзакции\|Saga]] | [[00 Надёжность и консистентность\|Надёжность]] | [[05 Ledger вместо поля balance\|Ledger]] |

**Подробно в справочнике:**
- [[architecture#Choreography (Event-driven)|Choreography (Event-driven)]]
- [[architecture#Orchestration (Command-driven)|Orchestration (Command-driven)]]
- [[architecture#Choreography vs Orchestration|Choreography vs Orchestration]]
- [[architecture#Production tools|Production tools]]
