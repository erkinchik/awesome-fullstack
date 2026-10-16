---
status: 🔴 не начал
---
# Модули: ESM и CommonJS

> [!core] Одной фразой
> CommonJS (`require` / `module.exports`) — исторический формат Node.js: загрузка синхронная, во время выполнения. ES Modules (`import` / `export`) — стандарт языка: импорты статические, их видно до запуска кода, а значения связаны «вживую».

## Как работает

**CommonJS:**
- `require()` синхронно выполняет файл и кэширует результат. Повторный `require` отдаёт тот же объект без повторного выполнения;
- импорт — это копия того, что лежало в `module.exports` на момент экспорта;
- `require` можно вызвать где угодно, хоть в `if`, поэтому сборщик не знает зависимости заранее.

**ES Modules:**
- `import` и `export` пишут только на верхнем уровне, граф зависимостей известен до выполнения. Поэтому работает **tree-shaking**: бандлер выкидывает неиспользуемые экспорты;
- импорт — это **live binding**: ссылка на переменную в модуле-экспортёре, а не копия значения;
- код модуля всегда в strict mode, работает top-level `await`;
- динамический `import()` возвращает Promise и работает в обоих форматах.

**Как Node.js выбирает формат:** `.mjs` — всегда ESM, `.cjs` — всегда CommonJS, `.js` — по полю `"type"` в ближайшем `package.json` (`"module"` или `"commonjs"`, по умолчанию CommonJS).

**Совместимость:** ESM может импортировать CommonJS (`module.exports` придёт как default). Обратно долго работал только `await import()`. Начиная с Node.js 22.12 и 20.19 `require()` умеет загружать ESM-модуль, если в нём нет top-level `await`.

## Пример: копия против live binding

```js
// counter.cjs
let count = 0;
module.exports = {
  count,
  inc: () => {
    count++;
  },
};
// main.cjs
const counter = require('./counter.cjs');
counter.inc();
console.log('cjs:', counter.count);

// counter.mjs
export let count = 0;
export function inc() {
  count++;
}
// main.mjs
import { count, inc } from './counter.mjs';
inc();
console.log('esm:', count);
```

```text
cjs: 0
esm: 1
```

**Почему так:**
1. В CommonJS в `module.exports` положили текущее значение `count`, то есть `0`. Дальше `inc` меняет локальную переменную, а свойство объекта остаётся старым.
2. В ESM `count` в `main.mjs` — это ссылка на переменную в `counter.mjs`. После `inc()` мы видим новое значение. Присвоить её из `main.mjs` нельзя: импорт доступен только для чтения.

> [!interview] На собесе спросят
> - **«Что будет при циклической зависимости в CommonJS?»** Второй модуль получит недогруженный `module.exports` первого — часть полей будет `undefined`. Лечится выносом общей части в третий модуль.
> - **«Named или default export?»** Named лучше для tree-shaking и автодополнения. `export default { a, b }` мешает бандлеру выкинуть неиспользуемое.
> - **«Почему в ESM нет `__dirname`?»** Это переменные обёртки CommonJS. В ESM есть `import.meta.url`, а в новых Node.js — `import.meta.dirname`.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем CommonJS отличается от ES Modules?
> - Что такое live binding в ESM?
> - Как Node.js понимает, что файл — ESM?
> - Почему ESM лучше подходит для tree-shaking?
>
> Ответы — в [[Ядро JavaScript — карточки|карточках]] (колода `js/core`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[09 Методы массивов в JavaScript\|Методы массивов]] | [[00 Ядро JavaScript\|Ядро JavaScript]] | [[11 Деньги и float в JavaScript\|Деньги и float]] |

**Подробно в справочнике:**
- [[javascript#27. Modules|Modules]]
- [[nodejs#ESM vs CommonJS Modules|ESM vs CommonJS Modules]]
