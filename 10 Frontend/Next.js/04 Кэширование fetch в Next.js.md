---
status: 🔴 не начал
---
# Кэширование fetch и revalidate

> [!core] Одной фразой
> В Next.js 15+ без Cache Components `fetch` по умолчанию **не кэшируется** — кэш включают явно: `cache: 'force-cache'`, `next.revalidate`, теги. В Next.js 13–14 было наоборот, поэтому в старых статьях и ответах на собесах это частая путаница.

## Как работает

Здесь описана «предыдущая модель» — проект без флага `cacheComponents`. Новая модель — на странице [[05 Cache Components и use cache|Cache Components]].

| Что | Next.js 13–14 | Next.js 15+ |
|---|---|---|
| `fetch` без опций | кэшируется (`force-cache`) | не кэшируется |
| `GET` в Route Handler | кэшируется | не кэшируется |
| Страницы в клиентском кэше роутера | переиспользуются | при переходе загружаются заново |

**Опции `fetch`:**
- `cache: 'force-cache'` — кэшировать без срока;
- `cache: 'no-store'` — всегда заново, страница станет динамической;
- `next: { revalidate: 60 }` — кэш на 60 секунд (ISR для данных);
- `next: { tags: ['products'] }` — пометка для сброса по событию через `revalidateTag('products', 'max')`.

**Статичная или динамическая страница.** Если страница не использует request-time API (`cookies()`, `headers()`, `searchParams`), её HTML собирается при `next build`. Тогда даже «некэшируемый» `fetch` выполнится один раз — во время сборки.

## Пример: когда выполнится запрос

```tsx
// app/products/page.tsx (no Cache Components)
import { cookies } from 'next/headers';

export default async function Products() {
  // (2) makes the page dynamic
  // const theme = (await cookies()).get('theme');
  const products = await fetch('https://api.shop.dev/products', {
    // (3) ISR + on-demand reset
    // next: { revalidate: 60, tags: ['products'] },
  }).then((r) => r.json());
  return <List items={products} />;
}
```

**Почему так:**
1. Как написано: request-time API нет, и `next build` пререндерит страницу. `fetch` выполнится **один раз при сборке**, дальше все получат готовый HTML.
2. Раскомментировали `cookies()`: страница стала динамической, и `fetch`, который вызывается после `cookies()`, выполняется **на каждый запрос**.
3. Добавили `revalidate: 60` и тег: ответ кэшируется на минуту, а после изменения товара Server Action вызывает `revalidateTag('products', 'max')` — пользователи получают старые данные, пока в фоне загружаются новые.

> [!interview] На собесе спросят
> - **«Один и тот же `fetch` в layout и в page — два запроса?»** Нет. Одинаковые `GET`-запросы в одном рендере объединяются (request memoization). Для запросов к базе то же делает `cache()` из React.
> - **«`revalidatePath` или `revalidateTag`?»** Теги точнее: сбрасывают только связанные данные на всех страницах. `revalidatePath` — когда не знаешь, какие теги у страницы.
> - **«Как сделать всю страницу динамической?»** `export const dynamic = 'force-dynamic'` или `revalidate = 0`. Обратное — `dynamic = 'force-static'`.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Кэшируется ли `fetch` по умолчанию в Next.js 15 и как было в 13–14?
> - Станет ли страница динамической, если в ней `fetch` без опций кэша?
> - Как сбросить кэш после изменения данных?
> - Что такое мемоизация запросов в рамках одного рендера?
>
> Ответы — в [[Next.js — карточки|карточках]] (колода `frontend/nextjs`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[03 Server и Client Components в Next.js\|Server и Client Components]] | [[00 Next.js\|Next.js]] | [[05 Cache Components и use cache\|Cache Components]] |

**Подробно в справочнике:**
- [[interview-nextjs#2. Server Side Rendering (SSR) 🟡|Server Side Rendering (SSR)]] — про `cache: 'no-store'`
- [[interview-nextjs#3. Static Site Generation (SSG) 🟡|Static Site Generation (SSG)]] — про `revalidate`

**Связанные темы:**
- [[05 Кэширование cache-aside|Кэширование в Redis: cache-aside]]
