---
status: 🔴 не начал
---
# Public client и wallet client: чтение и запись

> [!core] Одной фразой
> Вся интеграция сводится к двум клиентам: public client читает через RPC-провайдера бесплатно и без подписи, а wallet client подписывает транзакции ключом — кошелька пользователя на фронте или своим ключом на бэкенде.

## Как работает

| | Public client | Wallet client |
|---|---|---|
| Для чего | чтение: балансы, `view`-функции, логи, блоки | запись: транзакции и подписи |
| Куда смотрит | RPC-провайдер (Alchemy, Infura) | кошелёк пользователя или локальный ключ |
| Цена | бесплатно | газ |
| Подтверждение | не нужно | подпись, на фронте — окно кошелька |
| wagmi | `useReadContract` | `useWriteContract` |

Самая частая ошибка новичка — путать клиенты: «почему чтение баланса просит подпись?» Значит, чтение пошло через кошелёк, а не через public client.

**Фронт и бэкенд различаются только тем, чей ключ.** На фронте wallet client работает с кошельком пользователя. На бэкенде он держит **твой** ключ — и хранение ключа становится твоей ответственностью, см. [[08 Отправка транзакций с бэкенда|отправку с бэкенда]].

## Пример: те же клиенты в Node

```ts
import { createPublicClient, createWalletClient, http, parseAbi } from 'viem';
import { privateKeyToAccount } from 'viem/accounts';
import { optimism } from 'viem/chains';

const publicClient = createPublicClient({ chain: optimism, transport: http(RPC_URL) });

const account = privateKeyToAccount(process.env.RELAYER_PK as `0x${string}`);
const walletClient = createWalletClient({ chain: optimism, transport: http(RPC_URL), account });

const abi = parseAbi([
  'function balanceOf(address) view returns (uint256)',
  'function transfer(address,uint256) returns (bool)',
]);

const { request } = await publicClient.simulateContract({
  account, address: USDC, abi, functionName: 'transfer', args: [to, 1_000_000n],
});                                                    // dry run: reverts here, for free
const hash = await walletClient.writeContract(request);
const receipt = await publicClient.waitForTransactionReceipt({ hash });
```

**Почему так:**
1. Public client — подключение к RPC-провайдеру, как подключение к базе на чтение.
2. `simulateContract` выполняет вызов через `eth_call`: если транзакция откатится, узнаем об этом бесплатно и до отправки.
3. Wallet client подписывает и отправляет, а ждать подтверждения снова идём через public client.

> [!interview] На собесе спросят
> - **«Зачем два клиента?»** Чтение бесплатно и идёт через RPC, запись требует подписи и газа. Разные ответственности — разные клиенты.
> - **«Зачем `simulateContract` перед записью?»** Чтобы поймать revert бесплатно и показать пользователю понятную ошибку, а не платить газ за упавшую транзакцию.
> - **«Чем wallet client на бэкенде отличается от фронтового?»** На бэкенде ключ твой: защита ключа, nonce и газ — твоя задача.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем public client отличается от wallet client?
> - Почему чтение баланса не должно просить подпись?
> - Зачем вызывать `simulateContract` перед записью?
> - Чем wallet client на бэкенде отличается от фронтового?
>
> Ответы — в [[Интеграция dApp — карточки|карточках]] (колода `web3/integration`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[02 viem ethers и wagmi\|viem, ethers, wagmi]] | [[00 Интеграция dApp\|Интеграция dApp]] | [[04 wagmi в React-приложении\|wagmi в React]] |

**Подробно в справочнике:**
- [[web3-frontend-integration#Read vs write (the core split)|Read vs write (the core split)]]
- [[backend-integration-nodejs#viem in Node (public + wallet clients)|viem in Node (public + wallet clients)]]
