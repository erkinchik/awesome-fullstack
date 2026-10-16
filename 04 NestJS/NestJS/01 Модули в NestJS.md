---
status: 🔴 не начал
---
# Модули в NestJS: imports, exports и dynamic modules

> [!core] Одной фразой
> Модуль — это класс с `@Module()`, который собирает связанные controllers и providers в одну единицу. Наружу видно только то, что модуль явно положил в `exports`.

## Как работает

У `@Module()` четыре поля:
- `providers` — сервисы, которые Nest создаёт внутри этого модуля;
- `controllers` — контроллеры этого модуля;
- `imports` — другие модули, чьи **экспортированные** providers здесь нужны;
- `exports` — providers, которые получат модули, импортирующие этот.

Корневой `AppModule` — точка входа: от него Nest строит граф модулей и зависимостей.

**Инкапсуляция по умолчанию.** Provider без `exports` нельзя внедрить в другом модуле. Модули — singleton'ы: если `CatsModule` импортируют пять модулей, `CatsService` всё равно один.

**`@Global()`** делает экспорты модуля доступными везде без `imports`. Удобно для конфига и логгера, но ломает явные зависимости, поэтому применяют редко.

**Dynamic module** — статический метод, который возвращает `DynamicModule` с настройками. Соглашение: `forRoot()` — один раз в корне с общей конфигурацией, `forFeature()` — в каждом модуле со своей частью (например, репозитории TypeORM). Асинхронный вариант — `forRootAsync()` с `useFactory`.

## Пример

```ts
@Module({
  imports: [TypeOrmModule.forFeature([Cat])],
  controllers: [CatsController],
  providers: [CatsService],
  exports: [CatsService], // visible to modules that import CatsModule
})
export class CatsModule {}

@Module({
  imports: [
    TypeOrmModule.forRoot({
      type: 'postgres',
      url: process.env.DATABASE_URL,
    }),
    CatsModule,
  ],
})
export class AppModule {}
```

**Почему так:**
1. `TypeOrmModule.forRoot()` один раз создаёт подключение к базе для всего приложения.
2. `forFeature([Cat])` регистрирует репозиторий `Cat` только внутри `CatsModule`.
3. `CatsService` попал в `exports`, поэтому модуль, который импортирует `CatsModule`, может его внедрить.
4. Без `exports` Nest при старте упадёт с ошибкой «Nest can't resolve dependencies of …».

> [!interview] На собесе спросят
> - **«Чем `imports` отличается от `providers`?»** `providers` — то, что модуль создаёт сам. `imports` — модули, у которых он берёт уже готовые экспортированные providers.
> - **«Когда нужен `@Global()`?»** Для инфраструктуры, которая нужна почти везде: конфиг, логгер. Для бизнес-модулей — нет, иначе зависимости становятся неявными.
> - **«Как устроены `forRoot` / `forFeature`?»** Это статические методы, которые возвращают `DynamicModule` с providers, собранными из переданных настроек.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем `imports` отличается от `providers` в `@Module()`?
> - Почему сервис из одного модуля не внедряется в другой и как это исправить?
> - Когда оправдан `@Global()`, а когда нет?
> - Что такое dynamic module и зачем `forRoot` и `forFeature`?
>
> Ответы — в [[NestJS — карточки|карточках]] (колода `nestjs`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| — | [[00 NestJS\|NestJS]] | [[02 DI и providers в NestJS\|DI и providers]] |

**Подробно в справочнике:**
- [[nestjs#3. Modules 🟢|Modules]]
- [[nestjs#Dynamic Modules|Dynamic Modules]]
