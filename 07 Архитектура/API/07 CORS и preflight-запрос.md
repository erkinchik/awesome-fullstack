---
status: 🔴 не начал
---
# CORS и preflight-запрос

> [!core] Одной фразой
> Браузер не даёт странице читать ответы с другого origin, пока сервер явно не разрешит это заголовками CORS. Для «сложных» запросов браузер сначала спрашивает разрешение отдельным запросом `OPTIONS`.

## Как работает

**Origin** — это протокол + домен + порт. `https://app.example.com` и `https://api.example.com` — разные origin.

1. **Простой запрос** (`GET`/`POST` с обычными заголовками и типом формы) браузер отправляет сразу. Если в ответе нет `Access-Control-Allow-Origin`, браузер не отдаёт ответ JS-коду.
2. **Preflight** — для остальных: `PUT`, `DELETE`, `Content-Type: application/json`, заголовок `Authorization`. Браузер сначала отправляет `OPTIONS` и спрашивает, можно ли.
3. Сервер отвечает, какие origin, методы и заголовки разрешены, и на сколько запомнить ответ (`Access-Control-Max-Age`).
4. Только потом уходит настоящий запрос.

CORS проверяет **браузер**. `curl`, Postman и сервер-сервер запросы его не замечают. Значит, это защита пользователя в браузере, а не защита API.

## Пример

```http
OPTIONS /api/users/42
Origin: https://app.example.com
Access-Control-Request-Method: DELETE
Access-Control-Request-Headers: Authorization, Content-Type

HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
Access-Control-Allow-Headers: Authorization, Content-Type
Access-Control-Allow-Credentials: true
Access-Control-Max-Age: 86400
```

```ts
// main.ts in NestJS
app.enableCors({
  origin: ['https://app.example.com'],
  credentials: true,
  maxAge: 86400,
});
```

**Почему так:**
1. Сервер возвращает конкретный origin, а не `*`: с `credentials: true` (cookie) звёздочка запрещена.
2. `Max-Age` кэширует ответ на preflight на сутки. Без него каждый `DELETE` стоил бы двух запросов.
3. Список origin задаётся явно. Отражать любой пришедший `Origin` вместе с credentials — дыра.

> [!interview] На собесе спросят
> - **«CORS защищает API от чужих запросов?»** Нет. Его проверяет только браузер. От `curl` защищают аутентификация и [[09 Rate limiting|Rate limiting]].
> - **«Почему запрос с JSON вызывает preflight?»** `Content-Type: application/json` не входит в список простых типов, поэтому браузер сначала спрашивает разрешение.
> - **«Почему нельзя `*` с cookie?»** Спецификация запрещает `Access-Control-Allow-Origin: *` вместе с `Allow-Credentials: true`: иначе любой сайт читал бы ответы от имени пользователя.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что такое origin и когда запрос считается cross-origin?
> - Когда браузер отправляет preflight `OPTIONS`?
> - Защищает ли CORS API от запросов из `curl`?
> - Почему нельзя `Access-Control-Allow-Origin: *` вместе с cookie?
>
> Ответы — в [[API — карточки|карточках]] (колода `arch/api`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[06 Аутентификация в API\|Аутентификация]] | [[00 API\|API]] | [[08 REST vs GraphQL vs gRPC\|REST vs GraphQL vs gRPC]] |

**Подробно в справочнике:**
- [[rest-api#CORS Preflight Request Flow|CORS Preflight Request Flow]]
- [[security#Q11 — CORS|CORS]]
