---
status: 🔴 не начал
---
# Тестирование в NestJS: TestingModule и e2e

> [!core] Одной фразой
> `Test.createTestingModule()` собирает такой же DI-контейнер, как в приложении, но любую зависимость в нём можно заменить моком. Unit-тест проверяет один класс, e2e — весь HTTP-путь через `supertest`.

## Как работает

1. `Test.createTestingModule({...})` принимает те же поля, что `@Module()`.
2. `.overrideProvider(X).useValue(mock)` заменяет provider. Есть также `overrideGuard`, `overridePipe`, `overrideInterceptor`, `overrideFilter`, `overrideModule`.
3. `.compile()` — асинхронный, его нужно `await`. Возвращает `TestingModule`.
4. `moduleRef.get(X)` достаёт singleton. Для request- и transient-scoped provider'ов — `await moduleRef.resolve(X)`.
5. Для e2e: `moduleRef.createNestApplication()`, затем `await app.init()` и запросы через `request(app.getHttpServer())`.

**Что мокать.** В unit-тесте сервиса мокают его зависимости: репозитории, HTTP-клиенты, очереди. В e2e обычно поднимают настоящую базу в Docker и мокают только внешние API.

**Глобальные настройки.** `ValidationPipe` и filters из `main.ts` в тестовое приложение сами не попадут. Их нужно повторить в тесте или зарегистрировать через `APP_PIPE` и `APP_FILTER` в модуле.

## Пример

```ts
describe('OrdersService', () => {
  let service: OrdersService;
  const payments = { charge: jest.fn() };

  beforeEach(async () => {
    const moduleRef = await Test.createTestingModule({
      providers: [OrdersService, PaymentsService],
    })
      .overrideProvider(PaymentsService)
      .useValue(payments)
      .compile();

    service = moduleRef.get(OrdersService);
  });

  it('does not create order when payment fails', async () => {
    payments.charge.mockRejectedValue(new Error('card declined'));
    await expect(service.create({ amount: 100 })).rejects.toThrow(
      'card declined',
    );
  });
});
```

**Почему так:**
1. `OrdersService` создаёт настоящий DI-контейнер, а `PaymentsService` заменён моком — платёжный сервис не вызывается.
2. Тест проверяет поведение при ошибке, а не только удачный сценарий.
3. Мок создаётся в одном месте и подменяется по токену: код `OrdersService` не меняется ради теста.

> [!interview] На собесе спросят
> - **«Как замокать зависимость в NestJS?»** `overrideProvider(X).useValue(mock)` или `{ provide: X, useValue: mock }` прямо в `providers`.
> - **«Почему e2e проходит без валидации?»** `ValidationPipe` подключён в `main.ts`, а тест его не вызывает. Регистрируй через `APP_PIPE` или повтори в тесте.
> - **«Как отключить auth в тесте контроллера?»** `.overrideGuard(JwtAuthGuard).useValue({ canActivate: () => true })`.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Как подменить зависимость моком в `TestingModule`?
> - Чем `moduleRef.get()` отличается от `moduleRef.resolve()`?
> - Почему в e2e-тесте может не работать валидация из `main.ts`?
> - Как отключить guard в тесте контроллера?
>
> Ответы — в [[NestJS — карточки|карточках]] (колода `nestjs`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[12 Микросервисы в NestJS\|Микросервисы]] | [[00 NestJS\|NestJS]] | [[14 Циклические зависимости и ловушки NestJS\|Ловушки]] |

**Подробно в справочнике:**
- [[testing#Q6 — Testing in NestJS|Testing in NestJS]]
- [[nestjs#DI in Tests|DI in Tests]]
