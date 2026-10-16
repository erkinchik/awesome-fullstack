---
status: 🔴 не начал
---
# Optimism, OP Stack и Superchain

> [!core] Одной фразой
> Optimism — optimistic rollup, OP Mainnet — его основная сеть, OP Stack — открытый код, на котором любой может запустить свой rollup, а Superchain — сеть таких OP Stack-цепочек с общими стандартами безопасности и взаимодействия.

## Как работает

**Три понятия, которые путают:**
1. **OP Mainnet** — конкретная L2-сеть Optimism.
2. **OP Stack** — модульный open-source код для запуска L2. На нём работают OP Mainnet, Unichain, Ink, Soneium, World Chain, Zora и другие.
3. **Superchain** — объединение OP Stack-цепочек с общими стандартами, мостами и управлением обновлениями, чтобы много L2 ощущались как одна экосистема.

**Base** (Coinbase) долго была крупнейшей OP Stack-цепочкой, но в феврале 2026 объявила, что уходит из Superchain на собственный стек. На собесе это стоит знать: вопрос «а что с Base?» вполне вероятен.

**Ключевые части OP Stack:**
- **Sequencer** — узел, который упорядочивает транзакции L2 и сразу даёт пользователю подтверждение. Сейчас его запускает команда Optimism, это известная точка централизации.
- **Batcher** публикует данные транзакций на L1, а **proposer** — корни состояния.
- **EVM-эквивалентность** — EVM та же, что на L1, поэтому Solidity, viem, Foundry и MetaMask работают почти без изменений.

**Если sequencer цензурирует:** пользователь может отправить транзакцию через контракт OptimismPortal на L1, и rollup обязан её включить. Sequencer может задержать транзакцию, но не заблокировать навсегда.

## Пример: деплой на OP Mainnet вместо Ethereum

```ts
import { createPublicClient, http } from 'viem';
import { mainnet, optimism } from 'viem/chains';

// the same code, only the chain changes
const l1 = createPublicClient({ chain: mainnet, transport: http() });
const op = createPublicClient({ chain: optimism, transport: http() });

const block = await op.getBlockNumber();
```

```bash
# the same Foundry deploy, only the RPC changes
forge create src/Counter.sol:Counter --rpc-url $OP_RPC_URL --private-key $PK
```

**Почему так:**
1. OP Stack EVM-эквивалентен, поэтому байткод контракта и вызовы те же.
2. Для приложения переход на L2 — это другой `chain` и другой RPC.
3. Отличаются комиссии (дешевле), время блока (2 секунды на OP Mainnet против 12 на L1) и вывод средств обратно на L1.

> [!interview] На собесе спросят
> - **«Что такое Optimism, OP Stack и Superchain?»** Optimism — optimistic rollup. OP Stack — открытый код для своих rollup'ов. Superchain — сеть OP Stack-цепочек (Unichain, Ink, Soneium и другие) с общими стандартами и обновлениями. Base долго была крупнейшей из них, но в 2026 году объявила о переходе на свой стек.
> - **«Может ли sequencer заблокировать транзакцию?»** Задержать — да, заблокировать навсегда — нет: есть принудительное включение через L1.
> - **«Нужно ли переписывать контракты для Optimism?»** Нет, EVM-эквивалентность позволяет деплоить тот же код.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем отличаются OP Mainnet, OP Stack и Superchain?
> - Что делает sequencer и почему он точка централизации?
> - Что сделает пользователь, если sequencer игнорирует его транзакцию?
> - Что значит EVM-эквивалентность для разработчика?
>
> Ответы — в [[Layer 2 и AA — карточки|карточках]] (колода `web3/l2`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[02 Optimistic и ZK rollups\|Optimistic и ZK]] | [[00 Layer 2 и Account Abstraction\|Layer 2 и AA]] | [[04 Fault proofs и стадии L2\|Fault proofs]] |

**Подробно в справочнике:**
- [[layer2-and-rollups#Optimism and the OP Stack|Optimism and the OP Stack]]
- [[interview-web3#12. What is Optimism, OP Stack, and the Superchain? 🔴|Вопрос 12: Optimism, OP Stack, Superchain]]
