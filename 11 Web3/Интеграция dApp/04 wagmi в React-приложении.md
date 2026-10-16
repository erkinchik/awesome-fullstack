---
status: 🔴 не начал
---
# wagmi в React-приложении

> [!core] Одной фразой
> wagmi — это React Query для блокчейна: конфиг с сетями и транспортами, провайдеры вокруг приложения и хуки для подключения, чтения, записи и ожидания подтверждения.

## Как работает

1. **Конфиг** — какие сети поддерживаем и через какой RPC к ним ходить.
2. **Провайдеры** — `WagmiProvider` и `QueryClientProvider` от TanStack Query вокруг приложения.
3. **Хуки** (wagmi v3): `useConnection` — кто подключён и к какой сети (в v2 — `useAccount`); `useConnect`, `useConnectors`, `useDisconnect` — подключение; `useSwitchChain` — смена сети; `useReadContract` — чтение; `useWriteContract` — запись; `useWaitForTransactionReceipt` — ожидание подтверждения.

**ABI** — JSON-описание функций и событий контракта, его «схема API». По нему библиотека кодирует вызовы, декодирует ответы и выводит типы.

Для красивого окна выбора кошелька поверх wagmi ставят RainbowKit, ConnectKit или Reown AppKit (бывший Web3Modal).

## Пример: перевод USDC с ожиданием подтверждения

```tsx
const config = createConfig({
  chains: [optimism],
  transports: { [optimism.id]: http(OP_RPC_URL) },
});

function SendUsdc({ to }: { to: Address }) {
  const { address, isConnected } = useConnection();
  const connect = useConnect();
  const connectors = useConnectors();
  const write = useWriteContract();
  const receipt = useWaitForTransactionReceipt({ hash: write.data });

  if (!isConnected)
    return (
      <button
        onClick={() => connect.mutate({ connector: connectors[0] })}
      >
        Connect
      </button>
    );

  return (
    <>
      <button
        disabled={write.isPending}
        onClick={() =>
          write.mutate({
            address: USDC,
            abi: erc20Abi,
            functionName: 'transfer',
            args: [to, 1_000_000n],
          })
        }
      >
        Send 1 USDC
      </button>
      {write.isPending && <p>Confirm in your wallet…</p>}
      {receipt.isLoading && <p>Waiting for the block…</p>}
      {receipt.isSuccess && <p>Done</p>}
      {(write.error || receipt.error) && <p>Failed</p>}
    </>
  );
}
```

**Почему так:**
1. `write.mutate` открывает окно кошелька. Пока пользователь решает, `isPending = true`.
2. После подписи `write.data` содержит hash транзакции, и `useWaitForTransactionReceipt` начинает ждать блок.
3. Состояний четыре: подпись, ожидание блока, успех, ошибка. Ошибкой может быть отказ в кошельке, revert (`require`) или нехватка газа — хороший интерфейс показывает каждое.

> [!interview] На собесе спросят
> - **«Как показать статус транзакции?»** По hash: `useWaitForTransactionReceipt` даёт pending → confirmed или ошибку. Плюс отдельно состояние «ждём подпись в кошельке».
> - **«Какие ошибки бывают при записи?»** Пользователь отказался в кошельке, транзакция откатилась (`require`), не хватило газа или ETH на газ.
> - **«Почему useReadContract не перечитывает баланс после перевода?»** Кэш TanStack Query: после подтверждения нужно инвалидировать запрос или вызвать `refetch`.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Какие основные хуки wagmi нужны для подключения, чтения, записи и ожидания?
> - Как показать пользователю статус транзакции?
> - Какие ошибки бывают при записи и как их показать?
> - Что такое ABI и зачем он библиотеке?
>
> Ответы — в [[Интеграция dApp — карточки|карточках]] (колода `web3/integration`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[03 Public и wallet client\|Public и wallet client]] | [[00 Интеграция dApp\|Интеграция dApp]] | [[05 Вход через кошелёк SIWE\|SIWE]] |

**Подробно в справочнике:**
- [[web3-frontend-integration#A wagmi app in practice|A wagmi app in practice]]
- [[web3-frontend-integration#ABIs, signing, and transaction lifecycle|ABIs, signing, and transaction lifecycle]]
