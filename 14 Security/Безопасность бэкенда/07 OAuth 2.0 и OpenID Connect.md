---
status: 🔴 не начал
---
# OAuth 2.0 и OpenID Connect

> [!core] Одной фразой
> OAuth 2.0 — протокол выдачи доступа: пользователь разрешает приложению действовать в другом сервисе, не отдавая пароль. OpenID Connect — слой поверх OAuth, который добавляет вход: ID token говорит, кто пользователь.

## Как работает

Аналогия: ключ для парковщика. Он открывает дверь и заводит машину, но не открывает бардачок и багажник. Хозяин не отдаёт свою связку ключей.

**Четыре роли:**
- **Resource Owner** — пользователь;
- **Client** — твоё приложение;
- **Authorization Server** — Google, GitHub, Keycloak, Auth0: проверяет пользователя и выдаёт токены;
- **Resource Server** — API с данными пользователя (Google Drive, GitHub API).

**Токены:**
- **access token** — пропуск к API с ограниченными правами (`scope`). Формат на усмотрение сервера: строка без смысла или JWT;
- **refresh token** — получить новый access token без участия пользователя;
- **ID token** (только OIDC) — всегда JWT с `sub`, `email`, `iss`, `aud`, `nonce`. Он для твоего приложения, а не для вызова API.

**Grant types:** Authorization Code с PKCE — для входа пользователя (см. [[08 Authorization Code flow и PKCE|следующую страницу]]). Client Credentials — сервис ходит в API сам от себя, без пользователя. Implicit и Password grant устарели, их не используют.

## Пример: что нужно приложению и что запросить

```http
GET https://accounts.google.com/o/oauth2/v2/auth
  ?response_type=code
  &client_id=123.apps.googleusercontent.com
  &redirect_uri=https://app.example.com/auth/callback
  &scope=openid email https://www.googleapis.com/auth/drive.readonly
  &state=...&nonce=...&code_challenge=...&code_challenge_method=S256
```

**Почему так:**
1. `openid` в `scope` включает OIDC: в ответе будет ID token. `email` — какие данные о пользователе нужны.
2. `drive.readonly` — уже OAuth: доступ к Drive только на чтение. Приложение просит минимум прав.
3. ID token проверяют по подписи (ключи из JWKS провайдера), `iss`, `aud` = свой `client_id`, `exp` и `nonce`.
4. После проверки приложение находит или создаёт пользователя и выдаёт **свою** сессию или JWT. Токены Google не используют как свою сессию.

> [!interview] На собесе спросят
> - **«OAuth — это аутентификация?»** Нет, это авторизация: доступ к ресурсам. Вход («кто пользователь») даёт OIDC через ID token.
> - **«Можно войти по access token?»** Нельзя: он выдан для API, а не для твоего приложения, и может прийти от другого client. Для входа проверяют ID token с `aud` = свой `client_id`.
> - **«Как сервис вызывает сервис?»** Client Credentials: `client_id` + `client_secret` в обмен на access token, без пользователя.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем OAuth 2.0 отличается от OpenID Connect?
> - Назови четыре роли в OAuth 2.0.
> - Чем ID token отличается от access token?
> - Какой grant type для входа пользователя, а какой для сервиса без пользователя?
>
> Ответы — в [[Безопасность бэкенда — карточки|карточках]] (колода `security`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[06 Refresh-токен и отзыв JWT\|Refresh-токен]] | [[00 Безопасность бэкенда\|Безопасность бэкенда]] | [[08 Authorization Code flow и PKCE\|Authorization Code и PKCE]] |

**Подробно в справочнике:**
- [[security#Q7 — OAuth 2.0 and OpenID Connect|OAuth 2.0 and OpenID Connect]]
