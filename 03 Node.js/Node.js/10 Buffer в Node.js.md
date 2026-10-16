---
status: 🔴 не начал
---
# Buffer в Node.js

> [!core] Одной фразой
> `Buffer` — это массив байтов фиксированного размера. Он нужен, потому что файлы и сеть работают с байтами, а строки в JS — это символы.

## Как работает

- `Buffer` — подкласс `Uint8Array`. Память под содержимое выделяется **вне кучи V8**, поэтому большие буферы видны в `process.memoryUsage().arrayBuffers`, а не в `heapUsed`.
- Streams по умолчанию отдают куски как `Buffer`.
- Длина строки и длина буфера — разные вещи: `'привет'.length` считает символы, а в UTF-8 кириллица занимает 2 байта на символ.

Создание:
- `Buffer.from('text', 'utf8')`, `Buffer.from([0x48, 0x69])` — из строки или байтов;
- `Buffer.alloc(n)` — `n` байт, заполненных нулями;
- `Buffer.allocUnsafe(n)` — быстрее, но память не очищена и может содержать старые данные, в том числе чужие пароли и токены. Использовать, только если сразу перезаписываешь все байты.

Преобразования: `buf.toString('utf8' | 'hex' | 'base64')`, `Buffer.concat([a, b])`, `Buffer.byteLength(str)`.

## Пример: байты и общая память

```js
const s = 'привет';
const buf = Buffer.from(s, 'utf8');
console.log(s.length, buf.length);  // 6 12
console.log(buf.toString('base64')); // 0L/RgNC40LLQtdGC

const full = Buffer.from('Hello World');
const part = full.subarray(0, 5);    // view, not a copy
part[0] = 0x4a;                      // 'J'
console.log(full.toString());        // Jello World
```

**Почему так:**
1. 6 символов кириллицы в UTF-8 — это 12 байт. Заголовок `Content-Length` считают через `Buffer.byteLength`, а не через `str.length`.
2. `subarray` (и устаревший `slice`) не копирует данные, а создаёт вид на ту же память.
3. Изменение `part` меняет и `full`. Нужна независимая копия — `Buffer.from(part)`.

**Ловушка с чанками:** многобайтовый символ может разрезаться между двумя кусками stream'а. `chunk.toString()` на каждом куске даст `�`. Решение — `readable.setEncoding('utf8')` или `StringDecoder`, которые склеивают байты на границе.

> [!interview] На собесе спросят
> - **«Зачем Buffer, если есть строки?»** Строки хранят текст, а файлы, сеть, картинки и криптография — это сырые байты. Buffer хранит их напрямую, без перекодирования.
> - **«`alloc` или `allocUnsafe`?»** `alloc` по умолчанию. `allocUnsafe` быстрее, но может отдать старые данные из памяти, поэтому только когда сразу заполняешь буфер целиком.
> - **«Почему `slice` буфера опасен?»** Он возвращает вид на ту же память: изменения видны в оригинале, а маленький кусок держит в памяти весь большой буфер.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Зачем нужен Buffer и где хранится его содержимое?
> - Почему `'привет'.length` не равен длине буфера?
> - Чем `Buffer.alloc` отличается от `Buffer.allocUnsafe`?
> - Что произойдёт с оригиналом, если изменить результат `subarray`?
>
> Ответы — в [[Node.js — карточки|карточках]] (колода `nodejs`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[09 Backpressure в streams\|Backpressure]] | [[00 Node.js\|Node.js]] | [[11 Обработка ошибок в Node.js\|Обработка ошибок]] |

**Подробно в справочнике:**
- [[nodejs#Buffers in Node.js|Buffers in Node.js]]
- [[nodejs#Buffer Operations|Buffer Operations]]
- [[nodejs#Buffers and Streams|Buffers and Streams]]
