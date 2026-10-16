---
status: 🔴 не начал
---
# Таймеры, process.nextTick и setImmediate

> [!core] Одной фразой
> Задержка в `setTimeout` — это минимум, а не точное время. В Node.js есть ещё две очереди: `process.nextTick` выполняется раньше промисов, а `setImmediate` — в отдельной фазе цикла сразу после I/O.

## Как работает

**Таймеры:**
- `setTimeout(fn, ms)` ставит `fn` в очередь не раньше, чем через `ms`. Если поток занят, колбэк подождёт.
- В браузере вложенные таймеры после пятого уровня получают задержку минимум 4 мс.
- `setInterval` не ждёт окончания колбэка, и долгие колбэки могут идти впритык. Рекурсивный `setTimeout` гарантирует паузу **между** запусками.
- Таймер держит в памяти свой колбэк и всё, что тот замкнул. Забытый `setInterval` — частая утечка.

**Фазы event loop в Node.js (libuv):** timers → pending callbacks → poll (ожидание I/O) → check (`setImmediate`) → close callbacks. После каждого колбэка Node.js выполняет:
1. всю очередь `process.nextTick`;
2. затем все микрозадачи промисов.

| API | Когда выполнится |
|---|---|
| `process.nextTick(fn)` | сразу после текущей операции, раньше промисов |
| `queueMicrotask(fn)`, `.then` | после очереди `nextTick` |
| `setImmediate(fn)` | в фазе check текущего оборота цикла |
| `setTimeout(fn, 0)` | в фазе timers, не раньше чем через 1 мс |

## Пример

```js
const fs = require('node:fs');

fs.readFile(__filename, () => {
  setTimeout(() => console.log('timeout'), 0);
  setImmediate(() => console.log('immediate'));
  Promise.resolve().then(() => console.log('promise'));
  process.nextTick(() => console.log('nextTick'));
  console.log('sync');
});
```

```text
sync
nextTick
promise
immediate
timeout
```

**Почему так:**
1. `sync` — синхронный код колбэка.
2. После колбэка Node.js выполняет `nextTick`, потом промисы.
3. Колбэк `readFile` работал в фазе poll. Следующая фаза — check, поэтому `immediate` идёт раньше таймера, до которого очередь дойдёт только на следующем обороте.

> [!interview] На собесе спросят
> - **«`setTimeout(0)` или `setImmediate` — что раньше?»** Внутри I/O-колбэка всегда `setImmediate`. В основном скрипте порядок не гарантирован: зависит от того, успела ли пройти 1 мс до входа в цикл.
> - **«Чем опасен `process.nextTick`?»** Рекурсивный `nextTick` не даёт циклу перейти к I/O, и сервер перестаёт отвечать. Для обычной отсрочки лучше `setImmediate` или `queueMicrotask`.
> - **«Зачем `timer.unref()`?»** Чтобы таймер не держал процесс Node.js живым, если других дел нет.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Почему задержка `setTimeout` — это минимум, а не точное время?
> - Чем `process.nextTick` отличается от `setImmediate`?
> - В каком порядке выполнятся `setTimeout(0)` и `setImmediate`?
> - Чем рекурсивный `setTimeout` лучше `setInterval`?
>
> Ответы — в [[Асинхронный JavaScript — карточки|карточках]] (колода `js/async`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[07 Ограничение параллелизма и single-flight\|Ограничение параллелизма]] | [[00 Асинхронный JavaScript\|Асинхронный JavaScript]] | [[09 Генераторы и итераторы\|Генераторы]] |

**Подробно в справочнике:**
- [[nodejs#Event Loop in Node.js — setImmediate and nextTick|Event Loop in Node.js — setImmediate and nextTick]]
- [[nodejs#setImmediate() vs setTimeout(0)|setImmediate() vs setTimeout(0)]]
- [[nodejs#process.nextTick() vs setImmediate()|process.nextTick() vs setImmediate()]]
