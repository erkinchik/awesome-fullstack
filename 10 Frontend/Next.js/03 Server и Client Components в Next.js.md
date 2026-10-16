---
status: 🔴 не начал
---
# Server и Client Components

> [!core] Одной фразой
> В App Router компоненты по умолчанию серверные: выполняются только на сервере, и их код не попадает в браузер. Директива `'use client'` ставит границу: файл и всё, что он импортирует, уходит в клиентский бандл и гидрируется.

## Как работает

**Server Component:** может быть `async`, ходит в базу и использует секреты, но не может использовать state, эффекты, обработчики событий и браузерные API.

**Client Component:** всё, что нужно для интерактива — `useState`, `useEffect`, `onClick`, `window`. **Важно:** при первой загрузке он тоже рендерится на сервере в HTML, а в браузере гидрируется.

Что происходит при запросе:
1. Server Components рендерятся в **RSC payload** — компактное описание дерева с местами для Client Components и ссылками на их JS.
2. Из RSC payload и Client Components собирается HTML для первого показа.
3. В браузере HTML показывается сразу, затем гидрируются только Client Components.
4. При переходах по ссылкам сервер присылает только RSC payload, без HTML.

**Правила границы:** props от сервера к клиенту должны сериализоваться (функции нельзя, кроме Server Actions). Context работает только в Client Components. Server Component нельзя импортировать в клиентский файл, но можно передать в него через `children`.

## Пример: что попадёт в браузер

```tsx
// app/posts/[id]/page.tsx: Server Component
import { db } from '@/lib/db';
import LikeButton from './like-button';

export default async function Page({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;
  const post = await db.post.findUnique({ where: { id } });
  console.log('rendered on the server');
  return (
    <article>
      <h1>{post?.title}</h1>
      <LikeButton initialLikes={post?.likes ?? 0} />
    </article>
  );
}

// app/posts/[id]/like-button.tsx
('use client');
import { useState } from 'react';

export default function LikeButton({
  initialLikes,
}: {
  initialLikes: number;
}) {
  const [likes, setLikes] = useState(initialLikes);
  return (
    <button onClick={() => setLikes(likes + 1)}>♥ {likes}</button>
  );
}
```

**Почему так:**
1. В бандл попадёт только `LikeButton` и `react`. Код `Page`, клиент базы и строка подключения в браузер не уйдут.
2. `console.log` из `Page` появится в терминале сервера, а не в консоли браузера.
3. Кнопка придёт уже в HTML с числом лайков, но кликаться начнёт после гидрации.
4. `initialLikes` — число, оно сериализуется. Передать в `LikeButton` функцию из `Page` было бы нельзя.

> [!interview] На собесе спросят
> - **«Как вложить серверный компонент в клиентский?»** Через `children` или другой prop: `<Modal><Cart /></Modal>` в серверном файле. `Cart` отрендерится на сервере, а `Modal` получит готовый результат.
> - **«Где ставить `'use client'`?»** Как можно глубже — на маленьких интерактивных компонентах. Директива на layout сделает клиентским всё, что он импортирует.
> - **«Как защитить серверный код от импорта в клиент?»** `import 'server-only'` в модуле: импорт в клиентский компонент даст ошибку сборки. В браузер попадают только переменные окружения с префиксом `NEXT_PUBLIC_`.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем Server Component отличается от Client Component?
> - Что делает директива `'use client'`?
> - Можно ли использовать Server Component внутри Client Component?
> - Рендерятся ли Client Components на сервере?
>
> Ответы — в [[Next.js — карточки|карточках]] (колода `frontend/nextjs`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[02 App Router и Pages Router\|App Router и Pages Router]] | [[00 Next.js\|Next.js]] | [[04 Кэширование fetch в Next.js\|Кэширование fetch]] |

**Подробно в справочнике:**
- [[interview-nextjs#Bonus: Server Components vs Client Components|Server Components vs Client Components]]

**Связанные темы:**
- [[15 React 19 Actions и Server Components|React 19 и Server Components]]
