---
tags: [карта-бэкенда]
---
# System Design

> **Одной фразой:** System Design — это сборка известных блоков (балансировщик, кэш, реплики, очереди) под конкретную нагрузку. Правильного ответа нет, проверяют, как ты рассуждаешь и выбираешь между вариантами.

Для чего используют: секция System Design на собеседовании, проектирование нового сервиса, поиск узкого места при росте нагрузки.

## Читай по порядку

1. [[01 Фреймворк System Design интервью|Фреймворк — как вести интервью по шагам]]
2. [[02 Оценка нагрузки back-of-the-envelope|Оценка нагрузки на салфетке]]
3. [[11 Числа которые нужно знать|Числа, которые нужно знать]]
4. [[03 Вертикальное и горизонтальное масштабирование|Вертикальное и горизонтальное масштабирование]]
5. [[04 Балансировка нагрузки|Балансировка нагрузки]]
6. [[05 Слои кэширования|Слои кэширования]]
7. [[06 Масштабирование базы данных|Масштабирование базы — реплики и шардинг]]
8. [[12 Моделирование данных в System Design|Моделирование данных]]
9. [[07 CDN|CDN]]
10. [[08 Очереди в System Design|Очереди — фоновая работа и пики]]
11. [[09 Rate limiting|Rate limiting]]
12. [[13 Доступность и отказоустойчивость|Доступность и отказоустойчивость]]
13. [[10 Проектирование URL shortener|Пример: URL shortener]]

Номера в именах файлов не совпадают с порядком чтения: новые страницы добавлены в конец, чтобы не ломать ссылки.

## Прогресс

```dataview
TABLE WITHOUT ID status AS "Статус", length(rows) AS "Тем"
FROM "08 System Design/Основы System Design"
WHERE status
GROUP BY status
```

```dataview
TABLE WITHOUT ID file.link AS "Тема", status AS "Статус"
FROM "08 System Design/Основы System Design"
WHERE status
SORT file.name ASC
```

Статус меняешь в свойствах страницы (поле `status` вверху): `🔴 не начал` → `🟡 повторить` → `🟢 знаю`.

## Самое важное, если времени нет
[[01 Фреймворк System Design интервью|Фреймворк]], [[11 Числа которые нужно знать|Числа]], [[06 Масштабирование базы данных|Масштабирование базы]], [[13 Доступность и отказоустойчивость|Доступность]] и разобранный пример [[10 Проектирование URL shortener|URL shortener]]. Фреймворк задаёт порядок ответа, а остальные страницы дают аргументы для каждого шага.

## Проверка
В конце каждой страницы — вопросы, на которые нужно ответить вслух. Ответы спрятаны в [[System Design — карточки|карточках]]: `Cmd+P` → «Spaced Repetition: Review flashcards from all notes» → колода `system-design`.

## Материалы
Проверенные ссылки из [awesome-backend](https://github.com/zhashkevych/awesome-backend):
- [System Design Primer](https://github.com/donnemartin/system-design-primer)
- [System Design Cheatsheet](https://github.com/karanpratapsingh/system-design)
- [ByteByteGo YouTube](https://www.youtube.com/@ByteByteGo)
- [Собираем масштабируемую архитектуру веб-приложения](https://www.youtube.com/watch?v=kclYmb47LTg)

## Связи на карте
**Опирается на:** [[00 Распределённые системы|Распределённые системы]] · [[00 PostgreSQL|PostgreSQL]] · [[00 Redis|Redis]]

---
**Подробно в справочнике:**
- [[System Design Fundamentals|System Design Fundamentals — все детали]]
- [[sql-and-system-design#Frontend System Design|Frontend System Design]]

**Связанные темы:**
- [[00 Redis|Redis]]
- [[distributed-systems|Distributed Systems]]
- [[architecture#CAP Theorem|CAP Theorem]]

**Назад:** [[00 System Design|System Design]]
