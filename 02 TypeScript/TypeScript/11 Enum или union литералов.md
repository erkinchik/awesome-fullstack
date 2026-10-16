---
status: 🔴 не начал
---
# Enum или union литералов

> [!core] Одной фразой
> Enum — набор именованных констант, который, в отличие от обычных типов, остаётся в JS-коде объектом. В современном TypeScript чаще пишут union строк или объект `as const`: результат тот же, но проще и без особых правил.

## Как работает

**Три варианта:**
1. **Union строк** `type Direction = 'UP' | 'DOWN'` — только тип, в JS ничего не попадает.
2. **Объект `as const`** + `type Direction = (typeof DIRECTION)[keyof typeof DIRECTION]` — есть значения в рантайме (можно перебрать) и union-тип.
3. **`enum`** — компилируется в объект (IIFE в JS-коде).

**Особенности enum:**
- **Числовой enum** нумеруется с 0 и имеет обратное отображение: `Direction[0] === 'Up'`.
- **Строковый enum** не принимает обычную строку: `'UP'` нельзя передать туда, где ждут `Direction.Up`. Это номинальное поведение — исключение из структурной типизации.
- **`const enum`** подставляется значениями при компиляции и не оставляет объекта. Но плохо работает с `isolatedModules` (esbuild, swc, Babel компилируют файлы по одному).

## Пример

```ts
enum Role { Admin = 'ADMIN', User = 'USER' }
function canEdit(role: Role) {}
canEdit(Role.Admin);  // OK
canEdit('ADMIN');     // Error: '"ADMIN"' is not assignable to parameter of type 'Role'

const ROLE = { Admin: 'ADMIN', User: 'USER' } as const;
type RoleValue = (typeof ROLE)[keyof typeof ROLE]; // 'ADMIN' | 'USER'
function canView(role: RoleValue) {}
canView(ROLE.Admin);  // OK
canView('ADMIN');     // OK: raw string from the API fits too
Object.values(ROLE);  // ['ADMIN', 'USER'] — iterable at runtime

enum Status { Draft, Published }
Status[0];            // 'Draft' — reverse mapping, numeric enums only
```

**Почему так:**
1. Строковый enum сравнивается по имени, а не по значению, поэтому строка `'ADMIN'` не подходит. Данные из API или базы придётся приводить.
2. Union-тип из `as const` принимает и константу, и обычную строку, и при этом остаётся строгим: `'OWNER'` не пройдёт.
3. Объект `as const` — обычный JS: его можно перебрать, и бандлер удалит его, если он не используется.

| | `enum` | `as const` объект | union строк |
|---|---|---|---|
| Значение в рантайме | да | да | нет |
| Принимает обычную строку | нет | да | да |
| Особые правила компиляции | да | нет | нет |

> [!interview] На собесе спросят
> - **«Что выбрать в новом коде?»** Union строк, а если нужен перебор значений — `as const` объект. Enum — если так принято в проекте или фреймворке.
> - **«Можно ли записать `99` в переменную числового enum?»** С TS 5.0 литерал вне значений enum — ошибка. Но переменную типа `number` присвоить по-прежнему можно.
> - **«Что такое `const enum` и чем он плох?»** Подставляется значениями, объекта нет. Ломается при пофайловой компиляции (`isolatedModules`) и в опубликованных `.d.ts`.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Во что компилируется enum и чем он отличается от остальных типов?
> - Почему строковый enum не принимает обычную строку?
> - Как получить union значений из объекта `as const`?
> - Что выбрать в новом коде: enum, `as const` или union строк?
>
> Ответы — в [[TypeScript — карточки|карточках]] (колода `typescript`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[10 Conditional types и infer\|Conditional types]] | [[00 TypeScript\|TypeScript]] | [[12 Декораторы в TypeScript\|Декораторы]] |

**Подробно в справочнике:**
- [[typescript#Q10 — Enums vs Const Objects vs Union String Types|Q10 — Enums vs Const Objects vs Union String Types]]
- [[interview-typescript#Enums 🟡|Enums]]
