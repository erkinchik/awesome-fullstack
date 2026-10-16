---
status: 🔴 не начал
---
# Refresh-токен и отзыв JWT

> [!core] Одной фразой
> JWT нельзя отозвать до истечения срока, поэтому access-токен живёт минуты, а длинный refresh-токен хранится в базе и отзывается. При каждом обновлении refresh-токен меняют на новый, а повторное использование старого считают кражей.

## Как работает

**Два токена:**
- **access** — JWT на 5–15 минут, идёт в каждом запросе, проверяется без базы;
- **refresh** — случайная строка или JWT на 7–30 дней, нужен только для `POST /auth/refresh`, в базе хранится его хеш.

**Где хранить в браузере:**
- refresh — в cookie `HttpOnly; Secure; SameSite=Strict; Path=/auth`: JS его не прочитает, и он уходит только на endpoint обновления;
- access — в памяти приложения. После перезагрузки страницы его получают заново через refresh.

**Rotation:** каждое обновление выдаёт новую пару, старый refresh-токен помечается использованным.

**Reuse detection:** если пришёл уже использованный refresh-токен, значит его украли. Отзываем всю цепочку токенов этого входа.

**Мгновенный отзыв access-токена** (бан, смена пароля): чёрный список `jti` в Redis с TTL до `exp` токена.

## Пример: обновление с rotation

```ts
async refresh(raw: string) {
  const stored = await this.tokens.findOne({
    where: { hash: sha256(raw) },
  });
  if (!stored || stored.expiresAt < new Date())
    throw new UnauthorizedException();

  if (stored.usedAt) {
    await this.tokens.revokeFamily(stored.familyId); // reuse = theft
    throw new UnauthorizedException('Refresh token reuse');
  }

  await this.tokens.markUsed(stored.id);
  return this.issuePair(stored.userId, stored.familyId);
}
```

**Почему так:**
1. В базе лежит хеш токена. Утечка базы не даёт рабочих refresh-токенов.
2. Вор и пользователь держат один и тот же токен. Кто первым обновится, получит новую пару, второй придёт со старым.
3. Повтор старого токена отзывает всю семью: и вор, и пользователь выходят, пользователь входит заново с паролем.
4. Выход со всех устройств — удалить все refresh-токены пользователя.

> [!interview] На собесе спросят
> - **«Зачем refresh, если можно выдать access на месяц?»** Украденный access-токен работал бы месяц, а отозвать его нельзя. Короткий access ограничивает ущерб минутами.
> - **«Почему не `localStorage`?»** Любой XSS прочитает токен. `HttpOnly`-cookie из JS недоступна, но ей нужна защита от [[12 CSRF и SameSite cookie|CSRF]].
> - **«Чёрный список — это же снова состояние?»** Да, но маленькое: только отозванные `jti` и только до их `exp`.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Почему JWT сложно отозвать и как с этим живут?
> - Что такое refresh token rotation и reuse detection?
> - Где хранить access- и refresh-токены в браузере?
> - Как разлогинить пользователя на всех устройствах?
>
> Ответы — в [[Безопасность бэкенда — карточки|карточках]] (колода `security`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[05 Структура JWT и проверка подписи\|Структура JWT]] | [[00 Безопасность бэкенда\|Безопасность бэкенда]] | [[07 OAuth 2.0 и OpenID Connect\|OAuth 2.0 и OIDC]] |

**Подробно в справочнике:**
- [[security#Q6 — JWT — Structure, Pitfalls, Refresh Tokens|JWT — Structure, Pitfalls, Refresh Tokens]]
- [[interview-browser-web#localStorage / sessionStorage / Cookies differences 🟡|localStorage, sessionStorage и cookies]]
