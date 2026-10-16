---
status: 🔴 не начал
---
# Аутентификация в API

> [!core] Одной фразой
> Аутентификация отвечает на вопрос «кто ты?», авторизация — «что тебе можно?». В API клиент доказывает личность в каждом запросе: cookie с id сессии или токен в заголовке `Authorization`.

## Как работает

**Два основных подхода:**
- **Сессия.** После логина сервер создаёт запись сессии (обычно в Redis) и отдаёт её id в cookie. На каждый запрос сервер ищет сессию. Отозвать доступ легко — удалить запись.
- **JWT.** Сервер подписывает токен с `sub`, ролями и сроком `exp`. Проверка — только подпись и срок, без похода в базу. Отозвать до истечения срока нельзя без чёрного списка, поэтому access-токен живёт 5–15 минут, а refresh-токен обновляет его.

**Где хранить токен в браузере:**
- `localStorage` доступен любому JS-коду, при XSS токен украдут;
- cookie с `HttpOnly; Secure; SameSite=Lax` недоступна из JS, но нужна защита от CSRF.

Payload JWT не шифруется, а только кодируется в base64url. Секретов туда не кладут.

## Пример: guard в NestJS

```ts
@Controller('admin')
// authentication first, then authorization
@UseGuards(JwtAuthGuard, RolesGuard)
export class AdminController {
  @Get('stats')
  @Roles(Role.Admin)
  getStats() {
    /* ... */
  }
}
```

```http
GET /admin/stats
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...

→ 401 Unauthorized   # no token, bad signature or expired
→ 403 Forbidden      # valid token, but role is "user"
→ 200 OK             # valid token with role "admin"
```

**Почему так:**
1. `JwtAuthGuard` проверяет подпись и срок и кладёт пользователя в `req.user`. Это аутентификация.
2. `RolesGuard` читает роль из `@Roles` и сравнивает с ролью пользователя. Это авторизация, и она всегда идёт второй.
3. Разные коды позволяют клиенту понять, что делать: войти заново (`401`) или показать «нет доступа» (`403`).

> [!interview] На собесе спросят
> - **«Сессии или JWT?»** Сессии проще отзывать и подходят для веб-приложения на одном домене. JWT удобен между сервисами и для мобильных клиентов, но отзыв сложнее.
> - **«Как отозвать JWT?»** Короткий срок access-токена, отзыв refresh-токена в базе, при необходимости чёрный список `jti` в Redis.
> - **«Почему не `localStorage`?»** Любая XSS-уязвимость позволит прочитать токен. `HttpOnly`-cookie из JS не прочитать.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем аутентификация отличается от авторизации?
> - Чем сессия отличается от JWT и как у каждого с отзывом доступа?
> - Где хранить токен в браузере и почему?
> - Зачем access-токен короткий, а refresh-токен длинный?
>
> Ответы — в [[API — карточки|карточках]] (колода `arch/api`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[05 Версионирование API\|Версионирование]] | [[00 API\|API]] | [[07 CORS и preflight-запрос\|CORS]] |

**Подробно в справочнике:**
- [[security#Q5 — Authentication vs Authorization|Authentication vs Authorization]]
- [[security#Q6 — JWT — Structure, Pitfalls, Refresh Tokens|JWT — Structure, Pitfalls, Refresh Tokens]]
- [[rest-api#Cookies vs Session vs localStorage|Cookies vs Session vs localStorage]]
