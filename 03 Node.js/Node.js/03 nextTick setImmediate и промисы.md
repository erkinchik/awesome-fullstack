---
status: 🔴 не начал
---
# process.nextTick, setImmediate и промисы

> [!core] Одной фразой
> `process.nextTick` выполняется сразу после текущей операции, раньше промисов. `setImmediate` — в фазе check следующего круга event loop.

## Как работает

Приоритет от высокого к низкому:
1. **Синхронный код** — выполняется до конца.
2. **Очередь `nextTick`** — очищается полностью.
3. **Микрозадачи** (`.then`, `await`) — очищаются полностью.
4. **Фазы event loop**: таймеры, I/O, `setImmediate`.

Обе очереди, `nextTick` и микрозадачи, очищаются **до конца**, включая задачи, добавленные во время очистки. Поэтому рекурсивный `nextTick` **морит голодом** event loop: I/O и таймеры не получат управления никогда. Рекурсивный `setImmediate` безопасен: каждый вызов уходит на следующий круг, и между ними успевает выполниться I/O.

Названия запутанные: `nextTick` срабатывает «немедленно», а `setImmediate` — «на следующем тике». Так сложилось исторически.

## Пример

```js
setTimeout(() => console.log('timeout'), 0);
setImmediate(() => console.log('immediate'));
Promise.resolve().then(() => console.log('promise'));
process.nextTick(() => console.log('nextTick'));
console.log('sync');
```

| Файл | Вывод |
|---|---|
| `app.js` (CommonJS) | sync → nextTick → promise → timeout/immediate |
| `app.mjs` (ESM) | sync → **promise → nextTick** → immediate/timeout |

**Почему так:**
1. В CommonJS модуль выполняется обычной синхронной функцией. После неё Node очищает `nextTick`, затем промисы.
2. В ESM сам модуль выполняется как асинхронная операция внутри микрозадачи. Промисы, созданные в нём, выполняются в той же очистке микрозадач, а `nextTick` — уже после неё.
3. Порядок `timeout` и `immediate` в главном модуле не определён в обоих случаях.

## Где нужен nextTick

```js
function readConfig(path, cb) {
  if (typeof path !== 'string') {
    // keep the callback always async, even for an early error
    return process.nextTick(
      cb,
      new TypeError('path must be a string'),
    );
  }
  fs.readFile(path, cb);
}
```

API должен быть либо всегда синхронным, либо всегда асинхронным. Иначе код после вызова иногда выполнится до callback'а, а иногда после.

> [!interview] На собесе спросят
> - **«Что раньше: `nextTick` или `Promise.then`?»** В CommonJS — `nextTick`. В ESM — наоборот, потому что модуль сам выполняется в микрозадаче.
> - **«Чем опасен рекурсивный `nextTick`?»** Очередь никогда не опустеет, event loop не перейдёт к I/O, и сервер перестанет отвечать.
> - **«Что использовать по умолчанию?»** `setImmediate` или `queueMicrotask`. `nextTick` — только когда действительно нужно выполнить код до любых других событий.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - В каком порядке выполнятся sync, `nextTick`, `Promise.then`, `setTimeout(0)` и `setImmediate`?
> - Почему в ESM промис выполняется раньше `nextTick`?
> - Чем рекурсивный `nextTick` опаснее рекурсивного `setImmediate`?
> - Зачем откладывать callback через `nextTick`, если ошибка известна сразу?
>
> Ответы — в [[Node.js — карточки|карточках]] (колода `nodejs`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[02 Фазы event loop в Node.js\|Фазы event loop]] | [[00 Node.js\|Node.js]] | [[04 Thread pool libuv\|Thread pool libuv]] |

**Подробно в справочнике:**
- [[nodejs#process.nextTick() — Not Part of the Event Loop|process.nextTick() — Not Part of the Event Loop]]
- [[nodejs#process.nextTick() vs setImmediate()|process.nextTick() vs setImmediate()]]
- [[nodejs#Real-world use of process.nextTick()|Real-world use of process.nextTick()]]

**Связанные темы:**
- [[00 Асинхронный JavaScript|Асинхронный JavaScript]]
