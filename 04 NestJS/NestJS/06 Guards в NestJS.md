---
status: 🔴 не начал
---
# Guards и авторизация в NestJS

> [!core] Одной фразой
> Guard — класс с методом `canActivate()`, который решает, пустить ли запрос к handler'у. Он знает, какой handler вызывается, поэтому подходит для авторизации лучше middleware.

## Как работает

1. Guard реализует `CanActivate` и возвращает `boolean`, `Promise<boolean>` или `Observable<boolean>`.
2. `true` — запрос идёт дальше. `false` — Nest выбрасывает `ForbiddenException` (403).
3. Чтобы вернуть 401 или своё сообщение, guard выбрасывает исключение сам: `throw new UnauthorizedException()`.
4. Через `ExecutionContext` guard получает request, handler (`getHandler()`) и класс controller'а (`getClass()`).

**Метаданные.** Декоратор `@SetMetadata('roles', ['admin'])` вешает данные на метод или класс. Guard читает их через `Reflector`. `getAllAndOverride()` берёт значение с метода, а если его нет — с класса.

**Глобальный guard + `@Public()`.** Обычно `JwtAuthGuard` регистрируют глобально через `APP_GUARD`, чтобы новый endpoint не остался открытым по ошибке. Публичные routes помечают `@Public()`, и guard их пропускает.

**Middleware vs guard.** Middleware выполняется до routing'а и не знает handler. Guard знает handler и его метаданные, поэтому может проверить роли конкретного метода.

## Пример: роли через метаданные

```ts
export const Roles = (...roles: string[]) => SetMetadata('roles', roles);

@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private readonly reflector: Reflector) {}

  canActivate(ctx: ExecutionContext): boolean {
    const required = this.reflector.getAllAndOverride<string[]>('roles', [
      ctx.getHandler(),
      ctx.getClass(),
    ]);
    if (!required) return true;
    const { user } = ctx.switchToHttp().getRequest();
    return required.some((role) => user?.roles?.includes(role));
  }
}

@Roles('admin')
@UseGuards(JwtAuthGuard, RolesGuard)
@Delete(':id')
remove(@Param('id') id: string) {}
```

**Почему так:**
1. `JwtAuthGuard` стоит первым: проверяет токен и кладёт `user` в request.
2. `RolesGuard` читает `'roles'` сначала с метода, потом с класса.
3. Нет ролей в метаданных — route доступен любому авторизованному пользователю.
4. Нет нужной роли — guard вернёт `false`, клиент получит 403.

> [!interview] На собесе спросят
> - **«Что вернёт клиенту guard с `false`?»** 403 `ForbiddenException`. Для 401 guard выбрасывает `UnauthorizedException` сам.
> - **«`getAllAndOverride` vs `get`?»** `get` читает метаданные с одной цели. `getAllAndOverride` проверяет список целей по порядку и берёт первое значение: метод переопределяет класс.
> - **«Может ли guard изменить request?»** Может, так и делают: JWT-guard кладёт `request.user`. Но guard не должен менять бизнес-данные.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что вернёт клиенту guard, если `canActivate` вернул `false`?
> - Почему авторизацию делают в guard, а не в middleware?
> - Как guard узнаёт, какие роли нужны конкретному методу?
> - Как сделать публичные routes при глобальном auth guard?
>
> Ответы — в [[NestJS — карточки|карточках]] (колода `nestjs`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[05 Жизненный цикл запроса в NestJS\|Жизненный цикл запроса]] | [[00 NestJS\|NestJS]] | [[07 Pipes и валидация в NestJS\|Pipes и валидация]] |

**Подробно в справочнике:**
- [[nestjs#8. Guards 🔴|Guards]]
- [[nestjs#Public Routes Decorator Pattern|Public Routes Decorator Pattern]]

**Связанные темы:**
- [[security#Q6 — JWT — Structure, Pitfalls, Refresh Tokens|JWT]]
- [[security#Q5 — Authentication vs Authorization|Authentication vs Authorization]]
