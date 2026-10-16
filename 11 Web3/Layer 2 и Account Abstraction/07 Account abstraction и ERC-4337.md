---
status: 🔴 не начал
---
# Account abstraction и ERC-4337

> [!core] Одной фразой
> Account abstraction превращает кошелёк из жёсткой пары ключей в программируемый смарт-контракт. ERC-4337 делает это без изменения протокола: поверх Ethereum работает отдельная система из UserOperation, bundler'ов и контракта EntryPoint.

## Как работает

**Проблема EOA.** Правила EOA зашиты в протокол: один ключ решает всё, и ETH на газ нужен заранее. Поэтому нельзя:
- восстановить доступ при потере ключа;
- войти по passkey или биометрии вместо seed-фразы;
- объединить несколько действий в одно подтверждение;
- выдать игре ключ сессии с лимитом «до 10 USDC на сутки»;
- платить газ в USDC или не платить вовсе.

Account abstraction заменяет «аккаунт — это ключ» на «аккаунт — это код», и всё перечисленное становится логикой контракта.

**ERC-4337** работает в сети с марта 2023 и не потребовал hard fork'а. Его части:
1. **Smart account** — кошелёк пользователя в виде контракта. В нём правила: какие подписи принимать, лимиты, восстановление.
2. **UserOperation** — «псевдотранзакция»: описание того, что хочет пользователь, подписанное по правилам его smart account.
3. **Bundler** — собирает UserOperation из отдельного mempool, упаковывает в обычную транзакцию и отправляет, оплатив газ.
4. **EntryPoint** — один проверенный аудитом контракт на сеть. Проверяет каждую UserOperation через smart account и выполняет её.
5. **Paymaster** — необязательный контракт, который платит газ за пользователя, см. [[08 Paymaster и газ без ETH|paymaster]].

## Пример: отправка UserOperation в viem

```ts
import {
  createBundlerClient,
  toCoinbaseSmartAccount,
} from 'viem/account-abstraction';

const bundlerClient = createBundlerClient({
  client: publicClient,
  transport: http(BUNDLER_URL),
});
const account = await toCoinbaseSmartAccount({
  client: publicClient,
  owners: [owner],
  version: '1.1',
});

const hash = await bundlerClient.sendUserOperation({
  account,
  calls: [
    // two actions, one signature
    {
      to: USDC,
      abi: erc20Abi,
      functionName: 'approve',
      args: [DEX, amount],
    },
    {
      to: DEX,
      abi: dexAbi,
      functionName: 'swap',
      args: [USDC, WETH, amount],
    },
  ],
});
const receipt = await bundlerClient.waitForUserOperationReceipt({
  hash,
});
```

**Почему так:**
1. Пользователь подписывает **одну** UserOperation, а не две транзакции: approve и swap выполнятся вместе.
2. Bundler отправляет её через EntryPoint, тот вызывает `validateUserOp` у smart account, а затем выполняет вызовы.
3. Протокол Ethereum ничего об этом не знает: для него это обычная транзакция от bundler'а.

> [!interview] На собесе спросят
> - **«Что такое account abstraction?»** Кошелёк становится программируемым контрактом: восстановление, газ без ETH, пакетные действия, passkeys.
> - **«Как ERC-4337 обходится без hard fork'а?»** Вся система живёт на уровне приложений: свой mempool UserOperation, bundler'ы и контракт EntryPoint. Протокол видит только обычные транзакции bundler'ов.
> - **«Зачем один EntryPoint на всех?»** Это общий проверенный аудитом «судья»: смарт-кошелькам и bundler'ам не нужно доверять друг другу.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Какую проблему решает account abstraction?
> - Из каких частей состоит ERC-4337?
> - Что делает bundler?
> - Почему ERC-4337 не потребовал hard fork'а?
>
> Ответы — в [[Layer 2 и AA — карточки|карточках]] (колода `web3/l2`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[06 Blobs и Dencun\|Blobs и Dencun]] | [[00 Layer 2 и Account Abstraction\|Layer 2 и AA]] | [[08 Paymaster и газ без ETH\|Paymaster]] |

**Подробно в справочнике:**
- [[account-abstraction#The problem AA solves|The problem AA solves]]
- [[account-abstraction#ERC-4337 — AA without changing Ethereum|ERC-4337 — AA without changing Ethereum]]
- [[interview-web3#17. Account abstraction — ERC-4337 vs EIP-7702 🔴|Вопрос 17: ERC-4337 vs EIP-7702]]
