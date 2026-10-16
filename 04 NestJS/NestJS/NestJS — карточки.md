# NestJS — карточки

> [!info] Это колода для Spaced Repetition, читать её глазами не нужно
> `Cmd+P` → «Spaced Repetition: Review flashcards from all notes» → колода `nestjs`.
> Вопрос показывается без ответа: сначала объясни вслух, потом открывай.

#flashcards/nestjs

## [[01 Модули в NestJS|Модули в NestJS]]

Чем `imports` отличается от `providers` в `@Module()`?
?
`providers` — классы, которые модуль создаёт сам. `imports` — другие модули, у которых он берёт их экспортированные providers.

Почему сервис из одного модуля не внедряется в другой и как это исправить?
?
Модули инкапсулированы: наружу видно только то, что есть в `exports`. Нужно добавить сервис в `exports` его модуля и импортировать этот модуль.

Когда оправдан `@Global()`, а когда нет?
?
Для инфраструктуры, нужной почти везде: конфиг, логгер. Для бизнес-модулей — нет, иначе зависимости становятся неявными.

Что такое dynamic module и зачем `forRoot` и `forFeature`?
?
Статический метод, который возвращает `DynamicModule` с providers, собранными из настроек. `forRoot` — один раз в корне с общей конфигурацией, `forFeature` — в модуле со своей частью, например репозиториями.

## [[02 DI и providers в NestJS|DI и providers в NestJS]]

Как Nest узнаёт, какую зависимость внедрить в конструктор?
?
По типам параметров конструктора, которые TypeScript сохраняет в метаданных (`emitDecoratorMetadata` + `reflect-metadata`). Тип класса и есть токен.

Почему интерфейс нельзя использовать как токен и что делать вместо этого?
?
После компиляции интерфейса нет, в runtime искать нечего. Используют строку, `Symbol` или абстрактный класс и `@Inject(TOKEN)`.

Почему бизнес-логику держат в providers, а не в controllers?
?
Controller отвечает только за HTTP. Логику в сервисе можно переиспользовать из очереди или cron и тестировать без HTTP.

Какой scope у provider'а по умолчанию и что это значит?
?
`DEFAULT` — singleton: один экземпляр на всё приложение, общий для всех, кто его внедряет.

## [[03 Custom providers в NestJS|Custom providers в NestJS]]

Чем отличаются `useClass`, `useValue`, `useFactory` и `useExisting`?
?
`useClass` создаёт экземпляр класса, `useValue` внедряет готовое значение, `useFactory` — результат функции с зависимостями из `inject`, `useExisting` — alias на уже существующий provider.

Как внедрить provider, который требует async-инициализации?
?
`useFactory` с `async`-функцией и `inject` для зависимостей. Nest дождётся результата до старта приложения.

Зачем `APP_GUARD`, если есть `app.useGlobalGuards()`?
?
С `APP_GUARD` guard создаёт DI-контейнер, и в него можно внедрять сервисы. `useGlobalGuards(new X())` работает вне DI.

## [[04 Injection scopes в NestJS|Injection scopes в NestJS]]

Чем отличаются scopes `DEFAULT`, `REQUEST` и `TRANSIENT`?
?
`DEFAULT` — один экземпляр на приложение, `REQUEST` — новый на каждый запрос, `TRANSIENT` — новый для каждого класса, который его внедряет.

Что такое scope bubbling?
?
`REQUEST` scope поднимается вверх по цепочке: всё, что зависит от request-scoped provider'а, включая controller, тоже создаётся на каждый запрос.

Почему request scope бьёт по производительности и чем его заменить?
?
На каждый запрос пересоздаётся вся цепочка зависимых объектов. Контекст запроса (user, tenant) можно хранить в `AsyncLocalStorage`, например через `nestjs-cls`.

Почему нельзя хранить данные пользователя в поле singleton-сервиса?
?
Singleton общий для всех запросов: параллельный запрос перезапишет поле или прочитает чужие данные.

## [[05 Жизненный цикл запроса в NestJS|Жизненный цикл запроса в NestJS]]

Назови порядок слоёв, через которые проходит запрос в NestJS.
?
Middleware → guards → interceptors (до) → pipes → handler → interceptors (после) → ответ. Exception filters срабатывают, если где-то выброшено исключение.

Где проверять авторизацию, где логировать, где валидировать?
?
Авторизация — guard. Логирование — middleware или interceptor. Валидация DTO — pipe.

Чем порядок exception filters отличается от порядка guards и pipes?
?
Guards и pipes идут от global к route. Filters ищутся от route к global, и исключение обрабатывает только первый подходящий.

Ловит ли controller-level filter ошибку из middleware?
?
Нет. Ошибки из middleware обрабатывает только глобальный filter: middleware выполняется до того, как известен route.

## [[06 Guards в NestJS|Guards в NestJS]]

Что вернёт клиенту guard, если `canActivate` вернул `false`?
?
403 `ForbiddenException`. Для 401 или своего сообщения guard сам выбрасывает исключение, например `UnauthorizedException`.

Почему авторизацию делают в guard, а не в middleware?
?
Guard через `ExecutionContext` знает handler и его метаданные, например нужные роли. Middleware не знает, какой handler обработает запрос.

Как guard узнаёт, какие роли нужны конкретному методу?
?
Роли вешают декоратором на базе `SetMetadata`, guard читает их через `Reflector.getAllAndOverride()` с метода и класса.

Как сделать публичные routes при глобальном auth guard?
?
Декоратор `@Public()` через `SetMetadata('isPublic', true)`. Guard читает метаданные через `Reflector` и пропускает такие routes.

## [[07 Pipes и валидация в NestJS|Pipes и валидация в NestJS]]

Какие две задачи решают pipes и что будет, если pipe выбросит исключение?
?
Преобразование аргумента и валидация. Если pipe выбросит исключение, handler не вызовется, клиент получит ошибку (по умолчанию 400).

Что делают `whitelist`, `forbidNonWhitelisted` и `transform` в `ValidationPipe`?
?
`whitelist` удаляет поля без декораторов, `forbidNonWhitelisted` вместо удаления возвращает 400, `transform` превращает body в экземпляр DTO и приводит типы параметров.

Почему DTO для валидации — класс, а не interface?
?
Interface исчезает после компиляции. `ValidationPipe` нужен класс, на котором есть метаданные декораторов class-validator.

Как провалидировать вложенный объект в DTO?
?
`@ValidateNested()` и `@Type(() => NestedDto)` из class-transformer на поле. Без `@Type` вложенный объект останется обычным объектом и не проверится.

## [[08 Interceptors в NestJS|Interceptors в NestJS]]

Как interceptor выполняет код до и после handler'а?
?
Код до `next.handle()` выполняется перед handler'ом. `next.handle()` возвращает `Observable` с результатом, а операторы `map`, `tap`, `catchError` обрабатывают его после.

Как interceptor может вернуть ответ, не вызывая handler?
?
Не вызывать `next.handle()` и вернуть свой `Observable`, например `of(cachedValue)`. Так работает кэширование.

Interceptor или middleware для логирования времени ответа и почему?
?
Interceptor: он знает handler и получает результат, поэтому может замерить время выполнения и залогировать ответ.

Как скрыть поле `password` из ответа API?
?
`ClassSerializerInterceptor` и `@Exclude()` на поле. Handler должен вернуть экземпляр класса, а не обычный объект.

## [[09 Exception filters в NestJS|Exception filters в NestJS]]

Что получит клиент, если сервис бросит обычный `Error`, а не `HttpException`?
?
500 `Internal server error` без деталей: встроенный filter понимает только `HttpException`.

В каком порядке Nest ищет exception filter и сколько filters обработают одно исключение?
?
Route → controller → global. Исключение обрабатывает только первый подходящий filter.

Зачем `ArgumentsHost` в exception filter?
?
Он даёт доступ к аргументам в любом транспорте: `switchToHttp()`, `switchToRpc()`, `switchToWs()`. Один filter работает и для HTTP, и для микросервисов.

Почему глобальный filter лучше регистрировать через `APP_FILTER`?
?
Тогда filter создаёт DI-контейнер, и в него можно внедрить логгер или клиент Sentry. `useGlobalFilters(new X())` работает вне DI.

## [[10 Конфигурация и env в NestJS|Конфигурация и env в NestJS]]

Зачем валидировать переменные окружения при старте приложения?
?
Чтобы приложение с неправильным конфигом не запустилось вовсе: ошибка видна сразу при деплое, а не на первом запросе в проде.

Чем `config.get()` отличается от `config.getOrThrow()`?
?
`get` вернёт `undefined` или значение по умолчанию. `getOrThrow` выбросит ошибку, если значения нет, и уберёт `undefined` из типа.

Почему `FLAG=false` в `.env` может включить флаг?
?
Все переменные окружения — строки. `'false'` — непустая строка, в `if` она truthy. Тип нужно приводить в схеме валидации.

Как передать значения из `ConfigService` в настройку другого модуля?
?
Через async-вариант dynamic module: `forRootAsync({ inject: [ConfigService], useFactory: (config) => ({...}) })`.

## [[11 Lifecycle hooks в NestJS|Lifecycle hooks в NestJS]]

В каком порядке вызываются lifecycle hooks при старте и остановке?
?
Старт: `onModuleInit` → `onApplicationBootstrap` → приём соединений. Остановка: `onModuleDestroy` → `beforeApplicationShutdown` → закрытие соединений → `onApplicationShutdown`.

Чем `onModuleInit` отличается от `onApplicationBootstrap`?
?
`onModuleInit` — готов текущий модуль. `onApplicationBootstrap` — инициализированы все модули, но приложение ещё не принимает соединения.

Почему при `SIGTERM` не вызывается `onModuleDestroy` и как это исправить?
?
Hooks остановки по сигналу по умолчанию выключены. Нужно вызвать `app.enableShutdownHooks()` в `main.ts`.

## [[12 Микросервисы в NestJS|Микросервисы в NestJS]]

Чем `@MessagePattern` отличается от `@EventPattern`?
?
`@MessagePattern` — запрос-ответ: клиент вызывает `send()` и ждёт результат. `@EventPattern` — событие без ответа: клиент вызывает `emit()`.

Почему `client.send()` может ничего не отправить?
?
Он возвращает холодный `Observable`: сообщение уходит только после подписки. Нужен `firstValueFrom()` или `subscribe()`, плюс `timeout()`.

Какая ловушка с `noAck` в RMQ transport NestJS?
?
По умолчанию `noAck: true`: сообщение подтверждается сразу и теряется, если consumer упадёт. Нужно `noAck: false` и `ack` через `RmqContext` после обработки.

Когда выбрать gRPC, а когда RabbitMQ?
?
gRPC — синхронный вызов со строгим контрактом, когда ответ нужен сразу. RabbitMQ — асинхронные события и фоновые задачи, когда получатель может быть временно недоступен.

## [[13 Тестирование в NestJS|Тестирование в NestJS]]

Как подменить зависимость моком в `TestingModule`?
?
`.overrideProvider(X).useValue(mock)` перед `compile()` или `{ provide: X, useValue: mock }` прямо в `providers`.

Чем `moduleRef.get()` отличается от `moduleRef.resolve()`?
?
`get()` возвращает singleton. Для request- и transient-scoped provider'ов нужен `await moduleRef.resolve()`.

Почему в e2e-тесте может не работать валидация из `main.ts`?
?
`main.ts` в тесте не выполняется, и `useGlobalPipes` не вызывается. Нужно повторить настройку в тесте или зарегистрировать pipe через `APP_PIPE`.

Как отключить guard в тесте контроллера?
?
`.overrideGuard(JwtAuthGuard).useValue({ canActivate: () => true })`.

## [[14 Циклические зависимости и ловушки NestJS|Циклические зависимости и ловушки NestJS]]

Как решить циклическую зависимость между двумя сервисами и какое решение правильнее?
?
Временно — `forwardRef()` с обеих сторон. Правильнее убрать цикл: вынести общую логику в третий сервис или заменить прямой вызов событием.

Почему в глобальном guard, созданном через `new`, внедрённый сервис оказывается `undefined`?
?
`app.useGlobalGuards(new X())` создаёт guard вне DI-контейнера. Нужно регистрировать через `{ provide: APP_GUARD, useClass: X }`.

Почему `@Res()` ломает interceptors и как этого избежать?
?
С `@Res()` ответ отправляешь вручную, и Nest не передаёт результат handler'а дальше по конвейеру. Если нужен `res`, используй `@Res({ passthrough: true })`.
