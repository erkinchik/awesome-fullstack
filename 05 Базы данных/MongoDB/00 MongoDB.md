---
tags: [карта-бэкенда]
---
# MongoDB

> **Одной фразой:** MongoDB — документная база данных: она хранит записи как JSON-подобные документы, поэтому связанные данные лежат вместе, а схема может меняться. Масштабируется горизонтально, но платит за это ограниченными JOIN'ами и транзакциями.

Для чего используют: каталоги товаров с разными характеристиками, профили и настройки пользователей, контент и CMS, логи и события, данные IoT, быстрые прототипы с часто меняющейся схемой.

## Читай по порядку

1. [[01 Что такое MongoDB|Что такое MongoDB — документы, коллекции, BSON]]
2. [[02 MongoDB или SQL|MongoDB или SQL — что выбрать]]
3. [[03 Embed или reference в MongoDB|Embed или reference — главное решение моделирования]]
4. [[04 Паттерны схемы MongoDB|Паттерны и антипаттерны схемы]]
5. [[05 Индексы MongoDB|Индексы — ESR, covered query, TTL]]
6. [[06 Aggregation pipeline MongoDB|Aggregation pipeline — аналитика и преобразования]]
7. [[07 Транзакции в MongoDB|Транзакции — когда хватает одного документа]]
8. [[08 Replica set MongoDB|Replica set — репликация и failover]]
9. [[09 Write concern и read concern|Write concern и read concern — настройка консистентности]]
10. [[10 Шардинг MongoDB|Шардинг — горизонтальное масштабирование]]

## Прогресс

```dataview
TABLE WITHOUT ID status AS "Статус", length(rows) AS "Тем"
FROM "05 Базы данных/MongoDB"
WHERE status
GROUP BY status
```

```dataview
TABLE WITHOUT ID file.link AS "Тема", status AS "Статус"
FROM "05 Базы данных/MongoDB"
WHERE status
SORT file.name ASC
```

Статус меняешь в свойствах страницы (поле `status` вверху): `🔴 не начал` → `🟡 повторить` → `🟢 знаю`.

## Самое важное, если времени нет
Страницы **2, 3, 5, 8 и 10** — по ним спрашивают почти всегда.

## Проверка
В конце каждой страницы — вопросы, на которые нужно ответить вслух. Ответы спрятаны в [[MongoDB — карточки|карточках]]: `Cmd+P` → «Spaced Repetition: Review flashcards from all notes» → колода `mongodb`.

## Материалы
Проверенные ссылки из [awesome-backend](https://github.com/zhashkevych/awesome-backend):
- [SQL vs NoSQL or MySQL vs MongoDB](https://youtu.be/ZS_kXvOeQ5Y)
- [Introduction to NoSQL databases](https://youtu.be/xQnIN9bW0og)
- [Database Replication Explained](https://youtu.be/bI8Ry6GhMSE)
- [Database Sharding Crash Course](https://youtu.be/hdxdhCpgYo8)

## Связи на карте
**Опирается на:** [[00 PostgreSQL|PostgreSQL]]

---
**Подробно в справочнике:**
- [[mongodb|MongoDB — все детали]]

**Связанные темы:**
- [[sql|SQL]]
- [[01 Что такое Redis|Redis]]
- [[distributed-systems|Распределённые системы]]

**Назад:** [[00 Старт|Старт]]
