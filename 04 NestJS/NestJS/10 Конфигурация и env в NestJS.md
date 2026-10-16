---
status: 🔴 не начал
---
# Конфигурация и валидация env в NestJS

> [!core] Одной фразой
> `@nestjs/config` загружает `.env` и даёт `ConfigService` через DI. Переменные проверяют схемой при старте, чтобы приложение с неправильным конфигом не запустилось вовсе.

## Как работает

1. `ConfigModule.forRoot()` читает `.env` (путь — `envFilePath`) и объединяет его с `process.env`.
2. `isGlobal: true` — `ConfigService` доступен во всех модулях без `imports`.
3. `validationSchema` — схема Joi (в новых версиях `@nestjs/config` также любая Standard Schema, например Zod). Или `validate` — своя функция. Если проверка не прошла, Nest не стартует и печатает все ошибки.
4. `load: [factory]` и `registerAs('db', () => ({...}))` группируют настройки по namespace: `config.get('db.host')`.
5. Читают значения через `config.get<T>(key, default?)` или `config.getOrThrow<T>(key)`.

**Важно:** все переменные окружения — строки. `PORT=3000` придёт как `'3000'`, `FLAG=false` — как непустая строка `'false'`, то есть truthy. Схема должна приводить типы.

**Секреты** не коммитят: в репозитории лежит `.env.example` без значений, а реальные значения передаются через переменные окружения или secret manager.

## Пример: падать при старте, а не в проде

```ts
ConfigModule.forRoot({
  isGlobal: true,
  validationSchema: Joi.object({
    NODE_ENV: Joi.string()
      .valid('development', 'production', 'test')
      .required(),
    PORT: Joi.number().default(3000),
    DATABASE_URL: Joi.string().uri().required(),
    JWT_SECRET: Joi.string().min(32).required(),
  }),
});

@Injectable()
export class AuthService {
  private readonly secret: string;
  constructor(config: ConfigService) {
    this.secret = config.getOrThrow<string>('JWT_SECRET');
  }
}
```

**Почему так:**
1. Забыли `JWT_SECRET` на сервере — приложение не запустится, деплой остановится сразу, а не после первого логина.
2. `Joi.number()` превращает строку `'3000'` в число, `default(3000)` подставляет значение по умолчанию.
3. `getOrThrow` вместо `get` убирает `undefined` из типа и выбрасывает ошибку, если ключа нет.
4. `ConfigService` внедряется через DI, поэтому в тесте его легко заменить `useValue`.

> [!interview] На собесе спросят
> - **«Почему не читать `process.env` напрямую?»** Нет валидации и типов, значения размазаны по коду, в тестах их неудобно подменять.
> - **«Как передать конфиг в другой модуль, например TypeORM?»** `TypeOrmModule.forRootAsync({ inject: [ConfigService], useFactory: (c) => ({...}) })`.
> - **«Что не так с `FLAG=false`?»** Это строка `'false'`, в `if` она truthy. Нужно приведение типов в схеме.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Зачем валидировать переменные окружения при старте приложения?
> - Чем `config.get()` отличается от `config.getOrThrow()`?
> - Почему `FLAG=false` в `.env` может включить флаг?
> - Как передать значения из `ConfigService` в настройку другого модуля?
>
> Ответы — в [[NestJS — карточки|карточках]] (колода `nestjs`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[09 Exception filters в NestJS\|Exception filters]] | [[00 NestJS\|NestJS]] | [[11 Lifecycle hooks в NestJS\|Lifecycle hooks]] |

**Подробно в справочнике:**
- [[nestjs#Global Modules|Global Modules]]
- [[security#Q13 — Secrets Management|Secrets Management]]
