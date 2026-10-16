---
status: 🔴 не начал
---
# Reverse proxy в Nginx для Node.js

> [!core] Одной фразой
> `proxy_pass` пересылает запрос в Node.js, а `proxy_set_header` передаёт приложению то, что знает только nginx: исходный домен, IP клиента и протокол. Приложение должно этим заголовкам доверять — в Express и NestJS это `trust proxy`.

## Как работает

Без настройки приложение видит не клиента, а nginx:
- IP клиента — `127.0.0.1` или IP контейнера nginx;
- протокол — `http`, хотя клиент пришёл по HTTPS;
- `Host` — то, что написано в `proxy_pass`, а не домен сайта.

Это ломает rate limit по IP, логи, редиректы и cookie с флагом `Secure`. Поэтому nginx добавляет заголовки:
- `Host $host` — исходный домен;
- `X-Forwarded-For $proxy_add_x_forwarded_for` — цепочка IP, в конец nginx дописывает IP клиента;
- `X-Forwarded-Proto $scheme` — `http` или `https`.

## Пример: nginx + NestJS

```nginx
location /api/ {
    proxy_pass http://app:3000/;     # trailing slash: /api/users -> /users
    proxy_set_header Host              $host;
    proxy_set_header X-Real-IP         $remote_addr;
    proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

```ts
const app = await NestFactory.create<NestExpressApplication>(
  AppModule,
);
app.set('trust proxy', 1); // trust exactly one hop: our nginx
// now req.ip is the client IP and req.protocol is 'https'
```

**Почему так:**
1. `proxy_pass` с путём (`/` в конце) заменяет совпавшую часть URL: `/api/users` уйдёт как `/users`. Без пути URL уйдёт как есть: `/api/users`.
2. `app` — имя сервиса в Docker Compose. На VPS без Docker пишут `127.0.0.1:3000`.
3. `trust proxy` = `1` означает «доверяй одному прокси перед собой». Express берёт IP из `X-Forwarded-For`, который дописал nginx.
4. `trust proxy` = `true` опасен: клиент сам пришлёт `X-Forwarded-For: 1.2.3.4` и подделает свой IP.
5. С Fastify-адаптером то же самое задаётся через `new FastifyAdapter({ trustProxy: true })`.

> [!interview] На собесе спросят
> - **«Почему за nginx `req.ip` всегда `127.0.0.1`?»** Приложение видит соединение от nginx. Нужен заголовок `X-Forwarded-For` в nginx и `trust proxy` в Express.
> - **«Чем опасен `trust proxy: true`?»** Express поверит всей цепочке `X-Forwarded-For`, и клиент подделает IP, чтобы обойти rate limit или бан.
> - **«Чем отличается `proxy_pass http://app:3000` от `http://app:3000/`?»** Со слэшем часть URL из `location` заменяется, без слэша путь уходит как есть.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Какие заголовки nginx передаёт в Node.js и зачем каждый?
> - Почему за nginx `req.ip` всегда `127.0.0.1` и как это исправить?
> - Чем опасен `trust proxy: true`?
> - Чем отличается `proxy_pass http://app:3000` от `http://app:3000/`?
>
> Ответы — в [[Nginx — карточки|карточках]] (колода `devops/nginx`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[03 Конфиг Nginx server и location\|Server и location]] | [[00 Nginx\|Nginx]] | [[05 Upstream и балансировка в Nginx\|Upstream]] |

**Подробно в документации:**
- [ngx_http_proxy_module](https://nginx.org/en/docs/http/ngx_http_proxy_module.html)
- [Express behind proxies](https://expressjs.com/en/guide/behind-proxies.html)
