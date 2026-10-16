---
status: 🔴 не начал
---
# Streams в Node.js

> [!core] Одной фразой
> Stream обрабатывает данные кусками (chunk), а не целиком. Файл на 10 ГБ можно отдать клиенту, держа в памяти около 64 КБ.

## Как работает

Четыре типа:

| Тип | Что делает | Пример |
|---|---|---|
| **Readable** | источник данных | `fs.createReadStream`, `req` в HTTP-сервере |
| **Writable** | приёмник данных | `fs.createWriteStream`, `res` |
| **Duplex** | читает и пишет независимо | TCP-сокет |
| **Transform** | Duplex, который меняет данные | `zlib.createGzip()` |

Все streams — это `EventEmitter`: события `data`, `end`, `finish`, `error`, `close`.

Как соединять:
- `a.pipe(b)` — старый способ. При ошибке в одном stream'е остальные **не закрываются**, ошибку нужно ловить на каждом. Так утекают файловые дескрипторы.
- `pipeline(a, b, c)` из `node:stream/promises` — правильный способ. Передаёт ошибку в одно место, закрывает **все** streams и сама учитывает backpressure.
- `for await (const chunk of readable)` — читать Readable как асинхронный итератор.

## Пример: ошибка в середине pipeline

```js
const { pipeline } = require('node:stream/promises');
const { Readable, Transform, Writable } = require('node:stream');

const upper = new Transform({
  transform(chunk, _enc, cb) {
    const s = chunk.toString();
    if (s === 'bad') return cb(new Error('bad chunk'));
    cb(null, s.toUpperCase());
  },
});
const out = new Writable({
  write(chunk, _enc, cb) {
    console.log('write', chunk.toString());
    cb();
  },
});

pipeline(Readable.from(['a', 'b', 'bad', 'c']), upper, out)
  .then(() => console.log('done'))
  .catch((err) =>
    console.log(
      'pipeline failed:',
      err.message,
      '| out destroyed:',
      out.destroyed,
    ),
  );
// write A
// write B
// pipeline failed: bad chunk | out destroyed: true
```

**Почему так:**
1. Куски проходят по цепочке по одному: `a` и `b` успели записаться.
2. На `bad` Transform передаёт ошибку в `cb`, и `pipeline` отклоняет промис.
3. `pipeline` уничтожает все streams цепочки, поэтому `out.destroyed === true` и чанк `c` не обрабатывается.
4. С `.pipe()` пришлось бы вешать `error` на каждый stream и закрывать их вручную.

> [!interview] На собесе спросят
> - **«Зачем streams, если есть `readFile`?»** `readFile` загружает файл в память целиком. Stream держит в памяти один кусок и начинает отдавать данные сразу.
> - **«Чем `pipeline` лучше `pipe`?»** Одна точка обработки ошибок и закрытие всех streams при ошибке. `pipe` при ошибке оставляет остальные streams открытыми.
> - **«Что такое Transform?»** Duplex, у которого выход вычисляется из входа: сжатие, шифрование, парсинг CSV.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Зачем нужны streams? Приведи пример, где без них не обойтись.
> - Назови четыре типа streams с примерами.
> - Чем `pipeline` лучше `.pipe()`?
>
> Ответы — в [[Node.js — карточки|карточках]] (колода `nodejs`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[07 Cluster child_process и PM2\|Cluster и PM2]] | [[00 Node.js\|Node.js]] | [[09 Backpressure в streams\|Backpressure]] |

**Подробно в справочнике:**
- [[nodejs#Streams in Node.js|Streams in Node.js]]
- [[nodejs#Piping — Composing Streams|Piping — Composing Streams]]
- [[nodejs#Transform Stream (Custom)|Transform Stream (Custom)]]
