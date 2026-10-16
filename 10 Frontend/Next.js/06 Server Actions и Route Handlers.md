---
status: 🔴 не начал
---
# Server Actions и Route Handlers

> [!core] Одной фразой
> Server Action — async-функция с `'use server'`: клиент вызывает её как обычную функцию, а Next.js превращает вызов в `POST`-запрос. Route Handler (`route.ts`) — обычный HTTP-эндпоинт с методами `GET`, `POST` и т. д.

## Как работает

**Server Action:**
1. Функцию помечают `'use server'` — в начале функции или в начале файла (тогда все экспорты станут actions).
2. Её передают в `<form action={fn}>` или вызывают из обработчика в Client Component.
3. Next.js отправляет `POST` на текущий маршрут, выполняет функцию на сервере и за **один** запрос возвращает и результат, и обновлённый интерфейс.
4. Формы с Server Action в Server Components работают даже без загруженного JS.

**Route Handler** — файл `app/api/orders/route.ts` с функциями `GET`, `POST`. Получает `Request`, возвращает `Response`. В Next.js 15+ `GET` по умолчанию не кэшируется.

| | Server Action | Route Handler |
|---|---|---|
| Кто вызывает | твой фронтенд (формы, кнопки) | кто угодно по URL |
| Метод | только `POST` | любой |
| Для чего | мутации из интерфейса | вебхуки, мобильное приложение, публичный API |

## Пример: создание поста

```tsx
// app/posts/actions.ts
'use server';
import { updateTag } from 'next/cache';
import { redirect } from 'next/navigation';

export async function createPost(formData: FormData) {
  const session = await auth();
  // check inside every action
  if (!session?.user) throw new Error('Unauthorized');

  const title = String(formData.get('title'));
  const post = await db.post.create({
    data: { title, authorId: session.user.id },
  });

  updateTag('posts'); // the list of posts must show the new one
  redirect(`/posts/${post.id}`); // throws: code below never runs
}

// app/posts/new/page.tsx
export default function NewPost() {
  return (
    <form action={createPost}>
      <input name="title" />
      <button>Publish</button>
    </form>
  );
}
```

**Почему так:**
1. Нажали «Publish» → браузер отправил `POST` с `FormData`, на сервере выполнился `createPost`.
2. Проверка `auth()` внутри функции обязательна: action — это публичный `POST`-эндпоинт, его можно вызвать в обход формы.
3. `updateTag` сбросил кэш списка, `redirect` перевёл на новую страницу — всё в одном ответе.

> [!interview] На собесе спросят
> - **«Server Action — это безопасно, раз функция на сервере?»** Код на сервере, но вызвать его может кто угодно прямым `POST`. Авторизацию, права и валидацию входных данных (например, zod) проверяют в каждом action.
> - **«Как показать загрузку?»** `useActionState` возвращает `isPending`, `useFormStatus` — `pending` для кнопки внутри формы.
> - **«Почему не делать загрузку данных через actions?»** Они выполняются по одному и через `POST`, их не кэширует ни браузер, ни CDN. Данные читают в Server Components.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что такое Server Action и как он вызывается под капотом?
> - Почему в каждом Server Action нужно проверять авторизацию?
> - Когда нужен Route Handler, а не Server Action?
> - Что нужно сделать после мутации, чтобы пользователь увидел новые данные?
>
> Ответы — в [[Next.js — карточки|карточках]] (колода `frontend/nextjs`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[05 Cache Components и use cache\|Cache Components]] | [[00 Next.js\|Next.js]] | [[07 Proxy и middleware в Next.js\|Proxy и middleware]] |

**Подробно в справочнике:**
- [[interview-nextjs#4. Next.js Routing: Pages Directory vs App Directory 🔴|Pages Directory vs App Directory]] — про `route.js`

**Связанные темы:**
- [[14 Runtime-валидация и zod|Runtime-валидация и zod]]
