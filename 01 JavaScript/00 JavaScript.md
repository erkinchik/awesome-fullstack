# JavaScript

> [!core] Одной фразой
> Язык, на котором ты пишешь и фронт, и бэк: здесь его ядро (типы, замыкания, `this`, прототипы) и асинхронность (event loop, промисы, async/await).

## Темы по порядку

| # | Тема | О чём | Колода |
|---|---|---|---|
| 1 | [[00 Ядро JavaScript\|Ядро JavaScript]] | типы, приведение, scope и hoisting, замыкания, `this`, прототипы, копирование, Map/Set, модули, деньги и float, память | `js/core` |
| 2 | [[00 Асинхронный JavaScript\|Асинхронный JavaScript]] | event loop, микро- и макрозадачи, промисы и комбинаторы, async/await, задачи на порядок вывода, ограничение параллелизма | `js/async` |

## Самое важное, если времени нет
Из темы 1 — замыкания, `this`, приведение типов. Тема 2 целиком: задачи на порядок вывода дают почти на каждом собесе.

**Практика:** [[async-javascript|задачи на async и live-coding]] · [[strings-arrays|строки и массивы]].

## Прогресс

```dataview
TABLE WITHOUT ID status AS "Статус", length(rows) AS "Тем"
FROM "01 JavaScript"
WHERE status
GROUP BY status
```

---
**Связанные разделы:** [[00 TypeScript|TypeScript]] · [[00 Node.js|Node.js]]

**Назад:** [[00 Старт|Старт]]
