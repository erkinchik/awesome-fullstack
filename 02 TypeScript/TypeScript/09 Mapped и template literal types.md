---
status: 🔴 не начал
---
# Mapped и template literal types

> [!core] Одной фразой
> Mapped type проходит по ключам типа и строит из каждого новое поле: `{ [K in keyof T]: ... }`. Template literal types собирают строковые типы как шаблонные строки JS: `` `on${string}` ``.

## Как работает

**Mapped type** — цикл `for...in` для типов:
- `[K in keyof T]: T[K]` — копия типа;
- модификаторы: `?` и `readonly` добавляют, `-?` и `-readonly` убирают;
- `as` переименовывает ключ (TS 4.1+): `` [K in keyof T as `get${Capitalize<K & string>}`] ``;
- если `as` вернул `never`, ключ удаляется — так фильтруют поля по типу.

**Template literal type** — строковый тип по шаблону. Если подставить union, получатся все комбинации: `` `${'GET' | 'POST'} ${'/users' | '/posts'}` `` — четыре строки. Помогают встроенные `Capitalize`, `Uppercase`, `Lowercase`.

Так устроены `Partial`, `Required`, `Readonly`, `Record`.

## Пример

```ts
interface User {
  id: number;
  name: string;
  email: string;
}

type MyPartial<T> = { [K in keyof T]?: T[K] };
type Mutable<T> = { -readonly [K in keyof T]: T[K] };

type Getters<T> = {
  [K in keyof T as `get${Capitalize<K & string>}`]: () => T[K];
};
type UserGetters = Getters<User>;
// { getId: () => number; getName: () => string; getEmail: () => string }

type PickByValue<T, V> = {
  [K in keyof T as T[K] extends V ? K : never]: T[K];
};
// { name: string; email: string }
type StringFields = PickByValue<User, string>;

type CssValue = `${number}${'px' | 'rem'}`;
const ok: CssValue = '16px';
// Error: not assignable to '`${number}px` | `${number}rem`'
const bad: CssValue = '16vw';
```

**Почему так:**
1. `MyPartial` повторяет встроенный `Partial`: тот же цикл по ключам плюс `?`.
2. `K & string` нужен, потому что ключ может быть `number` или `symbol`, а `Capitalize` принимает только строки.
3. В `PickByValue` для поля `id` условие даёт `never`, и ключ пропадает.
4. `CssValue` описывает бесконечное множество строк, но `'16vw'` под шаблон не подходит.

> [!interview] На собесе спросят
> - **«Как устроен `Readonly`?»** `{ readonly [K in keyof T]: T[K] }`. Убрать `readonly` можно модификатором `-readonly`.
> - **«Как оставить только поля-функции?»** Mapped type с `as T[K] extends Function ? K : never`.
> - **«Где template literal types полезны?»** Имена событий (`onClick`), пути API, CSS-значения, ключи вида `user:${string}`.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Как написать `Partial` через mapped type?
> - Как убрать модификатор `readonly` или `?`?
> - Как переименовать или отфильтровать ключи в mapped type?
> - Что такое template literal type и что будет, если подставить union?
>
> Ответы — в [[TypeScript — карточки|карточках]] (колода `typescript`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[08 Utility types в TypeScript\|Utility types]] | [[00 TypeScript\|TypeScript]] | [[10 Conditional types и infer\|Conditional types]] |

**Подробно в справочнике:**
- [[typescript#Q13 — Mapped Types|Q13 — Mapped Types]]
- [[typescript#Q14 — Template Literal Types|Q14 — Template Literal Types]]
- [[interview-typescript#Mapped Types 🔴|Mapped Types]]
