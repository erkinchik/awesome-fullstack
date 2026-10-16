# Frontend

> [!core] Одной фразой
> Как браузер превращает HTML, CSS и JS в страницу и как строить интерфейс на React, Next.js или Vue так, чтобы он был быстрым и поддерживаемым.

## Темы по порядку

| # | Тема | О чём | Колода |
|---|---|---|---|
| 1 | [[00 Браузер\|Браузер]] | путь от URL до страницы, critical rendering path, reflow, события, хранилища, HTTP-кэш, Core Web Vitals | `frontend/browser` |
| 2 | [[00 HTML и CSS\|HTML и CSS]] | семантика и доступность, box model, специфичность, позиционирование, Flexbox, Grid, адаптивность | `frontend/htmlcss` |
| 3 | [[00 React\|React]] | рендеринг и reconciliation, хуки, context, state-менеджеры, производительность, React 19 | `frontend/react` |
| 4 | [[00 Next.js\|Next.js]] | CSR/SSR/SSG/ISR, App Router, Server Components, кэширование, Server Actions | `frontend/nextjs` |
| 5 | [[00 Vue\|Vue]] | реактивность, Composition API, computed и watch, Pinia, Router | `frontend/vue` |
| 6 | [[00 Архитектура фронтенда\|Архитектура фронтенда]] | микрофронтенды, FSD, состояние, Webpack и Vite, линтинг | `frontend/arch` |

## Самое важное, если времени нет
Темы **1 и 3**: путь от URL до страницы, event loop браузера, `useEffect`, ререндеры и мемоизация. Для full-stack позиций — ещё Server Components из темы 4.

## Прогресс

```dataview
TABLE WITHOUT ID status AS "Статус", length(rows) AS "Тем"
FROM "10 Frontend"
WHERE status
GROUP BY status
```

---
**Связано:** [[00 JavaScript|JavaScript]] · [[00 TypeScript|TypeScript]] · [[00 Безопасность бэкенда|Безопасность]] · [[00 Тестирование|Тестирование]]

**Назад:** [[00 Старт|Старт]]
