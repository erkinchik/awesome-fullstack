---
status: 🔴 не начал
---
# Вход через кошелёк: Sign-In with Ethereum

> [!core] Одной фразой
> SIWE (EIP-4361) заменяет пароль подписью: бэкенд выдаёт nonce, пользователь подписывает сообщение с ним в кошельке, бэкенд проверяет подпись и выдаёт обычную сессию или JWT.

## Как работает

1. Бэкенд генерирует случайный **nonce** и запоминает его.
2. Фронт собирает стандартное сообщение: домен, адрес, chain id, nonce, время. Кошелёк показывает его пользователю, тот подписывает.
3. Бэкенд **проверяет подпись**: она сделана этим адресом, домен наш, nonce выдан нами и ещё не использован, срок не истёк.
4. Nonce помечается использованным, бэкенд выдаёт сессию или JWT с адресом как идентификатором.

После проверки это обычная авторизация. От Web3 тут только то, что «пароль» — криптографическая подпись.

**Nonce обязателен.** Без него перехваченную подпись можно отправить повторно и войти от чужого имени.

## Пример: бэкенд на viem

```ts
import { generateSiweNonce, parseSiweMessage } from 'viem/siwe';

// GET /auth/nonce
const nonce = generateSiweNonce();
await redis.set(`siwe:${nonce}`, '1', 'EX', 300);           // valid for 5 minutes

// POST /auth/verify  { message, signature }
const valid = await publicClient.verifySiweMessage({
  message, signature,
  domain: 'app.example.com',                                // reject messages for other sites
});
const { address, nonce: n } = parseSiweMessage(message);
const fresh = await redis.del(`siwe:${n}`);                 // 1 only the first time
if (!valid || fresh !== 1 || !address) throw new UnauthorizedException();

return issueJwt({ sub: address });
```

**Почему так:**
1. Nonce хранится в Redis с TTL: старое приглашение к подписи само истечёт.
2. `DEL` возвращает 1 только при первом использовании — повторно ту же подпись не примут.
3. Проверка `domain` защищает от фишингового сайта, который попросил подписать сообщение для себя и переслал его к нам.
4. `verifySiweMessage` через public client умеет проверять и подписи смарт-кошельков (ERC-1271), а не только EOA.

> [!interview] На собесе спросят
> - **«Как сделать логин через кошелёк?»** SIWE: nonce с бэкенда → подпись в кошельке → проверка подписи, nonce и домена на бэкенде → обычный JWT или сессия.
> - **«Зачем nonce?»** Защита от повтора: подпись привязана к одноразовому значению и не сработает второй раз.
> - **«Подпись SIWE стоит газ?»** Нет. Это подпись сообщения, а не транзакция, в сеть ничего не отправляется.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Опиши поток входа через Sign-In with Ethereum.
> - Зачем в SIWE nonce?
> - Что бэкенд проверяет, кроме самой подписи?
> - Стоит ли подпись SIWE газа?
>
> Ответы — в [[Интеграция dApp — карточки|карточках]] (колода `web3/integration`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[04 wagmi в React-приложении\|wagmi в React]] | [[00 Интеграция dApp\|Интеграция dApp]] | [[06 Зачем dApp бэкенд\|Зачем бэкенд]] |

**Подробно в справочнике:**
- [[backend-integration-nodejs#Sign-In with Ethereum (backend auth)|Sign-In with Ethereum (backend auth)]]
- [[web3-frontend-integration#The wallet is the browser's key manager|The wallet is the browser's key manager]]
