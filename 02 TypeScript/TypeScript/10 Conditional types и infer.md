---
status: 🔴 не начал
---
# Conditional types и infer

> [!core] Одной фразой
> Conditional type — тернарный оператор для типов: `T extends U ? X : Y`. Ключевое слово `infer` внутри условия «вытаскивает» часть типа, например тип результата функции или содержимое `Promise`.

## Как работает

- **`T extends U ? X : Y`** — если `T` совместим с `U`, результат `X`, иначе `Y`.
- **`infer R`** пишут только в части `extends`. Это как переменная, которую TypeScript заполняет при сопоставлении: `T extends Promise<infer U> ? U : T`.
- **Дистрибутивность.** Если `T` — голый параметр, а в него пришёл union, условие применяется к каждому члену отдельно, и результаты собираются обратно в union.
- **Отключить дистрибутивность** — обернуть в кортеж: `[T] extends [U]`.
- **`never` как результат** — убирает член из union. Так устроены `Exclude` и `NonNullable`.

На этом построены `ReturnType`, `Parameters`, `Awaited`, `Exclude`, `Extract`.

## Пример

```ts
type MyReturnType<T> = T extends (...args: any[]) => infer R ? R : never;
type R1 = MyReturnType<() => string>;            // string

type UnpackPromise<T> = T extends Promise<infer U> ? U : T;
type P1 = UnpackPromise<Promise<number>>;        // number
type P2 = UnpackPromise<boolean>;                // boolean

type ElementType<T> = T extends (infer E)[] ? E : never;
type E1 = ElementType<string[]>;                 // string

type IsString<T> = T extends string ? true : false;
type D = IsString<string | number>;              // boolean (true | false)

type IsStringStrict<T> = [T] extends [string] ? true : false;
type N = IsStringStrict<string | number>;        // false

type MyNonNullable<T> = T extends null | undefined ? never : T;
type NN = MyNonNullable<string | null | undefined>; // string
```

**Почему так:**
1. В `MyReturnType` TypeScript сопоставляет тип функции с шаблоном и кладёт тип результата в `R`.
2. `boolean` — не `Promise`, поэтому `UnpackPromise` возвращает его без изменений.
3. `IsString<string | number>` раскладывается на `IsString<string> | IsString<number>` = `true | false` = `boolean`.
4. В кортеже union проверяется целиком, а `string | number` не совместим со `string`.
5. В `MyNonNullable` члены `null` и `undefined` превращаются в `never` и исчезают из union.

> [!interview] На собесе спросят
> - **«Как устроен `ReturnType`?»** Conditional type с `infer R` в позиции результата функции.
> - **«Что такое дистрибутивность?»** Условие с голым параметром применяется к каждому члену union по отдельности. Отключается обёрткой `[T]`.
> - **«Где можно писать `infer`?»** Только в части `extends` conditional type.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что такое conditional type?
> - Что делает `infer` и где его можно писать?
> - Что такое дистрибутивность и как её отключить?
> - Как работает `Exclude` и зачем там `never`?
>
> Ответы — в [[TypeScript — карточки|карточках]] (колода `typescript`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[09 Mapped и template literal types\|Mapped types]] | [[00 TypeScript\|TypeScript]] | [[11 Enum или union литералов\|Enum или union]] |

**Подробно в справочнике:**
- [[typescript#Q12 — Conditional Types and infer|Q12 — Conditional Types and infer]]
- [[interview-typescript#Conditional Types 🔴|Conditional Types]]
