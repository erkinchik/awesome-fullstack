---
status: 🔴 не начал
---
# Cache Components и use cache

> [!core] Одной фразой
> Cache Components — модель кэширования из Next.js 16 (флаг `cacheComponents: true`, в новых проектах из `create-next-app` уже включён). Всё динамично, пока не помечено `'use cache'`, а страница отдаётся как статичная оболочка, в которую потом догружаются динамические части.

## Как работает

**`'use cache'`** ставится в начало async-функции или компонента. Результат кэшируется, а аргументы автоматически входят в ключ кэша. Рядом задают:
- `cacheLife('hours')` — сколько жить (профили `minutes`, `hours`, `days`, `max` или свой объект);
- `cacheTag('posts')` — тег для сброса по событию.

**Partial Prerendering (PPR).** При сборке Next.js рендерит дерево страницы:
- статичная разметка и результаты `'use cache'` попадают в **static shell** — готовый HTML, который можно отдавать из CDN;
- компоненты, которые читают `cookies()`, `headers()` или некэшированные данные, должны быть внутри `<Suspense>`: в оболочку идёт их `fallback`, а сами они догружаются потоком на каждый запрос.

Если такой компонент не обёрнут в `Suspense`, в dev Next.js покажет ошибку «blocking route» и подскажет, как исправить.

**Сброс кэша:** `revalidateTag(tag, 'max')` — stale-while-revalidate, можно из Server Action и Route Handler. `updateTag(tag)` — сразу помечает кэш устаревшим, только в Server Action: пользователь видит своё изменение.

## Пример: три вида контента на одной странице

```tsx
export default function BlogPage() {
  return (
    <>
      <h1>Our Blog</h1>                     {/* static: in the shell */}
      <BlogPosts />                         {/* cached: in the shell */}
      <Suspense fallback={<p>Loading preferences...</p>}>
        <UserPreferences />                 {/* per request: streamed */}
      </Suspense>
    </>
  );
}

async function BlogPosts() {
  'use cache';
  cacheLife('hours');
  cacheTag('posts');
  const posts = await db.post.findMany();
  return <ul>{posts.map((p) => <li key={p.id}>{p.title}</li>)}</ul>;
}

async function UserPreferences() {
  const theme = (await cookies()).get('theme')?.value ?? 'light';
  return <p>Your theme: {theme}</p>;
}
```

**Почему так:**
1. Пользователь сразу получает HTML с заголовком, списком постов и текстом «Loading preferences...» — всё это собрано заранее.
2. `UserPreferences` читает cookies, поэтому выполняется на каждый запрос и подставляется потоком в тот же ответ.
3. Посты берутся из кэша; через час фоново обновятся, а после публикации нового поста Server Action вызывает `updateTag('posts')`.

> [!interview] На собесе спросят
> - **«Можно ли читать `cookies()` внутри `'use cache'`?»** Нет: кэш общий для всех пользователей. Значение читают снаружи и передают аргументом — оно станет частью ключа кэша. Для кэша на одного пользователя есть отдельный вариант `'use cache: private'`.
> - **«Чем это отличается от предыдущей модели?»** Раньше одно обращение к `cookies()` делало динамической всю страницу. Теперь динамической становится только часть внутри `Suspense`, остальное остаётся в статичной оболочке.
> - **«Переживает ли кэш деплой?»** Нет, ключ включает id сборки: после деплоя кэш строится заново.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что делает директива `'use cache'`?
> - Что такое Partial Prerendering и static shell?
> - Чем `updateTag` отличается от `revalidateTag`?
> - Почему компонент, читающий `cookies()`, оборачивают в `Suspense`?
>
> Ответы — в [[Next.js — карточки|карточках]] (колода `frontend/nextjs`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[04 Кэширование fetch в Next.js\|Кэширование fetch]] | [[00 Next.js\|Next.js]] | [[06 Server Actions и Route Handlers\|Server Actions]] |

**Подробно в справочнике:**
- [[interview-nextjs#Bonus: CSR vs SSR vs SSG vs ISR Comparison Table|CSR vs SSR vs SSG vs ISR]] — старая модель; Cache Components в справочнике нет
