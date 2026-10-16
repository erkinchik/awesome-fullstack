---
status: 🔴 не начал
---
# Exception filters в NestJS

> [!core] Одной фразой
> Exception filter ловит исключение, которое никто не обработал, и превращает его в HTTP-ответ. Встроенный глобальный filter умеет только `HttpException`, всё остальное он отдаёт как 500.

## Как работает

- Бросаешь встроенное исключение: `NotFoundException` (404), `BadRequestException` (400), `UnauthorizedException` (401), `ForbiddenException` (403), `ConflictException` (409). Все они наследуют `HttpException`.
- Встроенный filter превращает его в JSON `{ statusCode, message, error }`.
- Любая другая ошибка (`TypeError`, ошибка драйвера базы) превращается в 500 `Internal server error` без деталей.
- Свой filter: класс с `@Catch(...)`, реализует `ExceptionFilter`. `@Catch()` без аргументов ловит всё.
- Порядок поиска: route → controller → global. Исключение обрабатывает только первый подходящий filter.

**`ArgumentsHost`** даёт доступ к аргументам в любом транспорте: `switchToHttp()`, `switchToRpc()`, `switchToWs()`. Поэтому один filter можно переиспользовать.

## Пример: единый формат ошибок

```ts
@Catch()
export class AllExceptionsFilter implements ExceptionFilter {
  constructor(private readonly logger: Logger) {}

  catch(exception: unknown, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const res = ctx.getResponse<Response>();
    const req = ctx.getRequest<Request>();
    const status =
      exception instanceof HttpException
        ? exception.getStatus()
        : HttpStatus.INTERNAL_SERVER_ERROR;

    if (status >= 500)
      this.logger.error(exception, `${req.method} ${req.url}`);
    res
      .status(status)
      .json({
        statusCode: status,
        path: req.url,
        timestamp: new Date().toISOString(),
      });
  }
}

// app.module.ts — registered through DI, so Logger can be injected
providers: [{ provide: APP_FILTER, useClass: AllExceptionsFilter }];
```

**Почему так:**
1. `@Catch()` без аргументов ловит и `HttpException`, и неожиданные ошибки.
2. Для `HttpException` берём его статус, для остального — 500 без деталей, чтобы не раскрыть стек и SQL клиенту.
3. Ошибки 5xx логируем с методом и URL: без этого их невозможно разобрать.
4. Через `APP_FILTER` filter создаёт DI-контейнер, поэтому в него можно внедрить `Logger`.

> [!interview] На собесе спросят
> - **«Что получит клиент, если сервис бросит обычный `Error`?»** 500 `Internal server error`: встроенный filter знает только `HttpException`.
> - **«Где бросать `HttpException` — в сервисе или в controller?»** Лучше, чтобы сервис бросал доменные ошибки, а filter или controller переводил их в HTTP. Тогда сервис можно вызвать и из очереди, где HTTP нет.
> - **«Как логировать все ошибки во внешний сервис?»** Глобальный `@Catch()` filter через `APP_FILTER` с внедрённым логгером или клиентом Sentry.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что получит клиент, если сервис бросит обычный `Error`, а не `HttpException`?
> - В каком порядке Nest ищет exception filter и сколько filters обработают одно исключение?
> - Зачем `ArgumentsHost` в exception filter?
> - Почему глобальный filter лучше регистрировать через `APP_FILTER`?
>
> Ответы — в [[NestJS — карточки|карточках]] (колода `nestjs`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[08 Interceptors в NestJS\|Interceptors]] | [[00 NestJS\|NestJS]] | [[10 Конфигурация и env в NestJS\|Конфигурация и env]] |

**Подробно в справочнике:**
- [[nestjs#5. Exception Filters 🔴|Exception Filters]]
- [[nestjs#ArgumentsHost|ArgumentsHost]]
