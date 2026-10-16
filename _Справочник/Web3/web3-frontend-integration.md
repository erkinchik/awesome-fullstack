> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Интеграция dApp]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# Web3 Frontend Integration — Web3

> [!important]
> This is where a full-stack dev earns their keep on day one: **wiring a normal React app to the chain.** The whole job is three verbs — **connect** a wallet, **read** contract state (free), and **write** via a signed transaction (costs gas). The modern stack is **viem** (the low-level TS library) + **wagmi** (React hooks on top). If you know React Query, you already know 80% of wagmi.

> **Related:** [[ethereum-and-evm]] | [[smart-contracts-and-solidity]] | [[_Справочник/frontend/interview-react|React]] | [[account-abstraction]]

---

## Table of Contents

| # | Topic | Priority |
|---|-------|----------|
| 1 | [[#The wallet is the browser's key manager]] | 🔴 High |
| 2 | [[#EIP-1193 — the provider standard]] | 🔴 High |
| 3 | [[#viem vs ethers vs wagmi]] | 🔴 High |
| 4 | [[#Read vs write (the core split)]] | 🔴 High |
| 5 | [[#A wagmi app in practice]] | 🔴 High |
| 6 | [[#ABIs, signing, and transaction lifecycle]] | 🟡 Medium |
| 7 | [[#Indexing — reading history at scale]] | 🟢 Easy |

---

## The wallet is the browser's key manager
🔴 High

A wallet (MetaMask, Rabby, Coinbase Wallet) is a browser extension / app that **holds the user's private key and signs on their behalf.** Your dApp **never sees the key** — it *asks* the wallet to sign, the user approves in a popup, the wallet returns a signature or broadcasts the transaction. The wallet also manages **which account** and **which chain** the user is on.

> [!tip]
> This is the Web3 auth model: no passwords, no sessions on your server. "Login" = the user signs a message with their wallet, proving they control an address (see **Sign-In with Ethereum / EIP-4361**). Your backend verifies the signature — stateless, like a self-issued [[_Справочник/backend/security|JWT]].

---

## EIP-1193 — the provider standard
🔴 High

Every wallet injects a standard object, historically `window.ethereum`, implementing **EIP-1193**: one method, `request({ method, params })`, plus events (`accountsChanged`, `chainChanged`). That's the raw wire:

```js
const accounts = await window.ethereum.request({ method: "eth_requestAccounts" }); // connect
const chainId  = await window.ethereum.request({ method: "eth_chainId" });
```

Because multiple wallets used to fight over `window.ethereum`, **EIP-6963** standardizes *multi-wallet discovery* (each wallet announces itself; the app lists them). You rarely touch either directly — **wagmi/viem wrap all of it** — but interviewers love asking "what is `window.ethereum`?"

---

## viem vs ethers vs wagmi
🔴 High

| Library | Layer | Use it for |
|---|---|---|
| **ethers.js** (v6) | Low-level, battle-tested, ~130 KB | Legacy projects; still everywhere |
| **viem** | Low-level, TypeScript-first, tree-shakeable ~27 KB | Node scripts, backends, the base viem/wagmi is built on |
| **wagmi** (v3) | **React hooks** on top of viem (+ React Query caching) | Any React/Next dApp UI |

The 2025+ default: **wagmi v3 + viem for React apps; viem directly for Node/scripts; ethers only for legacy.** viem replaced ethers as the modern base for its speed, bundle size, and type-safety (it infers types straight from your contract [[#ABIs, signing, and transaction lifecycle|ABI]]).

> [!tip]
> Mapping to Web2 you already know: **viem = the DB driver (`pg`), wagmi = the React-Query/ORM layer.** wagmi hooks return `{ data, isLoading, error }` and cache/dedupe/refetch exactly like React Query — because they *are* React Query under the hood.

---

## Read vs write (the core split)
🔴 High

Everything reduces to this distinction (from [[ethereum-and-evm#Transactions — the only way to change state|transactions]]):

- **Read** — call a `view`/`pure` function or fetch state. **Free, instant, no wallet approval.** wagmi: `useReadContract`. viem: a **public client** (points at an RPC provider).
- **Write** — call a state-changing function. **Needs a signed transaction, costs gas, pops the wallet.** wagmi: `useWriteContract`. viem: a **wallet client** (points at the user's wallet).

> [!important]
> Two clients, two mental buckets: a **public client** for reads (your RPC/Alchemy connection) and a **wallet client** for writes (the user's MetaMask). Confusing them ("why does reading a balance ask me to sign?") is the most common beginner bug.

---

## A wagmi app in practice
🔴 High

Wrap the app in the config + providers, then use hooks:

```tsx
// config
const config = createConfig({
  chains: [mainnet, optimism],
  transports: { [mainnet.id]: http(), [optimism.id]: http() },
});

// component
function Wallet() {
  const { address, isConnected } = useConnection(); // was useAccount in v2
  const connect = useConnect();
  const connectors = useConnectors();
  const { data: balance } = useReadContract({
    address: USDC, abi: erc20Abi, functionName: "balanceOf", args: [address],
  });
  const write = useWriteContract();

  if (!isConnected)
    return <button onClick={() => connect.mutate({ connector: connectors[0] })}>Connect</button>;

  return (
    <button onClick={() => write.mutate({
      address: USDC, abi: erc20Abi, functionName: "transfer", args: [to, 1_000000n],
    })}>Send 1 USDC</button>
  );
}
```

Core hooks: **`useConnection`** (who's connected; `useAccount` in v2), **`useConnect`/`useDisconnect`**, **`useConnectors`**, **`useSwitchChain`**, **`useReadContract`**, **`useWriteContract`**, **`useWaitForTransactionReceipt`** (await confirmation). For a polished connect modal, teams add **RainbowKit**, **ConnectKit**, or **Web3Modal** on top.

---

## ABIs, signing, and transaction lifecycle
🟡 Medium

- **ABI (Application Binary Interface)** — the JSON describing a contract's functions/events. It's the contract's "API schema": libraries use it to encode calls and decode results. viem/wagmi infer TypeScript types from it, so `functionName` and `args` are autocompleted and type-checked.
- **Signing** — the wallet signs the transaction with the private key; the app never holds it.
- **Lifecycle** — submit → transaction is **pending** in the mempool → included in a block (**mined**) → **confirmations** accrue as more blocks stack on top. UIs show "pending → confirmed" using the tx hash + `useWaitForTransactionReceipt`.

> [!tip]
> Also expose **gas estimation** and **failure states** — a write can revert (a failed `require`), run out of gas, or be rejected in the wallet. Good dApp UX handles all three, not just the happy path.

---

## Indexing — reading history at scale
🟢 Easy

Reading "all events ever" straight from RPC is slow. Production dApps use an **indexer** that ingests [[smart-contracts-and-solidity#Events — the chain's logging|events]] into a queryable DB: **The Graph** (GraphQL "subgraphs"), or code-first indexers like **Ponder**. Your frontend then queries the indexer like a normal API instead of scanning the chain.

> [!example]
> The chain is the write-optimized source of truth; the indexer is your **read replica / materialized view** for the UI — the same [[_Справочник/backend/architecture|CQRS]] idea, on-chain.

---

## Sources & further reading
- [wagmi docs (React hooks)](https://wagmi.sh/)
- [viem docs](https://viem.sh/)
- [EIP-1193 — provider JS API](https://eips.ethereum.org/EIPS/eip-1193)
- [Sign-In with Ethereum (EIP-4361)](https://docs.login.xyz/)
- [The Graph — indexing / subgraphs](https://thegraph.com/docs/)
- [RainbowKit — wallet connection UI](https://www.rainbowkit.com/)
