---
status: 🔴 не начал
---
# Ledger: журнал проводок вместо поля balance

> [!core] Одной фразой
> Баланс не хранят одним изменяемым числом. Каждое движение денег — новая строка в журнале проводок, баланс — сумма строк, а строки никогда не меняют и не удаляют.

## Как работает

**Антипаттерн:** столбец `users.balance`, который меняют через `UPDATE`. Нет истории, нельзя объяснить, откуда взялось число, а при конкурентных запросах легко потерять обновление.

**Ledger (журнал):**
- таблица только на добавление (append-only): `UPDATE` и `DELETE` запрещены;
- баланс счёта = `SUM(amount)` по его строкам;
- ошибочную операцию не удаляют, а добавляют **сторнирующую проводку** с обратным знаком;
- суммы хранят в `NUMERIC`, никогда не во float.

**Double-entry:** каждая бизнес-операция — минимум две строки, которые в сумме дают ноль. Деньги не появляются из ниоткуда: списание с игрока всегда равно зачислению на счёт казино.

## Пример: ставка и её отмена

```sql
CREATE TABLE ledger_transactions (
  id              BIGINT PRIMARY KEY,
  idempotency_key TEXT NOT NULL UNIQUE,
  created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE TABLE ledger_entries (
  id             BIGSERIAL PRIMARY KEY,
  transaction_id BIGINT NOT NULL REFERENCES ledger_transactions(id),
  account_id     BIGINT NOT NULL,
  amount         NUMERIC(20,4) NOT NULL  -- signed: +credit / -debit
);

-- bet of 50: player 42 pays, house account 1 receives; entries sum to zero
INSERT INTO ledger_transactions (id, idempotency_key) VALUES (1, 'bet-777');
INSERT INTO ledger_entries (transaction_id, account_id, amount)
VALUES (1, 42, -50.00), (1, 1, 50.00);

-- bet cancelled: never UPDATE or DELETE, post a reversal
INSERT INTO ledger_transactions (id, idempotency_key) VALUES (2, 'bet-777-reversal');
INSERT INTO ledger_entries (transaction_id, account_id, amount)
VALUES (2, 42, 50.00), (2, 1, -50.00);

SELECT COALESCE(SUM(amount), 0) FROM ledger_entries WHERE account_id = 42;
```

**Почему так:**
1. По журналу можно объяснить любой баланс: какие операции, когда и почему.
2. Отмена — отдельная проводка, поэтому след ошибки и её исправления остаётся для аудита.
3. Инвариант double-entry проверяется запросом: `GROUP BY transaction_id HAVING SUM(amount) <> 0` должен вернуть пусто.
4. `idempotency_key UNIQUE`: если событие ставки придёт дважды, вторая вставка упадёт на constraint. См. [[01 Idempotency key в API|Idempotency key]].

> [!interview] На собесе спросят
> - **«Почему не float?»** `0.1 + 0.2 !== 0.3`: двоичная дробь теряет копейки. Нужен `NUMERIC` в базе и целые минимальные единицы или decimal-библиотека в коде.
> - **«`SUM` по миллионам строк — медленно?»** Храню снапшот: баланс = последний снапшот + сумма проводок после него. Или поддерживаю столбец баланса в той же транзакции. Основным хранилищем остаётся журнал, баланс — только кэш.
> - **«Услышал "кошелёк" или "баланс ставок" — что предложишь?»** Ledger: баланс через `SUM`, сторнирующие проводки, никаких удалений, idempotency key на каждую операцию.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем плох изменяемый столбец `balance`?
> - Что такое ledger и как в нём отменить операцию?
> - Что такое double-entry и какой инвариант он даёт?
> - Как считать баланс быстро, если записей миллионы?
>
> Ответы — в [[Надёжность и консистентность — карточки|карточках]] (колода `arch/reliability`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[04 Saga хореография и оркестрация\|Хореография и оркестрация]] | [[00 Надёжность и консистентность\|Надёжность]] | [[06 Списание денег без гонок\|Списание без гонок]] |

**Подробно в справочнике:**
- [[architecture#Ledger Strategy (Financial Balances)|Ledger Strategy (Financial Balances)]]
