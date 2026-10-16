---
tags: [карта-бэкенда]
---
# Асинхронный JavaScript

> **Одной фразой:** JavaScript выполняет код в одном потоке, а асинхронность обеспечивает event loop: ожидание берёт на себя окружение, а готовые колбэки выполняются по очереди — сначала микрозадачи, потом макрозадачи.

Для чего нужно: понимать порядок выполнения кода, правильно обрабатывать ошибки в промисах, запускать запросы параллельно, но с лимитом, и не блокировать сервер или страницу.

## Читай по порядку

1. [[01 Event loop в JavaScript|Event loop — как однопоточный JS делает асинхронность]]
2. [[02 Микрозадачи и макрозадачи|Микрозадачи и макрозадачи]]
3. [[03 Promise и цепочки then|Promise и цепочки then]]
4. [[04 Комбинаторы Promise|Комбинаторы — all, allSettled, race, any]]
5. [[05 async await и обработка ошибок|async/await и обработка ошибок]]
6. [[06 Задачи на порядок вывода|Задачи на порядок вывода]]
7. [[07 Ограничение параллелизма и single-flight|Ограничение параллелизма и single-flight]]
8. [[08 Таймеры nextTick и setImmediate|Таймеры, nextTick и setImmediate]]
9. [[09 Генераторы и итераторы|Генераторы и итераторы]]

## Прогресс

```dataview
TABLE WITHOUT ID status AS "Статус", length(rows) AS "Тем"
FROM "01 JavaScript/Асинхронный JavaScript"
WHERE status
GROUP BY status
```

```dataview
TABLE WITHOUT ID file.link AS "Тема", status AS "Статус"
FROM "01 JavaScript/Асинхронный JavaScript"
WHERE status
SORT file.name ASC
```

Статус меняешь в свойствах страницы (поле `status` вверху): `🔴 не начал` → `🟡 повторить` → `🟢 знаю`.

## Самое важное, если времени нет
Страницы **1, 2, 4 и 6** — по ним спрашивают почти всегда. На live-coding для бэкенда — ещё **7**.

## Проверка
В конце каждой страницы — вопросы, на которые нужно ответить вслух. Ответы спрятаны в [[Асинхронный JavaScript — карточки|карточках]]: `Cmd+P` → «Spaced Repetition: Review flashcards from all notes» → колода `js/async`.

Для практики — банк задач [[async-javascript|Async JavaScript Challenges]]: порядок вывода, задачи Lydia Hallie, concurrency limiter, single-flight, retry.

## Материалы
В [awesome-backend](https://github.com/zhashkevych/awesome-backend) нет отдельного раздела по JavaScript, оттуда — только роадмап Node.js. Остальное — материалы, на которые ссылается справочник:
- [Node.js Roadmap](https://roadmap.sh/nodejs) — из awesome-backend
- [javascript.info — Event loop: microtasks and macrotasks](https://javascript.info/event-loop)
- [JavaScript Visualized: Event Loop (Lydia Hallie)](https://dev.to/lydiahallie/javascript-visualized-event-loop-3dif)
- [javascript.info — Promises, async/await](https://javascript.info/async)

## Связи на карте
**Опирается на:** [[00 Ядро JavaScript|Ядро JavaScript]]

---
**Подробно в справочнике:**
- [[interview-javascript|JavaScript — фронтенд-вопросы]] (разделы 31–36)
- [[nodejs|Node.js & Async JavaScript]]
- [[Event Loop in JS|Event Loop in JS]] и [[Rendering and Event Loop|Rendering and Event Loop]]

**Связанные темы:**
- [[00 Ядро JavaScript|Ядро JavaScript]]
- [[06 Cache stampede|Cache stampede]]

**Назад:** [[00 JavaScript|JavaScript]]
