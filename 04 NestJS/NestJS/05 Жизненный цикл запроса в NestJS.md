---
status: 🔴 не начал
---
# Жизненный цикл запроса в NestJS

> [!core] Одной фразой
> Запрос проходит слои в фиксированном порядке: middleware → guards → interceptors → pipes → handler → interceptors → ответ. Exception filter срабатывает, если на любом шаге выброшено исключение.

## Как работает

```
Request
  → Middleware        global, then module-bound
  → Guards            global → controller → route
  → Interceptors      before: global → controller → route
  → Pipes             global → controller → route → param
  → Handler (+ services)
  → Interceptors      after: route → controller → global
Response

Exception anywhere after middleware → Exception filters: route → controller → global
```

Что делает каждый слой:
- **Middleware** — как в Express: `req`, `res`, `next()`. Не знает, какой handler обработает запрос.
- **Guard** — решает, пускать ли запрос дальше. Знает handler через `ExecutionContext`.
- **Interceptor** — оборачивает handler: код до вызова и обработка результата после.
- **Pipe** — проверяет и преобразует аргументы handler'а.
- **Exception filter** — превращает исключение в HTTP-ответ.

**Порядок внутри слоя:** guards, pipes и interceptors «до» идут от глобальных к route-уровню. Interceptors «после» идут в обратном порядке, как слои луковицы. Filters — единственные, кто ищется от route к global, и исключение ловит только первый подходящий filter.

## Пример: куда что положить

```ts
app.use(helmet());                          // middleware: generic HTTP concerns
app.useGlobalPipes(new ValidationPipe());  // pipe: validate DTOs

@UseGuards(JwtAuthGuard)                    // guard: who is allowed
@UseInterceptors(LoggingInterceptor)        // interceptor: timing, response shape
@UseFilters(HttpExceptionFilter)            // filter: error format
@Controller('orders')
export class OrdersController {}
```

**Почему так:**
1. `helmet` не нужен контекст handler'а, это обычный Express middleware.
2. Guard стоит раньше pipe: неавторизованный запрос отклоняется до того, как Nest потратит время на валидацию тела.
3. Interceptor видит и время до handler'а, и результат после.
4. Ошибка из guard, pipe или handler попадёт в `HttpExceptionFilter`.

> [!interview] На собесе спросят
> - **«Где проверять авторизацию, где логировать, где валидировать?»** Авторизация — guard. Логирование — middleware или interceptor (interceptor знает handler и время ответа). Валидация DTO — pipe.
> - **«Ловит ли filter ошибку из middleware?»** Только глобальный filter: middleware выполняется раньше, чем Nest узнаёт route.
> - **«В каком порядке идут interceptors после handler'а?»** В обратном: route → controller → global.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Назови порядок слоёв, через которые проходит запрос в NestJS.
> - Где проверять авторизацию, где логировать, где валидировать?
> - Чем порядок exception filters отличается от порядка guards и pipes?
> - Ловит ли controller-level filter ошибку из middleware?
>
> Ответы — в [[NestJS — карточки|карточках]] (колода `nestjs`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[04 Injection scopes в NestJS\|Injection scopes]] | [[00 NestJS\|NestJS]] | [[06 Guards в NestJS\|Guards]] |

**Подробно в справочнике:**
- [[nestjs#NestJS Request Lifecycle|NestJS Request Lifecycle]]
- [[nestjs#4. Middlewares 🟢|Middlewares]]
