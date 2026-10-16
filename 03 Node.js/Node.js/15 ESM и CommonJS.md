---
status: 🔴 не начал
---
# ESM и CommonJS

> [!core] Одной фразой
> CommonJS (`require`) загружает модули синхронно во время выполнения. ESM (`import`) — стандарт JavaScript: импорты разбираются заранее, экспорты — живые ссылки.

## Как работает

**CommonJS:**
- `require()` синхронно читает и выполняет файл, результат кэшируется;
- экспорт — обычный объект `module.exports`, импортирующий получает значения на момент экспорта;
- есть `__dirname`, `__filename`, можно вызывать `require` где угодно, хоть внутри `if`.

**ESM:**
- `import` / `export` разбираются **до** выполнения кода, поэтому возможен tree-shaking;
- экспорты — **live bindings**: импортирующий видит текущее значение переменной;
- есть top-level `await`, нет `__dirname` (вместо него `import.meta.dirname` или `import.meta.url`);
- относительные импорты пишут с расширением: `./user.js`.

Как Node решает, что файл — ESM: расширение `.mjs`, или `.js` при `"type": "module"` в ближайшем `package.json`. `.cjs` — всегда CommonJS.

Совместимость:
- ESM импортирует CommonJS через `import pkg from 'cjs-pkg'` — именованные импорты работают не всегда;
- CommonJS загружает ESM через `await import()`. С Node 22.12 работает и `require(esm)`, если в модуле нет top-level `await`.

## Пример: live binding против копии

```js
// counter.mjs
export let count = 0;
export function inc() {
  count++;
}

// counter.cjs
let count = 0;
module.exports = {
  count,
  inc() {
    count++;
  },
};

// main.mjs
import { count, inc } from './counter.mjs';
const cjs = require('./counter.cjs'); // via createRequire(import.meta.url)
inc();
cjs.inc();
console.log('esm:', count); // esm: 1
console.log('cjs:', cjs.count); // cjs: 0
```

**Почему так:**
1. В ESM `count` — ссылка на саму переменную модуля, поэтому после `inc()` видно `1`.
2. В CommonJS в `module.exports` записалось **значение** `0` в момент экспорта. `inc()` меняет локальную переменную, а свойство объекта остаётся `0`.

> [!interview] На собесе спросят
> - **«Главные отличия ESM и CommonJS?»** Статический анализ против выполнения в рантайме, live bindings против копии значений, top-level `await`, tree-shaking.
> - **«Почему в ESM нет `__dirname`?»** ESM работает с URL, а не путями. Путь получают из `import.meta.url` (или `import.meta.dirname` в новых версиях).
> - **«Можно ли `require` ESM-пакет?»** Раньше нет, только `import()`. В Node 22.12+ можно, если в модуле нет top-level `await`.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем ESM отличается от CommonJS? Назови три отличия.
> - Что такое live bindings?
> - Как Node определяет, что файл — ESM?
> - Как загрузить ESM-модуль из CommonJS?
>
> Ответы — в [[Node.js — карточки|карточках]] (колода `nodejs`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[14 Утечки памяти в Node.js\|Утечки памяти]] | [[00 Node.js\|Node.js]] | — |

**Подробно в справочнике:**
- [[nodejs#ESM vs CommonJS Modules|ESM vs CommonJS Modules]]
- [[nodejs#Key Differences Table|Key Differences Table]]
- [[nodejs#Interoperability|Interoperability]]
