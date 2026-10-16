---
status: 🔴 не начал
---
# Фазы event loop в Node.js

> [!core] Одной фразой
> Event loop в Node — это цикл из шести фаз. В каждой фазе своя очередь callback'ов, и порядок фаз объясняет, что выполнится раньше.

## Как работает

Фазы одного круга (tick):
1. **timers** — callback'и `setTimeout` и `setInterval`, у которых истекла задержка.
2. **pending callbacks** — отложенные системные ошибки, например `ECONNREFUSED`.
3. **idle, prepare** — внутренние нужды libuv.
4. **poll** — забирает готовые события I/O и выполняет их callback'и. Если делать нечего, цикл ждёт здесь новых событий.
5. **check** — callback'и `setImmediate`.
6. **close callbacks** — `socket.on('close')` и подобные.

После **каждого** callback'а Node полностью очищает две очереди: сначала `process.nextTick`, потом микрозадачи (промисы). Они не фаза, а «вставка» между callback'ами.

Задержка в `setTimeout(fn, 0)` — минимальная, а не точная: таймер выполнится не раньше, чем цикл дойдёт до фазы timers.

## Пример: внутри I/O-callback'а

```js
const fs = require('node:fs');

fs.readFile(__filename, () => {
  setTimeout(() => console.log('timeout'), 0);
  setImmediate(() => console.log('immediate'));
  process.nextTick(() => console.log('nextTick'));
});
// nextTick
// immediate
// timeout
```

**Почему так:**
1. Callback `readFile` выполняется в фазе **poll**.
2. Сразу после него очищается очередь `nextTick` — печатается `nextTick`.
3. Следующая фаза — **check**, поэтому `immediate` идёт раньше.
4. `timeout` ждёт фазу **timers** уже на следующем круге.

Внутри I/O-callback'а такой порядок гарантирован. В главном модуле порядок `setTimeout(0)` и `setImmediate` **не определён**: всё зависит от того, успела ли пройти 1 мс до входа в цикл.

> [!interview] На собесе спросят
> - **«Назови фазы event loop»** timers → pending callbacks → idle/prepare → poll → check → close callbacks. Ключевые для собеса — timers, poll и check.
> - **«Что раньше: `setTimeout(0)` или `setImmediate`?»** В главном модуле — не определено. Внутри I/O-callback'а — всегда `setImmediate`, потому что после poll идёт check.
> - **«Чем event loop Node отличается от браузерного?»** В браузере одна очередь задач плюс микрозадачи и рендеринг. В Node — фазы libuv и отдельная очередь `nextTick`. Общая модель — в [[00 Асинхронный JavaScript|Асинхронный JavaScript]].

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Назови фазы event loop в Node.js по порядку.
> - Что происходит в фазе poll?
> - Когда выполняются `nextTick` и промисы относительно фаз?
> - Что раньше: `setTimeout(0)` или `setImmediate`?
>
> Ответы — в [[Node.js — карточки|карточках]] (колода `nodejs`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[01 Как устроен Node.js\|Как устроен Node.js]] | [[00 Node.js\|Node.js]] | [[03 nextTick setImmediate и промисы\|nextTick и промисы]] |

**Подробно в справочнике:**
- [[nodejs#The 6 Phases|The 6 Phases]]
- [[nodejs#Phase Deep-Dives|Phase Deep-Dives]]
- [[nodejs#setImmediate() vs setTimeout(0)|setImmediate() vs setTimeout(0)]]
