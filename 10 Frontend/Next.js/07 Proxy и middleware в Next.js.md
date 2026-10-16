---
status: 🔴 не начал
---
# Proxy (бывший middleware)

> [!core] Одной фразой
> `proxy.ts` (до Next.js 16 — `middleware.ts`) выполняется до того, как Next.js начнёт обрабатывать маршрут. По входящему запросу он может сделать redirect или rewrite, поменять заголовки и cookies или сразу вернуть ответ.

## Как работает

- Файл `proxy.ts` лежит в корне проекта (или в `src/`), рядом с `app/`. Экспортирует функцию `proxy(request)` и, по желанию, `config.matcher`.
- Без `matcher` proxy срабатывает на **каждый** запрос, включая `_next/static`, картинки и файлы из `public/`.
- С Next.js 16 proxy по умолчанию работает на Node.js runtime. Раньше middleware работал только на Edge runtime, Node.js стал стабильным в 15.5.
- **Почему переименовали:** слово «middleware» путали с middleware в Express и пихали туда всё подряд. «Proxy» честнее описывает роль: прослойка перед приложением. Сами разработчики Next.js советуют использовать её в последнюю очередь.

Порядок обработки запроса: `headers` и `redirects` из `next.config` → **proxy** → `rewrites` → файлы и маршруты.

Типичные задачи: редирект неавторизованных, редиректы со старых URL, A/B-тест через rewrite, выбор языка, заголовки CORS и безопасности.

## Пример: закрыть /dashboard

```ts
// proxy.ts
import { NextResponse, type NextRequest } from 'next/server';

export function proxy(request: NextRequest) {
  const session = request.cookies.get('session')?.value;
  if (!session) {
    const url = new URL('/login', request.url);
    url.searchParams.set('from', request.nextUrl.pathname);
    return NextResponse.redirect(url);
  }
  return NextResponse.next();
}

export const config = {
  matcher: ['/dashboard/:path*'],
};
```

Запрос `/dashboard/orders` без cookie `session` → ответ `307` на `/login?from=/dashboard/orders`. Запрос `/about` proxy вообще не вызывает.

**Почему так:**
1. `matcher` ограничил proxy путями `/dashboard/*`, поэтому статика и публичные страницы не тратят на него время.
2. Proxy проверяет только **наличие** cookie — это быстрая оптимистичная проверка без похода в базу.
3. Настоящую проверку сессии и прав всё равно делают рядом с данными: в Server Component, Server Action или Route Handler.

> [!interview] На собесе спросят
> - **«Можно ли делать авторизацию только в proxy?»** Нет. Server Actions — это `POST` на маршрут страницы: если `matcher` их не покрыл или action переехал, защита пропадёт. Права проверяют в каждом action и при доступе к данным.
> - **«Почему не ходить в базу в proxy?»** Он выполняется на каждый подходящий запрос, включая prefetch. Медленный proxy замедляет весь сайт.
> - **«Как передать данные из proxy в страницу?»** Через заголовки запроса (`NextResponse.next({ request: { headers } })`), cookies или URL. Общих переменных в памяти с приложением у него нет.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что делает proxy (middleware) в Next.js и когда выполняется?
> - Почему в Next.js 16 middleware переименовали в proxy?
> - Зачем в proxy нужен `matcher`?
> - Можно ли полагаться только на proxy для авторизации?
>
> Ответы — в [[Next.js — карточки|карточках]] (колода `frontend/nextjs`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[06 Server Actions и Route Handlers\|Server Actions]] | [[00 Next.js\|Next.js]] | [[08 Image Font Link и Script в Next.js\|Image, Font, Link, Script]] |

**Подробно в справочнике:**
- [[interview-nextjs#Bonus: App Router vs Pages Router Differences|App Router vs Pages Router Differences]] — в справочнике ещё `middleware.js`, до переименования
