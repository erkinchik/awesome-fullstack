---
status: 🔴 не начал
---
# Тесты с реальной базой и Testcontainers

> [!core] Одной фразой
> Testcontainers поднимает в Docker настоящий Postgres на время тестов. Так проверяются реальные запросы, constraints и транзакции, которые мок и SQLite не воспроизводят.

## Как работает

Четыре стратегии, от быстрой к точной:

| Стратегия | Плюс | Минус |
|---|---|---|
| Мок репозитория | быстро, без инфраструктуры | SQL, миграции и constraints не проверяются |
| SQLite в памяти | быстрый настоящий SQL | SQLite ведёт себя не как Postgres |
| Testcontainers | настоящая база той же версии | старт контейнера ~5–10 секунд, нужен Docker |
| Отдельная тестовая база с миграциями | проверяются и миграции | базу нужно готовить в CI |

**Как изолировать тесты друг от друга:**
- **очистка таблиц** в `beforeEach` (`TRUNCATE`) — просто и надёжно;
- **транзакция с откатом**: открыть транзакцию перед тестом, сделать `ROLLBACK` после. Быстро, но код под тестом должен работать через то же соединение. Если сервис сам открывает транзакции или берёт другое соединение из пула, откат их не затронет.

Контейнер поднимают один раз на файл или на весь прогон, а не на каждый тест.

## Пример

```ts
import {
  PostgreSqlContainer,
  StartedPostgreSqlContainer,
} from '@testcontainers/postgresql';

let container: StartedPostgreSqlContainer;
let dataSource: DataSource;

beforeAll(async () => {
  container = await new PostgreSqlContainer('postgres:16').start();
  dataSource = new DataSource({
    type: 'postgres',
    url: container.getConnectionUri(),
    entities: [User],
    migrations: ['src/migrations/*.ts'],
  });
  await dataSource.initialize();
  await dataSource.runMigrations();
}, 60_000); // container start takes time

afterAll(async () => {
  await dataSource.destroy();
  await container.stop();
});
beforeEach(() =>
  dataSource.query('TRUNCATE "user" RESTART IDENTITY CASCADE'),
);

it('rejects duplicate email', async () => {
  const repo = dataSource.getRepository(User);
  await repo.save({ email: 'a@test.com' });
  await expect(repo.save({ email: 'a@test.com' })).rejects.toThrow(
    /duplicate key/,
  );
});
```

**Почему так:**
1. Unique constraint проверяет сама база: мок такую ошибку не выбросит никогда.
2. Схема создаётся миграциями, как в проде. Так ловятся и ошибки в самих миграциях.
3. `TRUNCATE` перед каждым тестом даёт чистую базу, и порядок тестов не важен.

> [!interview] На собесе спросят
> - **«Почему не SQLite для тестов?»** Другие типы, функции и поведение constraints. Тест пройдёт на SQLite и упадёт на Postgres в проде.
> - **«Транзакция с откатом или очистка таблиц?»** Откат быстрее, но не работает, если код открывает свои транзакции или другое соединение. Очистка медленнее, зато работает всегда.
> - **«Не слишком ли медленно?»** Контейнер стартует один раз на прогон, сами тесты идут за миллисекунды.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Какие есть стратегии тестирования работы с базой и в чём их минусы?
> - Почему SQLite — плохая замена Postgres в тестах?
> - Как изолировать тесты, которые пишут в одну базу?
> - Когда откат транзакции после теста не сработает?
>
> Ответы — в [[Тестирование — карточки|карточках]] (колода `testing`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[05 Асинхронные тесты и fake timers\|Асинхронные тесты]] | [[00 Тестирование\|Тестирование]] | [[07 API-тесты на supertest\|API-тесты]] |

**Подробно в справочнике:**
- [[testing#Q9 — Database Testing Strategies|Database Testing Strategies]]
