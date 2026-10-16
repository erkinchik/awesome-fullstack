---
status: 🔴 не начал
---
# Promise и цепочки then

> [!core] Одной фразой
> Promise — объект-обещание результата асинхронной операции. Он один раз переходит из `pending` в `fulfilled` или `rejected`, а `.then` возвращает новый Promise, поэтому шаги выстраиваются в цепочку.

## Как работает

1. **Состояния:** `pending` → `fulfilled` (со значением) или `rejected` (с ошибкой). Перейдя в одно из них, Promise больше не меняется.
2. **Executor** — функция внутри `new Promise((resolve, reject) => ...)`. Она выполняется **синхронно**, сразу при создании.
3. **Колбэки `.then` всегда асинхронны.** Даже если Promise уже выполнен, колбэк попадёт в очередь микрозадач.
4. **`.then` возвращает новый Promise.** То, что вернул колбэк, становится его значением. Если колбэк вернул Promise, цепочка ждёт его. Если бросил ошибку — новый Promise отклонён.
5. **Ошибка идёт по цепочке вниз**, пропуская `.then`, до ближайшего `.catch`.
6. **`.catch(fn)`** — то же, что `.then(undefined, fn)`. Если обработчик вернул значение, цепочка **восстанавливается** и идёт дальше по `.then`.
7. **`.finally`** выполняется при любом исходе, не получает значения и пропускает результат дальше.

Promise появился как замена вложенным колбэкам (callback hell): шаги идут друг за другом, а ошибки обрабатываются в одном месте.

## Пример

```js
new Promise((resolve) => {
  console.log('executor');
  resolve(1);
})
  .then((x) => x + 1)
  .then(() => {
    throw new Error('boom');
  })
  .catch(() => 1)
  .then((x) => console.log('result', x + 1))
  .finally(() => console.log('finally'));
console.log('after');
```

```text
executor
after
result 2
finally
```

**Почему так:**
1. Executor выполнился синхронно, раньше `after`.
2. Все `.then` — микрозадачи, они ждут конца синхронного кода.
3. Второй `.then` бросил ошибку, `.catch` её поймал и вернул `1` — цепочка снова выполнена.
4. Дальше `1 + 1 = 2`, затем `finally`.

> [!interview] На собесе спросят
> - **«Что будет с отклонённым Promise без `.catch`?»** Событие `unhandledRejection`. С Node.js 15 процесс по умолчанию завершается с ошибкой, в браузере — `unhandledrejection` и ошибка в консоли.
> - **«Как превратить колбэк-API в Promise?»** Обернуть в `new Promise((resolve, reject) => fn(args, (err, data) => err ? reject(err) : resolve(data)))` или использовать `util.promisify`.
> - **«Зачем `.catch` посередине цепочки?»** Для запасного варианта: `fetch(primary).catch(() => fetch(fallback)).then(...)`.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Какие состояния есть у Promise?
> - Executor в `new Promise` выполняется синхронно или асинхронно?
> - Что возвращает `.then()` и почему цепочка работает?
> - Что произойдёт, если `.catch()` вернёт значение?
>
> Ответы — в [[Асинхронный JavaScript — карточки|карточках]] (колода `js/async`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[02 Микрозадачи и макрозадачи\|Микрозадачи и макрозадачи]] | [[00 Асинхронный JavaScript\|Асинхронный JavaScript]] | [[04 Комбинаторы Promise\|Комбинаторы Promise]] |

**Подробно в справочнике:**
- [[nodejs#Promise Basics — State Machine|Promise Basics — State Machine]]
- [[nodejs#Promise Chaining|Promise Chaining]]
- [[interview-javascript#36. Callback Hell|Callback Hell]]
- [[async-javascript|Задача про цепочку с .catch посередине]]
