---
status: 🔴 не начал
---
# Narrowing и type guards

> [!core] Одной фразой
> Narrowing — сужение широкого типа до конкретного внутри ветки `if` или `switch`. Type guard — проверка, после которой TypeScript знает точный тип.

## Как работает

Встроенные проверки:
- **`typeof x === 'string'`** — для примитивов;
- **`x instanceof Error`** — для экземпляров классов;
- **`'meow' in animal`** — есть ли у объекта свойство;
- **truthiness `if (x)`** — убирает `null` и `undefined` (но и `''`, и `0` тоже);
- **сравнение поля-литерала** — для discriminated union.

Когда встроенных проверок не хватает, пишут свои:
- **type predicate** — функция с типом возврата `value is User`. Возвращает `boolean`, в ветке `true` тип сужен.
- **assertion function** — функция с `asserts value is User`. Ничего не возвращает, а при неверных данных бросает исключение. После вызова тип сужен до конца блока.

Компилятор верит предикату на слово. Если проверка внутри неверная, TypeScript этого не заметит.

## Пример

```ts
interface User { id: number; email: string }

function isUser(value: unknown): value is User {
  return (
    typeof value === 'object' && value !== null &&
    'id' in value && typeof value.id === 'number' &&
    'email' in value && typeof value.email === 'string'
  );
}

function assertIsUser(value: unknown): asserts value is User {
  if (!isUser(value)) throw new Error('Invalid user payload');
}

const data: unknown = JSON.parse('{"id":1,"email":"a@b.com"}');
if (isUser(data)) console.log(data.email); // data: User

assertIsUser(data);
console.log(data.id);                      // data: User until the end of the scope
```

**Почему так:**
1. Сначала проверяем, что это объект и не `null`: `typeof null === 'object'`.
2. После `'id' in value` TypeScript знает, что поле есть, и пускает к `value.id` без каста.
3. Предикат `value is User` переносит сужение из функции в место вызова.
4. Assertion function удобна в начале функции: проверил один раз и дальше работаешь с типом, без вложенного `if`.

> [!interview] На собесе спросят
> - **«Чем type predicate отличается от assertion function?»** Предикат возвращает `boolean`, и тип сужается внутри `if`. Assertion бросает исключение, и тип сужается до конца блока.
> - **«Почему `if (value)` опасен для `string | null`?»** Пустая строка тоже отсеется. Если `''` — допустимое значение, проверяй `value !== null`.
> - **«Что нового в TS 5.5?»** Компилятор сам выводит предикат для простых стрелок: `[1, null].filter(x => x !== null)` теперь даёт `number[]`.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Какие встроенные type guards ты знаешь?
> - Как написать свой type guard?
> - Чем type predicate отличается от assertion function?
> - Почему неверная проверка внутри type guard опасна?
>
> Ответы — в [[TypeScript — карточки|карточках]] (колода `typescript`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[04 Union и discriminated union\|Union-типы]] | [[00 TypeScript\|TypeScript]] | [[06 Generics в TypeScript\|Generics]] |

**Подробно в справочнике:**
- [[typescript#Q5 — Type Guards|Q5 — Type Guards]]
- [[interview-typescript#Type guards 🟢|Type guards]]
