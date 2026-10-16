# HTML и CSS

> **Одной фразой:** HTML описывает смысл и структуру страницы, CSS — как её показать: каскад решает, какое правило победит, box model и раскладки (Flexbox, Grid) — где окажется каждый блок. На собесе проверяют не синтаксис, а понимание, почему вёрстка ведёт себя именно так.

Для чего нужно: доступная и семантичная разметка, предсказуемые стили без войны специфичности, адаптивные раскладки и плавные анимации.

## Читай по порядку

1. [[01 Структура HTML-документа|Структура документа — doctype, head, viewport]]
2. [[02 Семантический HTML и доступность|Семантический HTML и доступность]]
3. [[03 Box model display и box-sizing|Box model, display и box-sizing]]
4. [[04 Специфичность и каскад CSS|Специфичность и каскад]]
5. [[05 Псевдоклассы и псевдоэлементы|Псевдоклассы и псевдоэлементы]]
6. [[06 Позиционирование и stacking context|Позиционирование и stacking context]]
7. [[07 Flexbox в CSS|Flexbox]]
8. [[08 CSS Grid|CSS Grid и выбор между Grid и Flexbox]]
9. [[09 Адаптивная вёрстка и единицы CSS|Адаптивная вёрстка и единицы]]
10. [[10 Анимации и производительность CSS|Анимации — transform вместо top]]
11. [[11 SCSS и архитектура CSS|SCSS и архитектура CSS]]

## Прогресс

```dataview
TABLE WITHOUT ID status AS "Статус", length(rows) AS "Тем"
FROM "10 Frontend/HTML и CSS"
WHERE status
GROUP BY status
```

```dataview
TABLE WITHOUT ID file.link AS "Тема", status AS "Статус"
FROM "10 Frontend/HTML и CSS"
WHERE status
SORT file.name ASC
```

Статус меняешь в свойствах страницы (поле `status` вверху): `🔴 не начал` → `🟡 повторить` → `🟢 знаю`.

## Самое важное, если времени нет
Страницы **3, 4, 6, 7 и 8** — box model, специфичность, позиционирование и `z-index`, Flexbox и Grid спрашивают почти всегда.

## Проверка
В конце каждой страницы — вопросы, на которые нужно ответить вслух. Ответы спрятаны в [[HTML и CSS — карточки|карточках]]: `Cmd+P` → «Spaced Repetition: Review flashcards from all notes» → колода `frontend/htmlcss`.

## Материалы
В [awesome-backend](https://github.com/zhashkevych/awesome-backend) по HTML и CSS ничего нет, поэтому ссылки из официальных руководств MDN и web.dev:
- [Learn HTML — web.dev](https://web.dev/learn/html)
- [Learn CSS — web.dev](https://web.dev/learn/css)
- [Learn Accessibility — web.dev](https://web.dev/learn/accessibility)
- [Stacking context — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_positioned_layout/Stacking_context)

---
**Подробно в справочнике:**
- [[interview-html-css|HTML & CSS — все вопросы]]

**Связанные темы:**
- [[00 Браузер|Браузер]]
- [[02 Critical rendering path|Critical rendering path]]
- [[03 Reflow repaint и composite|Reflow, repaint и composite]]
- [[05 Текст и кодировки|Кодировки]]

**Назад:** [[00 Frontend|Frontend]]
