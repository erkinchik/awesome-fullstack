---
status: 🔴 не начал
---
# Lost update и SELECT FOR UPDATE

> [!core] Одной фразой
> Lost update — две транзакции прочитали одно значение, посчитали новое в коде и обе записали, и одна запись затёрла другую. Лечится атомарным `UPDATE` или блокировкой строки через `SELECT ... FOR UPDATE`.

## Как работает

Проблема в шаблоне «прочитать → посчитать в приложении → записать». Read Committed от неё **не спасает**: оба чтения честно видят закоммиченное значение.

Три способа исправить, от простого к сложному:
1. **Атомарный `UPDATE`** — считать в базе: `SET balance = balance - 30`. PostgreSQL блокирует строку и берёт её актуальную версию. Выбирай его, если изменение помещается в один запрос.
2. **Пессимистичная блокировка** — `SELECT ... FOR UPDATE` в начале транзакции. Строка заблокирована до `COMMIT` / `ROLLBACK`, остальные ждут.
3. **Оптимистичная блокировка** — колонка `version`, см. [[06 Оптимистичная блокировка|следующую страницу]].

## Пример: два списания с баланса 100

**Без блокировки** — списали 30 и 20, а баланс 80 вместо 50:

| Шаг | Сессия A (−30) | Сессия B (−20) |
|---|---|---|
| 1 | `SELECT balance ...` → 100 | `SELECT balance ...` → 100 |
| 2 | `UPDATE ... SET balance = 70` | |
| 3 | `COMMIT;` | `UPDATE ... SET balance = 80` |
| 4 | | `COMMIT;` → списание A потеряно |

**С `FOR UPDATE`:**

```ts
await client.query('BEGIN');
const { rows } = await client.query(
  'SELECT balance FROM accounts WHERE id = $1 FOR UPDATE',
  [accountId],
); // B blocks here until A commits, then reads the fresh value
const balance = Number(rows[0].balance);
if (balance < amount) throw new Error('Insufficient funds');
await client.query('UPDATE accounts SET balance = $1 WHERE id = $2', [
  balance - amount,
  accountId,
]);
await client.query('COMMIT');
```

**Почему так:**
1. A взял блокировку строки. `SELECT ... FOR UPDATE` в сессии B **ждёт**.
2. A закоммитил 70 и снял блокировку.
3. B получает блокировку и читает **уже 70**, а не 100. Записывает 50.
4. Проверка «хватает ли денег» тоже стала надёжной: между проверкой и записью никто не вклинится.

> [!interview] На собесе спросят
> - **«Read Committed защищает от lost update?»** Нет, если считаешь в коде. Атомарный `UPDATE ... SET x = x - 30` защищает: при конфликте PostgreSQL ждёт и применяет изменение к новой версии строки. На Repeatable Read второй `UPDATE` упадёт с `40001`.
> - **«Когда держится блокировка `FOR UPDATE`?»** До конца транзакции. Без `BEGIN` (в autocommit) она снимается сразу после запроса и ничего не защищает.
> - **«Какие ещё бывают блокировки строк?»** `FOR NO KEY UPDATE` — слабее, не мешает внешним ключам ссылаться на строку. `FOR SHARE` — читать и тоже брать `FOR SHARE` можно, менять нельзя. С `GROUP BY` и агрегатами их использовать нельзя.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Покажи lost update на двух списаниях с баланса 100.
> - Какие три способа защиты от lost update ты знаешь и какой выбрать первым?
> - Что делает `SELECT ... FOR UPDATE` и до какого момента держится блокировка?
> - Почему `FOR UPDATE` без открытой транзакции бесполезен?
>
> Ответы — в [[PostgreSQL — карточки|карточках]] (колода `postgres`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[04 MVCC и VACUUM\|MVCC и VACUUM]] | [[00 PostgreSQL\|PostgreSQL]] | [[06 Оптимистичная блокировка\|Оптимистичная блокировка]] |

**Подробно в справочнике:**
- [[sql#7. Deadlocks|Deadlocks: SELECT FOR UPDATE]]
- [[sql#6. Isolation Levels|Isolation Levels]]

**Связанные темы:**
- [[02 Race condition|Race condition]]
