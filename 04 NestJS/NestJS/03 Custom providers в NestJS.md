---
status: 🔴 не начал
---
# Custom providers: useClass, useValue, useFactory, useExisting

> [!core] Одной фразой
> Запись `providers: [CatsService]` — сокращение. Полная форма `{ provide, use… }` позволяет внедрить значение, результат функции или другую реализацию под тем же токеном.

## Как работает

| Вариант | Что внедряется | Когда нужен |
|:---|:---|:---|
| `useClass` | экземпляр указанного класса | подменить реализацию: `Logger` → `JsonLogger` |
| `useValue` | готовый объект или значение | конфиг, константа, мок в тесте |
| `useFactory` | результат функции, можно `async` | объект зависит от других providers или от I/O |
| `useExisting` | ссылка на уже существующий provider | alias: второй токен для того же экземпляра |

**`useFactory`** получает аргументы из массива `inject`. Если фабрика `async`, Nest **дождётся** её результата до старта приложения. Поэтому так создают подключения к базе или Redis.

**Токены.** Строка проще, но возможны совпадения имён. `Symbol` или `InjectionToken` уникальны. Строку выносят в константу, чтобы не опечататься.

**`APP_GUARD`, `APP_PIPE`, `APP_INTERCEPTOR`, `APP_FILTER`** — специальные токены. Provider под таким токеном становится глобальным guard'ом, pipe и т. д. и при этом получает DI.

## Пример: подключение к Redis через фабрику

```ts
export const REDIS = Symbol('REDIS');

@Module({
  providers: [
    {
      provide: REDIS,
      useFactory: async (config: ConfigService) => {
        const client = new Redis(config.getOrThrow<string>('REDIS_URL'));
        await client.ping(); // fail fast on startup
        return client;
      },
      inject: [ConfigService],
    },
  ],
  exports: [REDIS],
})
export class RedisModule {}

// usage
constructor(@Inject(REDIS) private readonly redis: Redis) {}
```

**Почему так:**
1. `inject: [ConfigService]` — Nest передаст `ConfigService` первым аргументом фабрики.
2. Фабрика асинхронная, поэтому приложение не начнёт принимать запросы, пока Redis не ответит на `ping`.
3. `Symbol` как токен не совпадёт случайно с чужим строковым токеном.
4. В тесте тот же токен закрывают `useValue` с моком, а `RedisModule` не трогают.

> [!interview] На собесе спросят
> - **«Чем `useClass` отличается от `useExisting`?»** `useClass` создаёт новый экземпляр. `useExisting` — второе имя для уже созданного экземпляра, объект один.
> - **«Как внедрить provider, который требует async-инициализации?»** Через `useFactory` с `async`: Nest дождётся результата до старта приложения.
> - **«`app.useGlobalGuards()` или `APP_GUARD`?»** `APP_GUARD`: guard создаёт DI-контейнер, и в него можно внедрять сервисы. `useGlobalGuards(new X())` работает вне DI.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем отличаются `useClass`, `useValue`, `useFactory` и `useExisting`?
> - Как внедрить provider, который требует async-инициализации?
> - Зачем `APP_GUARD`, если есть `app.useGlobalGuards()`?
>
> Ответы — в [[NestJS — карточки|карточках]] (колода `nestjs`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[02 DI и providers в NestJS\|DI и providers]] | [[00 NestJS\|NestJS]] | [[04 Injection scopes в NestJS\|Injection scopes]] |

**Подробно в справочнике:**
- [[nestjs#Types of Providers|Types of Providers]]
- [[nestjs#Factory Providers with Async Initialisation|Factory Providers with Async Initialisation]]
- [[nestjs#Custom Provider Tokens|Custom Provider Tokens]]
