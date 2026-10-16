---
status: 🔴 не начал
---
# Циклические зависимости и частые ловушки NestJS

> [!core] Одной фразой
> Большинство проблем в NestJS — не баги фреймворка, а ошибки в устройстве зависимостей: цикл между сервисами, случайный request scope, глобальный provider вне DI.

## Как работает

**Циклическая зависимость.** `A` внедряет `B`, а `B` внедряет `A`. Nest не может создать ни один из них первым и при старте падает с ошибкой.
- Быстрое решение — `forwardRef(() => B)` с **обеих** сторон: `@Inject(forwardRef(() => B))` для providers, `imports: [forwardRef(() => BModule)]` для модулей.
- Порядок создания классов в цикле не определён, поэтому в конструкторе нельзя вызывать методы второго сервиса.
- Правильное решение — убрать цикл: вынести общую логику в третий сервис или заменить прямой вызов событием.
- Частая скрытая причина — barrel-файлы (`index.ts`), через которые модули импортируют друг друга.

**Другие частые ловушки:**
- request-scoped provider в середине графа делает request-scoped всю цепочку над ним;
- `app.useGlobalGuards(new X())` создаёт guard вне DI, и внедрённые в него сервисы будут `undefined`;
- `@Res()` без `{ passthrough: true }` отключает обычную отправку ответа, и interceptors не могут изменить результат;
- состояние пользователя в поле singleton-сервиса доступно параллельным запросам.

## Пример: цикл и как его убрать

```ts
// ❌ cycle: UsersService <-> OrdersService
@Injectable()
export class UsersService {
  constructor(
    @Inject(forwardRef(() => OrdersService))
    private orders: OrdersService,
  ) {}
}

// ✅ extract the shared logic both services need
@Injectable()
export class UserOrdersService {
  constructor(
    private users: UsersRepository,
    private orders: OrdersRepository,
  ) {}
  async deleteUserWithOrders(id: string) {
    /* ... */
  }
}
```

**Почему так:**
1. `forwardRef` позволяет приложению запуститься, но цикл остаётся: оба сервиса знают друг о друге, их трудно тестировать по отдельности.
2. Обычно цикл означает, что одна операция затрагивает обе сущности. Её выносят в отдельный сервис, который зависит от обоих репозиториев.
3. Теперь зависимости направлены в одну сторону, и `forwardRef` не нужен.

> [!interview] На собесе спросят
> - **«Как решить circular dependency?»** Временно — `forwardRef()` с обеих сторон. Правильно — вынести общую логику в третий сервис или перейти на события.
> - **«Почему в глобальном guard внедрённый сервис `undefined`?»** Он зарегистрирован через `useGlobalGuards(new X())` вне DI. Нужно `{ provide: APP_GUARD, useClass: X }`.
> - **«Чем опасен `@Res()`?»** Ответ отправляешь вручную, и interceptors не могут его изменить. Если нужен доступ к `res`, используй `@Res({ passthrough: true })`.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Как решить циклическую зависимость между двумя сервисами и какое решение правильнее?
> - Почему в глобальном guard, созданном через `new`, внедрённый сервис оказывается `undefined`?
> - Почему `@Res()` ломает interceptors и как этого избежать?
>
> Ответы — в [[NestJS — карточки|карточках]] (колода `nestjs`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[13 Тестирование в NestJS\|Тестирование]] | [[00 NestJS\|NestJS]] | — |

**Подробно в справочнике:**
- [[nestjs#11. Circular Dependency 🟡|Circular Dependency]]
- [[nestjs#Standard vs Library-Specific Responses|Standard vs Library-Specific Responses]]
- [[nestjs#Applying Guards|Applying Guards]]
