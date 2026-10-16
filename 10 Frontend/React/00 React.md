# React

> **Одной фразой:** React — библиотека для интерфейсов: ты описываешь, как экран должен выглядеть при данном state, а React сам вычисляет, что поменять в DOM. На собесе спрашивают не синтаксис, а почему компонент перерендерился и сколько раз.

Для чего используют: SPA и админки, интерфейсы поверх Next.js, мобильные приложения (React Native) — всё, где экран часто меняется в ответ на действия пользователя и данные с сервера.

## Читай по порядку

1. [[01 JSX и компоненты в React|JSX и компоненты]]
2. [[02 Props и state в React|Props и state — когда компонент перерендеривается]]
3. [[03 Reconciliation и key в React|Virtual DOM, reconciliation и key]]
4. [[04 useState и batching в React|useState и batching — сколько будет рендеров]]
5. [[05 useEffect в React|useEffect — зависимости, cleanup, race condition]]
6. [[06 useRef в React|useRef — значение без ререндера]]
7. [[07 useMemo useCallback и memo|useMemo, useCallback и React.memo — когда помогают]]
8. [[08 Правила хуков и кастомные хуки|Правила хуков и кастомные хуки]]
9. [[09 Context в React|Context и цена ререндеров]]
10. [[10 Redux и state-менеджеры|Redux и state-менеджеры]]
11. [[11 Формы controlled и uncontrolled в React|Формы — controlled и uncontrolled]]
12. [[12 Error boundaries и lazy в React|Error boundaries, lazy и Suspense]]
13. [[13 Лишние ререндеры и производительность React|Лишние ререндеры и производительность]]
14. [[14 Concurrent rendering и useTransition|Concurrent rendering и useTransition]]
15. [[15 React 19 Actions и Server Components|React 19 — Actions, use, Server Components]]

## Прогресс

```dataview
TABLE WITHOUT ID status AS "Статус", length(rows) AS "Тем"
FROM "10 Frontend/React"
WHERE status
GROUP BY status
```

```dataview
TABLE WITHOUT ID file.link AS "Тема", status AS "Статус"
FROM "10 Frontend/React"
WHERE status
SORT file.name ASC
```

Статус меняешь в свойствах страницы (поле `status` вверху): `🔴 не начал` → `🟡 повторить` → `🟢 знаю`.

## Самое важное, если времени нет
Страницы **2, 3, 4, 5 и 7** — когда и сколько раз компонент рендерится, `key`, `useEffect` и мемоизация. На них строится почти любой вопрос «что выведет этот код». Потом **9 и 13** — откуда лишние ререндеры.

## Проверка
В конце каждой страницы — вопросы, на которые нужно ответить вслух. Ответы спрятаны в [[React — карточки|карточках]]: `Cmd+P` → «Spaced Repetition: Review flashcards from all notes» → колода `frontend/react`.

## Материалы
В [awesome-backend](https://github.com/zhashkevych/awesome-backend) материалов по React нет — репозиторий про бэкенд. Поэтому ссылки из официальной документации:
- [react.dev — Learn](https://react.dev/learn) — официальный курс: компоненты, state, эффекты
- [You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect) — когда `useEffect` лишний
- [Render and Commit](https://react.dev/learn/render-and-commit) — как React рендерит и обновляет DOM

---
**Подробно в справочнике:**
- [[interview-react|React и Redux — все вопросы]]

**Связанные темы:**
- [[00 Next.js|Next.js]]
- [[00 Асинхронный JavaScript|Асинхронный JavaScript]]
- [[00 TypeScript|TypeScript]]

**Назад:** [[00 Frontend|Frontend]]
