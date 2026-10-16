---
status: 🔴 не начал
---
# EventEmitter и событие error

> [!core] Одной фразой
> `EventEmitter` — реализация паттерна «издатель — подписчик», на ней построены streams, HTTP-сервер и сокеты. Событие `'error'` особенное: если на него никто не подписан, `emit` выбрасывает исключение и роняет процесс.

## Как работает

- `on(event, fn)` — подписаться, `once` — подписаться на один раз, `off` — отписаться, `emit(event, ...args)` — вызвать подписчиков.
- `emit` **синхронный**: все подписчики выполняются по порядку прямо внутри вызова. Асинхронности здесь нет.
- `'error'` без подписчика → `emit` выбрасывает ошибку. Поэтому на каждый stream, сокет и клиент базы нужен обработчик `'error'`.
- Больше 10 подписчиков на одно событие → предупреждение `MaxListenersExceededWarning`. Обычно это утечка: подписку добавляют на каждый запрос и не снимают.
- `events.once(emitter, 'ready')` возвращает промис — удобно в `async`-коде.

## Пример

```js
const { EventEmitter } = require('node:events');
const e = new EventEmitter();

try {
  e.emit('error', new Error('no listener'));
} catch (err) {
  console.log('thrown:', err.message);
}
e.on('error', (err) => console.log('handled:', err.message));
e.emit('error', new Error('with listener'));

const leaky = new EventEmitter();
for (let i = 0; i < 11; i++) leaky.on('data', () => {});
// thrown: no listener
// handled: with listener
// (node) MaxListenersExceededWarning: Possible EventEmitter memory leak detected.
//   11 data listeners added to [EventEmitter]. MaxListeners is 10.
```

**Почему так:**
1. Без подписчика `emit('error')` выбрасывает переданную ошибку. В реальном коде её никто не ловит, и процесс падает.
2. С подписчиком ошибка просто передаётся ему.
3. На 11-м подписчике Node предупреждает о возможной утечке. Лечат отпиской (`off`, `once`), а не `setMaxListeners(0)`.

**Ловушка в конструкторе:** если вызвать `emit('ready')` прямо в конструкторе, подписчик ещё не успел подписаться и событие потеряется. Поэтому такие события откладывают через `process.nextTick`.

> [!interview] На собесе спросят
> - **«Что будет, если stream выдаст `'error'`, а обработчика нет?»** Исключение, процесс падает. Это частая причина падений из-за обрыва соединения клиентом.
> - **«`emit` синхронный или асинхронный?»** Синхронный: подписчики выполняются сразу, по порядку подписки. Долгий подписчик блокирует того, кто вызвал `emit`.
> - **«Что значит `MaxListenersExceededWarning`?»** Скорее всего, подписки добавляются в цикле или на каждый запрос и не удаляются. Это утечка памяти.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что произойдёт при `emit('error')` без подписчика?
> - `emit` синхронный или асинхронный?
> - О чём говорит `MaxListenersExceededWarning` и как это исправить?
> - Почему событие из конструктора откладывают через `nextTick`?
>
> Ответы — в [[Node.js — карточки|карточках]] (колода `nodejs`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[11 Обработка ошибок в Node.js\|Обработка ошибок]] | [[00 Node.js\|Node.js]] | [[13 Graceful shutdown\|Graceful shutdown]] |

**Подробно в справочнике:**
- [[nodejs#Event Emitter + Error Handling|Event Emitter + Error Handling]]
- [[nodejs#Error Event — Special Behavior|Error Event — Special Behavior]]
- [[nodejs#Memory Leak Warning|Memory Leak Warning]]
- [[nodejs#process.nextTick with EventEmitter|process.nextTick with EventEmitter]]
