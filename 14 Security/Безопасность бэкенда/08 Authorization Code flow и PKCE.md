---
status: 🔴 не начал
---
# Authorization Code flow и PKCE

> [!core] Одной фразой
> Браузер получает от провайдера только одноразовый code, а токены за него забирает приложение отдельным запросом. PKCE гарантирует, что обменять code может только тот, кто начал вход.

## Как работает

1. Приложение генерирует `state`, `nonce` и `code_verifier` (случайная строка), сохраняет их в сессии.
2. Редирект на провайдера с `code_challenge = BASE64URL(SHA256(code_verifier))`.
3. Пользователь входит у провайдера и соглашается дать доступ.
4. Провайдер редиректит на `redirect_uri?code=...&state=...`.
5. Приложение сверяет `state` и отправляет `POST /token` с `code` и `code_verifier`.
6. Провайдер хеширует `code_verifier`, сравнивает с `code_challenge` и выдаёт токены.

**Защита на каждом шаге:**
- **`state`** — защита от CSRF: чужой code не подсунуть в твою сессию.
- **PKCE** — перехваченный code бесполезен без `code_verifier`, который не покидал приложение.
- **точный `redirect_uri`** — провайдер сравнивает его со списком зарегистрированных, иначе code уйдёт на сайт атакующего.

## Пример: обмен code на токены

```ts
@Get('auth/callback')
async callback(
  @Query('code') code: string,
  @Query('state') state: string,
  @Session() s: AuthSession,
) {
  if (!s.oauthState || state !== s.oauthState)
    throw new UnauthorizedException('Invalid state');

  const res = await fetch('https://oauth2.googleapis.com/token', {
    method: 'POST',
    headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
    body: new URLSearchParams({
      grant_type: 'authorization_code',
      code,
      redirect_uri: REDIRECT_URI,
      client_id: CLIENT_ID,
      // confidential client: secret lives on the backend
      client_secret: CLIENT_SECRET,
      code_verifier: s.codeVerifier,
    }),
  });
  // then: verify id_token (signature, iss, aud, exp, nonce) and create own session
}
```

**Почему так:**
1. Токены идут по прямому каналу сервер–сервер и не попадают в адресную строку, историю браузера и логи прокси.
2. Code одноразовый и живёт минуты. Даже если он утёк, без `code_verifier` и `client_secret` его не обменять.
3. Запрос к token endpoint — форма (`x-www-form-urlencoded`), а не JSON: так требует спецификация.

> [!interview] На собесе спросят
> - **«PKCE нужен только SPA и мобильным?»** Изначально — да, им негде хранить `client_secret`. Сейчас OAuth Security BCP (RFC 9700) советует PKCE всем клиентам.
> - **«Почему Implicit flow устарел?»** Он отдавал access token прямо в URL. Токен утекал через историю, Referer и расширения браузера.
> - **«Зачем `plain`, если есть `S256`?»** `plain` — только для клиентов, которые не умеют SHA-256. Его по возможности не используют.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Опиши шаги Authorization Code flow.
> - От какой атаки защищает PKCE и как он работает?
> - Зачем параметр `state`?
> - Почему токены не возвращают сразу в redirect?
>
> Ответы — в [[Безопасность бэкенда — карточки|карточках]] (колода `security`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[07 OAuth 2.0 и OpenID Connect\|OAuth 2.0 и OIDC]] | [[00 Безопасность бэкенда\|Безопасность бэкенда]] | [[09 SQL-инъекция и параметризованные запросы\|SQL-инъекция]] |

**Подробно в справочнике:**
- [[security#Q7 — OAuth 2.0 and OpenID Connect|OAuth 2.0 and OpenID Connect]]
