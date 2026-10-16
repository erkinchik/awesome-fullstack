---
status: 🔴 не начал
---
# API-тесты на supertest

> [!core] Одной фразой
> `supertest` отправляет настоящие HTTP-запросы в приложение без запуска сервера на порту. Так проверяется весь путь запроса: маршрут, валидация, guards, статус-код и тело ответа.

## Как работает

1. Тест собирает приложение (в NestJS — `createNestApplication()` и `app.init()`).
2. `request(app.getHttpServer())` подключается к HTTP-серверу напрямую.
3. Запрос строится цепочкой: `.post('/users').set('Authorization', ...).send(body)`.
4. `.expect(201)` проверяет статус, тело ответа лежит в `res.body`.

**Что проверять в API-тесте:**
- удачный сценарий: статус и форма ответа;
- ошибки клиента: 400 на невалидные данные, 401 без токена, 403 без прав, 404 на несуществующий ресурс;
- что данные реально сохранились: прочитать их из базы или следующим запросом.

Внешние API (платёжный шлюз, email) подменяют, свою базу — используют настоящую. Детали NestJS (`overrideProvider`, `ValidationPipe` в тестах) — на странице [[13 Тестирование в NestJS|Тестирование в NestJS]].

## Пример

```ts
import request from 'supertest';

describe('POST /users', () => {
  let app: INestApplication;

  beforeAll(async () => {
    const moduleRef = await Test.createTestingModule({
      imports: [AppModule],
    }).compile();
    app = moduleRef.createNestApplication();
    app.useGlobalPipes(new ValidationPipe({ whitelist: true }));
    await app.init();
  });

  afterAll(() => app.close()); // otherwise Jest reports open handles

  it('creates a user', async () => {
    const res = await request(app.getHttpServer())
      .post('/users')
      .send({ email: 'new@test.com', password: 'Password1!' })
      .expect(201);
    expect(res.body).toMatchObject({
      id: expect.any(Number),
      email: 'new@test.com',
    });
    expect(res.body).not.toHaveProperty('password');
  });

  it('returns 400 for invalid email', () =>
    request(app.getHttpServer())
      .post('/users')
      .send({ email: 'nope' })
      .expect(400));
});
```

**Почему так:**
1. `ValidationPipe` повторён в тесте: в `main.ts` он подключён, а тест `main.ts` не вызывает.
2. Проверка `not.toHaveProperty('password')` ловит утечку хеша пароля в ответе — такую ошибку unit-тест сервиса не увидит.
3. `app.close()` закрывает соединения с базой, иначе прогон зависает.

> [!interview] На собесе спросят
> - **«Зачем supertest, если есть unit-тесты контроллера?»** Unit-тест вызывает метод напрямую и пропускает pipes, guards, interceptors и сериализацию. Supertest проходит весь HTTP-путь.
> - **«Нужно ли поднимать сервер на порту?»** Нет, supertest работает с объектом HTTP-сервера и сам занимает свободный порт.
> - **«Что проверить кроме статуса?»** Форму ответа, отсутствие лишних полей и то, что данные реально записались.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что проверяет API-тест на supertest, чего не видит unit-тест контроллера?
> - Какие сценарии стоит покрыть в API-тесте эндпоинта?
> - Зачем вызывать `app.close()` в `afterAll`?
>
> Ответы — в [[Тестирование — карточки|карточках]] (колода `testing`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[06 Тесты с реальной базой и Testcontainers\|Тесты с базой]] | [[00 Тестирование\|Тестирование]] | [[08 Контрактное тестирование Pact\|Pact]] |

**Подробно в справочнике:**
- [[testing#Q6 — Testing in NestJS|Testing in NestJS]]
- [[testing#Q1 — Unit vs Integration vs E2E Tests|Unit vs Integration vs E2E Tests]]
