---
status: 🔴 не начал
---
# Память и утечки в JavaScript

> [!core] Одной фразой
> Сборщик мусора V8 удаляет объекты, до которых нельзя добраться от корней. Утечка в JavaScript — это объект, который больше не нужен, но на него случайно осталась ссылка.

## Как работает

**Достижимость.** Корни — глобальный объект, текущий стек вызовов, активные замыкания. Всё, до чего можно дойти по ссылкам от корней, живо. Остальное — мусор, даже если объекты ссылаются друг на друга по кругу.

**Поколения в V8.** Большинство объектов живёт недолго. Молодое поколение собирается часто и быстро (minor GC). Объекты, пережившие две сборки, переезжают в старое поколение. Его собирают редко (major GC, mark-sweep-compact), и там бывают заметные паузы. Подробнее — в [[05 Сборка мусора|Сборка мусора]].

**Частые утечки в Node.js:**
- кэш без лимита и TTL — `Map`, который только растёт;
- обработчики событий, которые добавили и не сняли, и забытые `setInterval`;
- замыкание долгоживущего колбэка держит большой объект;
- случайная глобальная переменная без `let`/`const` (в sloppy mode).

**Как искать:** следить за `process.memoryUsage().heapUsed`, снять два heap snapshot через `node --inspect` и сравнить, что выросло. Предупреждение `MaxListenersExceededWarning` (больше 10 обработчиков на событие) почти всегда означает утечку.

## Пример: обработчик, который не снимается

```js
const { EventEmitter } = require('node:events');
const bus = new EventEmitter();
class LeakyPoller {
  handle() {}
  start() {
    bus.on('tick', this.handle.bind(this));
  }
  stop() {
    bus.off('tick', this.handle.bind(this));
  } // a new function every call
}
class FixedPoller {
  constructor() {
    this.handle = this.handle.bind(this);
  } // bind once
  handle() {}
  start() {
    bus.on('tick', this.handle);
  }
  stop() {
    bus.off('tick', this.handle);
  }
}
const leaky = new LeakyPoller();
leaky.start();
leaky.stop();
console.log('leaky:', bus.listenerCount('tick'));
bus.removeAllListeners('tick');
const fixed = new FixedPoller();
fixed.start();
fixed.stop();
console.log('fixed:', bus.listenerCount('tick'));
```

```text
leaky: 1
fixed: 0
```

**Почему так:** `bind` каждый раз создаёт новую функцию. `off` ищет обработчик по ссылке и не находит его, поэтому первый обработчик остаётся навсегда, а вместе с ним и весь `LeakyPoller`. В исправленной версии одна и та же функция и подписывается, и снимается.

> [!interview] На собесе спросят
> - **«Циклические ссылки — это утечка?»** Нет. Mark-and-sweep собирает недостижимый цикл целиком. Проблема была у подсчёта ссылок.
> - **«Как ограничить кэш?»** LRU с максимальным размером и TTL, либо `WeakMap`, если ключ — объект, который живёт своей жизнью.
> - **«Сервис падает с heap out of memory, что делать?»** Сначала найти утечку по снимкам кучи. `--max-old-space-size` только отодвигает падение.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Как сборщик мусора решает, какой объект можно удалить?
> - Зачем V8 делит кучу на молодое и старое поколение?
> - Назови частые причины утечек памяти в Node.js.
> - Почему `off(event, fn.bind(this))` не снимает обработчик?
>
> Ответы — в [[Ядро JavaScript — карточки|карточках]] (колода `js/core`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[11 Деньги и float в JavaScript\|Деньги и float]] | [[00 Ядро JavaScript\|Ядро JavaScript]] | — |

**Подробно в справочнике:**
- [[javascript#23. Garbage Collection|Garbage Collection]]
- [[javascript#24. Memory Leaks|Memory Leaks]]
- [[javascript#11. WeakRef and FinalizationRegistry|WeakRef and FinalizationRegistry]]
