---
status: 🔴 не начал
---
# viem, ethers и wagmi: что выбрать

> [!core] Одной фразой
> ethers — проверенная старая библиотека, viem — современная низкоуровневая библиотека на TypeScript, wagmi — React-хуки поверх viem с кэшированием TanStack Query. Для React — wagmi + viem, для Node — viem, ethers — только в старых проектах.

## Как работает

| Библиотека | Уровень | Когда брать |
|---|---|---|
| **ethers.js** v6 | низкоуровневая, давно в проде, бандл крупнее | поддержка существующего кода |
| **viem** v2 | низкоуровневая, TypeScript-first, tree-shakeable, в разы меньше | Node-скрипты, бэкенд, основа для wagmi |
| **wagmi** (сейчас v3) | React-хуки поверх viem + TanStack Query | любое React/Next.js-приложение |

Почему viem вытеснил ethers:
1. **Типы из ABI.** viem выводит TypeScript-типы прямо из ABI: `functionName` и `args` проверяются при компиляции.
2. **Размер.** Модульная структура, в бандл попадает только то, что импортировано.
3. **Явная модель.** Отдельные клиенты для чтения и записи, без скрытого состояния.

Карта из Web2: **viem — драйвер базы (как `pg`), wagmi — слой React Query.** Хуки wagmi возвращают `data`, `isLoading`, `error`, кэшируют и перезапрашивают так же, потому что внутри и есть TanStack Query.

## Пример: одна задача в трёх библиотеках

```ts
// ethers v6
const contract = new ethers.Contract(USDC, erc20Abi, provider);
const balance: bigint = await contract.balanceOf(user);           // types are loose

// viem
const balance = await publicClient.readContract({
  address: USDC, abi: erc20Abi, functionName: 'balanceOf', args: [user],
});                                                               // bigint, inferred from ABI

// wagmi (React)
const { data: balance, isLoading } = useReadContract({
  address: USDC, abi: erc20Abi, functionName: 'balanceOf', args: [user],
});                                                               // cached, deduped, refetched
```

**Почему так:**
1. В ethers метод контракта создаётся динамически, поэтому опечатку в имени функции TypeScript не поймает.
2. В viem ABI объявлен `as const`, и компилятор знает все функции и их аргументы.
3. wagmi добавляет к тому же вызову кэш и состояние загрузки: два компонента с одинаковым запросом сделают один RPC-вызов.

> [!interview] На собесе спросят
> - **«viem, ethers или wagmi?»** ethers — старый стандарт. viem — современная замена: меньше, быстрее, типы из ABI. wagmi — React-хуки поверх viem с кэшем TanStack Query. Для React — wagmi + viem, для Node — viem.
> - **«Что изменилось в wagmi v3?»** `useAccount` переименован в `useConnection`, мутации вызываются через `mutate`/`mutateAsync`, коннекторы стали опциональными peer-зависимостями.
> - **«Нужен ли wagmi на бэкенде?»** Нет, это React-слой. На сервере — viem напрямую.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем отличаются viem, ethers и wagmi?
> - Почему viem вытеснил ethers?
> - Что wagmi добавляет поверх viem?
> - Какую библиотеку взять для React, а какую для Node?
>
> Ответы — в [[Интеграция dApp — карточки|карточках]] (колода `web3/integration`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[01 Кошелёк и EIP-1193\|Кошелёк и EIP-1193]] | [[00 Интеграция dApp\|Интеграция dApp]] | [[03 Public и wallet client\|Public и wallet client]] |

**Подробно в справочнике:**
- [[web3-frontend-integration#viem vs ethers vs wagmi|viem vs ethers vs wagmi]]
- [[interview-web3#15. viem vs ethers vs wagmi 🟢|Вопрос 15: выбор библиотеки]]
