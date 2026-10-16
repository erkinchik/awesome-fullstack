---
tags: [карта-бэкенда]
---
# Ядро JavaScript

> **Одной фразой:** ядро JavaScript — это типы и их приведение, области видимости, замыкания, `this` и прототипы. На этих механизмах держится любой код на JS и TS, и именно по ним проверяют базу на собеседовании.

Для чего нужно: читать чужой код без сюрпризов, решать задачи «что выведет консоль», не терять `this`, не мутировать общее состояние и не допускать утечек памяти в Node.js.

## Читай по порядку

1. [[01 Типы данных в JavaScript|Типы данных и typeof]]
2. [[02 Приведение типов и сравнение в JavaScript|Приведение типов, == и ===]]
3. [[03 Область видимости hoisting и TDZ|Область видимости, hoisting и TDZ]]
4. [[04 Замыкания в JavaScript|Замыкания]]
5. [[05 this call apply bind|this, call, apply и bind]]
6. [[06 Прототипы и классы в JavaScript|Прототипы и классы]]
7. [[07 Копирование объектов shallow и deep|Копирование объектов — shallow и deep]]
8. [[08 Map Set и WeakMap|Map, Set и WeakMap]]
9. [[09 Методы массивов в JavaScript|Методы массивов]]
10. [[10 Модули ESM и CommonJS|Модули — ESM и CommonJS]]
11. [[11 Деньги и float в JavaScript|Деньги и float]]
12. [[12 Память и утечки в JavaScript|Память и утечки]]

## Прогресс

```dataview
TABLE WITHOUT ID status AS "Статус", length(rows) AS "Тем"
FROM "01 JavaScript/Ядро JavaScript"
WHERE status
GROUP BY status
```

```dataview
TABLE WITHOUT ID file.link AS "Тема", status AS "Статус"
FROM "01 JavaScript/Ядро JavaScript"
WHERE status
SORT file.name ASC
```

Статус меняешь в свойствах страницы (поле `status` вверху): `🔴 не начал` → `🟡 повторить` → `🟢 знаю`.

## Самое важное, если времени нет
Страницы **3, 4, 5 и 7** — по ним спрашивают почти всегда. Для бэкенда добавь **11** (деньги).

## Проверка
В конце каждой страницы — вопросы, на которые нужно ответить вслух. Ответы спрятаны в [[Ядро JavaScript — карточки|карточках]]: `Cmd+P` → «Spaced Repetition: Review flashcards from all notes» → колода `js/core`.

## Материалы
В [awesome-backend](https://github.com/zhashkevych/awesome-backend) нет отдельного раздела по JavaScript, оттуда — только роадмап Node.js. Остальное — учебник javascript.info, на который ссылается справочник:
- [Node.js Roadmap](https://roadmap.sh/nodejs) — из awesome-backend
- [javascript.info — Variable scope, closure](https://javascript.info/closure)
- [javascript.info — Prototypal inheritance](https://javascript.info/prototype-inheritance)
- [MDN — Equality comparisons and sameness](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Equality_comparisons_and_sameness)

## Связи на карте
**Опирается на:** [[00 Представление данных|Представление данных]]

---
**Подробно в справочнике:**
- [[javascript|JavaScript — бэкенд-вопросы]]
- [[interview-javascript|JavaScript — фронтенд-вопросы]]

**Связанные темы:**
- [[00 Асинхронный JavaScript|Асинхронный JavaScript]]
- [[04 Числа с плавающей точкой|Числа с плавающей точкой]]
- [[05 Сборка мусора|Сборка мусора]]

**Назад:** [[00 JavaScript|JavaScript]]
