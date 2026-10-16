---
status: 🔴 не начал
---
# Injection scopes: DEFAULT, REQUEST, TRANSIENT

> [!core] Одной фразой
> Scope задаёт, сколько живёт экземпляр provider'а: всё приложение, один запрос или одно внедрение. По умолчанию — singleton, и это самый быстрый вариант.

## Как работает

| Scope | Сколько экземпляров | Когда нужен |
|:---|:---|:---|
| `DEFAULT` | один на всё приложение | почти всегда: stateless-сервисы, репозитории, клиенты |
| `REQUEST` | новый на каждый входящий запрос | нужен контекст запроса: пользователь, tenant |
| `TRANSIENT` | новый для каждого, кто его внедряет | у provider'а своё состояние, которое нельзя делить |

**Scope bubbling — главное, что спрашивают.** `REQUEST` scope поднимается вверх по цепочке зависимостей. Если singleton-сервис внедряет request-scoped provider, он тоже становится request-scoped. За ним — controller, который внедряет этот сервис.

`TRANSIENT` так не поднимается: singleton получает свой отдельный экземпляр transient-provider'а, но сам остаётся singleton'ом.

**Цена.** Для request-scoped цепочки Nest на каждый запрос заново создаёт все объекты в ней. Документация говорит, что при правильном дизайне задержка растёт не больше чем на ~5%. Но одна неосторожная зависимость может сделать request-scoped половину приложения.

**Durable providers** (`durable: true`) — компромисс для multi-tenant: дерево зависимостей создаётся один раз на tenant, а не на каждый запрос.

## Пример

```ts
@Injectable({ scope: Scope.REQUEST })
export class TenantContext {
  constructor(@Inject(REQUEST) private readonly req: Request) {}
  get tenantId() {
    return this.req.headers['x-tenant-id'];
  }
}

@Injectable() // declared DEFAULT, but becomes REQUEST-scoped
export class ReportsService {
  constructor(private readonly tenant: TenantContext) {}
}
```

**Почему так:**
1. `TenantContext` читает заголовок текущего запроса, поэтому он обязан быть request-scoped.
2. `ReportsService` объявлен без scope, но зависит от `TenantContext` и тоже создаётся на каждый запрос.
3. Controller, который внедряет `ReportsService`, тоже создаётся на каждый запрос.
4. Альтернатива без bubbling — хранить tenant в `AsyncLocalStorage` (например, через `nestjs-cls`), а сервисы оставить singleton'ами.

> [!interview] На собесе спросят
> - **«Как получить объект запроса в сервисе?»** `@Inject(REQUEST)` в request-scoped provider. Либо `AsyncLocalStorage`, чтобы не делать request-scoped всю цепочку.
> - **«Что не так с request scope?»** Scope bubbling: все зависимые классы пересоздаются на каждый запрос, растут задержка и нагрузка на GC.
> - **«Можно ли хранить состояние в singleton-сервисе?»** Только общее для всех запросов. Данные пользователя в поле singleton'а получат и другие запросы, которые выполняются одновременно.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем отличаются scopes `DEFAULT`, `REQUEST` и `TRANSIENT`?
> - Что такое scope bubbling?
> - Почему request scope бьёт по производительности и чем его заменить?
> - Почему нельзя хранить данные пользователя в поле singleton-сервиса?
>
> Ответы — в [[NestJS — карточки|карточках]] (колода `nestjs`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[03 Custom providers в NestJS\|Custom providers]] | [[00 NestJS\|NestJS]] | [[05 Жизненный цикл запроса в NestJS\|Жизненный цикл запроса]] |

**Подробно в справочнике:**
- [[nestjs#10. Injection Scopes 🟡|Injection Scopes]]
- [[nestjs#Scope Bubbling|Scope Bubbling]]
- [[nestjs#Durable Providers (NestJS v9+)|Durable Providers]]

**Связанные темы:**
- [[00 Node.js|Node.js]]
