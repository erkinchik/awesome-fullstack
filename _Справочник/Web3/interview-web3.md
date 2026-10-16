> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Web3]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# Web3 & Blockchain — Interview Preparation

> **Last updated:** 2026-07-11
> **Topics:** Blockchain fundamentals, Ethereum/EVM, Solidity & security, Layer 2 (Optimism/OP Stack), frontend & Node.js integration, account abstraction

> [!important]
> Concise, quotable answers for a **full-stack dev entering Web3** (Op Labs–style roles). Each question has a **Core Answer** + a one-paragraph **Interview Answer Template** you can say out loud. Deep dives live in the sibling notes: [[blockchain-fundamentals]], [[ethereum-and-evm]], [[smart-contracts-and-solidity]], [[layer2-and-rollups]], [[web3-frontend-integration]], [[backend-integration-nodejs]], [[account-abstraction]].

---

## Table of Contents

### Fundamentals

| # | Topic | Difficulty |
|---|-------|------------|
| 1 | [[#1. What is a blockchain, and when would you NOT use one? 🟢\|Blockchain vs a database]] | 🟢 Easy |
| 2 | [[#2. Proof of Work vs Proof of Stake 🟡\|PoW vs PoS]] | 🟡 Medium |
| 3 | [[#3. EOA vs contract account 🟡\|EOA vs contract account]] | 🟡 Medium |

### Ethereum & EVM

| # | Topic | Difficulty |
|---|-------|------------|
| 4 | [[#4. What is gas and how are fees calculated? 🟡\|Gas & EIP-1559]] | 🟡 Medium |
| 5 | [[#5. What happens when you send a transaction? 🟡\|Transaction lifecycle]] | 🟡 Medium |
| 6 | [[#6. Why is reading free but writing costs money? 🟢\|Read vs write]] | 🟢 Easy |

### Solidity & Security

| # | Topic | Difficulty |
|---|-------|------------|
| 7 | [[#7. ERC-20 vs ERC-721 vs ERC-1155 🟡\|Token standards]] | 🟡 Medium |
| 8 | [[#8. Explain a reentrancy attack and how to prevent it 🔴\|Reentrancy]] | 🔴 Hard |
| 9 | [[#9. storage vs memory vs calldata (gas optimization) 🟡\|Data location & gas]] | 🟡 Medium |
| 10 | [[#10. Contracts are immutable — how do you upgrade one? 🔴\|Upgradeable proxies]] | 🔴 Hard |

### Layer 2 (Optimism / OP Stack)

| # | Topic | Difficulty |
|---|-------|------------|
| 11 | [[#11. Why Layer 2? Optimistic vs ZK rollups 🟡\|Rollups]] | 🟡 Medium |
| 12 | [[#12. What is Optimism, OP Stack, and the Superchain? 🔴\|Optimism / OP Stack]] | 🔴 Hard |
| 13 | [[#13. Why does withdrawing from an optimistic rollup take ~7 days? 🟡\|Withdrawal delay]] | 🟡 Medium |

### Integration (Frontend + Node.js)

| # | Topic | Difficulty |
|---|-------|------------|
| 14 | [[#14. How does a dApp connect to a wallet? 🟡\|Wallet connection]] | 🟡 Medium |
| 15 | [[#15. viem vs ethers vs wagmi 🟢\|Library choice]] | 🟢 Easy |
| 16 | [[#16. Why does a dApp need a backend, and how do you index chain data? 🔴\|Backend & indexing]] | 🔴 Hard |
| 17 | [[#17. Account abstraction — ERC-4337 vs EIP-7702 🔴\|Account abstraction]] | 🔴 Hard |

---

## 1. What is a blockchain, and when would you NOT use one? 🟢

### Core Answer
A blockchain is an **append-only ledger replicated across many mutually-distrusting nodes**, kept consistent by a consensus rule, with history made tamper-evident by **hash-linking** each block to the previous one. Its value is removing the **trusted middleman**. So you would *not* use one when a single trusted party can just run the database — a Postgres table is faster, cheaper, and private. Blockchains only earn their overhead when *trustlessness, censorship-resistance, or immutable shared rules* are the actual product requirement.

### Interview Answer Template
> "It's a hash-linked, replicated ledger with no owner, where consensus (PoW/PoS) keeps everyone on one history. The whole point is removing trust in a middleman — so if one company can just own the DB, you don't need a blockchain. I reach for it only when censorship-resistance or immutable shared state is the actual requirement, not by default."

---

## 2. Proof of Work vs Proof of Stake 🟡

### Core Answer
Both decide *who appends the next block* and make cheating cost more than it pays. **PoW** buys the right by burning electricity on a hash puzzle (Bitcoin); attacking needs >50% of hashpower. **PoS** buys it by locking capital as collateral; validators are chosen to propose blocks, and misbehavior triggers **slashing** (their stake is destroyed). Ethereum switched PoW→PoS in **the Merge (Sept 2022)**, cutting energy ~99.9% with no change to app behavior.

### Interview Answer Template
> "PoW secures the chain with electricity, PoS with capital at risk. In PoS you stake collateral, get randomly selected to propose blocks, and get slashed if you cheat — honesty is the profitable strategy. Ethereum moved to PoS in the Merge, so today it's a staking-based chain."

---

## 3. EOA vs contract account 🟡

### Core Answer
Ethereum has two account types. An **EOA (Externally Owned Account)** is controlled by a **private key** — a human/wallet — and is the *only* type that can **initiate** a transaction. A **contract account** is controlled by its **code**, has no private key, and only *reacts* when called. Every chain reaction starts from an EOA signing something. (EIP-7702 lets an EOA temporarily act like a contract — see account abstraction.)

### Interview Answer Template
> "EOAs are key-controlled and start transactions; contract accounts are code-controlled and only react when called. A contract can call other contracts, but the trigger always originates from an EOA signing a transaction."

---

## 4. What is gas and how are fees calculated? 🟡

### Core Answer
**Gas** meters computation — every EVM operation costs a fixed amount (a storage write is expensive, arithmetic is cheap). It exists to pay validators and to cap execution so nothing runs forever. Post-**EIP-1559**, fee = **gas used × (base fee + priority fee)**: the **base fee** is protocol-set, adjusts with congestion, and is **burned**; the **priority fee (tip)** incentivizes faster inclusion. Denominated in **gwei**. Run out of gas mid-execution → the tx **reverts** but you still pay for gas burned.

### Interview Answer Template
> "Gas is the unit of computational cost. Since EIP-1559 you pay a burned base fee that floats with demand, plus a tip to validators, times the gas your transaction consumes. It both compensates validators and prevents infinite loops. And gas is exactly why Layer 2 exists — same transaction, a fraction of the cost."

---

## 5. What happens when you send a transaction? 🟡

### Core Answer
An EOA signs a tx (fields: `to`, `value`, `data`, `nonce`, gas/fees) → it's broadcast to a node → it sits **pending in the mempool** → a validator includes it in a block (**mined**) → **confirmations** accrue as more blocks stack on top. It's **atomic**: it fully succeeds or fully reverts (like a DB transaction). The **nonce** (per-account counter) forces ordering and prevents replay — nonce 5 can't execute before 4.

### Interview Answer Template
> "You sign it, it enters the mempool as pending, a validator includes it in a block, then confirmations build up. It's atomic — a failed require reverts all state changes but still costs gas — and the nonce guarantees ordering and prevents replay. On the frontend I track it via the tx hash and wait for the receipt."

---

## 6. Why is reading free but writing costs money? 🟢

### Core Answer
**Reading** state (a balance, a `view` function) is just a query answered by a single node locally (`eth_call`) — no consensus, no state change, so it's free and instant, needing no wallet signature. **Writing** must change global state, which means broadcasting a signed transaction that *every* node re-executes and agrees on — that consensus work is what gas pays for. Hence the whole frontend/backend split into a **public client (reads)** and a **wallet client (writes)**.

### Interview Answer Template
> "Reads are answered locally by one node without changing anything, so they're free. Writes mutate global state that every node must re-execute and agree on, so they need a signed, gas-paid transaction. That's why libraries split into a public client for reads and a wallet client for signed writes."

---

## 7. ERC-20 vs ERC-721 vs ERC-1155 🟡

### Core Answer
All three are **contract interface standards** so wallets/exchanges treat tokens uniformly. **ERC-20** = fungible tokens (USDC, UNI) — a shared balance mapping (`balanceOf`, `transfer`, `approve`/`transferFrom`). **ERC-721** = NFTs — unique items with `ownerOf(tokenId)`. **ERC-1155** = multi-token — one contract managing many token types + quantities, efficient for games. A token isn't native ETH; it's just entries in a contract's mapping. Always inherit from **OpenZeppelin** rather than hand-writing them.

### Interview Answer Template
> "ERC-20 is fungible tokens via a balance mapping; ERC-721 is unique NFTs keyed by token ID; ERC-1155 is a multi-token contract for many item types at once. They're just standardized interfaces so tooling works uniformly — and I'd always inherit OpenZeppelin's audited implementations. The approve/transferFrom flow in ERC-20 is worth calling out as a common footgun."

---

## 8. Explain a reentrancy attack and how to prevent it 🔴

### Core Answer
Reentrancy: your contract makes an **external call** (e.g., sending ETH) *before* updating its own state; the callee is a malicious contract whose fallback **calls back into your function**, re-entering while your state still looks un-updated — draining funds in a loop (the 2016 DAO hack). Prevent with **Checks-Effects-Interactions**: validate inputs → update your own state → *then* make the external call. Add OpenZeppelin's **`ReentrancyGuard`** (`nonReentrant`) as belt-and-suspenders. Alongside broken **access control**, it's one of the two biggest exploit classes.

### Interview Answer Template
> "Reentrancy is when you call an external contract before updating your state, and it calls back in before your balances change, re-entering to drain funds — the DAO hack. The fix is Checks-Effects-Interactions: do the external call *last*, after state is settled, plus a nonReentrant guard. Together with access-control bugs, it's where most smart-contract money is lost."

---

## 9. storage vs memory vs calldata (gas optimization) 🟡

### Core Answer
Data location drives cost. **storage** = persistent contract state written to chain — **very expensive** (`SSTORE`). **memory** = temporary scratch, wiped after the call — cheap. **calldata** = read-only incoming arguments — cheapest, no copy. Gas optimization is mostly **minimizing storage writes**: cache a storage variable into a local (`memory`) inside loops instead of re-reading/writing state each iteration; mark external function params `calldata`.

### Interview Answer Template
> "storage is persistent and expensive, memory is temporary and cheap, calldata is read-only and cheapest. Gas tuning is largely about touching storage as little as possible — for example caching a state variable in a local inside a loop rather than reading and writing storage every iteration."

---

## 10. Contracts are immutable — how do you upgrade one? 🔴

### Core Answer
You can't patch deployed bytecode, so you use the **proxy pattern**: users interact with a thin **proxy** contract that `delegatecall`s into a separate **logic** contract; upgrading means pointing the proxy at new logic while **state stays in the proxy**. Powerful but risky — **storage-layout collisions** between versions corrupt state, and the upgrade admin becomes a **central point of trust** (partly defeating "trustless"). Many serious protocols stay non-upgradeable or gate upgrades behind a **timelock + multisig**.

### Interview Answer Template
> "Immutable code means no in-place patch — so the standard answer is a proxy: a proxy holds state and delegatecalls to a swappable logic contract. The gotchas are storage-layout compatibility across versions and the fact that the upgrade key reintroduces a trusted admin, so it's usually behind a timelock and multisig. Sometimes the right call is to make it non-upgradeable on purpose."

---

## 11. Why Layer 2? Optimistic vs ZK rollups 🟡

### Core Answer
L1 Ethereum is secure but ~15 TPS and expensive; scaling on L1 directly would hurt decentralization. **Rollups** execute transactions off-chain, then post the compressed transaction **data** (plus a state root) back to L1 — inheriting L1 security while being far cheaper. **Optimistic rollups** (Optimism, Base, Arbitrum) assume batches are valid unless challenged by a **fault proof** (simple, fully EVM-equivalent, but ~7-day withdrawal). **ZK rollups** attach a **validity proof** verified on L1 every batch (faster finality, but heavier proving).

### Interview Answer Template
> "L2 exists because L1 is secure but slow and pricey, and you can't just make L1 bigger without hurting decentralization. Rollups run transactions off-chain and post the data to L1 to inherit its security. Optimistic rollups are 'innocent until proven guilty' with fault proofs; ZK rollups prove validity cryptographically up front. Optimism is optimistic — cheap and fully EVM-equivalent."

---

## 12. What is Optimism, OP Stack, and the Superchain? 🔴

### Core Answer
**Optimism** is a leading optimistic rollup; **OP Mainnet** is its flagship chain. **OP Stack** is the open-source, modular codebase for launching an OP-based L2, aiming for **EVM-equivalence** so existing Solidity/tooling just works. The **Superchain** is a network of OP Stack chains (OP Mainnet, Mode, Zora…) sharing security and interop standards. **Base** (Coinbase) was its largest member until **February 2026**, when it announced moving off the OP Stack to its own unified `base/base` stack and leaving the Superchain. **Permissionless fault proofs** went live on OP Mainnet in **June 2024**, reaching **Stage 1** decentralization (anyone can challenge invalid state; a Security Council remains as an emergency backstop; endgame is Stage 2 and multi-proof, adding ZK alongside the Cannon proof system).

### Interview Answer Template
> "Optimism is an optimistic rollup; OP Stack is the open blueprint for building one, and the Superchain is many OP Stack chains sharing security and interop — though its biggest member, Base, announced in February 2026 that it's moving to its own stack. It's EVM-equivalent, so my normal Solidity and viem tooling works unchanged. As of 2024 it runs permissionless fault proofs at Stage 1 decentralization, with a security council backstop and a path to fully trustless Stage 2."

---

## 13. Why does withdrawing from an optimistic rollup take ~7 days? 🟡

### Core Answer
Optimistic rollups assume posted state is valid unless someone submits a **fault proof**. Withdrawing to L1 must therefore leave a **challenge window** (~7 days on Optimism) for anyone to dispute a fraudulent exit before L1 releases the funds. **Deposits (L1→L2) are fast**; only **exits (L2→L1)** wait. Users who need out sooner use **fast/liquidity bridges** — a third party fronts the funds on L1 and waits out the window for a fee. (Bridges are also crypto's biggest hack target.)

### Interview Answer Template
> "Because the rollup is optimistic: an exit could be based on fraudulent state, so L1 waits out the ~7-day fault-proof challenge window before releasing funds. Deposits are instant; only withdrawals wait. If you need speed, a liquidity bridge fronts you the money and eats the delay for a fee."

---

## 14. How does a dApp connect to a wallet? 🟡

### Core Answer
A wallet (MetaMask, etc.) injects an **EIP-1193 provider** (historically `window.ethereum`) with `request({ method, params })` + events like `accountsChanged`/`chainChanged`; **EIP-6963** standardizes multi-wallet discovery. You rarely touch it raw — **wagmi/viem** wrap it. Flow: `eth_requestAccounts` to connect → read state via a **public client** (free) → for writes, the wallet **signs** and the user approves a popup. The wallet holds the private key; the dApp never sees it. Login is often **SIWE** — the user signs a nonce to prove address ownership.

### Interview Answer Template
> "Wallets expose an EIP-1193 provider on window.ethereum, and EIP-6963 handles discovering multiple wallets. I use wagmi/viem over it: request accounts to connect, read with a public client, and for writes the wallet signs and the user confirms. The key never leaves the wallet, and for auth I use Sign-In with Ethereum — the user signs a nonce and I verify the signature server-side."

---

## 15. viem vs ethers vs wagmi 🟢

### Core Answer
**ethers.js (v6)** is the battle-tested legacy library (~130 KB). **viem** is the modern, TypeScript-first, tree-shakeable low-level library (~27 KB) — it infers types from your ABI and is the base for wagmi; use it directly in **Node scripts/backends**. **wagmi (v3)** is the **React hooks** layer on top of viem, with React Query caching built in (`useConnection` (formerly `useAccount`), `useReadContract`, `useWriteContract`). Default in 2025+: **wagmi + viem for React, viem for Node, ethers only for legacy**.

### Interview Answer Template
> "ethers is the older standard; viem is the modern TypeScript-first replacement — smaller, faster, type-safe from the ABI — and wagmi is React hooks on top of viem with React-Query caching. So for a React dApp I use wagmi + viem, for Node scripts plain viem, and ethers only when maintaining legacy code."

---

## 16. Why does a dApp need a backend, and how do you index chain data? 🔴

### Core Answer
The chain is a poor database: no `WHERE`, no push notifications, slow history reads, and users shouldn't need ETH to click a button. A backend handles **indexing** (events → Postgres for querying), **notifications**, **gas relaying/sponsorship**, **custody/automation**, **off-chain compute**, and **SIWE auth**. Indexing pattern: **poll `getLogs` from a `lastProcessedBlock` cursor** (gap-proof) rather than trusting a WebSocket subscription; handle **reorgs** by waiting for confirmations, keying every event by **`(txHash, logIndex)`** with a UNIQUE constraint (idempotency), and re-scanning from a safe height. It's at-least-once stream processing with idempotent handlers.

### Interview Answer Template
> "Because the chain can't do queries, notifications, or gasless UX, the backend is a read replica + relayer + auth layer around it — basically CQRS with the chain as the write model. To index, I poll getLogs from a durable block cursor, not just a websocket, and I handle reorgs by waiting for confirmations and making handlers idempotent on (txHash, logIndex). For writes I put transactions behind a queue so one worker owns nonce and gas."

---

## 17. Account abstraction — ERC-4337 vs EIP-7702 🔴

### Core Answer
Account abstraction makes an account **programmable** (recovery, gasless, batching, passkeys) instead of a fixed keypair. **ERC-4337** does it **app-side, no fork** (live since 2023): users sign **UserOperations**, **bundlers** submit them via a singleton **EntryPoint** to the user's **smart-contract account**, and **paymasters** can sponsor gas or let users pay fees in ERC-20. **EIP-7702** does it **protocol-side** (Pectra, May 2025): an existing **EOA temporarily delegates to contract code**, gaining smart-account powers **without a new address**. They're **complementary** and share bundler/paymaster infra.

### Interview Answer Template
> "AA turns a wallet from a fixed keypair into programmable contract logic — enabling recovery, gasless transactions via paymasters, and batching. ERC-4337 does it at the app layer with UserOperations, bundlers, and an EntryPoint, no fork needed. EIP-7702 from Pectra does it at the protocol layer by letting an existing EOA delegate to contract code, same address. They complement each other — 4337 for new smart wallets, 7702 for upgrading existing EOAs."

---

## Sources & further reading
- [Ethereum developer docs](https://ethereum.org/en/developers/docs/)
- [OP Stack docs — Optimism](https://docs.optimism.io/)
- [OWASP Smart Contract Top 10](https://owasp.org/www-project-smart-contract-top-10/)
- [wagmi](https://wagmi.sh/) · [viem](https://viem.sh/)
- [Account abstraction — ethereum.org](https://ethereum.org/en/roadmap/account-abstraction/)
