---
status: 🔴 не начал
---
# Interceptors в NestJS

> [!core] Одной фразой
> Interceptor оборачивает вызов handler'а: выполняет код до него, а результат получает как RxJS `Observable` и может его изменить, залогировать или подменить.

## Как работает

1. Interceptor реализует `NestInterceptor` с методом `intercept(context, next)`.
2. Код до `next.handle()` выполняется перед handler'ом.
3. `next.handle()` вызывает handler и возвращает `Observable` с его результатом.
4. Операторы RxJS в `.pipe()` обрабатывают результат: `map` меняет ответ, `tap` логирует, `catchError` перехватывает ошибку, `timeout` ограничивает время.
5. Если не вызвать `next.handle()`, handler не выполнится. Так работает кэш: interceptor сразу возвращает `of(cached)`.

Типичные задачи:
- замер времени и логирование;
- единый формат ответа `{ data: ... }`;
- кэширование ответа (`CacheInterceptor` из `@nestjs/cache-manager`);
- скрытие полей: `ClassSerializerInterceptor` + `@Exclude()` на поле `password`.

## Пример: тайминг и формат ответа

```ts
@Injectable()
export class ResponseInterceptor implements NestInterceptor {
  intercept(
    ctx: ExecutionContext,
    next: CallHandler,
  ): Observable<unknown> {
    const startedAt = Date.now();
    const { method, url } = ctx.switchToHttp().getRequest();

    return next.handle().pipe(
      timeout(5000),
      map((data) => ({ data })),
      tap(() =>
        this.logger.log(
          `${method} ${url} ${Date.now() - startedAt}ms`,
        ),
      ),
    );
  }
}
```

**Почему так:**
1. `startedAt` записывается до handler'а, `tap` срабатывает после — получаем время выполнения.
2. `map` заворачивает любой ответ в `{ data }`, и контроллерам не нужно делать это вручную.
3. `timeout(5000)` выбросит `TimeoutError`, если handler не ответил за 5 секунд. Её нужно превратить в HTTP-ошибку через `catchError` или exception filter.
4. Если handler выбросит исключение, `map` и `tap` не сработают, ошибка пойдёт в exception filter.

> [!interview] На собесе спросят
> - **«Interceptor или middleware для логирования?»** Interceptor знает handler и видит результат и время ответа. Middleware видит только сырой request и response.
> - **«Как скрыть пароль из ответа?»** `ClassSerializerInterceptor` + `@Exclude()` на поле. Handler должен вернуть экземпляр класса, а не обычный объект.
> - **«Как interceptor связан с exception filter?»** Ошибку можно перехватить в `catchError` и заменить другой. Всё, что не перехвачено, уходит в filter.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Как interceptor выполняет код до и после handler'а?
> - Как interceptor может вернуть ответ, не вызывая handler?
> - Interceptor или middleware для логирования времени ответа и почему?
> - Как скрыть поле `password` из ответа API?
>
> Ответы — в [[NestJS — карточки|карточках]] (колода `nestjs`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[07 Pipes и валидация в NestJS\|Pipes и валидация]] | [[00 NestJS\|NestJS]] | [[09 Exception filters в NestJS\|Exception filters]] |

**Подробно в справочнике:**
- [[nestjs#6. Interceptors 🔴|Interceptors]]
- [[nestjs#14. Serialization 🟡|Serialization]]
- [[nestjs#16. Caching with Redis 🟢|Caching with Redis]]

**Связанные темы:**
- [[05 Кэширование cache-aside|Кэширование cache-aside]]
