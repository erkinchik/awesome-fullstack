# TypeScript — карточки

> [!info] Это колода для Spaced Repetition, читать её глазами не нужно
> `Cmd+P` → «Spaced Repetition: Review flashcards from all notes» → колода `typescript`.
> Вопрос показывается без ответа: сначала объясни вслух, потом открывай.

#flashcards/typescript

## [[01 Type и interface в TypeScript|Type и interface]]

Что умеет `type`, но не умеет `interface`?
?
Алиас примитива и union (`type ID = string | number`), кортежи, conditional, mapped и template literal types. Interface — всегда один объектный тип.

Что такое declaration merging и зачем он нужен?
?
Два `interface` с одним именем TypeScript склеивает в один. Так дописывают поля в чужие типы (`Window`, `Express.Request`), не трогая библиотеку. С `type` повторное объявление — ошибка.

Как добавить поле `user` в `Request` из Express?
?
В `.d.ts` объявить `declare global { namespace Express { interface Request { user?: ... } } }` и `export {}`. Заполнить поле в рантайме должен middleware.

Что выбрать по умолчанию: `type` или `interface`?
?
`interface` для формы объектов, `type` для union, кортежей и вычисляемых типов. Главное — единообразие в проекте.

## [[02 Структурная типизация и branded types|Структурная типизация и branded types]]

Чем структурная типизация отличается от номинальной?
?
В структурной совместимость решает набор полей: подходит всё, у чего есть нужные поля. В номинальной (Java, C#) должно совпадать имя типа или быть явное наследование.

Почему литерал с лишним полем — ошибка, а та же переменная — нет?
?
Для свежего объектного литерала TypeScript проверяет лишние поля: скорее всего, это опечатка. У переменной проверки нет, работают обычные структурные правила.

Что такое branded type и как его сделать?
?
Тип с фиктивным полем-меткой: `type UserId = string & { readonly __brand: 'UserId' }`. Значение получают через одну функцию с кастом `as UserId`. В рантайме это обычная строка.

Какую проблему решают branded types?
?
Одинаковые по форме типы становятся несовместимыми. Нельзя передать `OrderId` вместо `UserId` или непроверенную строку вместо `Email`.

## [[03 any, unknown и never|any, unknown и never]]

Чем `unknown` отличается от `any`?
?
Оба принимают любое значение. С `any` можно делать что угодно без проверок, а `unknown` нельзя использовать, пока не сузишь тип через `typeof`, `instanceof` или type guard.

Почему `any` называют заразным?
?
Всё, что получено из `any` (поле, результат вызова), тоже `any`. Проверка типов отключается дальше по цепочке.

Как с помощью `never` проверить, что в `switch` обработаны все варианты?
?
В `default` присвоить значение в переменную типа `never`. Если какой-то вариант union забыли, присваивание не скомпилируется.

Какой тип давать данным из `JSON.parse` и ответа API?
?
`unknown`, а затем проверить в рантайме (type guard, Zod). Так компилятор заставит обработать неверные данные.

## [[04 Union и discriminated union|Union и discriminated union]]

Чем union отличается от intersection?
?
Union `A | B` — значение одного из типов, без проверки доступны только общие поля. Intersection `A & B` — значение со всеми полями обоих типов.

Что такое discriminated union и как TypeScript сужает его тип?
?
Union объектов с общим полем-литералом (`status: 'success' | 'error'`). После проверки этого поля в `if` или `switch` TypeScript знает конкретный вариант и его поля.

Почему discriminated union лучше объекта с необязательными полями?
?
Невозможное состояние нельзя записать: у варианта `success` нет поля `error`. Объект с `data?` и `error?` разрешает любые комбинации.

Что получится из `string & number`?
?
`never`: значения, которое одновременно строка и число, не существует.

## [[05 Narrowing и type guards|Narrowing и type guards]]

Какие встроенные type guards ты знаешь?
?
`typeof` для примитивов, `instanceof` для классов, `in` для проверки свойства, truthiness для `null`/`undefined`, сравнение поля-литерала в discriminated union.

Как написать свой type guard?
?
Функция с типом возврата `value is User`, которая возвращает `boolean`. В ветке `true` тип сужен до `User`.

Чем type predicate отличается от assertion function?
?
Predicate (`value is T`) возвращает `boolean`, тип сужается внутри `if`. Assertion (`asserts value is T`) бросает исключение при неверных данных, тип сужается до конца блока.

Почему неверная проверка внутри type guard опасна?
?
Компилятор верит предикату на слово и не проверяет его логику. Ошибка в проверке даёт неверный тип без единой ошибки компиляции.

## [[06 Generics в TypeScript|Generics в TypeScript]]

Зачем generics, если есть `any`?
?
`any` теряет тип на выходе. Generic связывает вход и выход: `identity(42)` возвращает `number`, а не `any`.

Что делает constraint `T extends { length: number }`?
?
Разрешает подставить только типы с полем `length` (строки, массивы) и даёт обращаться к `length` внутри функции. `number` не пройдёт.

Как типизировать функцию `getProperty(obj, key)`?
?
`function getProperty<T, K extends keyof T>(obj: T, key: K): T[K]`. Ключ проверяется, тип результата точный.

Почему `fetchJSON<User>(url)` не гарантирует, что пришёл `User`?
?
Generic только прячет каст `as User`, ответ никто не проверял. Нужна runtime-валидация, например Zod.

## [[07 keyof, typeof и indexed access|keyof, typeof и indexed access]]

Что вернёт `keyof` для интерфейса и для индексной сигнатуры?
?
Для интерфейса — union имён полей: `'id' | 'name'`. Для `{ [k: string]: number }` — `string | number`, потому что числовые ключи в JS приводятся к строкам.

Как получить union значений константного объекта?
?
`(typeof OBJ)[keyof typeof OBJ]`, при этом объект объявлен с `as const`.

Зачем `as const`, когда выводишь тип из объекта?
?
Без него значения расширяются до `string` и `number`. С ним поля становятся `readonly`, а значения — литералами, и получается точный union.

Как достать тип элемента массива из поля интерфейса?
?
Indexed access с `[number]`: `Order['items'][number]`.

## [[08 Utility types в TypeScript|Utility types в TypeScript]]

Какие utility types ты используешь для DTO создания и обновления?
?
Создание — `Omit<User, 'id'>` или `Pick<User, ...>`. Обновление — `Partial` от DTO создания. Все DTO выводятся из одной сущности.

Чем `Omit` отличается от `Exclude`?
?
`Omit` убирает ключи из объектного типа. `Exclude` убирает члены из union.

Как получить тип, который возвращает async-функция?
?
`Awaited<ReturnType<typeof fn>>`: `ReturnType` даёт `Promise<T>`, `Awaited` разворачивает его.

Защищает ли `Readonly<T>` объект в рантайме?
?
Нет, только при компиляции, и неглубоко. Для рантайма нужен `Object.freeze`.

## [[09 Mapped и template literal types|Mapped и template literal types]]

Как написать `Partial` через mapped type?
?
`type MyPartial<T> = { [K in keyof T]?: T[K] }`.

Как убрать модификатор `readonly` или `?`?
?
Минусом перед модификатором: `-readonly [K in keyof T]` и `[K in keyof T]-?`.

Как переименовать или отфильтровать ключи в mapped type?
?
Через `as`: `` [K in keyof T as `get${Capitalize<K & string>}`] `` переименовывает. Если `as` возвращает `never`, ключ удаляется.

Что такое template literal type и что будет, если подставить union?
?
Строковый тип по шаблону, например `` `${number}px` ``. С union получатся все комбинации: `` `${'GET' | 'POST'} /users` `` — две строки.

## [[10 Conditional types и infer|Conditional types и infer]]

Что такое conditional type?
?
Тернарный оператор для типов: `T extends U ? X : Y`. Если `T` совместим с `U`, результат `X`, иначе `Y`.

Что делает `infer` и где его можно писать?
?
Захватывает часть типа при сопоставлении: `T extends Promise<infer U> ? U : T`. Пишут только в части `extends` conditional type.

Что такое дистрибутивность и как её отключить?
?
Conditional type с голым параметром применяется к каждому члену union отдельно. Отключается обёрткой в кортеж: `[T] extends [U]`.

Как работает `Exclude` и зачем там `never`?
?
`T extends U ? never : T` применяется к каждому члену union. Совпавшие члены превращаются в `never` и исчезают из union.

## [[11 Enum или union литералов|Enum или union литералов]]

Во что компилируется enum и чем он отличается от остальных типов?
?
В JS-объект (IIFE). Обычные типы при компиляции исчезают, а enum остаётся в коде.

Почему строковый enum не принимает обычную строку?
?
Enum сравнивается по имени, а не по значению: `'ADMIN'` не совместим с `Role.Admin`. Данные из API приходится приводить.

Как получить union значений из объекта `as const`?
?
`(typeof ROLE)[keyof typeof ROLE]` даёт `'ADMIN' | 'USER'`.

Что выбрать в новом коде: enum, `as const` или union строк?
?
Union строк, а если нужны значения в рантайме — объект `as const`. Enum — если так принято в проекте или фреймворке.

## [[12 Декораторы в TypeScript|Декораторы в TypeScript]]

Что такое декоратор и когда он вызывается?
?
Функция, которая получает класс, метод, свойство или параметр и добавляет метаданные или подменяет поведение. Вызывается один раз при объявлении класса.

Чем legacy-декораторы отличаются от стандартных TC39?
?
Legacy включаются `experimentalDecorators`, их используют NestJS, TypeORM, Angular, и только они умеют декорировать параметры. Стандартные (TS 5.0+) работают без флага, но API другой.

Как NestJS узнаёт, какие зависимости передать в конструктор?
?
`emitDecoratorMetadata` записывает типы параметров конструктора в `design:paramtypes` для класса с декоратором (`@Injectable()`). Контейнер читает их через `reflect-metadata`.

Почему нельзя инжектить зависимость по интерфейсу?
?
Интерфейсы стираются при компиляции и не попадают в метаданные. Нужен токен: `@Inject('TOKEN')`.

## [[13 Strict mode в tsconfig|Strict mode в tsconfig]]

Что включает `"strict": true`?
?
Набор флагов: `strictNullChecks`, `noImplicitAny`, `strictFunctionTypes`, `strictPropertyInitialization`, `strictBindCallApply`, `noImplicitThis`, `useUnknownInCatchVariables`, `alwaysStrict`.

Какой strict-флаг ловит больше всего ошибок и почему?
?
`strictNullChecks`: `null` и `undefined` нужно явно разрешать и проверять, поэтому пропадают ошибки вида `Cannot read properties of undefined`.

Как включить strict в большом проекте без strict?
?
По одному флагу, начиная со `strictNullChecks`, и по модулям. В новом проекте — сразу `strict: true`.

Какой тип у переменной в `catch` в strict-режиме?
?
`unknown` (флаг `useUnknownInCatchVariables`). Перед использованием тип нужно сузить, например `err instanceof Error`.

## [[14 Runtime-валидация и zod|Runtime-валидация и zod]]

Почему `JSON.parse(raw) as User` небезопасен?
?
`as` ничего не проверяет, а типы стираются при компиляции. Если поля нет, TypeScript всё равно считает, что оно есть, и ошибка всплывёт дальше по коду.

Где валидировать внешние данные?
?
Один раз на границе: контроллер, обработчик сообщения, загрузка конфига. Дальше код доверяет типу.

Как Zod связывает схему и тип?
?
Тип выводится из схемы: `type Dto = z.infer<typeof Schema>`. Схема и тип не расходятся, а `safeParse` возвращает проверенные типизированные данные.

Почему ошибка в `catch` имеет тип `unknown` и как с ней работать?
?
В JS можно бросить любое значение, не только `Error`. Сужать через `err instanceof Error`, иначе `String(err)`.
