---
tags: [карта-бэкенда]
---
# Node.js

> **Одной фразой:** Node.js — это V8 плюс libuv: JavaScript выполняется в одном потоке, а ожидание сети и диска берут на себя ОС и пул потоков. Поэтому Node хорошо держит тысячи соединений и плохо переносит тяжёлые вычисления.

Для чего используют: REST и GraphQL API, WebSocket и real-time, BFF, микросервисы, стриминг файлов, CLI-утилиты, serverless.

## Читай по порядку

1. [[01 Как устроен Node.js|Как устроен Node.js — V8, libuv, один поток]]
2. [[02 Фазы event loop в Node.js|Фазы event loop]]
3. [[03 nextTick setImmediate и промисы|nextTick, setImmediate и промисы — порядок выполнения]]
4. [[04 Thread pool libuv|Thread pool libuv]]
5. [[05 Блокировка event loop|Блокировка event loop — CPU, sync API, ReDoS]]
6. [[06 Worker threads|Worker threads]]
7. [[07 Cluster child_process и PM2|Cluster, child_process и PM2]]
8. [[08 Streams в Node.js|Streams и pipeline]]
9. [[09 Backpressure в streams|Backpressure]]
10. [[10 Buffer в Node.js|Buffer]]
11. [[11 Обработка ошибок в Node.js|Обработка ошибок — sync, async, unhandledRejection]]
12. [[12 EventEmitter и событие error|EventEmitter и событие error]]
13. [[13 Graceful shutdown|Graceful shutdown]]
14. [[14 Утечки памяти в Node.js|Утечки памяти и профилирование]]
15. [[15 ESM и CommonJS|ESM и CommonJS]]

## Прогресс

```dataview
TABLE WITHOUT ID status AS "Статус", length(rows) AS "Тем"
FROM "03 Node.js/Node.js"
WHERE status
GROUP BY status
```

```dataview
TABLE WITHOUT ID file.link AS "Тема", status AS "Статус"
FROM "03 Node.js/Node.js"
WHERE status
SORT file.name ASC
```

Статус меняешь в свойствах страницы (поле `status` вверху): `🔴 не начал` → `🟡 повторить` → `🟢 знаю`.

## Самое важное, если времени нет
Страницы **2, 3, 5, 8 и 11** — по ним спрашивают почти всегда.

## Проверка
В конце каждой страницы — вопросы, на которые нужно ответить вслух. Ответы спрятаны в [[Node.js — карточки|карточках]]: `Cmd+P` → «Spaced Repetition: Review flashcards from all notes» → колода `nodejs`.

## Материалы
Проверенные ссылки из [awesome-backend](https://github.com/zhashkevych/awesome-backend):
- [Node.js Roadmap](https://roadmap.sh/nodejs)
- [Node.js Best Practices](https://github.com/goldbergyoni/nodebestpractices)

## Связи на карте
**Опирается на:** [[00 Асинхронный JavaScript|Асинхронный JavaScript]] · [[00 Операционные системы|Операционные системы]] · [[00 Как выполняется код|Как выполняется код]]

---
**Подробно в справочнике:**
- [[nodejs|Node.js — все детали]]

**Связанные темы:**
- [[00 Асинхронный JavaScript|Асинхронный JavaScript]]
- [[04 JIT в V8|JIT в V8]]
- [[05 Сборка мусора|Сборка мусора]]
- [[02 Процесс и поток|Процесс и поток]]
- [[05 Модели конкурентности|Модели конкурентности]]

**Назад:** [[00 Старт|Старт]]
