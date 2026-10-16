---
status: 🔴 не начал
---
# App Router и Pages Router

> [!core] Одной фразой
> В Next.js два роутера. Pages Router (`pages/`) — классический: данные через `getServerSideProps`/`getStaticProps`, все компоненты клиентские. App Router (`app/`, стабилен с 13.4) — Server Components по умолчанию, вложенные layouts и файлы для загрузки и ошибок.

## Как работает

| | Pages Router | App Router |
|---|---|---|
| Папка | `pages/` | `app/` |
| Компоненты по умолчанию | клиентские | серверные |
| Данные | `getServerSideProps`, `getStaticProps` | `async`-компонент + `await` |
| Layouts | один `_app.tsx` | `layout.tsx` на каждом уровне, вложенные |
| Загрузка, ошибки, 404 | вручную, `_error`, `404` | `loading.tsx`, `error.tsx`, `not-found.tsx` |
| API | `pages/api/*` | `route.ts` (Route Handlers) |
| Навигация | `next/router` | `next/navigation` |
| Мета-теги | `<Head>` | `metadata`, `generateMetadata` |

В App Router маршрут — это папка, а `page.tsx` делает её доступной по URL. Ещё есть `(group)` — папка без сегмента в URL, `@slot` — параллельные маршруты, `(.)photo` — перехват маршрута (модалка поверх ленты).

## Пример: что перерисуется при навигации

```
app/
  layout.tsx            // <html>, <body>: root layout, required
  dashboard/
    layout.tsx          // sidebar with a search input
    loading.tsx         // Suspense fallback for this segment
    error.tsx           // error boundary for this segment ('use client')
    page.tsx            // /dashboard
    settings/page.tsx   // /dashboard/settings
```

Пользователь ввёл текст в поиск в сайдбаре и перешёл с `/dashboard` на `/dashboard/settings`. Текст в поиске **остался**, сайдбар не мигнул.

**Почему так:**
1. Layout оборачивает все страницы внутри своей папки. При переходе между ними layout не размонтируется и не рендерится заново — меняется только `page`.
2. Поэтому state в layout (текст поиска, открытое меню) сохраняется.
3. Пока новая страница грузит данные, вместо неё показывается `loading.tsx` — это `<Suspense>`, который Next.js ставит сам.
4. Если нужно пересоздавать обёртку при каждом переходе (например, для анимации), вместо `layout.tsx` используют `template.tsx`.

> [!interview] На собесе спросят
> - **«Почему `params` нужно ждать через `await`?»** С Next.js 15 `params`, `searchParams`, `cookies()` и `headers()` асинхронные. Так Next.js может начать рендер части страницы, не дожидаясь данных запроса.
> - **«Можно ли использовать оба роутера в одном проекте?»** Да, для постепенной миграции. Но один и тот же путь в `app/` и `pages/` сразу — ошибка сборки.
> - **«Почему `error.tsx` — клиентский компонент?»** Это error boundary, а он работает в браузере и получает функцию `reset` для повторной попытки.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем App Router отличается от Pages Router?
> - Что происходит с layout при переходе между страницами внутри него?
> - Зачем нужны файлы `loading.tsx` и `error.tsx`?
> - Почему в Next.js 15+ `params` нужно ждать через `await`?
>
> Ответы — в [[Next.js — карточки|карточках]] (колода `frontend/nextjs`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[01 CSR SSR SSG и ISR в Next.js\|CSR, SSR, SSG, ISR]] | [[00 Next.js\|Next.js]] | [[03 Server и Client Components в Next.js\|Server и Client Components]] |

**Подробно в справочнике:**
- [[interview-nextjs#4. Next.js Routing: Pages Directory vs App Directory 🔴|Pages Directory vs App Directory]]
- [[interview-nextjs#Bonus: App Router vs Pages Router Differences|App Router vs Pages Router Differences]]
