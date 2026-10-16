> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Интеграция dApp]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# Backend & Node.js Integration — Web3

> [!important]
> Most "decentralized" apps still have a very normal **Node.js backend** — and knowing *why* is a senior-level insight. The chain is a lousy database: you can't do a `WHERE`, you can't push notifications, reads over history are slow, and you don't want users to hold ETH just to click a button. The backend fills those gaps: **indexing chain data, relaying/sponsoring transactions, custody, off-chain compute, and auth.** This is exactly where your existing [[_Справочник/backend/nodejs|Node]]/[[_Справочник/backend/nestjs|Nest]] skills transfer 1:1.

> **Related:** [[web3-frontend-integration]] | [[ethereum-and-evm]] | [[_Справочник/backend/nestjs|NestJS]] | [[_Справочник/backend/architecture|architecture]] | [[_Справочник/backend/rabbitmq|RabbitMQ]] | [[distributed-systems]]

---

## Table of Contents

| # | Topic | Priority |
|---|-------|----------|
| 1 | [[#Why a dApp still needs a backend]] | 🔴 High |
| 2 | [[#viem in Node (public + wallet clients)]] | 🔴 High |
| 3 | [[#Listening to events reliably]] | 🔴 High |
| 4 | [[#Reorgs, confirmations, idempotency]] | 🔴 High |
| 5 | [[#Sending transactions from the backend]] | 🔴 High |
| 6 | [[#Key management (never in code)]] | 🔴 High |
| 7 | [[#Sign-In with Ethereum (backend auth)]] | 🟡 Medium |
| 8 | [[#Indexers vs rolling your own]] | 🟡 Medium |
| 9 | [[#A production shape (NestJS)]] | 🟡 Medium |

---

## Why a dApp still needs a backend
🔴 High

The chain can't do these — so a backend does:
- **Query/aggregate** — "show this user's last 50 trades sorted by value" is trivial in SQL, impossible on-chain. You **index** events into Postgres.
- **Notify** — the chain can't call your users. Your backend watches events and sends emails/push/webhooks.
- **Relay/sponsor gas** — so users transact without holding ETH (meta-tx, or an ERC-4337 [[account-abstraction#Paymasters — gasless and pay-in-token|paymaster]]).
- **Custody / automation** — bots, treasury ops, scheduled on-chain actions signed by a backend key.
- **Off-chain compute** — anything too expensive for gas (heavy math, ML, big data) runs off-chain; only the result is written.
- **Auth** — verify wallet signatures ([[#Sign-In with Ethereum (backend auth)|SIWE]]).

> [!tip]
> Reframe for interviews: **"the chain is the source of truth + settlement layer; the backend is a read replica, a notification service, and a relayer around it."** It's [[_Справочник/backend/architecture|CQRS]] where the write model is the blockchain.

---

## viem in Node (public + wallet clients)
🔴 High

Same [[web3-frontend-integration#viem vs ethers vs wagmi|viem]] library as the frontend, minus React. Two clients, same split as always — **read vs write**:

```ts
import { createPublicClient, createWalletClient, http, parseAbi } from "viem";
import { privateKeyToAccount } from "viem/accounts";
import { optimism } from "viem/chains";

// READ: points at an RPC provider (Alchemy/Infura). Free, no key.
const publicClient = createPublicClient({ chain: optimism, transport: http(RPC_URL) });

// WRITE: carries a private key → can sign & broadcast. Server-side custody.
const account = privateKeyToAccount(process.env.RELAYER_PK as `0x${string}`);
const walletClient = createWalletClient({ chain: optimism, transport: http(RPC_URL), account });

const abi = parseAbi(["function balanceOf(address) view returns (uint256)",
                      "function transfer(address,uint256) returns (bool)"]);

const bal = await publicClient.readContract({ address: USDC, abi, functionName: "balanceOf", args: [user] });
const hash = await walletClient.writeContract({ address: USDC, abi, functionName: "transfer", args: [to, 1_000000n] });
const receipt = await publicClient.waitForTransactionReceipt({ hash }); // await confirmation
```

> [!important]
> The **public client = your DB read connection** (an RPC provider is your "DB host"); the **wallet client = a signing service** holding a key. On the backend the "wallet" is *your* key, not the user's — so custody and [[#Key management (never in code)|key security]] become your problem.

---

## Listening to events reliably
🔴 High

Events ([[smart-contracts-and-solidity#Events — the chain's logging|logs]]) are how the backend learns "something happened on-chain." Two modes:

- **Subscribe (push)** — `publicClient.watchContractEvent(...)` over a WebSocket RPC. Low latency, but subscriptions **drop** on reconnect and you can miss logs.
- **Poll + backfill (pull)** — periodically `getLogs({ fromBlock, toBlock })`, tracking a **`lastProcessedBlock`** cursor. Slower but **gap-proof** — it's the reliable production pattern.

> [!tip]
> Do **both**: WebSocket for real-time UX, plus a periodic `getLogs` reconciliation job from `lastProcessedBlock` to catch anything the socket missed. Never trust a single long-lived subscription as your source of truth — treat it like an [[distributed-systems|at-least-once]] stream.

---

## Reorgs, confirmations, idempotency
🔴 High

A block you just read can be **reorged** (dropped when the chain reorganizes) — so its events may "un-happen." Three defenses, and they're all things you already know from [[_Справочник/backend/architecture|distributed backends]]:

1. **Wait for confirmations** — don't act on a tx until N blocks sit on top (e.g., 1–2 on an L2, more on L1). Treat 0-confirmation events as "pending," not "final."
2. **Idempotency** — key every processed event by **`(transactionHash, logIndex)`** with a `UNIQUE` constraint. If a reorg re-delivers it, the insert is a no-op — same [[_Справочник/backend/rest-api#Idempotency|idempotency]] pattern as payment webhooks.
3. **Re-scan from a safe height** — after a reorg, roll your cursor back a few blocks and re-derive; because writes are idempotent, replaying is harmless.

> [!example]
> This is literally exception-safe queue processing: **at-least-once delivery + idempotent handlers + a durable cursor.** A blockchain event stream is just a message broker with a 12-second-ish, occasionally-rewritten log.

---

## Sending transactions from the backend
🔴 High

Backends that write on-chain (relayers, bots, treasuries) must manage what a wallet normally hides:

- **Nonce management** — each account has a sequential [[ethereum-and-evm#Transactions — the only way to change state|nonce]]. Fire many txs concurrently and they collide or stall (a stuck low nonce blocks everything behind it). Serialize per-key, or use viem's nonce manager / a dedicated signer per worker.
- **Gas + replacement** — estimate gas; if a tx is stuck (fees too low), **replace** it (same nonce, higher fee — "speed up"). Build retry/backoff around RPC failures.
- **Concurrency** — one hot key is a bottleneck; shard load across multiple signer keys, or use a transaction-manager service.

> [!tip]
> Put on-chain writes **behind a queue + worker** ([[_Справочник/backend/rabbitmq|RabbitMQ]]/BullMQ): the API enqueues an intent, a worker owns the nonce and does submit → wait → confirm → retry. Keeps nonce logic in one place and makes the whole thing idempotent and observable.

---

## Key management (never in code)
🔴 High

A backend private key = direct access to funds. Rules:
- **Never** hardcode or commit keys; **never** ship them to the client. Env vars are the *floor*, not the goal.
- Production: a **KMS/HSM** or signing service (**AWS KMS**, **Google Cloud HSM**, or MPC/custody like **Fireblocks / Turnkey**) — the key never leaves the vault; you send it *messages to sign*. viem/ethers support custom accounts backed by KMS.
- **Least privilege** — a hot relayer key holds minimal funds; large treasuries sit behind a **multisig** (Safe) with human approval.

> [!important]
> Same instincts as [[_Справочник/backend/security|app security]], higher stakes: no rollbacks, no chargebacks. A leaked key is drained in seconds by bots watching the mempool. Rotate, scope, monitor balances, alert on anomalies.

---

## Sign-In with Ethereum (backend auth)
🟡 Medium

Wallet-based login (**SIWE / EIP-4361**), verified server-side, replaces passwords:
1. Backend issues a random **nonce**.
2. Frontend asks the wallet to **sign** a standard message containing that nonce.
3. Backend **verifies the signature** recovers the claimed address (`verifyMessage` in viem, or the `siwe` lib), checks the nonce (anti-replay), then issues a normal **session/[[_Справочник/backend/security|JWT]]**.

> [!tip]
> After verification it's boringly normal auth — a JWT/session keyed by wallet address. The only Web3 part is "the password is a cryptographic signature." The **nonce is mandatory** — without it, a captured signature can be replayed.

---

## Indexers vs rolling your own
🟡 Medium

Turning raw events into a queryable API is common enough that tools exist:
- **The Graph** — hosted/decentralized **subgraphs** exposing GraphQL over indexed events. Fast to ship, less control.
- **Ponder** — a TypeScript, code-first indexer: define handlers, it writes to Postgres and serves an API. Feels like a normal Node backend.
- **Provider webhooks** — Alchemy/QuickNode can POST to your endpoint on address activity — a managed "push" without running an indexer.
- **DIY** — your own `getLogs` poller → Postgres. Most control, most reorg/scaling work (everything above).

> [!example]
> Decision mirrors "managed queue vs self-hosted": **The Graph/Ponder = managed pipeline (fast, opinionated); DIY poller = full control, you own reorgs, backfills, and scaling.**

---

## A production shape (NestJS)
🟡 Medium

How the pieces sit in a [[_Справочник/backend/nestjs|Nest]] app:
- **`ChainModule`** — provides `publicClient` / `walletClient` (viem) as injectable providers, chain config per environment.
- **Indexer worker** — a scheduled job polling `getLogs` from `lastProcessedBlock`, writing events idempotently to Postgres, emitting domain events.
- **Relayer service** — consumes a queue, owns nonce/gas, submits txs, tracks confirmations.
- **Auth module** — SIWE verify → JWT.
- **API/GraphQL** — serves the *indexed* data to the frontend (never make the UI scan the chain).

> [!tip]
> Nothing here is Web3-exotic — it's DI, scheduled jobs, queues, idempotent workers, and Postgres. The chain is just an unusual **external system** you integrate, exactly like a flaky third-party API with retries and [[distributed-systems|eventual consistency]].

---

## Sources & further reading
- [viem — clients & contract actions](https://viem.sh/docs/clients/intro)
- [Ponder — TypeScript backend indexer](https://ponder.sh/)
- [The Graph — subgraphs](https://thegraph.com/docs/en/subgraphs/quick-start/)
- [Sign-In with Ethereum (EIP-4361)](https://docs.login.xyz/)
- [Alchemy — reorgs & handling chain reorganizations](https://docs.alchemy.com/docs/how-to-handle-reorgs)
- [AWS KMS signing for Ethereum (pattern)](https://aws.amazon.com/blogs/database/import-ethereum-private-keys-to-aws-kms/)
