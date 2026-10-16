> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Блокчейн и Ethereum]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# Ethereum & the EVM — Web3

> [!important]
> If Bitcoin is a distributed *ledger*, Ethereum is a distributed *computer*. It's one global state machine — a single giant object holding everyone's balances and contract data — and transactions are the only way to change it. As a backend dev, read it like this: **the EVM is the runtime, a smart contract is a deployed service, a transaction is an API call that costs money, and gas is the bill.**

> **Related:** [[blockchain-fundamentals]] | [[smart-contracts-and-solidity]] | [[layer2-and-rollups]] | [[_Справочник/backend/architecture|architecture]] | [[how-code-runs]]

---

## Table of Contents

| # | Topic | Priority |
|---|-------|----------|
| 1 | [[#The world computer model]] | 🔴 High |
| 2 | [[#Two account types (EOA vs contract)]] | 🔴 High |
| 3 | [[#Transactions — the only way to change state]] | 🔴 High |
| 4 | [[#Gas — metering computation]] | 🔴 High |
| 5 | [[#The EVM — a global state machine]] | 🟡 Medium |
| 6 | [[#Nodes, RPC, and how your app talks to the chain]] | 🔴 High |
| 7 | [[#ETH vs tokens]] | 🟡 Medium |

---

## The world computer model
🔴 High

Ethereum maintains one **global state**: a mapping of every address → its balance and (for contracts) its stored data + code. A block is a batch of transactions that deterministically transforms `state → state'`. Every node re-executes every transaction and must land on the **exact same** new state — that determinism is why there's no floating-point and why "the network agrees."

> [!example]
> Think of it as a shared Redux store the whole world runs: transactions are dispatched **actions**, the EVM is the **reducer**, and consensus guarantees every node computes the identical next state. No node is allowed to disagree.

---

## Two account types (EOA vs contract)
🔴 High

- **EOA (Externally Owned Account)** — controlled by a **private key** (a human/wallet). Can start transactions. This is "your MetaMask account."
- **Contract account** — controlled by its **code**, not a key. Has no private key; it only *reacts* when called. This is a deployed smart contract.

Key asymmetry: **only an EOA can initiate a transaction.** Contracts can call other contracts, but the chain reaction always starts from an EOA signing something. (EIP-7702 blurs this — see [[account-abstraction]].)

---

## Transactions — the only way to change state
🔴 High

A transaction is a signed message from an EOA. Core fields:
- **to** — recipient (an EOA to send ETH, or a contract to call a function)
- **value** — amount of ETH to send
- **data** — encoded function call + arguments (empty for a plain ETH transfer)
- **nonce** — per-account counter; prevents replay and forces ordering (nonce 5 can't execute before 4)
- **gas limit** + **fees** — how much computation you'll pay for (below)

Reading state (a balance, a contract's data) is **free and instant** — it's just a query to a node, no transaction. Only **writing** state costs gas and needs a signed transaction. (This read/write split is the backbone of [[web3-frontend-integration|frontend integration]].)

> [!tip]
> A transaction is **atomic**: it fully succeeds or fully reverts (like a [[_Справочник/backend/sql|DB transaction]]). If it runs out of gas or hits a `require` that fails, all state changes roll back — **but you still pay for the gas burned.**

---

## Gas — metering computation
🔴 High

Every EVM operation costs a fixed amount of **gas** (a storage write is expensive; adding two numbers is cheap). Gas exists to (a) pay validators for compute and (b) stop infinite loops — you can only run as far as your gas budget.

Post-**EIP-1559**, the fee has two parts:
- **Base fee** — set by the protocol, adjusts with congestion, and is **burned** (destroyed).
- **Priority fee (tip)** — extra you offer validators to include you sooner.

**Total cost ≈ gas used × (base fee + priority fee)**, denominated in **gwei** (1 gwei = 10⁻⁹ ETH).

> [!important]
> Gas is *the* reason [[layer2-and-rollups|Layer 2]] exists: on L1 mainnet a simple swap can cost several dollars at busy times. Same transaction on an L2 like Optimism costs cents. When an interviewer asks "why L2," the one-word answer is **gas**.

---

## The EVM — a global state machine
🟡 Medium

The **Ethereum Virtual Machine** is a sandboxed, stack-based [[how-code-runs|bytecode]] interpreter every node runs. Solidity compiles down to EVM **opcodes** (`ADD`, `SSTORE`, `CALL`, …). Properties that matter:
- **Deterministic** — no randomness, no wall-clock, no network I/O; same input → same output on every node.
- **Isolated** — a contract can only touch chain state, nothing off-chain (that's why you need **oracles** to bring in real-world data like prices).
- **Metered** — every opcode has a gas price.

It's EVM-compatibility that lets the *same* Solidity contract run on Ethereum, Optimism, Base, Arbitrum, Polygon, etc. — they all embed an EVM.

---

## Nodes, RPC, and how your app talks to the chain
🔴 High

Your app never "talks to the blockchain" directly — it talks to a **node** over **JSON-RPC** (methods like `eth_call`, `eth_sendRawTransaction`, `eth_getLogs`). Running a full node is heavy, so most apps use a **node provider** (Alchemy, Infura, QuickNode) as their RPC endpoint — effectively your "database connection string" for Web3.

- **Read** → `eth_call` / `eth_getBalance` → free, instant.
- **Write** → submit a signed tx → wait for it to be **mined/confirmed** in a block.

> [!tip]
> Mental map for a full-stack dev: **RPC provider = your DB host, the chain = the DB, viem/ethers = the DB driver, wagmi = the ORM/React-Query layer.** See [[web3-frontend-integration]].

---

## ETH vs tokens
🟡 Medium

- **ETH** is the **native currency** — the only thing gas can be paid in, tracked directly in account balances by the protocol.
- **Tokens** (USDC, UNI, an NFT) are **not** native — they're just entries inside a smart contract's own mapping. "Owning 100 USDC" means *the USDC contract's ledger has your address → 100*. There's no protocol-level concept of USDC; it's [[smart-contracts-and-solidity|contract code]] following the ERC-20 standard.

> [!example]
> ETH is cash the central bank issues; a token is store credit tracked in one shop's spreadsheet. That's why sending a token costs ETH for gas but sending ETH doesn't cost a token.

---

## Sources & further reading
- [Intro to Ethereum + accounts — ethereum.org](https://ethereum.org/en/developers/docs/accounts/)
- [Transactions — ethereum.org](https://ethereum.org/en/developers/docs/transactions/)
- [Gas and fees (EIP-1559) — ethereum.org](https://ethereum.org/en/developers/docs/gas/)
- [The EVM — ethereum.org](https://ethereum.org/en/developers/docs/evm/)
- [Nodes and clients / JSON-RPC — ethereum.org](https://ethereum.org/en/developers/docs/apis/json-rpc/)
