---
status: 🔴 не начал
---
# Union и discriminated union

> [!core] Одной фразой
> Union `A | B` — значение одного из типов, intersection `A & B` — значение, у которого есть всё сразу. Discriminated union — union объектов с общим полем-литералом, по которому TypeScript понимает, какой вариант перед ним.

## Как работает

- **Union (`|`, «или»).** Пока не проверил, какой это вариант, доступны только общие для всех вариантов поля.
- **Intersection (`&`, «и»).** Объединяет поля нескольких типов: `Timestamped & SoftDeletable` требует и `createdAt`, и `deletedAt`.
- **Discriminated union.** У каждого варианта есть поле с уникальным литералом: `kind: 'circle'`, `status: 'error'`. Проверил это поле — TypeScript сузил тип до одного варианта и показывает только его поля.

Почему это лучше, чем один объект с кучей необязательных полей: невозможное состояние нельзя даже записать. У ответа с `status: 'success'` не может быть поля `error`.

## Пример

```ts
type ApiResult<T> =
  | { status: 'loading' }
  | { status: 'success'; data: T }
  | { status: 'error'; error: string };

function render(r: ApiResult<string[]>): string {
  switch (r.status) {
    case 'loading':
      return 'Загрузка...';
    case 'success':
      return r.data.join(', '); // r is { status: 'success'; data: string[] }
    case 'error':
      return r.error;           // r is { status: 'error'; error: string }
  }
}

// Bad alternative: impossible states compile fine
type Loose = { loading: boolean; data?: string[]; error?: string };
const broken: Loose = { loading: true, data: [], error: 'boom' };
```

**Почему так:**
1. До `switch` у `r` есть только общее поле `status`, к `r.data` обратиться нельзя.
2. В каждой ветке TypeScript сужает `r` по значению `status`.
3. Все три варианта обработаны, поэтому компилятор не требует `return` после `switch`.
4. Тип `Loose` разрешает «загружается, есть данные и есть ошибка» одновременно. Discriminated union такое состояние запрещает.

> [!interview] На собесе спросят
> - **«Как добавить проверку полноты?»** В `default` присвоить значение в переменную типа `never`. Подробно — в [[03 any, unknown и never|any, unknown и never]].
> - **«Что будет, если пересечь несовместимые типы?»** `string & number` даёт `never`: значения, которое одновременно строка и число, не существует.
> - **«Чем `A & B` отличается от `interface C extends A, B`?»** Результат похож. Но при конфликте полей `extends` сразу даёт ошибку, а `&` молча пересекает типы полей, иногда до `never`.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем union отличается от intersection?
> - Что такое discriminated union и как TypeScript сужает его тип?
> - Почему discriminated union лучше объекта с необязательными полями?
> - Что получится из `string & number`?
>
> Ответы — в [[TypeScript — карточки|карточках]] (колода `typescript`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[03 any, unknown и never\|any, unknown, never]] | [[00 TypeScript\|TypeScript]] | [[05 Narrowing и type guards\|Type guards]] |

**Подробно в справочнике:**
- [[typescript#Q4 — Union Types and Intersection Types|Q4 — Union Types and Intersection Types]]
- [[interview-typescript#Type guards 🟢|Type guards: discriminated unions]]
