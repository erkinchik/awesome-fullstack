---
status: 🔴 не начал
---
# Generics в TypeScript

> [!core] Одной фразой
> Generic — параметр типа: функция или класс работает с любым типом, но не теряет его, в отличие от `any`. Constraint `extends` ограничивает, какие типы можно подставить.

## Как работает

- **`<T>`** — как параметр функции, только для типа. При вызове TypeScript обычно сам выводит `T` из аргументов: `identity(42)` даёт `T = number`.
- **Constraint `T extends X`** — `T` может быть любым типом, совместимым с `X`. Внутри функции доступны поля `X`.
- **`K extends keyof T`** — `K` может быть только ключом `T`. На этом построены почти все utility types.
- **Значение по умолчанию** — `interface ApiResponse<T = unknown>`, если тип не передали.
- Generic бывают функции, интерфейсы, `type` и классы: `Repository<User>`, `Stack<number>`.

Без generics пришлось бы выбирать: либо копия функции под каждый тип, либо `any` и потеря проверки типов.

## Пример

```ts
function identity<T>(value: T): T {
  return value;
}
const n = identity(42);          // n: number

function logLength<T extends { length: number }>(item: T): T {
  console.log(item.length);      // allowed: T is guaranteed to have length
  return item;
}
logLength('hello');              // OK
logLength([1, 2, 3]);            // OK
logLength(42);                   // Error: number has no 'length'

function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}
const user = { id: 1, name: 'Alice' };
const name = getProperty(user, 'name'); // name: string
getProperty(user, 'age');               // Error: '"age"' is not assignable to '"name" | "id"'
```

**Почему так:**
1. `identity` возвращает тот же тип, что получила. С `any` результат тоже был бы `any`.
2. Constraint пускает строки и массивы (у них есть `length`) и отсекает `number`.
3. В `getProperty` компилятор выводит `K = 'name'`, а тип результата `T[K]` — `string`.
4. Ключа `'age'` нет в `keyof T`, поэтому ошибка видна до запуска.

> [!interview] На собесе спросят
> - **«Зачем generics, если есть `any`?»** `any` теряет тип на выходе. Generic связывает вход и выход: что передал, то и получил.
> - **«Безопасен ли `fetchJSON<User>(url)`?»** Нет. Generic здесь только прячет каст `as User`, ответ сервера никто не проверял. Нужна runtime-валидация, см. [[14 Runtime-валидация и zod|Runtime-валидация]].
> - **«Как `T` попадает в функцию?»** Обычно TypeScript выводит его из аргументов. Явно (`identity<string>('a')`) пишут, когда вывести не из чего.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Зачем generics, если есть `any`?
> - Что делает constraint `T extends { length: number }`?
> - Как типизировать функцию `getProperty(obj, key)`?
> - Почему `fetchJSON<User>(url)` не гарантирует, что пришёл `User`?
>
> Ответы — в [[TypeScript — карточки|карточках]] (колода `typescript`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[05 Narrowing и type guards\|Type guards]] | [[00 TypeScript\|TypeScript]] | [[07 keyof, typeof и indexed access\|keyof и typeof]] |

**Подробно в справочнике:**
- [[typescript#Q3 — Generics|Q3 — Generics]]
- [[interview-typescript#Generics 🔴|Generics]]
