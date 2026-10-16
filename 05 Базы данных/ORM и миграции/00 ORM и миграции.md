---
tags: [карта-бэкенда]
---
# ORM и миграции

> **Одной фразой:** ORM — слой между кодом и базой, который превращает строки таблиц в объекты и пишет SQL за тебя, а миграции — версионированные изменения схемы, которые одинаково применяются на всех средах. На собесе проверяют, понимаешь ли ты, какой SQL стоит за вызовом ORM и как поменять схему на проде, не уронив сервис.

Для чего используют: доступ к PostgreSQL из NestJS (TypeORM, Prisma), транзакции и блокировки без ручного SQL, изменение схемы через CI/CD, начальные данные для разработки и тестов.

## Читай по порядку

1. [[01 Что такое ORM и когда он мешает|Что такое ORM и когда он мешает]]
2. [[02 TypeORM и Prisma|TypeORM и Prisma — в чём разница]]
3. [[03 Транзакции и блокировки через ORM|Транзакции и блокировки через ORM]]
4. [[04 Ловушки ORM|Ловушки ORM — N+1, eager, synchronize, пул]]
5. [[05 Миграции схемы БД|Миграции схемы БД]]
6. [[06 Миграции без простоя|Миграции без простоя — expand и contract]]
7. [[07 Seed и тестовые данные|Seed и тестовые данные]]

## Прогресс

```dataview
TABLE WITHOUT ID status AS "Статус", length(rows) AS "Тем"
FROM "05 Базы данных/ORM и миграции"
WHERE status
GROUP BY status
```

```dataview
TABLE WITHOUT ID file.link AS "Тема", status AS "Статус"
FROM "05 Базы данных/ORM и миграции"
WHERE status
SORT file.name ASC
```

Статус меняешь в свойствах страницы (поле `status` вверху): `🔴 не начал` → `🟡 повторить` → `🟢 знаю`.

## Самое важное, если времени нет
Страницы **3, 4 и 6** — транзакции через ORM, ловушки и миграции без простоя. Именно на них проверяют опыт работы с продом.

## Проверка
В конце каждой страницы — вопросы, на которые нужно ответить вслух. Ответы спрятаны в [[ORM и миграции — карточки|карточках]]: `Cmd+P` → «Spaced Repetition: Review flashcards from all notes» → колода `orm`.

## Материалы
В [awesome-backend](https://github.com/zhashkevych/awesome-backend) по ORM и миграциям ссылок нет, поэтому — официальная документация:
- [TypeORM: Migrations](https://typeorm.io/docs/migrations/why/)
- [Prisma ORM 7: Transactions](https://www.prisma.io/docs/orm/v7/prisma-client/queries/transactions)
- [PostgreSQL: ALTER TABLE — какие блокировки берёт каждая форма](https://www.postgresql.org/docs/current/sql-altertable.html)

## Связи на карте
**Опирается на:** [[00 PostgreSQL|SQL и PostgreSQL]] · [[00 NestJS|NestJS]]

---
**Подробно в справочнике:**
- [[sql#23. ORM vs Raw SQL|ORM vs Raw SQL]]
- [[sql#30. Database Migrations Best Practices|Database Migrations Best Practices]]

**Связанные темы:**
- [[17 Проблема N+1 запросов|Проблема N+1 запросов]]
- [[06 Тесты с реальной базой и Testcontainers|Тесты с реальной базой]]

**Назад:** [[00 Старт|Старт]]
