---
status: 🔴 не начал
---
# API Gateway, BFF и GraphQL Federation

> [!core] Одной фразой
> API Gateway — единая точка входа для клиентов: он принимает все запросы, проверяет доступ и направляет их в нужный сервис. Клиент видит один API, а не двадцать сервисов.

## Как работает

**Что делает gateway:**
- маршрутизация: `/users/*` → user-service, `/orders/*` → order-service;
- аутентификация: проверяет JWT один раз, а не в каждом сервисе;
- rate limiting, TLS, логи и tracing в одном месте;
- композиция: собирает ответ из нескольких сервисов в один.

**BFF (Backend for Frontend)** — отдельный gateway под каждый тип клиента. Мобильному нужен компактный ответ, вебу — подробный, партнёрам — стабильный публичный API.

**GraphQL Federation** — тот же подход для GraphQL. Каждый сервис описывает свой subgraph, gateway собирает из них один supergraph:

```graphql
# users subgraph owns User
type User @key(fields: "id") {
  id: ID!
  name: String!
}
# orders subgraph adds a field to User
extend type User @key(fields: "id") {
  id: ID! @external
  orders: [Order!]!
}
```

Запрос `user { name orders }` gateway разбивает на два subgraph и склеивает ответ по `@key`.

## Пример: gateway на NestJS

```ts
// main.ts
const jwt = app.get(JwtMiddleware);
app.use(
  jwt.use.bind(jwt), // validates JWT, puts the payload into req.user
  createProxyMiddleware({
    pathFilter: '/orders',
    target: process.env.ORDER_SERVICE_URL,
    changeOrigin: true,
    on: { proxyReq: attachUserHeaders }, // sets X-User-Id from req.user
  }),
);
```

**Почему так:**
1. JWT проверяется один раз на входе. order-service получает готовый `X-User-Id` и не знает про токены.
2. `pathFilter` вместо `app.use('/orders', proxy)`: Express отрезает префикс пути, и в сервис ушёл бы `GET /` вместо `GET /orders`.
3. `bind(jwt)` нужен, чтобы метод не потерял `this`, когда его передают как функцию.
4. Внутренний сервис доверяет `X-User-Id` только потому, что снаружи он недоступен. Если до него можно достучаться мимо gateway, заголовок подделают.

> [!interview] На собесе спросят
> - **«Gateway — единая точка отказа?»** Да, поэтому его запускают в нескольких экземплярах за балансировщиком. Ещё он добавляет один сетевой прыжок.
> - **«Можно положить в gateway бизнес-логику?»** Нет. Gateway — тонкий слой маршрутизации и политик. Логика в нём превращает его в новый монолит.
> - **«Gateway или BFF?»** Один клиент — один gateway. Разные клиенты с разными потребностями — BFF на каждого.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Какие задачи решает API Gateway?
> - Что такое BFF и когда он нужен?
> - Какие минусы у API Gateway и как их снизить?
> - Как GraphQL Federation собирает один граф из нескольких сервисов?
>
> Ответы — в [[Микросервисы — карточки|карточках]] (колода `arch/microservices`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[04 Синхронное и асинхронное взаимодействие сервисов\|Sync и async]] | [[00 Микросервисы\|Микросервисы]] | [[06 Strangler Fig миграция монолита\|Strangler Fig]] |

**Подробно в справочнике:**
- [[architecture#API Gateway Pattern|API Gateway Pattern]]
- [[architecture#NestJS implementation|NestJS implementation]]
- [[architecture#GraphQL Federation & Subgraphs|GraphQL Federation & Subgraphs]]

**Связанные темы:**
- [[09 Rate limiting|Rate limiting]]
