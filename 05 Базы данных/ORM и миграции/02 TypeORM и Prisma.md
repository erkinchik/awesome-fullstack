---
status: 🔴 не начал
---
# TypeORM и Prisma

> [!core] Одной фразой
> В TypeORM схема описывается классами с декораторами, в Prisma — отдельным файлом `schema.prisma`, из которого генерируется типизированный клиент. Отсюда и главная разница: у Prisma типы результата точнее, у TypeORM больше гибкости.

## Как работает

**TypeORM** — code-first:
- сущность — класс с `@Entity`, `@Column`, `@ManyToOne`;
- запросы через `Repository` (`find`, `save`) или `createQueryBuilder`;
- в NestJS подключается через `TypeOrmModule.forRoot()` и `forFeature([User])`.

**Prisma** — schema-first:
- модели в `schema.prisma`, команда `prisma generate` создаёт клиент;
- запросы — простые объекты: `prisma.user.findMany({ where, include })`;
- тип результата выводится из запроса: что не выбрал в `select` / `include`, того нет и в типе.

**Drizzle** — третий вариант: схема на TypeScript, API близок к SQL (`db.select().from(users).where(...)`), миграции — SQL-файлы от `drizzle-kit generate`. Ближе к query builder, чем к классическому ORM.

| | TypeORM | Prisma |
|---|---|---|
| Где схема | классы-сущности с декораторами | `schema.prisma` |
| Типы результата | тип сущности целиком, даже если связь не загружена | точный тип под `select` / `include` |
| Связи | `relations`, `leftJoinAndSelect`, eager / lazy | `include`, вложенные `create` / `connect` |
| Транзакции | `dataSource.transaction(manager => ...)` | `prisma.$transaction([...])` или колбэк |
| Сложный SQL | QueryBuilder, `query()` | `$queryRaw` |

## Пример: пользователь с заказами

```ts
// TypeORM: type is User, orders is typed as Order[] even when not loaded
const user = await userRepo.findOne({
  where: { id },
  relations: { orders: true },
});

// Prisma: type includes orders only because of include
const user2 = await prisma.user.findUnique({
  where: { id },
  include: { orders: true },
});
```

**Почему так:**
1. В TypeORM поле `orders` объявлено в классе, поэтому компилятор считает, что оно есть всегда. Забыл `relations` — получишь `undefined` в рантайме без ошибки типов.
2. Prisma строит тип из аргументов запроса. Без `include` обращение к `user2.orders` — ошибка компиляции.
3. Цена Prisma — шаг генерации: после изменения схемы нужно перезапустить `prisma generate`.

> [!interview] На собесе спросят
> - **«Что выбрать в новом проекте?»** Prisma — когда важны типы и простой CRUD. TypeORM — когда нужен Data Mapper с классами и гибкий QueryBuilder. Drizzle — когда хочется писать почти SQL, но с типами.
> - **«Как Prisma работает с NestJS?»** Обычно через `PrismaService extends PrismaClient`, который подключается в `onModuleInit`. Отдельного `forFeature` нет.
> - **«Есть ли `$transaction` в Prisma 8?»** В Prisma 8 (на осень 2026 — release candidate) его заменил `db.transaction(async (tx) => ...)`. Здесь примеры для Prisma 7, она основная в проектах.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем подход TypeORM отличается от подхода Prisma?
> - Почему в Prisma типы результата точнее, чем в TypeORM?
> - Что такое Drizzle и чем он отличается от Prisma?
>
> Ответы — в [[ORM и миграции — карточки|карточках]] (колода `orm`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[01 Что такое ORM и когда он мешает\|Что такое ORM]] | [[00 ORM и миграции\|ORM и миграции]] | [[03 Транзакции и блокировки через ORM\|Транзакции и блокировки]] |

**Подробно в справочнике:**
- [[sql#23. ORM vs Raw SQL|ORM vs Raw SQL]]
- [[nestjs#Dynamic Modules|NestJS: Dynamic Modules (forRoot / forFeature)]]

**Подробно в документации:**
- [Prisma ORM 7](https://www.prisma.io/docs/v7/getting-started)
- [Drizzle Kit](https://orm.drizzle.team/docs/kit-overview)
