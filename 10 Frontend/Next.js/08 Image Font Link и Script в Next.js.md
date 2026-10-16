---
status: 🔴 не начал
---
# Image, Font, Link, Script и dynamic

> [!core] Одной фразой
> Типовые проблемы скорости Next.js закрывает встроенными компонентами: `next/image` — размеры, форматы и lazy loading картинок, `next/font` — шрифты без скачка вёрстки, `next/link` — prefetch страниц, `next/script` — порядок загрузки сторонних скриптов, `next/dynamic` — загрузка кода по требованию.

## Как работает

- **`<Image>`** — обязательны `alt` и `width`/`height` (или `fill`). Размеры нужны, чтобы браузер заранее занял место и не было сдвига вёрстки (CLS). Картинка по умолчанию грузится лениво (`loading="lazy"`), сервер отдаёт её в нужном размере и в WebP, если браузер его поддерживает (AVIF включается в `images.formats`). `sizes` подсказывает браузеру, какую ширину выбрать. Внешние домены разрешают в `images.remotePatterns`.
- **`next/font`** скачивает шрифт при сборке и отдаёт его с твоего домена: браузер не ходит в Google Fonts, а запасной шрифт подгоняется по размерам, чтобы текст не прыгал.
- **`<Link>`** — переход без перезагрузки страницы. В production ссылки в зоне видимости заранее загружают нужную страницу (prefetch). Отключается `prefetch={false}`.
- **`<Script strategy>`** — `beforeInteractive` (до гидрации, редко), `afterInteractive` (по умолчанию, аналитика), `lazyOnload` (в свободное время, чаты).
- **`next/dynamic`** — обёртка над `lazy` + `Suspense`: компонент уходит в отдельный chunk. Каждая страница и так получает свой chunk автоматически.

## Пример: первый экран

```tsx
import Image from 'next/image';
import { Inter } from 'next/font/google';
import dynamic from 'next/dynamic';

const inter = Inter({ subsets: ['latin', 'cyrillic'] });
const ChatWidget = dynamic(() => import('./chat-widget'));

export default function Home({ user }: { user: User }) {
  return (
    <main className={inter.className}>
      <Image
        src="/hero.jpg"
        alt="Hero"
        width={1200}
        height={600}
        loading="eager"
        fetchPriority="high"
      />
      <Image
        src={user.avatarUrl}
        alt={user.name}
        width={64}
        height={64}
      />
      <ChatWidget />
    </main>
  );
}
```

**Почему так:**
1. Hero — самый большой элемент первого экрана (LCP). `loading="eager"` и `fetchPriority="high"` грузят его сразу и с высоким приоритетом. Раньше для этого писали `priority`, в Next.js 16 он устарел.
2. Аватар грузится лениво — только когда приближается к видимой области.
3. Место под обе картинки зарезервировано по `width`/`height`, поэтому текст не прыгает.
4. Код `ChatWidget` не попал в основной бандл и загрузится отдельным chunk.

> [!interview] На собесе спросят
> - **«Как `next/image` борется с CLS?»** По `width`/`height` браузер знает пропорции и занимает место до загрузки. С `fill` размер задаёт родитель с `position: relative`.
> - **«`ssr: false` в `next/dynamic` — когда?»** Для библиотек, которые трогают `window` при импорте (карты, редакторы). В Server Component эта опция запрещена, её используют внутри Client Component.
> - **«Почему не обычный `<script>`?»** `next/script` управляет моментом загрузки и не даёт стороннему скрипту блокировать отрисовку и гидрацию.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Зачем `next/image` обязательные `width` и `height`?
> - Как загрузить картинку первого экрана быстрее остальных?
> - Что делает `next/font` и зачем он нужен?
> - Что такое prefetch у `<Link>`?
>
> Ответы — в [[Next.js — карточки|карточках]] (колода `frontend/nextjs`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[07 Proxy и middleware в Next.js\|Proxy и middleware]] | [[00 Next.js\|Next.js]] | [[09 Metadata и SEO в Next.js\|Metadata и SEO]] |

**Подробно в справочнике:**
- [[interview-nextjs#9. Built-in Components (Image, Link, Head, Script) 🟢|Built-in Components (Image, Link, Head, Script)]]
- [[interview-nextjs#5. Prefetching 🟡|Prefetching]]
- [[interview-nextjs#6. Lazy Loading for Pages 🟡|Lazy Loading for Pages]]
- [[interview-nextjs#8. Bundle Splitting 🟡|Bundle Splitting]]
