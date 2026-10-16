---
status: 🔴 не начал
---
# DynamoDB

> [!core] Одной фразой
> DynamoDB — управляемая key-value и документная база AWS с предсказуемой задержкой на любом объёме. Серверов нет, но доступ к данным нужно продумать заранее: запросы идут только по ключам и индексам.

## Как работает

**Ключи.**
- **Partition key** — по его хэшу DynamoDB решает, в какой внутренней партиции лежит элемент.
- **Sort key** (необязательный) — порядок элементов с одним partition key. По нему работают `Query` с условиями `begins_with`, `between`, `>`.
- `Scan` читает всю таблицу. В продовых запросах его избегают.

**Вторичные индексы.**
- **GSI** — другой partition key и sort key. Можно добавить в любой момент, у него своя ёмкость. Чтение только eventually consistent.
- **LSI** — тот же partition key, другой sort key. Создаётся только вместе с таблицей, поддерживает strongly consistent чтение.

**Режимы ёмкости.**
- **On-demand** — платишь за каждый запрос, масштабирование автоматическое. Подходит для непредсказуемой нагрузки.
- **Provisioned** — заранее задаёшь RCU и WCU, можно с auto scaling. Дешевле при ровной нагрузке.

**Hot partition.** У одной партиции есть предел: около 3000 RCU и 1000 WCU в секунду. Если все пишут в один ключ (`status = "active"`, текущая дата), запросы начнут отклоняться с throttling, сколько бы ёмкости ни было у таблицы.

**Остальное:** conditional writes (`ConditionExpression`) для оптимистичной блокировки; `TransactWriteItems` — до 100 действий атомарно, вдвое дороже обычной записи; DynamoDB Streams отдают изменения элементов для триггеров и синхронизации; TTL удаляет старые элементы; размер элемента до 400 KB.

## Когда выбирать, а когда нет

- **Да:** проект на AWS, известные шаблоны доступа, нужна стабильная задержка без администрирования. Корзины, сессии, профили, idempotency keys.
- **Нет:** ad-hoc запросы и аналитика, сложные связи, большие файлы (их в S3, в базе только ссылка), желание не зависеть от AWS.

## Пример: бронирование места без двойной продажи

```ts
await ddb.send(
  new UpdateCommand({
    TableName: 'app',
    Key: { PK: 'EVENT#42', SK: 'SEAT#A7' },
    UpdateExpression: 'SET holder = :u, heldUntil = :t',
    ConditionExpression:
      'attribute_not_exists(holder) OR heldUntil < :now',
    ExpressionAttributeValues: {
      ':u': userId,
      ':t': now + 600,
      ':now': now,
    },
  }),
);
```

**Почему так:**
1. Single-table design: события, места и заказы лежат в одной таблице с общими `PK`/`SK`. Один `Query` по `PK = EVENT#42` отдаёт событие вместе со всеми местами.
2. `ConditionExpression` проверяет и пишет атомарно. Второй покупатель получит `ConditionalCheckFailedException`, а не перезапишет бронь.
3. `heldUntil` освобождает место, если пользователь не оплатил за 10 минут, без отдельного lock-сервиса.
4. Оплату и создание заказа связывают `TransactWriteItems`, а Streams отправляют событие в почту и аналитику.

> [!interview] На собесе спросят
> - **«GSI или LSI?»** Почти всегда GSI: его можно добавить позже. LSI нужен, только если требуется strongly consistent чтение по другому sort key.
> - **«Как бороться с hot partition?»** Выбрать ключ с большим разбросом значений, добавить к ключу суффикс (write sharding), кэшировать горячие чтения в DAX или Redis.
> - **«Зачем single-table design?»** Чтобы получить связанные сущности одним запросом без JOIN. Цена — сложная схема ключей, её трудно менять.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем partition key отличается от sort key в DynamoDB?
> - Чем GSI отличается от LSI?
> - Что такое hot partition в DynamoDB и как её избежать?
> - Как в DynamoDB не продать одно место дважды?
>
> Ответы — в [[Ключевые технологии — карточки|карточках]] (колода `sd/tech`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[02 Cassandra и wide-column базы\|Cassandra]] | [[00 Ключевые технологии\|Технологии]] | [[04 Temporal и workflow engines\|Temporal]] |

**Подробно в документации:**
- [DynamoDB: Core components](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html)
- [DynamoDB: Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html)

**Связанные темы:**
- [[00 MongoDB|MongoDB]]
- [[00 Redis|Redis]]
