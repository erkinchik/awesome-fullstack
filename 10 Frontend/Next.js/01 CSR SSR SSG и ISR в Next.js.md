---
status: 🔴 не начал
---
# CSR, SSR, SSG и ISR

> [!core] Одной фразой
> Стратегия рендеринга отвечает на вопрос, где и когда создаётся HTML: в браузере (CSR), на сервере на каждый запрос (SSR), один раз при сборке (SSG) или при сборке с фоновым обновлением по таймеру (ISR).

## Как работает

| | Где и когда HTML | Свежесть данных | SEO | Пример |
|---|---|---|---|---|
| **CSR** | в браузере, после загрузки JS | на момент запроса | плохо: в HTML пусто | дашборд за логином |
| **SSR** | на сервере, на каждый запрос | всегда свежие | отлично | персональная лента |
| **SSG** | при `next build` | на момент сборки | отлично | документация, блог |
| **ISR** | при сборке + фоновое обновление | отстают не больше чем на `revalidate` | отлично | каталог, новости |

**Гидрация.** При SSR, SSG и ISR браузер сначала получает готовый HTML и сразу показывает его. Потом загружается JS, и React «оживляет» разметку: привязывает обработчики событий к существующему DOM. До конца гидрации кнопки не работают.

**В Pages Router** стратегию задаёт функция страницы: `getServerSideProps` — SSR, `getStaticProps` — SSG, `getStaticProps` + `revalidate` — ISR. **В App Router** отдельных функций нет: всё решает кэширование данных и использование request-time API (`cookies()`, `headers()`, `searchParams`), см. [[04 Кэширование fetch в Next.js|Кэширование fetch]].

## Пример: ISR в App Router

```tsx
// app/blog/[slug]/page.tsx (without Cache Components)
export const revalidate = 60; // regenerate the page at most once a minute

export async function generateStaticParams() {
  const posts = await getPosts();
  return posts.map((p) => ({ slug: p.slug })); // pages built at next build
}

export default async function Post({
  params,
}: {
  params: Promise<{ slug: string }>;
}) {
  const { slug } = await params;
  const post = await getPost(slug);
  return (
    <article>
      <h1>{post.title}</h1>
    </article>
  );
}
```

Сборка в 12:00. Редактор поменял статью в 12:00:10. Что видят пользователи:
- 12:00:30 — старую версию из кэша;
- 12:01:30 — **всё ещё старую**, но этот запрос запустил перегенерацию в фоне;
- следующий запрос — новую версию.

**Почему так:**
1. ISR работает как stale-while-revalidate: пока не прошло 60 секунд, страница считается свежей.
2. После 60 секунд первый запрос получает устаревшую страницу мгновенно, а сервер в фоне собирает новую.
3. Если перегенерация упала, продолжает отдаваться последняя удачная версия.

> [!interview] На собесе спросят
> - **«Что выбрать для страницы товара?»** Обычно ISR или кэш с тегами: HTML отдаётся быстро, а после изменения цены кэш сбрасывают по событию. Цена в корзине и остатки — динамически.
> - **«Чем плох SSR?»** Каждый запрос нагружает сервер, ответ медленнее, чем готовый файл из CDN. Если данные не персональные — выбирай SSG или ISR.
> - **«`fallback` в `getStaticPaths`?»** `false` — неизвестный путь даёт 404; `'blocking'` — страница рендерится на сервере при первом запросе и кэшируется; `true` — сначала fallback-состояние, потом данные.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем отличаются CSR, SSR, SSG и ISR?
> - Что увидит первый пользователь после истечения `revalidate` в ISR?
> - Какую стратегию выбрать для дашборда, блога, каталога и персональной ленты?
> - Что такое гидрация?
>
> Ответы — в [[Next.js — карточки|карточках]] (колода `frontend/nextjs`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| — | [[00 Next.js\|Next.js]] | [[02 App Router и Pages Router\|App Router и Pages Router]] |

**Подробно в справочнике:**
- [[interview-nextjs#1. Client Side Rendering (CSR) 🟢|Client Side Rendering (CSR)]]
- [[interview-nextjs#2. Server Side Rendering (SSR) 🟡|Server Side Rendering (SSR)]]
- [[interview-nextjs#3. Static Site Generation (SSG) 🟡|Static Site Generation (SSG)]]
- [[interview-nextjs#Bonus: CSR vs SSR vs SSG vs ISR Comparison Table|CSR vs SSR vs SSG vs ISR]]
- [[interview-nextjs#Bonus: getServerSideProps vs getStaticProps vs getStaticPaths|getServerSideProps vs getStaticProps vs getStaticPaths]]
