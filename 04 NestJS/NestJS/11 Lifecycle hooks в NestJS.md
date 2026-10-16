---
status: 🔴 не начал
---
# Lifecycle hooks и graceful shutdown в NestJS

> [!core] Одной фразой
> Lifecycle hooks — методы, которые Nest вызывает при старте и остановке приложения. В них открывают и закрывают подключения, а при остановке аккуратно завершают текущую работу.

## Как работает

**Старт:**
1. `onModuleInit()` — зависимости модуля созданы. Подходит для подключения к базе и прогрева кэша.
2. `onApplicationBootstrap()` — инициализированы все модули, приложение ещё не принимает соединения.
3. Затем `app.listen()` начинает принимать запросы.

**Остановка** (по `SIGTERM` или `app.close()`):
1. `onModuleDestroy()` — сигнал получен.
2. `beforeApplicationShutdown(signal)` — все `onModuleDestroy` завершились.
3. Nest закрывает соединения (HTTP-сервер и т. д.).
4. `onApplicationShutdown(signal)` — финальная очистка.

Все hooks могут быть `async`, Nest дожидается их выполнения.

**Ловушка:** hooks остановки по сигналу работают только после `app.enableShutdownHooks()`. По умолчанию это выключено, потому что слушатели сигналов расходуют ресурсы.

## Пример: graceful shutdown в Kubernetes

```ts
// main.ts
const app = await NestFactory.create(AppModule);
app.enableShutdownHooks(); // listen for SIGTERM / SIGINT
await app.listen(3000);

@Injectable()
export class DbService
  implements OnModuleInit, OnApplicationShutdown
{
  private pool!: Pool; // assigned in onModuleInit before any request arrives

  async onModuleInit() {
    this.pool = new Pool({
      connectionString: process.env.DATABASE_URL,
    });
    await this.pool.query('SELECT 1'); // fail fast if DB is unreachable
  }

  async onApplicationShutdown(signal?: string) {
    await this.pool.end(); // wait for active queries, then close
  }
}
```

**Почему так:**
1. Kubernetes при деплое отправляет поду `SIGTERM` и ждёт `terminationGracePeriodSeconds` (по умолчанию 30 секунд), потом `SIGKILL`.
2. Без `enableShutdownHooks()` процесс завершится сразу, и запросы, которые ещё выполняются, оборвутся.
3. С hooks HTTP-сервер перестаёт принимать новые соединения, а пул базы закрывается после текущих запросов.
4. `SELECT 1` в `onModuleInit` не даёт приложению стартовать без базы.

> [!interview] На собесе спросят
> - **«`onModuleInit` vs `onApplicationBootstrap`?»** Первый — когда готов модуль, второй — когда готовы все модули. Если нужно вызывать сервисы из других модулей, надёжнее второй.
> - **«Почему не срабатывает `onModuleDestroy` при остановке?»** Не вызван `app.enableShutdownHooks()`.
> - **«Как остановить consumer очереди?»** В `onModuleDestroy` перестать брать новые сообщения, дождаться текущих и подтвердить их.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - В каком порядке вызываются lifecycle hooks при старте и остановке?
> - Чем `onModuleInit` отличается от `onApplicationBootstrap`?
> - Почему при `SIGTERM` не вызывается `onModuleDestroy` и как это исправить?
>
> Ответы — в [[NestJS — карточки|карточках]] (колода `nestjs`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[10 Конфигурация и env в NestJS\|Конфигурация и env]] | [[00 NestJS\|NestJS]] | [[12 Микросервисы в NestJS\|Микросервисы]] |

**Подробно в справочнике:**
- [[nestjs#13. Lifecycle Events 🟡|Lifecycle Events]]
- [[nestjs#Enabling Shutdown Hooks|Enabling Shutdown Hooks]]
