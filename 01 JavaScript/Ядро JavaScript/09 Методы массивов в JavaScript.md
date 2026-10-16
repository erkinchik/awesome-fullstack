---
status: 🔴 не начал
---
# Методы массивов в JavaScript

> [!core] Одной фразой
> `map`, `filter`, `reduce` и их родственники обходят массив и возвращают новое значение, не меняя исходный массив. Исключения — `sort`, `reverse`, `splice`, `push`: они мутируют массив.

## Как работает

| Метод | Что возвращает |
|---|---|
| `map(fn)` | новый массив той же длины |
| `filter(fn)` | новый массив из элементов, где `fn` вернула truthy |
| `reduce(fn, init)` | одно значение: сумма, объект, группировка |
| `find` / `findIndex` | первый подходящий элемент / его индекс (`undefined` / `-1`) |
| `some` / `every` | `true`, если подходит хотя бы один / все |
| `flat` / `flatMap` | массив, развёрнутый на уровень; `flatMap` = `map` + `flat(1)` |

**`sort` с подвохом.** Без компаратора элементы сравниваются как строки. Для чисел нужен `(a, b) => a - b`. `sort` меняет исходный массив; копию без мутации даёт `toSorted()` (ES2023) или `[...arr].sort()`.

**`reduce` без начального значения** на пустом массиве бросает `TypeError`. Начальное значение передают всегда.

**Методы массива не ждут `async`.** `forEach(async ...)` запускает все колбэки и сразу идёт дальше. Последовательно — `for...of` с `await`, параллельно — `await Promise.all(arr.map(async ...))`.

## Пример

```js
const users = [
  { name: 'Alice', age: 30, active: true },
  { name: 'Bob', age: 17, active: false },
  { name: 'Carol', age: 25, active: true },
];
console.log(users.filter((u) => u.active).map((u) => u.name));
console.log(users.reduce((sum, u) => sum + u.age, 0));
console.log(
  users.find((u) => u.age < 18)?.name,
  users.some((u) => u.age < 18),
  users.every((u) => u.age > 10),
);
console.log([10, 1, 2].sort());
console.log([10, 1, 2].sort((a, b) => a - b));
console.log(['a b', 'c'].flatMap((s) => s.split(' ')));
```

```text
[ 'Alice', 'Carol' ]
72
Bob true true
[ 1, 10, 2 ]
[ 1, 2, 10 ]
[ 'a', 'b', 'c' ]
```

**Почему так:**
1. `filter` оставил активных, `map` взял имена.
2. `reduce` сложил возраст, начав с `0`.
3. `find` вернул первый объект, `some` нашёл несовершеннолетнего, `every` проверил всех.
4. Без компаратора `'10' < '2'` как строки, поэтому `10` встал перед `2`.

> [!interview] На собесе спросят
> - **«`map` или `forEach`?»** `map`, если нужен новый массив. `forEach` — только для побочных эффектов, он всегда возвращает `undefined`.
> - **«Стабильна ли сортировка?»** Да, начиная с ES2019 `sort` обязан сохранять порядок равных элементов.
> - **«`find` или `filter`?»** `find` возвращает первый элемент и останавливается. `filter` всегда проходит весь массив и возвращает массив.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем `map`, `filter` и `reduce` отличаются друг от друга?
> - Почему `[10, 1, 2].sort()` даёт `[1, 10, 2]`?
> - Какие методы массива меняют исходный массив?
> - Почему `forEach` с `async`-колбэком не ждёт завершения?
>
> Ответы — в [[Ядро JavaScript — карточки|карточках]] (колода `js/core`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[08 Map Set и WeakMap\|Map, Set, WeakMap]] | [[00 Ядро JavaScript\|Ядро JavaScript]] | [[10 Модули ESM и CommonJS\|Модули]] |

**Подробно в справочнике:**
- [[javascript#16. Array Methods|Array Methods]]
- [[javascript#Array methods and async/await|Array methods and async/await]]
- [[interview-javascript#18. find() vs some() vs every()|find() vs some() vs every()]]
- [[interview-javascript#21. sort() Method Features|sort() Method Features]]
