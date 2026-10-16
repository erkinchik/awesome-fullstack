---
status: 🔴 не начал
---
# Metadata и SEO

> [!core] Одной фразой
> В App Router мета-теги задают экспортом объекта `metadata` или функции `generateMetadata` из `layout.tsx` и `page.tsx`, а Next.js сам собирает их в `<head>`. Иконки, OG-картинки, `robots.txt` и `sitemap.xml` задаются файлами с особыми именами.

## Как работает

- **`export const metadata`** — статичные теги: `title`, `description`, `openGraph`, `alternates.canonical`.
- **`export async function generateMetadata({ params })`** — теги, которые зависят от данных: название товара, картинка статьи.
- Оба варианта работают **только в Server Components**. В Pages Router для этого был `<Head>` из `next/head`.
- **Слияние:** метаданные собираются от root layout к странице, вложенный уровень переопределяет поля родителя. `title: { template: '%s | Shop', default: 'Shop' }` в layout даст странице «Кроссовки | Shop».
- **Файлы:** `favicon.ico`, `icon.png`, `opengraph-image.png` (или `.tsx`, который рисует картинку через `ImageResponse`), `robots.ts`, `sitemap.ts`.
- **Стриминг:** на динамических страницах Next.js отдаёт интерфейс сразу, а метаданные подставляет, когда `generateMetadata` закончит. Ботам, которые ждут теги в `<head>`, отдаёт их без стриминга.

SEO держится на том, что поисковик получает готовый HTML с контентом и тегами. Поэтому публичные страницы рендерят на сервере, а не через CSR.

## Пример: страница товара

```tsx
// lib/data.ts
import { cache } from 'react';
export const getProduct = cache(async (id: string) =>
  db.product.findUnique({ where: { id } }),
);

// app/products/[id]/page.tsx
type Props = { params: Promise<{ id: string }> };

export async function generateMetadata({
  params,
}: Props): Promise<Metadata> {
  const { id } = await params;
  const product = await getProduct(id);
  return {
    title: product?.name,
    description: product?.summary,
    openGraph: { images: [product?.imageUrl ?? '/og-default.png'] },
  };
}

export default async function ProductPage({ params }: Props) {
  const { id } = await params;
  const product = await getProduct(id);
  return <h1>{product?.name}</h1>;
}
```

**Почему так:**
1. `getProduct` вызывается дважды — для тегов и для страницы, — но запрос в базу уходит **один**: `cache()` из React запоминает результат в рамках одного запроса.
2. Для `fetch` это происходит автоматически, а для ORM нужен `cache()`.
3. Если в layout задан `title.template`, в `<head>` окажется «Кроссовки | Shop».

> [!interview] На собесе спросят
> - **«Как поисковик узнает обо всех страницах?»** `app/sitemap.ts` возвращает список URL, `app/robots.ts` — правила для ботов и ссылку на sitemap. Плюс `alternates.canonical` против дублей.
> - **«Можно ли задать `metadata` в Client Component?»** Нет. Выносят в серверный `page.tsx` или `layout.tsx`, а интерактивную часть — в отдельный клиентский компонент.
> - **«Откуда превью ссылки в Telegram или Slack?»** Из Open Graph тегов: `og:title`, `og:image`. Картинку можно генерировать на лету через `opengraph-image.tsx`.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Как задать title и description страницы в App Router?
> - Чем `metadata` отличается от `generateMetadata`?
> - Как не делать два одинаковых запроса в `generateMetadata` и в странице?
> - Как Next.js помогает поисковикам найти все страницы сайта?
>
> Ответы — в [[Next.js — карточки|карточках]] (колода `frontend/nextjs`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[08 Image Font Link и Script в Next.js\|Image, Font, Link, Script]] | [[00 Next.js\|Next.js]] | — |

**Подробно в справочнике:**
- [[interview-nextjs#9. Built-in Components (Image, Link, Head, Script) 🟢|Built-in Components]] — раздел про `<Head>` и `metadata`
