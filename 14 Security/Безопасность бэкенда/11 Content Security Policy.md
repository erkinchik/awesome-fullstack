---
status: 🔴 не начал
---
# Content Security Policy

> [!core] Одной фразой
> CSP — заголовок ответа, в котором сервер перечисляет, откуда странице можно загружать и выполнять скрипты, стили и прочие ресурсы. Если XSS всё же внедрил скрипт, браузер откажется его выполнять.

## Как работает

1. Сервер отдаёт заголовок `Content-Security-Policy` с набором директив.
2. Браузер проверяет каждый скрипт, стиль, картинку и запрос по этим правилам.
3. Всё, что не разрешено, блокируется, а нарушение пишется в консоль и может отправляться на `report-uri`.

**Главные директивы:** `default-src` — по умолчанию для всех типов, `script-src`, `style-src`, `img-src`, `connect-src` (fetch, WebSocket), `frame-ancestors` (кто может встроить страницу в iframe), `object-src`, `base-uri`.

**Как разрешить свой inline-скрипт без `'unsafe-inline'`:**
- **nonce** — сервер генерирует случайное значение на каждый ответ и ставит его и в заголовок, и в атрибут `<script nonce>`;
- **hash** — в политику кладут SHA-256 содержимого конкретного скрипта.

CSP — второй слой защиты. Экранирование вывода по-прежнему обязательно.

## Пример: строгая политика с nonce

```ts
app.use((req, res, next) => {
  res.locals.nonce = crypto.randomBytes(16).toString('base64');
  res.setHeader(
    'Content-Security-Policy',
    [
      `script-src 'nonce-${res.locals.nonce}' 'strict-dynamic'`,
      "object-src 'none'",
      "base-uri 'none'",
      "frame-ancestors 'none'",
    ].join('; '),
  );
  next();
});
```

```html
<script nonce="{{nonce}}" src="/app.js"></script>
<!-- runs -->
<script>
  stealToken()
</script>
<!-- injected, blocked -->
```

**Почему так:**
1. Nonce новый на каждый ответ, атакующий не может знать его заранее и вставить в свой тег.
2. `'strict-dynamic'` разрешает скриптам с nonce подгружать другие скрипты. Не нужно перечислять все CDN.
3. `object-src 'none'` и `base-uri 'none'` закрывают обходы через `<object>` и подмену `<base>`.
4. `frame-ancestors 'none'` запрещает встраивать страницу в iframe — защита от clickjacking.

> [!interview] На собесе спросят
> - **«Как внедрить CSP на живом проекте и ничего не сломать?»** Сначала `Content-Security-Policy-Report-Only`: браузер только сообщает о нарушениях. Собрать отчёты, поправить, потом включить блокировку.
> - **«Чем плох `'unsafe-inline'`?»** Он разрешает любой inline-скрипт, в том числе внедрённый. От XSS такая политика почти не защищает.
> - **«Что ещё ставит helmet?»** HSTS, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `X-Frame-Options` и CSP по умолчанию.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Как CSP защищает от XSS?
> - Как разрешить свой inline-скрипт, не включая `'unsafe-inline'`?
> - Как внедрить CSP на работающем проекте, не сломав его?
>
> Ответы — в [[Безопасность бэкенда — карточки|карточках]] (колода `security`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[10 XSS и экранирование вывода\|XSS]] | [[00 Безопасность бэкенда\|Безопасность бэкенда]] | [[12 CSRF и SameSite cookie\|CSRF]] |

**Подробно в справочнике:**
- [[interview-browser-web#Content Security Policy (CSP) 🔴|Content Security Policy (CSP)]]
- [[interview-general#2. Content Security Policy (CSP)|Content Security Policy (CSP)]]
- [[security#Q12 — Security Headers (helmet.js)|Security Headers (helmet.js)]]
