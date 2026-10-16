# Next.js

> **Одной фразой:** Next.js — фреймворк поверх React, который решает, где рендерить страницу (сервер, сборка, браузер) и как кэшировать данные. На собесе спрашивают, когда HTML создаётся, что попадает в браузер и почему пользователь видит старые данные.

Для чего используют: публичные сайты, которым нужно SEO и быстрая первая загрузка, — магазины, блоги, лендинги; фуллстек-приложения, где фронтенд и простой бэкенд (Server Actions, Route Handlers) живут в одном проекте.

> [!tip] Версии
> Страницы описывают Next.js 15–16 и App Router. Справочник `interview-nextjs` местами устарел: там синхронные `params`, кэш `fetch` по умолчанию и `middleware.js`.

## Читай по порядку

1. [[01 CSR SSR SSG и ISR в Next.js|CSR, SSR, SSG и ISR — где и когда создаётся HTML]]
2. [[02 App Router и Pages Router|App Router и Pages Router]]
3. [[03 Server и Client Components в Next.js|Server и Client Components]]
4. [[04 Кэширование fetch в Next.js|Кэширование fetch и revalidate]]
5. [[05 Cache Components и use cache|Cache Components и use cache (Next.js 16)]]
6. [[06 Server Actions и Route Handlers|Server Actions и Route Handlers]]
7. [[07 Proxy и middleware в Next.js|Proxy (бывший middleware)]]
8. [[08 Image Font Link и Script в Next.js|Image, Font, Link, Script и dynamic]]
9. [[09 Metadata и SEO в Next.js|Metadata и SEO]]

## Прогресс

```dataview
TABLE WITHOUT ID status AS "Статус", length(rows) AS "Тем"
FROM "10 Frontend/Next.js"
WHERE status
GROUP BY status
```

```dataview
TABLE WITHOUT ID file.link AS "Тема", status AS "Статус"
FROM "10 Frontend/Next.js"
WHERE status
SORT file.name ASC
```

Статус меняешь в свойствах страницы (поле `status` вверху): `🔴 не начал` → `🟡 повторить` → `🟢 знаю`.

## Самое важное, если времени нет
Страницы **1, 3 и 4** — стратегии рендеринга, граница server/client и кэширование. Потом **6** — Server Actions и их безопасность.

## Проверка
В конце каждой страницы — вопросы, на которые нужно ответить вслух. Ответы спрятаны в [[Next.js — карточки|карточках]]: `Cmd+P` → «Spaced Repetition: Review flashcards from all notes» → колода `frontend/nextjs`.

## Материалы
В [awesome-backend](https://github.com/zhashkevych/awesome-backend) материалов по Next.js нет — репозиторий про бэкенд. Поэтому ссылки из официальной документации:
- [Next.js Learn](https://nextjs.org/learn) — официальный курс по App Router
- [Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components) — как работает граница
- [Caching](https://nextjs.org/docs/app/getting-started/caching) — Cache Components и `use cache`

---
**Подробно в справочнике:**
- [[interview-nextjs|Next.js — все вопросы]]

**Связанные темы:**
- [[00 React|React]]
- [[00 TypeScript|TypeScript]]

**Назад:** [[00 Frontend|Frontend]]
