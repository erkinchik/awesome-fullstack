---
tags: [карта-бэкенда]
---
# Паттерны System Design

> **Одной фразой:** Паттерны — это типовые проблемы, которые всплывают почти в каждой задаче на System Design: гонка за последний билет, миллион чтений, большие файлы, real-time. Узнал проблему — сразу знаешь набор решений и как между ними выбрать.

Для чего используют: глубокие вопросы во второй половине System Design интервью («а что, если два пользователя купят одно место?»), проектирование реальных сервисов под рост нагрузки.

## Читай по порядку

1. [[01 Contention — борьба за ресурс|Contention — борьба за ресурс]]
2. [[02 Масштабирование чтения|Масштабирование чтения — индексы, реплики, кэш, CDN]]
3. [[03 Масштабирование записи|Масштабирование записи — шардинг, очереди, batching]]
4. [[04 Долгие задачи в фоне|Долгие задачи в фоне]]
5. [[05 Большие файлы и presigned URL|Большие файлы и presigned URL]]
6. [[06 Многошаговые процессы и workflow|Многошаговые процессы и workflow]]
7. [[07 Real-time обновления в System Design|Real-time обновления]]
8. [[08 Поиск рядом geohash и quadtree|Поиск рядом — geohash и quadtree]]
9. [[09 Облачные паттерны надёжности|Облачные паттерны надёжности]]

## Прогресс

```dataview
TABLE WITHOUT ID status AS "Статус", length(rows) AS "Тем"
FROM "08 System Design/Паттерны System Design"
WHERE status
GROUP BY status
```

```dataview
TABLE WITHOUT ID file.link AS "Тема", status AS "Статус"
FROM "08 System Design/Паттерны System Design"
WHERE status
SORT file.name ASC
```

Статус меняешь в свойствах страницы (поле `status` вверху): `🔴 не начал` → `🟡 повторить` → `🟢 знаю`.

## Самое важное, если времени нет
Страницы **1, 2, 3 и 4** — contention, масштабирование чтения и записи, фоновые задачи. Они нужны почти в каждой задаче.

## Проверка
В конце каждой страницы — вопросы, на которые нужно ответить вслух. Ответы спрятаны в [[Паттерны System Design — карточки|карточках]]: `Cmd+P` → «Spaced Repetition: Review flashcards from all notes» → колода `sd/patterns`.

## Материалы
- [Hello Interview — Common Patterns](https://www.hellointerview.com/learn/system-design/in-a-hurry/patterns)
- [Azure — Cloud Design Patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/)

Проверенные ссылки из [awesome-backend](https://github.com/zhashkevych/awesome-backend):
- [System Design Primer](https://github.com/donnemartin/system-design-primer)
- [Awesome Scalability](https://github.com/binhnguyennus/awesome-scalability)

## Связи на карте
**Опирается на:** [[00 Основы System Design|Основы System Design]] · [[00 Надёжность и консистентность|Надёжность и консистентность]]

---
**Связанные темы:**
- [[00 Основы System Design|Основы System Design]]
- [[00 Надёжность и консистентность|Надёжность и консистентность]]
- [[01 Почему распределённые системы сложны|Распределённые системы]]

**Назад:** [[00 System Design|System Design]]
