---
status: 🔴 не начал
---
# Cognito: User Pool и Identity Pool

> [!core] Одной фразой
> Cognito — управляемый сервис регистрации и входа. User Pool хранит пользователей и выдаёт JWT, а Identity Pool обменивает вход пользователя на временные credentials AWS.

## Как работает

- **User Pool** — каталог пользователей: регистрация, вход, сброс пароля, MFA, политика паролей, вход через Google или корпоративный SSO. После входа выдаёт три токена:
  - **ID token** — кто пользователь (email, имя), для клиента;
  - **access token** — что ему можно, для вызова API;
  - **refresh token** — живёт долго, нужен для получения новых ID и access токенов.
- **Identity Pool** — меняет вход (из User Pool или от внешнего провайдера) на **временные AWS credentials** через STS. Нужен, когда клиент сам обращается к S3 или DynamoDB.

Коротко: **User Pool — аутентификация**, **Identity Pool — доступ к ресурсам AWS**.

## Пример: проверка токена на бэкенде

```ts
import { CognitoJwtVerifier } from 'aws-jwt-verify';

const verifier = CognitoJwtVerifier.create({
  userPoolId: 'eu-central-1_AbCdEf123',
  tokenUse: 'access',
  clientId: '1example23456789',
});

export async function authenticate(token: string) {
  // checks signature against the pool's JWKS, expiry, issuer, token_use and client_id
  const payload = await verifier.verify(token);
  return {
    userId: payload.sub,
    groups: payload['cognito:groups'] ?? [],
  };
}
```

**Почему так:**
1. Бэкенд не ходит в Cognito на каждый запрос: подпись проверяется по публичным ключам (JWKS) пула, которые библиотека кэширует.
2. Кроме подписи проверяются срок действия, издатель (`iss`), тип токена и `client_id`. Иначе подойдёт ID token вместо access или токен чужого приложения.
3. `cognito:groups` можно использовать для ролевого доступа.

> [!interview] На собесе спросят
> - **«Чем User Pool отличается от Identity Pool?»** User Pool отвечает, кто пользователь, и выдаёт JWT. Identity Pool выдаёт временные AWS credentials, чтобы клиент работал с ресурсами AWS напрямую.
> - **«Какой токен отправлять в API?»** Access token. ID token описывает пользователя и предназначен клиенту.
> - **«Где хранить токены во фронтенде?»** Безопаснее всего refresh token в httpOnly cookie, access token — в памяти. В `localStorage` токен может украсть XSS.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем Cognito User Pool отличается от Identity Pool?
> - Какие токены выдаёт User Pool и для чего каждый?
> - Что бэкенд должен проверить в токене Cognito?
> - Где безопасно хранить токены во фронтенде?
>
> Ответы — в [[AWS — карточки|карточках]] (колода `devops/aws`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[08 AWS CDK и Infrastructure as Code\|CDK]] | [[00 AWS\|AWS]] | — |

**Подробно в справочнике:**
- [[AWS Cognito Authentication#Main building blocks|Main building blocks]]
- [[AWS Cognito Authentication#Typical web app auth flow|Typical web app auth flow]]
- [[AWS Cognito Authentication#Interview points|Interview points]]
