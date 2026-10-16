---
tags: [карта-бэкенда]
---
# Redis

> **Одной фразой:** Redis — это хранилище «ключ → значение» в оперативной памяти. Поэтому он очень быстрый, но память дорогая, а данные можно потерять при сбое.

Для чего используют: кэш перед базой, сессии, rate limiter, лидерборды, счётчики, распределённые локи, лёгкие очереди.

## Читай по порядку

1. [[01 Что такое Redis|Что такое Redis и почему он быстрый]]
2. [[02 Типы данных Redis|Типы данных — какой тип под какую задачу]]
3. [[03 TTL и eviction|TTL и eviction — что удаляется и когда]]
4. [[04 Persistence RDB и AOF|Persistence — как не потерять данные]]
5. [[05 Кэширование cache-aside|Кэширование — cache-aside]]
6. [[06 Cache stampede|Cache stampede — когда кэш роняет базу]]
7. [[07 Репликация Sentinel Cluster|Репликация, Sentinel и Cluster]]
8. [[08 MULTI Lua pipelining|MULTI, Lua и pipelining — атомарность]]
9. [[09 Распределённый lock|Распределённый lock]]
10. [[10 Pub-Sub и Streams|Pub/Sub и Streams]]

## Прогресс

```dataview
TABLE WITHOUT ID status AS "Статус", length(rows) AS "Тем"
FROM "05 Базы данных/Redis"
WHERE status
GROUP BY status
```

```dataview
TABLE WITHOUT ID file.link AS "Тема", status AS "Статус"
FROM "05 Базы данных/Redis"
WHERE status
SORT file.name ASC
```

Статус меняешь в свойствах страницы (поле `status` вверху): `🔴 не начал` → `🟡 повторить` → `🟢 знаю`.

## Самое важное, если времени нет
Страницы **1, 3, 5 и 7** — по ним спрашивают почти всегда.

## Проверка
В конце каждой страницы — вопросы, на которые нужно ответить вслух. Ответы спрятаны в [[Redis — карточки|карточках]]: `Cmd+P` → «Spaced Repetition: Review flashcards from all notes» → колода `redis`.

## Материалы
Проверенные ссылки из [awesome-backend](https://github.com/zhashkevych/awesome-backend):
- [Redis Crash Course](https://youtu.be/jgpVdJB2sKQ)
- [Redis in 100 Seconds](https://youtu.be/G1rOthIU-uo)

## Связи на карте
**Опирается на:** [[00 Конкурентность|Конкурентность]] · [[00 Сети|Сети]]

---
**Подробно в справочнике:**
- [[redis|Redis — все детали]]

**Связанные темы:**
- [[rabbitmq|RabbitMQ]]
- [[System Design Fundamentals#Caching|Кэш в System Design]]

**Назад:** [[00 Старт|Старт]]
