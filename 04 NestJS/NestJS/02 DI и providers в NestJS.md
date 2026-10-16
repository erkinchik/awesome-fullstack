---
status: 🔴 не начал
---
# Dependency Injection и providers в NestJS

> [!core] Одной фразой
> Класс не создаёт свои зависимости сам, а объявляет их в конструкторе. IoC-контейнер Nest создаёт их один раз и передаёт готовыми.

## Как работает

1. Помечаешь класс `@Injectable()` — он становится provider'ом.
2. Регистрируешь его в `providers` модуля.
3. Запрашиваешь зависимость через параметр конструктора.
4. При старте Nest читает типы параметров конструктора и внедряет нужные экземпляры.

Типы параметров Nest узнаёт из метаданных TypeScript. Для этого в `tsconfig.json` нужны `experimentalDecorators: true` и `emitDecoratorMetadata: true`: тогда компилятор сохраняет типы параметров в `design:paramtypes`, и они доступны во время выполнения.

**Токен** — ключ, по которому контейнер ищет provider. Для класса токен — сам класс. Интерфейс токеном быть не может: после компиляции его нет. Для строк, символов и интерфейсов нужен `@Inject(TOKEN)`.

**Controller vs provider.** Controller принимает HTTP-запрос и сразу передаёт работу в сервис. Бизнес-логика живёт в providers: так её можно переиспользовать и тестировать без HTTP.

## Пример

```ts
@Injectable()
export class OrdersService {
  constructor(
    private readonly payments: PaymentsService, // resolved by class type
    // resolved by string token
    @Inject('CONFIG') private readonly config: AppConfig,
  ) {}
}

@Module({
  providers: [
    OrdersService,
    // shorthand for { provide: PaymentsService, useClass: PaymentsService }
    PaymentsService,
    { provide: 'CONFIG', useValue: { currency: 'USD' } },
  ],
})
export class OrdersModule {}
```

**Почему так:**
1. Тип `PaymentsService` сохранился в метаданных, поэтому `@Inject` для него не нужен.
2. `AppConfig` — интерфейс, его в runtime нет. Поэтому нужен явный токен `'CONFIG'`.
3. Оба provider'а — singleton'ы: `OrdersService` и все, кто его внедряет, получают один и тот же `PaymentsService`.
4. В тесте `PaymentsService` можно заменить моком, не меняя код `OrdersService`.

> [!interview] На собесе спросят
> - **«Как Nest понимает, что внедрить, без конфигурации?»** По метаданным типов параметров конструктора (`emitDecoratorMetadata` + `reflect-metadata`).
> - **«Constructor или property injection?»** Constructor: зависимости видны сразу, объект не создаётся без них. Property injection (`@Inject()` на поле) — редкий случай, например в базовом классе.
> - **«Зачем DI на практике?»** Слабая связность и тестируемость: реализацию меняют в одном месте, в тестах подставляют моки.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Как Nest узнаёт, какую зависимость внедрить в конструктор?
> - Почему интерфейс нельзя использовать как токен и что делать вместо этого?
> - Почему бизнес-логику держат в providers, а не в controllers?
> - Какой scope у provider'а по умолчанию и что это значит?
>
> Ответы — в [[NestJS — карточки|карточках]] (колода `nestjs`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[01 Модули в NestJS\|Модули]] | [[00 NestJS\|NestJS]] | [[03 Custom providers в NestJS\|Custom providers]] |

**Подробно в справочнике:**
- [[nestjs#2. Providers 🟢|Providers]]
- [[nestjs#9. Dependency Injection 🔴|Dependency Injection]]
- [[nestjs#1. Controllers 🟢|Controllers]]

**Связанные темы:**
- [[architecture#Dependency Injection|Dependency Injection в архитектуре]]
- [[00 TypeScript|TypeScript]]
