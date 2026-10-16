---
status: 🔴 не начал
---
# Backpressure в streams

> [!core] Одной фразой
> Backpressure — это сигнал «помедленнее» от приёмника к источнику. Без него быстрый Readable заполняет память данными, которые медленный Writable ещё не успел записать.

## Как работает

У каждого stream есть внутренний буфер и порог `highWaterMark` (с Node 22 — 64 КБ по умолчанию, раньше было 16 КБ; в object mode — 16 объектов).

1. `writable.write(chunk)` кладёт кусок в буфер.
2. Если буфер **превысил** `highWaterMark`, `write()` возвращает `false`. Это просьба остановиться.
3. Источник должен перестать писать и ждать событие `'drain'`.
4. Когда буфер опустел, Writable испускает `'drain'`, и запись продолжается.

`write()` не отбрасывает данные, даже когда вернул `false`. Если продолжать писать, буфер растёт без ограничений, и процесс падает с нехваткой памяти.

`pipeline()` и `.pipe()` делают всё это сами. Вручную backpressure обрабатывают, только когда пишут в stream в своём цикле.

## Пример

```js
const { Writable } = require('node:stream');

const slow = new Writable({
  highWaterMark: 5, // bytes
  write(_chunk, _enc, cb) {
    setTimeout(cb, 10);
  },
});
console.log(slow.write('abc')); // true
console.log(slow.write('def')); // false
console.log(slow.writableLength); // 6
slow.once('drain', () =>
  console.log('drain, buffered:', slow.writableLength),
);
// drain, buffered: 0
```

**Почему так:**
1. После `'abc'` в буфере 3 байта, это меньше 5 — `true`.
2. После `'def'` уже 6 байт, порог превышен — `false`. Данные всё равно приняты.
3. Writable медленно записывает оба куска и, когда буфер опустел, испускает `'drain'`.

## Правильный цикл записи

```js
const { once } = require('node:events');

for (const row of rows) {
  // wait instead of piling up
  if (!out.write(serialize(row))) await once(out, 'drain');
}
out.end();
```

> [!interview] На собесе спросят
> - **«Что вернёт `write()`, когда буфер полон, и что делать?»** `false`. Перестать писать и дождаться `'drain'`.
> - **«Что будет, если игнорировать `false`?»** Данные копятся в памяти Writable. При медленном клиенте или диске процесс съест всю память.
> - **«Кто обрабатывает backpressure в `pipeline`?»** Сам `pipeline`: он ставит Readable на паузу, когда Writable вернул `false`, и возобновляет на `'drain'`.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что такое backpressure и зачем он нужен?
> - Что значит `false` из `write()` и что делать дальше?
> - Что будет, если игнорировать `false` из `write()`?
>
> Ответы — в [[Node.js — карточки|карточках]] (колода `nodejs`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[08 Streams в Node.js\|Streams]] | [[00 Node.js\|Node.js]] | [[10 Buffer в Node.js\|Buffer]] |

**Подробно в справочнике:**
- [[nodejs#Backpressure|Backpressure]]
- [[nodejs#Readable Stream|Readable Stream]]
- [[nodejs#Writable Stream|Writable Stream]]
