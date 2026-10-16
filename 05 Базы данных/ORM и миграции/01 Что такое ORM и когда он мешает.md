---
status: 🔴 не начал
---
# Что такое ORM и когда он мешает

> [!core] Одной фразой
> ORM превращает строки таблиц в объекты кода и сам пишет SQL для типовых операций. Это ускоряет CRUD, но прячет от тебя реальные запросы, поэтому сложные и горячие запросы пишут на SQL.

## Как работает

Три уровня абстракции над базой:

| Уровень | Пример | Что пишешь ты |
|---|---|---|
| **Raw SQL** | `pg`, `prisma.$queryRaw`, `dataSource.query` | SQL целиком, параметры через `$1` |
| **Query builder** | Knex, Kysely, `createQueryBuilder` в TypeORM | цепочку методов, по которой собирается SQL |
| **ORM** | TypeORM, Prisma, MikroORM | работу с объектами: `find`, `save`, связи |

Два классических паттерна ORM:
- **Active Record** — сущность сама умеет сохраняться: `await user.save()`. Просто, но логика и доступ к базе смешаны в одном классе.
- **Data Mapper** — сущность — обычный объект, а сохраняет её репозиторий: `await userRepo.save(user)`. Логику проще тестировать. В NestJS обычно выбирают этот вариант.

TypeORM поддерживает оба паттерна (`BaseEntity` для Active Record, `Repository` для Data Mapper).

**Leaky abstraction** (протекающая абстракция): ORM обещает «работай с объектами», но производительность всё равно зависит от SQL. Обращение к связи выглядит как чтение поля, а отправляет запрос. Поэтому знать SQL всё равно нужно.

## Пример: отчёт, который ORM не потянет

```ts
// ✅ ORM: simple CRUD, typed result
const users = await userRepo.find({
  where: { isActive: true },
  take: 20,
});

// ✅ Raw SQL: report with window function, still parameterized
const rows = await dataSource.query(
  `SELECT user_id, amount,
          SUM(amount) OVER (PARTITION BY user_id ORDER BY created_at) AS running_total
   FROM payments WHERE created_at > $1`,
  [from],
);
```

**Почему так:**
1. Для простой выборки ORM даёт типы, параметризацию и меньше кода.
2. Оконные функции, `JSONB`-операторы, `ON CONFLICT`, CTE ORM выражает плохо или не выражает вовсе. Такой запрос проще и быстрее написать на SQL.
3. Raw SQL тоже параметризован (`$1`), а не склеен из строк, поэтому SQL injection не появляется.

> [!interview] На собесе спросят
> - **«ORM или SQL?»** Прагматично: ORM для CRUD и простых фильтров, SQL для отчётов, сложных JOIN'ов и горячих запросов. Решение принимаю по `EXPLAIN ANALYZE`, а не по вкусу.
> - **«Active Record или Data Mapper?»** Data Mapper: сущность не зависит от базы, репозиторий легко подменить в тестах.
> - **«ORM защищает от SQL injection?»** Только пока не склеиваешь строки сам. ``dataSource.query(`... ${id}`)`` уязвим и в ORM.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем ORM отличается от query builder и raw SQL?
> - Чем Active Record отличается от Data Mapper?
> - Что значит «ORM — протекающая абстракция»?
> - Когда стоит отказаться от ORM и написать SQL?
>
> Ответы — в [[ORM и миграции — карточки|карточках]] (колода `orm`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| — | [[00 ORM и миграции\|ORM и миграции]] | [[02 TypeORM и Prisma\|TypeORM и Prisma]] |

**Подробно в справочнике:**
- [[sql#23. ORM vs Raw SQL|ORM vs Raw SQL]]

**Связанные темы:**
- [[13 Оконные функции SQL|Оконные функции SQL]]
