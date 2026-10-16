---
status: 🔴 не начал
---
# async/await и обработка ошибок

> [!core] Одной фразой
> `async`/`await` — синтаксис поверх Promise: `async`-функция всегда возвращает Promise, а `await` приостанавливает её до результата и бросает ошибку, если Promise отклонён. Ошибки ловят обычным `try/catch`.

## Как работает

1. `async`-функция **всегда** возвращает Promise. `return x` выполняет его со значением `x`, `throw` — отклоняет.
2. Код до первого `await` выполняется синхронно, в момент вызова.
3. `await p` приостанавливает функцию. Продолжение попадает в очередь микрозадач, даже если `p` уже выполнен.
4. Отклонённый Promise на `await` превращается в исключение, его ловит `try/catch`.
5. `await` работает только внутри `async`-функции или на верхнем уровне ES-модуля.

**Последовательно или параллельно.** Три `await` подряд выполняются друг за другом, время складывается. Независимые запросы запускают вместе через `Promise.all`.

**Типичные ошибки:**
- забыли `await` внутри `try` — ошибка прилетит позже и мимо `catch`;
- `arr.forEach(async ...)` — ничего не ждёт, ошибки становятся unhandled rejection;
- `return promise` внутри `try` без `await` — ошибку не поймает этот `catch`.

## Пример

```js
async function getData() {
  return await Promise.resolve('I made it');
}
const data = getData();
console.log(data);
data.then((res) => console.log(res));
async function withoutAwait() {
  try {
    return Promise.reject(new Error('boom'));
  } catch {
    return 'caught inside';
  }
}
async function withAwait() {
  try {
    return await Promise.reject(new Error('boom'));
  } catch {
    return 'caught inside';
  }
}
withoutAwait().catch((e) => console.log('caller got:', e.message));
withAwait().then((v) => console.log('withAwait:', v));
```

```text
Promise { <pending> }
I made it
withAwait: caught inside
caller got: boom
```

**Почему так:**
1. `getData()` вернула Promise, а не строку. Функция ещё ждёт на `await`, поэтому он `pending`.
2. В `withoutAwait` функция вернула отклонённый Promise и вышла из `try`. Ошибка всплыла уже у вызывающего кода.
3. В `withAwait` ошибка возникла на `await` внутри `try`, и её поймал локальный `catch`.

> [!interview] На собесе спросят
> - **«Где ловить ошибки?»** Там, где можешь что-то сделать: повторить, подставить запасной вариант, вернуть пользователю понятный ответ. Иначе — пробросить дальше, добавив контекст (`new Error('load user', { cause: err })`).
> - **«Как обработать частичный отказ?»** `Promise.allSettled`: показать то, что загрузилось, а для остального — заглушку.
> - **«Можно ли сделать `constructor` асинхронным?»** Нет. Используют статический `async create()` или сохраняют `this.ready = this.init()` и ждут его в методах.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что возвращает `async`-функция?
> - Как выполнить несколько независимых запросов параллельно через `await`?
> - Почему `try/catch` не ловит ошибку, если забыть `await`?
> - Когда `return await` отличается от `return`?
>
> Ответы — в [[Асинхронный JavaScript — карточки|карточках]] (колода `js/async`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[04 Комбинаторы Promise\|Комбинаторы Promise]] | [[00 Асинхронный JavaScript\|Асинхронный JavaScript]] | [[06 Задачи на порядок вывода\|Порядок вывода]] |

**Подробно в справочнике:**
- [[interview-javascript#35. Error Handling with Promises|Error Handling with Promises]]
- [[nodejs#Async Error Handling|Async Error Handling]]
- [[nodejs#async/await — Syntactic Sugar|async/await — Syntactic Sugar]]
- [[javascript#Array methods and async/await|Array methods and async/await]]
