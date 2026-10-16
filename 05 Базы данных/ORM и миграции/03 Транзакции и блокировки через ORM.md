---
status: 🔴 не начал
---
# Транзакции и блокировки через ORM

> [!core] Одной фразой
> Транзакция в ORM — колбэк: всё, что сделано через переданный в него `manager` или `tx`, коммитится вместе, а исключение откатывает всё. Блокировки — те же `FOR UPDATE` и колонка `version`, только вызванные через API ORM.

## Как работает

**TypeORM:** `dataSource.transaction(async (manager) => ...)`. Все запросы внутри — **только через `manager`**. Запрос через обычный `userRepo` уйдёт по другому соединению, вне транзакции.

**Prisma 7:**
- `prisma.$transaction([q1, q2])` — массив независимых запросов;
- `prisma.$transaction(async (tx) => ...)` — интерактивная транзакция с логикой между запросами. Есть `timeout` (по умолчанию 5 с) и `maxWait` (2 с).

**Пессимистичная блокировка** ([[05 Lost update и SELECT FOR UPDATE|FOR UPDATE]]):
- TypeORM: `.setLock('pessimistic_write')` в QueryBuilder или `lock: { mode: 'pessimistic_write' }` в `findOne`;
- Prisma: отдельного API нет, пишут `tx.$queryRaw` с `SELECT ... FOR UPDATE`.

**Оптимистичная блокировка** ([[06 Оптимистичная блокировка|Оптимистичная блокировка]]):
- TypeORM: `@VersionColumn` увеличивает версию при каждом `save`, но **сам не проверяет её при записи**. Надёжная проверка — `UPDATE ... WHERE version = :v` и `affected === 1`;
- Prisma: `updateMany({ where: { id, version }, data: { version: { increment: 1 } } })` и проверка `count`.

## Пример: списание с блокировкой строки

```ts
// TypeORM
await dataSource.transaction(async (manager) => {
  const acc = await manager
    .getRepository(Account)
    .createQueryBuilder('a')
    .setLock('pessimistic_write') // SELECT ... FOR UPDATE
    .where('a.id = :id', { id })
    .getOneOrFail();
  if (acc.balance < amount)
    throw new BadRequestException('Insufficient funds');
  await manager.decrement(Account, { id }, 'balance', amount);
});

// Prisma 7
await prisma.$transaction(async (tx) => {
  const [acc] = await tx.$queryRaw<{ balance: number }[]>`
    SELECT balance FROM accounts WHERE id = ${id} FOR UPDATE`;
  if (acc.balance < amount)
    throw new BadRequestException('Insufficient funds');
  await tx.account.update({
    where: { id },
    data: { balance: { decrement: amount } },
  });
});
```

**Почему так:**
1. `FOR UPDATE` блокирует строку до конца транзакции: второе списание ждёт и читает уже новый баланс.
2. Исключение внутри колбэка откатывает транзакцию, в том числе блокировку.
3. В Prisma шаблонная строка `$queryRaw` параметризует `${id}`, это не склейка.

> [!interview] На собесе спросят
> - **«Почему внутри транзакции нельзя использовать обычный репозиторий?»** Он берёт другое соединение из пула. Его запросы не видят незакоммиченных изменений и не откатываются вместе с транзакцией.
> - **«Что не так с `@VersionColumn`?»** `save()` просто увеличивает версию. Опция `lock: { mode: 'optimistic', version }` в `findOne` проверяет версию только при чтении. Конфликт при записи нужно ловить своим `UPDATE ... WHERE version`.
> - **«Чем опасна долгая интерактивная транзакция?»** Держит соединение и блокировки. Внешние вызовы (HTTP, очереди) внутри транзакции делать нельзя.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Как открыть транзакцию в TypeORM и в Prisma?
> - Почему внутри `dataSource.transaction` всё нужно делать через `manager`?
> - Как взять `SELECT ... FOR UPDATE` в TypeORM и в Prisma?
> - Защищает ли `@VersionColumn` в TypeORM от lost update сам по себе?
>
> Ответы — в [[ORM и миграции — карточки|карточках]] (колода `orm`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[02 TypeORM и Prisma\|TypeORM и Prisma]] | [[00 ORM и миграции\|ORM и миграции]] | [[04 Ловушки ORM\|Ловушки ORM]] |

**Подробно в справочнике:**
- [[sql#5. Transactions and ACID Properties|Transactions and ACID Properties]]

**Связанные темы:**
- [[07 Deadlock и порядок блокировок|Deadlock и порядок блокировок]]
